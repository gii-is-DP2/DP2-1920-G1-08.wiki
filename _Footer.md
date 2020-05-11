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

![](https://github.com/gii-is-DP2/DP2-1920-G1-08/blob/develop/UML%20DP2.png)


## Planificación temporal :clock1:
El desarrollo del proyecto se va a dividir en 4 sprints. Teniendo en cuenta que el primer sprint es de preparación de entornos y planificación, los siguientes sprints serían: 

*	**Sprint 1**. Empezará el día 3 de marzo y acabará el día 30 de marzo.
En este sprint se van a realizar las historias de usuario core, los más importantes del aplicativo. Estas serían: HU-002, 3, 9, 10, 11, 13, 14, 15, 18, 19, 20. Además de realizar el desarrollo de estas, se deberá realizar las pruebas unitarias de dichas historias de usuarios. La ejecución de dichas pruebas deberá estar automatizado a través de Travis CI.

*	**Sprint 2**. Empezará el día 31 de marzo y acabará el día 11 de mayo.
En este sprint se añadirán las historias de usuario 1, 4, 7, 8, 11, 12, 17, 21, 22, 23, 24. Se añadirán las pruebas unitarias relativas a estas tres historias de usuarios y se realizarán las pruebas de integración relativas a todas las HU implementadas hasta la fecha. Además, deberán estar implementadas el 85% de las pruebas de interfaz.

*	**Sprint 3**. Empezará el día 12 de mayo y acabará el día 5 de junio.
Para este último sprint deberán realizarse las restantes últimas historias de usuario y sus pruebas respectivamente. 

## Historias de usuario


| HU-001 | 
| ------------- | 
|**Como** propietario
**quiero** tener un listado de mis viviendas
**para** saber cuales tengo en venta.
**Escenario positivo** El propietario Álvaro Martín tras haber publicado 5 viviendas se le muestran las 5 en el listado.
**Escenario negativo** El propietario Álvaro Martín tras haber publicado 5 viviendas se le muestran 4 en el listado.
**Pareja encargada**   Álvaro Díaz-Ligüeri y Santiago Martín.
**Entidades**   Propietario y Vivienda.
 
| HU-002 | 
| ------------- | 
|**Como** propietario
**quiero** ver las solicitudes de compra de mi vivienda
**para** poder aceptar o rechazar las ofertas de los clientes.
**Escenario positivo** Tras el cliente Pepito Pérez haya efectuado una oferta de 100000€ por una de las viviendas de Álvaro Martín, este ve la oferta y decide rechazarla.
**Escenario negativo** Tras el cliente Pepito Pérez haya efectuado una oferta de 100000€ por una de las viviendas de Álvaro Martín no le permite aceptarla/rechazarla.
**Pareja encargada**   Álvaro Díaz-Ligüeri y Santiago Martín.
**Entidades**  Propietario, vivienda y compra.

| HU-003 | 
| ------------- | 
|**Como** propietario
**quiero** publicar mi vivienda en venta
**para** que los usuarios la vean y puedan comprarla.
**Escenario positivo** El propietario Álvaro Martín publica su vivienda que está situada en la Avda Reina Mercedes nº10 en la planta número 8, en la zona de Heliópolis-Reina Mercedes, con un precio de 150000, dimensiones de 190m2 amueblado, las características de esta vivienda es que un ático amplio con maravillosas vistas. Esta vivienda aparece en la lista de viviendas publicadas.
**Escenario negativo** Cuando el cliente Pepito Pérez busca viviendas le aparece la vivienda publicada por Álvaro Martín pero sin alguna de las características.
**Pareja encargada**   Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades**  Propietario y vivienda.

| HU-004 | 
| ------------- | 
|**Como** propietario
**quiero** añadir comentarios adicionales a mis publicaciones y editar mis viviendas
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
**Escenario negativo** Tras una visita se hace una valoración para que el propietario de la vivienda la vea, pero este no puede acceder a ella porque no tiene permiso.
**Pareja encargada**   Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades**  Valoraciones, propietario, vivienda y visita.

| HU-006 *DEPRECATED* | 
| ------------- | 
|**Como** propietario
**quiero** añadir imágenes de mi vivienda
**para** facilitar su venta.
**Escenario positivo** A medida que el propietario publica una vivienda a la web le añado fotos para que esta sea más visible.
**Escenario negativo** El propietario añade las fotos a la vivienda que está publicando, pero estas no les aparecen a los clientes.
**Pareja encargada**   Álvaro Díaz-Ligüeri y Santiago Martín
**Entidades**  Propietario y vivienda.

| HU-006 |
| ------------- | 
|**Como** cliente
**quiero** listar todas las visitas, pasadas y futuras
**para** poder realizar valoraciones sobre las mismas
**Escenario positivo** Al cliente le aparecen las visitadas que ha realizado para poder valorarlas.
**Escenario negativo** Tras haber realizado una visita, al cliente no le aparece dicha visita para valorarla.
**Pareja encargada**  Álvaro Esteban y Miguel Emmanuel Saavedra 
**Entidades**  Visita.

| HU-007 | 
| ------------- | 
|**Como** cliente ó propietario
**quiero** editar mi perfil
**para** poder actualizar mis datos.
**Escenario positivo** : El propietario Álvaro Martín quiere cambiar su DNI ya que lo introdujo mal. El cambio se realiza correctamente.
**Escenario negativo** : El propietario Álvaro Martín quiere cambiar su DNI ya que lo introdujo mal. El cambio se efectúa pero quedan guardados los dos DNIs juntos.
**Pareja encargada**   Álvaro Díaz-Ligüeri y Santiago Martín
**Entidades**  Cliente y propietario.

| HU-008 | 
| ------------- | 
|**Como** cliente
**quiero** filtrar todas las viviendas (por zonas, por rango de precios, según el número de habitaciones, si es apta para movilidad reducida, etc)
**para** buscar solo aquellas que me interesan.
**Escenario positivo** : Tras hacer una búsqueda por rango de precios, aparecen solo aquellas cuyo precio está entre ese rango.
**Escenario negativo** Tras el cliente clickar en una zona donde sí hay viviendas sale un error "No existen viviendas en esta zona".
**Pareja encargada**   Alba Burdallo y Alejandro Molina.
**Entidades**  Cliente y vivienda.


| HU-009 | 
| ------------- | 
|**Como** cliente
**quiero** ver un listado de todas las publicaciones recientes
**para** estar al tanto de las nuevas viviendas en venta.
**Escenario positivo** La lista de viviendas muestra todas las viviendas disponibles para comprar ordenadas por fecha, de más reciente a más antigua.
**Escenario negativo** La lista de viviendas muestra todas las viviendas disponibles para comprar pero sin estar ordenadas por fecha.
**Pareja encargada**   Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades**  Cliente y vivienda

| HU-010 *DEPRECATED*| 
| ------------- | 
|**Como** cliente
**quiero** hacer una búsqueda por rangos de precio
**para** escoger la que más se ajusta a mi presupuesto.
**Escenario positivo** :  El cliente hace una búsqueda en la que el precio debe oscilar entre 150000 y 200000.
**Escenario negativo** Las viviendas mostradas tienen un precio mayor a 200000.
**Pareja encargada**  Alba Burdallo y Alejandro Molina.
**Entidades**  Cliente y vivienda.


| HU-011 | 
| ------------- | 
|**Como** cliente
**quiero** poder denunciar los anuncios que sean una estafa
**para** que sean eliminados.
**Escenario positivo** El cliente Pepito Pérez rellena el formulario de la denuncia a una vivienda del propietario Álvaro Martín ya que es una vivienda falsa y la vivienda aparece como denunciada.
**Escenario negativo** Tras el cliente Pepito Pérez realizar la denuncia al propietario Álvaro Martín esta queda registrada pero no aparece a que vivienda se ha realizado.
**Pareja encargada** Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades**  Cliente, Denuncia y vivienda.

| HU-012 | 
| ------------- | 
|**Como** cliente
**quiero** guardar mis "casas favoritas"
**para** tener un mejor control sobre ellas.
**Escenario positivo** :  El cliente accede a la lista de favoritos que contiene todas las viviendas que ha agregado él.
**Escenario negativo** Cuando el cliente accede a la lista de favoritas tras añadir una vivienda, le aparece una lista vacía.
**Pareja encargada**  Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades**  Cliente y vivienda.


| HU-013 | 
| ------------- | 
|**Como** cliente
**quiero** añadir una puntuación y comentarios a las visitas que he realizado
**para** valorar mi experiencia y compartirla con otros usuarios.
**Escenario positivo** :  El cliente Pepito Pérez tras realizar una visita decide hacer una valoración de esta a la que le pone un 4 y le añade como comentario que han sido muy atentos con él.
**Escenario negativo** : El cliente accede a sus visitas y le aparece la opción de valorar una visita que todavía no ha realizado.
**Pareja encargada**  Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades**  Cliente, valoraciones y visita.

| HU-014 | 
| ------------- | 
|**Como** cliente
**quiero** visualizar información detallada sobre la vivienda (las fechas y horas de visitas, servicios disponibles cercanos a la vivienda, etc)
**para** tener una mejor información ella.
**Escenario positivo** :  El cliente puede acceder a la información de la vivienda haciendo click sobre ella en la lista de viviendas disponibles.
**Escenario negativo**: El cliente no puede acceder a la información detallada de la vivienda.
**Pareja encargada**  Álvaro Díaz-Ligüeri y Santiago Martín.
**Entidades**  Cliente y vivienda.

| HU-015 *DEPRECATED*| 
| ------------- | 
|**Como** cliente
**quiero** saber los servicios disponibles cercanos a la vivienda
**para** tener una mayor información sobre ella.
**Escenario positivo** :  El cliente tras hacer click en una vivienda en concreto ve en sus características los servicios disponibles que tiene cerca.
**Escenario negativo**: El cliente tras hacer click en una vivienda en un concreto para ver los servicios cercanos que tiene, estos le aparecen vacío.
**Pareja encargada**  Álvaro Díaz-Ligüeri y Santiago Martín.
**Entidades**  Cliente y vivienda.

| HU-016 *DEPRECATED*| 
| ------------- | 
|**Como** cliente
**quiero** filtrar las viviendas según el número de habitaciones, si son aptos para movilidad reducida, etc.
**Escenario positivo** :   Tras hacer click un cliente en una zona aparecen todas las viviendas de esta.
**Escenario negativo**  Cuando el cliente clicka en una zona aparece un mensaje de error de no hay vivienda en esta zona.
**Pareja encargada**  Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades**  Cliente,habitación y vivienda.

| HU-017 | 
| ------------- | 
|**Como** cliente
**quiero** enviar mensajes al propietario de una vivienda
**para** pedir más información sobre la vivienda.
**Escenario positivo** :  El cliente Pepito Pérez le envía un mensaje al propietario Álvaro Martín para solicitar más información sobre la vivienda que tiene este en la avenida de Reina Mercedes.  El propietario recibe correctamente el mensaje y tiene la opción de responderlo.
**Escenario negativo** El cliente Pepito Pérez envía un mensaje al propietario Álvaro Martín. El propietario no recibe el mensaje.
**Pareja encargada**  Álvaro Díaz-Ligüeri y Santiago Martín.
**Entidades**  Cliente,propietario y mensaje.

| HU-018 | 
| ------------- | 
|**Como** cliente
**quiero** realizar ofertas a las viviendas
**para** comprar aquella que me interese.
**Escenario positivo**  El cliente Pepito Pérez realiza una oferta de 1500000 por la vivienda de Reina Mercedes y queda en estado pendiente.
**Escenario negativo** El cliente es capaz de realizar un oferta sobre una vivienda ya comprada.
**Pareja encargada**  Alba Burdallo y Alejandro Molina.
**Entidades**  Cliente,compra y vivienda.

| HU-019 | 
| ------------- | 
|**Como** administrador
**quiero** ver la demanda y el número de ofertas que se han realizado
**para** controlar el uso de la página web.
**Escenario positivo** : El usuario administrador realiza una puja por una vivienda y cuando el administrador va a ver el control de todas las pujas le aparece.
**Escenario negativo** : Tras realizar una puja por una vivienda, la estadística de las ofertas no se actualiza.
**Pareja encargada**  Alba Burdallo y Alejandro Molina.
**Entidades**  Compra y Vivienda.

| HU-020 | 
| ------------- | 
|**Como** administrador
**quiero** tener la posibilidad de eliminar un anuncio
**para** evitar fraudes o spam.
**Escenario positivo** :  Tras recibir una denuncia de fraude y comprobarse que esta es verdad el administrador decide eliminar esta vivienda y ya no aparece más en las viviendas publicadas.
**Escenario negativo** : Tras recibir una denuncia de fraude y comprobarse que esta es verdad el administrador decide eliminar esta vivienda pero sigue apareciendo como vivienda disponible.
**Pareja encargada**  Alba Burdallo y Alejandro Molina.
**Entidades** Vivienda.

| HU-021 | 
| ------------- | 
|**Como** propietario
**quiero** publicitar y dejar de publicitar mi vivienda
**para** que aparezca la primera en las búsquedas.
**Escenario positivo** : Tras publicitar una vivienda, esta aparece la primera en la lista de viviendas disponibles. 
**Escenario negativo** : Tras publicitar una vivienda, esta sigue apareciendo en el mismo orden en la lista de viviendas disponibles (no aparece al principio).
**Pareja encargada** Alba Burdallo y Alejandro Molina.
**Entidades** Vivienda

| HU-022 | 
| ------------- | 
|**Como** usuario
**quiero** poder descargar toda la información que la aplicación registre sobre mí
**para** garantizar la LPOD
**Escenario positivo** : Se crea un documento con la información de la aplicación. 
**Escenario negativo** : Se crea un documento vacío.
**Pareja encargada** Álvaro Esteban y Miguel Emmanuel Saavedra.
**Entidades** Usuario, Vivienda, Compra, Visitas, Valoraciones, Mensajes.

| HU-023 | 
| ------------- | 
|**Como** usuario
**quiero** poder eliminar mi cuenta y toda la información que la aplicación registre sobre mí
**para** garantizar la LPOD
**Escenario positivo** :  Tras eliminar la cuenta, el usuario no puede acceder a ella ni a ninguna información sobre él (vivienda, compra, etc).
**Escenario negativo** : Tras eliminar la cuenta, las viviendas que ha publicado siguen apareciendo.
**Pareja encargada** Alba Burdallo y Alejandro Molina.
**Entidades** Usuario, Cliente, Propietario, Vivienda, Compra, Visita, Valoración, Habitación, Denuncia, Mensaje.

| HU-024 | 
| ------------- | 
|**Como** usuario
**quiero** poder ver mis datos personales 
**para** garantizar que son correctos
**Escenario positivo** :  El usuario accede a todos sus datos y los visualiza correctamente.
**Escenario negativo** : Un usuario puede acceder a los datos de otro usuario.
**Pareja encargada** Alba Burdallo y Alejandro Molina.
**Entidades** Usuario, Cliente, Propietario, Administrador.
