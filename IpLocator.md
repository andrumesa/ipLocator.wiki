##  Funcionalidades

![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/funcionalidades.gif)

El componente permite
1. Dada una dirección IP, encuentra el país al que pertenece y muestra:
a. El nombre y código ISO del país
b. Moneda local y su cotización actual en dólares o euros.
2. Ban/Blacklist de una IP: marca las ip en una lista negra no permitiéndole consultar el
la información del 1.

## Configuracion
![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/configuracion.jpeg)
1) En el archivo de propiedades  (.. src/main/resources/application.properties) en la linea 5 configurar el token de Fixer de acuerdo al sitio https://fixer.io/
* fixer.token=putFixerTokenHere

2) En el archivo de propiedades configurar los parametros de baneo de ips; por ejemplo si se reciben mas de 2 (ban.hits) invocaciones del servicio con la misma ip en 3 segundos (3000ms ban.limitTime) se banea la ip

* ban.hits=2
* ban.limitTime=3000 

## Instalacion

![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/instalacion.gif)

desde la raiz del proyecto (./ipLocator)
1. correr en la consola `mvn clean package`
2. copiar el jar ./target/ipLocator-0.0.1-SNAPSHOT.jar
3. navegar a ./src/main/docker
4. pegar el jar ipLocator-0.0.1-SNAPSHOT.jar
5. correr en la consola `docker build --tag=iplocator:latest .`
6. correr en la consola `docker-compose up`


## Documentacion técnica

![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/documentacion%20tecnica.gif)

### Requerimientos no funcionales
* **La aplicación hace uso racional de las APIs, evitando hacer llamadas innecesarias a los apis externos:** se incorporo un patron cadena de responsabilidad para realizar el procesamiento de cada llamado de los apis externos, de manera que si falla el llamado de un api, termina el flujo de procesamiento evitando hacer el llamado de los apis siguientes.
* se cargo la data de "paises y tipos de moneda" en base de datos ,para evitar un llamado a un api externo.debido a que esta informacion no es muy cambiante 
* adicionalmente el baneo  de la ip bloquea el llamado de los apis externos.
* **La aplicación no pierde su estado ante un shutdown.**: en el carge inicial lee de la base de datos las ip previamente baneadas, adicionalmente se expone un  api get (/bannedIp) enb el cual se puede revisar las ip's baneadas
### Arquitectura

* La aplicacion utiliza dos contenedores integrados mediante Docker compose los cuales son:

1. Contenedor de base de datos postgres 
2. Contenedor de aplicacion Iplocator basado en springBoot

 ![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/components%20deploy.png)

[ver docker-compose scripts](https://github.com/andrumesa/ipLocator/blob/master/src/main/docker/docker-compose.yml)

### Arquitectura del componente

![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/componente.gif)

* El componente requeire para su funcionamiento la base de datos  que almacena las ip baneadas y la lista de paises con los tipos de moneda por pais
* Adicionalmente requiere  los servicios externos de http://data.fixer.io/api/latest para recuperar las tazas de cambio, y https://api.ip2country.info/ip? para recuperar la localizacion geográfica de las ip's.
* Por otra parte el componente expone 3 servicios , de los cuales el mas importante ṕermite recuperar la informacion  de localizacion geografica y informacion de tazas de cambio en euros y dolares para la localizacion de la ip consultada
* Adicionalmente expone un servicio para recuperar las ipBaneadas (almacenadas en la base de datos).
* el tercer servicio provee la informacion de los tipos de moneda por pais .  
* es de resaltar que se pueden agregar facilmente tantos manejadores  (LocatorHandler) como se necesiten  a la cadena de responsabilidad para agregar informacion al response de la consulta por Ip.

![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/components.png)

### Peticiones de servicios

***

#### 1 IpInfo

* METODO:POST
* URL:http://localhost:8080/ipInfo
* BODY: `{
  "ip": "5.2.69.50",
  "content": "!"
}`  , la propiedad content en este momento no tiene ninguna funcionalidad
* RESPONSE: `{
  "ip": "5.2.69.50",
  "content": "!",
  "isoCountryCode": "NL",
  "countryName": "Netherlands",
  "baseCurrency": "EUR",
  "date": "2021-07-25T03:31:06.893+00:00",
  "rates": {
    "USD": 1.17713,
    "EUR": 1.0
  },
  "result": true,
  "message": "=>ACCEPTED:Country info retrieved=>ACCEPTED:currency Info retrieved=>ACCEPTED:Rates info retrieved"
}`
#### Peticiones de ejemplo
*  peticion exitosa :+1:

Request:
`{`
  `"ip": "51.15.235.211",`
  `"content": "!"`
`}`

Respose:
`{
  "ip": "51.15.235.211",
  "content": "!",
  "isoCountryCode": "FR",
  "countryName": "France",
  "baseCurrency": "EUR",
  "date": "2021-07-25T03:40:43.414+00:00",
  "rates": {
    "USD": 1.17713,
    "EUR": 1.0
  },
  "result": true,
  "message": "=>ACCEPTED:Country info retrieved=>ACCEPTED:currency Info retrieved=>ACCEPTED:Rates info retrieved"
}`

*  Peticion fallida por acceso gratutito al servicio que recupera tazas de cambio  :

Request:
`{`
  `"ip": "190.156.140.46",`
  `"content": "!"`
`}`

Respose:
`{"ip":"190.156.140.46","content":"!","isoCountryCode":"CO","countryName":"Colombia","baseCurrency":"COP","date":"2021-07-24T19:01:42.222+00:00","rates":null,"result":false,"message":"=>ACCEPTED:Country info retrieved=>ACCEPTED:currency Info retrieved=>FAILED:Can not retrieve Rates info base_currency_access_restricted"}`

*  Peticion fallida por ip baneada: :no_good:

Request:
`{
  "ip": "23.129.64.132",
  "content": "!"
}`

Respose:
`{
  "ip": "23.129.64.132",
  "content": "!",
  "isoCountryCode": null,
  "countryName": null,
  "baseCurrency": null,
  "date": null,
  "rates": null,
  "result": false,
  "message": "=>TOO_MANY_REQUESTS:too many request with this ip"
}`

*  Peticion fallida por mala ip o no encontrada :thumbsdown:

Request:
`{
  "ip": "5.2.69.D",
  "content": "!"
}`

Respose:
`{
  "ip": "5.2.69.D",
  "content": "!",
  "isoCountryCode": null,
  "countryName": null,
  "baseCurrency": null,
  "date": "2021-07-24T20:00:21.017+00:00",
  "rates": null,
  "result": false,
  "message": "=>FAILED:Can not retrieve Country Info,this ip is not valid"
}`


***


#### 2 bannedIp

* METODO:GET
* URL:http://localhost:8080/bannedIp
* RESPONSE: `[
  {
    "idIp": 1,
    "ip": "23.129.64.132"
  }
]`


***


#### 3 currencyByCountry

* METODO:GET
* URL:http://localhost:8080/currencyByCountry
* RESPONSE: `[
  {
    "idCur": 1,
    "country": "New Zealand",
    "countryCode": "NZ",
    "currency": "New Zealand Dollars",
    "code": "NZD"
  },
  {
    "idCur": 2,
    "country": "Cook Islands",
    "countryCode": "CK",
    "currency": "New Zealand Dollars",
    "code": "NZD"
  },
  {
    "idCur": 3,
    "country": "Niue",
    "countryCode": "NU",
    "currency": "New Zealand Dollars",
    "code": "NZD"
  },
  {
    "idCur": 4,
    "country": "Pitcairn",
    "countryCode": "PN",
    "currency": "New Zealand Dollars",
    "code": "NZD"
  },
  {
    "idCur": 5,
    "country": "Tokelau",
    "countryCode": "TK",
    "currency": "New Zealand Dollars",
    "code": "NZD"
  } . . .]`


***


### Test:
![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/pruebas.gif)

Se agrego una prueba funcional en:
![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/funcional.png)

https://github.com/andrumesa/ipLocator/blob/master/src/test/java/com/andrumes/ipLocator/controller/IpInfoControllerTest.java

para validar el funcionamiento del componente

#### Pruebas de carga

![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/carga.gif)

![](https://github.com/andrumesa/ipLocator/blob/master/src/main/resources/static/images/loadtest.png)

[![test ](http://i3.ytimg.com/vi/TcTSqhpm80Y/hqdefault.jpg)](https://www.youtube.com/watch?v=TcTSqhpm80Y&t=151s)

