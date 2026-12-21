# DR prototypes

Clickable HTML prototypes of Dominican government services, in the gob.do /
drimstack house style. Each is a self-contained `index.html` — open it in a
browser, no build step.

**▶ Live: <https://ivyleavedtoadflax.github.io/DR-prototypes/>** — the landing
page (`index.html`) lists them all.

## Projects

### Empezar un negocio
Start-a-business journey (a *momento de vida* on the gob.do Portal Único).

| Prototype | Idea |
|-----------|------|
| [1 · Guía paso a paso](https://ivyleavedtoadflax.github.io/DR-prototypes/empezar-un-negocio/prototype-1-guia-paso-a-paso/index.html) | The full step-by-step guide |
| [2 · Asistente: arme su plan](https://ivyleavedtoadflax.github.io/DR-prototypes/empezar-un-negocio/prototype-2-asistente-plan/index-v2.html) | Personalised checklist — three questions, only the steps that apply. **v2** adds real cost + time per step ([v1](https://ivyleavedtoadflax.github.io/DR-prototypes/empezar-un-negocio/prototype-2-asistente-plan/index.html), [changelog](empezar-un-negocio/prototype-2-asistente-plan/CHANGELOG-v2.md)) |
| [3 · Ventanilla única](https://ivyleavedtoadflax.github.io/DR-prototypes/empezar-un-negocio/prototype-3-ventanilla-unica/index.html) | Single-window transactional flow |
| [4 · Solicitud guiada](https://ivyleavedtoadflax.github.io/DR-prototypes/empezar-un-negocio/prototype-4-solicitud-guiada/index.html) | **Research-driven end-to-end redesign** of the full trámite, from a 6-persona study of the live Ventanilla Única — honest cost/tax before the form, a company-type helper, an accessible step-by-step wizard, and a working passport/non-resident path. **v2** covers the full mega-form ([v1](https://ivyleavedtoadflax.github.io/DR-prototypes/empezar-un-negocio/prototype-4-solicitud-guiada/index-v1.html), [gap analysis](empezar-un-negocio/prototype-4-solicitud-guiada/GAP-ANALYSIS.md)) |

### Certificación de Uso de Suelo (ADN)
Construction-permit content for the **Ayuntamiento del Distrito Nacional**
(adn.gob.do). `REVIEW.md` is the content review that briefed these;
`_house-style.html` is the shared style reference.

| Prototype | Idea |
|-----------|------|
| [1 · Página de servicio](https://ivyleavedtoadflax.github.io/DR-prototypes/certificacion-uso-de-suelo/prototype-1-pagina-de-servicio/index.html) | Rewrite the service page |
| [2 · Reúna documentos](https://ivyleavedtoadflax.github.io/DR-prototypes/certificacion-uso-de-suelo/prototype-2-reune-documentos/index.html) | Help the applicant gather documents first |
| [3 · Solicitud en línea](https://ivyleavedtoadflax.github.io/DR-prototypes/certificacion-uso-de-suelo/prototype-3-solicitud-en-linea/index.html) | Take the whole trámite online |

### Analítica como servicio
Analytics from gob.do for **institutional staff**, tested on a simulated INTRANT
service (renovación de licencia de conducir) with invented data.
[`README.md`](build-analitica-como-servicio/README.md) covers the brief, and the folder also holds
[assumptions](build-analitica-como-servicio/assumptions.md) and the
[test plan](build-analitica-como-servicio/test-plan.md).

| Prototype | Idea |
|-----------|------|
| [1 · Solo datos](https://ivyleavedtoadflax.github.io/DR-prototypes/build-analitica-como-servicio/prototype-1-solo-datos/index.html) | Dashboard only, no recommendations |
| [2 · Datos y recomendaciones](https://ivyleavedtoadflax.github.io/DR-prototypes/build-analitica-como-servicio/prototype-2-datos-y-recomendaciones/index.html) | Recommendation cards beside the data, plus a next-steps tab |
| [3 · Datos, luego recomendaciones](https://ivyleavedtoadflax.github.io/DR-prototypes/build-analitica-como-servicio/prototype-3-datos-luego-recomendaciones/index.html) | **Primary test.** Decide from the data, then see recommendations and re-rank |

### Ahorro como incentivo
Experimento 2: will institutions reuse gob.do's shared capabilities (notificaciones, pagos, firma digital, identidad) when they can see the saving? Every figure is invented.
[`README.md`](build-ahorro-como-incentivo/README.md) covers the brief; also [assumptions](build-ahorro-como-incentivo/assumptions.md) and the [test plan](build-ahorro-como-incentivo/test-plan.md).

| Prototype | Idea |
|-----------|------|
| [1 · Elige primero, compara después](https://ivyleavedtoadflax.github.io/DR-prototypes/build-ahorro-como-incentivo/prototype-1-elige-primero-compara-despues/index.html) | **Primary test.** Choose without figures, see the saving, choose again |
| [2 · Comparación desde el inicio](https://ivyleavedtoadflax.github.io/DR-prototypes/build-ahorro-como-incentivo/prototype-2-comparacion-desde-el-inicio/index.html) | Capability and figures side by side, one choice |
| [3 · Supuestos visibles y editables](https://ivyleavedtoadflax.github.io/DR-prototypes/build-ahorro-como-incentivo/prototype-3-supuestos-visibles-y-editables/index.html) | As 2, plus editable calculation assumptions |

### Integración por perfiles
Experimento 3: two ways to put a service on gob.do, a visual configurator or an API and SDK, and how to steer each team to the right one. The API and SDK are invented.
[`README.md`](build-integracion-por-perfiles/README.md) covers the brief; also [assumptions](build-integracion-por-perfiles/assumptions.md) and the [test plan](build-integracion-por-perfiles/test-plan.md).

| Prototype | Idea |
|-----------|------|
| [1 · Selector neutral](https://ivyleavedtoadflax.github.io/DR-prototypes/build-integracion-por-perfiles/prototype-1-selector-neutral/index.html) | **Primary test.** Both paths side by side, no advice |
| [2 · Vía recomendada](https://ivyleavedtoadflax.github.io/DR-prototypes/build-integracion-por-perfiles/prototype-2-via-recomendada/index.html) | Three profile questions, then a recommended path |
| [3 · Portada por perfil](https://ivyleavedtoadflax.github.io/DR-prototypes/build-integracion-por-perfiles/prototype-3-portada-por-perfil/index.html) | One door per team profile, no comparison |

### Sandbox de servicios
Experimento 4: a test environment where staff configure an example service and see what citizens would see before publishing. Run both prototypes in every session, as a crossover.
[`README.md`](build-sandbox-servicios/README.md) covers the brief; also [assumptions](build-sandbox-servicios/assumptions.md) and the [test plan](build-sandbox-servicios/test-plan.md).

| Prototype | Idea |
|-----------|------|
| [1 · Sandbox interactivo](https://ivyleavedtoadflax.github.io/DR-prototypes/build-sandbox-servicios/prototype-1-sandbox-interactivo/index.html) | Configure, preview as a citizen, see what is pending |
| [2 · Descripción y vista estática](https://ivyleavedtoadflax.github.io/DR-prototypes/build-sandbox-servicios/prototype-2-descripcion-y-vista-estatica/index.html) | Control: the same case, read-only |

### Diagnóstico de incorporación
Experimento 5: a short self-assessment that returns a personalised onboarding roadmap. Steps and support levels are illustrative, pending OGTIC confirmation.
[`README.md`](build-diagnostico-incorporacion/README.md) covers the brief; also [assumptions](build-diagnostico-incorporacion/assumptions.md) and the [test plan](build-diagnostico-incorporacion/test-plan.md).

| Prototype | Idea |
|-----------|------|
| [1 · Autodiagnóstico y hoja de ruta](https://ivyleavedtoadflax.github.io/DR-prototypes/build-diagnostico-incorporacion/prototype-1-autodiagnostico-hoja-de-ruta/index.html) | **Primary test.** Guide, self-assessment, roadmap, plan again |
| [2 · Guía general](https://ivyleavedtoadflax.github.io/DR-prototypes/build-diagnostico-incorporacion/prototype-2-guia-general/index.html) | Control: one general guide, no diagnosis |
| [3 · Diagnóstico asistido](https://ivyleavedtoadflax.github.io/DR-prototypes/build-diagnostico-incorporacion/prototype-3-diagnostico-asistido/index.html) | As 1, with inline help for teams that answer “no lo sé” |

Every prototype carries an inline "alfa" banner and an assumptions panel — they
are prototypes for testing, not real services.

## Reviewing changes

Open a pull request and a bot comments a link to a live preview of that branch
at `…github.io/DR-prototypes/pr-preview/pr-N/`. Click it to see the prototypes
rendered before merging; it updates on every push and is deleted when the PR
closes. Merging to `main` republishes the live site.
