# Desplegar Client con Docker
El cliente de auditoría tiene la posibilidad de desplegarse directamente con Docker. Para ello debemos seguir las siguientes instrucciones.

```
sudo docker build --tag=clientread .
sudo docker run -p 8100:80 clientread
```


# Desplegar Client sin Docker

Una vez realizados correctamente los pasos indicados en los prerrequisitos se deberá ejecutar el siguiente comando para levantar el Client-Read:

```
ionic serve
```


## Test

Para comprobar que se ha levantado correctamente se pueden ejecutar una serie de test unitarios mediante la orden:

```node
ng test
```