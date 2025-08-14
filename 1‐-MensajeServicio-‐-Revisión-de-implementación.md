# Revisión de implementación : Servicio de mensajes (estilo twitter)

**El servicio esta corriendo en mi cuenta personal de AWS.**

**DNS del load balancer**: http://mensajelb-1718382583.us-east-1.elb.amazonaws.com/ (publico)

** Actualmente con 0 instancias para evitar costos (14 de agosto)**

**Repositorios: **
* https://github.com/alejandrojprado/mensajeServicio (repositorio del servicio en golang)
* https://github.com/alejandrojprado/mensajeCDK (repositorio de la infraestructura  del servicio en CDK/ts)
* https://github.com/alejandrojprado/mensajeServicioIntegrationTest (repositorio de los test de integración del servicio, solo contiene test básico)

## Situación actual 

Se requiere un nuevo servicio de mensajes. 

## Propuesta


Se propone el desarrollo de un servicio en Golang que permita cumplir con los requerimientos, que pueda ser evolutivo y enfocado en alta demanda de lecturas 

NOTA: Para este POC se omitiran varias funcionalidades , manteniendo solamente las funciones principales mencionadas en la descripcion de este ejercicio tecnico


### Opción 1: AWS Lambda + API Gateway
Ventajas:
Serverless: sin necesidad de administrar servidores o clústers.


Desventajas:
Tiempo de cold start puede afectar la latencia (Muy importante para el tipo de servicio requerido, ya que apunta a respuestas en tiempo real y alta demanda y disponibilidad)


Mayor complejidad si se necesitan múltiples endpoints o middlewares personalizados.


Dificultad para integrar observabilidad avanzada (tracing distribuido, métricas personalizadas sin configuración adicional).



### Opción 2: ECS (Fargate) + Application Load Balancer
Ventajas:


*Escalabilidad automática horizontal con ECS Service Autoscaling, arquitectura probada para grandes cantidades de request y alta disponibilidad.


*Fácil de integrar con herramientas de observabilidad (OpenTelemetry, logs personalizados).


*Golang corre nativamente con excelente performance.


*Arquitectura preparada para futuras migraciones a NLB, WAF, o dominios personalizados.


Desventajas:
*Mayor costo


*Infraestructura más compleja que Lambda.


*Requiere pipeline de CI/CD para deploys  automatico.

### Opción 3: ECS (Fargate) + Application Load Balancer + Lambda para efectuar el armado del timeline
Ventajas:


*Opcion que integra las dos anteriores delegando responsabilidades en lambdas, con ejecución por detección de eventos implementada en la infraestructura


Desventajas:
*Mayor costo


Infraestructura más compleja que las das anteriores.


Requiere pipeline de CI/CD para deploys  automatico.

**Elección Final: ECS + ALB (Opcion 2)**
Se eligió implementar el servicio en Fargate (ECS) detrás de un Application Load Balancer. Las razones principales son:

* El servicio está pensado para tener alto tráfico y baja latencia, donde Lambda podría no ser óptimo.


*Se necesita un comportamiento constante (sin cold starts) y mayor control sobre el runtime.

*La solución es fácilmente escalable y más compatible con una solucion evolutiva  (Redis, dominio personalizado, serpacion de responsabilidades en microservicios, etc).

## Arquitectura
### Componentes:

*ECS Fargate.


*Base de datos: Amazon DynamoDB.


*Balanceador: Application Load Balancer.


*Logs y Monitoreo: Amazon CloudWatch.

<img width="606" height="413" alt="Screenshot 2025-08-07 at 19 13 13" src="https://github.com/user-attachments/assets/a8db69ca-43fd-4229-9653-220f59b628a2" />


## Funcionalidades omitidas en este POC
### Autenticación
Este POC no implementa autenticación. Todos los endpoints están públicos para facilitar pruebas. A futuro se puede implementar autenticación evaluando AuthToken recibidos como header o autenticación a través de red o firewall 

### CRUD de Usuarios
Sea asume que la creacion y validacion de usuarios se implementa en otro servicio 

### Conectividad
Durante el POC, el servicio estará disponible mediante el DNS público del Application Load Balancer En un futuro se puede utilizar un Dominio Personalizado para generar un HostedZone en 53 y un aliasRecord al load balancer del servicio.

### Networking y Seguridad
Para este POC no se ha implementado ningún tipo de seguridad. Y el servicio está expuesto directamente al mundo usando el DNS público.

Esto se debe modificar utilizando métodos de seguridad como VPC endpoints para conexión interna o  Firewall como WAF para filtrar y limitar las llamadas al servicio


