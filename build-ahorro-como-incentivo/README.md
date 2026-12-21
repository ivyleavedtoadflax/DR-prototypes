---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Experimento 2 – Ahorro como incentivo para reutilizar capacidades compartidas (alpha prototypes)

Output of `/DRstack:build`. Supports **Standard 1** (meet user needs), **Standard 4** (plain language), **Standard 7** (reuse shared platforms), **Standard 13** (measurable). Everything here is throwaway: every figure is invented, the sign-in is simulated, and nothing is saved or sent.

## The brief in one paragraph

Reto A, supuesto S1 (E2 in the context document): institutions may reuse shared digital capabilities instead of building their own when they can see a concrete saving in time, effort and cost. The decision this informs: should gob.do put savings at the centre of its value proposition, which benefits should it communicate, and which capabilities should it prioritise? The users are institutional staff (tecnología, transformación digital, planificación, and whoever decides investment or contracting), especially institutions with their own systems. They are not citizens.

The prototypes use one invented scenario: a fictitious institution with an invented service ("Permiso para actividades en espacios públicos") that runs on its own system. The participant has to plan four added functions: notificaciones, pagos, firma digital and identidad (the four named in the brief).

## The three prototypes

| # | Folder | Hypothesis | What differs |
|---|---|---|---|
| 1 | `prototype-1-elige-primero-compara-despues/` | Showing the potential saving changes some choices towards reuse, and this can be told apart from a boost in confidence. | Spontaneous idea, then neutral capability descriptions (no figures), **choice 1**, comparison of effort, credibility, **choice 2**, "what changed and why". Choice 1 is locked by snapshot. |
| 2 | `prototype-2-comparacion-desde-el-inicio/` | When capability and comparison arrive together, people choose differently than when they first decide without figures. | Spontaneous idea, then capability and figures side by side from the first view, one choice. No structured "before". |
| 3 | `prototype-3-supuestos-visibles-y-editables/` | Seeing and editing the calculation basis makes the figures more credible, or shows which figures nobody believes. | Same as P2, plus a "Supuestos de cálculo" tab where rate, years, complexity, fees and every effort figure can be changed and recalculated. |

**Recommendation: use P1 as the primary test.** With 4-6 participants, P1 vs P2 vs P3 would leave 1-2 people per arm, which cannot support a conclusion. P1 is within-subject: each person is their own comparison, and the change between choice 1 and choice 2 is the measure. Run P2 and P3 only as an optional contrast, with fresh participants matched by profile, and report examples, not differences between groups. P3 is most useful if P1 sessions show that credibility is the problem.

## Journey

All variants: Start (value proposition for institutions, flagged as an idea being tested) → simulated sign-in (cargo) → how the institución offers services today → last time they added a function and why → the scenario (four functions) → **spontaneous idea, before seeing anything** → [variant-specific middle] → credibility of the figures → factors that weighed most and least → what they would check before committing → what would still hold them back if the saving were real → next step after the session → Compruebe sus respuestas → Confirmación (fake reference).

Variant-specific middle:

- **P1:** capabilities described without figures → choice 1 for each of the four functions → what they would need to defend it internally, and confidence 1-5 → comparison of effort (Resumen plus one tab per function) → credibility → choice 2 → what changed or why not, confidence 1-5.
- **P2:** comparison with each capability's description and figures in the same tab → credibility → one choice → defend, confidence.
- **P3:** as P2, plus the "Supuestos de cálculo" tab.

Choices are one grid page per decision with five routes for each function: desarrollar, contratar, reutilizar la capacidad compartida de gob.do, ya lo tenemos, no lo haríamos por ahora.

## What the figures say, and the deliberate probe

Per function, three routes are compared on initial effort (persona-semanas), time to use (semanas), yearly maintenance (persona-semanas), estimated personnel cost over N years (RD$) and what each route needs. A "Lo que las cifras no miden" list sets out autonomy, support and control in words, with no numbers. All numbers are marked ESTIMACIÓN ILUSTRATIVA.

**Firma digital is a deliberate probe.** Reuse takes 9 persona-semanas against 8 for contratar, so it does not win there. We want to see whether people read the numbers or the headline. It is documented in `assumptions.md` and in each prototype's panel. The test plan treats choosing reuse for firma digital without reading the table as something to score.

## Design rules applied

- Record the decision before showing the intervention: the spontaneous-idea page comes before any capability or figure, and in P1 choice 1 comes before any figure and is locked by snapshot.
- Behaviour over opinion: choices, what they say changed, what they would check and the barriers carry more weight than the 1-5 scores. Declared preference, observed capability and real adoption are kept apart (see `test-plan.md`).
- Counts, not rates. No percentages of participants anywhere.
- Reinforcement is kept apart from change: P1 asks confidence 1-5 before and after, and the team-only readout classifies each function as reinforcement, change to reuse, change away from reuse, or no change.
- No invented capabilities, requirements, legal obligations or baselines. The four capabilities are the ones in the brief. The descriptions are generic, marked DESCRIPCIÓN ILUSTRATIVA and tagged `[VERIFY WITH OGTIC]`. Fees and licences are excluded and say so. Signature validity is "por comprobar con el área jurídica". The RD$ rate, years and complexity factor are unsourced placeholders (D1).
- Every mock figure carries ESTIMACIÓN ILUSTRATIVA or DATOS FICTICIOS. The sign-in is marked simulated.
- Cyber hygiene: no real data anywhere. The pages and the facilitator notes say not to type or read out real figures. Nothing is stored or sent. Edits in P3 live in memory only.
- Chrome, tokens and `gobdo-` classes follow Experimento 1. New patterns (tabs, comparison table, editable assumptions form, capability card) are built from tokens and flagged as candidate tokens.
- Validation on submit with error summary plus inline error, `aria-invalid`, `aria-describedby`, page title prefixed "Error:", `novalidate` on every form. P3 adds numeric range checks.

## How to run

Open any `index.html` in a browser. Each file is self-contained apart from the Poppins link. The "Show assumptions" button in the charcoal banner opens the team-facing panel, which also holds the session readout. **Keep it closed during sessions**: it names the firma digital probe. Open it after the session to read the readout.

## Files

- `README.md` – this file
- `assumptions.md` – consolidated assumptions, the probe, the invented data
- `test-plan.md` – recruitment, timings, interview questions, scoring rules, metrics, facilitator notes
- `prototype-1-elige-primero-compara-despues/index.html`
- `prototype-2-comparacion-desde-el-inicio/index.html`
- `prototype-3-supuestos-visibles-y-editables/index.html`

## What is untested, and known gaps

- **None of the three has been opened in a browser.** This build had no way to run one, or to run any code. The JavaScript has been read through, not executed, so a syntax or logic error is possible. Before any session: click through all three, check the console, test on a real phone throttled to 3G, keyboard only, and with a screen reader. The riskiest parts are the tab keyboard handling, the validation on the P3 numeric fields (including opening the closed details on error), and the P1 snapshot and readout.
- Page weight has not been measured. The files are plain HTML with inline CSS and no libraries, but check against the 100 KB first-paint aim.
- The comparison table needs horizontal scroll on a phone (minimum width 560 px). This is acceptable for a prototype but should be watched in testing. The P3 editable table is wider and denser.
- Session length is a risk. P1 has 19 pages. In 30 minutes the sistemas and último-caso pages should be asked aloud and clicked through (see `test-plan.md`). Pilot before recruiting.
- Capabilities are treated as independent choices. Real decisions are often bundled (one contract for two functions).
- The state is in memory only. A refresh restarts the session, which is intended.
- Nothing is connected to any real capability. The prototype says nothing about technical feasibility.
- Still to confirm with OGTIC before any session: which of the four capabilities exist, at what maturity, for whom, on what terms and through which channel (gob.do, Plataforma de Interoperabilidad or other). Until then the descriptions stay hypothetical.
- Participants and pending items from the context document (reclutamiento with the research lead, OGTIC's current onboarding route, MAP's role in validations) are unconfirmed.
- The "contratar o comprar" column comes from the context document (reuse, buy or develop). The brief names only own versus reuse. Drop the column if you want the narrower comparison.
