# Skills — playbooks SDAF (core)

| Campo | Valor |
|--------|--------|
| Versión | 0.3.9 |
| Estado | Approved |
| Fecha | 2026-12-25T11:50+01:00 |
| Norma | `handbook/03`, `handbook/06` §6, `handbook/07`, `AGENTS.md.template` |

Playbooks operativos reutilizables. Viven en **`skills/`**. **No** dependen de Cursor ni de `.cursor/skills/`.

Citar `skill-id@version` en worklogs del consumidor.

> [!CAUTION]
> ⛔ No saltar Gate 0. No aprobar handbook, specs ni ADR.

## Catálogo vigente

| | ID | Prioridad | Estado | Ruta |
|--|----|-----------|--------|------|
| ⛔ | `sdaf-gate0` | alta | Approved | [sdaf-gate0/SKILL.md](sdaf-gate0/SKILL.md) |
| 📝 | `sdaf-worklog-handoff` | alta | Approved | [sdaf-worklog-handoff/SKILL.md](sdaf-worklog-handoff/SKILL.md) |
| 🧭 | `sdaf-agent-router` | alta | Approved | [sdaf-agent-router/SKILL.md](sdaf-agent-router/SKILL.md) |
| 🛠️ | `sdaf-bootstrap` | alta | Approved | [sdaf-bootstrap/SKILL.md](sdaf-bootstrap/SKILL.md) |
| 📝 | `testing-review-pr` | alta | Approved | [testing-review-pr/SKILL.md](testing-review-pr/SKILL.md) |
| ⛔ | `security-review` | alta | Approved | [security-review/SKILL.md](security-review/SKILL.md) |
| 📝 | `spec-draft-pbi` | media | Approved | [spec-draft-pbi/SKILL.md](spec-draft-pbi/SKILL.md) |
| 📝 | `adr-propose` | media | Approved | [adr-propose/SKILL.md](adr-propose/SKILL.md) |
| 🛠️ | `sdaf-adopt-existing` | media | Approved | [sdaf-adopt-existing/SKILL.md](sdaf-adopt-existing/SKILL.md) |
| 🛠️ | `sdaf-upgrade` | media | Approved | [sdaf-upgrade/SKILL.md](sdaf-upgrade/SKILL.md) |
| 🛠️ | `devops-ci-gate` | baja | Approved | [devops-ci-gate/SKILL.md](devops-ci-gate/SKILL.md) |

Skills de stack o dominio no forman parte de este core.

## Restricciones

- No aprobar handbook/specs/ADR.
- No saltar Gate 0.
- No secretos en el repo.
- Castellano en artefactos de ingeniería.
- No commit local ni escritura al remoto (push, tags, releases, merge, PR, APIs, CI que escriba el repo) sin petición humana explícita **en este turno** (H06 §7). El historial de la conversación no autoriza. La excepción del consumidor debe enumerar qué permite.
- Plantilla: [`templates/skill.md`](../templates/skill.md).

## Relacionado

| | Destino | Por qué |
|--|---------|---------|
| 📖 | [H06 §6](../handbook/06-ai-agent-framework.md#6-skills) | Skills vs contratos vs rules |
| ⛔ | [sdaf-gate0](sdaf-gate0/SKILL.md) | STOP antes de código de producto |
| 🛠️ | [sdaf-bootstrap](sdaf-bootstrap/SKILL.md) | Primera materialización |
| 🛠️ | [sdaf-adopt-existing](sdaf-adopt-existing/SKILL.md) | Adopción sobre código existente |
| 🛠️ | [docs/adopcion-y-upgrade.md](../docs/adopcion-y-upgrade.md) | Pin y upgrade |
| 📖 | [H10](../handbook/10-code-review-and-quality-gates.md) | testing-review-pr / QG |

## Historial

| Versión | Fecha | Cambio |
|---------|--------|--------|
| 0.3.9 | 2026-12-25T11:50+01:00 | `sdaf-upgrade` (0.4.0), con el salto a la línea `0.6.0`, queda Approved por aprobación humana |
| 0.3.8 | 2026-11-08T12:57+01:00 | `sdaf-gate0` (0.4.1) y `sdaf-bootstrap` (0.6.0) pasan a Approved por aprobación humana (sin cambio de norma) |
| 0.3.7 | 2026-11-07T18:30+01:00 | `sdaf-gate0` (0.4.1) y `sdaf-bootstrap` (0.6.0) pasan a Draft por nueva versión, pendientes de aprobación humana (unidades de código, ARQ-4.5; sin cambio de norma) |
| 0.3.6 | 2026-10-18T20:14+02:00 | `sdaf-adopt-existing` pasa a Approved por aprobación humana (sin cambio de norma) |
| 0.3.5 | 2026-10-13T15:59+02:00 | Añade `sdaf-adopt-existing` (Draft) al catálogo (sin cambio de norma) |
| 0.3.4 | 2026-10-02T17:28+02:00 | Etiqueta «Catálogo v0.3.x» pasa a «Catálogo vigente» (sin cambio de norma) |
| 0.3.3 | 2026-09-19 | Fila inicial de historial (cabecera ya publicada) |
