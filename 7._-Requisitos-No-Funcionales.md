

| **Código de Requisito** | **Requisito No Funcional**                                                                                                         |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **RNF-01**              | **Copias de seguridad**                                                                                                           |
| **Objetivos asociados** | OBJ-02 Protección de datos de clientes y aseguradoras, OBJ-06 Auditoría automática                                                |
| **Requisitos asociados**| RF-23 Auditoría de póliza, RF-25 Generación de reportes de auditoría                                                              |
| **Descripción**         | El sistema deberá incluir un mecanismo de copias de seguridad de todos los datos almacenados, especialmente los históricos de pólizas y reportes de auditoría.             |
| **Comentarios**         | Copias de seguridad programadas semanalmente para preservar datos en blockchain y acceso seguro.                                  |
| **RNF-02**              | **Escalabilidad del sistema**                                                                                                     |
| **Objetivos asociados** | OBJ-05 Sistema de pagos descentralizado, OBJ-03 Gestión descentralizada de pólizas                                               |
| **Requisitos asociados**| RF-11 Confirmación de pago, RF-16 Registro y acceso a pólizas                                                                     |
| **Descripción**         | El sistema deberá soportar la escalabilidad para manejar hasta 10,000 usuarios concurrentes, garantizando su desempeño en picos de carga. |
| **Comentarios**         | Arquitectura modular y distribuida para añadir recursos de forma ágil en momentos de alta demanda.                               |
| **RNF-03**              | **Portabilidad**                                                                                                                  |
| **Objetivos asociados** | OBJ-03 Gestión descentralizada de pólizas, OBJ-04 Optimización del procesamiento de reclamos                                     |
| **Requisitos asociados**| RF-16 Registro y acceso a pólizas, RF-18 Procesamiento de reclamos                                                                |
| **Descripción**         | El sistema deberá ser portable en múltiples plataformas y compatible con distintas redes blockchain como Ethereum y Hyperledger.  |
| **Comentarios**         | Portabilidad requerida para asegurar la operabilidad en redes compatibles y futuras actualizaciones.                             |
| **RNF-04**              | **Seguridad y cifrado de datos**                                                                                                  |
| **Objetivos asociados** | OBJ-02 Protección de datos de clientes y aseguradoras, OBJ-01 Cumplimiento normativo                                             |
| **Requisitos asociados**| RF-08 Cifrado de datos de clientes                                                                                                |
| **Descripción**         | Los datos confidenciales deberán estar cifrados en tránsito y en almacenamiento, cumpliendo con normativas de protección de datos. |
| **Comentarios**         | Implementación de cifrado AES-256 para datos en almacenamiento y TLS para la transmisión segura de información.                  |
| **RNF-05**              | **Disponibilidad**                                                                                                                |
| **Objetivos asociados** | OBJ-05 Sistema de pagos descentralizado, OBJ-06 Auditoría automática                                                              |
| **Requisitos asociados**| RF-10 Registro de transacciones, RF-23 Auditoría de póliza                                                                        |
| **Descripción**         | El sistema deberá asegurar una disponibilidad continua, operando al menos el 99.5% del tiempo para soportar operaciones y auditorías ininterrumpidas. |
| **Comentarios**         | Mecanismos de redundancia y recuperación para garantizar alta disponibilidad.                                                     |
| **RNF-06**              | **Facilidad de uso e interacción**                                                                                                |
| **Objetivos asociados** | OBJ-01 Cumplimiento normativo, OBJ-04 Optimización del procesamiento de reclamos                                                 |
| **Requisitos asociados**| RF-02 Interfaz de usuario, RF-18 Procesamiento de reclamos                                                                       |
| **Descripción**         | El sistema deberá proporcionar una interfaz intuitiva y fácil de usar para que clientes y aseguradoras gestionen pólizas y reclamos. |
| **Comentarios**         | Se recomienda realizar pruebas de usabilidad con usuarios finales para mejorar la experiencia de interacción.                    |

