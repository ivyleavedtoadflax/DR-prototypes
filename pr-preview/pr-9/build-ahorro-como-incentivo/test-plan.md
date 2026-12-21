---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Test plan – Experimento 2, ahorro como incentivo

Supports **Standard 1** (meet user needs), **Standard 13** (measurable) and GOV.UK Principle 7 (iterate, then iterate again).

## What we are testing, and what we are not

Decision this informs: should gob.do put savings at the centre of its value proposition? Which benefits should it communicate? Which capabilities should it prioritise? Hypothesis (E2): if people who decide can compare the effort of integration and maintenance across alternatives, they will consider reusing capabilities they first set aside, when the saving is relevant and believable. Evidence in favour: they reconsider and choose a capability they had not contemplated.

The hypothesis loses strength if continuity of support, control or compatibility weigh more than cost and time, if people do not believe the figures, or if barriers stay in place even when the saving is accepted. If most of those who already chose reuse only gain confidence, the saving reinforces but does not change anything.

We are **not** testing citizens, the chrome, whether the numbers are right (they are invented), or technical feasibility of any integration. Stated intention does not show saving achieved or future contracting.

## Which prototype to run

**Run P1 as the primary test. Run P2 and P3 only as an optional contrast.**

- With 4-6 participants, three variants would leave 1-2 people in each. That cannot support a comparison between groups, and differences in role, system and seniority will swamp any effect.
- P1 is within-subject. The same person chooses without figures, sees the comparison, and chooses again. The change is the measure.
- If time allows a second round, run P2 or P3 with fresh participants matched by profile. P3 first if credibility looks like the main problem in P1. Report examples only.

### Confounds to expect

| Confound | Effect | What we do |
|---|---|---|
| Order. In P1 the figures always come second. | A change mixes real value, anchoring, and a sense that people "should" change. | Read the "what changed and why" answer and the quote, not the count alone. |
| Awareness vs figures. | Seeing the capability descriptions may already move someone towards reuse. | In P1 choice 1 comes after the descriptions, so choice 1 vs choice 2 isolates the figures. The gap between the spontaneous idea and choice 1 shows awareness. |
| Social desirability. Staff say yes to a tool from gob.do. | Inflated interest. | "What would still hold you back?" and "what would you check?". Weight those above confidence and next-step answers. |
| Invented figures. | People may dismiss them or take them as quotes. | ESTIMACIÓN ILUSTRATIVA on every table. Say it aloud. Ask "would this look like your case?". |
| The probe is a one-sided story. Reuse wins in three of four functions by construction. | Easy agreement. | Firma digital does not favour reuse. Note who reads the table. |
| One participant speaks for a team. | Choices reflect one role. | Record cargo and which part of the decision they own. |
| Real figures. | A participant may quote real salaries or budgets. | Ask them to use examples. Do not record real figures. |

## Recruitment

- **4-6 participants.** An estimate for qualitative planning, not a sample. Adjust to what recruitment delivers and record which profiles each person stands for.
- Include people who have decided, or taken part in deciding, an integration or contract recently.
- Include both technical and management roles: responsables de tecnología, transformación digital, planificación, and at least one person who decides investment or contracting.
- **Mix of institutions, deliberately:** with their own systems and with fewer resources; with their own portal and integrated in gob.do. Aim for at least two of each side where possible. If not, say which cell is empty in the findings.
- Recruitment is through the delivery manager, OGTIC and the research lead's contacts. Nothing is confirmed. Offer a time slot and no incentive beyond the thank-you.

## Preparation (1-2 days)

| Day | Work |
|---|---|
| 1 | Open all three prototypes and fix what breaks (none has been run in a browser). Test on a real phone throttled to 3G. Keyboard only. A screen reader pass, especially the tabs and the P3 numeric fields. Confirm the capability list with OGTIC (see `assumptions.md` O1, O2). Confirm participants and slots. |
| 2 | Pilot P1 with one colleague who is not on the team. Time it. Fix the script. Agree the scoring rules below. Print the recording sheet. |

## Session (30 minutes, P1)

Start with a recent real case, before the concept is shown.

| Minutes | Part | Notes |
|---|---|---|
| 0-3 | Welcome, consent, recording | Say the figures are invented. We are testing the tool, not them. Ask permission to record. Ask them not to quote real figures. |
| 3-9 | Interview on a recent decision (Q1-Q4) | **Before showing anything.** |
| 9-11 | Start, simulated sign-in, sistemas, último caso | Fast. If time is short, ask these aloud and click through. |
| 11-14 | Scenario, then the **spontaneous idea** | Record what they say. Do not suggest options. This is the baseline. |
| 14-17 | Capabilities (no figures), **choice 1**, defend and confidence | Decision recorded. In P1 this is the "before" for the figures. |
| 17-22 | Comparison, think-aloud | Do not point at any column. Note which tab they open first and whether they reach firma digital. |
| 22-24 | Credibility score and why | |
| 24-27 | **Choice 2**, what changed and why, confidence | Do not say what the figures "show". |
| 27-30 | Factors, what they would check, barriers, next step, close | Q5 aloud if time remains. |

P2 and P3 skip the capabilities and choice 1 pages and end about 3 minutes earlier. In P3 allow 3-4 extra minutes for the Supuestos tab and invite one or two edits. Do not require them.

## Interview questions (Spanish)

Ask Q1-Q4 before the prototype, in this order. Q5-Q6 can come at the end.

1. Cuénteme la última vez que su institución decidió desarrollar, comprar o reutilizar algo para un servicio. ¿Qué eligieron?
2. ¿Quién decidió, y qué pesó más en esa decisión?
3. ¿Consideraron reutilizar algo que ya existiera en el Estado u otra institución? ¿Qué pasó?
4. ¿Qué tuvo que enseñar o justificar dentro de la institución para que lo aprobaran?
5. ¿Qué parte de una decisión así depende de usted, y qué parte de otra área o institución?
6. ¿Qué tendría que ser cierto para que usted reutilizara una capacidad compartida en lugar de hacerla por su cuenta?

Extra prompts: "¿Qué dato comprobaría antes de comprometer personal o dinero?" (in the prototype). "¿Y si el ahorro fuera real, qué le seguiría frenando?" (in the prototype).

## Three kinds of evidence, kept apart

| Layer | What it is | How we get it | How we write it up |
|---|---|---|---|
| **Declared preference** | What they say they would do or want. | Confidence 1-5, credibility 1-5, next step, factors that weighed most and least. | Quotes and counts. Never as an adoption rate. |
| **Observed capability** | What they did in the session. | The spontaneous idea, choice 1, choice 2 per function, whether they read firma digital, whether they ask how figures were calculated, what they would check, in P3 which figures they edited and why. | Counts per function and examples. |
| **Real adoption** | What they do after the session. | Not measurable in 30 minutes. Proxies: they name a person and a date for the next step, ask OGTIC for a meeting, or offer a real example of cost. Follow up 4-6 weeks later: did they do anything? | Only what actually happened, with the case. |

With a sample this small, report counts and examples. Do not write percentages, adoption rates or "most institutions". Record favourable and contrary cases per profile.

## Agree before testing

Write these down on prep day 2, so scoring is not decided after the fact.

- **Task resolved:** a choice for each of the four functions, something they would need to defend it, and one thing they would check before committing resources.
- **Reinforcement vs change (P1).** For each function, compare choice 1 and choice 2:
  - same, and it is reuse = **reinforcement** (record confidence before and after);
  - same, not reuse = no change;
  - different, and choice 2 is reuse = **changed to reuse**;
  - different, and choice 1 was reuse = **changed away from reuse**;
  - different, neither is reuse = changed between other options.
  The team-only readout in the assumptions panel gives these per function. Count them per participant, never as a rate.
- **Capability not contemplated:** a reuse choice (in choice 1, choice 2 or P2/P3 choice) for a function where the spontaneous idea did not mention reuse. Code the spontaneous idea against the five routes on the sheet before the session ends.
- **Notices the firma digital probe:** unprompted / when asked / not at all. **Chooses reuse for firma digital without a reason that uses the numbers** counts as a miss.
- **A credible reason to change** cites something concrete (a figure, a dependency, a support condition). A change with no reason is weak signal.
- **Critical errors:** treating the figures as quoted or real; saying reuse is free or available as fact; not noticing that fees and licences are excluded; accepting the comparison without a single question.

## Metrics per session

Fill one row per participant. Keep P1 "before" and "after" columns.

| Metric | Layer | How to record |
|---|---|---|
| Profile: cargo, part of the decision owned, systems today | – | Sign-in and sistemas pages, recruitment |
| Last decision: develop / buy / reuse, and why | Observed | Último caso page and Q1-Q3 |
| Spontaneous idea, coded per function (propio / contratar / reusar / ya lo tengo / no sé) | Observed | Page text and what they said aloud |
| Choice 1 per function (P1) | Observed | Page answer |
| Choice 2 per function (P1) or the choice (P2/P3) | Observed | Page answer |
| Per function: reinforcement / change to reuse / change away / no change (P1) | Observed | Readout |
| Capabilities chosen that were not contemplated | Observed | Count against the spontaneous idea |
| Confidence before and after (P1), after (P2/P3) | Declared | Page answer. Report reinforcement here, not in the change count. |
| What changed, or why not | Declared + observed | Quote |
| Credibility 1-5 and which figure they doubted | Declared | Page answer and quote |
| Asked how the figures were calculated (P1, P2) / edited figures (P3: which, direction, reason) | Observed | Notes with timestamps |
| Read firma digital / chose reuse for firma digital | Observed | Tick and quote |
| Factor that weighed most and least (coste, tiempo, autonomía, mantenimiento, control, otra) | Declared | Page answer. Counts per factor. |
| Information they asked for | Observed | List, in their words |
| What they would check before committing resources | Observed | Page answer and what they said aloud |
| Barriers that remain if the saving were real | Declared | Page answer. Counts per barrier. |
| Next step, and whether they named a person and a date | Declared + proxy | Page answer |
| Usability problems: tabs, tables, editable fields, error pages | Observed | Notes with timestamps |
| Verbatim quotes | – | Two or three per session |

## What good signal looks like

- Participants reconsider at least one function after the figures and give a reason tied to something concrete.
- Someone chooses reuse for a function they did not contemplate in their spontaneous idea.
- They read the firma digital tab and say that reuse does not win there, or ask why.
- They name what the table does not measure (support, control, compatibility) without being asked.
- They say what they would check, with whom, before committing.
- They name a barrier we had not listed.
- In P3, edits come with reasons, and the credibility score or the "what would make you believe it" answer is more specific than in P1.

## What bad signal looks like

- Those who already chose reuse only report more confidence. Report this as reinforcement, not as a change.
- Continuity of support, control or compatibility weigh more than cost and time (factor page, barriers, quotes). Revisit the value proposition rather than adding more savings.
- They do not believe the figures and the session becomes an argument about numbers.
- A change in choice with no reason, or "because the table says so".
- The barriers stay in place even when the saving is accepted (no authority, existing contract, system does not connect).
- They treat the figures as real or quote them as a commitment from OGTIC.
- The confidence or next-step score is high and every "why" is vague.

## What would change our mind

| If we see | Then |
|---|---|
| Choices move towards reuse with concrete reasons, and credibility is acceptable | Savings can be a central part of the value proposition. Test with real figures next. |
| Reinforcement without change | Savings help people who already lean to reuse. Look elsewhere for those who do not. |
| Support, control or compatibility outweigh cost | Revise the value proposition around those. Savings go in a supporting role. |
| Credibility is low and P3 does not help | Do not publish estimates until there is real data from past integrations. |
| Barriers (authority, contracts, systems) remain with the saving accepted | The incentive is not the bottleneck. Look at the barriers. |
| The firma digital probe is missed by most | Illustrative headline numbers may drive decisions. Be careful about publishing comparisons. |

## Facilitator notes

- Say at the start, and again when the comparison opens: "Estas cifras son inventadas. No son de ningún proyecto real ni de ninguna institución." Ask them to react as if the figures were from their own case.
- Do not open the assumptions panel. It names the firma digital probe. Open it after the session to read the readout.
- Never say what the figures show or which option is better. If they ask, "¿qué haría usted?", turn it back: "¿Qué haría usted en su institución?"
- Do not say that OGTIC offers any of the capabilities as described. If asked, say the descriptions are examples being tested and the scope is being confirmed.
- Do not suggest a barrier. Let them list their own, then read the page list.
- Keep the comparison think-aloud quiet for the first two minutes. Note which tab they open first.
- Record the decision before showing the intervention: do not discuss figures before choice 1 is on the page.
- If they say "I would do the same as before", ask what they looked at, then what would change their mind. Do not push for a change.
- With P3, invite one or two edits. Ask "¿Por qué cambió esa cifra?" Do not suggest a figure.
- Do not bring or accept real figures. If a participant shares real salaries or budgets, do not record them.
- Record with consent. Store recordings securely, share notes by participant code and role, not by name.
- **With own system:** ask what would have to be true for their system to connect, and who built it. Do not assume it can.
- **With fewer resources:** ask who would do the work if they chose reuse, and who would support it.
- Keep a phone nearby. If a participant uses it, note table scrolling, tab navigation and the P3 fields.

## After the sessions

Write counts and examples per function and per profile. Say which cells were empty. Report choice 1 to choice 2 as reinforcement, change to reuse, change away, and no change, with the reason given. Report capabilities chosen that were not contemplated, factors that weighed most and least as counts, and credibility with the figures people doubted. Report the firma digital probe as a count and quote. Do not quote an adoption rate or a saving as proven. Bring decisions back to the team: continue, change the hypothesis or intervention, stop, or gather more evidence.
