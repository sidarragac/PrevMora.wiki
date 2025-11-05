# Weekly Meeting – Resumen y Seguimiento

Sesion #11 – Fecha: 22/09/2025

### Descripcion tecnica usada

En la undecima sesion se consolido la arquitectura definitiva y se iniciaron las configuraciones tecnicas. Se creo un repositorio monorepo con subdirectorios para backend, frontend y automatizaciones. Se configuraron las herramientas de integracion continua (GitHub Actions) para realizar pruebas automaticas y despliegues en un entorno de staging. Tambien se diseno el esquema de la base de datos en SQL Server y se valido con los casos de uso.

### Registro (Evidencia)

- Repositorio configurado con estructura de carpetas y README actualizado.
- Configuracion inicial de GitHub Actions para pruebas y linting.
- Diagramas de base de datos y scripts de creacion versionados.

### Conflictos presentados

- Problemas al decidir entre base de datos relacional y una solucion NoSQL para algunas entidades dinamicas.
- Discusion sobre el uso de Docker para desarrollo vs. instalaciones locales.
- Necesidad de ajustar permisos de acceso en el repositorio para proteger ramas principales.

### Tema tratado en la sesion

- Aprobacion de la arquitectura final y definicion de la estructura del repositorio.
- Seleccion de herramientas de CI/CD y configuracion de pipelines basicos.
- Revision y validacion del modelo de datos con los requisitos funcionales.

### Objetivos para la proxima sesion

- Desarrollar el esqueleto de la API en FastAPI con rutas basicas.
- Crear componentes iniciales del frontend en Next.js con TailwindCSS.
- Documentar el proceso de despliegue a staging y probarlo end-to-end.

### Implicados en la sesion

Alejandro Rios, Juan Camilo Villa, Julian Valencia, Marco Gomez, Santiago Idarraga y responsable de base de datos (invitado).

### Sugerencias

- Mantener las pipelines de CI/CD simples al inicio y anadir complejidad gradualmente.
- Realizar sesiones de pair programming para compartir conocimiento sobre FastAPI y Next.js.
- Asegurarse de que el esquema de la base de datos contemple escalabilidad y normalizacion adecuada.

### Temas sugeridos para la proxima weekly

- Presentacion del prototipo de la API y frontend.
- Definicion de convenciones de codificacion y revision de codigo.
- Planificacion del Sprint 1 con estimaciones basadas en historias de usuario.
