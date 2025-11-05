# Weekly Meeting – Resumen y Seguimiento

Sesion #14 – Fecha: 13/10/2025

### Descripcion tecnica usada

En esta sesion el equipo se concentro en la refactorizacion de codigo y mejoras de rendimiento. Se optimizaron consultas a la base de datos mediante indices y tecnicas de paginacion. Tambien se aislo la logica de negocio en servicios independientes, mejorando la mantenibilidad. Se incremento la cobertura de pruebas al 65 % y se anadio monitoreo basico con Prometheus y Grafana para observar metricas como tiempos de respuesta y uso de recursos.

### Registro (Evidencia)

- Commits con refactorizacion de servicios y optimizacion de consultas.
- Dashboards iniciales de Grafana para monitorizar la API en staging.
- Resultados de pruebas de estres mostrando mejoras en tiempos de respuesta.

### Conflictos presentados

- Algunas optimizaciones afectaron funcionalidades, requiriendo rollback parcial.
- Desafios en la configuracion de Prometheus en entornos de desarrollo y produccion.
- Necesidad de priorizar entre nuevas funcionalidades y deuda tecnica.

### Tema tratado en la sesion

- Presentacion de mejoras de rendimiento y resultados de pruebas de carga.
- Discusion sobre balancear el trabajo entre desarrollo de nuevas features y resolucion de deuda tecnica.
- Revision del manual de usuario preliminar y retroalimentacion recibida.

### Objetivos para la proxima sesion

- Completar las funcionalidades pendientes del MVP (gestion de cobranzas y reportes).
- Elevar la cobertura de pruebas a 75 % incluyendo pruebas de integracion completas.
- Integrar feedback del manual de usuario en la interfaz y flujos de negocio.

### Implicados en la sesion

Alejandro Rios, Juan Camilo Villa, Julian Valencia, Marco Gomez y Santiago Idarraga.

### Sugerencias

- Automatizar el despliegue de Prometheus y Grafana mediante scripts o Docker Compose.
- Establecer criterios claros para decidir cuando abordar deuda tecnica vs. nuevas funcionalidades.
- Continuar recopilando feedback de usuarios piloto para asegurar que las mejoras de rendimiento no afecten la usabilidad.

### Temas sugeridos para la proxima weekly

- Revision de las funcionalidades finales del MVP.
- Estrategias para incrementar la cobertura de pruebas y pruebas de usuario.
- Plan de despliegue a produccion y contingencias.
