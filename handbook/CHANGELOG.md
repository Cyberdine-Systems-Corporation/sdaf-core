# CHANGELOG — handbook sdaf-core

## 0.6.0 — 2026-12-25T11:50+01:00

Línea de constitución nueva y **opt-in** (`sdaf.version: "0.6.0"`): capas core, packs y overlay, y varias unidades de código ([ADR-007](../architecture/decisions/ADR-007-modelo-de-capas-y-precedencia.md) §3–§8). **No** rompe citas `H00`–`H14` ni configs `0.5.x`. El tag `v0.6.0` se crea tras el merge de la línea.

- Capítulos: `H01` `0.4.0` (§3.3: capas y resolución por id) y apéndice B (glosario) `0.3.4`.
- Config: `stack.packs` (`stack.pack` queda como alias obsoleto; declarar los dos es error), `stack.units` (unidades con nombre; no convive con `src_path` ni `tests_path`) y `stack.overlay.replaces` (sustitución explícita de ids de extensión; un id del núcleo es error).
- Pack: manifiesto `sdaf-pack.yaml` con su schema [`sdaf-pack.schema.json`](../sdaf-pack.schema.json), plantilla [`templates/sdaf-pack.yaml`](../templates/sdaf-pack.yaml), [`scripts/validate-pack.py`](../scripts/validate-pack.py) y `validate-config.py --pack-manifest` (rango `core`, colisiones e I4).
- Scripts: [`materialize.py`](../scripts/materialize.py) (orden core, packs y overlay; registro `.sdaf-origin`) y [`check-architecture.py`](../scripts/check-architecture.py) (coherencia entre línea base, ADRs, unidades y specs; input opt-in `check-architecture` de la action).
- Skills: [`sdaf-bootstrap`](../skills/sdaf-bootstrap/SKILL.md) `0.6.0`, [`sdaf-gate0`](../skills/sdaf-gate0/SKILL.md) `0.4.1` y [`sdaf-upgrade`](../skills/sdaf-upgrade/SKILL.md) `0.4.0`. Plantilla `AGENTS.md.template` `0.5.2`.
- Guías: [contrato de pack](../docs/contrato-pack-stack.md), [materialización](../docs/materializacion.md), [migrar de 0.5.x a 0.6.0](../docs/adopcion-y-upgrade.md#migrar-de-05x-a-060) y los escenarios 09 y 10 de [`examples/`](../examples/README.md).
- Worklogs: [`worklogs/INIT-arquitectura/`](../worklogs/INIT-arquitectura/), de `Iteration-028` a `Iteration-040`.

Al subir solo el pin, sin cambiar `sdaf.version`:

- `validate-config.py` avisa de que `stack.pack` está obsoleto.
- `check-worklog-presence.py` da `FAIL` si no puede leer las rutas de código de `sdaf.config.yaml`.
- I4: con `--consumer-root` (la action lo pasa siempre), un contrato local real `agents/<id>-agent.md` cubre su id.

Migración: [guía de adopción](../docs/adopcion-y-upgrade.md#migrar-de-05x-a-060). El pack de referencia publica su versión con `sdaf-pack.yaml` (`0.4.0`) después del tag del core. Pin de árbol: `v0.6.0`. Quien siga en `v0.5.3` o anterior no está obligado a moverlo.

## 0.5.3 — 2026-10-25T18:55+01:00

Parche de línea (**no** breaking de citas `H00`–`H14` ni de configs). Solo tooling y docs: dos opt-in nuevos de la action `validate-sdaf`, desactivados por defecto (con los valores por defecto la action no cambia). La publicación conjunta como parche viene del diseño de ARQ-6.3 («Acepto las proposiciones, adelante», 2026-10-23) y del de ARQ-6.1 («APlicalo», 2026-10-24), aceptados por el humano; el número 0.5.3 es la propuesta del plan y la hora exacta de esas decisiones no se registró.

- Scripts: modo consumidor de [`scripts/check-adrs.py`](../scripts/check-adrs.py) (`--consumer` y `--legacy-up-to N`, corte de ADRs heredados por número; el input `check-adrs` de la action fuerza `--consumer`). [`scripts/check-gate0.py`](../scripts/check-gate0.py) nuevo: comprobaciones **mecánicas** de G0.1, G0.2, G0.4, G0.5 y G0.6 del PBI en curso; es bloqueante (algún `FAIL` da código de salida 1) y no aprueba nada (G0.3 y la excepción de adopción siguen siendo juicio humano); input `check-gate0` y `gate0-pbi` de la action. Módulos de lectura compartidos `scripts/sdaf_adrs.py`, `scripts/sdaf_diff.py` y `scripts/sdaf_docs.py` (refactor sin cambio de comportamiento del core).
- Guía: secciones «Validar los ADRs del consumidor» y «Comprobar Gate 0 en el PR» en [`docs/adopcion-y-upgrade.md`](../docs/adopcion-y-upgrade.md) y [README de la action](../.github/actions/validate-sdaf/README.md).
- Capítulos y skills: sin cambios. `sdaf.version` sigue en `"0.5.0"`.
- Worklogs: [`worklogs/INIT-arquitectura/Iteration-025.md`](../worklogs/INIT-arquitectura/Iteration-025.md), [`Iteration-026.md`](../worklogs/INIT-arquitectura/Iteration-026.md) y [`Iteration-027.md`](../worklogs/INIT-arquitectura/Iteration-027.md).

Quien no use los inputs nuevos no tiene que hacer nada. Para usar `check-adrs` o `check-gate0` en la action hay que pinnear `v0.5.3`. Pin de árbol: `v0.5.3`. Quien siga en `v0.5.2` o anterior no está obligado a moverlo.

## 0.5.2 — 2026-10-18T19:56+02:00

Parche de línea (**no** breaking de citas `H00`–`H14` ni de configs). Completa lo diferido en 0.5.1 para la adopción sobre código existente ([ADR-008](../architecture/decisions/ADR-008-adopcion-sobre-codigo-existente.md)): el catálogo, Gate 0, la tabla de worklog y el bootstrap ya conocen la skill y los perímetros. Decisión del humano el 2026-10-18 («Lo hacemos ahora»; la hora exacta no se registró).

- Capítulos: `H06` `0.3.5` (§6: el catálogo core lista `sdaf-adopt-existing`; sin cambio de norma). `H08` `0.5.0` (§5: fila de worklog para cambios correctivos en el perímetro heredado, ADR-008).
- Skills: [`sdaf-gate0`](../skills/sdaf-gate0/SKILL.md) `0.4.0` (paso 8: la excepción de adopción no hace STOP en un cambio correctivo del perímetro heredado con el ADR Aceptado y vigente; una feature o un cambio de comportamiento pasa antes al perímetro gobernado, donde Gate 0 no cambia). [`sdaf-bootstrap`](../skills/sdaf-bootstrap/SKILL.md) `0.5.1` (deriva a `sdaf-adopt-existing` si el repo ya tiene código previo). [`sdaf-adopt-existing`](../skills/sdaf-adopt-existing/SKILL.md) `0.1.1` Approved por aprobación humana de Manuel Ortiz de Villajos Quirós (2026-10-18; el agente transcribe, H00 §3.3); catálogo [`skills/README.md`](../skills/README.md) `0.3.6`.
- Worklog: [`worklogs/INIT-arquitectura/Iteration-023.md`](../worklogs/INIT-arquitectura/Iteration-023.md).

Quien no adopte sobre código existente no tiene que hacer nada. `sdaf.version` sigue en `"0.5.0"`. Pin de árbol: `v0.5.2`. Quien siga en `v0.5.1` o anterior no está obligado a moverlo.

## 0.5.1 — 2026-10-18T19:21+02:00

Parche de línea (**no** breaking de citas `H00`–`H14` ni de configs). Añade un procedimiento **opcional** para adoptar SDAF sobre un repo con código previo ([ADR-008](../architecture/decisions/ADR-008-adopcion-sobre-codigo-existente.md)); no añade gates ni cambia los existentes ([H13 §5](13-enmienda-excepciones-ciclo-de-vida.md)). Fusionado por @mortiz-iadev (CODEOWNERS) en el PR #50.

- Capítulos: `H05` `0.6.0` (nota de la excepción de adopción y de los perímetros gobernado y heredado). `H13` `0.5.0` (§3: la excepción de adopción como caso de la excepción temporal; ADR con `Tipo | Excepción`, sin tipo nuevo). `H04` `0.4.0` (§4: «Origen» es lista cerrada y suma el valor `caracterización`; specs de caracterización). `H10` `0.5.1` (nota de la línea `0.5.0` opt-in junto a QG-Arch, sin cambio de norma).
- Skills: [`sdaf-adopt-existing`](../skills/sdaf-adopt-existing/SKILL.md) `0.1.0` nueva (Draft, pendiente de aprobación humana; ADR-008 §6). Catálogo [`skills/README.md`](../skills/README.md) `0.3.5`.
- Plantillas: `AGENTS.md.template` `0.5.1`. [`spec.md`](../templates/spec.md) (valor de Origen), [`adr.md`](../templates/adr.md) (marca «decisión heredada» para ADRs de reconocimiento) y [`architecture-description.md`](../templates/architecture-description.md) (marca «heredada» en unidades), sin bump de plantillas.
- Guía: sección «Adoptar sobre un repo con código» en [`docs/adopcion-y-upgrade.md`](../docs/adopcion-y-upgrade.md#adoptar-sobre-un-repo-con-código). Navegación de MkDocs al día.
- Diferido a un parche posterior (reabrible): H06 §6 (catálogo), `sdaf-gate0`, H08 §5 y `sdaf-bootstrap` aún no listan la skill ni conocen los perímetros. Limitación de tooling: `check-worklog-presence.py` solo mira `stack.src_path` y `stack.tests_path` (la línea 0.6.0 trae unidades de código).
- Worklog: [`worklogs/INIT-arquitectura/Iteration-022.md`](../worklogs/INIT-arquitectura/Iteration-022.md).

Quien no adopte sobre código existente no tiene que hacer nada. `sdaf.version` sigue en `"0.5.0"`. Pin de árbol: `v0.5.1`. Quien siga en `v0.5.0` o anterior no está obligado a moverlo.

## 0.5.0 — 2026-10-12T18:47+02:00

Línea nueva de constitución, **opt-in**, con cambio **incompatible** en Gate 0 (G0.6 nuevo; G0.3 y G0.4 redefinidos; [H13 §5](13-enmienda-excepciones-ciclo-de-vida.md)). **No** rompe citas `H00`–`H13`: H14 se añade sin renumerar. Aceptada por humano: Manuel Ortiz de Villajos Quirós (@mortiz-iadev, CODEOWNERS). Quien se quede en `0.4.x` o anterior no está obligado.

- Capítulos: [H14](14-architecture-description.md) nuevo (`0.1.2`, Approved): línea base arquitectónica del consumidor en `architecture/description.md`. H01 `0.3.0`: precedencia única (spec y ADR al mismo nivel; conflicto = STOP y enmienda) y pipeline. H03 `0.3.0`: árbol con `architecture/description.md` y `specs/integration/`. H04 `0.3.0`: tipo Integración, campos Unidades y Origen y atributos de calidad. H05 `0.5.0`: G0.6 nuevo, G0.3 contra la línea base, G0.4 con unidades y STOP en G0.1–G0.6. H10 `0.5.0`: QG-Arch contra las reglas de dependencia de la línea base. `A-templates` `0.3.5`: lista la plantilla de PBI.
- Agentes y prompts: `architecture-agent` `0.2.0` (contrato y prompt), `master-architect` `0.2.0`, `architecture-review` `0.4.0` y `backlog-refinement` `0.4.0`.
- Skills: `sdaf-gate0` `0.3.0`, `testing-review-pr` `0.4.0`, `adr-propose` `0.3.0`, `spec-draft-pbi` `0.3.0`, `sdaf-bootstrap` `0.5.0` y `sdaf-upgrade` `0.3.1`.
- Plantillas: [`architecture-description.md`](../templates/architecture-description.md) y [`pbi.md`](../templates/pbi.md) nuevas; `handbook-product.md` `0.1.1` enlaza la línea base; `AGENTS.md.template` `0.5.0` remite a la precedencia única de H01 §3.2.
- ADRs: [ADR-005](../architecture/decisions/ADR-005-linea-base-arquitectonica.md) a [ADR-009](../architecture/decisions/ADR-009-idioma-de-artefactos.md) Aceptados. El ciclo de vida de ADR-006 (estados, sustitución recíproca, excepciones con caducidad) lo comprueba `check-adrs.py`.
- Mapa de navegación y fixtures de ADR de los tests de `check-adrs.py` al día con la línea.
- Worklogs: [`worklogs/INIT-arquitectura/Iteration-005.md`](../worklogs/INIT-arquitectura/Iteration-005.md) … [`Iteration-020.md`](../worklogs/INIT-arquitectura/Iteration-020.md).

`sdaf.version: "0.5.0"` nombra esta línea. Pin de árbol: `v0.5.0`. Quien siga en `0.4.x` mantiene `sdaf.version: "0.4.0"`; con pin `v0.3.3`, `"0.3.0"`.

## 0.4.3 — 2026-10-02T17:29+02:00

Parche de redacción (**no** breaking de citas `H00`–`H13` ni de configs). Cierra la incoherencia de versiones (H-10) de la iniciativa [INIT-arquitectura](../docs/iniciativas/INIT-arquitectura.md), sin cambio de norma.

- `H05` `0.3.4`: G2.3 deja de condicionar el checklist de H10 a un pin `0.3`.
- `H06` `0.3.4`: §3 retira «v0.2» de «Por defecto».
- `README.md`: capítulos Approved `00–13` y línea `0.4.0` en la tabla «Tres puertas».
- Esquema de config, ejemplos y catálogos (`skills/README.md` `0.3.4`, `prompts/README.md`): las etiquetas «v0.3» nombran la línea vigente; el pin del ejemplo pasa a `v0.4.x`.
- Worklog: [`worklogs/INIT-arquitectura/Iteration-004.md`](../worklogs/INIT-arquitectura/Iteration-004.md).

Nadie tiene que hacer nada. `sdaf.version` sigue en `"0.4.0"`. Pin de árbol: `v0.4.3`. Quien siga en `v0.4.2` o anterior no está obligado a moverlo.

## 0.4.2 — 2026-09-26T17:27+02:00

Parche (**no** breaking de citas `H00`–`H13` ni de configs). Sin cambio de capítulos. Cierra el seguimiento de [ADR-004](../architecture/decisions/ADR-004-tooling-externo-de-agentes.md).

- `AGENTS.md.template` `0.4.2`: sección opcional «Tooling externo» con la cláusula de precedencia (Gate 0, H06 §7 y worklogs sobre `sdd-*`, ODD y la memoria del tooling). Se borra al materializar si `tooling.gentle_ai` no se declara.
- `sdaf-bootstrap` `0.4.2`: `tooling` opcional en la config y la sección anterior solo si se declara.
- Worklog: [`worklogs/ADR-004-tooling-externo/Iteration-006.md`](../worklogs/ADR-004-tooling-externo/Iteration-006.md).

Quien no adopte tooling externo no tiene que hacer nada. Quien lo adopte regenera `AGENTS.md` ([`sdaf-upgrade`](../skills/sdaf-upgrade/SKILL.md) paso 4). `sdaf.version` sigue en `"0.4.0"`. Pin de árbol: `v0.4.2`. Quien siga en `v0.4.1` o `v0.4.0` no está obligado a moverlo.

## 0.4.1 — 2026-09-26T11:41+02:00

Parche (**no** breaking de citas `H00`–`H13` ni de configs: toda `sdaf.config.yaml` válida en `0.4.0` sigue siéndolo). Sin cambio de capítulos. ADR-004 aceptado por humano: Manuel Ortiz de Villajos Quirós (@mortiz-iadev, CODEOWNERS).

- [ADR-004](../architecture/decisions/ADR-004-tooling-externo-de-agentes.md) Aceptado: el tooling externo de agentes (gentle-ai como caso de referencia) es una capa de entorno del consumidor, opcional y subordinada al método. Specs y worklogs siguen siendo la única evidencia; Gate 0 y H06 §7 prevalecen sobre sus flujos.
- Config: bloque opcional `tooling` con `tooling.gentle_ai` (`null`, release semver o SHA de commit de 40 hex; una rama no vale). Ausente o `null` = no adoptado.
- Validador: aviso **T1** (nunca error) si `tooling.gentle_ai` es una release ≤ `3.7.0`, que incluye el componente `sdd`.
- HOWTO nuevo: [`docs/integracion-gentle-ai.md`](../docs/integracion-gentle-ai.md) (matriz de encaje, SDD frente a Gate 0, cláusula de precedencia para `AGENTS.md`).
- Worklogs del cambio: [`worklogs/ADR-004-tooling-externo/`](../worklogs/ADR-004-tooling-externo/Iteration-005.md) (iteraciones 001–005).

`sdaf.version` sigue en `"0.4.0"`: nombra la línea, no el parche. Pin de árbol: `v0.4.1`. Quien siga en `v0.4.0` no está obligado a moverlo.

## 0.4.0 — 2026-09-24T18:54+02:00

Línea nueva de constitución (**no** breaking de citas `H00`–`H12`). Aceptada por humano: Manuel Ortiz de Villajos Quirós (@mortiz-iadev, CODEOWNERS). Quien se quede en `v0.3.3` o `v0.2.1` no está obligado.

- H13 Approved (`0.4.0`): enmienda, excepciones con caducidad, derogación, qué es breaking, regla de bump, mantenedor único y fechas con hora y zona desde esta línea (§9). Parte IV del índice.
- ADR-001 (núcleo reutilizable), ADR-002 (gobernanza) y ADR-003 (formato) Aceptados, en [`architecture/decisions/`](../architecture/decisions/README.md). Los ADRs del core se numeran desde 001: «ADR-008» en las entradas anteriores equivale a ADR-001.
- H00 `0.4.0`: remite a H13. H10 `0.4.0`: «nominada» = CODEOWNERS; el mantenedor nombrado puede aprobar su propio PR. H08 `0.4.0`: worklog con frontmatter, `inicio`/`fin` con hora y zona, `tiempo` y `coste` estructurados (`N/D` solo con motivo) y `commit`/`pr`/`rama`/`sha`; la tabla vigente sigue válida, sin backfill. H07 `0.3.0`: el andamiaje de capítulos vive en `handbook/_meta/`. H03 `0.2.3`: el core publica sus ADRs.
- Formato: cabecera, TOC, Relacionado e Historial de los capítulos salen del cuerpo a `handbook/_meta/` e `handbook/index.yaml`. Quien parsee el historial en el cuerpo debe leer el sidecar.
- Tooling: validador de config (I1–I3 error, I4 aviso / `--strict-i4`), action `validate-sdaf`, metadatos de versión, historial que solo crece, fechas con hora (H13 §9), ADRs del core (`check-adrs.py`: numeración, estado, fechas e índice), schema de worklog, presencia de worklog.
- Worklog del cambio: [`worklogs/INIT-auditoria-v0.3.3/Iteration-001.md`](../worklogs/INIT-auditoria-v0.3.3/Iteration-001.md). El core guarda en `worklogs/` los worklogs de sus cambios materiales ([H08 §5](08-agent-traceability.md)).

`sdaf.version: "0.4.0"` nombra esta línea. Pin de árbol: `v0.4.0`. Quien siga en `v0.3.3` mantiene `sdaf.version: "0.3.0"`.

## 0.3.3 — 2026-09-19

Parche (**no** breaking de citas `H00`–`H08`). H06 §7: **encargo vigente** = el mensaje de usuario de **este turno**. El historial de la conversación, un PR abierto o terminar archivos no autorizan commit ni escritura al remoto. Autoriza solo lo que este mensaje nombra.

Copia operativa: regla IDE `git-remoto-encargo`, `AGENTS.md.template`, `prompts/system/master-architect.md`.

`sdaf.version` nombra la **línea de constitución** (`0.3.0`), no un tag. Pin de árbol: `v0.3.3`.

## 0.3.2 — 2026-09-19

Parche (**no** breaking de citas `H00`–`H08`). Ganchos de gobernanza **sin estatizar adopción**:

- H12 §3: catálogo de referencias con uso **baseline** / **overlay** (N/A salvo ADR) / **fuera del método** (GRC o handbook de producto). SSDF/800-218A, SBOM/AIBOM y 42001/AI Act/CRA no entran en el baseline.
- H12 §5.2 / H10: QG-Sec alineado al mapa §4.3 (secreto, bypass de auth, injection, SSRF, CVE crítica identificada en el review). Scanner con umbral = overlay.
- H10: QG-Review exige aprobación humana nominada del merge; el dictamen del agente no basta.
- H08 §4.3: origen de cambios (`humano` / `ia` / `mixto` / `dependencia`) en worklogs **nuevos** de código de producto; sin backfill.
- Catálogo: `security-review` prioridad alta.

`sdaf.version` nombra la **línea de constitución** (`0.3.0`), no un tag. Pin de árbol: `v0.3.2` (incluido en `v0.3.3`).

## 0.3.1 — 2026-09-19

Parche (**no** breaking de citas `H00`–`H08`). Enmienda de H06: los agentes no crean commit local ni alteran el remoto del proyecto sin petición humana explícita. El criterio es el **efecto** (el remoto cambia), no el comando: push, tags, releases, merge, PR, APIs de contenidos, CI que escriba el repo. Terminar archivos o un DoD no autoriza git.

El consumidor puede exceptuarlo por cláusula en su `AGENTS.md` o por ADR; la cláusula debe **enumerar** qué permite. Lo no enumerado sigue prohibido. Force-push, reescribir historia y auto-merge siguen exigiendo orden humana.

`sdaf.version` nombra la **línea de constitución** (`0.3.0`), no un tag. Esta entrada **no** tiene tag `v0.3.1`. Pin de árbol: `v0.3.2` o `v0.3.3`.

## 0.3.0 — 2026-09-19

Línea nueva de constitución (**no** breaking de citas `H00`–`H08`). Caps. 09–12, apéndice B, skills y prompts Parte III: **Approved** (aprobación humana del director técnico).

- Parte III — Calidad y entrega: H09 Testing, H10 Review/QG, H11 DevOps, H12 Security (trasplante genérico extract H16/H17/H18/H20; stack y producto fuera).
- Apéndice B: glosario de método (sin ubiquitous language de dominio).
- Skills `testing-review-pr`, `security-review`, `devops-ci-gate`.
- Prompts `prompts/review/`, `prompts/quality/`, `prompts/planning/`.
- Plantilla `templates/security.md` (el consumidor materializa `SECURITY.md`).

El consumidor puede seguir pinneado a `v0.2.1` / `sdaf.version` `0.2.0` hasta que adopte esta línea. Esta entrada **no** tiene tag `v0.3.0`. Pin de árbol de la línea 0.3: `v0.3.2` o `v0.3.3`. `sdaf.version: "0.3.0"` nombra la línea de constitución, no un tag.

## 0.2.2 — 2026-09-17

Parche de navegación y formato (no breaking, **sin** cambio de significado normativo).

- TOC «En esta página» y bloque Relacionado en capítulos 00–08 y A.
- Diagramas Mermaid (con color semántico) en el índice, H01, H04, H05, H06, H08 y HOWTO de adopción.
- Alertas GFM (NOTE/TIP/WARNING/CAUTION/IMPORTANT) y vocabulario visual cerrado en README, `docs/` y skills.
- Checker de enlaces sobre todo el árbol markdown; checklist de página y mapa de clics en `docs/`.

`sdaf.version` del consumidor puede seguir en `0.2.0`. El pin de árbol recomendado sigue siendo el tag `v0.2.1` hasta el próximo tag.

## 0.2.1 — 2026-09-13

Parche (no breaking). Campos opcionales un ciclo.

- H06 §4: contexto autorizado en el contrato (índice; el agente abre artefactos, no mega-prompt).
- H07 §7: resumen = índice (`id@version` + 1 línea); prohibido como sustituto del prompt o como mega-resumen multi-agente.
- H08 §4: recibo de iteración y línea de decisión opcionales; sin backfill de worklogs.
- Plantillas `templates/worklog.md` y `templates/agent-contract.md`.

`sdaf.version` del consumidor puede seguir en `0.2.0` hasta pin al tag `v0.2.1`.

## 0.2.0 — 2026-08-25

### Breaking: renumeración correlativa

| Antes (0.1.x) | Después (0.2.0) |
|---------------|-----------------|
| 00 preface | 00 preface |
| 05 framework | 01 framework |
| 06 principles | 02 principles |
| 07 repository | 03 repository |
| 08 specification | 04 specification |
| 09 workflow | 05 workflow |
| 13 agents | 06 agents |
| 14 prompts | 07 prompts |
| 15 traceability | 08 traceability |
| B templates | A templates |

Partes: **I — Método** (01–05), **II — Ingeniería IA** (06–08), **Apéndice A**.

### Enmiendas de anclaje

- H01 §6: pack no contradice handbook; contrato en `docs/contrato-pack-stack.md`.
- H03: pin a tag sdaf-core; procedimiento en `docs/adopcion-y-upgrade.md`.
- H05 §2: paso 0 bootstrap (`sdaf-bootstrap`).
- H06 §6: catálogo con `sdaf-bootstrap` y `sdaf-upgrade`.
- Apéndice A: plantilla `handbook-product.md`.

## 0.1.1 — 2026-08-24

- Constitución del método **Approved** (aprobación explícita del director técnico): caps. 00, 05–09, 13–15, B.

## 0.1.0 — 2026-08-24

- Extracción Draft del método (ADR-008): preface, Parte II (05–09), Parte IV (13–15), apéndice B.
- Norma explícita: `specs/` del consumidor es la verdad operativa; el stack concreto queda fuera del core.
