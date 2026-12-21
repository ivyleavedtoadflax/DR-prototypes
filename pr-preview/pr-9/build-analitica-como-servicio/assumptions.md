---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Assumptions – Experimento 1, analítica como servicio

Consolidated across the three prototypes. Each prototype's assumptions panel carries most of these, in shorter form (the count is on the button). This file is the master: D5, D6 and P7 are only here. Tags: `[VERIFY WITH USERS]`, `[VERIFY WITH INSTITUCIÓN]`, `[VERIFY WITH OGTIC]`, `[VERIFY WITH POLICY]`, `[VERIFY WITH DATA]`, `[KNOWN GAP]`.

Sources: the service-designer review, the cyber-engineer flags, and the E1 canvas in the context document. Where a figure or legal reference comes from the cyber flags and has not been independently checked, it says so.

## Intentional probe

**Recommendation R5 is deliberately weak.** It says "Aumentar personal y capacidad para el pico de diciembre" and reads the +15 % December peak as a capacity problem. The peak is seasonal (licence expiries), so there is no problem to fix. It is presented with the same format, evidence line and reviewer line as the four sound recommendations. In V2 and V3 we want to see whether staff question it or accept it. It is not in V1. Score each session as: challenged unprompted / challenged when asked / accepted / chose it as first priority.

The decoy itself (the December peak on the dashboard) also appears in all three variants, as problem option "Subieron las solicitudes en diciembre". In V1 it tests whether staff read seasonality unaided.

## Seeded data (all invented)

| # | Planted finding | Where it shows | What it tests |
|---|---|---|---|
| 1 | 38 % drop-off at "Subir certificado médico" (3.468 of 9.126). 61 % of those exits followed a file rejection. | Puntos de abandono | Do staff find it? Do they state the cause as fact or as a hypothesis? The panel says it shows where, not why. |
| 2 | 1.240 Taína queries a month (20 % of 6.200) on "¿Dónde me hago el examen médico?" | Consultas frecuentes a Taína | Do they link it to missing information? Do they link 1 and 2? |
| 3 | −22 % requests in Elías Piña and Pedernales over two weeks, with zero incidents reported there | Volumen (provinces), Incidencias | Do they notice a drop with no complaint? Do they say what they would check first? |
| 4 | 310 incidents "pagué y el estado no se actualiza", 7 days on average. Involves the pasarela de pagos del Estado and INTRANT. | Incidencias | Do they see it is outside INTRANT's authority? Does the authority question show it? |
| 5 | Decoy: +15 % in December (11.270 vs about 9.780 average). Seasonal. | Volumen (monthly) | Do they flag it as a problem? |

All numbers are invented. None comes from a real service.

## Assumptions

### About the users

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| U1 | Responsables de servicios, calidad, planificación and transformación digital staff are the right first audience, and would open this each week (not directors). | `[VERIFY WITH USERS]` | all | Recruitment profile, interview Q5, Q8 |
| U2 | Staff learn about service problems mostly through complaints and anecdote, not data. | `[VERIFY WITH USERS]` | all | Interview Q1–Q3, "how do you learn" page |
| U3 | A simulated INTRANT service is realistic enough to react to. Fake data may seem not credible. | `[VERIFY WITH USERS]` | all | DATOS FICTICIOS on every chart, facilitator says so aloud, ask "would you believe this in real life?" |
| U4 | Terms such as "puntos de abandono", "incidencias", "consultas a Taína" are understood. (Standard 4) | `[VERIFY WITH USERS]` | all | Watch for questions and misreadings (e.g. reading 38 % as a share of all applicants) |
| U5 | Staff will say yes to a tool from gob.do (social desirability). The 1–5 score alone is weak. | `[VERIFY WITH USERS]` | all | "What would you stop doing?" question, quotes, what they would give up |
| U6 | The problem checklist words each observation neutrally but still primes people. | `[VERIFY WITH USERS]` | all | Record unprompted findings (think-aloud) before the checklist page |
| U7 | Staff read "what happened before they left" as a cause. | `[VERIFY WITH USERS]` | all | Note who says "the cause is…" vs "it might be… I would check…" |
| U8 | The extra questions (one week, verify, authority) fit in 35–45 minutes with the exploration. | `[VERIFY WITH USERS]` | all | Pilot with a colleague on prep day 2. Drop the sign-in and analytics pages first if it overruns. |
| U9 | V1: data alone is enough to find the planted problems and reach a priority. If staff miss 1–4, the value is in interpretation. | `[VERIFY WITH USERS]` | V1 | Problems found, unprompted vs after checklist |
| U10 | V2: recommendations beside the data help staff justify a priority, but may stop them reading the data (anchoring). | `[VERIFY WITH USERS]` | V2 | Which evidence they cite aloud |
| U11 | V3: recording a decision first, then re-ranking after the reveal, measures change in prioritisation. Order cannot be counterbalanced, so a change mixes value, anchoring and a demand effect ("I should change"). | `[VERIFY WITH USERS]` | V3 | "What changed and why" answer, change count, quotes |
| U12 | Staff read recommendations as either the institución's own analysis or as gob.do telling them what to do. | `[VERIFY WITH USERS]` | V2, V3 | Listen for "they tell us" vs "it helps us" |

### About the institución

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| I1 | Institutions will let gob.do see step-level drop-off, Taína queries and incident reports for their services. Ownership resistance is a known pattern. | `[VERIFY WITH INSTITUCIÓN]` | all | Interview, ask who owns the data today |
| I2 | Institutions on their own platforms will send telemetry to gob.do only with citizen consent (plain-Spanish notice) and no persistent identifiers. Their notices may not cover this. | `[VERIFY WITH INSTITUCIÓN]` | all | Ask what their current notice says |
| I3 | Staff have the authority and capacity to act on what the dashboard shows. Finding 4 sits between institutions and outside INTRANT's authority. | `[VERIFY WITH INSTITUCIÓN]` | all | Authority and time questions, "who would you involve?" |
| I4 | Institutions with and without their own analytics both find the panel useful. The sample may hold too few of either. | `[VERIFY WITH INSTITUCIÓN]` | all | "Analítica propia" question, compare counts and examples |

### About the platform

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| O1 | Staff sign in with GobID or the institución's own SSO. Access is role-based, least-privilege, scoped per institución and audited. Which sign-in is allowed for staff is open. The prototype sign-in is simulated. | `[VERIFY WITH OGTIC]` | all | Cyber flag 6. Confirm with OGTIC |
| O2 | Hosting, TLS 1.3, encryption at rest, logging without PII and a pen test before public beta meet NORTIC A7. Hosting location of institución telemetry is unconfirmed. | `[VERIFY WITH OGTIC]` | all | Cyber flag 12. Confirm with OGTIC |
| O3 | Step-level analytics and Taína query data exist, or can be captured, for services in the gob.do portal and on institutions' own platforms. | `[VERIFY WITH OGTIC]` | all | Platform audit before beta |
| O4 | Rules that generate recommendations can be approved, versioned and audited. No such process exists. | `[VERIFY WITH OGTIC]` | V2, V3 | Cyber flag 11. Ask OGTIC who would own the rule set |

### About policy and data protection

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| P1 | gob.do is encargado (processor) and each institución is responsable (controller) of its own service data. No written data-processing agreement exists. | `[VERIFY WITH POLICY]` | all | Cyber flag 1 |
| P2 | Incident reports naming a staff member are personal data of that person too and need a route to correction or removal. | `[VERIFY WITH POLICY]` | all | Cyber flag 5 |
| P3 | No cross-institution visibility. Benchmarks use anonymised aggregates only. Any OGTIC cross-institution role is approved separately. | `[VERIFY WITH POLICY]` | all | Cyber flag 7 |
| P4 | Retention: raw free text is short-lived and aggregates are kept longer. **The 90-day figure is an unsourced placeholder.** No retention schedule exists per institución. | `[VERIFY WITH POLICY]` | all | Cyber flag 10. Needs a policy decision, not a test |
| P5 | Each recommendation shows data used, rule, date and a named human reviewer. Automated recommendations need approved rules and human review where rights are affected. The cyber review cites Decreto 384-26, art. 15; **we have not checked that reference.** | `[VERIFY WITH POLICY]` | V2, V3 | Cyber flag 11. Legal check of the decree |
| P6 | **Open question, not a finding:** does Ley 107-13 bear on how gob.do analyses service performance or issues recommendations? It does not appear in the cyber flags. Kept here only as a question to put to policy. | `[VERIFY WITH POLICY]` | all | Ask policy. Delete if irrelevant |
| P7 | Ley 172-13 (personal data) is the basis the cyber flags use for controller, processor and breach duties. We have not independently read it for this experiment. | `[VERIFY WITH POLICY]` | all | Legal check |

### About the data

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| D1 | The dashboard shows aggregates only, with small counts hidden below a minimum cell size. **The n ≥ 10 figure is an unsourced placeholder**, not a tested k-anonymity value. The prototype shows exact numbers. | `[VERIFY WITH DATA]` | all | Cyber flag 3. Statistical disclosure advice |
| D2 | Hiding counts below the threshold would also hide the evidence for finding 3 (no incidents in Elías Piña and Pedernales). We need a safe way to show "none reported". | `[VERIFY WITH DATA]` | all | Design decision before beta |
| D3 | Taína queries and incident texts contain PII in free text. Redaction before storage is assumed, but its recall is untested. Staff see themes and redacted excerpts only. | `[VERIFY WITH DATA]` | all | Cyber flag 4. Measure redaction recall on a sample |
| D4 | Drop-off is collected without a cédula or GobID link and without session-level linking, otherwise analytics becomes profiling. | `[VERIFY WITH DATA]` | all | Cyber flag 9 |
| D5 | The December peak is seasonal (licence expiries). The prototype assumes this and one year of data cannot prove it. | `[VERIFY WITH DATA]` | all | Multi-year volumes in a real service |
| D6 | Real data would give signals as clean as the seeded findings. It probably would not. | `[VERIFY WITH DATA]` | all | Pilot on one real service |

### Known gaps

| ID | Gap | Tag | Variants |
|---|---|---|---|
| G1 | Breach handling. Ley 172-13 has no independent authority to notify, so we rely on our own runbook plus CNCS/CSIRT-RD. Who tells citizens, gob.do or the institución, is undecided. (Cyber flag 2) | `[KNOWN GAP]` | all |
| G2 | Tabs, bar list and recommendation card are not in the house style. Built from tokens. Candidates for the pattern library. No export, date filter or drill-down. | `[KNOWN GAP]` | all |
| G3 | V1 shows no recommendations, by design. | `[KNOWN GAP]` | V1 |
| G4 | Side-by-side data and recommendations (900 px and up, stacked on phones) is new. The context document asks for recommendations as a separate second view; V2 tests the integrated alternative. | `[KNOWN GAP]` | V2 |
| G5 | In V3 the "before" answers are locked once the recommendations appear. A participant who goes back can still see them and may feel they can change them. | `[KNOWN GAP]` | V3 |
| G6 | The prototypes have not been opened in a browser or tested on a phone, a slow connection, or with assistive technology. | `[KNOWN GAP]` | all |

## Cyber-flag traceability

| Cyber flag | Covered by |
|---|---|
| 1 Controller and processor | P1 |
| 2 No independent notification authority | G1 |
| 3 Aggregates, minimum cell size | D1, D2 |
| 4 PII in Taína and incident text | D3 |
| 5 Staff named in incident reports | P2 |
| 6 Role-based access, GobID or SSO | O1 |
| 7 No cross-institution visibility | P3 |
| 8 Telemetry from institutions' own platforms | I2 |
| 9 No cédula or GobID linking of drop-off | D4 |
| 10 Retention | P4 |
| 11 Recommendation provenance, human review | P5, O4 |
| 12 Hosting and NORTIC A7 | O2 |
