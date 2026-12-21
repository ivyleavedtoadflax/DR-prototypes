---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Experimento 4 – Sandbox para explorar y probar servicios (alpha prototypes)

Output of `/DRstack:build`. Supports **Standard 1** (meet user needs), **Standard 3** (everyone can use it), **Standard 4** (plain language), **Standard 7** (reuse shared platforms), **Standard 13** (measurable). Everything here is throwaway: the service and institution are invented, the sign-in is simulated, and nothing is saved, published or sent.

## The brief in one paragraph

Objectives 2 and 3 (Reto B, S3–S5 in the context document). Assumption: institutions will understand and prepare the onboarding of their services better if they can try gob.do's tools and see the result before publishing. Idea: a test environment where staff configure a service with example information and see how citizens would see it. The decision this informs: is a sandbox part of the value proposition, which profiles benefit, at what point in the process, and does it reduce OGTIC's initial hand-holding? The users are institutional staff (service owners, operations, innovation, technical profiles), not citizens. Non-technical profiles are included on purpose, because the research lead worried that a sandbox would mostly attract technical people.

The prototypes use an invented service in an invented institution. Case A: "Autorización para feria comunitaria (ejemplo)". Case B: "Registro de club deportivo de barrio (ejemplo)". Each has two requisitos, one notification and one seeded inconsistency. See `assumptions.md`.

## The two prototypes

| # | Folder | What it is | Role in the test |
|---|---|---|---|
| 1 | `prototype-1-sandbox-interactivo/` | Three tabs: Configurar (editable fields), Ver como ciudadanía (live preview), Pendientes (empty fields and «No lo sé»). Reset button. Changes are counted. | Intervention |
| 2 | `prototype-2-descripcion-y-vista-estatica/` | The same case content as a read-only description and a fixed preview. Nothing can be edited. Same pending result as P1's starting state. | Control. Isolates the effect of interactivity. |

Two variants, not three: the brief asks for the interactive sandbox and a control, and a third arm would leave 1–2 people per cell. Both files use the same renderer, copy and cases, so the only real difference is that P1 can be changed.

## Recommendation on how to run it

Run **both** in every session, as a crossover: each person sees one case in P2 and the other case in P1. Alternate order and case across sessions (table in `test-plan.md`). With 4–6 people, each cell has one or two. Read the results as examples per profile, not as a comparison between groups.

This matches the context document: static description first, then configure and preview is the natural order (P2 then P1). Half the sessions reverse it so order can be read separately. Learning from the first condition carries over whatever we do; the test plan says how to read it.

## Journey (both variants)

Start (what gob.do is; says the sandbox does not exist yet and nothing is published) → simulated institutional sign-in, marked fake → profile (role, prior experience, own system) → how they imagine their service → clarity before (1–5) → what they would do first (the decision is recorded **before** anything is shown) → example service intro → **P1:** sandbox with three tabs / **P2:** description, then fixed preview → what is missing or does not fit (free text, no checklist) → what they changed (P1) or would change (P2) and why → what they would need from other areas → what they would do to reach publication → could they do it alone (declared) → clarity after (1–5) → when would it help and who would use it → Compruebe sus respuestas → Confirmación (fake reference).

"Volver" on every page except Start. One thing per page, except the profile page (three tightly related selects) and the sandbox itself. Validation on submit: error summary plus inline error, `aria-invalid`, `aria-describedby`, page title prefixed "Error:", `novalidate` on every form.

## Honesty markers on screen

- Status banner on every page: "Nada se publica ni se conecta con sistemas reales. Todos los datos son ficticios."
- A dashed flag on the example pages: "ENTORNO DE PRUEBAS · NADA SE PUBLICA · NO ESTÁ CONECTADO A SISTEMAS REALES" (P2 says "EJEMPLO").
- DATOS FICTICIOS on mock data. ESTIMACIÓN ILUSTRATIVA on every plazo.
- The start page says the sandbox does not exist yet. The shared component names are marked "por confirmar".
- The pending list says an empty list does not mean the service is fine.

## Team-only options (URL hash)

- `#caso-b` loads case B. Default is case A.
- `#segunda` skips the sign-in, profile and "before" pages, for the second condition in the same session. Combine as `#caso-b-segunda`. Merge the two files' answers by hand: each file keeps its answers in memory only.

## How to run

Open any `index.html` in a browser. Each file is self-contained apart from the Poppins link. The "Show assumptions" button opens the team-facing panel. **Keep it closed during sessions**: it names the seeded inconsistency.

## Files

- `README.md` – this file
- `assumptions.md` – consolidated assumptions, seeded cases, cyber hygiene
- `test-plan.md` – design, recruitment, timings, scoring rules, metrics, facilitator notes
- `prototype-1-sandbox-interactivo/index.html`
- `prototype-2-descripcion-y-vista-estatica/index.html`

## What is untested and what is missing

- **Not opened in a browser.** This build had no way to run one, or any script. The JavaScript has been read through but never executed. Before any session: click through both files in both cases, check the console, test on a real phone throttled to 3G, keyboard only, and with a screen reader. Expect small bugs.
- Page weight not measured. Plain HTML, no libraries, but check against the 100 KB first-paint aim.
- **Case equivalence is a claim, not a finding.** Cases A and B have the same structure but different inconsistency types (plazo vs number of requisitos), chosen so the second condition does not teach people where to look. Whether they are equally hard to spot needs the pilot.
- **P1 has a "Pendientes" tab; P2 has a static box with the same result.** The tab updates live, the box does not. That is part of the interactivity being tested, but it is a confound to keep in mind.
- The pending list does not detect the seeded inconsistency, on purpose. An automatic check is a candidate variant, not tested.
- No side-by-side configure and preview on wide screens. Participants switch tab.
- State is in memory only. A refresh restarts the session.
- No cyber review has been done for this experiment. No real sign-in, no real data, no export.
- Shared components (GobID cédula lookup, document upload) are illustrative. We do not know what OGTIC could offer in a sandbox. Nothing in the prototype claims a capability, legal obligation or baseline.
- The tabs, config form, preview frame and sandbox flag are not in the house style. They are built from tokens and flagged as candidate tokens.
