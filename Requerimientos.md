### LISTADO DE REQUERIMIENTOS 

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Lady Carolina Duque Delgado|Cristopher Soto Viloria|||


Requerimientos Funcionales (RF)
| Nro. | Descripción |
|-|-|
|RF01| Gestión de Perfiles y Roles: El sistema debe permitir administrar usuarios con permisos específicos: Administrador (control total), Barbero (agenda y comisiones) y Cliente (reservas).|
|RF02| Catálogo de Servicios: El sistema debe permitir registrar servicios definiendo: nombre, descripción, duración exacta (para bloqueo de agenda) y precio base.|
|RF03| Gestión de Barberos y Disponibilidad: El sistema debe permitir configurar el horario laboral de cada barbero, incluyendo sus tiempos de descanso y días no laborables. |
|RF04| Motor de Reservas Sincrónico: El sistema debe permitir al cliente elegir servicio, barbero y horario, validando en tiempo real que no existan cruces de citas (doble reserva). |
|RF05| Trazabilidad de Citas: El sistema debe gestionar el flujo de estados de la reserva: Pendiente, Confirmada, En Proceso, Finalizada y Cancelada. |
|RF06| Módulo de Punto de Venta (POS): Al finalizar el servicio, el sistema debe registrar el pago permitiendo múltiples métodos (Efectivo, Tarjeta, Transferencia) y vinculando el servicio al barbero que lo realizó. |
|RF07| Cálculo de Comisiones: El sistema debe calcular automáticamente la ganancia del barbero basada en un porcentaje preconfigurado sobre el valor neto de los servicios realizados. |
|RF08| Historial y Preferencias (CRM): El sistema debe almacenar el historial de servicios de cada cliente para que el barbero pueda consultar preferencias anteriores (tipo de corte, productos usados). |
|RF09| Sistema de Notificaciones: El sistema debe enviar recordatorios automáticos (Email/WhatsApp/Push) al cliente 2 horas antes de su cita y una confirmación inmediata al agendar. |
|RF10| Control de Inventario de Insumos: El sistema debe permitir registrar productos de venta (ceras, aceites) y descontar existencias automáticamente tras cada venta en el POS. |
|RF11| Módulo de Feedback: El sistema debe permitir al cliente calificar al barbero y el servicio recibido una vez la cita cambie al estado "Finalizada". |
|RF12| Tablero de Indicadores (Dashboard): El sistema debe generar reportes visuales de ingresos diarios/mensuales, servicios más solicitados y productividad por barbero. |

Requerimientos No Funcionales (RNF)
| Nro. | Descripción |
|-|-|
|RNF01| Arquitectura Responsiva: La interfaz debe estar optimizada para dispositivos móviles (Mobile First), ya que se prevé que el 90% de las reservas provengan de smartphones.|
|RNF02| Seguridad de Acceso: Las contraseñas deben estar cifradas mediante algoritmos de hash (como BCrypt) y el sistema debe usar tokens de sesión seguros para evitar accesos no autorizados.|
|RNF03| Rendimiento de Agenda: La consulta de disponibilidad de barberos en el calendario no debe tardar más de 1.5 segundos para evitar el abandono del usuario.|
|RNF04| Escalabilidad: El sistema debe estar diseñado para soportar el crecimiento de la base de datos (múltiples sucursales) sin degradar el rendimiento de las consultas.|
|RNF05| Consistencia de Datos: El motor de reservas debe implementar transacciones de base de datos para asegurar que dos personas no puedan reservar el mismo cupo simultáneamente. |