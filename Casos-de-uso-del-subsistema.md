

| **Código de Requisito**      | **CU-01 Adquisición Automatizada de Seguros**                                                                                                                                                                  |
|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivo asociado**        | OBJ-01 Diseñar y desarrollar una plataforma automatizada utilizando blockchain y contratos inteligentes para la adquisición de seguros descentralizados. |
| **Requisitos asociados**     | RF-01 Creación de póliza<br>RF-02 Consulta de pólizas activas<br>RF-03 Modificación de póliza                                                                                                                    |
| **Descripción**              | El sistema permitirá a los clientes adquirir seguros de forma descentralizada, registrando las pólizas en la blockchain y permitiendo su consulta y modificación.                                                 |
| **Datos específicos**        | - Detalles de la póliza<br>- Fecha de adquisición<br>- Condiciones de la póliza<br>- Registro en blockchain<br>- Historial de modificaciones                                 |
| **Intervalo temporal**       | presente y futuro                                                                                                                                                                                              |
| **Estabilidad**              | alta                                                                                                                                                                                                          |
| **Comentarios**              | Ninguno                                                                                                                                                                                                       |
| **Precondición**             | El cliente está registrado en el sistema y tiene acceso a una cuenta verificada.                                                                                                                              |
| **Secuencia normal**         | - **Paso 1**: El cliente selecciona el tipo de seguro y condiciones deseadas.<br>- **Paso 2**: El sistema registra la póliza en la blockchain y proporciona un comprobante.<br>- **Paso 3**: La póliza queda disponible para consulta y futuras modificaciones. |
| **Postcondición**            | La póliza se almacena en el sistema y se actualiza en la blockchain.                                                                                                                                           |
| **Excepciones**              | - **Paso 2**: Si el sistema detecta un error en la blockchain, la operación se cancela y se informa al cliente.                                                                                              |
| **Rendimiento**              | Cada adquisición de póliza debe completarse en menos de 5 segundos.                                                                                                                                            |
| **Frecuencia esperada**      | 50 veces/día                                                                                                                                                                                                  |
| **Comentarios**              | Durante períodos de alta demanda, se espera un incremento en la frecuencia de adquisiciones.                                                                                                                  |



| **Código de Requisito**      | **CU-02 Registro de Clientes con Identificación Digital**                                                                                                                                                     |
|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivo asociado**        | OBJ-02 Implementar un sistema de registro de clientes que utilice identificaciones digitales verificables basadas en blockchain.                                                                              |
| **Requisitos asociados**     | RF-04 Verificación de identidad digital<br>RF-05 Almacenamiento seguro de datos personales                                                                                                                     |
| **Descripción**              | El sistema registrará a los clientes con identificaciones digitales verificables y almacenará de forma segura sus datos personales en la blockchain.                                                            |
| **Datos específicos**        | - Identificación digital del cliente<br>- Fecha de registro<br>- Estado de verificación<br>- Datos personales                                                                                                  |
| **Intervalo temporal**       | presente                                                                                                                                                                                                      |
| **Estabilidad**              | alta                                                                                                                                                                                                          |
| **Comentarios**              | Ninguno                                                                                                                                                                                                       |
| **Precondición**             | El cliente debe proporcionar una identificación digital válida y los datos requeridos.                                                                                                                        |
| **Secuencia normal**         | - **Paso 1**: El cliente accede al sistema y proporciona su identificación digital.<br>- **Paso 2**: El sistema verifica la identidad y registra los datos en la blockchain.<br>- **Paso 3**: Se confirma el registro y se notifica al cliente. |
| **Postcondición**            | El cliente queda registrado en el sistema con una identificación digital verificable.                                                                                                                          |
| **Excepciones**              | - **Paso 2**: Si la identificación digital no es válida, el sistema rechaza el registro y solicita información adicional.                                                                                    |
| **Rendimiento**              | La verificación y registro deben completarse en menos de 3 segundos.                                                                                                                                          |
| **Frecuencia esperada**      | 20 veces/día                                                                                                                                                                                                  |
| **Comentarios**              | Durante el lanzamiento del sistema, se espera un aumento en la frecuencia de registros.                                                                                                                       |



| **Código de Requisito**      | **CU-03 Validación y Activación de Pólizas de Seguro**                                                                                                                                                       |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivo asociado**        | OBJ-03 Desarrollar un mecanismo automatizado de validación y activación de pólizas de seguro.                                                                                                                |
| **Requisitos asociados**     | RF-06 Validación de condiciones de la póliza<br>RF-07 Activación automática de póliza                                                                                                                         |
| **Descripción**              | El sistema valida las condiciones de la póliza y, si se cumplen, activa automáticamente la póliza para el cliente.                                                                                           |
| **Datos específicos**        | - Condiciones de la póliza<br>- Fecha de activación<br>- Estado de validación                                                                                                                                |
| **Intervalo temporal**       | presente                                                                                                                                                                                                      |
| **Estabilidad**              | alta                                                                                                                                                                                                         |
| **Comentarios**              | Ninguno                                                                                                                                                                                                      |
| **Precondición**             | La póliza debe estar registrada y sus condiciones deben cumplir los criterios establecidos.                                                                                                                  |
| **Secuencia normal**         | - **Paso 1**: El sistema revisa las condiciones de la póliza.<br>- **Paso 2**: Si las condiciones son válidas, el sistema activa la póliza.<br>- **Paso 3**: El cliente es notificado de la activación. |
| **Postcondición**            | La póliza queda activada en el sistema.                                                                                                                                                                      |
| **Excepciones**              | - **Paso 2**: Si las condiciones no se cumplen, el sistema rechaza la activación y notifica al cliente.                                                                                                     |
| **Rendimiento**              | La validación y activación deben completarse en menos de 2 segundos.                                                                                                                                         |
| **Frecuencia esperada**      | 100 veces/semana                                                                                                                                                                                             |
| **Comentarios**              | Durante eventos promocionales, puede haber un aumento en la frecuencia de activaciones.                                                                                                                     |



| **Código de Requisito**      | **CU-04 Monitoreo de Pólizas en Tiempo Real**                                                                                                                                                                 |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivo asociado**        | OBJ-04 Incluir un módulo de monitoreo continuo de pólizas.                                                                                                                                                    |
| **Requisitos asociados**     | RF-08 Visualización del estado de la póliza<br>RF-09 Alertas de cambios importantes                                                                                                                           |
| **Descripción**              | El sistema permite a los usuarios monitorear el estado y las condiciones de sus pólizas en tiempo real y recibir alertas sobre cambios significativos.                                                         |
| **Datos específicos**        | - Estado actual de la póliza<br>- Historial de cambios<br>- Alertas generadas                                                                                                                                 |
| **Intervalo temporal**       | pasado y presente                                                                                                                                                                                             |
| **Estabilidad**              | media                                                                                                                                                                                                         |
| **Comentarios**              | Ninguno                                                                                                                                                                                                       |
| **Precondición**             | La póliza debe estar activa y el cliente debe estar suscrito al servicio de alertas.                                                                                                                          |
| **Secuencia normal**         | - **Paso 1**: El sistema muestra el estado de la póliza al cliente.<br>- **Paso 2**: El sistema envía alertas en caso de cambios importantes.<br>- **Paso 3**: El cliente visualiza las alertas y realiza acciones si es necesario. |
| **Postcondición**            | El cliente está al tanto de los cambios en su póliza.                                                                                                                                                         |
| **Excepciones**              | - **Paso 2**: Si no es posible generar alertas en tiempo real, se notificará al cliente de forma manual.                                                                                                     |
| **Rendimiento**              | La actualización de estado debe reflejarse en menos de 1 segundo.                                                                                                                                             |
| **Frecuencia esperada**      | Continuamente                                                                                                                                                                                                 |
| **Comentarios**              | El monitoreo continuo garantiza que los usuarios estén al tanto de los cambios críticos.                                                                                                                     |


| **Código de Requisito**  | **CU-05 Pago de Primas de Seguro**                                                                                           |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Objetivo asociado**    | OBJ-05 Crear un sistema descentralizado de pagos para las primas del seguro.                                                  |
| **Requisitos asociados** | RF-10 Registro de transacciones<br>RF-11 Confirmación de pago                                                                 |
| **Descripción**          | El sistema permite a los usuarios realizar pagos de primas de forma descentralizada, registrando las transacciones y confirmando los pagos realizados. |
| **Datos específicos**    | - Detalles de la transacción<br>- Fecha de pago<br>- Estado de confirmación                                                   |
| **Intervalo temporal**   | presente                                                                                                                      |
| **Estabilidad**          | alta                                                                                                                          |
| **Comentarios**          | Ninguno                                                                                                                       |
| **Precondición**         | El cliente debe tener fondos disponibles en su cuenta o billetera digital.                                                   |
| **Secuencia normal**     | - **Paso 1**: El cliente inicia el pago de la prima desde su billetera digital.<br>- **Paso 2**: El sistema confirma el pago y lo registra en blockchain.<br>- **Paso 3**: Se notifica al cliente de la confirmación de pago. |
| **Postcondición**        | La prima queda pagada y registrada en el sistema descentralizado.                                                             |
| **Excepciones**          | - **Paso 2**: Si no hay fondos suficientes, el pago se rechaza y se notifica al cliente.                                    |
| **Rendimiento**          | Cada transacción debe completarse en menos de 5 segundos.                                                                     |
| **Frecuencia esperada**  | 200 veces/mes                                                                                                                 |
| **Comentarios**          | La frecuencia de pago aumentará en las fechas de vencimiento de primas.                                                      |


| **Código de Requisito**      | **CU-06 Auditoría Automática de Pólizas**                                                                                                                                                                     |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivo asociado**        | OBJ-06 Desarrollar un sistema de auditoría automática para verificar el cumplimiento de las condiciones de las pólizas y generar reportes transparentes.                                                      |
| **Requisitos asociados**     | RF-23 Auditoría de póliza<br>RF-24 Verificación de cumplimiento de condiciones<br>RF-25 Generación de reportes de auditoría<br>RF-26 Acceso seguro a los reportes                                             |
| **Descripción**              | El sistema audita automáticamente las condiciones de las pólizas, generando reportes accesibles para clientes y aseguradoras y asegurando la transparencia del proceso.                                         |
| **Datos específicos**        | - Condiciones de la póliza revisadas<br>- Fecha y hora de cada auditoría realizada<br>- Resultados de la auditoría                                                                                           |
| **Intervalo temporal**       | pasado y presente                                                                                                                                                                                             |
| **Estabilidad**              | alta                                                                                                                                                                                                         |
| **Comentarios**              | Ninguno                                                                                                                                                                                                       |
| **Precondición**             | Existen pólizas activas y el proceso de auditoría está configurado para ejecutarse automáticamente.                                                                                                           |
| **Secuencia normal**         | - **Paso 1**: El sistema inicia el proceso de auditoría.<br>- **Paso 2**: Verifica cada condición de la póliza.<br>- **Paso 3**: Genera un reporte con el estado de cumplimiento y lo almacena. |
| **Postcondición**            | Reportes de auditoría accesibles para clientes y aseguradoras.                                                                                                                                               |
| **Excepciones**              | - **Paso 2**: Si no se puede acceder a una condición de la póliza, se notifica al Administrador del Sistema.                                                                                                 |
| **Rendimiento**              | Cada auditoría debe completarse en menos de 10 segundos.                                                                                                                                                     |
| **Frecuencia esperada**      | Diario                                                                                                                                                                                                       |
| **Comentarios**              | La frecuencia de auditorías podría aumentar en periodos de cierre trimestral.                                                                                                                               |

