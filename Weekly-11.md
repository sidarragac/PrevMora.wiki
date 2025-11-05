# Weekly Meeting – Resumen y Seguimiento

Sesion #12 – Fecha: 29/09/2025

### Descripcion tecnica usada

En esta sesion el equipo presento el esqueleto de la API usando FastAPI y el prototipo inicial de la interfaz web con Next.js y TailwindCSS. Se implementaron rutas basicas para autenticacion y CRUD de entidades principales (usuarios, prestamos, pagos). En el frontend se crearon componentes de navegacion y formularios reactivos. Se definio la estrategia de autenticacion con JWT y se integro un proveedor de correo electronico para verificacion de usuarios.

### Registro (Evidencia)

- Primer commit funcional del backend con rutas y controladores basicos.
- Frontend con paginas de login, registro y tablero de inicio.
- Documentacion de la API generada automaticamente con OpenAPI/Swagger.

### Conflictos presentados

- Retos para sincronizar los contratos de la API entre backend y frontend.
- Ajustes a la interfaz para cumplir con estandares de accesibilidad.
- Diferencias en la interpretacion de validaciones de entrada y manejo de errores.

### Tema tratado en la sesion

- Demostracion de la API y prototipo web; revision colectiva del codigo.
- Discusion sobre la integracion de servicios de terceros (correo y SMS).
- Definicion de politicas de seguridad: autenticacion y autorizacion.

### Objetivos para la proxima sesion

- Completar las rutas CRUD faltantes y mejorar la capa de servicios.
- Disenar componentes adicionales del frontend (dashboards, reportes).
- Implementar pruebas unitarias iniciales tanto en backend como en frontend.

### Implicados en la sesion

Todo el equipo de desarrollo: Alejandro Rios, Juan Camilo Villa, Julian Valencia, Marco Gomez y Santiago Idarraga.

### Sugerencias

- Alinear continuamente el contrato de la API con herramientas como OpenAPI Generator.
- Revisar las reglas de diseno de interfaz para asegurar usabilidad y accesibilidad.
- Integrar las pruebas en la pipeline de CI/CD para detectar fallos tempranamente.

### Temas sugeridos para la proxima weekly

- Avances en pruebas automatizadas y cobertura.
- Integracion de servicios de notificacion (correo/SMS) en una ruta de prueba.
- Revision del performance inicial y posibles optimizaciones.
