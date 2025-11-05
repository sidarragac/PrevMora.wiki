# Weekly Meeting – Resumen y Seguimiento

Sesion #13 – Fecha: 06/10/2025

### Descripcion tecnica usada

La decimotercera sesion se enfoco en la integracion de modulos y la automatizacion de flujos. Se conectaron las rutas de la API con el frontend para obtener datos en tiempo real. Se creo un workflow en n8n para enviar notificaciones por correo cuando se registran nuevos prestamos y se configuro Zapier para enviar mensajes a un canal de Slack interno. Ademas, se implementaron pruebas unitarias y de integracion con Pytest y React Testing Library, alcanzando una cobertura inicial del 40 %.

### Registro (Evidencia)

- Workflows de n8n y Zapier documentados en el repositorio.
- Pruebas unitarias anadidas al repositorio con informes de cobertura.
- Capturas de pantalla de la integracion frontend-backend funcionando.

### Conflictos presentados

- Problemas de CORS al conectar el frontend con el backend en diferentes dominios.
- Configuracion inicial compleja de n8n y Zapier para flujos bidireccionales.
- Necesidad de refactorizar algunos servicios para facilitar las pruebas.

### Tema tratado en la sesion

- Integracion y demostracion de flujos automatizados con n8n y Zapier.
- Revision de la arquitectura de pruebas y definicion de metricas de calidad.
- Planificacion de refactor para separar logica de negocio y controladores.

### Objetivos para la proxima sesion

- Elevar la cobertura de pruebas a al menos 60 %.
- Optimizar el rendimiento de consultas en la base de datos.
- Elaborar manual de usuario preliminar para feedback de usuarios piloto.

### Implicados en la sesion

Alejandro Rios, Juan Camilo Villa, Julian Valencia, Marco Gomez, Santiago Idarraga y experto en automatizacion de flujos (invitado).

### Sugerencias

- Implementar capas de abstraccion para facilitar la inyeccion de dependencias y pruebas.
- Documentar paso a paso la configuracion de n8n y Zapier para nuevos integrantes.
- Monitorizar la latencia de la API y establecer umbrales de rendimiento.

### Temas sugeridos para la proxima weekly

- Refactorizacion y mejoras de rendimiento.
- Avances en la cobertura de pruebas y automatizacion de regresion.
- Presentacion de un manual de usuario preliminar a un grupo de prueba.
