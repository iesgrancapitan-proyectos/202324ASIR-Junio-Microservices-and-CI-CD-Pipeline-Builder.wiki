## Manual de Usuario
Con la solución ya implementada, el usuario podría aumentar y deplegar tantos contenedores como queramos de cada microservicio, para evitar cuellos de botella.

Para aumentar o disminuir el número de estos, tendremos que entrar en el IDE de Cloud9 y en la terminal, dar la siguiente orden.

```
aws ecs update-service --cluster microservices-serverlesscluster --service customer-microservice --desired-count 3
```
![Manual 1](imagenes/manual1.png)

Con esta orden, escalaremos los contenedores a 3 en el microservicio del cliente, por lo que el último número indicará cuantos contenedores desplegar del microservicio.

También podremos modificar los microservicios o solamente 1, esto se realiza al final del manual de despliegue, pero simplemente habría que hacer los cambios en Cloud 9, en el respectivo microservicio, actualizar los archivos en el repositorio y la invocación se invocará automáticamente.


