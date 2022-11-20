### Consultar

## Identificación
| Campo| Información|
| -----| ---- |
| Autor | Miguel Leal Perez -22/09/2022 |
| Nombre | Crear Consulta |
| Descripción | Consultar el historial clínico de una mascota solo ingresando el número de identificación del cliente o el del paciente de 5 dígitos. |
| Datos entrada| ID de la mascota. |
| Datos salida| tipo de animal, género, nombre, peso, edad, datos del dueño y la historia clínica. |
| Actor | Veterinario |
| Requerimiento  base  |[RQ03](requerimientos_app)
| Precondiciones  | Estar autenticado en la aplicación y haber hecho el registro del animal. |
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/112134240/202880044-75382025-fc31-4123-8c49-086c7091b223.png) |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Digitar los datos de entrada |  |
| 2. Hacer click sobre el botón "Consultar"| 3. Validar que los campos no estén vacíos |
| | 4. Validar que el número de identificación sea de 5 dígitos|
| | 5. Validar que el número de identificación corresponda al de un animal |
| | 6. Traer la información del animal desde la BD hasta la aplicación y mostrarla en la pantalla|

## Flujo Alterno
| Paso | Solución|
| -----| ---- |
| 3. Validar que los campos no estén vacíos | 3.1. Si están vacíos no se podrán registrar  |
|  | 3.2. Mensaje en pantalla "Campo de datos vacíos"|
|  | 3.3. Volver a la pantalla de consulta. |

| Paso | Solución|
| -----| ---- |
|4. Validar que el número de identificación sea de 5 dígitos | 4.1. Validar mediante expresiones regulares |
|  | 4.2. Si el número no cumple la estructura, Mensaje en pantalla "ID no valido."|
|  | 4.3. Volver a la pantalla de consulta. |

| Paso | Solución|
| -----| ---- |
| 5. Validar que el número de identificación corresponda al de un animal | 5.1. Validar mediante una consulta a la BD que el ID exista |
|  | 5.2. Si el ID no existe, Mensaje en pantalla "ID del animal no existe en la base de datos, por favor regístrelo."|
|  | 5.3. Volver a la pantalla de consulta.|


## Excepciones

| Error | Acción |
| -----| ---- |
|El modulo de persistencia no este disponible. <ClassNotFoundException> | Almacena en un archivo .log los datos del error y suspende la aplicación.|
| Error en acción de persistencia. <SQLException> | Almacena en un archivo .log los datos del error y muestra en pantalla un mensaje presentando la causa del error. |