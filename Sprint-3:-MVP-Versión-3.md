## Tabla de Contenidos
- [1. Riesgos y Contingencias](#1-riesgos-y-contingencias)
  - [1.1 Identificación de Riesgos](#11-identificación-de-riesgos)
  - [1.2 Plan de Contingencia](#12-plan-de-contingencia)
  - [1.3 Implementación Actual de Pruebas Automáticas (CI)](#13-implementación-actual-de-pruebas-automáticas-ci)
- [2. Conclusión y Viabilidad del Proyecto](#2-conclusión-y-viabilidad-del-proyecto)
  - [2.1 Viabilidad Técnica](#21-viabilidad-técnica)
  - [2.2 Viabilidad Económica](#22-viabilidad-económica)
  - [2.3 Viabilidad Operativa](#23-viabilidad-operativa)

## 1. Riesgos y Contingencias

### 1.1 Identificación de Riesgos
Durante las fases iniciales (Sprints 0, 1 y 2) se identificaron los principales factores que podrían afectar la implementación y el éxito de *PrevMora*:

| Tipo de Riesgo | Descripción | Probabilidad | Impacto | Estrategia de Mitigación |
|----------------|-------------|---------------|----------|---------------------------|
| **Técnico** | Integraciones con plataformas externas (Clerk, pasarela de pagos, Make) pueden fallar o cambiar sus APIs. | Media | Alta | Uso de entornos de staging, pruebas E2E y documentación actualizada de cada integración. |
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

### 1.3 Implementación Actual de Pruebas Automáticas (CI)

A la fecha, el proyecto cuenta con **dos workflows activos** en GitHub Actions para análisis estático y formateo automático. El objetivo es **prevenir defectos triviales, reducir ruido en PRs y dar visibilidad continua** sobre la salud del código. Esta capa se mapea a la categoría **“Propiedades”** de la tabla de pruebas (invariantes de estilo, sintaxis y convenciones que el código debe respetar siempre).

#### 1.3.1 Objetivos prácticos
- **Estandarización:** mismo formato y orden de imports en todo el backend (Python).  
- **Higiene del código:** detección temprana de variables sin uso, imports muertos, bloques vacíos, sombras de nombres, etc.  
- **Coherencia UI:** verificación de buenas prácticas en TypeScript/JavaScript para el frontend.  
- **Transparencia:** cada ejecución publica **resúmenes legibles** y **artefactos de logs** para auditoría.  
- **Baja fricción:** modo **advisory** inicial (no bloqueante) para facilitar adopción y limpieza progresiva.

#### 1.3.2 Flujo por evento (qué ocurre en CI)
1. **Detección de cambios** en `backend/**` o `frontend/**` (push/PR).  
2. **Setup reproducible** (Python 3.12 / Node 20 con caché de dependencias).  
3. **Ejecución de linters/formatters** con versiones fijas.  
4. **Backend solo en push:** se aplica `isort .` + `black .` y, si hay cambios de estilo, se hace **autocommit** con un usuario de bot (no toca lógica).  
5. **Agregación de resultados** en `GITHUB_STEP_SUMMARY` con métricas por herramienta.  
6. **Publicación de artefactos**: `*.log` y reportes JSON (retención 7 días).

#### 1.3.3 Backend (Python) — *Workflow “Lint Backend”*
- **Herramientas:** `isort 5.13.2`, `black 24.8.0`, `ruff 0.6.9`, `pylint 3.2.6`.  
- **Modos de uso:**
  - **Autoformato (push):** normaliza estilo y orden PEP8, reduce diffs en PR.  
  - **Chequeo (PR y push):**  
    - `isort --check-only`, `black --check` → archivos que *se reformatearían*.  
    - `ruff check` → violaciones por archivo/línea (rápido).  
    - `pylint` → calidad profunda: convenciones, complejidad, contratos.  
- **Targets automáticos:** `app`, `src`, `credit_management`, `analytics`, `notifications` si existen; si no, `.`.  
- **Interpretación de métricas:**  
  - **isort/black findings**: “deuda de formato”; si se ven en **push**, el bot ya lo corrigió; en PR hay que ejecutar `isort`/`black` localmente.  
  - **ruff findings**: issues rápidos (p. ej., `F401` import sin usar, `F841` variable sin usar). Objetivo: **tendencia decreciente** por sprint.  
  - **pylint messages** (`C/R/W/E/F`): los **E/F** son críticos; los **W/R** señalizan diseño o convenciones.  
- **Artefactos:** `isort.log`, `black.log`, `ruff.log`, `pylint.log` (útiles para trazar tendencias y capacitar al equipo).

#### 1.3.4 Frontend (TS/JS) — *Workflow “Lint Frontend”*
- **Entorno:** Node 20 con caché de npm.  
- **Herramientas:** `eslint 9`, `@eslint/js 9`, `typescript-eslint 8`.  
- **Config efímera en CI:** genera `eslint.config.mjs` combinando `recommended` de JS + TS, con reglas **moderadas** (desactiva `no-explicit-any`, `no-unused-vars`, `no-empty` en esta fase) para evitar falsos positivos y adoptar rápido. No modifica el repo.  
- **Salidas:**  
  - **Consola (stylish)** → `eslint-stylish.log` para lectura humana.  
  - **JSON estructurado** → `eslint-report.json` para análisis de detalle y KPIs por archivo/regla.  
- **Métrica base:** `Files / Errors / Warnings` en el Step Summary. Objetivo: **reducir a 0 errores** y, luego, **0 warnings** al entrar en la fase de endurecimiento.

#### 1.3.5 Ejemplos de hallazgos y cómo resolverlos
- **Python `F401`:** import declarado y no usado → eliminarlo o usarlo.  
- **Python `E0401`/`import-error`** (pylint): módulo no encontrado → revisar `PYTHONPATH` o `__init__.py`.  
- **JS/TS `no-unused-vars`:** variable no usada → eliminar o renombrar; si es para *typing*, usar `_` o `/* eslint-disable-line */` con justificación.  
- **Convenciones de estilo:** nombres de variables/clases, docstrings, bloques vacíos → aplicar sugerencia del linter o anotar excepción **local** y justificada.  

#### 1.3.6 Limitaciones y relación con otras pruebas
- Los linters **no validan comportamiento funcional** ni rendimiento. Complementan, pero **no sustituyen**:  
  - **Unitarias/Integración** (pytest) → correcto comportamiento de funciones/APIs.  
  - **E2E** (Playwright) → flujos completos de usuario.  
  - **Performance** → tiempos de respuesta y consumo de recursos.  
- En la taxonomía requerida: esta capa se registra como **Pruebas de Propiedades** (invariantes del código).

#### 1.3.7 Reproducir localmente (guía rápida)
```bash
# Backend
cd backend
pip install -U pip
pip install black==24.8.0 isort==5.13.2 ruff==0.6.9 pylint==3.2.6
isort . && black .
ruff check .
pylint app  # o src/… según tu paquete

# Frontend
cd ../frontend
npm ci
npm i -D eslint@9 @eslint/js@9 typescript-eslint@8
npx eslint . --ext .ts,.tsx,.js,.jsx
```

#### 1.3.8 KPIs y gobierno de calidad
- **Conteo de findings** por herramienta y **tendencia por sprint** (objetivo: decreciente).  
- **% PR sin hallazgos críticos** (objetivo: alza sostenida).  
- **Tiempo medio de revisión de PR** (debe bajar al eliminar ruido de estilo).  
- **Reglas de excepción**: deben estar **documentadas en el PR**, con alcance local y tarea de remediación si aplica. Revisión **trimestral** para evitar que se vuelvan permanentes.

#### 1.3.9 Próximos pasos (endurecimiento)
1. **Fase 1:** fallar por `pylint` **E/F** y por `ruff` > 0; en frontend, fallar por **errors** o `--max-warnings=0`.  
2. **Fase 2:** activar hooks **pre-commit** (`black`, `isort`, `ruff`, `eslint --fix`) y definir **umbrales** por módulo (p. ej., *pylint score ≥ 8.5*).  
3. **Fase 3:** integrar métricas al tablero del proyecto (histórico de findings y tiempos de revisión).

---

## 2. Conclusión y Viabilidad del Proyecto

### 2.1 Viabilidad Técnica
El proyecto ha demostrado **viabilidad técnica sólida**:
- Arquitectura basada en **microservicios FastAPI** y **NextJS** permite modularidad y escalabilidad.  
- Integraciones externas (Clerk, Make, pasarelas de pago) ya validadas en entornos de prueba.  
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
- Mecanismos de soporte, monitoreo y prácticas de despliegue reproducibles mediante CI/CD.

---
**Equipo:**  
Juan Camilo Villa · Marco Gómez · Santiago Idárraga · Alejandro Ríos · Julián Valencia · Santiago Rodríguez  
**Repositorio:** https://github.com/users/sidarragac/projects/7