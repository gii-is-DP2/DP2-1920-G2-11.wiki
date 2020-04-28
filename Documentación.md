## Descripción
Se implementará un sistema web capaz de gestionar las vacunas y medicación de mascotas así como de un vademecum que permita saber la enfermedad del animal y su respectivo tratamiento.

## Historias de usuario

* **HU1**- Como propietario de mascotas quiero ver las enfermedades que pueden contraer mis mascotas para poder llevar un seguimiento. 
  *  Caso positivo: Como propietario de un hamster cuando haga click en ver las enfermedades de su especie encontraré que puede contraer un total de 5 enfermedades: "Ácaros y hongos", "Bronquitis", "Cola Mojada", "Estreñimiento" y "Cáncer".
  *  Caso negativo: Como propietario de un dragón de komodo cuando haga click en ver las enfermedades de su especie no encontraré ninguna al no estar registradas por ser una mascota poca común. (Saldrá un mensaje de ayuda indicando un correo para conseguir más información al respecto y obtener la ayudada necesaria).

* **HU2**- Como propietario de mascotas quiero ver todas las vacunas que pueden inyectarse a mis mascotas para poder asegurar que se le aplicarán todas las necesarias.  
  *  Caso positivo: Como propietario de un gato cuando haga click en ver las vacunas de la enfermedad "Inmunodeficiencia felina" encontraré que se le pueden aplicar un total de 3: "Vacuna", "Vacuna F2" y "Vacunote".
  *  Caso negativo: Como propietario de una serpiente cuando haga click en ver las vacunas de la enfermedad "Blister" no encontraré ninguna al ser una enfermedad poco común o que no dispone de vacuna aún. (Saldrá un mensaje de ayuda indicando un correo para conseguir más información al respecto y obtener la ayudada necesaria).

* **HU3** - Como propietario de mascotas quiero poder acceder a cada enfermedad para poder conocer sus detalles. 
  * Caso positivo: Como propietario de un perro cuando haga click en la enfermedad "Coronavirus" veré sus detalles: Nombre: "Coronavirus", causa: "Contacto con secreciones orales y fecales infectadas", síntomas: "Deshidratación, vómitos, diarrea" y gravedad: "1".
  * Caso negativo: Como propietario de un pájaro cuando haga click en la enfermedad "Pájaro Loco" no encontraré sus detalles al ser una enfermedad recién añadida la cual no ha sido detallada aún. (Saldrá un mensaje de ayuda indicando un correo para conseguir más información al respecto y obtener la ayudada necesaria).

* **HU4** - Como propietario de mascotas quiero poder acceder a cada vacuna para poder conocer sus detalles. 
  *  Caso positivo: Como propietario de un gato cuando haga click en la vacuna "Vacuna B" de la enfermedad "Conjuntivitis" veré sus detalles: Nombre: "Vacuna B", componentes: "A,S,D,F" y mes de aplicación: "6".
  *  Caso negativo: Como propietario de un gato cuando haga click en la vacuna "Vacunote" de la enfermedad "Inmunodeficiencia felina" no encontraré sus detalles al ser una vacuna recién añadida la cual no ha sido detallada aún. (Saldrá un mensaje de ayuda indicando un correo para conseguir más información al respecto y obtener la ayudada necesaria).

* **HU5** - Como veterinario quiero poder añadir una nueva enfermedad para mantener el listado actualizado. 
  *  Caso positivo: Como veterinario cuando haga click en "Create a sickness for a pet type" introduciré los siguientes datos de la enfermedad: Nombre: "Salmonelosis", causa: "Bacterias del género Salmonella", síntomas: "Asas intestinales rojas, hígado negro, diarrea de color verde amarillento, apatía" y gravedad: "2". Además seleccionaré el tipo como "bird". Cuando haga click en "Save Sickness" la enfermedad se creará correctamente.
  *  Caso negativo: Como veterinario cuando haga click en "Create a sickness for a pet type" introduciré los siguientes datos de la enfermedad: Nombre: " ", causa: "Bacterias del género Salmonella", síntomas: "Asas intestinales rojas, hígado negro, diarrea de color verde amarillento, apatía" y gravedad: " ". Además seleccionaré el tipo como "bird". Cuando haga click en "Save Sickness" se indicará que el nombre no puede estar vacío y la gravedad no puede ser nula.

* **HU6** - Como propietario de mascotas quiero poder ver las medicinas aplicadas hasta la fecha para saber si mis mascotas están al día con sus medicinas. 
  * Caso positivo: Dado que el propietario de la mascota quiere ver las medicinas aplicadas hasta la fecha, cuando el propietario realice una búsqueda entonces el propietario encontrará una lista de medicinas aplicadas.
  * Caso negativo: Dado que el propietario de la mascota quiere ver las medicinas aplicadas hasta la fecha, cuando el propietario realice la búsqueda entonces el propietario encontrará una lista de medicinas que incluya algunas aún no aplicadas.

* **HU7** - Como propietario 
quiero saber si mi mascota tendrá reacciones alérgicas a alguna vacuna para no aplicarla.
  * Caso positivo: Dado que el propietario quiere saber qué vacunas pueden provocar alergia a sus mascotas, cuando el propietario hace click en “Alergias a vacunas” entonces puede ver una lista con las vacunas incompatibles con su mascota.
  * Caso negativo: Dado que el propietario quiere saber qué vacunas pueden provocar alergia a sus mascotas, cuando el propietario hace click en “Alergias a vacunas” entonces verá una lista con vacunas de todas las especies.

* **HU8** - Como usuario 
quiero ver la lista de clínicas 
para comprar saber las clínicas que existen
  * Caso positivo: Dado que Paco quiere ver una lista de todas las clínicas, cuando  vaya a la pestaña “Clínicas” entonces el usuario podrá ver los detalles del producto. 
  * Caso negativo: Dado que Sandro quiere ver todas las clínicas, cuando vaya a la pestaña “Clinicas” entonces no verá ninguna porque aún no se ha registrado ninguna en la base de datos.

* **HU9** - Como usuario 
quiero poder ver los detalles de una clínica
para tener información sobre ella. 
  * Caso positivo: Eduardo quiere ver la información de la Veterinaria Nervión y el servidor devuelve la información de dicha clínica.
  * Caso negativo: Eurídice quiere ver la información de la clínica Los Arcos. El servidor no devolverá nada porque no tiene datos.

* **HU10** - Como usuario 
quiero listar todos los productos de una clínica concreta para poder comprarlos.
  * Caso positivo: Jean quiere ver todas los productos que venden en la clínica Nervión. El servidor devuelve los productos de la clínica.
  * Caso negativo: Claudio quiere ver todos los productos de la clínica Winston Pet Cares. El servidor no devuelve nada porque aún no dispone de información.

* **HU11** - Como usuario quiero poder acceder a un producto de una clínica para poder ver sus detalles. 
  * Caso positivo: Dado que Ambrosio quiere acceder a los detalles de Champú hidratante de la Veterinaria Nervión, cuando el usuario pinche en un producto entonces el usuario podrá ver sus detalles.
  * Caso negativo: Dado que Carlos quiere acceder a los detalles de "Champú para gato" de la Veterinaria Nervión, cuando el usuario pinche en el producto no verá ningún detalle.

* **HU12** - Como veterinario quiero añadir nuevas vacunas 
para poder combatir nuevas enfermedades.
  * Caso positivo: Dado que el veterinario quiere añadir nuevas vacunas, cuando el veterinario introduce los detalles de la vacuna entonces se añade correctamente sin ningún tipo de problema.
  * Caso negativo: Dado que el veterinario quiere añadir nuevas vacunas, cuando el veterinario introduce los detalles de la vacuna entonces se produce un error al dejar en blanco un campo.

* **HU13** - Como veterinario quiero eliminar las vacunas que están obsoletas.
  * Caso positivo: Dado que el veterinario quiere eliminar la vacunaX que está obsoleta de la rabia,cuando pinche en el botón "delete" de dicha vacuna se eliminará.
  * Caso negativo: Dado que el veterinario quiere eliminar la vacunaZ de otitis, ve que no aparece porque ya estaba borrada.

* **HU14** - Como veterinario quiero modificar las vacunas para que no se queden obsoletas.
  * Caso positivo: Dado que el veterinario quiere modificar la vacuna A,pincha en la vacuna le da al botón "edit" hace la modificación correspondiente en los meses de dicha vacuna.
  * Caso negativo:  Dado que el veterinario quiere modificar la vacuna KK, no aparece porque todavía no se a creado.

* **HU15** - Como administrador quiero modificar los productos en stock 
para actualizarlos cuando sea necesario
  * Caso positivo:Dado que el administrador quiere actualizar los productos, cuando el administrador introduce los detalles modificados del producto entonces el producto se reemplaza correctamente sin ningún tipo de problema.
  * Caso negativo: Dado que el administrador quiere actualizar los productos, cuando el administrador introduce los detalles modificados erróneamente del producto entonces se produce un error al actualizarla.

* **HU16** - Como administrador quiero añadir nuevos productos para venderlos.
  * Caso positivo: Dado que el veterinario quiere actualizar las vacunas, cuando el veterinario introduce los detalles modificados de la vacuna entonces la vacuna se reemplaza correctamente sin ningún tipo de problema.
  * Caso negativo: Dado que el veterinario quiere actualizar las vacunas, cuando el veterinario introduce los detalles modificados erróneamente de la vacuna entonces se produce un error al actualizarla.
* **HU17** - Como administrador quiero eliminar los productos en stock 
para descatalogarlos en caso necesario.
  * Caso positivo: Dado que el administrador quiere eliminar productos, cuando el administrador hace click en el botón de eliminar entonces se elimina correctamente.
  * Caso negativo: Dado que el administrador quiere eliminar productos, cuando el administrador hace click en el botón de eliminar entonces se produce un error que indica que ese producto no existe.

* **HU18** - Como administrador quiero listar todos los tipos de productos 
para poder revisarlos.
  * Caso positivo: Un administrador quiere ver todos los tipos de productos que hay. El servidor devuelve una lista de tipos de productos que hay.
  * Caso negativo: Un administrador quiere ver todos los tipos de productos que hay. El servidor devuelve una lista de vacunas que hay.


* **HU19** - Como propietario quiero encontrar una medicina a partir de una enfermedad y un tipo de animal para poder aplicarla.
  * Caso positivo: El propietario quiere saber a partir que vacuna necesita a partir de una enfermedad y un tipo de animal que tiene. Tras ponerla, la aplicación le redirige a la vacuna concreta.
  * Caso negativo: El propietario quiere saber a partir que vacuna necesita a partir de una enfermedad y un tipo de animal que tiene. Tras ponerla, la aplicación le redirige a una lista de todas las vacunas que hay en la base de datos.

* **HU20** - Como propietario de mascotas quiero poder acceder a cada medicina para poder conocer sus detalles.
  * Caso positivo: Como propietario de un gato cuando haga click en la medicina "Medicina B" veré sus detalles: Nombre: "Medicina B", Componentes: "A", Mascota: "Gato", Enfermedad:"Conjuntivitis", Tratamiento:"Una cada 12 horas".
  * Caso negativo: Como propietario de un gato cuando haga click en la medicina "Medicina XXYYZZ" no encontraré sus detalles al ser una medicina recién añadida la cual no ha sido detallada aún. (Saldrá un mensaje de ayuda indicando un correo para conseguir más información al respecto y obtener la ayudada necesaria).

* **HU21** - Como administrador quiero listar todas las medicinas
para poder revisarlas.
  * Caso positivo: Un administrador quiere ver todas las medicinas que hay. El servidor devuelve una lista de medicinas que hay.
  * Caso negativo: Un dueño quiere ver todas las medicinas que hay. El servidor no devuelve nada porque no hay acceso permitido.