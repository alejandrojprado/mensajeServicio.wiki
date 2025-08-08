## Github action

El repositorio cuenta con un workflow de github BuildAndPush.yml.
El github action buildAndPush.yml consiste en 2 etapas:

### Build y test 
El primer paso hace build de la aplicacion y ejecuta los test unitarios 

### Docker image y push

El Segundo paso genera una imagen de docker multistage y una vez armada la almacena en repositorio ECR

## CodePipeline 

El pipeline consiste de 4 pasos:

<img width="1560" height="423" alt="Screenshot 2025-08-07 at 21 29 58" src="https://github.com/user-attachments/assets/a84c40d1-83b8-4a83-a7d9-b3689b357bb9" />


### Source

Detecta el las imágenes enviadas al repositorio ECR del servicio

### Build

En realidad en este paso no se hace el build, solo se genera el archivo imageDefinitions.yml que se necesita para el deploy

### Deploy

Se hace el deploy al servicio de ECS

### Test

Se ejecutan los test de Integración 