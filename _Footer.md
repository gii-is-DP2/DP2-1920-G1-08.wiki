# Índice 📌
* Miembros del equipo
* Descripción del proyecto.
* Entidades y Diagrama conceptual.
* Planificación temporal.
* Historias de usuario.


## Miembros del grupo G1-08

| Apellidos | Nombre |
| ------------- | ------------- |
| Burdallo Narváez  | Alba  |
| Díaz-Ligüeri Ascaso  | Álvaro  |
| Esteban Castrillo | Álvaro|
| Martín Gómez  | Santiago  |
| Molina Morales| Alejandro|
| Saavedra Gómez | Miguel Emmanuel|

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


## Planificación temporal :clock1:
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
**Pareja encargada**   Álvaro Díaz-Ligüeri y Santiago Martín.
**Entidades**   Propietario
 
| HU-002 | 
| ------------- | 
|**Como** propietario
**quiero** ver las solicitudes de compra de mi vivienda
**para** poder aceptar o rechazar las ofertas de los clientes.
**Escenario positivo** Tras el cliente Pepito Pérez haya efectuado una oferta de 100000€ por una de las viviendas de Álvaro Martín, este ve la oferta y decide rechazarla.
**Escenario negativo** Tras el cliente Pepito Pérez haya efectuado una oferta de 100000€ por una de las viviendas de Álvaro Martín él la acepta y aparece como rechazada.
**Pareja encargada**   Álvaro Díaz-Ligüeri y Santiago Martín.
**Entidades**  Propietario, vivienda y cliente.

| HU-003 | 
| ------------- | 
|**Como** propietario
**quiero** publicar mi vivienda en venta
**para** que los usuarios la vean y puedan comprarla.
**Escenario positivo** El propietario Álvaro Martín publica su vivienda que está situada en la Avda Reina Mercedes nº10 en la planta número 8, en la zona de Heliópolis-Reina Mercedes, con un precio de 150000, dimensiones de 190m2 amueblado, las características de esta vivienda es que un ático amplio con maravillosas vistas. Esta vivienda aparece en las búsquedas de los clientes.
**Escenario negativo** Cuando el cliente Pepito Pérez busca viviendas le aparece la vivienda publicada por Álvaro Martín pero sin alguna de las características.
**Pareja encargada**   Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades**  Propietario, vivienda y cliente.

| HU-004 | 
| ------------- | 
|**Como** propietario
**quiero** añadir comentarios adicionales a mis publicaciones
**para** hacer una descripción mejor de esta.
**Escenario positivo** El propietario Álvaro Martín añade comentarios en su vivienda y estos aparecen en la descripción de la vivienda y es visible por lo demás usuarios.
**Escenario negativo** Tras añadir el propietario Álvaro Martín comentarios descriptivos de su vivienda estos no se muestran todos para el resto de los usuarios.
**Pareja encargada**   Álvaro Díaz-Ligüeri y Santiago Martín
**Entidades**  Propietario y vivienda.

| HU-005 | 
| ------------- | 
|**Como** propietario
**quiero** tener acceso a las valoraciones de las visitas que se han realizado a mis viviendas
**para** tener un Feedback sobre ellas.
**Escenario positivo** Tras una visita se hace una valoración a la que el propietario de la vivienda accede sin ningún problema.
**Escenario negativo** Tras una visita se hace una valoración para que el propietario de la vivienda la vea, pero este no puede acceder a ella porque no tiene permiso
**Pareja encargada**   Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades**  Valoraciones, propietario, vivienda y visita.

| HU-006 | 
| ------------- | 
|**Como** propietario
**quiero** añadir imágenes de mi vivienda
**para** facilitar su venta.
**Escenario positivo** A medida que el propietario publica una vivienda a la web le añado fotos para que esta sea más visible.
**Escenario negativo** El propietario añade las fotos a la vivienda que está publicando, pero estas no les aparecen a los clientes.
**Pareja encargada**   Álvaro Díaz-Ligüeri y Santiago Martín
**Entidades**  Propietario y vivienda.

| HU-007 | 
| ------------- | 
|**Como** cliente ó propietario
**quiero** poder ser también propietario/cliente
**para** vender/comprar viviendas.
**Escenario positivo** : El propietario Álvaro Martín se registra como cliente siendo propietario y ahora tiene el rol de ambos.
**Escenario negativo** El propietario Álvaro Martín al registrarse como cliente pierde su rol de propietario y desaparecen sus viviendas publicadas.
**Pareja encargada**   Álvaro Díaz-Ligüeri y Santiago Martín
**Entidades**  Cliente y propietario.

| HU-008 | 
| ------------- | 
|**Como** cliente
**quiero** hacer una búsqueda por zonas
**para** buscar solo aquellas que me interesan.
**Escenario positivo** : Tras el cliente hacer click en una zona aparecen las viviendas situadas en esta.
**Escenario negativo** Tras el cliente clickar en una zona donde sí hay viviendas sale un error "No existen viviendas en esta zona"
**Pareja encargada**   Alba Burdallo y Alejandro Molina.
**Entidades**  Cliente y vivienda.


| HU-009 | 
| ------------- | 
|**Como** cliente
**quiero** ver un listado de todas las publicaciones recientes
**para** estar al tanto de las nuevas viviendas en venta.
**Escenario positivo** El resultado de la búsqueda con fecha 10/01/2020 muestras las viviendas publicadas posterior a esa fecha.
**Escenario negativo** El resultado de la búsqueda con fecha 10/01/2020 muestras las viviendas publicadas anteriores a esa fecha. 
**Pareja encargada**   Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades**  Cliente y vivienda

| HU-010 | 
| ------------- | 
|**Como** cliente
**quiero** hacer una búsqueda por rangos de precio
**para** escoger la que más se ajusta a mi presupuesto.
**Escenario positivo** :  El cliente hace una búsqueda en la que el precio debe oscilar entre 150000 y 200000.
**Escenario negativo** Las viviendas mostradas tienen un precio mayor a 200000.
**Pareja encargada**  Alba Burdallo y Alejandro Molina.
**Entidades**  Cliente y vivienda.







