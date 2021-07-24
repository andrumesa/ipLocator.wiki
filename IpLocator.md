
1. Dada una dirección IP, encontrar el país al que pertenece y mostrar:
a. El nombre y código ISO del país
b. Moneda local y su cotización actual en dólares o euros.
2. Ban/Blacklist de una IP: marcar la ip en una lista negra no permitiéndole consultar el
la información del punto 1.


La aplicación deberá hacer un uso racional de las APIs, evitando hacer llamadas
innecesarias.
La aplicación no deberá perder su estado ante un shutdown.

## Configuracion:
1) En el archivo de propiedades  (.. src/main/resources/application.properties) en la linea 5 configurar el token de Fixer de acuerdo al sitio https://fixer.io/

2) En el archivo de propiedades configurar los parametros de baneo de ips

ban.hits=2
ban.limitTime=3000 

si se reciben mas de 2 (ban.hits) invocaciones del servicio con la misma ip en 3 segundos (3000ms ban.limitTime) se banea la ip

## Instalacion
mvn clean package
docker build --tag=iplocator:latest .


despliegue desde docker compose

## Test:

## Arquitectura
![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/ipLocator.png)

[![test ](http://i3.ytimg.com/vi/TcTSqhpm80Y/hqdefault.jpg)](https://www.youtube.com/watch?v=TcTSqhpm80Y&t=151s)

