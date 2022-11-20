### Generar

## Identificación
| Campo| Información|
| -----| ---- |
| Autor | Miguel Leal Perez 22/09/2022 |
| Nombre | Agendar cita |
| Descripción | Agendar una cita para un cliente con fecha, hora y que se le notifique vía email  |
| Datos entrada| correo del cliente, fecha y hora dispuestos por el cliente. |
| Datos salida| Notificación vía email |
| Actor | Veterinario |
| Requerimiento  base  |[RQ05](requerimientos_app)
| Precondiciones  | Estar autenticado en la aplicación y haber hecho el registro del cliente. |
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/112134240/202883290-67b9bfd7-2ea8-45ee-b256-ebafa713df97.png) |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Digitar los datos de entrada |  |
| 2. Hacer clic sobre el botón "Agendar"| 3. Validar que los campos no estén vacíos. |
| | 4. Validar que la fecha y hora estén disponibles.|
| | 5. Enviar el correo electrónico. |

## Flujo Alterno
| Paso | Solución|
| -----| ---- |
| 3. Validar que los campos no estén vacíos | 3.1. Si están vacíos no se podrán registrar  |
|  | 3.2. Mensaje en pantalla "Campo de datos vacíos"|

| Paso | Solución|
| -----| ---- |
|4. Validar que la fecha y hora estén disponibles. | 4.1.  |
|  | 4.2. |
|  | 4.3. |

| Paso | Solución|
| -----| ---- |
|5. Enviar el correo electrónico. | 5.1.  |
|  | 5.2. |
|  | 5.3. |

## Excepciones

| Error | Acción |
| -----| ---- |
|El modulo de persistencia no este disponible. <ClassNotFoundException> | Almacena en un archivo .log los datos del error y suspende la aplicación.|
| Error en acción de persistencia. <SQLException> | Almacena en un archivo .log los datos del error y muestra en pantalla un mensaje presentando la causa del error. |