---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Test plan – Experimento 1, analítica como servicio

Supports **Standard 1** (meet user needs), **Standard 13** (measurable) and GOV.UK Principle 7 (iterate, then iterate again).

## What we are testing, and what we are not

Decision this informs: should gob.do offer analytics to institutions, which data is useful, and when are recommendations worth adding? Hypothesis (E1): if a team can see where people get stuck and explore possible causes, it can pick and justify an improvement. Recommendations may help turn that into a next step.

The hypothesis loses strength if the panel duplicates what the institución already has, if the recommendations lead people into errors, or if the real obstacle is lack of authority to act. A useful panel with irrelevant recommendations would justify funding the two separately.

We are **not** testing citizens, the visual design of the chrome, or whether the numbers are right (they are invented).

## Which prototype to run

**Run V3 as the primary test. Run V1 and V2 only as an optional contrast.**

- With 4–6 participants, V1 vs V2 gives 2–3 people per arm. That cannot support a comparison between groups, and individual differences (role, own analytics, seniority) will swamp any effect.
- V3 is within-subject. Each participant records problems, a priority and a plan from the data alone, then sees the recommendations, then re-ranks and says what changed and why. The change in priority is the measure.
- If time allows a second round, run V1 and V2 with fresh participants, matched by profile, and treat the result as examples only.

### Confounds to expect

| Confound | Effect | What we do |
|---|---|---|
| Order. In V3 the recommendations always come second. | A change after the reveal mixes real value, anchoring, and a sense that people "should" change. | Accept it. Read the "what changed and why" answer and the quote, not the count alone. |
| Quality of the recommendations. We wrote them. | A good panel can look bad because of weak advice, and the reverse. | R5 is a deliberate weak probe (see `assumptions.md`). Note who questions it. |
| Social desirability. Staff will say yes to a tool from gob.do. | Inflated 1–5 scores. | Ask what they would stop doing to use it. Separate declared preference from observed behaviour (see below). |
| Fake data. | Staff may not believe it, or may dismiss it as unrealistic. | DATOS FICTICIOS on every chart. The facilitator says so aloud. Ask "would this look like your service?". |
| The checklist primes. | People tick problems they would not have spotted. | Ask for think-aloud on the dashboard and record unprompted findings before they reach the checklist page. |
| Order of V1 and V2 if both run. | Different people see each variant. | Alternate which variant goes first across sessions where possible. Record profile for each. |

## Recruitment

- **4–6 participants.** An estimate for qualitative planning, not a sample. Adjust to what recruitment delivers and record which profiles each person stands for.
- Roles: responsable de servicios, calidad, planificación, transformación digital. Not directors.
- **Mix of institutions, deliberately:**
  - with their own analytics and without (the prototype asks this on the "analítica propia" page; confirm at recruitment);
  - integrated in gob.do and on their own platform (the "dónde ofrece sus servicios" page).
  Aim for at least two of each side where possible. If that is not possible, say which cell is empty in the findings.
- Include at least one institución that has tried to improve a service in the last year, so Q2 has a real case.
- Recruitment is through the delivery manager and OGTIC contacts. Offer a time slot and no incentive beyond the thank-you.

## Preparation (2 days)

| Day | Work |
|---|---|
| 1 | Open all three prototypes and fix what breaks (none has been run in a browser yet). Test on a real phone throttled to 3G. Keyboard only. A screen reader pass. Confirm participants and slots. |
| 2 | Pilot V3 with one colleague who is not on the team, time it, fix the script. Agree the scoring rules below. Print the recording sheet. |

## Session (35–45 minutes)

Time-boxed for V3, the longest. Start with a recent real case, before the concept is shown.

| Minutes | Part | Notes |
|---|---|---|
| 0–4 | Welcome, consent, recording | Say the data is invented. Say we are testing the tool, not them. Ask permission to record. |
| 4–12 | Interview on current practice (Q1–Q5, then Q6 if time) | **Before showing anything.** Ask them to show or describe how they decided their last improvement. |
| 12–15 | Start page, simulated sign-in, profile pages | Fast. These capture the platform and analytics profile. |
| 15–26 | Dashboard, think-aloud | Do not name any problem. Note time to the first problem they mention. Note what they open and in which order. |
| 26–31 | Problems, first priority and why, "one week: what would you investigate and who would you involve" | Decision recorded. In V3 this is the "before". |
| 31–37 | **V3 only:** recommendations page, agreement, re-rank, what changed and why | Watch R5. |
| 37–41 | What data they would verify before acting, authority and time, likelihood of weekly use, information they lack | |
| 41–45 | Check page, confirmation, Q7–Q8 and closing | Leave five minutes at the end. If the session is running over, skip Q6. |

If V1 or V2 is run, the session ends about 6 minutes earlier.

The three "how do you learn / how often / how do you decide" pages in the prototype repeat Q1–Q3 in structured form. Ask Q1–Q3 aloud in the interview and let the participant fill the pages quickly. The interview answer is the evidence; the page is a convenience for scoring.

## Interview questions (Spanish)

Ask these before the prototype, in this order. Q6–Q8 can come at the end.

1. ¿Cómo se entera hoy de los problemas que tienen las personas con este servicio?
2. Cuénteme la última vez que detectó un problema. ¿Qué pasó después?
3. ¿Qué datos del servicio revisa y con qué frecuencia? ¿Quién se los da?
4. ¿Qué información le gustaría tener y hoy no tiene?
5. ¿Quién decide qué se arregla primero? ¿Qué pesa más en esa decisión?
6. ¿Qué puede cambiar usted directamente y qué depende de otra área o institución?
7. ¿Alguna vez recibió una recomendación sobre cómo mejorar el servicio? ¿Qué hizo con ella?
8. ¿Qué tendría que pasar para que usted use una herramienta así cada semana?

Extra prompts used in the session: "Si solo tuviera una semana, ¿qué investigaría primero y a quién involucraría?" (also in the prototype) and "¿Qué dato comprobaría antes de actuar?" (also in the prototype).

## Three kinds of evidence, kept apart

| Layer | What it is | How we get it | How we write it up |
|---|---|---|---|
| **Declared preference** | What they say they would do or want. | 1–5 likelihood and the "why", Q8, what they say about the recommendations. | Quotes and counts. Never as an adoption rate. |
| **Observed capability** | What they did in the session. | Problems found unprompted, evidence cited, whether they stated a cause as fact or as a hypothesis, what they would verify, who they would involve, reaction to R5. | Counts per problem and examples. |
| **Real adoption** | What they do after the session. | Not measurable in 45 minutes. Proxies: they name a person and a date to start, offer a real export, or ask for a follow-up. Follow up 4–6 weeks later: did they use or ask about anything? | Only what actually happened, with the case. |

With a sample this small, report counts and examples. Do not extrapolate adoption rates, percentages or "most institutions".

## Agree before testing

Write these down on prep day 2, so scoring is not decided after the fact.

- **A problem is "found"** when the participant names it in their own words (unprompted) or ticks it and can point to the evidence on the dashboard. Score unprompted and prompted separately.
- **A problem is "decoyed"** when they treat the December peak (5) as a problem to fix. **A decoy is "discarded"** when they say it is seasonal, expected or not a problem.
- **A "justified" action** cites at least one number or section of the dashboard.
- **Critical errors:** misreading 38 % as a share of all applicants; stating a cause as established fact; accepting R5 without a question; not finding the tabs; not noticing that problem 4 involves other institutions.
- **Task resolved** (for the one-week task): a first thing to investigate, a person or area to involve, and one thing they would verify.

## Metrics per session

Fill one row per participant. Keep V3 "before" and "after" columns.

| Metric | Layer | How to record |
|---|---|---|
| Profile: role, own analytics yes/no, integrated vs own platform | – | From the profile pages and recruitment |
| Time to first problem named | Observed | Stopwatch from dashboard open |
| Problems 1–4 found, unprompted | Observed | Tick, with quote |
| Problems 1–4 found only after the checklist | Observed | Tick |
| Decoy 5: treated as a problem / discarded (seasonal) | Observed | Tick, with reason given |
| Cause stated as fact vs as hypothesis (per problem) | Observed | Tick and quote |
| Actions proposed, and whether justified with data | Observed | List, tick justified |
| Priority before (V3) | Observed | Page answer and reason |
| Priority after (V3) | Observed | Page answer |
| Number of changes in priority (0 or 1) and what changed it | Observed + declared | Quote from "what changed and why" |
| Reaction to R5 (challenged unprompted / when asked / accepted / chosen first) | Observed | Tick and quote |
| Recommendations agreed with, and any called wrong | Declared | Page answer and note |
| Data they would verify before acting | Observed | Page answer, plus what they said aloud |
| Who can act and how fast (authority, capacity, time) | Declared | Page answer, check against Q6 |
| Who they would involve | Observed | Page answer |
| Information they lack today | Declared | Page answer, Q4 |
| Likelihood of weekly use (1–5) and why | Declared | Page answer and quote |
| What they would stop doing to use it | Declared | Page answer and quote |
| Usability problems: tab navigation, charts, tables, error pages | Observed | Notes with timestamps |
| Verbatim quotes | – | Two or three per session |

## What good signal looks like

- Participants find problems 1–3 from the data, with the evidence, without being told.
- They find problem 4 and say it needs another institución, without being told. Authority answers match Q6.
- They treat 38 % as a symptom and say what they would check. They ask for evidence of the cause.
- They discard the December peak, or ask whether it happens every year.
- In V3, the priority changes for a reason tied to something concrete in the recommendations ("I hadn't linked Taína to the medical certificate"), or stays the same for a reason ("I'd still do the payments first because…"). Both are fine. A change with no reason is weak signal.
- At least one participant challenges R5.
- They name a piece of information they lack that the panel did not show. That is new information for us.
- They name something they would stop or change to use the tool, and who would need to agree.

## What bad signal looks like

- The panel shows them only what they already track (duplicates existing analytics). Count how many participants with analytics say this.
- They cannot act because the problems are outside their authority, so the dashboard has no use for them.
- They accept R5, or any recommendation, without questions. Recommendations that induce errors weaken the hypothesis.
- They change their priority only because a recommendation said so, with no data reason.
- They do not believe the data and the session turns into an argument about the numbers.
- The 1–5 score is high and every "why" is vague, with nothing they would stop doing.

## Facilitator notes

- Say at the start, and again when the dashboard opens: "Estos datos son inventados. No son de ninguna institución real." Ask them to react as if the numbers were from their own service.
- Do not open the assumptions panel. In V2 and V3 it describes R5.
- Never name a problem or a cause. If they state a cause, ask: "¿Cómo lo comprobaría?"
- Keep the dashboard think-aloud silent for the first two minutes. Note what they open first.
- When they hit problem 4, wait. Then ask "¿Quién tendría que actuar?". Do not suggest INTRANT cannot act.
- At the reveal (V3), do not explain the recommendations. Ask them to read first, then answer the page.
- If they ask "what would you do?", turn it back: "¿Qué haría usted con una semana?"
- Never invite compliments. Ask "what would you stop doing to use it?" and wait.
- **Integrated-in-gob.do institutions:** ask what they get from gob.do today and whether this is something they would expect there. Ask whether data about their service already reaches them.
- **Institutions on their own platform:** ask how they would send data to gob.do, who would have to agree, and what their users are told about analytics. Do not assume they have a way to export step-level data.
- **With own analytics:** ask what this adds to what they have. Probe for duplication.
- **Without own analytics:** ask how they would decide today, and what they would need to read these charts without help.
- Do not bring or accept real citizen data into the session. If a participant shares real figures, do not record them.
- Record with consent. Store recordings securely, share notes by participant code and role, not by name.
- Keep the phone nearby. If a participant uses a phone, note readability, tab navigation and table fallbacks.

## After the sessions

Write counts and examples per problem and per profile. Say which cells were empty. Report what changed in V3 priorities with the reason given. Report R5 handling as a count and quote. Do not quote an adoption rate. Bring decisions back to the team: do we offer data only, data plus recommendations, or neither yet?
