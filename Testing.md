## Objetivos de las pruebas
### Asegurarse del correcto funcionamiento en cada uno de sus apartados
* Front-End (Validaciones de formularios, correcta interaccion del usuario)
* Back-End (Logica de Flask y base de datos)
* Principales funcionalidades (Register, Login, Creacion de habitos y seguimiento diario)

## Tipos de pruebas realizadas 
1. Pruebas Manuales
* Navegación por la app desde diferentes dispositivos

* Prueba de flujo completo: login → crear hábito → marcar completado → Editar habito → ver historial → Eliminar habito

* Validaciones en formularios (campos vacíos, caracteres especiales, etc.)

2. Pruebas Funcionales
* Comprobación de rutas:

    * /user/:id carga correctamente

    * /login redirige si ya estás logueado

    * /Register Registra correctamente a los usuarios en la base de datos

3. Pruebas de Base de Datos
* Inserciones, actualizaciones y eliminaciones de registros

* Consultas para estadísticas y seguimiento diario


## Enlace a la planilla de testing:
https://docs.google.com/spreadsheets/d/1h8BDFZCS65-ioSNV-7Rtss3nuyWggeW3lVopyKRLCx0/edit?gid=1883907485#gid=1883907485