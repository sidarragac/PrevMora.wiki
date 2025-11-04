## Tabla de Contenidos
- [1. Riesgos y Contingencias](#1-riesgos-y-contingencias)
  - [1.1 Identificación de Riesgos](#11-identificación-de-riesgos)
  - [1.2 Plan de Contingencia](#12-plan-de-contingencia)
- [2. Conclusión y Viabilidad del Proyecto](#2-conclusión-y-viabilidad-del-proyecto)
  - [2.1 Viabilidad Técnica](#21-viabilidad-técnica)
  - [2.2 Viabilidad Económica](#22-viabilidad-económica)
  - [2.3 Viabilidad Operativa](#23-viabilidad-operativa)

## 1. Riesgos y Contingencias

### 1.1 Identificación de Riesgos
Durante las fases iniciales (Sprints 0, 1 y 2) se identificaron los principales factores que podrían afectar la implementación y el éxito de *PrevMora*:

| Tipo de Riesgo | Descripción | Probabilidad | Impacto | Estrategia de Mitigación |
|----------------|-------------|---------------|----------|---------------------------|
| **Técnico** | Integraciones con plataformas externas (Clerk, pasarela de pagos, N8N) pueden fallar o cambiar sus APIs. | Media | Alta | Uso de entornos de staging, pruebas E2E y documentación actualizada de cada integración. |
| **Operativo** | Retrasos en el desarrollo por tareas dependientes o conflictos en versiones del código. | Alta | Media | Aplicación estricta del flujo Git y CI/CD en GitHub Actions. Revisión de sprint diario y control de merges. |
| **Financiero** | Riesgo de insuficiencia de fondos antes de alcanzar el punto de equilibrio (proyectado al mes 6). | Media | Alta | Monitoreo mensual del flujo de caja y priorización de funcionalidades críticas de ingreso (suscripciones, pasarelas). |
| **De seguridad y cumplimiento** | Vulnerabilidad en manejo de datos personales o filtraciones de información de clientes. | Baja | Alta | Implementación de cifrado, tokens JWT, control de roles y auditoría de accesos. Cumplimiento de la Ley 1581 de Protección de Datos. |
| **De adopción del mercado** | Reticencia de las empresas a adoptar un nuevo sistema frente a sus métodos tradicionales. | Media | Media | Campañas demostrativas, pruebas gratuitas y soporte personalizado durante la adopción. |
| **De rendimiento y escalabilidad** | El sistema podría degradarse con alto volumen de datos o usuarios simultáneos. | Baja | Alta | Pruebas de carga, monitoreo de rendimiento y arquitectura modular escalable por microservicios. |
| **Legal o contractual** | Posibles demoras en acuerdos con pasarelas de pago o proveedores externos. | Baja | Media | Establecimiento de acuerdos tempranos y cláusulas de respaldo con proveedores alternos. |

### 1.2 Plan de Contingencia
- **Fallas críticas de servidor:** respaldo automático diario y restauración en menos de 2 horas.  
- **Errores de despliegue:** rollback automatizado mediante CI/CD.  
- **Pérdida de datos sensibles:** backups cifrados en la nube y logs de auditoría activos.  
- **Retrasos en desarrollo:** reasignación de tareas y revisión del backlog de prioridades.  
- **Baja adopción:** extensión de periodo de prueba gratuita y acompañamiento comercial.  

---

## 2. Conclusión y Viabilidad del Proyecto

### 2.1 Viabilidad Técnica
El proyecto ha demostrado **viabilidad técnica sólida**:
- Arquitectura basada en **microservicios FastAPI** y **NextJS** permite modularidad y escalabilidad.  
- Integraciones externas (Clerk, Power Automate, pasarelas de pago) ya validadas en entornos de prueba.  
- Cobertura de pruebas >80 % mediante *pytest* y *Playwright*, con integración continua en GitHub Actions.  
- Infraestructura en la nube con capacidad de escalar según demanda (rendimiento ≤2 s por petición en 95 % de los casos).  

### 2.2 Viabilidad Económica
Según la proyección financiera del Sprint 2:
- Punto de equilibrio en el **mes 6** con 60 clientes activos.  
- Ingresos anuales estimados de **78 000 USD** frente a egresos de **73 250 USD**.  
- Utilidad neta proyectada: **4 750 USD** (crecimiento sostenible del 10–15 % mensual).  
Estos indicadores demuestran **rentabilidad progresiva** bajo una estrategia conservadora.

### 2.3 Viabilidad Operativa
- Equipo multidisciplinario consolidado y con roles definidos.  
- Procesos ágiles establecidos (Scrum, planificación por sprints, reuniones diarias).  
- Mecanismos de
---
**Equipo:**  
Juan Camilo Villa · Marco Gómez · Santiago Idárraga · Alejandro Ríos · Julián Valencia · Santiago Rodríguez  
**Repositorio:** [GitHub PrevMora](https://github.com/users/sidarragac/projects/7)
