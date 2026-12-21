---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Experimento 3 – Herramientas de integración adaptadas a diferentes capacidades (alpha prototypes)

Output of `/DRstack:build`. Supports **Standard 1** (meet user needs), **Standard 4** (plain language), **Standard 7** (open, interoperable platforms – check what exists before building), **Standard 13** (measurable). Everything here is throwaway: the service, the API, the SDK, the keys and the sign-in are invented, and nothing is saved or sent.

## The brief in one paragraph

Institutions need different ways to put a service on gob.do depending on their technical, operational and human capacity, and on the service itself (S3, S5 and part of S1 in the context document, Reto B). Two ways are proposed: (a) a visual configuration screen for teams with little or no development capacity; (b) integration through an API, an SDK and technical documentation for teams with their own systems. The decision this informs: should OGTIC offer several ways in, which tools would it have to build and maintain for each, and how should institutions be sorted towards one or the other. The users are institution staff (people who run services with no developers, technical teams with their own platforms, and providers if we can reach them), not citizens.

## What this prototype can and cannot tell us

**It is a low-fidelity prototype. It tests comprehension, choice and first steps only.** It cannot show that either path is technically feasible. The API, the field names, the SDK snippet and the "configurator" are invented to be readable, not to be built. Real feasibility needs a later test with developers against something that exists. The same goes for the context document's rule: no capability, requirement, legal obligation or baseline here is real unless it says it is.

## The three prototypes

The variable is **how a participant is steered towards a path**. The two paths and their three first steps are identical in all three, so any difference comes from the entry, not the content.

| # | Folder | Hypothesis | What differs |
|---|---|---|---|
| 1 | `prototype-1-selector-neutral/` | Seeing both paths side by side, with a plain comparison, lets staff pick the one that fits their capacity. | Comparison page with two cards, then a radio choice (including "todavía no puedo elegir una"). No advice. |
| 2 | `prototype-2-via-recomendada/` | Three questions are enough to point to a path, and a recommendation helps staff start, at the risk of anchoring or of a wrong rule. | The three profile questions feed a simple rule. A recommendation page, with both paths shown below it, then the same radio choice. |
| 3 | `prototype-3-portada-por-perfil/` | Staff recognise themselves in a profile and enter by the matching door, without comparing. | Two separate entry cards ("Mi equipo gestiona el servicio y no programa" / "Mi equipo tiene sistemas propios y desarrollo") plus "Ninguna de las dos". No comparison page. |

**Recommendation: run V1 as the primary test.** With 4–6 participants a three-way comparison puts one or two people in each arm, which supports no conclusion. V1 shows both paths in full, so it gives the cleanest read of choice, reasons and match with declared capacity. Run V2 and V3 only as a contrast, report them as examples, and do not compare counts between variants. The test plan says how.

Where the brief and the build differ:

- V3 is placed **after** the profile questions, so we can record the participant's own plan before any door is shown. A real entry page would come first. That limits how far V3 tells us about a real entry page. It is flagged in the assumptions panel.
- The brief says to let participants switch path. Every step page has "Probar la otra vía" (V3: "otra puerta"), which asks why, logs it and takes them to the other path's first step.
- The brief asks for a "solicitar ayuda" control that logs requests, client-side and fake. It is in the strip under the banners on every page after the start. It opens a short dialog (type of help, optional text), logs the request with page and path, and sends nothing.

## Journey (all variants)

Start → fake sign-in → three profile pages (how requests are managed today; who could do the work; type of service) → **"how would you start?" in their own words** and **"do you expect to need help from OGTIC?"** (both recorded before any path is shown) → **variant entry** (V1 comparison then choice; V2 recommendation then choice; V3 two doors) → why that path → three first steps of the chosen path → "could you carry on alone?" → "what would you need to carry on?" → Compruebe sus respuestas → Confirmación (fake reference, and a session log for the team).

The path steps:

- **Visual (configuración visual):** basic data of the ficha (name, who can ask for it) → requirements and steps (and whether another institution's document is needed) → what they think they would need before publishing.
- **Technical (integración con su sistema):** read simulated API documentation and say which data they would send (two options are deliberate distractors that are personal data) → read a simulated SDK snippet and say whether their team could adapt it → say which of an illustrative list of prerequisites they have today.

A participant who cannot choose goes to a short "what would you need to choose?" page. That is a result, not a failure.

## The team log

Every page view, choice, path switch, validation error and help request is logged in memory, with seconds since "Comenzar". It is shown on the confirmation page under "Registro de la sesión (para el equipo)". It is lost on refresh. It does not record what the facilitator offered unprompted: the facilitator must note that by hand, because the context document asks us to keep help requested apart from help offered.

## Design rules applied

- Decision recorded before the intervention is shown, as plain text, with no mention of either path.
- Behaviour over opinion: choice, switches, answers on the first steps and help requests are logged separately from the declared answers.
- Never state what OGTIC offers. The comparison and the doors carry a "DATOS FICTICIOS … todavía no existen" callout. Time or cost figures are not shown at all: we have no baseline and will not invent one.
- Every invented item (API address, key, SDK package, reference number, institution, service) is marked `DATOS FICTICIOS`, `FICTICIO` or `EJEMPLO-NO-REAL`. The V2 rule is marked `ESTIMACIÓN ILUSTRATIVA`.
- Chrome, tokens and `gobdo-` classes follow the Experimento 1 prototypes. New patterns (via card, door, mock frame, code block, help dialog) are built from tokens and flagged as candidate tokens. Code blocks use the system monospace font, which is a second family; flagged.
- Validation on submit with error summary plus inline error, `aria-invalid`, `aria-describedby`, page title prefixed "Error:", `novalidate` on every form. Volver on every page except Start. One thing per page, with two tightly related fields on the two visual-path pages that mimic a form.
- Plain Spanish, usted, sentences kept short. Technical terms (API, SDK) get a one-line gloss.

## How to run

Open any `index.html` in a browser. Each file is self-contained apart from the Poppins link. The "Show assumptions" button in the charcoal banner opens the team-facing panel. **Keep it closed during sessions**: in V2 it names the deliberately weak rule.

To alternate the order of the two paths between sessions, add `?orden=tv` to the address (for example `index.html?orden=tv`). It puts the technical path first in V1's comparison, V2's cards and radio list, and V3's doors. Write down which order each participant got.

## Files

- `README.md` – this file
- `assumptions.md` – consolidated assumptions, intentional probes, cyber hygiene, traceability
- `test-plan.md` – recruitment, timings, interview questions, what to count, facilitator notes
- `prototype-1-selector-neutral/index.html`
- `prototype-2-via-recomendada/index.html`
- `prototype-3-portada-por-perfil/index.html`

## Known gaps and what is untested

- **Not opened in a browser.** This build could not run one. The code has been written and read through, not executed. Before any session: click through all three in a current browser, check the console, try both paths and the switch, trigger every validation error, open and cancel the help dialog, and test on a real phone throttled to 3G, keyboard only, and with a screen reader. Expect small bugs.
- The help control uses the native `<dialog>` element. It is untested on older Android browsers. The code falls back to showing it open without a backdrop.
- Page weight has not been measured. The files are plain HTML with no libraries; check against the 100 KB first-paint aim.
- State is in memory only. A refresh restarts the session, which is intended.
- The comparison, the doors, the recommendation rule and the "requirements" lists are written by us. They are not agreed with OGTIC. What OGTIC could build and maintain for each path is unconfirmed.
- The real route for an institution with its own system may already exist (the Plataforma de Interoperabilidad, X-Road, or the State Open Catalogue of APIs). The prototype does not say, and it should be checked before any build.
- No developer test: whether the API and SDK ideas are workable is not touched here.
