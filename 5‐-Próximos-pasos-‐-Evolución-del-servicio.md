La arquitectura actual fue seleccionada por la facilidad de continuar con el desarrollo del servicio de forma evolutiva . 

### Desacople de la funcionalidad timeline a otro microservicio . 

Suponiendo que timeline sera la funcionalidad mas usada de la aplicación, podemos desacoplarlo del servicio actual. esto nos daria la posibilidad de escalar solamente los recursos relacionado a esta función. Una posible solución se puede ver en el siguiente diagrama de arquitectura, utilizando colas de mensajes para comunicar los eventos entre los servicios 

![2phase](https://github.com/user-attachments/assets/17b8c4b0-f6fb-42d5-b35d-d1c8b7a6c8ad)


### Cache

La implementación de una cache en memoria, como Redis, tambien puede mejorar la performance para este servicio , donde se espera gran cantidad de lecturas. Por ejemplo, para usuarios que tiene muchos seguidores. Para esto podemos agregar un cluster de AWS ElasticChace como se muestra en el siguiente diagrama

![phase3 (1)](https://github.com/user-attachments/assets/0de315f6-8457-4c0b-b7dd-25d7fbcb4372)
