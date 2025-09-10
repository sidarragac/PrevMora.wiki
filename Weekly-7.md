# Weekly Meeting – Resumen y Seguimiento

## Sesion #8 – Fecha: 04/09/2025

### Descripcion tecnica usada

Esta weekly sirvio como puente entre la socializacion del modelo de datos y la compilacion final de requisitos.  Se revisaron los progresos en la integracion del frontend con la API y se evaluo el comportamiento de los primeros endpoints desarrollados.  Se discutio la configuracion de GitHub Actions para ejecutar pruebas automaticas en cada pull request, asi como la posibilidad de utilizar herramientas de automatizacion externa (n8n o Zapier) para orquestar flujos de negocio.  Tambien se retomaron las dudas surgidas en la documentacion y se acordo unificar criterios.

### Registro (Evidencia)

  * Historial de commits con la integracion inicial entre Next.js y los microservicios de FastAPI.
  * Logs de ejecucion de GitHub Actions demostrando pruebas exitosas y fallidas.
  * Documentos compartidos con actualizaciones de la wiki y correcciones de estilo.

### Conflictos presentados

  * Configuracion de variables de entorno y secretos en GitHub Actions para desplegar servicios sin exponer credenciales.
  * Problemas de CORS al consumir los endpoints desde el frontend durante las pruebas.
  * Discusion sobre que funcionalidades automatizar con herramientas externas y cuales mantener dentro de los microservicios.

### Tema tratado en la sesion

  * Revision de la integracion frontend‑backend y deteccion de errores de comunicacion (cabeceras, rutas, formatos).
  * Configuracion inicial de GitHub Actions para pruebas de linting y ejecucion de unit tests.
  * Exploracion de herramientas de automatizacion como n8n o Zapier para el envio de notificaciones y la orquestacion de eventos.
  * Ajustes y correcciones en la documentacion generada por el equipo.

### Objetivos para la proxima sesion

  1. Resolver los problemas de CORS e integrar completamente al menos un flujo de negocio (por ejemplo, consulta y actualizacion de creditos).
  2. Configurar variables de entorno seguras en GitHub Actions y documentar el procedimiento.
  3. Decidir que procesos se automatizaran externamente y cuales se manejaran internamente.
  4. Consolidar la documentacion en un solo formato y preparar un borrador de requisitos compilados para la siguiente reunion.

### Implicados en la sesion

Miembros del equipo: Alejandro Rios, Juan Camilo Villa, Julian Valencia, Marco Gomez y Santiago Idarraga.

### Sugerencias

  * Investigar sobre politicas de CORS y mejores practicas para APIs publicas y privadas.
  * Revisar ejemplos de flujos en n8n para evaluar su viabilidad en el proyecto.
  * Generar plantillas reutilizables en GitHub Actions para pruebas y despliegues futuros.

### Temas sugeridos para la proxima weekly

  * Presentacion de los requisitos compilados y validacion con todos los miembros.
  * Analisis de los flujos automatizados y definicion de responsabilidades.
  * Planificacion del cronograma de desarrollo basado en los requisitos compilados.
  * Preparacion de un roadmap para la entrega del MVP.
