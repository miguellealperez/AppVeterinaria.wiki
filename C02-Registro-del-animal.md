### Registrar

## Identificación
| Campo| Información|
| -----| ---- |
| Autor | Miguel Leal Perez -22/09/2022 |
| Nombre | Crear Registro |
| Descripción | Registrar un Cliente con un número de identificación, nombres, apellidos y telefono. También una mascota con un número de identificación de 5 dígitos generado automáticamente, un tipo, un género, un nombre, un peso, una edad, un campo para la historia clínica de otra veterinaria. |
| Datos entrada|Número de identificación, nombres, apellidos, teléfono, tipo de mascota, género, nombre, peso, edad y la historia clínica de otra veterinaria. |
| Datos salida| Direccionamiento a la página principal |
| Actor | Veterinario |
| Requerimiento  base  |[RQ02](requerimientos_app)
| Precondiciones  | Estar autenticado en la aplicación |
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/112134240/201212048-512d6e22-4e43-4868-af17-7c3a5000bac8.png) |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Digitar los datos de entrada |  |
| 2. Hacer click sobre el botón "Registrar"| 3. Validar que los campos no estén vacíos |
| | 4. Validar que el número de identificación sea congruente|
| | 5. Validar que el peso sea congruente |
| | 6. Validar que la edad sea congruente

## Flujo Alterno
| Paso | Solución|
| -----| ---- |
| 3. Validar que los campos no estén vacíos | 3.1. Si están vacios no se podrán registrar  |
|  | 3.2. Mensaje en pantalla "Campo de datos vacíos"|
|  | 3.3. Volver a la pantalla de registro. |

| Paso | Solución|
| -----| ---- |
|4. Validar que el número de identificación sea congruente | 4.1. Validar mediante expresiones regulares |
|  | 4.2. Si el númer no cumple la estructura, Mensaje en pantalla "ID no valido."|
|  | 4.3. Volver a la pantalla de registro. |

| Paso | Solución|
| -----| ---- |
| 5. Validar que el peso sea congruente| 5.1. Validar mediante expresiones regulares que el peso no sea negativo |
|  | 5.2. Si el peso no cumple la estructura, Mensaje en pantalla "Peso no cumple con el estandar. No sea tan ingeniero"|
|  | 5.3. Volver a la pantalla de registro.|

| Paso | Solución|
| -----| ---- |
| 6. Validar que la edad sea congruente | 6.1. Validar mediante expresiones regulares que la edad no sea negativa |
|  | 6.2. Si corresponde, generará el registro. Caso contrario, Mensaje en pantalla "La edad no cumple con el estandar. No sea tan ingeniero" |
|  | 6.3. Si no corresponden, Volver a la pantalla de Registro.|

## Excepciones

| Error | Acción |
| -----| ---- |
|El modulo de persistencia no este disponible. <ClassNotFoundException> | Almacena en un archivo .log los datos del error y suspende la aplicación.|
| Error en acción de persistencia. <SQLException> | Almacena en un archivo .log los datos del error y muestra en pantalla un mensaje presentando la causa del error. |