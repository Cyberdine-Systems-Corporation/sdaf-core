# Ejemplos de `sdaf.config.yaml`

Cada archivo es un escenario **completo y válido** en la línea vigente. Copia el que más se acerque y cambia `project.name`.

| Archivo | Qué ilustra |
|---------|-------------|
| [01-default-core.yaml](01-default-core.yaml) | Recomendado: solo método, 3 activos, stubs del core, sin pack ni fusiones extra |
| [02-minimo.yaml](02-minimo.yaml) | Mínimo obligatorio (defaults de rutas) |
| [03-rutas-custom.yaml](03-rutas-custom.yaml) | Código/tests fuera de `src/` y `tests/` |
| [04-pack-stack.yaml](04-pack-stack.yaml) | Pack de stack (`stack.packs`) sin cambiar el modelo de agentes del core |
| [05-fusiones-mvp.yaml](05-fusiones-mvp.yaml) | `testing-review` y `domain-application` como fusiones explícitas |
| [06-agentes-desacoplados.yaml](06-agentes-desacoplados.yaml) | Testing y Review separados; Domain y Application activos |
| [07-pack-frontend.yaml](07-pack-frontend.yaml) | Pack + agente `frontend` (extensión; el core no lo envía) |
| [08-completo.yaml](08-completo.yaml) | Todas las claves rellenadas a la vez, incluido `tooling` (referencia de techo) |
| [09-varios-packs.yaml](09-varios-packs.yaml) | Core + dos packs (`stack.packs`) + `stack.overlay.replaces` con una sustitución explícita (ids ficticios) |
| [10-varias-unidades.yaml](10-varias-unidades.yaml) | Monorepo: `stack.units` con tres unidades, una sin `tests`, en lugar del atajo `src_path`/`tests_path` |

Copia canónica en la raíz del core (mismo contenido que 01): [`../sdaf.config.example.yaml`](../sdaf.config.example.yaml).

Catálogo de claves: [`../sdaf.config.schema.yaml`](../sdaf.config.schema.yaml).

---

## Cómo elegir escenario

```mermaid
flowchart TD
  Q1{Solo metodo sin pack?}
  Q1 -->|YAML corto| E02[02-minimo]
  Q1 -->|Recomendado| E01[01-default-core]
  Q1 -->|No| Q2{Codigo fuera de src?}
  Q2 -->|Si| E03[03-rutas-custom]
  Q2 -->|No| Q3{Que variante?}
  Q3 -->|Pack de stack| E04[04-pack-stack]
  Q3 -->|Fusiones MVP| E05[05-fusiones-mvp]
  Q3 -->|Agentes desacoplados| E06[06-agentes-desacoplados]
  Q3 -->|Pack y frontend| E07[07-pack-frontend]
  Q3 -->|Todo declarado| E08[08-completo]
  Q3 -->|Varios packs y overlay| E09[09-varios-packs]
  Q3 -->|Varias unidades de codigo| E10[10-varias-unidades]
  classDef ok fill:#d4edda,stroke:#2d6a4f,color:#1a1a1a;
  classDef stub fill:#e9ecef,stroke:#6c757d,color:#1a1a1a;
  class E01 ok
  class E02,E03,E04,E05,E06,E07,E08,E09,E10 stub
```

---

## Uso de cada bloque (detalle)

### `sdaf.version`

Nombra la **línea de constitución**, no un tag. Si el consumidor dice `0.2.0` y el core avanza a la línea `0.3.0`, el upgrade es un diff explícito (submodule, copia o release), no un cambio silencioso. Los ejemplos de este árbol usan `"0.6.0"` (pin `v0.6.0`, que se crea tras el merge de la línea); validar sin `--pack-manifest` un escenario con packs emite un `WARN` por pack. Con pin `v0.5.x`, `sdaf.version` es `"0.5.0"`; con pin `v0.4.x`, `sdaf.version` es `"0.4.0"`; con pin `v0.3.3`, `"0.3.0"`. No existe el tag `v0.3.0`.

### `project.name`

Nombre corto del producto. Se usa al generar `AGENTS.md` (`{{PROJECT_NAME}}`). No es el nombre del pack ni el de la org de GitHub, salvo que coincidan.

### `project.language`

En la línea vigente **solo** `es`. Fija el idioma de commits, PRs, specs, ADRs, prompts y worklogs. No traduce el código fuente: eso lo decide el ADR de coding standards del consumidor o el pack. La decisión está registrada en [ADR-009](../architecture/decisions/ADR-009-idioma-de-artefactos.md).

### `stack.packs`

- `[]` (o el alias `stack.pack: null`, que usan 01, 02, 03 y 06): Gate 0 y router funcionan; no hay skills `csharp-*` / `blazor-*` / equivalente.
- `["sdaf-stack-<id>@<semver>"]`: el consumidor **añade** contratos, skills y (si aplica) ids de agentes de extensión. El pack **no** puede contradecir el handbook del core. Con más de un elemento, dos referencias con el mismo id de pack son error aunque cambie la versión; el orden de las capas al materializar lo fija el de `--pack` ([materialización](../docs/materializacion.md#orden-de-capas)). [09-varios-packs.yaml](09-varios-packs.yaml) lo muestra con dos packs ficticios.

El stack concreto (lenguaje, UI, base de datos) sigue yéndose a **ADRs del consumidor**. El pack solo aporta playbooks.

> [!NOTE]
> El alias `stack.pack` (un solo pack, como texto o `null`) está obsoleto: el validador sigue aceptándolo con un aviso y pide usar `stack.packs`. No puede coexistir con `stack.packs`. Solo 01, 02, 03 y 06 conservan `stack.pack: null` (sin pack, sin aviso); el resto usa `stack.packs`. Los fixtures `config-alias*.yaml` de `scripts/testdata/` lo mantienen cubierto.

### `stack.overlay.replaces`

Ids de extensión (nunca del núcleo) que el overlay del consumidor sustituye de forma explícita ([ADR-007](../architecture/decisions/ADR-007-modelo-de-capas-y-precedencia.md) §5). Cada id debe estar declarado en `agents`. Declararlo no instala ni cambia ningún pack; solo deja constancia de la sustitución. [09-varios-packs.yaml](09-varios-packs.yaml) sustituye `example-extension`, uno de los ids que aportan sus packs.

### `stack.src_path` / `stack.tests_path`

Rutas relativas a la raíz del consumidor. `sdaf-gate0` trata cambios bajo `src_path` como implementación de producto. Si el código vive en `apps/api`, decláralo aquí; no hace falta enmienda al handbook. Son el atajo de una sola unidad de código.

### `stack.units`

Lista de unidades de código del consumidor, cada una con `name`, `src` y, opcional, `tests`: la forma general cuando hay más de una. Gate 0 y la comprobación de worklog usan las rutas de todas las unidades.

- **No se mezcla con el atajo:** declarar `stack.units` junto a `stack.src_path` o `stack.tests_path` es error.
- **Nombre:** texto libre, no vacío, único en la lista y sin espacios ni saltos de línea en los extremos. Debe coincidir con una unidad de la línea base ([ADR-005](../architecture/decisions/ADR-005-linea-base-arquitectonica.md)); `validate-config.py` no lo comprueba, `check-architecture.py` (ARQ-6.2) sí.
- **Rutas:** relativas a la raíz, sin ruta absoluta ni segmento `..`. Si una unidad se solapa con otra, el validador avisa; no es error.
- **Con cualquier `sdaf.version`:** no depende de la versión del core.

[10-varias-unidades.yaml](10-varias-unidades.yaml) muestra tres unidades de un monorepo, una de ellas sin `tests`. El catálogo de claves ([`sdaf.config.schema.yaml`](../sdaf.config.schema.yaml)) trae las reglas completas.

### `agents.active` vs `agents.stubs`

| | `active` | `stubs` |
|--|----------|---------|
| Handoff canónico | Sí, por tipo de salida | No, salvo encargo humano |
| Contrato + prompt | Obligatorio | Obligatorio (listos) |
| Thrash | Cada activo cuenta | Cero si nadie los llama |

Regla práctica: con un solo supervisor, 3–5 activos. Más activos → 06 o 08 solo si hay capacidad de handoff.

### `agents.fusions`

Declara que **un** agente cubre **varios** roles.

```yaml
fusions:
  testing-review: [testing, review]
  domain-application: [domain, application]
```

Efecto en el router (`sdaf-agent-router`):

- Specs → `specification`
- ADR → `architecture`
- Tests o review de PR → `testing-review` (no `testing` ni `review`)
- Código de dominio o aplicación → `domain-application` (no los miembros por separado)

Los miembros van a `stubs` para poder desfusionar después sin inventar contratos.

### Extensiones (`frontend`, `infrastructure`, `ai`)

No están en `sdaf-core`. Solo en ejemplos 07 y 08, con algún pack en `stack.packs` (o contratos locales equivalentes). Los ids de extensión de 09 (`example-extension`, `other-extension`) son ficticios y vienen de los packs de ejemplo. Si los pones en `active` sin pack ni archivos `agents/<id>.md`, el router no tiene contrato.

### `tooling.gentle_ai`

Opcional. Declara si el consumidor adopta [gentle-ai](../docs/integracion-gentle-ai.md) y qué versión ([ADR-004](../architecture/decisions/ADR-004-tooling-externo-de-agentes.md)).

- Bloque ausente o `null`: no adoptado. Es el default y el de todos los ejemplos salvo el 08.
- Una release (`"4.2.0"`) o un SHA de commit completo: adoptado. El `AGENTS.md` lleva la cláusula de precedencia de la guía.
- Releases ≤ `3.7.0`: incluyen el componente `sdd`, incompatible con Gate 0. El validador avisa (**T1**) y el componente no se instala; desde v4.0.0 no existe.
- 08 declara el SHA `4acaf4241beae1e0c977c92dfe406a270f8d40de`, el commit de la release v4.2.0: es reproducible y no dispara T1.

No cambia Gate 0 ni el router. Solo aparece en 08.

---

## Errores frecuentes

> [!WARNING]
> Estos patrones dejan el router o Gate 0 en estado ambiguo. Corregir la config antes de implementar.

| Config | Problema |
|--------|----------|
| Mismo id en `active` y `stubs` | Ambigüedad; el router no sabe si invocar |
| `fusions.foo` sin `foo` en `active` | Fusión fantasma |
| `domain` y `domain-application` ambos `active` | Doble dueño del mismo diff |
| `frontend` activo y `packs: []` | Id de extensión sin playbook |
| `stack.units` junto a `src_path` o `tests_path` | Conviven como error: usar solo uno de los dos |
| `stack.pack` junto a `stack.packs` | Error; además `stack.pack` está obsoleto |
| `language: en` | No soportado en la línea vigente ([ADR-009](../architecture/decisions/ADR-009-idioma-de-artefactos.md)) |
| Omitir `sdaf.version` | No se sabe qué constitución del método aplica |
| `tooling.gentle_ai: main` | Una rama no fija versión; declarar una release o un SHA de commit |

## Relacionado

| | Destino | Por qué |
|--|---------|---------|
| 🛠️ | [docs/adopcion-y-upgrade.md](../docs/adopcion-y-upgrade.md) | Dónde copiar el escenario |
| | [sdaf.config.schema.yaml](../sdaf.config.schema.yaml) | Catálogo de claves |
| 📦 | [contrato-pack-stack.md](../docs/contrato-pack-stack.md) | Si `stack.packs` no está vacío |
