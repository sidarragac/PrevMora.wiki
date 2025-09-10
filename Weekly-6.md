# Weekly Meeting – Resumen y Seguimiento

## Sesion #7 – Fecha: 01/09/2025

### Descripcion tecnica usada

La reunion se centro en socializar el diseno final de la base de datos y en discutir como se presentaran los datos al cliente. Se reviso el diagrama entidad-relacion, se validaron las migraciones generadas y se abordo la forma de exponer la informacion mediante la API de **FastAPI**. Se propusieron distintos formatos de respuesta (JSON con paginacion, filtros y ordenamiento) y se converso sobre buenas practicas de serializacion. Ademas, se repartieron capitulos de la documentacion: cada integrante asumio la redaccion de un apartado (configuracion del proyecto, guia de desarrollo, uso de microservicios, etc.).

### Registro (Evidencia)

- Presentacion del diagrama ER final y version revisada de las migraciones en el repositorio.
- Notas con acuerdos sobre los formatos de respuesta y patrones de paginacion.
- Documentos compartidos para cada seccion de la documentacion asignada.

### Conflictos presentados

- Algunas discrepancias sobre el nivel de normalizacion de la base de datos y campos redundantes.
- Dudas acerca de que datos mostrar en las primeras pantallas y como ordenarlos (por ejemplo, creditos por fecha o por cliente).
- Necesidad de unificar estilo y tono en la documentacion escrita por diferentes autores.

### Tema tratado en la sesion

- Revision exhaustiva de la base de datos, comprobando que las tablas y relaciones satisfacen los requisitos funcionales.
- Discusion sobre el formato de salida de la API y los parametros que deberia admitir (filtros de busqueda, ordenamiento, paginacion).
- Asignacion de tareas de documentacion: guias de instalacion, conceptos de arquitectura, descripcion de microservicios y manual de usuario.
- Definicion preliminar de la interfaz de usuario para mostrar creditos y notificaciones al cliente.

### Objetivos para la proxima sesion

1. Terminar de escribir las secciones asignadas de la documentacion y subirlas a la wiki del proyecto.
2. Implementar los primeros endpoints de consulta (GET) con filtros y paginacion.
3. Disenar maquetas de como se mostraran los datos en el frontend para recibir retroalimentacion temprana.
4. Revisar y aprobar el esquema de autorizacion y roles para los servicios.

### Implicados en la sesion

Miembros del equipo: **Alejandro Rios**, **Juan Camilo Villa**, **Julian Valencia**, **Marco Gomez** y **Santiago Idarraga**.

### Sugerencias

- Revisar guias de estilo para documentar (por ejemplo, formato Markdown y convenciones de titulos) y asi garantizar uniformidad.
- Probar herramientas de documentacion automatica como **FastAPI Docs** y **OpenAPI** para generar ejemplos interactivos.
- Realizar una validacion cruzada del modelo de datos con un dataset de prueba para detectar posibles inconsistencias.

### Temas sugeridos para la proxima weekly

- Presentacion de las primeras maquetas de interfaz y feedback del equipo.
- Demostracion de endpoints implementados y pruebas basicas con clientes HTTP (Postman o cURL).
- Continuacion del desarrollo de microservicios y planificacion de notificaciones.
- Seguimiento del avance en la documentacion y correcciones.
