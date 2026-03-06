### LISTADO DE REQUERIMIENTOS 

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Lady Carolina Duque Delgado|Cristopher Soto Viloria|||


Requerimientos Funcionales (RF)
| Nro. | Descripción |
|-|-|
|RF01| El sistema debe permitir que los usuarios ingresen solicitudes de pago mediante un formulario estructurado. Este formulario debe incluir campos obligatorios como: nombre del solicitante, monto, concepto del pago, beneficiario y fecha. Además, debe garantizar que la información quede almacenada en una base de datos segura y que se genere un identificador único para cada solicitud. |
|RF02| Antes de registrar la solicitud, el sistema debe verificar que todos los campos requeridos estén completos. Esto evita inconsistencias y asegura que no se procesen solicitudes incompletas. Se recomienda implementar mensajes de error claros para guiar al usuario en la corrección.|
|RF03| El sistema debe aplicar reglas de negocio para clasificar las solicitudes en niveles (ej. Nivel 1: montos bajos, Nivel 2: montos altos). Esta clasificación permitirá definir flujos de aprobación diferenciados según el riesgo o impacto financiero.|
|RF04| Dependiendo del nivel asignado, la solicitud debe pasar por diferentes responsables de aprobación. Por ejemplo, solicitudes de Nivel 1 pueden ser aprobadas por un analista, mientras que las de Nivel 2 requieren autorización de un gerente. El sistema debe registrar quién aprueba o rechaza cada solicitud. |
|RF05| Antes de autorizar el pago, el sistema debe consultar la disponibilidad presupuestal o de caja. Si no existen fondos suficientes, la solicitud debe ser rechazada automáticamente con la causa correspondiente.|
|RF06| El sistema debe identificar solicitudes repetidas (mismo beneficiario, monto y concepto en un periodo corto) para evitar pagos indebidos. Se recomienda implementar reglas de comparación y alertas automáticas. |
|RF07| Antes de ejecutar el pago, el sistema debe verificar que los datos bancarios del beneficiario (número de cuenta, tipo de cuenta, banco) sean válidos y estén registrados correctamente. Esto reduce errores en transferencias.|
|RF08| Cada solicitud debe tener un ciclo de vida con estados definidos: registrada, en revisión, aprobada, rechazada, en proceso de pago, pagada. El sistema debe actualizar el estado automáticamente según las acciones realizadas.|
|RF09| Cuando una solicitud sea rechazada, el sistema debe obligar al aprobador a seleccionar o escribir la causa específica (ej. datos incompletos, fondos insuficientes, error bancario). Esto permite trazabilidad y análisis posterior.|
|RF10| Los usuarios deben poder consultar en cualquier momento el estado de sus solicitudes mediante un buscador o panel de seguimiento. Esto mejora la transparencia y reduce la necesidad de comunicaciones manuales.|
|RF11| El sistema debe generar reportes que muestren la cantidad de solicitudes rechazadas, clasificadas por causa. Estos reportes apoyan la gestión administrativa y permiten identificar patrones de error o problemas recurrentes. |
|RF12| El sistema debe implementar un mecanismo de autenticación y autorización basado en roles (ej. usuario solicitante, analista, gerente, tesorero). Cada rol tendrá permisos específicos para registrar, aprobar, consultar o generar reportes. |


Requerimientos No Funcionales (RNF)
| Nro. | Descripción |
|-|-|
|RNF01| El sistema debe ser accesible desde cualquier navegador moderno, sin necesidad de instalar software adicional. Esto facilita su uso desde diferentes dispositivos y ubicaciones.|
|RNF02| Además de la autenticación, el sistema debe garantizar que cada usuario solo pueda acceder a las funciones permitidas por su rol. Esto protege la información sensible y evita acciones indebidas.|
|RNF03| Los datos almacenados deben mantenerse íntegros y consistentes, incluso en casos de fallos o concurrencia de usuarios. Se recomienda implementar transacciones y validaciones en la base de datos.|
|RNF04| Las operaciones normales (registro, consulta, aprobación) deben ejecutarse en menos de 3 segundos para garantizar una experiencia de usuario fluida. Esto implica optimización en consultas y procesos internos.|
|RNF05| El desarrollo debe gestionarse mediante control de versiones en GitHub, lo que asegura trazabilidad, colaboración y control de cambios en el código. |
|RNF06| Los reportes generados deben ser fáciles de interpretar por los usuarios, con gráficos o tablas que resuman la información de manera visual y comprensible. |
