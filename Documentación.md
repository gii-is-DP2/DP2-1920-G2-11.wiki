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
  * Caso positivo: Como propietario de un perro cuando haga click en la enfermedad "Coronavirus" veré sus detalles: Nombre: "Coronavirus", causa: "Contacto con secreciones orales y fecales infectadas", síntomas: "Deshidratación, vómitos, diarrea", gravedad: "1" y especie: "dog".
  * Caso negativo: Como propietario de un pájaro cuando haga click en la enfermedad "Pájaro Loco" no encontraré sus detalles al ser una enfermedad recién añadida la cual no ha sido detallada aún. (Saldrá un mensaje de ayuda indicando un correo para conseguir más información al respecto y obtener la ayudada necesaria).

* **HU4** - Como propietario de mascotas quiero poder acceder a cada vacuna para poder conocer sus detalles. 
  *  Caso positivo: Como propietario de un gato cuando haga click en la vacuna "Vacuna B" de la enfermedad "Conjuntivitis" veré sus detalles: Nombre: "Vacuna B", componentes: "A,S,D,F" y mes de aplicación: "6".
  *  Caso negativo: Como propietario de un gato cuando haga click en la vacuna "Vacunote" de la enfermedad "Inmunodeficiencia felina" no encontraré sus detalles al ser una vacuna recién añadida la cual no ha sido detallada aún. (Saldrá un mensaje de ayuda indicando un correo para conseguir más información al respecto y obtener la ayudada necesaria).

* **HU5** - Como veterinario quiero poder añadir una nueva enfermedad para mantener el listado actualizado. 
  *  Caso positivo: Como veterinario cuando haga click en "Create a sickness for a pet type" introduciré los siguientes datos de la enfermedad: Nombre: "Enfermedad 1", causa: "Causa 1", síntomas: "Sintoma 1" y gravedad: "2". Además seleccionaré el tipo como "dog". Cuando haga click en "Save Sickness" la enfermedad se creará correctamente.
  *  Caso negativo: Como veterinario cuando haga click en "Create a sickness for a pet type" introduciré los siguientes datos de la enfermedad: Nombre: " ", causa: "Cause 1", síntomas: "Symptom 1" y gravedad: "2". Además seleccionaré el tipo como "dog". Cuando haga click en "Save Sickness" se indicará que el nombre no puede estar vacío.

* **HU6** - Como veterinario quiero poder eliminar una enfermedad erradicada para mantener el listado actualizado. 
  * Caso positivo: Como veterinario cuando haga click en "See Sicknesses" para una mascota de tipo "dog", encontraré una enfermedad llamada "Moquillo"; al hacer click en "Delete" en la columna perteneciente a "Actions" la enfermedad será eliminada.
  * Caso negativo: Como veterinario cuando introduzca una url de borrado para una enfermedad cuya id es inexistente como ésta: "http://localhost:8080/owners/*/pets/*/sicknesses/delete/40", no se eliminará ninguna enfermedad al no existir id.

* **HU7** - Como veterinario quiero poder modificar los datos de una enfermedad para mantenerla actualizada.
  * Caso positivo: Como veterinario cuando haga click en "See Sicknesses" para una mascota de tipo "cat", encontraré una enfermedad llamada "Otitis"; al hacer click en "Edit" en la columna perteneciente a "Actions" la enfermedad podrá ser modificada. Se cambiará el nombre de "Otitis" a "Enfermedad 1", la causa de "Parasitos(acaros), hongos, bacterias" a "Causa 1", los síntomas de "Inflamacion del conjunto auditivo, dolor, perdida de audicion" a "Sintoma 1", la gravedad se mantendrá en "2" y el tipo de mascota se modificará de "cat" a "dog". Cuando haga click en "Save Sickness" la enfermedad se actualizará correctamente.
  * Caso negativo: Como veterinario cuando haga click en "See Sicknesses" para una mascota de tipo "cat", encontraré una enfermedad llamada "Otitis"; al hacer click en "Edit" en la columna perteneciente a "Actions" la enfermedad podrá ser modificada. Se cambiará el nombre de "Otitis" a " ", la causa de "Parasitos(acaros), hongos, bacterias" a "Causa 1", los síntomas de "Inflamacion del conjunto auditivo, dolor, perdida de audicion" a "Sintoma 1", la gravedad se mantendrá en "2" y el tipo de mascota se modificará de "cat" a "dog". Cuando haga click en "Save Sickness" se indicará que el nombre no puede estar vacío.

* **HU8** - Como propietario
quiero poder ver los detalles de una clínica
para tener información sobre ella. 
  * Caso positivo: Dado que el propietario quiere ver la información de la Veterinaria Nervion el servidor devolverá el nombre la clínica "Veterinaria Nervion", su dirección "Calle Juan 10" su e-mail "vetnervion@mail.com" y su telefono "	685123477", que todos los detalles de dicha clínica.
  * Caso negativo: Dado que el propietario quiere ver todos los detalles de la clínica Los Arcos. El servidor devuelve el nombre porque  no dispone de más información.

* **HU9** - Como propietario 
quiero listar todos los productos de una clínica concreta para poder ver si hay un producto que estoy buscando.
  * Caso positivo: Dado que el propietario quiere ver todas los productos que venden en la clinica Nervion. El servidor devuelve los productos de la clínica.
  * Caso negativo: Dado que el propietario quiere ver todos los productos de la clínica Los Arcos. El servidor devuelve una página que indica que no dispone de productos.

* **HU10** - Como propietario quiero poder acceder a un producto de una clínica para poder ver sus detalles. 
  * Caso positivo: Dado que el propietario quiere acceder a los detalles del Limpador bucal de la Veterinaria Nervion, cuando el usuario pinche en el producto podrá ver su precio "8.0" ,unidades de stock "100"y una description "contiene laminas masticables para mantener limpia la dentadura del perro".
  * Caso negativo: Dado que el propietario quiere acceder a los detalles de "Champú para gato" de la Veterinaria Winston Pet Cares, cuando el usuario pinche en el producto sólo verá el nombre porque no dispone de más información.

* **HU11** - Como veterinario quiero añadir nuevas vacunas 
para poder combatir nuevas enfermedades.
  * Caso positivo: Dado que el veterinario quiere añadir nuevas vacunas, cuando el veterinario introduce los detalles de la vacuna,con nombre "Vacuna test", componentes "H1, Jk", meses 1 y enfermedad Listeriosis entonces se añade correctamente sin ningún tipo de problema.
  * Caso negativo: Dado que el veterinario quiere añadir nuevas vacunas, cuando el veterinario introduce los detalles al dejar el nombre en blanco, se produce un error.

* **HU12** - Como veterinario quiero eliminar las vacunas que están obsoletas para tener una lista actualizada.
  * Caso positivo: Dado que el veterinario quiere eliminar la Vacuna A que es para la Otitis, cuando pinche en el botón "delete" de dicha vacuna se eliminará correctamente.
  * Caso negativo: Dado que el veterinario quiere eliminar la vacuna con id 50 de la base de datos con la siguiente url: www.dp2.com/owners/*/pets/*/sicknesses/*/vaccines/50/delete, no lo borra porque no existe dicha vacuna.

* **HU13** - Como veterinario quiero modificar las vacunas para que no se queden obsoletas.
  * Caso positivo: Dado que el veterinario quiere modificar la vacuna B, pincha en la vacuna le da al botón "edit" hace la modificación poniendo nombre "lalala", componentes "todos" y meses 12, se guardará correctamente.
  * Caso negativo:  Dado que el veterinario quiere modificar la vacuna C con campos incorrectos (Por ejemplo, cambia el nombre a vacio) y no grabará los cambios en el sistema.

* **HU14** - Como administrador quiero añadir nuevas clínicas para mantener el listado actualizado.
  * Caso positivo: Dado que el administrador quiere añadir una clinica cuando le de clic en el botón "create" y rellene los detalles siguientes se guardará correctamente : nombre "clinica Banini", ciudad "Sevilla", e-mail "banini@mail.com", dirección "Calle Locura 5"y telefono "653214785".
  * Caso negativo:  Dado que el administrador quiere añadir una clinica dejando el campo nombre vacío no se guardará.

* **HU15** - Como administrador quiero modificar los productos en stock 
para actualizarlos cuando sea necesario
  * Caso positivo:Dado que el administrador quiere actualizar los productos, cuando el administrador introduce el nuevo nombre de un producto como "producto cambiado", el sistema lo modifica como su nuevo nombre de forma correcta.
  * Caso negativo: Dado que el administrador quiere actualizar los productos, cuando el administrador introduce el nuevo nombre de un producto como un nombre vacío, el sistema no lo modifica ya que es necesario que el nombre no esté vacío.

* **HU16** - Como administrador quiero añadir nuevos productos para venderlos.
  * Caso positivo: Dado que el veterinario quiere crear un producto llamado "Producto X", éste lo introduce en el programa por el form, con "descripción X" y el resto de datos correctos. El programa lo guarda sin problemas.
  * Caso negativo: Dado que el veterinario quiere crear un producto llamado "Producto X", éste lo introduce en el programa por el form, con "descripción X", pero con una cantidad de stock negativa, algo que no es posible. El programa no permite el guardado porque no cumple los requisitos.
* **HU17** - Como administrador quiero eliminar los productos en stock 
para descatalogarlos en caso necesario.
  * Caso positivo: Dado que el administrador quiere eliminar un producto normal con id 1, cuando el administrador hace click en el botón de eliminar entonces se elimina correctamente.
  * Caso negativo: Dado que el administrador quiere eliminar un producto que no existe como con id 111 (hay 10 productos, por lo que el 111 no corresponde a ningún producto) cuando el administrador hace click en el botón de eliminar entonces se produce un error que indica que ese producto no existe.
* **HU18** - Como propietario de mascotas quiero encontrar una medicina a partir de una enfermedad y un tipo de animal para poder aplicarla.
  * Caso positivo: Un propietario quiere saber que medicina necesita un gato para la otitis, cuando selecciona "Gato" y 
"Otitis" y hace clic en "Ir" aparece una lista que contiene "Medicina A".
  * Caso negativo: Un propietario quiere saber que medicina necesita una serpiente para la septicemia, cuando selecciona "Serpiente" y "Septicemia" y hace clic en "Ir" un mensaje que indica "Esta combinación no existe en el servidor. Elija otra diferente", seguido de "A continuación se muestra la lista completa.".

* **HU19** - Como propietario de mascotas quiero acceder a una medicina y ver sus detalles, incluyendo los componentes y el tratamiento indicado, para conocer como debo aplicarla.
  * Caso positivo: Un propietario quiere ver la información de la "Medicina A" con id "1", aparece el registro "Medicina A" con componentes: "Componente A" y Tratamiento: "1 cada 8 horas".
  * Caso negativo: Un propietario intenta ver la información de una Medicina inexistente en el sistema con el id "50", aparece un mensaje de error: "Esta medicina no existe en el servidor" seguido de "Pulse aquí para volver a la lista completa." con un enlace a la lista completa de medicinas.

* **HU20** - Como administrador quiero poder acceder a la lista completa de medicinas para poder revisarlas.
  * Caso positivo: Un administrador quiere ver la lista completa de medicinas, al pulsar en "Medicinas" aparece una lista con todos las medicinas disponibles en el servidor.
  * Caso negativo: Un usuario diferente al administrador quiere acceder a la lista completa de medicinas, no aparece ningún enlace que le derive a la lista de "Medicinas" de un administrador.
