# Weekly Meeting – Resumen y Seguimiento

## Sesion #6 – Fecha: 25/08/2025

### Descripcion tecnica usada

En esta sesion se observaron progresos significativos. El equipo presento un **frontend** inicial con **Next.js**, utilizando una plantilla elegida tras evaluar varias opciones. Se construyeron componentes basicos para el modulo de centralizacion de creditos y se inicio el diseno del layout principal. Paralelamente, se continuo trabajando en la definicion de la base de datos: se resolvieron dudas sobre tipos de datos, relaciones y claves primarias, y se selecciono **PostgreSQL** como gestor. Tambien se presento un avance del esquema de microservicios en **FastAPI**, aunque todavia sin integracion.

### Registro (Evidencia)

- Demostracion de la plantilla de **Next.js** adaptada al proyecto.
- Diagrama ER y archivos de migracion iniciales compartidos por el encargado de la base de datos.
- Commits en el repositorio con los primeros componentes del frontend y pruebas unitarias basicas.

### Conflictos presentados

- Diferencias de criterio sobre la estructura de algunas tablas en la base de datos (nombres de tablas y columnas).
- Retrasos en la construccion de uno de los microservicios debido a la curva de aprendizaje de **FastAPI**.
- Necesidad de definir pronto una interfaz clara entre frontend y backend para continuar el desarrollo.

### Tema tratado en la sesion

- Socializacion de la plantilla de **Next.js** y adaptacion al branding del proyecto.
- Discusion detallada del modelo de datos y decisiones respecto a tipos de campos, relaciones y normalizacion.
- Revision del diseno preliminar de microservicios y conversacion sobre autenticacion y autorizacion.
- Planificacion de como conectar el frontend con la API mediante endpoints REST.

### Objetivos para la proxima sesion

1. Finalizar el esquema de la base de datos y generar las migraciones iniciales.
2. Avanzar en la implementacion de los microservicios, centrandose en al menos un modulo funcional (por ejemplo, gestion de clientes o creditos).
3. Integrar el frontend con un endpoint de prueba para visualizar datos reales.
4. Documentar el proceso de instalacion y puesta en marcha del proyecto para facilitar la colaboracion.

### Implicados en la sesion

Miembros del equipo: **Alejandro Rios**, **Juan Camilo Villa**, **Julian Valencia**, **Marco Gomez** y **Santiago Idarraga**.

### Sugerencias

- Utilizar una herramienta de diagramacion (como dbdiagram.io) para compartir facilmente el modelo de datos con todo el equipo.
- Dividir el trabajo de microservicios en tareas mas pequenas y asignar pares para code-review.
- Consolidar un archivo `README` con instrucciones de instalacion y ejecucion del proyecto.

### Temas sugeridos para la proxima weekly

- Revision de la base de datos final y ajustes necesarios.
- Integracion inicial de un microservicio con el frontend.
- Definicion de estrategias de autenticacion (JWT, OAuth2) y permisos.
- Discusion sobre documentacion tecnica y estructura de la wiki.
