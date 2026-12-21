---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Assumptions – Experimento 5, diagnóstico y recorrido de incorporación

Consolidated across the three prototypes. Each prototype's assumptions panel carries these in shorter form (the count is on the button). This file is the master. Tags: `[VERIFY WITH USERS]`, `[VERIFY WITH INSTITUCIÓN]`, `[VERIFY WITH OGTIC]`, `[VERIFY WITH POLICY]`, `[VERIFY WITH DATA]`, `[KNOWN GAP]`.

Source: the E5 canvas and section 4 of the context document. No legal reference is cited anywhere in the prototypes, and none has been checked.

## What is deliberately weak or invented

- **The scoring rule** that picks a support level is invented. Points: no one with assigned time (+1), no technical staff or provider (+1), no management system (+1), "No lo sé" answers (+1 each, up to 2), no experience with gob.do yet (+1), own system plus own technical staff (−1). Level 1 at 0–1 points, level 2 at 2–3, level 3 at 4 or more. **The thresholds are an unsourced placeholder.**
- **The three support options** (por su cuenta, orientación de un especialista, acompañamiento cercano) are illustrative. OGTIC has not said it offers them.
- **The roadmap steps** (describe the service on one page, OGTIC hosting a step for an institución with no system, ask the supplier who holds the code, ask for a live test) are my wording of reasonable advice. None comes from an OGTIC process.
- **The general guide** (six steps, seven things to have clear) is invented for the test and flagged on the page.
- **The V3 explanations and help questions** are invented and need OGTIC and content review.
- **The supporting-document question** (norma, resolución, reglamento) is asked as information only. The page says it is to be confirmed with MAP and is not yet a requirement. If MAP confirms nothing is needed, remove the question.

## Assumptions

### About the users

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| U1 | People who onboard or digitalise services (not directors) are the right audience, with a spread of experience: never started, interrupted attempt, completed. At least one team without technical staff. | `[VERIFY WITH USERS]` | all | Recruitment profile, "experiencia" page |
| U2 | Participants can pick a real service and say how they would start today before seeing anything. | `[VERIFY WITH USERS]` | all | "hoy" page and interview Q1–Q2 |
| U3 | Terms such as "digitalización", "sistema de gestión", "API", "validaciones" are understood without help. | `[VERIFY WITH USERS]` | all | Questions asked, help given by the facilitator (logged) |
| U4 | "No lo sé" is chosen honestly and not avoided to look competent. | `[VERIFY WITH USERS]` | V1, V3 | Count of "No lo sé", compare with what they say aloud |
| U5 | Declared clarity (1–5) tells us little. What counts is what they can state they can do, what is missing and where they would ask, checked against the specialist. | `[VERIFY WITH USERS]` | all | Facilitator sheet |
| U6 | The session fits 30–45 minutes. | `[VERIFY WITH USERS]` | all | Pilot. Drop sign-in and experience pages first |
| U7 | V1: with no explanations, people guess, stall or choose "No lo sé". | `[VERIFY WITH USERS]` | V1 | Log every request for help |
| U8 | V1 and V3: the guide always comes first, so a better plan after the roadmap may be a practice effect and not personalisation. | `[VERIFY WITH USERS]` | V1, V3 | Read "what would you do differently and why", not only the change |
| U9 | V2: the control group is a different group, so the contrast is anecdotal with 4–6 people. | `[VERIFY WITH USERS]` | V2 | Report as examples |
| U10 | V3: explanations may read as "the right answer" and push people to claim what they do not know. | `[VERIFY WITH USERS]` | V3 | Compare "No lo sé" and specialist match against V1 |
| U11 | V3: the help question may lead the answer. | `[VERIFY WITH USERS]` | V3 | Compare the help answer with the specialist's view |

### About the institución

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| I1 | One person can answer for the service without consulting colleagues. Their answers may be one view, not the institución's. | `[VERIFY WITH INSTITUCIÓN]` | all | Ask who they would have to consult |
| I2 | Staff accept a suggested support level without reading it as a judgement of their capacity. | `[VERIFY WITH INSTITUCIÓN]` | V1, V3 | Reaction to the support box |
| I3 | Institutions with their own system have the authority to open it to a connection. Ownership resistance and vendor-held source code are known patterns. | `[VERIFY WITH INSTITUCIÓN]` | V1, V3 | Reaction to the "sistema propio" and "proveedor" steps |

### About the platform and OGTIC

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| O1 | OGTIC offers the three support options. Unconfirmed. | `[VERIFY WITH OGTIC]` | V1, V3 | Ask OGTIC what it can sustain |
| O2 | A specialist would turn answers into steps and a support level in a similar way to the rules here. | `[VERIFY WITH OGTIC]` | V1, V3 | Specialist comparison (test plan) |
| O3 | OGTIC could host a step for an institución with no system. Shown as "por confirmar". | `[VERIFY WITH OGTIC]` | V1, V3 | Ask OGTIC |
| O4 | The data dependencies named (cédula via JCE and GobID, RNC via DGII, INTRANT records, pasarela de pagos del Estado) are available to every service. Availability per institución is unconfirmed. Ask for a live endpoint or a signed convenio, not a certificate. | `[VERIFY WITH OGTIC]` | V1, V3 | Ask OGTIC per case |
| O5 | Staff sign in with GobID or an institutional SSO. Which one is allowed for staff is open. The sign-in is simulated. | `[VERIFY WITH OGTIC]` | all | Ask OGTIC and the cyber engineer |
| O6 | V3: assistance may hide the knowledge gap OGTIC needs to see. | `[VERIFY WITH OGTIC]` | V3 | Specialist view on help vs "No lo sé" |

### About policy

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| P1 | Any legal prerequisite for a service (a norma, resolución or reglamento backing it) must be confirmed with MAP before it is called mandatory. The prototypes show it only as "por confirmar con el MAP". | `[VERIFY WITH POLICY]` | all | Ask MAP |
| P2 | In a real version, who sees an institución's self-assessment (OGTIC only, leadership, other institutions) is a policy decision. A gap profile is sensitive. | `[VERIFY WITH POLICY]` | V1, V3 | Policy decision before beta |
| P3 | Staff email and role are personal data of the staff member. The prototypes store nothing. A real version needs a data-protection check. No legal reference has been checked here. | `[VERIFY WITH POLICY]` | all | Cyber engineer and policy |

### About the data

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| D1 | Seven questions are the minimum information needed to recommend a route. Unknown. | `[VERIFY WITH DATA]` | V1, V3 | Which answers changed the specialist's judgement |
| D2 | The score thresholds are an **unsourced placeholder**. | `[VERIFY WITH DATA]` | V1, V3 | Tune only against specialist judgement |
| D3 | Participants type real service names. Free text may hold personal or internal data despite the warning. | `[VERIFY WITH DATA]` | all | Notes by participant code. Do not keep the page text |

### Known gaps

| ID | Gap | Tag | Variants |
|---|---|---|---|
| G1 | None of the prototypes has been opened in a browser, or tested on a phone, a slow connection or with assistive technology. | `[KNOWN GAP]` | all |
| G2 | The roadmap card list and the exclusive "No lo sé" checkbox are not in the house style. Built from tokens. Candidate patterns. | `[KNOWN GAP]` | V1, V3 |
| G3 | The roadmap has no timings, costs or effort. None exist. | `[KNOWN GAP]` | V1, V3 |
| G4 | After the roadmap appears, a participant can go back and edit the guide plan. The "before" answers are not locked. | `[KNOWN GAP]` | V1, V3 |
| G5 | The automated technical assessment and the chatbot, named in the canvas as later variants, are not built. | `[KNOWN GAP]` | all |
| G6 | Answers are in memory only. A refresh restarts the session. | `[KNOWN GAP]` | all |
