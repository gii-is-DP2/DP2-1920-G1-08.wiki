# Índice 📌
* Descripción del proyecto.
* Entidades y Diagrama conceptual.
* Planificación temporal.
* Historias de usuario.


## Descripción 📋

Inmocasa es una aplicación de una inmobiliaria en la que las personas se pueden registrar tanto como propietario para poner sus viviendas a la venta, como cliente para poder comprar alguna de las viviendas que están siendo ofertadas. La aplicación permitirá que haya contacto entre ambas personas por si quieren concertar una cita previa para poder ver la propiedad y poder valorar o no su compra.

## Entidades

1. 	Mensaje
2.	Usuario (cliente, propietario, administrador)
3.	Visita
4.	Compra
5.	Vivienda
6.	Habitación

## Diagrama conceptual

![](https://github.com/gii-is-DP2/DP2-1920-G1-08/blob/master/modelo-conceptual.jpeg)


## Planificación temporal
El desarrollo del proyecto se va a dividir en 4 sprints. Teniendo en cuenta que el primer sprint es de preparación de entornos y planificación, los siguientes sprints serían: 

*	**Sprint 1**. Empezará el día 3 de marzo y acabará el día 30 de marzo.
En este sprint se van a realizar las historias de usuario core, los más importantes del aplicativo. Estas serían: HU-001,3, 6,7, 9, 10, 11, 13-20. Además de realizar el desarrollo de estas, se deberá realizar las pruebas unitarias de dichas historias de usuarios. La ejecución de dichas pruebas deberá estar automatizado a través de Travis CI.

*	**Sprint 2**. Empezará el día 31 de marzo y acabará el día 11 de mayo.
En este sprint se añadirán las historias de usuario 2, 4 y 5. Se añadirán las pruebas unitarias relativas a estas tres historias de usuarios y se realizarán las pruebas de integración relativas a todas las HU implementadas hasta la fecha. Además, deberán estar implementadas el 85% de las pruebas de interfaz.

*	**Sprint 3**. Empezará el día 12 de mayo y acabará el día 5 de junio.
Para este último sprint deberán realizarse las dos últimas historias de usuario y sus pruebas respectivamente. 

## Historias de usuario


| HU-001 | 
| ------------- | 
|**Como** propietario
**quiero** poder registrarme en la página web
**para** dar de alta mi propiedad en venta.
**Escenario positivo** El propietario se registra con DNI 12345678A, nombre Álvaro, apellidos Martín Molina, género otro, teléfono 698754123, fecha nacimiento 10/10/1990, email alvmarmol, contraseña inmocasa y sin ser inmobiliaria.
**Escenario negativo** El propietario se puede registrar a pesar de que la contraseña no cumple los requisitos.
**Pareja encargada**   Álvaro Díaz-Ligüeri y Santiago Martín
**Entidades**   Propietario
 | 


| HU-002 | 
| ------------- | 
|
**Como** propietario
**quiero** ver las solicitudes de compra de mi vivienda
**para** poder aceptar o rechazar las ofertas de los clientes.
**Escenario positivo** Tras el cliente Pepito Pérez haya efectuado una oferta de 100000€ por una de las viviendas de Álvaro Martín, este ve la oferta y decide rechazarla.
**Escenario negativo** Tras el cliente Pepito Pérez haya efectuado una oferta de 100000€ por una de las viviendas de Álvaro Martín él la acepta y aparece como rechazada.
**Pareja encargada** Álvaro Díaz-Ligüeri y Santiago Martín
**Entidades** propietario, vivienda y cliente.
|


