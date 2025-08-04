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
  * [4.3 Modelado del dominio](#43-modelado-del-dominio)
  * [4.4 Descripción de los componentes](#44-descripción-de-los-componentes)
  * [4.5 Diagrama de componentes del sistema](#45-diagrama-de-componentes-del-sistema)
- [5. Diseño de Interfaces](#5-diseño-de-interfaces)
  * [5.1 Prototipo](#51-prototipo)
  * [5.2 Prueba de Prototipo](#52-prueba-de-prototipo)

---

## 1. Generalidades del Proyecto
### 1.1 Descripción del problema y su solución software

Actualmente, los procesos de gestión de cartera y cobranza de deudas se realizan de forma manual, lo que genera una alta carga operativa, elevados riesgos de errores humanos y ausencia de visibilidad en tiempo real. Cada gestor debe revisar hojas de cálculo o sistemas aislados para identificar cuentas vencidas, priorizar llamadas y registrar interacciones, sin contar con mecanismos automáticos para detectar quiénes están en riesgo de mora ni para enviar recordatorios preventivos. Esta dispersión de información y la falta de trazabilidad dificultan la toma de decisiones, al no existir un punto único donde supervisar el avance de metas, el historial de pagos y las promesas de pago de los clientes.

Para abordar estos retos, proponemos desarrollar una plataforma web de gestión integral de cobranza que centralice la carga y actualización de datos de pagos, permita clasificar deudores en tiempo real según criterios como antigüedad de la deuda, monto pendiente y score de riesgo, y automatice el envío de alertas y recordatorios (SMS, email o WhatsApp). La solución incluirá dashboards interactivos para analistas y gestores, con KPIs de recaudación, niveles de mora y cumplimiento de metas, y un portal de clientes donde puedan consultar saldos, confirmar promesas y realizar pagos digitales. Con validación de datos, conciliación automática entre sistemas y reportes exportables, esta herramienta mejorará la precisión, trazabilidad y eficiencia del proceso de cobranza, optimizando recursos y reduciendo la morosidad.

### 1.2 Personas y roles del proyecto

| Nombre                              | Rol                                     | Correo Electrónico                  |
|-------------------------------------|------------------------------------------|-------------------------------------|
| Juan Camilo Villa Correa               | Analista / Scrum Master                 | [jcvillac@eafit.edu.co](mailto:jcvillac@eafit.edu.co) |
| Marco Gómez Patiño                 | Jefe de Producto / Diseñador de Producto | [mgomezp17@eafit.edu.co](mailto:mgomezp17@eafit.edu.co) |
| Santiago Idárraga Ceballos         | Arquitecto                              | [sidarragac@eafit.edu.co](mailto:sidarragac@eafit.edu.co) |
| Julian Estiven Valencia Bolaños    | DevOps                                  | [jevalencib@eafit.edu.co](mailto:jevalencib@eafit.edu.co) |
| Alejandro Ríos Muñoz               | Líder de Programación                   | [ariosm@eafit.edu.co](mailto:ariosm@eafit.edu.co) |
| Santiago Rodriguez Mojica          | Tester                                  | [srodrigu24@eafit.edu.co](mailto:srodrigu24@eafit.edu.co) |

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

<img width="3840" src="https://github.com/user-attachments/assets/6a7d7c6f-7158-4b59-81bd-128119a01d5b" />

### 1.4 Descripción del proceso de interacción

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

* **Promesa de Pago** 
  Es un compromiso formal en el que una persona o entidad se obliga a pagar una suma de dinero a otra en una fecha acordada o bajo ciertas condiciones. Puede ser verbal o escrita, aunque suele documentarse para mayor validez legal.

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
### 4.2 Dimensiones del sistema y Requisitos no funcionales 
### 4.3 Modelado del dominio
### 4.4 Descripción de los componentes
### 4.5 Diagrama de componentes del sistema

## 5. Diseño de Interfaces
### 5.1 Prototipo
### 5.2 Prueba de Prototipo