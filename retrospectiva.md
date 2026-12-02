# Retrospectiva final — Discordia

## Contexto

Desde fines de agosto de 2026, cuando armamos el backlog, hasta la entrega final del 4 de diciembre, el grupo 6 construyó Discordia, una app de chat tipo Discord con servidores, canales de texto y de voz, notificaciones y backoffice de administración. El código se reparte en siete repositorios, más un repo `root` que los agrupa como submódulos y un repo `documentacion` con las decisiones, los diagramas y los informes de pruebas.

| Repositorio | Rol | Tecnología |
| --- | --- | --- |
| `discordia-frontend` | Cliente para web y APK | Expo / React Native |
| `discordia-backoffice` | Panel de administración | Expo web |
| `gateway` | Entrada única de la API, CORS, autenticación y límites | KrakenD |
| `microservicio-autenticacion` | Registro, login (incluido Google), recuperación de contraseña, perfil y presencia | FastAPI, PostgreSQL |
| `microservicio-servidores` | Servidores, roles, permisos, invitaciones y canales | FastAPI, PostgreSQL |
| `microservicio-mensajes` | Mensajes, no leídos, menciones y notificaciones | FastAPI, MongoDB |
| `microservicio-canales-de-voz` | Salas de voz | Go, LiveKit, sin base de datos |
| `documentacion` | Decisiones, diagramas e informes de pruebas | ADRs, diagramas C4, bitácora e informes · Markdown |

Los servicios se comunican por HTTP detrás del gateway y por eventos en un bus Redis Streams con outbox. Cada repositorio tiene su CI en GitHub Actions. Cada servicio escribe logs en JSON con un `request_id` y envía trazas con OpenTelemetry a Grafana Cloud, así se puede seguir un pedido a través de todos los servicios que toca. Los servicios corren en Render (plan gratuito), la voz usa LiveKit Cloud y el cliente también se distribuye como APK. Cada historia de usuario atravesaba cliente, gateway y uno o más servicios.

## Desafíos técnicos

Cuatro restricciones, de la infraestructura y de las herramientas, marcaron las decisiones técnicas más importantes del proyecto.

| Desafío | Qué pasaba | Cómo lo resolvimos |
| --- | --- | --- |
| Voz en tiempo real | Render no acepta UDP, que el audio necesita | LiveKit Cloud transporta el audio; nuestro servicio decide quién puede entrar y LiveKit es la fuente de verdad de las salas |
| WebSocket | KrakenD CE no hace proxy de WebSocket | El cliente pide un ticket de un solo uso por el gateway y abre el WebSocket directo contra el servicio |
| Consistencia | Una sola acción afecta a tres servicios | Outbox en cada emisor, bus Redis Streams y eventos idempotentes |
| Plan gratuito | Render duerme los servicios tras 15 minutos sin actividad y el primer pedido tarda de 30 a 60 segundos | Al abrirse, la app despierta los servicios pegándole directo a sus health checks y avisa "Estamos despertando el servidor", porque Render no los despierta si el pedido viene del gateway. Además, el gateway carga el JWKS al arrancar y los clientes reintentan ante fallas transitorias de autenticación |

## Qué salió bien

Lo que más nos sirvió fue dejar por escrito las decisiones y los contratos antes de que los servicios crecieran.

- **Decisiones registradas.** Las de arquitectura quedaron como ADRs (bus de eventos con Redis Streams, LiveKit para la voz, consulta síncrona a servidores, voz sin base de datos, resiliencia, tiempo real por tickets y revocación al banear). Las menores viven en una carpeta `agents/` por repo, así no se reabrió la misma discusión cada vez que alguien tocaba el código.
- **Contrato primero.** El servicio de voz parte de un `openapi.yaml`, genera servidor y tipos con oapi-codegen, y el CI verifica que el código generado coincida con el contrato.
- **Seguridad pensada desde el diseño.** Descartamos Firebase y construimos autenticación propia porque la cátedra exigía contraseñas hasheadas, rol dentro del JWT y tokens de recuperación guardados hasheados en nuestra base. Además usamos un secreto interno distinto por microservicio, sin valor por defecto en el código.
- **Resiliencia entre servicios.** Voz y mensajes consultan a servidores con timeouts, reintentos acotados y circuit breaker, y fallan cerrado: ante la duda no dejan pasar.
- **Trabajo por ramas y PRs.** Los cambios entran por pull request y cada repo corre su CI en GitHub Actions.
- **Comunicación del grupo.** Nos comunicamos por Discord y WhatsApp, con alguna reunión por Meet, lo que nos permitió coordinar cambios que cruzaban varios repositorios y resolver dudas sin esperar.
- **Reuniones semanales con los correctores.** Tuvimos una instancia fija cada semana. Al principio fueron una guía y después sirvieron para validar lo que habíamos hecho. En las primeras semanas, cuando estábamos más perdidos, sus recomendaciones nos ayudaron a seguir avanzando: empezar por Servidores, que es la base de canales, mensajería, voz y roles, y tener en cuenta los límites del plan gratuito de Render.
- **Organización de la cátedra.** El enunciado trajo lineamientos técnicos y la documentación a entregar bien definidos, y las historias de usuario venían con criterios de aceptación, así que sabíamos qué se esperaba y cuándo una historia estaba terminada.
- **Seguimiento de tareas.** Usamos GitHub Projects, con las tareas obligatorias y las optativas diferenciadas, para ver siempre qué faltaba.
- **Alcance completo.** Cerramos las 32 historias obligatorias y sumamos 145 puntos de optativas, con foco en voz (llamadas privadas, video y compartir pantalla), moderación y backoffice.
- **Rendimiento medido, no supuesto.** Probamos la mensajería con k6: con 100 usuarios chateando a la vez, el p95 de enviar y leer fue de unos 55 ms y la entrega en vivo de 52 ms, sin errores ni mensajes perdidos.
- **Tests que realmente detectan errores.** El mutation testing en mensajes detectó el 83,9 % de los mutantes, y el CI corre lint y tests en cada PR.
- **Todo desplegado con presupuesto cero.** El sistema completo corre en la nube con planes gratuitos, y cada merge a main se despliega solo: los servicios solo si el CI pasa, la web, el backoffice y la APK.
- **Entorno de prueba en cada cambio.** Cada cambio del frontend genera una web de prueba con su propio link, para revisarlo antes de pasarlo a producción.
- **Un chat que no pierde mensajes.** El backend soporta envío idempotente y, al reconectarse, la app recupera los mensajes que llegaron durante el corte.
- **Requisitos no funcionales cerrados.** Rate limit por IP y por cuenta, vencimiento de una hora del token de recupero, validación de las imágenes subidas, accesibilidad y guías de usuario de la app y del backoffice.
- **Variedad técnica real.** Python y Go, PostgreSQL, MongoDB y un servicio sin base de datos: cumplimos la consigna de usar lenguajes distintos sin forzarla.

## Qué salió mal

Gran parte del trabajo se concentró hacia el final, cuando había que integrar las piezas, sumar las optativas y desplegar.

- **Gateway y configuración.** La config de KrakenD se hornea en la imagen, así que cada ruta nueva exige reconstruir el contenedor. El timeout global arrancó en 3 s y hubo que subirlo a 15 s porque las respuestas lentas (por ejemplo bcrypt en login) terminaban en 500. El rate limit pasó de por endpoint a por IP del cliente. Los logins rechazados después de cada arranque en frío del gateway se resolvieron cargando el JWKS al arrancar.
- **Retrabajo en autenticación.** Empezamos con Firebase y lo reemplazamos después por autenticación propia, con el costo de reescribir la validación de JWT en el gateway. El cambio dejó una autenticación propia con firma RS256 y JWKS, que cumple los requisitos de seguridad del enunciado.
- **Arreglos tardíos.** Fueron frecuentes los commits de tipo `fix` en el cliente web y en el gateway. Muchos aparecieron al integrar piezas que se habían desarrollado por separado. Para detectarlos antes, sumamos al CI de los frontends el chequeo de tipos en cada push y en cada PR.
- **Integración entre repos.** Una historia típica cruzaba servidores, mensajes, gateway y cliente, con un PR por repo y un orden obligatorio. Los merges de `develop` dejaron conflictos en archivos compartidos, y los submódulos de `root` exigen actualizar punteros a mano. Para integrar más rápido armamos el repo `root`, un entorno local con Docker Compose y un README con el setup local en cada repo.
- **Convenciones tardías.** El flujo de git y el formato de commits siguieron como decisión pendiente (D8) cuando ya había mucho código escrito; hoy conviven mensajes en español e inglés y estilos distintos por repo.
- **Pruebas de integración.** Cada servicio tiene sus tests, pero las pruebas que recorren varios servicios juntos quedaron pendientes; las validamos a mano en cada integración.
- **Entorno local.** Levantar todo exige sincronizar secretos entre `.env` de varios servicios y los orígenes de CORS del gateway. No hay usuarios de prueba precargados, y un origen mal configurado se ve en el navegador como un error de CORS, aunque la causa sea otra. Ya existe Docker Compose y el setup en cada README; lo que falta es generar los `.env` y los usuarios de prueba automáticamente.

La coordinación fue buena. Cuando alguien iba más atrasado hubo que arreglar merges, pero fueron detalles menores.

## Aprendizajes

En un sistema distribuido, los acuerdos entre servicios cuestan menos si se escriben temprano que si se descubren al integrar.

- Un contrato OpenAPI compartido evita que cliente, gateway y servicios interpreten distinto un mismo endpoint, por ejemplo qué headers necesita un `PUT` con cuerpo JSON para atravesar el gateway.
- Conviene definir el modelo de roles y permisos antes de las reglas de autorización. El gateway arrancó con "solo JWT válido" y `TODO(seguridad)` explícitos: la deuda intencional y visible funcionó, pero hubo que pagarla después.
- Diseñar para el fallo desde el principio (timeouts, reintentos acotados, circuit breaker, fallar cerrado) es más barato que agregarlo tras el primer incidente.
- Fijar versiones (KrakenD en `2.6`, nunca `latest`) y separar secretos por servicio redujo sorpresas y limitó el daño posible de una filtración.
- Las decisiones por escrito, con el motivo y las alternativas descartadas, ahorran discusiones y ayudan a quien se suma tarde al repo.
- Cada historia de usuario toca varios repos, así que pensar el orden de integración (servicio, gateway, cliente) es parte del diseño de la historia.
- Medir antes de suponer: las pruebas de carga con k6 nos mostraron dónde estaba el límite del sistema antes de que lo encontrara un usuario, y permitieron probar una mejora con números (correr servidores con varios procesos bajó el p95 del envío de 889 a 112 ms con 200 usuarios).

En general trabajamos muy bien como grupo. Los correctores nos recomendaron seguir el orden de dependencias del enunciado, y empezar por Servidores, la base de todo lo demás, ordenó el avance.

## Qué haríamos distinto

Si empezáramos de nuevo, cerrar las reglas de trabajo y tener algo integrado de punta a punta en las primeras semanas sería lo primero.

- **Esqueleto integrado desde la semana 1.** Un flujo mínimo cliente, gateway y un servicio habría revelado antes los problemas de timeouts, CORS y headers, que aparecieron recién en la etapa de más carga. Desplegarlo en Render desde el inicio habría mostrado antes que no acepta UDP y que el plan gratuito duerme los servicios.
- **Convenciones el primer día.** Elegir flujo de git, formato y idioma de commits y plantilla de PR antes de escribir código, en vez de dejarlo como decisión pendiente.
- **Ritmo parejo.** Repartir las historias a lo largo de todo el proyecto, con entregas intermedias verificables.
- **Entorno local reproducible.** Un `make up` que genere los `.env`, los secretos compartidos, los orígenes de CORS y usuarios de prueba (por ejemplo, dos cuentas para probar menciones y notificaciones).
- **Configuración del gateway montada en desarrollo.** Evitar reconstruir la imagen por cada ruta nueva.
- **Autenticación propia desde el inicio.** Leer primero los lineamientos de seguridad del enunciado habría evitado el desvío por Firebase.
- **Extender las pruebas de contrato.** Ya verificamos en CI el contrato de voz y el formato de los eventos; lo que haríamos es llevar esas pruebas a todos los servicios y al gateway, para detectar diferencias en el CI en lugar de al probar a mano.

## Cierre

En poco más de tres meses pasamos de un backlog de 81 historias a una plataforma completa, desplegada y usable en la web y en Android: todas las historias obligatorias, 145 puntos de optativas, cuatro microservicios en dos lenguajes y 17 decisiones de arquitectura documentadas. Los problemas que encontramos fueron sobre todo de integración y de tiempos, y nos dejan una forma de trabajar más clara para el próximo proyecto: acordar contratos y convenciones temprano, integrar de punta a punta desde el principio y diseñar para el fallo desde el primer día.
