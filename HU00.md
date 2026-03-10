### LISTADO DE HISTORIAS DE USUARIO 

***
| Nro. | Nombre | Descripción | Requerimiento | Responsable | Prioridad |
|-|-|-|-|-|-|
| HU01 | Gestión de usuarios | Como administrador quiero crear, modificar o desactivar usuarios para controlar quién accede al sistema | RF01 | Administrador | Alta |
| HU02 | Asignación de roles | Como administrador quiero asignar roles a los usuarios para controlar sus permisos dentro del sistema | RF01, RF02 | Administrador | Alta |
| HU03 | Autenticación de usuarios | Como usuario quiero iniciar sesión con usuario y contraseña para acceder al sistema de forma segura | RF03 | Usuario | Alta |
| HU04 | Registro de solicitud de pago | Como solicitante quiero registrar una solicitud de pago ingresando los datos requeridos para iniciar el proceso de aprobación | RF04 | Solicitante | Alta |
| HU05 | Validación de datos obligatorios | Como sistema quiero validar que todos los campos obligatorios estén completos antes de registrar una solicitud | RF04 | Sistema | Alta |
| HU06 | Registro de anticipo de OC | Como solicitante quiero registrar anticipos asociados a una orden de compra para que posteriormente se descuenten del pago final | RF05 | Solicitante | Media |
| HU07 | Clasificación automática de aprobación | Como sistema quiero clasificar la solicitud en nivel 1 o nivel 2 según el monto para definir el flujo de aprobación | RF06 | Sistema | Alta |
| HU08 | Aprobación nivel 1 | Como aprobador nivel 1 quiero aprobar o rechazar solicitudes para controlar los pagos de acuerdo con mi nivel de autorización | RF07 | Aprobador Nivel 1 | Alta |
| HU09 | Aprobación nivel 2 | Como aprobador nivel 2 quiero aprobar o rechazar solicitudes que superan el monto del primer nivel | RF07 | Aprobador Nivel 2 | Alta |
| HU10 | Cálculo automático de impuestos | Como sistema quiero calcular automáticamente IVA, ICA, retención en la fuente y reteIVA para pagos de factura de proveedor | RF08 | Sistema | Alta |
| HU11 | Revisión de impuestos | Como usuario de contabilidad quiero revisar y aprobar los impuestos calculados antes de que la solicitud continúe a aprobación | RF09 | Contabilidad | Alta |
| HU12 | Configuración de impuestos | Como usuario de contabilidad quiero configurar los porcentajes de impuestos para mantener actualizados los cálculos del sistema | RF09 | Contabilidad | Media |
| HU13 | Cruce de anticipos | Como sistema quiero descontar automáticamente los anticipos registrados en una orden de compra del valor total de la factura | RF10 | Sistema | Alta |
| HU14 | Validación de saldo de OC | Como sistema quiero validar que el pago no supere el saldo pendiente de la orden de compra | RF11 | Sistema | Alta |
| HU15 | Validación de fondos | Como tesorería quiero verificar que existan fondos disponibles antes de ejecutar el pago | RF12 | Tesorería | Alta |
| HU16 | Detección de solicitudes duplicadas | Como sistema quiero advertir si existe una solicitud similar para evitar pagos duplicados | RF13 | Sistema | Media |
| HU17 | Gestión de estados | Como sistema quiero actualizar el estado de cada solicitud durante el proceso para conocer su avance | RF14 | Sistema | Alta |
| HU18 | Registro de causa de rechazo | Como aprobador quiero registrar la causa del rechazo de una solicitud para mantener trazabilidad del proceso | RF15 | Aprobador | Media |
| HU19 | Consulta de solicitudes | Como usuario quiero consultar las solicitudes registradas y su estado actual | RF16 | Usuario | Alta |
| HU20 | Visualización de trazabilidad | Como usuario quiero ver el historial de cambios de estado de cada solicitud | RF16 | Usuario | Media |
| HU21 | Reporte de solicitudes rechazadas | Como usuario de tesorería quiero ver reportes de solicitudes rechazadas por causa para generar indicadores de gestión | RF17 | Tesorería | Media |
| HU22 | Historial de acciones | Como sistema quiero registrar todas las acciones realizadas sobre cada solicitud para garantizar trazabilidad | RF18 | Sistema | Alta |
| HU23 | Notificación de cambios de estado | Como usuario quiero recibir notificaciones cuando una solicitud cambie de estado o requiera mi aprobación | RF19 | Sistema | Media |
