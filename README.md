# SIV-MAG — Sistema de Inventario y Ventas Magdalena

## Evaluación Segundo Parcial — Examen Práctico
* **Curso:** Ingeniería de Software I
* **Apellidos y Nombres:** Socualaya Feliciano Adrián Eliel
* **Código Universitario:** 2024-119024
* **Repositorio:** `https://github.com/asocualayaf/EXAMEN_PRACTICO`

---

## 1. Descripción del Proyecto
**SIV-MAG** es una aplicación web orientada a la gestión operativa de puntos de venta, inventario, control de turnos de caja y cuentas por cobrar.
---

## 2. Estructura del Repositorio

```text
EXAMEN_PRACTICO/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── user-story.yml
│   │   ├── task.yml
│   │   └── bug-report.yml
│   ├── workflows/
│   │   ├── ci.yml
│   │   └── gherkin-tests.yml
│   └── pull_request_template.md
├── docs/
│   ├── requirements/       # Actores y épicas del sistema
│   ├── user-stories/       # Historias de usuario detalladas (HU-009, HU-014, HU-016)
│   ├── product-backlog/    # Backlog priorizado y estimado
│   ├── sprint-planning/    # Planificación de Sprint 01 y Sprint 02
│   ├── testing/            # Plan de pruebas y matriz de trazabilidad
│   └── quality/            # Criterios INVEST, DoR y DoD
├── tests/
│   ├── features/           # Escenarios BDD en formato Gherkin (.feature)
│   └── java/               # Runners y Step Definitions
├── src/                    # Código fuente del sistema SIV-MAG
└── README.md

## 3. Equipo y Roles en el Repositorio GitHub

| Usuario GitHub            | Integrante                            | Rol en el Equipo Scrum   | 
| `@asocualayaf`            | Adrián Eliel Socualaya Feliciano      | **Líder Técnico / Scrum Master | 
| `@dany-muriel-herencia`   | Dany Ronaldo Muriel Herencia          | **Product Owner (Área Usuario)** |
| `@arturosq007`            | Willian Arturo Salazar Quispe         | **Developer Frontend / Backend** |
| `@jzentenos`              | Jhon Andrioly Zenteno Sosa            | **Analista Funcional / QA |

## Requerimientos Seleccionados y Trazabilidad

### 1. Requerimientos de Usuario (RU)
* **RU-01 (Ventas y Stock):** Como cajero, necesito registrar ventas rápidas al contado o a crédito descontando automáticamente el stock disponible para agilizar la atención en mostrador.
* **RU-02 (Control de Fiados):** Como cajero, necesito registrar abonos parciales o totales a las deudas de clientes con crédito para mantener actualizado su saldo pendiente.
* **RU-03 (Arqueo de Caja):** Como cajero, necesito abrir mi turno de caja con un monto inicial y cerrarlo con arqueo al final de la jornada para controlar el efectivo recaudado.

### 2. Requerimientos Funcionales (RF)
* **RF-01:** El sistema debe validar que exista stock disponible y un turno de caja abierto antes de confirmar una venta (`RU-01`).
* **RF-02:** El sistema debe descontar automáticamente del inventario las unidades vendidas al procesar la transacción (`RU-01`).
* **RF-03:** El sistema debe registrar abonos parciales o totales reduciendo el saldo deudor del cliente y rechazando montos superiores a la deuda (`RU-02`).
* **RF-04:** El sistema debe permitir la apertura de un único turno de caja activo por usuario con un monto inicial (`RU-03`).
* **RF-05:** El sistema debe calcular el efectivo esperado al cierre de turno y registrar la diferencia frente al monto físico declarado (`RU-03`).

### 3. Matriz de Trazabilidad Completa

| RU | RF Asociados | Historia de Usuario | Módulo | Escenario BDD |
| :--- | :--- | :--- | :--- | :--- |
| **RU-01** | `RF-01`, `RF-02` | **HU-001** | `VENTAS` | `clientes.feature` |
| **RU-02** | `RF-03` | **HU-002** | `FIADOS` | `clientes.feature` |
| **RU-03** | `RF-04`, `RF-05` | **HU-003** | `CAJA` | `clientes.feature` |