**1. CREAR PERSONA**
> COMO usuario
> QUIERO agregar una persona
> PARA alimentar mi registro de personas

Criterios de Aceptacion:
* Debe tener la ruta /personas
* Debe usar metodo POST
* Debe aceptar en formato JSON: curp, nombres, apellidoPaterno, apellidoMaterno, fechaNacimiento
* Debe regresar en formato JSON: id, curp, nombres, apellidoPaterno, apellidoMaterno, fechaNacimiento 
* Debe utilizar el formato de fecha DD/MM/YYYY
* Debe regresar status 201 si la persona fue creada exitosamente

**2. CONSULTAR PERSONA**
> COMO usuario
> QUIERO consultar una persona por su id
> PARA obtener la informacion de dicha persona

Criterios de Aceptacion:
* Debe tener la ruta /personas/{id}
* Debe usar metodo GET
* Debe regresar en formato JSON: id, curp, nombres, apellidoPaterno, apellidoMaterno, fechaNacimiento 
* Debe utilizar el formato de fecha DD/MM/YYYY
* Debe regresar status 200 si la persona fue encontrada
* Debe regresar status 204 si la persona no fue encontrada

**3. CONSULTAR TODAS LAS PERSONAS**
> COMO usuario
> QUIERO consultar todas las personas
> PARA obtener la informacion de todas las personas registradas

Criterios de Aceptacion:
* Debe tener la ruta /personas
* Debe usar metodo GET
* Debe regresar en formato JSON una lista donde cada registro contendra: id, curp, nombres, apellidoPaterno, apellidoMaterno, fechaNacimiento 
* Debe utilizar el formato de fecha DD/MM/YYYY
* Debe regresar status 200
* Debe regresar una lista vacia en caso de que no existan registros

**4. ACTUALIZAR PERSONA**
> COMO usuario
> QUIERO modificar una persona registrada
> PARA actualizar mi registro de personas

Criterios de Aceptacion:
* Debe tener la ruta /personas/{id}
* Debe usar metodo PUT
* Debe aceptar en formato JSON: id, curp, nombres, apellidoPaterno, apellidoMaterno, fechaNacimiento
* Debe regresar en formato JSON: id, curp, nombres, apellidoPaterno, apellidoMaterno, fechaNacimiento 
* Debe utilizar el formato de fecha DD/MM/YYYY
* Debe regresar status 200 si la persona fue creada exitosamente
* Debe regresar status 204 si la persona no fue encontrada

**5. ELIMINAR PERSONA**
> COMO usuario
> QUIERO eliminar una persona registrada
> PARA actualizar mi registro de personas

Criterios de Aceptacion:
* Debe tener la ruta /personas/{id}
* Debe usar metodo DELETE
* Debe regresar status 200 si la persona fue eliminada exitosamente
* Debe regresar status 204 si la persona no fue encontrada

