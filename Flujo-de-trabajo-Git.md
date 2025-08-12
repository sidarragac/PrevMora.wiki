# Flujo de Trabajo de Colaboración en Git con Forks (Basado en GitFlow)

Este documento define la estrategia de desarrollo colaborativo basada en un **flujo de trabajo GitFlow mejorado con Forks en GitHub**. Este modelo permite a los colaboradores trabajar de forma independiente en sus propias copias del repositorio, manteniendo un historial estable y controlado en el repositorio principal (*upstream*).

## Tabla de Contenidos
1. [Flujo Resumido](#1-flujo-resumido) 
2. [Convenciones para Nombres de Ramas](#2-convenciones-para-nombres-de-ramas)  
3. [Convención para Mensajes de Commit](#3-convención-para-mensajes-de-commit)  
4. [Formato de Pull Request](#4-formato-de-pull-request)    

---

## 1. Flujo Resumido
1. **Crear rama** desde `main`: `git checkout -b feature/nombre-corto`.
2. **Desarrollar** y commitear cambios siguiendo la convención.
3. **Actualizar rama** (rebase/merge de `main` si es necesario).
4. **Abrir PR → revisión** (checks verdes, 1+ aprobación).
5. **Merge a `main`** (squash o merge normal).
6. **Eliminar rama**.
4. Los PRs son revisados, probados y fusionados por mantenedores autorizados.

### Ramas Principales en el Repositorio Upstream

| Rama     | Propósito                             |
|----------|---------------------------------------|
| `main`   | Código estable y listo para producción |

---

## 2. Convenciones para Nombres de Ramas

Las ramas deben seguir una estrategia de nombres coherente que refleje el propósito de los cambios realizados.

| Prefijo       | Propósito                                   | Ejemplo                        |
|---------------|---------------------------------------------|---------------------------------|
| `feature/`    | Nuevas funcionalidades o mejoras            | `feature/user-auth`            |
| `bugfix/`     | Corrección de errores menores                | `bugfix/validation-error`      |
| `hotfix/`     | Correcciones críticas para producción        | `hotfix/payment-crash`         |
| `refactor/`   | Mejoras internas del código                  | `refactor/api-cleanup`         |
| `docs/`       | Actualizaciones de documentación             | `docs/git-workflow`            |

---

## 3. Convención para Mensajes de Commit

Usamos el estándar [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) para mantener la coherencia, permitir la generación automática de *changelogs* y facilitar el versionado semántico.

### Tipos Comunes

| Tipo        | Descripción                                              |
|-------------|----------------------------------------------------------|
| `feat`      | Introduce una nueva funcionalidad                        |
| `fix`       | Corrige un error                                          |
| `refactor`  | Refactorización sin cambiar la funcionalidad              |
| `docs`      | Cambios únicamente en la documentación                   |
| `test`      | Añadir o actualizar pruebas                               |
| `chore`     | Tareas varias (build, CI, herramientas)                   |

### Ejemplos

```bash
feat: implementar componente de inicio de sesión
fix: resolver error en checkout en el paso de pago
refactor: simplificar la lógica del servicio de carrito
docs: agregar ejemplos de uso de la API
```

## 4. Formato de Pull Request
**Título**
- `[FEATURE] Login con Google`
- `[FIX] Evitar crash al pagar sin tarjeta`
- `[REFACTOR] Simplificar repositorio de órdenes`

**Descripción (plantilla)**
```markdown
## Propósito
Breve motivación del cambio.

## Cambios
- Lista de cambios relevantes
- Áreas/archivos impactados

## Pruebas
- Cómo se probó (unit/integración/manual)

## Checklist
- [ ] Compila y corre localmente
- [ ] Pruebas pasan (CI)
- [ ] Lint sin errores
- [ ] Revisado por 1+ persona
