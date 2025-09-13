|Escenario|Fuente|Estímulo|Ambiente|Artefacto|Respuesta|Medida|
|-|-|-|-|-|-|-|
|Rendimiento en picos de carga|Ciudadanos (usuarios concurrentes)|5.000 usuarios consultan simultáneamente el estado de sus trámites|Producción, horario pico (día de pagos de impuestos)|API de consultas, base de datos de trámites y sistema de caché|El sistema balancea carga y autoescala para responder sin bloquear usuarios|95% de respuestas ≤ 2s, tasa de error ≤ 0.5%|

|Escenario|Fuente|Estímulo|Ambiente|Artefacto|Respuesta|Medida|
|-|-|-|-|-|-|-|
|Seguridad y privacidad|Usuario autenticado|Intenta acceder a un trámite que pertenece a otra persona|Producción|API Gateway, servicio de trámites y módulo de autorización|El sistema rechaza la solicitud (403), registra auditoría y no expone datos sensibles|100% de intentos no autorizados bloqueados y registrados en < 200ms|

|Escenario|Fuente|Estímulo|Ambiente|Artefacto|Respuesta|Medida|
|-|-|-|-|-|-|-|
|Modificabilidad/Evolución|Alcaldía|Solicitud de agregar nuevo servicio de pagos en línea|Desarrollo y despliegue en sprint normal|Frontend, backend modular, base de datos|Se incorpora el nuevo módulo de pagos sin modificar los servicios existentes, con API versionada|Implementación en ≤ 2 sprints, cobertura de pruebas ≥ 60%, cero downtime en despliegue|
