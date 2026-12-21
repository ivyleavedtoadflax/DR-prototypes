---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Experimento 5 – Diagnóstico de capacidades y recorrido personalizado de incorporación (alpha prototypes)

Output of `/DRstack:build`. Supports **Standard 1** (meet user needs), **Standard 4** (plain language), **Standard 7** (reuse shared platforms), **Standard 13** (measurable). Everything here is throwaway: the content is invented, the sign-in is simulated, and nothing is saved or sent.

## The brief in one paragraph

Institutions have different onboarding needs and struggle to work out what they must have ready and how to move forward (E5, Reto B, Objectives 2 and 4). The idea is a short self-assessment (service type, digitalisation, existing systems, technical and operational staff, validations and prerequisites, digital capabilities, with a "no lo sé" option) that returns a personalised roadmap: next steps, resources, and support options. The decision this informs: is a personalised onboarding model worth it, which characteristics should determine the support, which part is self-service, and when should OGTIC step in? Users are institutional staff who onboard or digitalise services, not citizens.

The roadmap steps, the support levels and the scoring rule are **illustrative and pending OGTIC confirmation**. Nothing in them is an OGTIC offer. Any legal prerequisite is shown only as "por confirmar con el MAP", never as mandatory.

## The three prototypes

| # | Folder | Hypothesis | What differs |
|---|---|---|---|
| 1 | `prototype-1-autodiagnostico-hoja-de-ruta/` | A short self-assessment and a tailored roadmap help staff identify requirements, next steps and support better than a general guide. | Guide first, plan recorded, 7-question self-assessment, roadmap, then the same plan questions again, and "what would you do differently?". |
| 2 | `prototype-2-guia-general/` | **Control.** One general guide is enough. If it works as well, personalisation is questioned. | Same start and same guide. No diagnosis, no roadmap. Goes straight to the plan questions with the guide in view. |
| 3 | `prototype-3-diagnostico-asistido/` | Inline explanations and a simpler help question after "No lo sé" let teams that lack the knowledge finish the diagnosis and still get a useful roadmap. | Same as V1, plus a "¿Qué significa esto?" note on each question, and a help question when the answer is "No lo sé". |

**Recommendation.** Use V1 as the primary test. It is within-subject: each person records how they would start today, plans from the general guide, then plans again from the roadmap. The guide step inside V1 and V3 is already the control for personalisation. Assign V3 by recruitment profile (teams with no technical staff or with an interrupted attempt), decided before the session and not after seeing answers. Run V2 only if recruitment gives spare participants. With 4–6 people no variant comparison is more than examples. See `test-plan.md`.

## Journey

Start (what this is, what it is not) → simulated sign-in (clearly fake) → which real service → experience with gob.do → **how would you start today** (decision recorded before anything is shown) → general guide (all variants) →

- V1 and V3: plan with the guide (first step, who, when and to whom for help) → self-assessment intro → 7 questions (tipo, cómo se hace hoy, sistemas, personas, datos de otras instituciones, documento de respaldo, capacidades), each with "No lo sé" → roadmap → first step and who → what the team can do already → what is missing → where they would ask for help → what would they do differently → how clear it felt (1–5, why).
- V2: first step and who, with the guide in view → what the team can do already → what is missing → where they would ask for help → how clear it felt.

Then Compruebe sus respuestas → Confirmación (fake reference). "Volver" on every page except the start.

V3 adds a collapsed "¿Qué significa esto?" under each question, and after "No lo sé" a help page with a simpler question. The help answer is shown in the roadmap as context. It never overwrites "No lo sé".

## Roadmap rules (all invented)

The roadmap is built in the page script from the answers: a first step (assign time if nobody has any, otherwise describe the service), steps by system situation, a step per data dependency (JCE via GobID, DGII, INTRANT, pasarela de pagos del Estado), a step for the supporting document marked "por confirmar con el MAP", a list of what is still to find out ("No lo sé"), and a list of capabilities the team did not tick. A points rule suggests one of three support levels (por su cuenta, orientación de un especialista, acompañamiento cercano). The thresholds are an unsourced placeholder. The page shows why it suggested a level. No timings, costs or effort figures appear, because none exist.

## Design rules applied

- Record the decision before showing the intervention: the "hoy" page and the interview come before the guide, and V1 and V3 record the guide plan before the diagnosis.
- Behaviour over opinion: the page answers and the facilitator sheet record what people did. The 1–5 clarity score is labelled declared preference.
- No invented capabilities, requirements, legal obligations or baselines. Everything not confirmed is marked `ESTIMACIÓN ILUSTRATIVA`, `CONTENIDO ILUSTRATIVO` or `DATOS FICTICIOS`.
- Chrome, tokens and `gobdo-` classes follow Experimento 1. The roadmap card list and the exclusive "No lo sé" checkbox are new and flagged as candidate patterns.
- Validation on submit with error summary and inline error, `aria-invalid`, `aria-describedby`, "Error:" in the page title, `novalidate` on every form.
- Cyber hygiene: no real data, no persistence, no network calls beyond the Poppins font. Participants are told not to type personal data. The free-text fields can still hold real service names, so notes go by participant code.

## How to run

Open any `index.html` in a browser. Each file is self-contained apart from the Poppins link. The page content is built in JavaScript, so the prototypes need scripts enabled. The "Show assumptions" button in the charcoal banner opens the team-facing panel, which also shows a live count of "No lo sé" answers and, in V3, explanations opened. **Keep it closed during sessions.**

## Files

- `README.md` – this file
- `assumptions.md` – assumptions by tag, the intentional probe, cyber and policy flags
- `test-plan.md` – recruitment, session script, agreed scoring, facilitator sheet for the OGTIC specialist comparison
- `prototype-1-autodiagnostico-hoja-de-ruta/index.html`
- `prototype-2-guia-general/index.html`
- `prototype-3-diagnostico-asistido/index.html`

## What is untested

- **No browser was available to this build, so none of the three files has been opened, clicked through or checked for console errors.** I read the code through but did not run it. Expect at least small bugs. Before any session: click through all three, including the validation errors, "Cambiar" links from the check page, and in V3 the "No lo sé" help route and back navigation.
- Not tested on a real phone, on 3G, with keyboard only, or with a screen reader. The tab-less layout is simple, but focus handling after page changes is unverified.
- Page weight has not been measured. Each file is plain HTML, CSS and script with no libraries, plus the Poppins font. Check against the 100 KB first-paint aim.
- The roadmap rules have not been compared with any OGTIC specialist. They are my invention.
- Spanish copy has not been read by a native reviewer or a content designer.
- The session length (30–45 minutes) is an estimate. 24 pages in V1 and V3 may overrun. Pilot it.
- Answers live in memory. A refresh restarts the session, which is intended.

## Provenance note

The folder already held a `prototype-2-guia-general/index.html` from an earlier attempt. I replaced it so that all three variants share one engine and one set of questions. Nothing else was reused from it.
