# Laboratorio 10 – Implementación de Modelo de Calidad de Software

- **Estudiante:** Cari Lipe Paul Andree
- **Curso:** Calidad de Software – Semestre 2026B – UNSA, Ingeniería de Sistemas
- **Docente:** M. en C. Jesús Martín Silva Fernández
- **Tablero Kanban (GitHub Projects):** https://github.com/users/PaulCari/projects/1
- **Caso piloto:** función `total(monto)` – descuento de S/ 10 a compras de S/ 100 o más; montos negativos se rechazan.

## Estructura del repositorio
```
total.py
test_total.py
.github/workflows/calidad.yml
README.md
```

## Evidencias del piloto
| Evidencia | Enlace / identificador |
|-----------|------------------------|
| Repositorio y tablero Kanban | https://github.com/PaulCari/calidad-lab10-panviz · [Project](https://github.com/users/PaulCari/projects/1) |
| Ejecución 1 – línea base v0.1 (falla `test_umbral`) | [Run 47106842095](https://github.com/PaulCari/calidad-lab10-panviz/actions/runs/47106842095) · SHA [`ff710b2`](https://github.com/PaulCari/calidad-lab10-panviz/commit/ff710b2) |
| Incidencia INC-01 (severidad alta) | [Issue #5](https://github.com/PaulCari/calidad-lab10-panviz/issues/5) |
| Commit de corrección (`>` → `>=`) | [Commit `b39db41`](https://github.com/PaulCari/calidad-lab10-panviz/commit/b39db41) |
| Ejecución 2 – versión corregida v0.2 | [Run 47108537314](https://github.com/PaulCari/calidad-lab10-panviz/actions/runs/47108537314) · SHA [`b39db41`](https://github.com/PaulCari/calidad-lab10-panviz/commit/b39db41) |
| Informe de laboratorio (plantilla GUIA-PRLE-001) | `Informe_Lab10_Calidad_Software.pdf` (entregado en Drive) |

## P1 · Ficha de proceso
| Campo | Detalle |
|-------|---------|
| Versión | 1.0 (proceso estándar adaptado al piloto) – responsable: Cari Lipe Paul Andree |
| Objetivo y alcance | Verificar y validar la regla de descuento de `total(monto)` (RQ-01 a RQ-03) con un proceso ágil reproducible que conserve los controles esenciales de CMMI. Alcance: capa de lógica del caso piloto; un solo proyecto y un solo estudiante. |
| Brechas iniciales | (1) Sin proceso definido ni criterios de aceptación documentados. (2) Sin versión base, sin ejecución automatizada de controles y sin registro de defectos vinculado a cambios. |
| Entradas | Descripción del caso, requisitos RQ-01 a RQ-03, archivos base (`total.py`, `test_total.py`, `calidad.yml`), guía de laboratorio. |
| Secuencia de actividades | 1) Diagnosticar brechas y crear repositorio → 2) Definir proceso, registrar requisitos y tarjetas → 3) Guardar línea base y ejecutar Ruff + unittest (Ejecución 1) → 4) Registrar defecto (INC-01), corregir y repetir controles (Ejecución 2) → 5) Completar matriz P4, tablero P5 y acta P6 → 6) Decidir liberación y proponer mejora. Regla Kanban: WIP = 1; pasar a «Hecho» solo con evidencia enlazada. |
| Responsable por actividad | Actividades 1, 2 y 6: Cari Lipe Paul Andree (analista de calidad). Actividades 3 y 4: Cari Lipe Paul Andree (desarrollador/probador). Actividad 5: Cari Lipe Paul Andree (autorrevisión con lista de control). Supervisión: M. en C. Jesús Martín Silva Fernández. |
| Salidas | Repositorio con código, pruebas y flujo; incidencia INC-01; enlaces/SHA de las ejecuciones 1 y 2; plantillas P1–P6; decisión de liberación y acción de mejora. |
| Criterios de aceptación | Pruebas aprobadas 4/4 (100 %); trazabilidad validada 3/3 (100 %); 0 defectos altos abiertos; 0 hallazgos de Ruff; evidencias de la misma versión final. |
| Adaptación y justificación | GitHub Projects / tabla en README en lugar de Jira/Kanboard (herramienta disponible sin costo). GitHub Actions + Ruff + unittest en lugar de Kiuwan/Selenium (caso de lógica sin interfaz web ni licencia institucional). Autorrevisión con lista de control en lugar de revisión independiente (adaptación didáctica de un solo integrante), conservando los controles esenciales. |

## P2 · Tablero Kanban (estado final)
| ID | Tarea | Estado | Responsable | Criterio de cierre | Evidencia |
|----|-------|--------|-------------|--------------------|-----------|
| T-01 | Definir el proceso (P1) y registrar requisitos | Hecho | Cari Lipe P. | Ficha P1 versionada y RQ-01..03 con prueba asignada | [README (P1)](https://github.com/PaulCari/calidad-lab10-panviz/blob/main/README.md) · [Project](https://github.com/users/PaulCari/projects/1) |
| T-02 | Establecer la línea base (v0.1) y ejecutar controles | Hecho | Cari Lipe P. | Ejecución 1 registrada con enlace y SHA | [Run 47106842095](https://github.com/PaulCari/calidad-lab10-panviz/actions/runs/47106842095) · SHA `ff710b2` |
| T-03 | Corregir el defecto INC-01 (RQ-02) | Hecho | Cari Lipe P. | Commit con INC-01 y Ejecución 2 en verde | [Issue #5](https://github.com/PaulCari/calidad-lab10-panviz/issues/5) · [Commit `b39db41`](https://github.com/PaulCari/calidad-lab10-panviz/commit/b39db41) · [Run 47108537314](https://github.com/PaulCari/calidad-lab10-panviz/actions/runs/47108537314) |
| T-04 | Revisar la liberación (P4, P5, P6) | Hecho | Cari Lipe P. | Matriz, tablero y acta calculados con la versión final | [README (P4–P6)](https://github.com/PaulCari/calidad-lab10-panviz/blob/main/README.md) |

## P3 · Incidencia
| Campo | Detalle |
|-------|---------|
| ID | INC-01 |
| Requisito y prueba | RQ-02 · Con descuento – `test_umbral` |
| Versión inicial | `v0.1-base` (commit SHA [`ff710b2`](https://github.com/PaulCari/calidad-lab10-panviz/commit/ff710b2)) |
| Pasos de reproducción | 1) Abrir Actions → Calidad → Run workflow en la versión v0.1. 2) Observar el resultado de `test_umbral`, que invoca `total(100)`. |
| Esperado y observado | Esperado: `total(100) = 90`. Observado: `100` (`AssertionError: 100 != 90`). |
| Severidad | Alta – incumple una regla de negocio (el descuento no se aplica en el monto límite de S/ 100). |
| Cambio correctivo | En `total.py`, cambiar `monto > 100` por `monto >= 100` conservando las pruebas originales. Commit [`b39db41`](https://github.com/PaulCari/calidad-lab10-panviz/commit/b39db41) (`Corrige INC-01: usar >= 100 en total.py (RQ-02)`). |
| Repetición | Ejecución 2 sobre v0.2: 4/4 pruebas aprobadas y Ruff sin hallazgos ([Run 47108537314](https://github.com/PaulCari/calidad-lab10-panviz/actions/runs/47108537314)). |
| Estado | Cerrada con verificación ([Issue #5](https://github.com/PaulCari/calidad-lab10-panviz/issues/5)). |

## P4 · Matriz de trazabilidad
| Requisito | Criterio | Prueba(s) | Versión | Ejecución | Resultado | Incidencia |
|-----------|----------|-----------|---------|-----------|-----------|------------|
| RQ-01 Sin descuento | 99 → 99 | `test_menor` | v0.1 / v0.2 | Ej. 1 / Ej. 2 | Aprobada / Aprobada → Validado | — |
| RQ-02 Con descuento | 100 → 90; 101 → 91 | `test_umbral`, `test_mayor` | v0.1 | Ej. 1 | `test_umbral` FALLA → No validado | INC-01 |
| RQ-02 Con descuento | 100 → 90; 101 → 91 | `test_umbral`, `test_mayor` | v0.2 | Ej. 2 | Ambas aprueban → Validado | INC-01 (cerrada) |
| RQ-03 Monto negativo | −1 → `ValueError` | `test_negativo` | v0.1 / v0.2 | Ej. 1 / Ej. 2 | Aprobada / Aprobada → Validado | — |

## P5 · Tablero de control
| Indicador | Línea base (v0.1) | Valor final (v0.2) | Meta | Evidencia | Decisión |
|-----------|-------------------|--------------------|------|-----------|----------|
| Pruebas aprobadas | 3/4 = 75 % | 4/4 = 100 % | 100 % | [Run 47106842095](https://github.com/PaulCari/calidad-lab10-panviz/actions/runs/47106842095) / [Run 47108537314](https://github.com/PaulCari/calidad-lab10-panviz/actions/runs/47108537314) | Cumple |
| Trazabilidad validada | 2/3 = 66,7 % | 3/3 = 100 % | 100 % | Matriz P4 | Cumple |
| Defectos altos abiertos | 1 | 0 | 0 | [Issue #5](https://github.com/PaulCari/calidad-lab10-panviz/issues/5) cerrado con Ej. 2 | Cumple |
| Hallazgos de Ruff | 0 | 0 | 0 | Log `All checks passed!` en Ej. 1 y Ej. 2 | Cumple |

## P6 · Acta de revisión y mejora
Versión revisada: **v0.2** (commit SHA [`b39db41`](https://github.com/PaulCari/calidad-lab10-panviz/commit/b39db41)). Autorrevisión con lista de control.

| Criterio | Estado | Evidencia | Hallazgo | Acción | Resp. | Plazo |
|----------|--------|-----------|----------|--------|-------|-------|
| Proceso definido | Cumple | Ficha P1 v1.0 (`README.md`) | Falta registrar formalmente quién aprueba cambios al proceso. | Agregar campo «aprobador» a P1. | C. Lipe | 10/12/2026 |
| Aplicación demostrada | Cumple | Run 1, Issue #5, commit `b39db41`, Run 2 | Cadena fallo → incidencia → cambio → repetición completa. | Mantener el formato `Corrige INC-xx`. | C. Lipe | Continuo |
| Evidencia coherente | Cumple | P4 y P5 sobre v0.2 (`b39db41`) | Indicadores calculados con datos observados de la misma versión. | Verificar SHA antes de cada decisión. | C. Lipe | Continuo |
| Preparación organizacional | Pendiente | — | No hay evidencia de uso en otros proyectos, formación ni revisión independiente. | Aplicar el proceso en un segundo proyecto, registrar capacitación y pedir revisión independiente (docente o par). | C. Lipe / docente | 17/12/2026 |

## Decisión de liberación
**LIBERACIÓN AUTORIZADA** del piloto, versión **v0.2** (SHA `b39db41`): se cumplen las cuatro metas (4/4 pruebas aprobadas, 3/3 requisitos validados, 0 defectos altos abiertos y 0 hallazgos en Ruff) y todas las evidencias corresponden a la misma versión final. No se declara madurez organizacional CMMI por tratarse de una autoevaluación didáctica de un solo proyecto.

## Acción de mejora
Derivar las pruebas desde el registro de requisitos con **análisis de valores límite** (99, 100, 101) y añadir el disparador `push`/`pull_request` al workflow.
- **Responsable:** Cari Lipe Paul Andree
- **Plazo:** 10/12/2026
- **Indicador de seguimiento:** 0 defectos de límite en el siguiente ciclo y 100 % de requisitos con prueba de límite.

