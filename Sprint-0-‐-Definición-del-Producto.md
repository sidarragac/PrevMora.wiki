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
  * [4.3 Descripción de los componentes](#43-descripción-de-los-componentes)
  * [4.4 Diagrama de clases](#44-diagrama-de-clases)
  * [4.5 Diagrama de componentes del sistema](#45-diagrama-de-componentes-del-sistema)
  * [4.6 Diagrama entidad relación](#46-diagrama-entidad-relación)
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
<div align="center">
   <img width="1200" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/d7838624-209b-4bae-a107-96f0b0adf7f3" />
</div>

- [Diagrama de Proceso de Interacción](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=PrevMora.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22P%C3%A1gina-1%22%20id%3D%22Cuhpoj1mnxsxUMk1FBUq%22%3E7V1Ze6s2Gv41vkwe9uXSWWemTZpJpp2euZmHgGLT2sZH4Gy%2FvhKb4ZNsYywj%2BTTnojUKYHj1fvsneWRezt9vcbCc3iURmo0MLXofmVcjwzB0SyP%2FoyMfxYjum34xMsFxVI6tB57iT1QOlhdOVnGE0taJWZLMsnjZHgyTxQKFWWsswDh5a5%2F2ksza37oMJogZeAqDGTv63zjKpsWoZ7jr8X%2BgeDKtvll3yvebB9XJ5Zuk0yBK3hpD5vXIvMRJkhWf5u%2BXaEbRq3AprrvZ8Nf6wTBaZF0uePh%2Bb%2F%2F%2F4o%2FHny9uX%2BbRZ%2Fx5P%2FvXWXmX12C2Kl94HGYJLp84%2B6hgIA%2B%2FpB9X81lxgnnxinAWE6B%2BDp7R7CFJ4yxOFuSU5yTLknnjhPEsntA%2FZMmSjE6z%2BYwc6ORjsspm8QJd1lOnkUH2tapnJLdD742h8jVvUTJHGf4gp5R%2FrUhXcs427OL4bT2BZnnKtDF3TjkWlJSZ1Ddeo0o%2BlMDuAbLBgMzg%2BzaNM%2FS0DEJ6%2FEZkqY1UkC4LhF7idxSJQekM4nRmWixQum9woFqPCgfLZsD65yIO42RkOMGcwrJ4Tpc1Ag0IcbJaRBScnEY7ABWAn6m14dN9jUWPB97ReOayPLs0Rhc33wKqNWO0QFRRrsgr04GRecNiOE3mz6t0GPyMNn41ng38PA583rHg01n8xmGIUkI97ZaAhwN6iweEX%2BLcyFE0x4tgFqc5nvnxZUBeHwfSyVkbqEoHehzRHpScur8%2FurcozY1RiW3yjIPFZ6CcJtC9NpMtS7YmqL6sZXLaqHHAz1Fuz8Cv6SrAPOWr2hTornJzwDH7uTom%2Fk6GgxSNLs3RhR7kzivGxL4HslWy7Simkg2LwfCR6ITgeYZChHOdALH8vqK8Tel%2FMJoQ3YwpyZcYvcbBnECDdnJXgi%2FmqmYLDdYWXi9eqSKodDFhbH2EqzmJ58TLyNTz1Twf4KtL1w6sObzEKAjjnMnmooL2foVeAx7RpStcTTVITVbhciG9LD1gxU0apKzW0YNzj4avx3EqAEhoEY1p1oUcLRISb7RAaSO4ESIUtVIyLEANBGwOANUYRrMgi1%2FbiRweKuU3PCQxeZJ1fOLarQmAvE2TFQ5ReVEz77LnfbIAT1DG3Cefovql%2B8%2BaxZrQ8YRMU0DN5wMm90%2FJk1TOXzBJpBOfeK8ggWPKVi0WJ7TeQv1wFqRpHG5jP3qPs9%2FLv9DP3%2Bj4uV0eXb03Trv6qA6ICfj4vXnQuIoeri%2FLj6rrNs5JQeFt711aqYKjHQIORWTXcv1zv%2FHPM1uEsvrKsuPZ55WZqe7lm%2Be%2Bo63%2FWcOKN%2BtHZPGy9sw2xm8Sowzo7Foc8R7U2bXZLPgVWkUKOFkmyCzUOTNpmtDmmJMwWwWz%2BDO3KFdBlhTmhN7q%2Bj3M%2F%2F%2BA40UYL2mWQTEvizE2ji0dYjYFPp6QWDbHt4oHbuKZeomwM0c5LDk53RaWOVlL0ioeEEB0XenoVjduR1xRzEVTti4FqrTOdclDj41Xf4vTtSotladiOIKw1PGkw8haJAakPcJS4U72Tt%2B5qowo4juf6ZbXlhStp7d8BkUO3miDb0ymKvhonLakJ6T7PLGpbX8weIHlti4gH4pnEOqqO6xdP4ioB0WQ57bnNwl%2Bpp1rtrmD4%2FnRA8IxgQLhXcTfHV1aHSWk8ohUkRDQOOHAZoiuAqID%2BYCpO0Hyoetcy3dcsjtH0sprRfytIv82xpZCshaMb0254ApJf0JXNu7UVD7TMQWJ2JnQPRktinWuybCOBEoZpv6UYv6nK71dyGPtEa3xFdWSUZlAekRhgiMSH%2BVZJG28or195IyxnsWh%2Bn0BDnBXPU5hdWDU2YRd0RbwROGm2gvRHHzdE7ChZq2R8TT4g16Tdw0olN9zQCuGz0vfOxzMdWhHhYHusxm%2B%2BySLX%2BKQLQ8WDQQLOgdpe0ryVFaNu2JM9zXV9IvPBmat%2BPZx3Z6BGL2zpje1zUmqvqqxdKutaqQXxH22YLtOfpWJGumwGUBbyE8o1J0NDdzukijXFiohBwmnAnIGa9yAnN4leYOQ9p8kU7Ac4MJqgCsfU9anvUNZkErHyoNhsAJYsSbnnoRFdTvrXYLVq5r4UAMqgKPgVNXwOdWy7qNIgO3CwljfANuHN%2BrYTbRvyoh5YN0GrDpCzkjX2KTRdZoFEXETie2Vr%2FF0mN9QQVT3a036MRJttVE8NUXgAwK5%2BsCKQJysiu0GrXmn72cihuZd15LFF%2B%2BOxTtO%2FuwQ3g3MH%2BcHpYXVXm%2FowBvt7ZccQBz879ef%2FkzT67H%2B9OvF9%2Bs%2FP3%2FRb3gr3etcSNlpIdu7MECJYNCAngsaL5wX71toO3T8RmybWnjbpKsibbuEpHuZDXbhHFw5Fi1unKacvMpx3WwLDVfz5SxflJ7Q9DvtaNRQmuFVmK2w9NWQumG3V25wi0cuhy%2B6fSyBPFZc3tfZt%2Fx2%2B4lmOltNJz3o1UCyjWQnpgb0eksYWKrZWw%2FA5LlrHc0b4wLLxuuPKJwGRX1njMNp%2FCo%2FT87YVX%2FI0hgXNzVi9v6C53QUPEstwdOAuOhMxbm7BQYyvL73QKLHht%2Bt4ipdyUdb2x9RPhQlKmTPQHHF4%2B03NKgcCo4le6a5%2B3Ry9pdd7zRlF%2FaoETL1tprAe%2Fahu3Zk0a3c%2Fgbtik1YcC6wy4RIFJVdRJ3ihyuOFzy05Fow7y09MtXZeP4g0eWJ4HZPdm10Hd1vC7xmeLtEXmwndZVt3O0Ja4pJNUxAwUWe3YUaro4yuwn13s3UFlzV4Ittp%2BbPG5uJIRZehbZWE%2BBuD9lhycfqWAuChvKuq8k%2BtVX3ug37yPuus9dtYKLtg%2FPJG74I7uJo20NIM5vGuUJpSF6paDBL5kucPAd5469CG3Poti5R1v%2F39npmnWH%2F%2FcWInh%2Bef%2FkJRb9xsvpPMYMTeb2sDUZQbkkb0ubq5ma21V618ziK6OVcVHn72DAocrDeCKzptTv5eHv98BqmoYkTBitrbe5Z%2BikPK8yOSYdVbPb2JVlk5YbZxGKYFynRidVA4X9GjaNwhV%2FzSysXl4043S4hJ7A1Pf3VrvvKFD3ksgyaZQN919c7tTftaCTYnHnAGataNEVZMy6rxa70E87qY%2B6pJEQYKrx2u3tShQG2RvdeJOhCqYJJWHHpFy5fxSbfD%2BFrz54nkdzjJA6%2BuHc87oltmjtx7nXeXM794p4A7oktdojg3mB1EiF8rTb%2B28lXqXQ1YYze12dlEnsdfVZRdOVUSaTzdaieeCF8rbbq28lXS6pth4R1YTWuL2HdjtsNCSOs2JKUBAUrkHzV5mY7yVdMmryUtaD6E9xG8mjlJ%2BiNCK4%2B8ZnNLkGVzuyTUsU%2Bp%2BniSxqOqIrFlgCPEGcZA%2BriWmd80U%2BsMq53rq7aYrQhlLFyVQRJStXtugb0b85qYcRTL3l1Wl5A919TMGQS1geEZZZ4dt%2FeEu6m0rGLQxhjv1JeB3oOXRlbUFtanRYuh%2BvbGsw0MB2vM5jfd%2FGV8zrQJ%2BjIV1sqXYHbaPdd%2F8W0oh5v%2BRefrgpmvPo0aYpJt3bmnlTyMRv499WVpmRdaX4lpQ407l0JK9e4%2B%2BaOsKfzHhWbtlcYirDqJaV6eqPauWO6nSm7ec23mDaCrsktW25zvLUrfO8cVsG2xK5E3rvWYFhO64vM9u9qHCe%2FZaqT3xq0R2brSoHdC7ukpgwUILcw%2Bu3Xztrhpz7%2Ffh2tnZsKpZIWBvtm3zAMLlYyBw7DTLaj9RRXwdhwuQZnkfGgyzU4P3h9istg6p8nqnDlbEw%2FKK6VeJw4X5l9fOoNsaUBy%2BZjTpGwuglCPl86sIaCToF2bhnNxIF%2BrjnW3pFYM3lh1D8AV7gMmmPsigg372MgxJPwOP7vlp%2FVkeVKuMCV8PrWeF34e0UD13it%2FZJqKnu%2F0hLBXteimS93T3rZnN03HQETgdVWxEfNRlj7Je0G0vw%2FqkBIbUR34OLZ3gKhDyMQsOztD9ELbO2XnpMhEI7jbheJbW6QvPVw1Y%2FU7fZ1pBYQXRj19BYTV7Kvw2b6TjEMheF9vUO%2FtGCJTUedYhTqAS1et8WJx5Uc4iTJmvQmLzW9SyJEz%2FgL%3C%2Fdiagram%3E%3C%2Fmxfile%3E)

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

#### Te Aseguro

- [TeAseguro](https://www.teaseguro.co/)

Te Aseguro es una plataforma web online, que entre todas sus funcionalidades permite la gestion de cartera semana a semana, permitiendo a los gestores de cartera llevar control absoluto sobre los clientes que van atrasados con los pagos de sus polizas, asimismo poderlos contactar via WhatsApp o correo, desde su implementacion la empresa asegura que un rendimiento del +12% en la gestion de ver quienes son los deudores y agilizar procesos manuales.

Este proyecto contiene una base muy solida para nuestro proyecto, por lo que de base nos basaremos en el, pero con las nuevas features de automatizacion de nuestro proyecto.

<img width="1400" alt="image" src="https://github.com/user-attachments/assets/797e690c-a9ee-4055-b3cd-6df8222c84dd" />

<img width="1400" alt="image" src="https://github.com/user-attachments/assets/1011ab71-d4eb-4ec3-9b9c-eeeccb6a4f0f" />

<img width="1400" alt="image" src="https://github.com/user-attachments/assets/cc349e4e-cd5a-4e11-a667-4b43424932f7" />

#### MoonFlow

- [MoonFlow](https://www.moonflow.ai/es-co/)

Software de cobranzas automatizado con fuerte enfoque en inteligencia artificial y virtualización de gestiones. Centraliza el proceso de cobranza en una sola plataforma, incluyendo segmentación inteligente, flujos automáticos de mensajes y gestión multicanal por WhatsApp, SMS, correo electrónico y llamadas con IA.


<img width="1400" alt="image" src="https://github.com/user-attachments/assets/ae401ed0-3230-45f7-a530-3169394de5d2" />

#### Kobro

- [Kobro](https://www.kobro.io/casos-de-uso/cobranza-automatizada)

Kobro es una plataforma mexicana de cobranza automatizada, enfocada en agilizar el seguimiento de cuentas por cobrar mediante envíos automáticos de recordatorios por medios digitales, conciliación automática y vínculos de pago directos para clientes.

<img width="1400" alt="image" src="https://github.com/user-attachments/assets/faf4e4da-10d5-4064-95a0-ab0fc44c5a43" />



---

## 3. User Story Mapping y Backlog del Producto
### 3.1 Story Mapping
<p align="center">
  <a href="">
    <img src="https://github.com/user-attachments/assets/e11c2915-9395-4f63-ae0f-f4b99bfce461" 
         alt="StoryMapping" 
         width="1000">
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

### 3.3 Sprint 1 Planning

<div align="center">

| ID      | Título                              | Descripción                                                                                                                                         | Criterios de Aceptación                                                                                                                                                                                                 | Asignado a                              |
|---------|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------|
| HU01    | Centralización de Créditos          | Como Gestor de Cobranza, quiero revisar de forma centralizada todos los créditos pendientes de pago, para tener claro el volumen y montos vencidos. | - Se debe visualizar en formato de Excel los datos de los créditos.<br>- Los datos deben estar actualizados en tiempo real.                                                                                            | Marco Gomez, Santiago Rodriguez                      |
| HU02    | Filtrado personalizado de Créditos  | Como Gestor de Cobranza, deseo filtrar la cartera mediante criterios configurables para priorizar mis gestiones de cobro.                          | - Debo poder realizar filtros bajo los siguientes parámetros:<br>  • Id del crédito<br>  • Referencia de pago<br>  • Canal de pago<br>  • Documento de identidad<br>  • Correo electrónico                             | Alejandro Rios, Santiago Idarraga                |
| HU03    | Envío de Recordatorios Automáticos  | Como Gestor de Cobranza, quiero que se envíen recordatorios automáticos (SMS/WhatsApp) antes y después de la fecha de vencimiento.                 | - Enviar notificaciones automáticas (Email & WhatsApp) a las 7:00 am:<br>  • 2 semanas antes<br>  • 1 semana antes<br>  • El día del vencimiento<br>  • Cada día en mora<br>- Notificar cantidad/fallos en envíos. | Julian Valencia                               |
| HU04    | Registro de Interacciones           | Como Gestor de Cobranza, quiero registrar cada interacción (fecha, canal y resultado), para mantener historial y evitar duplicidad.                | - Agregar observaciones a los créditos [hora, día, usuario, descripción].<br>- Modificar el estado del crédito en tiempo real.                                                                                         | Alejandro Rios, Juan Camilo Villa              |
| HUNF14  | Confiabilidad                        | Como usuario del sistema, quiero que la aplicación esté disponible el 90.0% del tiempo, para no experimentar interrupciones que afecten mi trabajo. | - Desplegar con arquitectura de alta disponibilidad.<br>- Monitorear uptime mensual y mantener ≥ 90.0%.<br>- Alertas automáticas ante caídas.<br>- Pruebas de recuperación automática ante fallas.                   | Julian Valencia                               |
| HUNF17  | Escalabilidad                        | Como arquitecto del sistema, quiero que los servicios del sistema se puedan escalar de forma independiente.                                        | - Servicios desacoplados (microservicios o contenedores).<br>- Escalabilidad individual en autenticación, base de datos y frontend.<br>- Pruebas de carga para verificar escalabilidad.                             | Santiago Idarraga                               |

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

#### 1. Cliente

##### Web App Frontend

**Descripción**:  
Portal principal de acceso para gestores, analistas y clientes. Implementado como una aplicación web en NextJS. Incluye los siguientes subcomponentes funcionales:

- **Inicio de Sesión / Registro**: Pantallas para autenticación, registro de nuevos usuarios y validación de credenciales.
- **Manejo de Créditos**: Visualización, filtrado, edición y análisis de créditos cargados en el sistema.
- **Manejo de Cartera**: Conciliación y análisis de pagos realizados vs. cartera pendiente.
- **Manejo de Plan de Pagos y Certificados**: Visualización de planes de pago, generación de reportes, peticiones y funcionalidades analíticas.

**Interfaz principal con el sistema**: Envía peticiones HTTP (http/request) a los microservicios del servidor y recibe respuestas HTTP (http/response).

#### 2. Servidor (Microservicios)

Microservicios desplegables de forma independiente, implementados con FastAPI. Cada uno gestiona un dominio específico del negocio.

##### Microservicio de Notificaciones

**Descripción**: Responsable del envío automático de notificaciones (SMS, email, WhatsApp) según las reglas de negocio (recordatorios preventivos, avisos de mora, confirmaciones de pago).  
**Interfaz**: Conecta con servicios de mensajería externos (Power Automate, N8N) y con el microservicio de Manejo de Cartera para disparar alertas.

##### Microservicio de Autenticación

**Descripción**: Encargado de la gestión de usuarios, roles y autenticación segura mediante JWT. Procesa el inicio de sesión y la emisión de tokens.  
**Interfaz**: Integra Clerk como proveedor externo para la autenticación de usuarios y comunica el token generado al frontend.

##### Microservicio de Manejo de Créditos

**Descripción**: Administra la creación, actualización, consulta y eliminación de créditos. Incluye lógica para procesamiento de archivos Excel y clasificación de deudores en riesgo.  
**Interfaz**: Provee API REST para el frontend y consume servicios de la base de datos principal.

##### Microservicio de Pagos

**Descripción**: Gestiona el procesamiento de pagos digitales, registra el estado de pagos y concilia la información con pasarelas de pago externas.  
**Interfaz**: Se conecta con la plataforma de cobro (pasarela de pagos) y actualiza información en la base de datos.

##### Microservicio de Manejo de Cartera

**Descripción**: Encargado de consolidar y mantener el estado de la cartera, historiales de pago, promesas de pago y acuerdos de pago. Permite consultar en tiempo real el avance de la cobranza.  
**Interfaz**: Interactúa con el microservicio de notificaciones para disparar recordatorios y con el microservicio de pagos para actualizar estados.

##### Microservicio de Analítica

**Descripción**: Centraliza el procesamiento de datos para generar reportes, KPIs y dashboards de desempeño de la gestión de cobranza. Implementa algoritmos de segmentación y detección de riesgo.  
**Interfaz**: Conecta con el frontend para entregar visualizaciones y con la base de datos para obtener la información histórica.

#### 3. Integraciones Externas

Sistemas de terceros que complementan funcionalidades clave.

##### RPA (Power Automate, N8N)

**Descripción**: Servicios de automatización de flujos de trabajo para tareas como envío masivo de notificaciones, generación automática de reportes o integración con otros sistemas internos.  
**Interfaz**: Reciben eventos desde los microservicios y ejecutan tareas automáticas.

##### Autenticación (Clerk)

**Descripción**: Servicio externo para autenticación y gestión de usuarios (registro/login/password reset) con estándares de seguridad actualizados.  
**Interfaz**: Provee endpoints de autenticación que consumen tanto el frontend como el microservicio de autenticación.

##### Plataforma de Cobro (Pasarela de Pagos)

**Descripción**: Proveedor externo de servicios de pago que permite la realización de transacciones seguras desde el portal de clientes.  
**Interfaz**: Consume APIs de la plataforma para registrar pagos y obtener resultados de transacciones.

#### 4. Manejo de Datos

##### Base de Datos Principal

**Descripción**: Repositorio centralizado que almacena la información de créditos, usuarios, cartera, interacciones y registros de pagos implementado en SQL Server.
**Interfaz**: Consumida por todos los microservicios para lectura/escritura de datos de manera centralizada.

### 4.4 Diagrama de Clases

<img width="2649" alt="Untitled diagram _ Mermaid Chart-2025-08-06-053429" src="https://github.com/user-attachments/assets/8b775530-b780-4d5b-a81e-fe019e411002" />


### 4.5 Diagrama de componentes del sistema
<img width="1283" alt="DiagramaComponentes" src="https://github.com/user-attachments/assets/7d4baea7-d885-4934-b228-ef0133e0bf5f" />

### 4.6 Diagrama entidad relación

<div align="center">
   <img width="1500" alt="PrevMora (1)" src="https://github.com/user-attachments/assets/a762eb33-8631-4bda-831f-939fb867429e" />
</div>

## 5. Diseño de Interfaces
### 5.1 Prototipo

<div align="center">
  <img width="1067" alt="image" src="https://github.com/user-attachments/assets/afde452d-ee5c-4757-9c95-5fe1bb037382" />
  <img width="1064" alt="image" src="https://github.com/user-attachments/assets/ef844042-04a1-49ce-8b2e-9cc1ac709150" />
  <img width="1062" alt="image" src="https://github.com/user-attachments/assets/be132b19-6455-4b7f-8faa-3c7ce9439811" />
  <img width="1066" alt="image" src="https://github.com/user-attachments/assets/fab63323-9ab4-4dba-abc1-e4b95d83d3d9" />
  <img width="1078" alt="image" src="https://github.com/user-attachments/assets/e9583e80-847f-47b6-9c12-d51cb657e6f1" />
</div>

[Prototipo en Figma](https://www.figma.com/design/tzLLBOGCUILXMitu8xCFvF/Untitled?node-id=0-1&t=uQh1g6AwsJ7x5Rz5-1)

### 5.2 Prueba de Prototipo

| Nombre del Test                         | Descripción de la Prueba                                                                                                                                   | Objetivo del Test                                                                                   | Perfil de Usuario Simulado              |
|----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|----------------------------------------|
| Test 1 - Inicio de Sesión y Acceso     | Se valida el flujo de ingreso al sistema simulando el inicio de sesión con credenciales válidas e inválidas.                                               | Verificar la correcta navegación al dashboard después del login y mensajes de error en caso de fallos. | Gestor / Analista / Administrador      |
| Test 2 - Visualización de Créditos     | Se prueba el módulo de consulta de créditos para evaluar su tiempo de carga, claridad en la presentación de datos y filtrado de información.               | Evaluar facilidad para ubicar créditos según criterios específicos.                                  | Gestor de Cobranza                     |
| Test 3 - Filtros Personalizados        | El usuario selecciona filtros por ID de crédito, canal de pago o correo electrónico, y valida que el sistema responda correctamente a cada filtro.         | Comprobar la eficacia y rapidez del sistema en la búsqueda de datos específicos.                    | Gestor de Cobranza                     |
| Test 4 - Registro de Interacciones     | Se simula el registro de una llamada con resultado y observación. Posteriormente se verifica la trazabilidad y si puede ser consultada desde el historial. | Validar que las gestiones queden correctamente registradas y sean editables.                        | Gestor de Cobranza                     |
| Test 5 - Envío de Recordatorios        | Se comprueba que el sistema configure alertas automáticas y se validan los canales de envío simulados (WhatsApp, SMS, Email).                             | Asegurar que los recordatorios se generen en las fechas definidas según las reglas de negocio.      | Gestor / Cliente Final                 |
| Test 6 - Vista de Cliente Final        | Se accede al portal del cliente para revisar el plan de pagos, el historial y simular una promesa de pago.                                                 | Evaluar la claridad de la interfaz y funcionalidades disponibles para el cliente final.             | Cliente                                |
| Test 7 - Dashboards e Indicadores      | Se revisa la visualización de KPIs, niveles de mora y estado de la cartera mediante dashboards interactivos.                                               | Confirmar que los analistas pueden interpretar correctamente los datos y que la visualización es clara. | Analista de Cartera                    |
| Test 8 - Prueba Multicanal             | Simulación de envío de un mensaje a un cliente desde diferentes canales (WhatsApp, Email) y validación de la trazabilidad del contacto.                    | Garantizar que el sistema gestione adecuadamente los diferentes canales de contacto y registre la acción. | Gestor de Cobranza                     |
| Test 9 - Prueba de Navegabilidad       | Se navega libremente por todas las pantallas del prototipo con usuarios sin experiencia previa.                                                             | Evaluar la intuición del diseño, navegación fluida y tiempos de respuesta del sistema.              | Usuario nuevo / General                |
| Test 10 - Flujo de Pago Simulado       | Simulación del flujo de pago desde el portal del cliente hacia la pasarela de pago (mockeado).                                                             | Validar experiencia del cliente en el proceso de pago digital.                                      | Cliente Final                          |
