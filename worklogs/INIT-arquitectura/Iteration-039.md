---
pbi: INIT-arquitectura
iteracion: Iteration-039
fecha: 2026-12-25
inicio: 2026-12-25T11:00:00+01:00
fin: 2026-12-25T11:20:00+01:00
agente: humano + asistente IA (Claude Code, app de escritorio)
modelo: claude-sonnet-5-6
version_prompt: "N/D: encargo ad hoc en Claude Code, sin prompt versionado de prompts/"
prompt_base: ninguno (encargo ad hoc)
prompts_adicionales: ninguno
skills: ninguna
reglas_ide: idioma-castellano
ad_hoc: "Encargo del humano en la sesión: «Realiza el siguiente paso» (2026-12-25); el siguiente paso del plan es el PR3 (A2). Decisión del humano (2026-11-10): «Con --consumer-root, un contrato real satisface I4»."
contexto: "Tercer PR de los hallazgos genéricos del piloto de la línea 0.6.0 (A2), prerrequisito de ARQ-4.8."
especificaciones_utilizadas: "odd/tasks/piloto-hallazgos.md (L2); invariante 4 de sdaf.config.schema.yaml; ADR-002 (severidad de I4)"
archivos_leidos: "scripts/validate-config.py, scripts/test-validate-config.py, sdaf.config.schema.yaml, docs/contrato-pack-stack.md, .github/actions/validate-sdaf/ (action.yml y README), ADR-002 y handbook H13 (severidad de I4)"
archivos_modificados: "scripts/validate-config.py, scripts/test-validate-config.py, sdaf.config.schema.yaml, docs/contrato-pack-stack.md, .github/actions/validate-sdaf/README.md, docs/iniciativas/INIT-arquitectura.md (plan 0.1.39), docs/iniciativas/README.md y este worklog."
origen_cambios: "Redacción del asistente en línea (sin subagente); ver cuerpo."
resultado: "Con --consumer-root, un fichero real agents/<id>-agent.md cubre su id de extensión en I4 y retira el aviso o el error; un enlace simbólico no cuenta. La severidad de I4 no cambia. Plan 0.1.39; ARQ-4.8 sigue pendiente. Sin tag ni release."
tiempo: PT15M
coste:
  modalidad: suscripcion
  importe: null
  moneda: null
  tokens: null
  fuente: "N/D: la sesión no expone tokens ni consumo; plan de suscripción sin importe por uso"
observaciones: "Inicio y tiempo son estimaciones, sin cronometrar. Sin entrada de handbook/CHANGELOG.md hasta ARQ-4.8; sdaf.version no cambia."
pruebas_ejecutadas: "Locales (Windows y WSL): ver cuerpo."
estado: hecho
siguiente_agente: humano (confirmar el commit, el push y el PR; después revisar y fusionar)
commit: null
pr: null
rama: fix/i4-contrato-local
sha: null
resumen_acumulado: "ad hoc — piloto de la línea 0.6.0: un contrato local real satisface I4 con --consumer-root (A2) y plan 0.1.39 en rama local; sin PR"
---

# INIT-arquitectura / Iteration-039

## Línea de decisión

- Alcance: solo A2. La severidad de I4 (aviso por defecto; `--strict-i4` es error; ADR-002 y H13) no cambia: cambia cuándo un id se considera cubierto, conforme a la invariante 4 («packs o contratos locales»).
- «Fichero real»: un enlace simbólico no cuenta. Una copia materializada de un pack sí es un fichero real y cuenta; no se consulta `.sdaf-origin`.
- Con un pack declarado sin manifiesto, I4 sigue sin concluir nada, como antes.

## Pruebas

- RED antes de implementar: fallaban 3 casos nuevos; los que fijan la conducta anterior pasaban.
- GREEN en Windows: test-validate-config.py sin fallos (el caso del enlace simbólico se salta).
- Diferencial contra una copia de HEAD sobre fixtures y ejemplos, con y sin --strict-i4, manifiesto y --consumer-root: solo hay diferencias cuando existen los contratos locales.
- WSL (Ubuntu): pasa el caso del enlace simbólico real y test-materialize.py corre sin saltos, con lo que queda probada la pista de migración de Iteration-037 con un enlace real. test-validate-config.py tiene 1 fallo («units vacía»), que se reproduce en HEAD: mensaje de jsonschema 4.10.3.

## Origen de cambios

| Archivo | Origen | Notas |
|---------|--------|-------|
| scripts/validate-config.py, scripts/test-validate-config.py | IA, redacción en línea | Pendiente de revisión humana |
| sdaf.config.schema.yaml, docs/contrato-pack-stack.md, README de la action | IA, redacción en línea | |
| docs/iniciativas/INIT-arquitectura.md, docs/iniciativas/README.md | IA, redacción en línea | Plan 0.1.39 e índice |
