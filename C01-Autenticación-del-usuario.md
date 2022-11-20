### Autenticarse

## Identificación
| Campo| Información|
| -----| ---- |
| Autor | Miguel Leal Perez -22/09/2022 |
| Nombre | Crear Autenticación |
| Descripción | Autenticar el usuario con un correo electrónico y una contraseña alfanumérica. |
| Datos entrada| correoelectrónico y contraseña del usuario|
| Datos salida| Direccionamieto a la página principal de la app |
| Actor | Veterinario |
| Requerimiento  base  |[RQ01](requerimientos_app)
| Precondiciones  | El correo y contraseña del usuario debe haber sido suministrado al desarrollador para incluirlo en la base de datos|
| Postcondiciones | N/A |
| Mockup|![image](https://user-images.githubusercontent.com/112134240/193136232-ba078ee1-5597-4954-95cd-1511cab3268a.png)|

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Digitar los datos de entrada |  |
| 2. Hacer click sobre el botón "Ingresar"| 3. Validar que los campos no estén vacíos  |
| | 4. Validar que el correoelectrónico sea valido|
| | 5. Validar que la contraseña sea alfanúmerica|
| | 6. Validar que los datos ingresados correspondan

## Flujo Alterno
| Paso | Solución|
| -----| ---- |
| 3. Validar que los campos no estén vacíos | 3.1. Si están vacios no se podrán validar  |
|  | 3.2. Mensaje en pantalla "Campo de datos vacíos"|
|  | 3.3. Volver a la pantalla de autenticación|

| Paso | Solución|
| -----| ---- |
| 4. Validar que el correoelectrónico sea valido | 4.1. Validar mediante expresiones regulares |
|  | 4.2. Si el correo electrónico no cumple la estructura, Mensaje en pantalla "Correo electrónico no valido."|
|  | 4.3. Volver a la pantalla de autenticación|

| Paso | Solución|
| -----| ---- |
| 5. Validar que la contraseña sea alfanúmerica | 5.1. Validar mediante expresiones regulares |
|  | 5.2. Si la contraseña no cumple la estructura, Mensaje en pantalla "Contraseña no cumple con el estandar."|
|  | 5.3. Volver a la pantalla de autenticación|

| Paso | Solución|
| -----| ---- |
| 6. Validar que los datos ingresados correspondan | 6.1. Validar que correspondan los datos |
|  | 6.2. Si corresponde, continuará a la página principal de la app. Caso contrario, Mensaje en pantalla "La combinación de caracteres no corresponden al usuario registrado" |
|  | 6.3. Si no corresponden, Volver a la pantalla de autenticación|

## Excepciones

| Error | Acción |
| -----| ---- |
|El modulo de persistencia no este disponible. <ClassNotFoundException> | Almacena en un archivo .log los datos del error y suspende la aplicación.|
| Error en acción de persistencia. <SQLException> | Almacena en un archivo .log los datos del error y muestra en pantalla un mensaje presentando la causa del error. |