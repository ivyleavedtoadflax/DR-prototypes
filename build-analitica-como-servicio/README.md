---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Experimento 1 – Analítica como servicio y recomendaciones de mejora (alpha prototypes)

Output of `/DRstack:build`. Supports **Standard 1** (meet user needs), **Standard 4** (plain language), **Standard 7** (reuse shared platforms), **Standard 13** (measurable). Everything here is throwaway: the data is invented, the sign-in is simulated, and nothing is saved or sent.

## The brief in one paragraph

Institutions struggle to turn data about citizens' experience into decisions to improve a service (S2 in the context document, Reto A). gob.do could offer analytics, and maybe recommendations on top. The decision this informs: is it worth offering institutional analytics from gob.do, which data is useful, and when are recommendations worth adding? The users are institutional staff (responsables de servicios, calidad, planificación, transformación digital), not citizens.

The prototypes use a simulated INTRANT service, "Renovación de licencia de conducir", with five planted findings. See `assumptions.md` for the table of seeded data.

## The three prototypes

| # | Folder | Hypothesis | What differs |
|---|---|---|---|
| 1 | `prototype-1-solo-datos/` | Data alone is enough for staff to find problems and justify a priority. | No recommendations anywhere. Ends on "what information do you lack?". |
| 2 | `prototype-2-datos-y-recomendaciones/` | Recommendations next to the data help staff justify a priority, at the risk of anchoring. | Recommendation cards beside each section (side by side from 900 px, stacked on phones) plus a "Recomendaciones y siguientes pasos" tab. |
| 3 | `prototype-3-datos-luego-recomendaciones/` | Staff can find and prioritise from data; recommendations then change, or better justify, the decision. | Same dashboard as V1. Decision recorded, then recommendations on a separate page, then re-rank and say what changed and why. Check page shows before vs after. |

**Recommendation: use V3 as the primary test.** With 4–6 participants a V1 vs V2 comparison puts 2–3 people in each arm, which cannot support a conclusion (service-designer review). V3 is within-subject: each person is their own comparison. Run V1 and V2 only as an optional contrast. The test plan covers confounds (order and anchoring cannot be counterbalanced inside V3; social desirability; fake data credibility).

One tension with the context document: it asks for recommendations as a separate second view. V3 and V2's extra tab do that. V2's side-by-side panels are the integrated alternative you asked for, so treat V2 as a deliberate departure.

## Journey (all variants)

Start (value proposition for institutions) → simulated sign-in → how the institution offers services today → own analytics yes/no → how they learn about problems → how often they review data → how they decide what to fix → **dashboard** → which problems they see → what they would improve first and why → one week: what they would investigate and who they would involve → what data they would verify before acting → can the institución act, and how fast → likelihood of weekly use (1–5, why, what they'd stop doing) → information they lack today → Compruebe sus respuestas → Confirmación (fake reference).

V2 adds "which recommendations do you agree with" after the verify question. V3 inserts the reveal page, agreement, re-ranking and "what changed and why" after the one-week question, and asks the verify question after the reveal.

Dashboard sections: Volumen de solicitudes (monthly SVG bars, provinces sortable), Puntos de abandono, Consultas frecuentes a Taína, Incidencias reportadas, and in V2 Recomendaciones y siguientes pasos. Charts are inline SVG or CSS bars. Each has a text alternative and a "ver en tabla" fallback.

## Design rules applied

- Never attribute a cause to drop-off without evidence. The panel says "where, not why", and recommendations carry a "Hipótesis por comprobar" line.
- Each recommendation shows the data it comes from, the rule, the date and "revisada por: [persona del equipo gob.do, ficticio]".
- Every mock number carries a DATOS FICTICIOS marker.
- Chrome, tokens and `gobdo-` classes follow the canonical prototype (`build-renew-drivers-licence/prototype-1-primero-celular`). New patterns (tabs, bar list, recommendation card) are built from tokens and flagged as candidate tokens.
- Validation on submit with error summary plus inline error, `aria-invalid`, `aria-describedby`, page title prefixed "Error:", `novalidate` on every form.

## How to run

Open any `index.html` in a browser. Each file is self-contained apart from the Poppins link. The "Show assumptions" button in the charcoal banner opens the team-facing panel. **Keep it closed during sessions**: in V2 and V3 it names the weak recommendation.

## Files

- `README.md` – this file
- `assumptions.md` – consolidated assumptions, cyber flags, the intentional probe, seeded data
- `test-plan.md` – recruitment, timings, interview questions, metrics, facilitator notes
- `prototype-1-solo-datos/index.html`
- `prototype-2-datos-y-recomendaciones/index.html`
- `prototype-3-datos-luego-recomendaciones/index.html`

## Known gaps

- **Not yet opened in a browser.** This build had no way to run a browser. Before any session: click through all three, check the console, test on a real phone throttled to 3G, keyboard only, and with a screen reader.
- Page weight has not been measured. The files are plain HTML with no libraries, but check against the 100 KB first-paint aim.
- The state is in memory only. A refresh restarts the session, which is intended for a prototype.
- Ten of the 32 demarcaciones appear in the province view, enough for the planted findings.
- No real sign-in, no real data, no export, no date filter.
