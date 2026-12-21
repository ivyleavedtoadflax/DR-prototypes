---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Test plan – Experimento 4, sandbox para explorar y probar servicios

Supports **Standard 1** (meet user needs), **Standard 3** (everyone can use it), **Standard 13** (measurable) and GOV.UK Principle 7 (iterate, then iterate again).

## What we are testing, and what we are not

Decision this informs: is a sandbox part of the value proposition for institutions? Which profiles benefit? At what point in the process? Does it reduce OGTIC's initial hand-holding? Would a description and a static preview be enough?

Hypothesis (E4): if staff configure a service and see it as citizens would, they will understand better what is possible and what they need. It is in our favour if they explain how their service would work, name dependencies, and decide the configuration with more autonomy. It loses strength if a static preview resolves the same need (P2 does as well as P1), if only technical profiles can use it unaided, or if the real blocker is approvals and not understanding.

We are **not** testing citizens, the chrome, or whether the example content is right (it is invented). A visual prototype does not show that a real sandbox is technically viable, or what OGTIC could offer.

## Design: crossover, both prototypes, order and case alternated

Each person sees both conditions, one case in each. Why: with 4–6 people, two between-group arms put 2–3 people in each, and individual differences (role, experience, own system) would swamp any effect. Within-person pairs let each person act as their own comparison.

| Session | First | Second |
|---|---|---|
| S1 | P2, case A | P1, case B |
| S2 | P1, case A | P2, case B |
| S3 | P2, case B | P1, case A |
| S4 | P1, case B | P2, case A |
| S5 | as S1 | |
| S6 | as S2 | |

Assign profiles so that technical and non-technical people each take both orders where possible. If recruitment does not allow it, say which cells are empty.

Files: open the first with a plain URL (add `#caso-b` for case B). Open the second with `#segunda` (and `-caso-b` as needed), for example `index.html#caso-b-segunda`. This skips sign-in, profile and the "before" pages. The answers of the two files are separate: copy them onto the recording sheet.

### Confounds to expect

| Confound | Effect | What we do |
|---|---|---|
| Learning. The second condition benefits from the first, whatever the order. | The second result looks better. | Alternate order. Compare first-condition results across people before comparing pairs. Say that carry-over remains. |
| Case difficulty. A (plazo) and B (number of requisitos) may not be equally easy. | A condition looks better because of its case. | Pilot both cases. Alternate which case goes with which condition. Report by case as well. |
| P2 first is the order in the brief. P1 first is not. | Mixed. | Both orders are run. Read them separately. |
| Social desirability. Staff say yes to a tool from gob.do. | Inflated clarity scores and "useful" answers. | Ask what they would do next. Separate declared, observed and real (below). |
| P1 has a live pending tab. P2 has a static box. | Part of any difference is the pending list, not interactivity. | Note whether the person opened the tab. Treat as part of "interactive". |
| Saying versus doing. In P2 people say what they would change. In P1 they change it. | "Changes" are not like for like. | Compare identified problems and dependencies, not change counts. Use change counts only within P1. |
| Fake content. | Staff may not believe it. | The facilitator says it is invented. Ask "would this look like your service?" |
| Facilitator help. | Hidden assistance inflates autonomy. | Record every request and every offer separately. |

## Recruitment

- **4–6 participants.** An estimate for qualitative planning, not a sample. Adjust to what recruitment delivers and record which profiles each person stands for.
- Roles: responsables de servicios, operaciones, innovación or transformación digital, contenido, and technical profiles.
- **Deliberately include non-technical profiles** (service owners, operations, content). The research lead's concern is that a sandbox attracts technical people. If we only recruit technical people we cannot answer it. At least two non-technical and two technical where possible.
- Mix: with and without a system of their own; experience of finishing an onboarding and of an interrupted attempt. Record each person's cell. If a cell is empty, say so.
- Recruitment goes through the research lead (evidence so far and reach) and the delivery manager. Confirm with OGTIC whether it can supply staff who have started onboarding. Offer a slot and no incentive.

## Preparation (2 days)

| Day | Work |
|---|---|
| 1 | Open both files in both cases and fix what breaks. None has been run in a browser. Phone throttled to 3G. Keyboard only. A screen-reader pass. Confirm participants and slots. |
| 2 | Pilot with one colleague outside the team, one condition per case. Time it. Check that case A and B take about as long to read. Agree the scoring rules below. Print the recording sheet. |

## Session (up to 45 minutes)

| Minutes | Part | Notes |
|---|---|---|
| 0–4 | Welcome, consent, recording | Say the data is invented, nothing is published and the sandbox does not exist yet. We are testing the idea, not them. |
| 4–9 | Interview about a recent case (Q1–Q4) | **Before showing anything.** Ask them to describe the last time they prepared or tried to publish a service. |
| 9–14 | Start, sign-in, profile, "how do you imagine your service", clarity before, "what would you do first" | Fast. Their words here are the "before". |
| 14–25 | Condition 1: example, think aloud, "what is missing or does not fit", "what changed / would change", dependencies, next step, could you do it alone, clarity after | Do not name any problem. Note help asked and help offered. |
| 25–36 | Condition 2, other case, with `#segunda` | Same pages. Shorter. |
| 36–41 | "When would it help, who would use it", Compruebe, confirmation, Q5–Q6 | |
| 41–45 | Close | Keep five minutes spare. |

**If time is short:** keep the first condition in full. In the second, take "dependencies" and "next step" aloud and skip the typing. Do not skip the "what is missing" question in either. If a session cannot fit two conditions, run one and note it. Do not extrapolate from half-sessions.

## Interview questions (Spanish)

Ask these before the prototype, in this order. Q5–Q6 can come at the end.

1. Cuénteme la última vez que preparó o intentó publicar un servicio en un portal. ¿Qué pasó?
2. ¿Qué le resultó más difícil de entender o de empezar?
3. ¿Con quién habló, a quién tuvo que pedirle ayuda y cuándo?
4. ¿Qué puede decidir usted directamente y qué depende de otra área o institución?
5. ¿Cómo comprueba hoy cómo verá la ciudadanía un servicio antes de publicarlo?
6. ¿Qué tendría que pasar para que usted use una herramienta así?

## Three kinds of evidence, kept apart

| Layer | What it is | How we get it | How we write it up |
|---|---|---|---|
| **Declared preference** | What they say they want or would do. | Clarity 1–5, "when would it help", "could you do it alone", Q6, comments about P1 or P2. | Quotes and counts. Never as an adoption rate. |
| **Observed capability** | What they did in the session. | Problems found unprompted, changes made, dependencies named, next step described, help asked for and offered, where they got stuck. | Counts per profile with examples. |
| **Real adoption** | What they do afterwards. | Not measurable in 45 minutes. Proxies: they name a person and a date to start, ask for access, or ask for a follow-up. Follow up 4–6 weeks later. | Only what actually happened, with the case. |

With a sample this small, report counts and examples. Do not extrapolate adoption rates, percentages or "most institutions". Do not quote a baseline: we have none.

## Agree before testing

Write these down on prep day 2, so scoring is not decided after the fact.

- **Problem found.** The participant names the seeded inconsistency (or points to the two places that disagree) in their own words, unprompted. Score unprompted and after-a-prompt separately, where "prompt" means the facilitator had to ask about the notification, the plazo or the requisitos.
- **Other errors or gaps.** Anything else they name that is true of the example. Score separately. Do not count something the pending list told them (P1).
- **Dependency named.** A person, area, institution, system or approval that the participant says they would need before publishing. Count distinct ones. Do not mark one as "correct": we do not know what a real service needs. Check with an OGTIC specialist afterwards where possible.
- **Next step described.** A first action, a person or area to involve, and when they would ask for help.
- **Task resolved (autonomy).** In P1: the participant corrects the seeded inconsistency in the tool without help. In P2: they say which text they would change and to what. Help counts as "asked" (they requested it) or "offered" (the facilitator stepped in). Only "no help" counts as unaided.
- **Critical errors.** Saying the service is ready when the inconsistency is there and has not been found; changing the wrong field and not noticing; treating the preview as published; presenting an unconfirmed requirement or legal duty as certain; not finding the way to the preview (P1).
- **Clarity change.** Report the before and after scores as numbers per person. Do not average.

## Metrics per session

One row per participant per condition. Keep before and after.

| Metric | Layer | How to record |
|---|---|---|
| Profile: role, technical or not, own system, onboarding experience | – | Profile page and recruitment |
| Clarity before (1–5) and after (1–5) | Declared | Page answers, per condition |
| How they imagine their service, and what they would do first (before) | Observed | Page answers and quote |
| Seeded inconsistency found: unprompted / after a prompt / not found | Observed | Tick, with time and quote |
| Other errors or gaps named | Observed | List |
| Dependencies named (distinct) | Observed | List, tick any that surprised the team |
| Configuration changes made (P1 only): which fields, and whether the change fixed the inconsistency | Observed | Check page list, plus screen |
| Changes they say they would make (P2) | Observed | Page answer |
| Tasks done without help (of: find the gap, correct it, describe the next step) | Observed | Tick per task |
| Help asked for, and help the facilitator had to offer | Observed | Tally, with timestamps, kept separate |
| Whether they opened the preview and the pending tab, and in what order (P1) | Observed | Notes |
| Next step described: first action, who, when to ask for help | Observed | Page answer, compare with what OGTIC would expect where possible |
| "Could you do it alone?" | Declared | Page answer. Compare with the help tally |
| When would it help (moment) and who would use it | Declared | Page answer and quote |
| Usability problems | Observed | Notes with timestamps |
| Verbatim quotes | – | Two or three per session |

## What good signal looks like

- Participants explain how their service would work in more concrete terms after the example than before.
- In P1, they find the seeded gap by looking at the preview and the notification together, unprompted, and say what they would check.
- They name dependencies we did not list: another area, an approval, a system.
- Non-technical profiles complete the tasks without help, or with help we can say in advance would be a short guide.
- They can describe a next step: who, what first, when they would ask for help.
- They say at what point it would help (for example before starting, or just before publishing) and who would use it, with a reason.
- P1 finds more gaps or dependencies, or finds them with less help, than P2 for the same person. This is an example, not a rate.

## What bad signal looks like

- P2 does as well as P1: a static description and preview meet the same need. Narrow the investment.
- Only technical profiles complete the tasks unaided. Narrow the audience, or the design.
- Help requests and offers are the same in P1 and P2, or higher in P1.
- Clarity rises but the described next step is vague or wrong. Declared understanding without capability.
- The blocker is approvals or authority, not understanding. A sandbox would not address it.
- They say it would be useful and cannot say when or who.
- They do not believe the example, and the session turns into an argument about the content.
- The second condition goes better only because of what they learned in the first. Check against the first-condition results.

## Facilitator notes

- Say at the start, and again at the example: "Este servicio es inventado. Nada se publica. La herramienta todavía no existe."
- Do not open the assumptions panel. It names the seeded gap.
- Never name a problem. If they say "I think it's fine", ask "¿Qué comprobaría antes de publicarlo?"
- Think-aloud is silent for the first two minutes. Note what they open first and where they look.
- Do not use the words "inconsistencia" or "error". Ask "¿Qué le falta, o qué no cuadra?"
- Keep help log honest. If you step in, mark it as "offered" with the time.
- If they ask "what would you do?", turn it back: "¿Qué haría usted?"
- Never invite compliments. Ask "¿cuándo le serviría y cuándo no?" and wait.
- Do not suggest that gob.do or OGTIC requires anything. If they ask "is this required?", say: "No lo sabemos. Es una pregunta abierta".
- Do not state what OGTIC would provide. If asked, say the shared components in the example are only illustrative.
- Do not bring or accept real citizen data or real service documents. If a participant shares a real case, take only the description; do not record names or figures.
- Record with consent. Store recordings securely, share notes by participant code and role, not by name.
- Keep the phone nearby. If a participant uses a phone, note tab navigation, form entry and readability of the preview.

## After the sessions

Write counts and examples per profile and per condition. Say which cells were empty and which case went with which condition. Report first-condition results separately from pairs. Report help asked and help offered as separate tallies. Report dependencies named, with the ones the team had not expected. Do not quote an adoption rate or a baseline.

Then bring back four decisions: is a sandbox part of the proposition (yes, no, or only a preview); for which profiles; at what moment; and whether the evidence points to less initial OGTIC accompaniment, more, or no change. Options: continue, change the hypothesis or intervention, stop, or gather more evidence. Leave results blank until the sessions are done.
