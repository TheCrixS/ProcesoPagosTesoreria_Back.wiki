### LISTADO DE REQUERIMIENTOS 



***

|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |

|-|-|-|-|

|Lady Carolina Duque Delgado|Cristopher Soto Viloria|||





Requerimientos Funcionales (RF)

| Nro. | Descripción |

|-|-|

|RF01| El sistema debe permitir al administrador crear, modificar, activar o desactivar usuarios que tendrán acceso a la aplicación. Para cada usuario se debe registrar como mínimo la siguiente información: Nombre del usuario, Correo electrónico, Nombre de usuario (login), Contraseña, Rol o nivel de permisos dentro del sistema. |

|RF02| El sistema debe restringir el acceso a las funcionalidades de acuerdo con el rol del usuario. Los roles iniciales del sistema serán:  Solicitante: puede registrar solicitudes de pago. Contabilidad: es responsable de revisar que los impuestos y retenciones asociados a la solicitud de pago sean correctos antes de continuar con el proceso de aprobación. Aprobador Nivel 1: puede revisar y aprobar o rechazar solicitudes dentro de su nivel. Aprobador Nivel 2: puede aprobar o rechazar solicitudes que requieran un segundo nivel de autorización. Tesorería: puede validar fondos y ejecutar pagos. Administrador: puede gestionar usuarios y configuraciones del sistema. |

|RF03| El sistema debe permitir a los usuarios autenticarse mediante un nombre de usuario y contraseña para acceder a las funcionalidades del sistema. El acceso a las funcionalidades estará determinado por el rol asignado al usuario. |

|RF04| El sistema debe permitir a un usuario solicitante registrar una solicitud de pago ingresando la siguiente información obligatoria: Beneficiario o Tercero (cliente, proveedor o empleado), Número de documento del tercero, Nombre o Razón Social del tercero, monto a pagar, Concepto de pago (anticipo orden de compra, pago factura de proveedor, nómina, viático, liquidación de contrato entre otros), Número de cuenta, Tipo de Cuenta, Nombre del banco. El sistema debe validar que todos los campos de la solicitud estén completos antes de permitir su registro. |

|RF05| En el caso de que el concepto de pago sea anticipo orden de compra, el sistema debe validar el número de la orden de compra y el porcentaje del a pagar anticipadamente. El sistema debe registrar el valor del anticipo asociado a la orden de compra para que posteriormente pueda ser descontado en el pago de la factura correspondiente. |

|RF06| El sistema debe clasificar automáticamente la solicitud en Nivel 1 o Nivel 2 según el monto registrado. Por lo anterior el sistema debe permitir definir los montos permitidos en cada nivel. |

|RF07| El sistema debe permitir a los usuarios aprobadores aprobar o rechazar las solicitudes de pago asignadas a su nivel de aprobación. |

|RF08| Para los pagos correspondientes a factura de proveedor,el sistema debe solicitar obligatoriamente el número de la orden de compra. En estos casos el sistema debe calcular automáticamente los impuestos aplicables. Los impuestos que el sistema debe calcular incluyen: IVA (Impuesto al Valor Agregado), ICA (Impuesto de Industria y Comercio), Retención en la fuente, Retención de IVA. El sistema debe mostrar el valor calculado de cada impuesto dentro del detalle de la solicitud de pago. |

|RF09| El sistema debe permitir a un usuario con rol de Contabilidad revisar los impuestos calculados para cada solicitud de pago y aprobarlos o solicitar correcciones antes de que la solicitud continúe al proceso de aprobación. La solicitud no podrá continuar al siguiente paso del proceso hasta que los impuestos hayan sido revisados y aprobados por el área de contabilidad. El sistema debe permitir definir o configurar los porcentajes de impuestos aplicables para IVA, ICA, retención en la fuente y retención de IVA. |

|RF10| Cuando una factura esté asociada a una Orden de Compra, el sistema debe identificar los anticipos registrados para esa Orden de Compra y descontarlos automáticamente del valor total a pagar. |

|RF11| El sistema debe validar que el monto final de la solicitud de pago no exceda el valor pendiente de pago de la Orden de Compra, considerando los anticipos previamente registrados. |

|RF12| Antes de autorizar el pago, el sistema debe permitir al usuario de tesorería validar si existen fondos disponibles para realizar el pago. |

|RF13| El sistema debe verificar si existe una solicitud registrada previamente con el mismo proveedor, monto y concepto de pago, y advertir al usuario sobre posible duplicidad. |

|RF14| El sistema debe gestionar los estados de la solicitud durante el proceso, incluyendo: Registrada, En revisión contable, En Aprobación nivel 1, En aprobación nivel 2, Aprobada, Rechazada, Lista para pago, Pago ejecutado. |

|RF15| Cuando una solicitud sea rechazada, el sistema debe permitir registrar la causa del rechazo seleccionando una de las siguientes opciones: Datos incompletos, Fondos insuficientes, Solicitud duplicada, Error en datos bancarios, Error en alguno de los impuestos. |

|RF16| El sistema debe permitir a los usuarios consultar las solicitudes de pago registradas y visualizar su estado actual y trazabilidad con fecha y estado. |

|RF17| El sistema debe generar un reporte que muestre la cantidad de solicitudes rechazadas clasificadas por causa en un periodo determinado. |

|RF18| El sistema debe registrar un historial de acciones realizadas sobre cada solicitud, incluyendo: usuario que realizó la acción, fecha y hora, acción realizada (registro, aprobación, rechazo, pago), para llevar la trazabilidad del proceso. |

|RF19| El sistema debe notificar a los usuarios cuando una solicitud cambie de estado o requiera su aprobación. Ejemplos: cuándo contabilidad debe revisar impuestos, cuando un aprobador debe aprobar, cuando una solicitud es rechazada, cuando un pago fue ejecutado, Las notificaciones pueden ser mostradas dentro del sistema o enviadas por correo electrónico. |





Requerimientos No Funcionales (RNF)

| Nro. | Descripción |

|-|-|

|RNF01| El sistema debe ser accesible desde cualquier navegador moderno, sin necesidad de instalar software adicional. Esto facilita su uso desde diferentes dispositivos y ubicaciones.|

|RNF02| Además de la autenticación, el sistema debe garantizar que cada usuario solo pueda acceder a las funciones permitidas por su rol. Esto protege la información sensible y evita acciones indebidas.|

|RNF03| Los datos almacenados deben mantenerse íntegros y consistentes, incluso en casos de fallos o concurrencia de usuarios. Se recomienda implementar transacciones y validaciones en la base de datos.|

|RNF04| Las operaciones normales (registro, consulta, aprobación) deben ejecutarse en menos de 3 segundos para garantizar una experiencia de usuario fluida. Esto implica optimización en consultas y procesos internos.|

|RNF05| El desarrollo debe gestionarse mediante control de versiones en GitHub, lo que asegura trazabilidad, colaboración y control de cambios en el código. |

|RNF06| Los reportes generados deben ser fáciles de interpretar por los usuarios, con gráficos o tablas que resuman la información de manera visual y comprensible. |

|RNF07| Las contraseñas de los usuarios deben almacenarse de forma cifrada en la base de datos para garantizar la seguridad de la información. |