---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Test plan – Experimento 3, integración por perfiles

Supports **Standard 1** (meet user needs), **Standard 13** (measurable) and GOV.UK Principle 7 (iterate, then iterate again).

## What we are testing, and what we are not

Decision this informs: should OGTIC offer more than one way to put a service on gob.do (a visual configuration screen and an integration with the institution's own system), which tools would it have to build and maintain for each, and how should institutions be sorted towards one or the other.

Hypothesis (E3, as drafted): if institutions can compare the ways in and try the first step of each, they can choose one that fits their situation and start with less intervention from OGTIC. Evidence in favour: they identify a suitable way in and complete the first steps with limited help.

The hypothesis loses strength if the choice depends more on the service, the provider or permissions than on the institution's capacity; if people choose by what sounds capable rather than what fits; or if help requests are as frequent on either path as they would be with current instructions (if we can compare, see below).

We are **not** testing: citizens, the visual design of the chrome, whether the API or SDK is workable, or whether OGTIC can build either. This is a low-fidelity prototype: it tests comprehension, choice and first steps only. Technical feasibility needs a later test with developers.

## Which prototype to run

**Run V1 as the primary test. Run V2 and V3 only as a contrast.**

- The variable is how someone is steered to a path. A person can only meet one steering mechanism without contaminating the next. With 4–6 participants, three variants would put one or two people on each, and no comparison between groups is possible.
- V1 shows both paths in full, so it gives the clearest read of what people choose, why, and whether it matches what they told us they have.
- If recruitment allows at least two per variant, run V2 and V3 as well. Match profiles across variants as far as possible, alternate which variant comes first in the day, and report each as examples. Do not compare counts between variants.
- V2 contains a deliberately weak rule (PR2 in `assumptions.md`). Do not run V2 as the only test.

### Confounds to expect

| Confound | Effect | What we do |
|---|---|---|
| The profile questions come before the choice. | They prime the choice. | The "how would you start" and "expected help" pages are answered before any path is shown. Read the choice against them. |
| Order of the two paths. | The first one shown may be picked more often. | Alternate with `?orden=tv` between sessions. Write down the order for each participant. |
| Fake service. | Participants may not apply their real environment. | Say at the start: "piense en su institución real". Ask afterwards: "¿lo hizo como lo haría en su institución?". |
| The help button invites use. | More help requests than in life. | Count type and timing, not totals. Note whether they tried alone first. |
| A recommendation (V2). | Anchoring. | Read the "why" page and the quote. PR2 is the test of whether the recommendation is followed blindly. |
| Social desirability. | They say they would use whatever gob.do offers. | Ask what they would need to switch, and what stops them. Look at what they did, not what they said. |
| Two paths are two profiles of work. | A person from one profile may find the other path "wrong" and say little. | Ask everybody, including non-technical staff, to read the technical documentation, and the reverse. Note comprehension, not a pass or a fail. |
| Participant has a real, recent experience. | Their last onboarding colours the choice. | That is useful. Ask for it first, in the interview, before the prototype. |

## Recruitment

- **4–6 participants per round.** An estimate for qualitative planning, not a sample. Adjust to what recruitment delivers and record which profile each person stands for. Recruitment is pending with the research lead.
- **Profiles, deliberately mixed:**
  - people who run a service with little or no development capacity (at least two if possible);
  - technical staff on a team with its own platform and API-ready or not API-ready systems (at least two);
  - a provider that integrates for an institution, if we can reach one;
  - at least one institution that has completed an onboarding and at least one that started and stopped. These two give reconstructed real cases.
- If a cell is empty, say so in the findings.
- Recruitment is through the delivery manager and OGTIC contacts. Offer a time slot and no incentive beyond thanks.
- Do not recruit directors only. We need the people who would do the work as well as the people who decide. Record who decides.

## Preparation (2–3 days)

| Day | Work |
|---|---|
| 1 | Open all three prototypes and fix what breaks (none has been run in a browser). Try both paths, the switch and every validation error. Test on a real phone throttled to 3G, keyboard only, and with a screen reader. Agree with OGTIC what an "adequate" path is for each profile (see below). |
| 2 | Pilot V1 with one colleague outside the team, time it, fix the script. Agree the scoring rules below. Print the recording sheet. Ask OGTIC for the current onboarding instructions, if any exist, for the comparison task (see "Comparison with current resources"). |
| 3 | Spare. Confirm participants and slots. Repeat the pilot with V2 or V3 if they will run. |

## Session (45 minutes)

Start with a recent real case before showing anything.

| Minutes | Part | Notes |
|---|---|---|
| 0–4 | Welcome, consent, recording | Say the service and data are invented and nothing is saved. Say we test the tool, not them. Ask permission to record. Say they can use "Solicitar ayuda" whenever they want, and that it is pretend. |
| 4–12 | Interview on current practice (Q1–Q5, Q6 if time) | **Before showing anything.** Ask for a recent real case. Do not note system or vendor names. |
| 12–19 | Start page, fake sign-in, three profile pages, "how would you start", "expected help" | Quick. The two open pages are the baseline. |
| 19–25 | Entry (V1 comparison and choice; V2 recommendation and choice; V3 two doors) | Think-aloud. Do not explain either path. Note time on the page and what they read. |
| 25–36 | Why that path and the three steps | Let them switch if they want. Do not help unless asked, or until they have been stuck for about a minute (decide the rule in the pilot). Note every time you help. |
| 36–41 | "Could you carry on alone?", "what would you need?" | |
| 41–45 | Check page, confirmation, Q7–Q8, closing | Open the team log on the confirmation page now, and note it. Leave five minutes. If running over, skip Q6. |

## Interview questions (Spanish)

Ask these before the prototype, in this order. Q7–Q8 can come at the end.

1. Cuénteme la última vez que su institución publicó o cambió un servicio en línea. ¿Quién lo hizo?
2. ¿Qué herramientas o sistemas usaron? ¿Quién los mantiene?
3. ¿Qué se atascó o tardó más de lo que esperaban? ¿Qué hicieron entonces?
4. ¿Alguna vez empezaron a incorporar o publicar un servicio y lo dejaron a medias? ¿Qué pasó?
5. ¿Quién tuvo que aprobar o dar permiso antes de empezar?
6. ¿Qué puede cambiar usted directamente y qué depende de otra área, otra institución o un proveedor?
7. ¿Qué ayuda pidió, y a quién, la última vez? ¿Cómo la recibió?
8. ¿Qué tendría que pasar para que su institución use una herramienta así?

Extra prompts used in the session: "¿Cómo lo haría en su institución real?", "¿Qué necesitaría para empezar mañana?", "¿A quién tendría que llamar?" and, when they switch path, "¿Qué vio que no le encajó?".

## Three kinds of evidence, kept apart

| Layer | What it is | How we get it | How we write it up |
|---|---|---|---|
| **Declared preference** | What they say they would choose, need or use. | Profile answers, "expected help", "could you carry on alone", Q8, reasons on the "why" page. | Quotes and counts. Never as an adoption rate. |
| **Observed capability** | What they did in the session. | Which path they chose, whether it matches their declared capacity, whether they switched, how they handled each step, what they ticked, where they stopped, which help they asked for or were offered. | Counts per profile and examples. |
| **Real adoption** | What they do after the session. | Not measurable in 45 minutes. Proxies: they name a person and a date to start, ask for the real documentation, or ask for a follow-up. Follow up 4–6 weeks later. | Only what actually happened, with the case. |

## Agree before testing

Write these down on prep day 1–2, so scoring is not decided after the fact.

- **An "adequate" path** for a profile is agreed with OGTIC. Our draft, which is a proposal and not a finding, to be replaced by what OGTIC says:
  - visual fits if there is no developer or provider available and no API-ready system;
  - technical fits if there is an API-ready system and a developer or provider available;
  - every other combination is "ambiguous". Report these separately and look at what they chose and why.
- **First step completed** means they finish the first page of the chosen path with a plausible answer, without help offered by the facilitator.
- **Task resolved without assistance** means they complete all three steps of one path and answer "could you carry on alone" with no facilitator-offered help. Help they requested through the button counts as a help request, not as an offer. Record both.
- **Critical errors** (agree these, then count them):
  - choosing a path whose prerequisites they said they lack, without saying so;
  - ticking personal data as data to send (PR1);
  - treating the fake key, endpoint or reference as real, or typing real data;
  - not noticing the switch control when stuck;
  - accepting a recommendation they had reason to doubt (V2, PR2).
- **A block** is any point where they stop for about a minute, abandon a step or ask for help. Note whether it was technical (terms, code), operational (who, permission) or a prototype problem.

## Comparison with current resources

The context document says to claim a reduction in help only if we compare with an equivalent task using today's resources. If OGTIC can give us the current onboarding instructions, add a short comparison: before the prototype, give the participant the instructions and ask how they would start, then record help requested and offered. If they are not available, **record only the help observed in the prototype and do not claim a reduction**. Whichever route is taken, write it in the findings.

## Metrics per session

Fill one row per participant. Counts, not rates.

| Metric | Layer | How to record |
|---|---|---|
| Profile: role, own system (API or not), who could do the work, service type | Declared | Profile pages and recruitment |
| What they would do first, in their own words (before any path) | Declared | "Cómo empezaría" page and the recording |
| Help they expected to need | Declared | "Ayuda prevista" |
| Path chosen first, and reasons ticked | Observed + declared | Check page, log |
| Match with the agreed rule: adequate / ambiguous / inadequate | Observed | Compare the choice with the profile |
| "Todavía no puedo elegir" or "ninguna de las dos", and what they said they lacked | Observed | Check page |
| Path switches and the reason | Observed | Log |
| Time on the entry page | Observed | Log (seconds between page views) |
| Steps completed on each path, without help offered | Observed | Log and notes |
| Technical block, operational block, prototype problem | Observed | Notes with timestamps |
| Help requests through the button: count, type, page, path | Observed | Log (event "SOLICITA AYUDA") |
| Help offered by the facilitator, when and why | Observed | Notes (not logged by the prototype) |
| Data ticked in the technical step 1 (PR1) | Observed | Check page |
| "Could you carry on alone?" and what they need to carry on | Declared | Check page |
| V2: recommendation shown, followed or not, and what they said about it | Observed | Log and quote |
| V3: door chosen against the profile answers; whether they looked at the other door | Observed | Log and quote |
| Order of paths (`?orden=tv` or not) | – | Note |
| Usability problems: dialog, tabs of the page, errors, long code blocks on a phone | Observed | Notes with timestamps |
| Verbatim quotes | – | Two or three per session |

## What good signal looks like

- The path chosen fits the profile and the reasons given cite what the team has or lacks.
- A person from the technical profile reads the documentation and ticks the three fields it asks for, not the personal data.
- A person from the non-technical profile completes the visual steps with no help and can say what they would need before publishing.
- When they switch, the reason is specific and tied to something they saw.
- Help requests are specific ("no sé qué dato poner aquí") and arrive after they tried alone.
- They name something they would need that we did not offer (a provider, an approval, an example from another institution). That is new information.
- Cases where the choice does not fit the declared capacity are informative too: record them with the reason.

## What bad signal looks like

- The choice follows the order of the paths or the name of the path more than the capacity (check against `?orden=tv`).
- A person chooses technical with no developer or system and does not notice (the critical error above). If this is frequent in V1, the comparison is not doing its job.
- In V2, people with no developers accept the technical recommendation without questions.
- The real blocker is permission, approval or the provider and none of the paths addresses it. That would mean segmenting by capacity is the wrong cut.
- Most help requests are about words ("¿qué es una API?"). The paths may be right but the language is not.
- They finish the steps but say they could not carry on alone. Starting is not the same as carrying on.
- The prototype produces no hesitation at all: we have probably made it too easy to read as the real thing.

## Facilitator notes

- Say at the start, and again at the technical step: "Esta API es inventada. No es de ninguna institución real." Ask them to react as if it were the real one.
- Do not open the assumptions panel. In V2 it names the weak rule.
- Never name a path as the better one. If they ask "¿cuál me conviene?", turn it back: "¿Qué le parece a usted, con lo que tiene?".
- Do not explain terms unless they ask through the help button or aloud. Note every term that is asked about.
- Note every time you help without being asked, and what triggered it. The prototype cannot log that.
- Let them switch path. Do not suggest it.
- Do not bring or accept real keys, endpoints, system names or screenshots. If a participant shows one, do not record it.
- Record with consent. Store recordings securely and share notes by participant code and role, not by name or institution.
- Save the team log before closing the page: it is lost on refresh.
- Keep a phone nearby. If a participant uses one, note how the code block, the cards and the help dialog behave.

## After the sessions

Write counts and examples per profile. Say which cells were empty. Report the path chosen against the agreed fit as a count, with the reason given. Report blocks by type, help requested and offered separately, and whether the comparison with current resources was possible. Do not quote an adoption rate or a reduction in help unless the comparison was run. Bring decisions back to the team: one way in, two, or neither yet; which tools OGTIC would have to keep; and whether capacity is the right cut. Next: a developer test of the technical path against something real.
