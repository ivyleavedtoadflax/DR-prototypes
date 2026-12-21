---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Test plan – Experimento 5, diagnóstico y recorrido de incorporación

Supports **Standard 1** (meet user needs), **Standard 13** (measurable) and GOV.UK Principle 7 (iterate, then iterate again).

## What we are testing, and what we are not

Decision this informs: do we adopt a personalised onboarding model, which characteristics should decide the support, which part is self-service, and when does OGTIC step in?

Hypothesis (E5): with a diagnosis and an adapted roadmap, teams identify requirements, next steps and support more clearly than with general instructions. It holds up if teams define how to start, name their dependencies and pick the right support with less OGTIC intervention. It loses strength if a general guide works as well, if the diagnosis asks for knowledge the team does not have, or if the roadmap disagrees with the OGTIC specialist for reasons that are not the participant's fault.

We are **not** testing the visual design of the chrome, whether the roadmap rules are right (they are invented), or whether OGTIC can deliver the support shown (unconfirmed).

## Which prototype to run

- **V1 as the primary test.** Within-subject. The guide plan comes first, then the roadmap plan. The comparison is inside each person.
- **V3 for teams who probably lack the knowledge**, such as a team with no technical staff or one with an interrupted attempt. Decide the assignment at recruitment, before the session, and write it down.
- **V2 only with spare participants.** It is a control for the personalisation claim, but a different group sees it, so with 4–6 people it gives examples, not a comparison. The guide step inside V1 and V3 is the better baseline.
- Where possible alternate the order of V1 and V3 across participants of similar profile. Do not show one person more than one variant.

### Confounds to expect

| Confound | Effect | What we do |
|---|---|---|
| Order. The guide always comes before the roadmap. | A better second plan may be practice, not personalisation. | Read the "what would you do differently and why" answer and the quote, not the change alone. |
| The "hoy" answer and the guide plan prime each other. | Plan after the guide looks better than it is. | Ask the "hoy" question aloud before opening anything. Compare the three plans: today, guide, roadmap. |
| We wrote the guide, the questions and the roadmap. | A weak guide makes the roadmap look good. | The guide contains the same seven topics as the diagnosis. Note who says the guide was enough. |
| Social desirability. | Inflated clarity scores. | Treat 1–5 as declared. Weight what they do and what the specialist says. |
| One person answers for the whole team. | A partial view becomes "the institución's" profile. | Ask who they would have consulted. Note answers they gave from memory. |
| Real service names. | Possible personal or internal data. | Told at the start not to type personal data. Notes by participant code. |
| A fake roadmap that looks official. | Participants take it as OGTIC's view. | `ESTIMACIÓN ILUSTRATIVA` on the page. The facilitator says aloud it is an example. |

## Recruitment

- **4–6 participants.** An estimate for qualitative planning, not a sample. Adjust to what recruitment gives and record which profiles each person stands for.
- Roles: people who onboard or digitalise services. Include some directors only if they do that work themselves.
- **Spread, deliberately:**
  - at least one team **without** its own technical staff;
  - at least one team with its own system and technical staff;
  - at least one person who completed an onboarding, and one whose attempt was interrupted (ask why, it is useful context);
  - different levels of prior experience with gob.do.
  If a cell stays empty, say so in the findings.
- Each participant needs a real service they know well, and a **specialist from OGTIC who knows that case**. Confirm the specialist at recruitment. Without one, the comparison for that participant is missing and the result says so.
- Recruitment goes through the delivery manager and OGTIC contacts. No incentive beyond the thank-you.

## Preparation (2 days)

| Day | Work |
|---|---|
| 1 | Open all three prototypes and fix what breaks (none has been run in a browser). Test on a real phone throttled to 3G, keyboard only, and a screen-reader pass. Confirm participants and specialists. |
| 2 | Pilot V1 with a colleague outside the team and time it. Agree the scoring rules below. Brief the specialists on the facilitator sheet. Print the sheet. |

## Session (30–45 minutes)

Start from a real, recent case, before showing anything.

| Minutes | Part | Notes |
|---|---|---|
| 0–4 | Welcome, consent, recording | Say the content is a made-up example. Say we test the tool, not them. Ask permission to record. |
| 4–10 | Interview Q1–Q4 | **Before showing anything.** Ask them to pick the service and say how they would begin today. The prototype then asks the same on the "hoy" page. |
| 10–13 | Start, simulated sign-in, service, experience, "hoy" | Quick. Note if they hesitate over the service name. |
| 13–18 | General guide, then the plan (V1, V3) | They read the guide. Note what they read, skip or ask about. |
| 18–28 | Self-assessment (V1, V3) | Do not explain questions. Log every request for help, the exact words, and what you said. In V3 note explanations opened and help questions reached. |
| 28–38 | Roadmap and the plan questions | Ask them to read first. Then the page questions: first step, who, what they can do, what is missing, where to ask for help. |
| 38–42 | What would they do differently, clarity, check page | |
| 42–45 | Close, Q5–Q6 | Skip Q6 if running over. |

V2 skips the self-assessment and ends about 12 minutes earlier. The 24 pages in V1 and V3 may not fit. Pilot, then cut the sign-in and experience pages first.

## Interview questions (Spanish)

1. Cuénteme el último servicio que su institución incorporó, o intentó incorporar. ¿Qué pasó?
2. Si mañana le piden incorporar este servicio, ¿cómo empezaría? ¿Con quién hablaría primero?
3. ¿Qué tendría que tener listo antes de empezar? ¿Cómo lo averiguaría?
4. ¿Quién de su equipo participaría y cuánto tiempo tendría?
5. ¿En qué momento pediría ayuda a OGTIC? ¿Qué le pediría?
6. ¿Qué parte de esto podría hacer sin que nadie le acompañe?

Prompts: "¿Cómo lo sabe?", "¿Qué le falta para saberlo?", "¿Quién lo sabría?".

## Three kinds of evidence, kept apart

| Layer | What it is | How we get it | How we write it up |
|---|---|---|---|
| **Declared preference** | What they say they like or find clear. | Clarity 1–5 and the "why", what they say about the roadmap and the support level. | Quotes and counts. Never as an adoption rate. |
| **Observed capability** | What they did in the session. | The plan today, the guide plan and the roadmap plan. Questions answered without help. "No lo sé" count. Dependencies named. What they say they can do, what is missing, where they would ask. Match with the specialist. | Counts per item and examples. |
| **Real adoption** | What the institución does afterwards. | Not measurable in 45 minutes. Proxies: they name a person and a date to start, ask OGTIC for a follow-up, or give a contact. Follow up 4–6 weeks later. | Only what happened, with the case. |

With a sample this small, report counts and examples. Do not quote percentages, rates or "most institutions".

## Agree before testing

Write these down on prep day 2, so scoring is not decided after the fact.

- **Task resolved:** the participant states a concrete first step, says who would take part, and says when and to whom they would ask for help.
- **Question answered without help:** they chose an option, including "No lo sé", without the facilitator explaining the question. Explanations they opened themselves in V3 count as help from the tool and are logged separately.
- **First step correct:** the specialist, working independently, accepts it as a reasonable first step. Record yes, partly or no, with the reason.
- **Dependency omitted:** the specialist names a data or system dependency that the participant did not.
- **Critical errors:**
  - treating the supporting document, or any legal item, as mandatory;
  - saying the team can do something the specialist says it cannot;
  - leaving out a dependency the specialist says would block the service;
  - choosing "no pediría ayuda" where the specialist sees a clear need for help.
- **Blocker:** any point where the participant stops, asks for help, or says they cannot go on. Record where and why.

## Metrics per session

Fill one row per participant. Keep the three plans in separate columns.

| Metric | Layer | How to record |
|---|---|---|
| Profile: role, own system yes/no, technical staff yes/no, experience with gob.do | – | Recruitment and the "experiencia" page |
| Variant run and order | – | Note |
| Plan today (the "hoy" page and interview) | Observed | Quote |
| Plan with the guide: first step, who, help (V1, V3) | Observed | Page answers |
| Plan with the roadmap or the guide in view: first step, who | Observed | Page answers |
| Questions answered without help (of 7) | Observed | Tally, with the words of each request |
| "No lo sé" answers, and which questions | Observed | Page count and facilitator note |
| V3: explanations opened, help questions reached, help answers | Observed | Panel log |
| Requirements and dependencies named correctly | Observed | List, checked against the specialist |
| Dependencies omitted | Observed | List |
| Next steps identified (can state, from the roadmap, what they would do next) | Observed | Quote |
| What they say they can do, what they lack, where they would ask | Observed | Page answers |
| Number and kind of blockers | Observed | Tally with timestamp |
| Roadmap correspondence with the specialist (see sheet) | Observed | Sheet |
| What changed between the guide plan and the roadmap plan, and why | Observed + declared | "Qué haría distinto" and quote |
| Clarity 1–5 and why | Declared | Page answer |
| Differences between institutions and services that explain the above | – | Cross-profile notes |
| Usability problems: page flow, "No lo sé" exclusivity, roadmap legibility | Observed | Notes with timestamps |
| Verbatim quotes | – | Two or three per session |

## Facilitator sheet for the OGTIC specialist comparison

**How it works.** Per participant, a specialist from OGTIC who knows the case does this independently, **before** seeing the participant's answers or the roadmap. Give the specialist only the institución name (real or code) and the service name. The specialist writes their own view. Afterwards, compare three things: the specialist against the participant's plan, the specialist against the roadmap, and the roadmap against the participant's plan. Do not show the specialist the roadmap output until they have filled the left-hand column.

Participant code: ______  Variant: ______  Specialist code: ______  Date: ______

| Item | Specialist's view (written first) | Participant's plan with the guide (V1, V3) | Participant's plan after the roadmap or guide | Roadmap says (V1, V3) | Match (yes / partly / no) | Discrepancy cause |
|---|---|---|---|---|---|---|
| First step | | | | | | |
| Who should take part | | | | | | |
| Dependencies (data, systems, other institutions) | | | | | | |
| Prerequisites the team must have ready | | | | | | |
| Support level needed (por su cuenta / orientación / acompañamiento) | | | | | | |
| When OGTIC should step in | | | | | | |
| What the team is missing | | | | | | |
| Anything critical the specialist expects to block the service | | | | | | |

**Discrepancy cause field.** For every "partly" or "no", mark one or more, then write one line of detail:

- [ ] The participant did not have the information (a real knowledge gap)
- [ ] The participant misunderstood the question or the term
- [ ] The question did not capture something the specialist knows
- [ ] The roadmap rule is wrong or too crude for this case
- [ ] The specialist knows the institución's history or politics, which no question asks about
- [ ] The answer was a guess or given to please
- [ ] The specialist's view is open to doubt (ask a second specialist if possible)
- [ ] Other: ______________________

Detail (one line per discrepancy): ____________________________________________

Specialist's note on whether the roadmap would have saved them time, or caused extra work: ____________________________________________

**What to read from the sheet.** Count items per cause, not a single agreement percentage. If most discrepancies are "the question did not capture it" or "the rule is wrong", the diagnosis needs redesign. If they are "the participant did not have the information", look at V3 and at who should answer. If specialists disagree with each other, the benchmark itself is weak, and the result says so.

## What good signal looks like

- Participants define a concrete first step and name who takes part and where to ask for help. In V1 or V3 this is clearer than in the guide plan, with a reason they can give.
- They find dependencies the guide plan missed, and the specialist agrees they matter.
- "No lo sé" answers cluster on questions they truly cannot know, and the roadmap turns them into "who to ask".
- In V3 the help question gives an answer the specialist agrees with, for people who chose "No lo sé".
- They choose a support option the specialist also chose, and can say why.
- They say what they would stop or change in how they start, and who would need to agree.

## What bad signal looks like

- The guide plan is as clear and as correct as the roadmap plan (the personalisation case weakens).
- Participants cannot answer most questions, and V3 does not rescue them.
- The roadmap disagrees with the specialist for reasons that are the rules' fault.
- Participants read the support level as a judgement on their team.
- Participants treat the supporting document or any illustrative item as a requirement.
- Clarity scores are high and every "why" is vague.

## Facilitator notes

- Say at the start, and when the roadmap appears: "Este recorrido es un ejemplo inventado. No es la opinión de OGTIC." Ask them to react as if it were about their own service.
- Do not open the assumptions panel during the session. It names weak points. You may open it afterwards to read the session log.
- Never name a step, a dependency or a support level. If they ask "what would you do?", turn it back: "¿Qué haría usted?"
- Record the help you gave, in words, at the moment you give it. The panel cannot see it.
- Include teams with their own systems and teams with fewer resources. If you compare help, record the help the participant asked for and the help you had to offer.
- Keep the phone nearby. If someone uses a phone, note readability of the roadmap and the checkbox groups.
- Do not bring or accept real citizen data. If a participant reads out real figures or personal data, do not record them.
- Record with consent. Store recordings securely and share notes by participant code and role, not by name.

## After the sessions

Write counts and examples per participant and per profile, and say which cells were empty. Report the three plans side by side. Report the specialist comparison as counts per item and per discrepancy cause. Do not quote an adoption rate. Bring decisions back to the team: do we build the personalised model, which answers should drive the support, what is self-service, and when does OGTIC step in? Confirm anything marked illustrative with OGTIC, and any legal prerequisite with MAP, before it is presented as real.
