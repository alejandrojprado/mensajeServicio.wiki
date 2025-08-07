# Estructura del codigo
## Arquitectura del POC

<img width="746" height="795" alt="Screenshot 2025-08-07 at 19 03 00" src="https://github.com/user-attachments/assets/29e76eff-8f79-4187-867f-f89a03e58e81" />

* components/: Servicios de infraestructura (config, database, logger, metrics)
* message-api/: Lógica de negocio organizada por capas (controller, model, service, web)
* /: Configuración del proyecto (main.go, go.mod, Dockerfile)

Este POC no implementa estrictamente un modelo de arquitectura. En vez de eso podríamos decir que es una mezcla entre "Layer" y "MVC" que la encuentro util para microservicios, basado en experiencia personal 

## Características
El proyecto utiliza Chi como router HTTP, DynamoDB como base de datos NoSQL, y CloudWatch para métricas.


# Base de datos

## Base de Datos y Modelo de Datos

El sistema utiliza AWS DynamoDB como base de datos no relacional, implementando un modelo de datos distribuido, Ddb tine muchos beneficios como fácil y rápido escalado, alta disponibilidad, copias de seguridad automáticas y la posibilidad de usar indices secundarios para simplificar el acceso a datos.

Se crearon tres tablas principales, con el fin de facilitar el desacoplamiento en próximas etapas de desarrollo.
Las tablas son:

* Messages: Almacena los mensajes de los usuarios con estructura simple (ID, UserID, Content, CreatedAt)
* Follows (con GSI): Gestiona las relaciones de seguimiento entre usuarios (FollowerID, FollowingID, CreatedAt)
* Timeline: Mantiene el feed personalizado de cada usuario con referencias a mensajes de usuarios seguidos
