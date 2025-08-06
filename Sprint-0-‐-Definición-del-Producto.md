## Tabla de Contenidos
- [1. Generalidades del Proyecto](#1-generalidades-del-proyecto)
  * [1.1 Descripción del problema y su solución software](#11-descripción-del-problema-y-su-solución-software)
  * [1.2 Personas y roles del proyecto](#12-personas-y-roles-del-proyecto)
  * [1.3 Público objetivo y contexto](#13-público-objetivo-y-contexto)
  * [1.4 Descripción del proceso de interacción](#14-descripción-del-proceso-de-interacción)
  * [1.5 Glosario de términos](#15-glosario-de-términos)
- [2. Determinación de necesidades](#2-determinación-de-necesidades)
  * [2.1 Requisitos Funcionales](#21-requisitos-funcionales)
  * [2.2 Exploración de antecedentes](#22-exploración-de-antecedentes)
- [3. User Story Mapping y Backlog del Producto](#3-user-story-mapping-y-backlog-del-producto)
  * [3.1 Story Mapping](#31-story-mapping)
  * [3.2 Backlog](#32-backlog)
  * [3.3 Sprint 1 Planning](#33-sprint-1-planning)
- [4. Diseño de la Arquitectura](#4-diseño-de-la-arquitectura)
  * [4.1 Alcance](#41-alcance)
  * [4.2 Dimensiones del sistema y Requisitos no funcionales](#42-dimensiones-del-sistema-y-requisitos-no-funcionales)
  * [4.3 Descripción de componentes del sistema](#43-descripción-de-componentes-del-sistema)
  * [4.4 Diagrama de clases](#44-diagrama-de-clases)
  * [4.5 Diagrama de componentes del sistema](#45-diagrama-de-componentes-del-sistema)
  * [4.6 Diagrama entidad ralación](#46-diagrama-entidad-relación)
- [5. Diseño de Interfaces](#5-diseño-de-interfaces)
  * [5.1 Prototipo](#51-prototipo)
  * [5.2 Prueba de Prototipo](#52-prueba-de-prototipo)

---

## 1. Generalidades del Proyecto
### 1.1 Descripción del problema y su solución software

Actualmente, los procesos de gestión de cartera y cobranza de deudas se realizan de forma manual, lo que genera una alta carga operativa, elevados riesgos de errores humanos y ausencia de visibilidad en tiempo real. Cada gestor debe revisar hojas de cálculo o sistemas aislados para identificar cuentas vencidas, priorizar llamadas y registrar interacciones, sin contar con mecanismos automáticos para detectar quiénes están en riesgo de mora ni para enviar recordatorios preventivos. Esta dispersión de información y la falta de trazabilidad dificultan la toma de decisiones, al no existir un punto único donde supervisar el avance de metas, el historial de pagos y las promesas de pago de los clientes.

Para abordar estos retos, proponemos desarrollar una plataforma web de gestión integral de cobranza que centralice la carga y actualización de datos de pagos, permita clasificar deudores en tiempo real según criterios como antigüedad de la deuda, monto pendiente y score de riesgo, y automatice el envío de alertas y recordatorios (SMS, email o WhatsApp). La solución incluirá dashboards interactivos para analistas y gestores, con KPIs de recaudación, niveles de mora y cumplimiento de metas, y un portal de clientes donde puedan consultar saldos, confirmar promesas y realizar pagos digitales. Con validación de datos, conciliación automática entre sistemas y reportes exportables, esta herramienta mejorará la precisión, trazabilidad y eficiencia del proceso de cobranza, optimizando recursos y reduciendo la morosidad.

### 1.2 Personas y roles del proyecto

<div align="center">

| Nombre                              | Rol                                     | Correo Electrónico                  |
|-------------------------------------|------------------------------------------|-------------------------------------|
| Juan Camilo Villa Correa               | Analista / Scrum Master                 | [jcvillac@eafit.edu.co](mailto:jcvillac@eafit.edu.co) |
| Marco Gómez Patiño                 | Jefe de Producto / Diseñador de Producto | [mgomezp17@eafit.edu.co](mailto:mgomezp17@eafit.edu.co) |
| Santiago Idárraga Ceballos         | Arquitecto                              | [sidarragac@eafit.edu.co](mailto:sidarragac@eafit.edu.co) |
| Julian Estiven Valencia Bolaños    | DevOps                                  | [jevalencib@eafit.edu.co](mailto:jevalencib@eafit.edu.co) |
| Alejandro Ríos Muñoz               | Líder de Programación                   | [ariosm@eafit.edu.co](mailto:ariosm@eafit.edu.co) |
| Santiago Rodriguez Mojica          | Tester                                  | [srodrigu24@eafit.edu.co](mailto:srodrigu24@eafit.edu.co) |

</div>

### 1.3 Público objetivo y contexto

#### Contexto

Una entidad de microcréditos presta servicios financieros a trabajadores informales y microempresarios en zonas urbanas y rurales, con una cartera activa de 4.000 créditos y una morosidad significativa (más de 300 créditos en mora mensual). Actualmente, los procesos de cobranza son manuales, desorganizados y reactivos, lo que disminuye la eficacia en la recuperación de cartera.

#### Público objetivo:
El sistema a desarrollar está orientado principalmente a mejorar los procesos internos de gestión de cobranza preventiva dentro de la entidad financiera, impactando directamente a:

- Gestores de cobranza
- Analistas de cartera
- Clientes finales

#### Personas que interactuarán con el sistema
##### 1. Gestores de Cobranza

**Rol**: Ejecutan las llamadas de cobro y seguimiento a clientes en mora.

Interacción con el sistema:
- Visualización de clientes en riesgo de mora.
- Registro de contactos realizados (canal, fecha, hora, resultado).
- Recepción de alertas automáticas sobre próximos vencimientos o compromisos de pago incumplidos.

##### 2. Analistas de Cartera
**Rol**: Monitorean y supervisan el trabajo de los gestores, analizan datos de cartera, para garantizar su idoneidad.

Interacción con el sistema:
- Visualización de la información financiera (creditos, con su estado e historial de pagos).
- Capacidad para modificar datos en tiempo real.

##### 3. Clientes Finales
**Rol**: Son los beneficiarios de los microcréditos y quienes reciben la comunicación de parte del sistema.

Interacción con el sistema:

- Recepción de recordatorios automáticos vía SMS, WhatsApp o correo electrónico antes de la fecha de vencimiento.
- Capacidad de realizar pagos en la plataforma.
- Visualización del historial y plan de pagos.  

```mermaid
graph TD
    %% Actores principales
    GC[Gestores de Cobranza]
    AC[Analistas de Cartera]
    CF[Clientes Finales]
    
    %% Sistema central
    SGP{Sistema de Gestión Preventiva de Cobros}
    
    %% Servicios externos
    SMS[SMS / WhatsApp / Email]
    PP[Pasarela de Pago]
    
    %% Interacciones Gestores de Cobranza
    GC --> |Visualiza y modifica clientes en riesgo| SGP
    GC --> |Registra contactos a clientes| SGP

    %%SGP --> |Envía alertas de vencimiento<br/>Compromisos incumplidos| GC
    
    %% Interacciones Analistas de Cartera
    AC --> |Visualiza y modifica créditos| SGP
    SGP --> |Solicita reportes y KPIs| AC
    
    %% Interacciones Clientes Finales
    SGP --> |Envía recordatorios<br/>automáticos| SMS
    SMS --> |Entrega alertas de pago| CF
    SGP --> |Muestra historial y<br/>plan de pagos| CF
    CF --> |Realiza pagos| PP
    PP --> |Descarga comprobantes| SGP
    
    %% Estilos
    classDef gestores fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef analistas fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef clientes fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef sistema fill:#fff3e0,stroke:#e65100,stroke-width:3px
    classDef externo fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    
    class GC gestores
    class AC analistas
    class CF clientes
    class SGP sistema
    class SMS,PP externo
```

### 1.4 Descripción del proceso de interacción
- [Diagrama de Proceso de Interacción](https://www.canva.com/design/DAGvPbYOJz4/DDBquMMy8uRYCiSlwXdmmw/edit?utm_content=DAGvPbYOJz4&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)





### 1.5 Glosario de términos

#### Roles

* **Gestor de Cobranzas**  
  Persona responsable de contactar a los clientes con cartera vencida o en riesgo de mora. Registra gestiones, realiza acuerdos de pago y realiza seguimiento hasta la recuperación total o parcial de la deuda.

* **Analista de Cartera**  
  Profesional encargado de analizar el comportamiento de la cartera, segmentar clientes por riesgo, identificar patrones de mora, generar reportes y brindar soporte analítico para tomar decisiones estratégicas de cobranza.

* **Administrador del Sistema**  
  Usuario con acceso a configuraciones avanzadas de la WebApp. Administra roles, permisos, flujos de trabajo, integraciones y mantenimiento del sistema.

* **Cliente / Deudor**  
  Persona natural o jurídica con obligaciones financieras activas con la inmobiliaria (arriendos, cuotas de crédito, etc.), y que puede entrar en mora si no cumple con los pagos.

---

#### Conceptos Financieros y de Cobranza

* **Crédito**
  Producto financiero otorgado por la entidad. Aparece al inicio del proceso financiero y su objetivo es financiar al cliente.

* **Promesa de Pago** 
  Compromiso informal asumido por el cliente durante la cobranza. Aparece cuando hay retraso y el gestor contacta al cliente. Su objetivo es intentar recuperar una deuda vencida.

* **Cobro Preventivo**  
  Estrategia enfocada en contactar al cliente antes del vencimiento de la obligación, a través de recordatorios o alertas, para evitar la mora.

* **Cobro Reactivo**  
  Acción de cobrar una obligación solo después de que ha vencido. Es menos efectiva y más costosa.

* **Sistema Predictivo de Mora**  
  Herramienta que, con base en datos históricos (pagos, compromisos, comportamiento), estima el riesgo de mora futura y ayuda a priorizar gestiones.

* **Agenda Inteligente de Cobros**  
  Organización automática de las tareas diarias del gestor según urgencia, historial del cliente, monto, promesas de pago y riesgos.

* **Canales de Comunicación Integrados**  
  Medios (WhatsApp, SMS, Email) que se usan desde la misma plataforma para gestionar cobros y dejar trazabilidad.

* **Trazabilidad de Gestión**  
  Registro cronológico y centralizado de todas las acciones realizadas con cada cliente (llamadas, mensajes, acuerdos, etc.).

* **Duplicidad de Gestión**  
  Problema que ocurre cuando múltiples gestores contactan al mismo cliente sin saberlo, generando molestia y pérdida de tiempo.

---

#### Funcionalidades

* **Dashboard de Cartera**
  Vista general del estado de la cartera (total vencida, corriente, recuperada, etc.), con gráficos y KPIs.

* **Registro de Gestiones**
  Módulo donde el gestor anota cada acción realizada con un cliente y su resultado.

* **Alertas y Recordatorios**
  Notificaciones automatizadas para recordar próximas gestiones, vencimientos o pagos.

* **Automatización de Cobros**
  Envío automático de correos, mensajes SMS o WhatsApp a clientes con obligaciones vencidas.

* **Reporte de Recuperación**
  Informe que muestra el porcentaje de cartera recuperada en un período determinado.

* **Historial de Pagos**
  Detalle cronológico de todos los pagos realizados por el cliente.

---

#### Términos Técnicos

* **Detección Temprana de Riesgo**  
  Algoritmo que identifica clientes que podrían entrar en mora y activa alertas o tareas para gestión inmediata.

* **Centralización de Datos**  
  Eliminación de archivos Excel individuales en favor de una única plataforma con información consolidada, actualizada y trazable.

* **Gestión Multicanal desde la WebApp**  
  Posibilidad de enviar mensajes de WhatsApp, SMS y correos electrónicos directamente desde la plataforma.

* **Indicadores de Recuperación**  
  Métricas automáticas como porcentaje de recuperación mensual, cantidad de contactos efectivos y cumplimiento de promesas de pago.

* **Segmentación de Clientes**  
  Agrupación de clientes según su riesgo, historial, zona geográfica o tipo de producto para estrategias de cobranza más efectivas.

---

## 2. Determinación de necesidades
### 2.1 Requisitos Funcionales

| Sesión                             | Sesión # 1 Fecha: 28/7/2025 |
|------------------------------------|----------------------------|
| **Descripción técnica usada**      | Entrevista: Nos reunimos con el Product Owner para hacerle preguntas y aclarar dudas respecto a el contexto del problema. |
| **Registro (Evidencia)**           | Grabación y capturas de la reunión así como el material compartido con nosotros por el Product Owner. |
| **Conflictos presentados**         | Incertidumbre al no tener órdenes específicas de lo que se quiere en la solución, la dinámica implicaba que nosotros ideáramos un mecanismo para mejorar el proceso manual actual. |
| **Tema tratado en la sesión**      | Contextualización del proceso a automatizar y mejorar, así como trasfondo del sistema de pagos y registro de la información |
| **Implicados en la sesión**        | Miembros del equipo (David Ortiz, Alejandro Ríos, Juan Camilo Villa, Julian Valencia, Marco Gomez, Santiago Idarraga) |

---

| Sesión                             | Sesión # 2 Fecha: 3/8/2025 |
|------------------------------------|----------------------------|
| **Descripción técnica usada**      | Reunión: Se reúne el equipo de trabajo para hacer una retrospectiva con toda la información que tenemos y empezar a planear detalles del proyecto. |
| **Registro (Evidencia)**           | Grabación y capturas de la reunión. |
| **Conflictos presentados**         | Interpretación de las tareas a presentar en el sprint 0 y planificación en varios aspectos para el desarrollo del proyecto. |
| **Tema tratado en la sesión**      | Antecedentes de aplicativos similares, posibilidades de arquitectura, posibilidades de tecnologías, asignación de issues, establecimiento de identidad del equipo y proyecto, temas a consultar próximamente. |
| **Implicados en la sesión**        | Miembros del equipo (Alejandro Ríos, Juan Camilo Villa, Julian Valencia, Marco Gomez, Santiago Idarraga, Santiago Rodriguez) |
### 2.2 Exploración de antecedentes

---

## 3. User Story Mapping y Backlog del Producto
### 3.1 Story Mapping
<p align="center">
  <a href="">
    <img src="https://github.com/user-attachments/assets/0d1d6380-221c-4726-885f-1c953ede8230" 
         alt="StoryMapping" 
         width="600">
  </a>
</p>

**Link Miro:** https://miro.com/app/board/uXjVJZ64ux8=/?share_link_id=485625247050

### 3.2 Backlog

<p align="center">
  <a href="https://github.com/users/sidarragac/projects/7">
    <img src="https://github.com/user-attachments/assets/94f13440-23cc-48c0-8458-5a542bce0352" 
         alt="Backlog" 
         width="600">
  </a>
</p>
<p align="center">
  <a href="https://github.com/users/sidarragac/projects/7">
    <img src="https://github.com/user-attachments/assets/b02b85e2-9274-469a-928d-1dac3b9b7b44" 
         alt="Sprint1" 
         width="600">
  </a>
</p>

**Link Backlog:** https://github.com/users/sidarragac/projects/7

### 3.3 Sprint 1

<div align="center">

| Historia de Usuario | Responsable | Tamaño |
|-------------------|------------|--------|
| HU01 - Centralización de Créditos | Marco Gomez y Santiago Mojica | L |
| HU02 - Filtrado personalizado de cuentas | Alejandro Rios y Santiago Idarraga| S |
| HU03 - Envío de Recordatorios Automáticos | Julian Valencia| L |
| HU04 - Registro de Interacciones | Alejandro Rios y Camilo Villa| M |
| HUNF14 - Confiabilidad | Julian Valencia | M |
| HUNF17 - Escalabilidad | Santiago Idarraga | M |

</div>

## 4. Diseño de la Arquitectura
### 4.1 Alcance
**Problemática actual**: La carga manual de datos genera alto consumo de tiempo y riesgo de imprecisiones (riesgo operativo). La falta de análisis automatizado limita la toma de decisiones basada en información histórica.

**Alcance del MVP**: Desarrollar las funcionalidades core para centralizar y automatizar los procesos básicos de gestión de cobranza preventiva mediante una plataforma web que incluye:

- **Carga automática de datos** - Procesamiento automático de archivos Excel
- **Filtros personalizados** - Segmentación de créditos mediante criterios específicos
- **Recordatorios automáticos** - Envío programado de alertas de pago
- **Registro de interacciones** - Trazabilidad completa de contactos con clientes
- **Gestión en tiempo real** - Visualización y actualización inmediata de datos


### 4.2 Dimensiones del sistema y Requisitos no funcionales.



#### Tiempos esperados, usuarios, peticiones y dimensiones del sistema

El sistema está destinado a una entidad de microcréditos que atiende actualmente a 4.000 clientes con créditos activos, ubicados tanto en zonas urbanas como rurales. Actualmente se realizan más de 300 llamadas de cobro diarias por parte de un equipo de 12 gestores de cobranza. A partir de esto, se define que el sistema debe poder manejar:

- **Cantidad de usuarios esperados**:
  - Usuarios concurrentes: hasta 12 (gestores y supervisores)
  - Usuarios totales del sistema: entre 20 y 30 incluyendo administradores y analistas
- **Solicitudes al sistema por segundo**:
  - Promedio estimado: entre 1 y 3 RPS (peticiones por segundo), especialmente en horarios de alta gestión
  - Pico estimado: hasta 10 RPS durante eventos de consolidación o generación de reportes
- **Volumen de datos**:
  - Más de 4.000 registros de crédito activos
  - Gestión de interacciones históricas de cobranza (trazabilidad de llamadas, mensajes y promesas de pago)
  - Múltiples canales de contacto (SMS, WhatsApp, correo electrónico)

#### Consideraciones de rendimiento

- El sistema debe ofrecer una experiencia fluida, con tiempos de respuesta menores a 2 segundos para el 95% de las peticiones.
- Debe soportar la ejecución simultánea de procesos como generación de alertas, envío de comunicaciones automáticas y actualización del estado de pagos.

#### Requisitos No Funcionales

##### HUNF14 - Confiabilidad

**Descripción**:  
Como usuario del sistema, quiero que la aplicación esté disponible el 90.0% del tiempo, para no experimentar interrupciones que afecten mi trabajo.

**Criterios de Aceptación**:
- El sistema debe estar desplegado con una arquitectura que garantice alta disponibilidad.
- Debe monitorearse el uptime mensualmente y mantenerse ≥ 90.0%.
- Deben existir alertas automáticas en caso de caída de servicios.
- Se deben hacer pruebas de recuperación automática ante fallas.

---

##### HUNF17 - Escalabilidad

**Descripción**:  
Como arquitecto del sistema, quiero que los servicios del sistema se puedan escalar de forma independiente, para optimizar el uso de recursos y soportar crecimiento sin afectar la operación.

**Criterios de Aceptación**:
- Los servicios deben estar desacoplados (por ejemplo, usando microservicios o contenedores).
- Se debe poder escalar individualmente al menos el servicio de autenticación, base de datos y frontend.
- Deben existir pruebas de carga que verifiquen la escalabilidad individual.

---

##### HUNF14 - Mantenibilidad

**Descripción**:  
Como desarrollador, quiero que el código siga estándares de estilo y esté bien documentado, para facilitar su mantenimiento y entendimiento por parte de cualquier miembro del equipo.

**Criterios de Aceptación**:
- El código Python debe seguir la guía PEP8 y pasar flake8 sin errores.
- El código TypeScript debe seguir ESLint con la configuración estándar del proyecto.
- Todos los endpoints de la API deben estar documentados en Swagger.
- Los nuevos commits no deben romper las reglas de linting ni la documentación.

---

##### HUNF12 - Portabilidad

**Descripción**:  
Como usuario móvil, quiero poder instalar la aplicación como una PWA en mi dispositivo, para poder acceder a ella fácilmente sin necesidad de abrir el navegador cada vez.

**Criterios de Aceptación**:
- La aplicación debe ser instalable en Windows, MacOS y Linux como PWA.
- Debe funcionar sin conexión en al menos la página de inicio.

---

##### HUNF15 - Seguridad

**Descripción**:  
Como administrador del sistema, quiero que solo personal autorizado pueda acceder a información confidencial, para proteger la privacidad de los datos y cumplir con las normativas.

**Criterios de Aceptación**:
- Debe haber control de acceso basado en roles.
- El acceso a endpoints con datos sensibles debe requerir autenticación y permisos específicos.
- Las rutas protegidas deben devolver error 403 a usuarios sin autorización.

---

##### HUNF17 - Rendimiento

**Descripción**:  
Como usuario final, quiero que las solicitudes al sistema respondan en menos de 2 segundos, para tener una experiencia fluida incluso con muchos usuarios conectados.

**Criterios de Aceptación**:
- El tiempo de respuesta promedio en pruebas debe ser ≤ 2 segundos para el 95% de las peticiones.
- El sistema debe soportar al menos 100 usuarios simultáneos sin degradación perceptible.
### 4.3 Descripción de los componentes
### 4.4 Diagrama de Clases
### 4.5 Diagrama de componentes del sistema
### 4.6 Diagrama entidad ralación

## 5. Diseño de Interfaces
### 5.1 Prototipo
### 5.2 Prueba de Prototipo