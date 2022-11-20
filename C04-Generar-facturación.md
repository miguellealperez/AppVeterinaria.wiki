### Generar

## Identificación
| Campo| Información|
| -----| ---- |
| Autor | Miguel Leal Perez -22/09/2022 |
| Nombre | Crear Facturación |
| Descripción | Generar una nueva facturación para un cliente por tipo de servicio y opcionalmente el generar el registro para la historia clínica de la mascota del cliente. |
| Datos entrada| ID del cliente, Registro para la historia clínica de la mascota, Tipo de procedimiento y valor. |
| Datos salida| Facturación. |
| Actor | usuario |
| Requerimiento  base  |[RQ04](requerimientos_app)
| Precondiciones  | Estar autenticado en la aplicación y haber hecho el registro del cliente. |
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/112134240/202880341-22a5207a-da48-45be-99df-79263642e037.png) |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Digitar los datos de entrada |  |
| 2. Hacer clic sobre el botón "Generar"| 3. Validar que los campos no estén vacíos |
| | 4. Validar que el valor del procedimiento no sea negativo|
| | 5. Generar el informe para la historia y la factura de la factura |

## Flujo Alterno
| Paso | Solución|
| -----| ---- |
| 3. Validar que los campos no estén vacíos | 3.1. Si están vacíos no se podrán registrar  |
|  | 3.2. Mensaje en pantalla "Campo de datos vacíos"|
|  | 3.3. Volver a la pantalla de registro. |

| Paso | Solución|
| -----| ---- |
|4. Validar que el valor del procedimiento no sea negativo | 4.1. Validar mediante expresiones regulares |
|  | 4.2. Si el número no cumple la estructura, Mensaje en pantalla "Valor no valido. No puede ser negativo."|
|  | 4.3. Volver a la pantalla de generar. |


## Excepciones

| Error | Acción |
| -----| ---- |
|El modulo de persistencia no este disponible. <ClassNotFoundException> | Almacena en un archivo .log los datos del error y suspende la aplicación.|
| Error en acción de persistencia. <SQLException> | Almacena en un archivo .log los datos del error y muestra en pantalla un mensaje presentando la causa del error. |