| **Código de Requisito**  | **Información sobre el sistema de seguros**                        |
|--------------------------|-------------------------------------------------------------------|
| **Objetivo asociado**    | OBJ-01 Diseñar y desarrollar una plataforma automatizada utilizando tecnología blockchain y contratos inteligentes para la adquisición de seguros descentralizados. |
| **Requisitos asociados** | RF-01 Registro de cliente<br>RF-02 Registro de transacciones<br>RF-03 Activación de póliza<br>RF-04 Monitoreo de la póliza |
| **Descripción**          | La plataforma deberá almacenar y gestionar toda la información referente al registro de clientes, las transacciones y la activación de pólizas. Debe permitir la monitorización continua del estado de cada póliza. |
| **Datos específicos**    | - Identificación del cliente<br>- Información de la póliza (tipo, fecha de inicio y fin, cobertura, etc.)<br>- Transacciones asociadas a la póliza<br>- Estado de la póliza (activa, inactiva, en proceso)<br>- Eventos y cambios importantes relacionados con la póliza |
| **Intervalo temporal**   | pasado y presente |
| **Estabilidad**          | alta |
| **Comentarios**          | ninguno |
| **Código de Requisito**  | **Información sobre clientes y su registro**                    |
|--------------------------|-----------------------------------------------------------------|
| **Objetivo asociado**    | OBJ-02 Implementar un sistema de registro de clientes que utilice identificaciones digitales verificables basadas en blockchain, garantizando la seguridad y privacidad de los datos personales. |
| **Requisitos asociados** | RF-06 Registro de cliente<br>RF-07 Autenticación del cliente<br>RF-08 Verificación de identidad<br>RF-09 Modificación de datos del cliente<br>RF-12 Eliminación de cliente |
| **Descripción**          | El sistema deberá almacenar la información necesaria para el registro de clientes en la plataforma de seguros, asegurando la verificación de identidad y la protección de la privacidad mediante tecnología blockchain. |
| **Datos específicos**    | - Identificación única del cliente (basada en blockchain)<br>- Nombre completo<br>- Fecha de nacimiento<br>- Documento de identidad<br>- Dirección<br>- Información de contacto<br>- Historial de transacciones y accesos |
| **Intervalo temporal**   | solo presente |
| **Estabilidad**          | alta |
| **Comentarios**          | Ninguno |
| **Código de Requisito**  | **Información sobre pólizas de seguro y validación**           |
|--------------------------|-----------------------------------------------------------------|
| **Objetivo asociado**    | OBJ-03 Desarrollar un mecanismo automatizado de validación y activación de pólizas de seguro, mediante contratos inteligentes, reduciendo la intervención manual y los tiempos de procesamiento. |
| **Requisitos asociados** | RF-10 Validación de póliza<br>RF-11 Activación de póliza<br>RF-13 Suspensión de póliza<br>RF-14 Revisión automática de condiciones |
| **Descripción**          | El sistema deberá validar y activar pólizas de forma automática a través de contratos inteligentes, asegurando que las condiciones de cada póliza se cumplan sin intervención humana. |
| **Datos específicos**    | - Número de póliza<br>- Tipo de póliza y cobertura<br>- Fecha de inicio y fin<br>- Estado actual de la póliza (activa, suspendida, en revisión)<br>- Registro de eventos y cambios en la póliza |
| **Intervalo temporal**   | pasado y presente |
| **Estabilidad**          | alta |
| **Comentarios**          | Ninguno |
| **Código de Requisito**  | **Información sobre auditoría automática de pólizas**         |
|--------------------------|----------------------------------------------------------------|
| **Objetivo asociado**    | OBJ-06 Desarrollar un sistema de auditoría automática para verificar el cumplimiento de las condiciones de las pólizas y generar reportes transparentes accesibles tanto para clientes como para las aseguradoras. |
| **Requisitos asociados** | RF-23 Auditoría de póliza<br>RF-24 Verificación de cumplimiento de condiciones<br>RF-25 Generación de reportes de auditoría<br>RF-26 Acceso seguro a los reportes |
| **Descripción**          | El sistema deberá auditar automáticamente las condiciones de las pólizas, generando reportes accesibles tanto para clientes como aseguradoras, y asegurando que el proceso sea transparente y seguro. |
| **Datos específicos**    | - Condiciones de la póliza revisadas<br>- Fecha y hora de cada auditoría realizada<br>- Resultados de la auditoría (cumple o no cumple)<br>- Reporte generado para clientes y aseguradoras<br>- Historial de auditorías |
| **Intervalo temporal**   | pasado y presente |
| **Estabilidad**          | alta |
| **Comentarios**          | Ninguno |