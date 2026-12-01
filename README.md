# GA-TL-03: Diseño y documentación del API REST con OpenAPI 3

- **Estudiante:** Washington German Apunte Pazmiño
- **Materia:** Aplicaciones Distribuidas, UTEQ
- **Modalidad:** Individual
- **Proyecto:** Sistema de Registro de Eventos Interculturales (SREI)

## Propósito

En este taller voy a diseñar y documentar el API REST de `servicio-eventos`, uno de los microservicios del SREI, con un contrato OpenAPI 3 (`openapi.yaml`). Ese archivo describe las rutas, los datos que recibe y devuelve cada una y los errores posibles, y así quien programa el servidor y quien lo consume trabajan con la misma definición. En el taller no se programa el backend: voy a entregar el contrato, la captura de validación, la colección de Postman y un documento corto en LaTeX. Después usaré ese contrato para implementar el API en la PE-U2 y documentarlo en la entrega 2 del PFC (TA-PFC-E2).

## Microservicio documentado

`servicio-eventos` atiende el proceso de propuestas y eventos interculturales. El docente prepara un borrador y, al enviarlo, se crea una propuesta en estado PENDIENTE. El coordinador la revisa y la aprueba o la rechaza. Rechazar exige una observación, y el docente puede corregir la propuesta y reenviarla. Los estudiantes ven en el muro solo los eventos aprobados. Sin embargo, este contrato no incluye operaciones para editar un borrador ni para reenviar una propuesta rechazada: si se repite `POST /api/v1/propuestas` con el mismo borrador, el API devuelve la propuesta existente y no abre otra revisión. Por eso, corregir y reenviar queda fuera del alcance de este contrato.

Propuestas y eventos van en el mismo servicio porque forman parte de un mismo proceso. Así el envío se guarda en una sola transacción. Las cuentas de usuario y las inscripciones quedan en otros servicios (`servicio-usuarios` y `servicio-consulta`).

El flujo descrito sale del diseño FORM-TL-02. Es un diseño, y el repositorio del equipo no lo da por implementado por completo.