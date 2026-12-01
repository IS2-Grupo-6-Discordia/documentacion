# ADR 0017: Idempotencia del envío de mensajes

- **Fecha:** 2026-11-29

## Contexto

El enunciado pide que las operaciones donde duplicar tiene consecuencias graves sean idempotentes, y pone como ejemplo enviar un mensaje duplicado: si el mismo request llega dos veces, el resultado tiene que ser el mismo, sin repetir los efectos.

La auditoría de requisitos no funcionales (28/11) lo marcó como faltante: `POST /api/v1/channels/{channel_id}/messages` no tenía ninguna clave de deduplicación, y en vivo dos POST con el mismo `Idempotency-Key` crearon dos mensajes. La auditoría proponía un `client_nonce` en el body del request con un índice único en MongoDB.

Enviar un mensaje tiene efectos además del insert: marca el canal como leído para el autor, loguea `message.sent` y publica `messages.created` por WebSocket (ADR 0009). Un reintento no tiene que repetir ninguno.

## Decisión

### Header `Idempotency-Key` opcional

El cliente manda un header `Idempotency-Key` en lugar de un `client_nonce` en el body del request. Tiene que ser un UUID de hasta 64 caracteres; si no, mensajes responde `400` antes de hacer nada. Sin el header, el envío se comporta como antes. El gateway agrega el header a los `input_headers` de esa ruta para que llegue a mensajes.

La clave vale por autor y canal: dos usuarios, o el mismo usuario en dos canales, pueden usar la misma clave sin chocar.

### Colección aparte con TTL

Las reservas se guardan en una colección propia, `idempotency_keys`, con:

- un índice único sobre `(author_id, channel_id, idempotency_key)`, que es lo que hace que un reintento choque en vez de insertar un segundo mensaje;
- un índice TTL de 24 h sobre `created_at`, para que la clave sea idempotente durante un plazo acotado y la colección no crezca para siempre.

El TTL va en una colección aparte porque un TTL sobre `messages` borraría los mensajes.

Cada reserva guarda el `message_id` y un sha256 del contenido: `content`, `server_id`, `mentions` y `role_mentions` (ordenadas) y `mention_everyone`.

### Reserva antes del insert, con `_id` pregenerado

Después de todas las validaciones (acceso, silencio, palabras prohibidas), mensajes genera el `ObjectId` del mensaje, reserva la clave con ese `message_id` y recién después inserta el mensaje con ese mismo `_id`. Un envío rechazado por una validación no consume la clave.

Si la reserva choca con el índice único:

- **Mismo hash y el mensaje existe:** es un reintento. Se devuelve el mensaje original con `201` y no se marca como leído, no se loguea y no se publica por WebSocket.
- **Otro hash:** `422`. Reusar una clave tiene que significar el mismo request.
- **Mismo hash y el mensaje todavía no aparece:** se espera un poco (5 veces 50 ms) por si otro envío está insertando. Si no aparece y la reserva tiene 10 s o menos, es un envío en curso: `409` y el cliente reintenta.
- **La reserva desapareció entre el choque y la lectura** (TTL o carrera): `409`.

Si el insert del mensaje falla o se cancela después de reservar, se borra la reserva para que un reintento válido pueda volver a usarla. Ese borrado está protegido con `asyncio.shield` para que una cancelación no lo corte.

### Reclamo de reservas huérfanas

Una reserva de más de 10 s cuyo mensaje no existe quedó de un envío que murió entre la reserva y el insert. El reintento la borra y vuelve a intentar la reserva y el insert **una sola vez**. Si después del reclamo la clave sigue sin resolverse a un mensaje, responde `409`, así un mensaje que nunca aparece no genera un bucle.

### Borrado condicional por `message_id`

Todo borrado de una reserva filtra también por su `message_id`. Si otra request ya reclamó la clave y creó una reserva nueva, el borrado de una lectura vieja no coincide con nada y no la pisa.

## Alternativas descartadas

- **`client_nonce` en el body del request:** la auditoría proponía un `client_nonce` en el body del request; se usó el header `Idempotency-Key` en su lugar.
- **TTL sobre `messages`:** borraría los mensajes al vencer.

## Consecuencias

- **La idempotencia dura 24 h.** Pasado ese plazo, la misma clave crea un mensaje nuevo.
- **Una escritura más por envío con clave:** la reserva en `idempotency_keys` antes del insert del mensaje. Los envíos sin header no cambian.
- **El cliente decide si el envío es idempotente:** tiene que generar una clave por mensaje y reusarla en cada reintento. El cliente web todavía no la envía en producción: está en `develop` de `discordia-frontend` y se activa cuando llegue a `main`.
- **El `created_at` de un replay viene truncado a milisegundos**, porque se lee de MongoDB, mientras que la respuesta original lo trae con microsegundos.
- **Un reintento puede recibir `409`** si llega mientras el envío original sigue en curso. Es seguro reintentar con la misma clave.
