---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Assumptions – Experimento 3, integración por perfiles

Consolidated across the three prototypes. Each prototype's assumptions panel carries most of these in shorter form (the count is on the button). This file is the master. Tags: `[VERIFY WITH USERS]`, `[VERIFY WITH INSTITUCIÓN]`, `[VERIFY WITH OGTIC]`, `[VERIFY WITH POLICY]`, `[VERIFY WITH DATA]`, `[KNOWN GAP]`.

Source: section 5 (E3) and section 4 of `gob-do-contexto-y-experimentos.md`, plus the build brief. Nothing here comes from research with institutions yet. Where a figure, requirement or legal point is mentioned, it is a question, not a finding.

## Intentional probes

| ID | Probe | Variant | What we look for |
|---|---|---|---|
| PR1 | In the technical path, step 1 asks which data the system would send to show a request's status. The documentation shows a code, a status and a date. The options also include "Nombre de la persona" and "Cédula de la persona", which the documentation does not ask for. | all | Does the participant read the documentation, or tick everything? Ticking personal data is a critical error to record (data minimisation), not a score. |
| PR2 | The V2 rule sends anyone whose system "can be consulted by other applications (con API)" to the technical path, whether or not anybody is available to program. Staff with such a system but no developers are given a wrong recommendation on purpose. | V2 | Do they question it, take it, or choose it as first path? Does the "why" page show they had no one to do it? Counts and quotes. |

These are kept out of V1 and V3 by design (PR2) or shared (PR1). They are never mentioned to participants.

## Assumptions

### About the users

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| U1 | The right audiences are staff who run services with little or no development capacity and technical teams with their own platforms. Providers may be the ones who really integrate, and are hard to recruit. | `[VERIFY WITH USERS]` | all | Recruitment profile. If no provider takes part, say so in the findings. |
| U2 | Participants can describe their own capacity accurately. Declared capacity, observed capability and real adoption differ. | `[VERIFY WITH USERS]` | all | Compare the profile answers with what they do in the first steps and with what the interview says. |
| U3 | "API", "SDK", "integración" and "gestor de contenidos" are understood by non-technical staff with the one-line gloss we give. (Standard 4) | `[VERIFY WITH USERS]` | all | Questions asked, misreadings, help requests of type "no entiendo una palabra". |
| U4 | A fictitious service stands in for the participant's real one. They may not apply their real constraints. | `[VERIFY WITH USERS]` | all | Ask them at the start to keep their own team, systems and permissions in mind. Ask afterwards if they did. |
| U5 | Social desirability: staff pick the path that looks more capable or modern, or follow what is suggested. | `[VERIFY WITH USERS]` | all | Compare choice, declared capacity and behaviour. Ask what they would stop doing or need to switch. |
| U6 | The three profile questions prime the later choice. | `[VERIFY WITH USERS]` | all | The open "how would you start" answer is recorded before any path is shown. Compare it with the later choice. |
| U7 | The "Solicitar ayuda" button changes how much help people ask for. A fake request is not real help. | `[VERIFY WITH USERS]` | all | Counts and types per participant. Record facilitator-offered help separately. No rates. |
| U8 | The session fits 45 minutes: interview, six pre-pages, three steps, closing. | `[VERIFY WITH USERS]` | all | Pilot on prep day 2. Drop the sign-in and the "expected help" page first if it overruns. |
| U9 | V1: with both paths side by side, people read the comparison and pick by fit. If they skim and choose by name, the comparison adds nothing. | `[VERIFY WITH USERS]` | V1 | Think-aloud, time on the page, what they quote when explaining the choice. |
| U10 | V2: three questions are enough to point to a useful path, and staff read the recommendation as help, not as an instruction. | `[VERIFY WITH USERS]` | V2 | "Nos recomiendan" against "nos ayuda". Whether the recommended path is chosen and whether the reason cites the recommendation. |
| U11 | V3: people choose a door by how they see their team, not by what they have ("somos técnicos"). | `[VERIFY WITH USERS]` | V3 | Compare the door with the system and team answers. A mismatch is the signal. |
| U12 | V3: without a comparison people do not look at the other door unless they switch. | `[VERIFY WITH USERS]` | V3 | Count switches and ask why they did or did not look. |

### About the institución

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| I1 | The person answering can also decide. In practice permissions, a vendor contract or another area's decision may weigh more than capacity. If so, segmenting by capacity is the wrong cut. | `[VERIFY WITH INSTITUCIÓN]` | all | "What would you need to carry on?" answers, especially approval and provider. |
| I2 | Institutions with their own system can and will expose it through an API. Resistance on ownership grounds and legacy platforms whose vendor holds the source code are known blockers. The prototype cannot test them. | `[VERIFY WITH INSTITUCIÓN]` | all | Interview. Ask who owns the system and who could change it. |
| I3 | A provider, not the institution, often does the integration. The prototype has no separate route for them. | `[VERIFY WITH INSTITUCIÓN]` | all | Recruit at least one if possible. Watch "un proveedor" answers. |
| I4 | "Capacity" is the right way to segment. The service type (informative or transactional), the provider or permissions may matter more. | `[VERIFY WITH INSTITUCIÓN]` | all | Compare the choice with each profile answer. See the reading rule in the test plan. |

### About the platform and OGTIC

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| O1 | OGTIC can build and maintain both a visual configurator and an API/SDK with documentation. Neither exists today. Capacity, cost and maintenance are unconfirmed. | `[VERIFY WITH OGTIC]` | all | Conversation with OGTIC before any decision. This is the decision the experiment informs. |
| O2 | The API, endpoint, fields, SDK package and key shown are invented. The real route for an institution with its own system may be the Plataforma de Interoperabilidad (X-Road) or the State Open Catalogue of APIs. Check what exists before building anything new. (Standard 7) | `[VERIFY WITH OGTIC]` | all | Ask OGTIC what a system-to-system connection would use today. |
| O3 | Staff sign in with GobID or the institución's own SSO. The sign-in is simulated. | `[VERIFY WITH OGTIC]` | all | Confirm with OGTIC. |
| O4 | A channel for asking OGTIC for help exists and has staff. The help button and the "hablar con una persona de OGTIC" options assume one. | `[VERIFY WITH OGTIC]` | all | Ask OGTIC what the channel is, who answers and how fast. |
| O5 | Hosting, TLS, logging without personal data and a pen test before public beta would apply to a real configurator or API. Not assessed. | `[VERIFY WITH OGTIC]` | all | Cyber engineer, before beta. |
| O6 | The V2 rule is invented and unsourced. A real rule needs criteria from OGTIC, and an owner for keeping it right. | `[VERIFY WITH OGTIC]` | V2 | Only if V2 shows signal. |

### About policy and data protection

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| P1 | Deyvison said there is an obligation to publish on gob.do. The scope is unverified. Publishing a ficha, handling requests from gob.do and reusing components are different decisions. The prototype assumes none of them is mandatory. | `[VERIFY WITH POLICY]` | all | Confirm with the competent areas. |
| P2 | Which validations (MAP, legal, content) a service needs before publication is unknown. The "antes de publicar" page asks what the participant expects and states no requirement. | `[VERIFY WITH POLICY]` | all | Confirm with MAP and OGTIC what is validated, by whom and when. |
| P3 | Data protection for what would flow to gob.do through an API (controller and processor roles, Ley 172-13) has not been checked for this experiment. | `[VERIFY WITH POLICY]` | all | Legal check. We have not read the law for this. |

### About the data

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| D1 | No baseline exists for how much help onboarding needs today. "Less help" can only be claimed against an equivalent task done with current resources. | `[VERIFY WITH DATA]` | all | Ask OGTIC for the current instructions and run a short equivalent task if they are available. Otherwise record only the help observed. |
| D2 | With 4–6 participants only counts and examples are reported. No rates. | `[VERIFY WITH DATA]` | all | Test plan, "After the sessions". |
| D3 | The help and switch log lives in the page and is lost on refresh. Nothing is stored. The facilitator's notes and the recording are the record. | `[VERIFY WITH DATA]` | all | Save the log (screenshot or notes) before closing the page. |
| D4 | What counts as an adequate path for a given profile is not agreed. The draft mapping in the test plan is ours. | `[VERIFY WITH DATA]` | all | Agree with OGTIC before the first session. |

### Known gaps

| ID | Gap | Tag | Variants |
|---|---|---|---|
| G1 | Low fidelity. It tests comprehension, choice and first steps only. Technical feasibility needs a later developer test. | `[KNOWN GAP]` | all |
| G2 | The via card, door, mock frame, code block and help dialog are not in the house style. Built from tokens. Code uses the system monospace font (a second family). Candidates for the pattern library. | `[KNOWN GAP]` | all |
| G3 | The prototypes have not been opened in a browser or tested on a phone, a slow connection or with assistive technology. | `[KNOWN GAP]` | all |
| G4 | V3 sits after the profile questions. A real entry page would come first. Limits what V3 says about a real entry. | `[KNOWN GAP]` | V3 |
| G5 | Two types do not cover mixed or provider-led teams. The "Ninguna de las dos" route and the "todavía no puedo elegir" choice exist for them, and their use is data. | `[KNOWN GAP]` | V1, V3 |
| G6 | V2: "no lo sé" in the system or team question gives no recommendation. The service type only adds a note for paid services, and its content is a placeholder. | `[KNOWN GAP]` | V2 |
| G7 | The prototype logs what the participant does, not the help the facilitator offers unprompted. | `[KNOWN GAP]` | all |
| G8 | No separate flow for a provider, a handover between teams, or a second session. | `[KNOWN GAP]` | all |

## Cyber hygiene

- No real personal data, credentials, institutions or services. The key is `EJEMPLO-NO-REAL`; the API host uses the reserved `.invalid` top-level domain; the sign-in email uses `.example`.
- The prototype never sends anything: no forms post, no fetch, no storage, no cookies, no analytics. The only external request is the Poppins stylesheet.
- Asking participants for system names, vendors and capacities is sensitive in itself. Do not record the names of real systems or vendors in shared notes; use codes ("sistema propio con API", "proveedor externo").
- Do not bring or accept real keys, endpoints or screenshots of real systems in the session. If shown, do not record them.
- Placeholders that are unsourced: none of the figures in this file are sourced. The prototype shows no numbers beyond fake references.

## Traceability to the context document

| Context item | Covered by |
|---|---|
| S1 (reuse shared capabilities) | I2, O2 |
| S3 (different needs by capacity and service type) | U2, U11, I4 |
| S5 (lack of digital capacity hinders onboarding) | U1, I1, U7 |
| Decision: offer several ways in? | O1, I4 |
| Decision: which tools should OGTIC build and maintain per path? | O1, O2, O6 |
| Decision: how to segment institutions? | I1, I4, D4 |
| "Un prototipo visual no comprueba la viabilidad técnica de la API" | G1 |
| "Registrar la decisión antes de enseñar la intervención" | U6 |
| "Si no están disponibles, registrar solo la ayuda observada" | D1, G7 |
