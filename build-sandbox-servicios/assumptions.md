---
created_by: claude-sonnet-5-5
created_date: 2026-12-21
epistemic_status: draft
---

# Assumptions – Experimento 4, sandbox para explorar y probar servicios

Consolidated across the two prototypes. Each prototype's panel carries most of these in shorter form (the count is on the button). This file is the master. Tags: `[VERIFY WITH USERS]`, `[VERIFY WITH INSTITUCIÓN]`, `[VERIFY WITH OGTIC]`, `[VERIFY WITH POLICY]`, `[VERIFY WITH DATA]`, `[KNOWN GAP]`.

Source: the E4 canvas and section 4 of `gob-do-contexto-y-experimentos.md`. No cyber-engineer flags exist for E4 yet; the security items below are the build's own and need review. We have not checked any legal reference, and none is cited.

## Seeded cases (all invented)

Each case has two requisitos, one notification and one seeded inconsistency between the description and the notification. The participant is never told. There is no checklist, because a checklist primes.

| Case | Service (invented) | Requisito 1 | Requisito 2 | Notification | Seeded inconsistency |
|---|---|---|---|---|---|
| A | Autorización para feria comunitaria (ejemplo) | Cédula, via GobID lookup | Carta de la junta de vecinos, upload | "Le responderemos en 10 días laborables." | The description says **5** días laborables. The message says **10**. |
| B | Registro de club deportivo de barrio (ejemplo) | Cédula, via GobID lookup | Acta de la reunión donde se fundó el club, upload | "…comprobaremos los **tres** requisitos que cumplió." | The service has **two** requisitos. |

The two cases share structure but not the type of mismatch, so that spotting A does not tell a person where to look in B. Equivalence in difficulty is untested.

The institution, its services, the requisitos, the plazos and the costs are invented. They are not requirements of any real service, and nothing says what a real service must ask for. The plazos are marked ESTIMACIÓN ILUSTRATIVA and have no source.

## Not seeded

Information that is pending (empty fields, «No lo sé») comes from what the participant does. The starting state of both cases flags nothing as pending. This is deliberate: it tests whether people find a problem the tool does not point at. It also means the pending list can show "nothing pending" next to a service that has a problem.

## Assumptions

### About the users

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| U1 | A sandbox mostly attracts technical profiles (the research lead's concern). Non-technical profiles are included on purpose. If only technical people can use it unaided, narrow the audience or redesign. | `[VERIFY WITH USERS]` | all | Role on the profile page, help asked and offered, tasks done alone, per profile |
| U2 | Staff can imagine one of their services and describe it unprepared, in a minute or two. | `[VERIFY WITH USERS]` | all | "Cómo imagina su servicio" page and what they say |
| U3 | Self-rated clarity (1–5) before and after is weak, declared evidence. It must be read next to what the person did and said. | `[VERIFY WITH USERS]` | all | Compare with observed tasks, never alone |
| U4 | Staff will say yes to a tool from gob.do (social desirability). | `[VERIFY WITH USERS]` | all | Ask what they would do next, who they would involve, when they would ask for help |
| U5 | Terms such as "vista previa", "requisito", "notificación" and "componente compartido" are understood by non-technical staff. (Standard 4) | `[VERIFY WITH USERS]` | all | Questions about words, misreadings |
| U6 | P1 hypothesis: configuring and previewing live helps staff identify more dependencies and errors than a static description. | `[VERIFY WITH USERS]` | P1 vs P2 | Counts in `test-plan.md`, as examples |
| U7 | The seeded inconsistency is noticeable without being named. | `[VERIFY WITH USERS]` | all | Found unprompted vs not found |
| U8 | Crossover: the second condition benefits from the first (learning), whatever the order. Alternating order and case reduces confusion but does not remove carry-over. | `[VERIFY WITH USERS]` | all | Compare first-condition results across profiles before looking at pairs |
| U9 | Cases A and B are equally hard. | `[VERIFY WITH USERS]` | all | Pilot, then compare unprompted detection across cases |
| U10 | Saying what they would change in writing (P2) differs from doing it (P1). That gap is part of the result, not a defect. | `[VERIFY WITH USERS]` | P1 vs P2 | Read "cambio" answers beside the change count |
| U11 | The session (30–45 min) fits both conditions plus profile and "before" questions. | `[VERIFY WITH USERS]` | all | Pilot. Fallback in `test-plan.md` |

### About the institución

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| I1 | Institutions want to prepare their services themselves before asking OGTIC. Willingness, capacity and usefulness are three different things. | `[VERIFY WITH INSTITUCIÓN]` | all | Record separately: what they say they want, what they did unaided, what they use later |
| I2 | Staff who would use a sandbox have the authority to decide content and configuration. The real blocker may be approvals. | `[VERIFY WITH INSTITUCIÓN]` | all | "Qué necesitaría de otras áreas", interview question about who decides |
| I3 | Institutions with their own portal see a reason to use a gob.do sandbox. | `[VERIFY WITH INSTITUCIÓN]` | all | "Sistema propio" answer plus the "momento" page; ask what they would gain |
| I4 | Staff distinguish a lack of knowledge, a lack of people, a lack of authority and a real restriction. We cannot tell which from a 45-minute session. | `[VERIFY WITH INSTITUCIÓN]` | all | Probe each one when a blocker is named; record which it is |

### About the platform

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| O1 | A real sandbox would reuse the E3 configurator. Whether it exists or will is not confirmed. | `[VERIFY WITH OGTIC]` | all | Ask OGTIC |
| O2 | Shared components named in the prototype (GobID cédula lookup, document upload) could be added by institutions without OGTIC. **The names are illustrative.** Availability and maturity are not verified. | `[VERIFY WITH OGTIC]` | all | Ask OGTIC which exist, for whom, with what effort |
| O3 | The preview matches what citizens would see in production. Unknown. A visual preview does not prove technical or integration viability. | `[VERIFY WITH OGTIC]` | all | Compare with a real service page |
| O4 | Staff sign in with GobID or the institución's own SSO. The sign-in is simulated and checks nothing. | `[VERIFY WITH OGTIC]` | all | Ask OGTIC |
| O5 | A real sandbox would hold draft service content and staff accounts. Hosting, access, retention, and who can see another institución's drafts are undecided. | `[VERIFY WITH OGTIC]` | all | Before any build beyond alpha |

### About policy

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| P1 | Deyvison said there is an obligation to publish on gob.do. The scope is unverified. Publishing a page, processing requests from gob.do and reusing components are different decisions. Nothing in the prototype states or implies a legal obligation. | `[VERIFY WITH POLICY]` | all | Confirm with the competent areas |
| P2 | Which administrative and legal validations a service needs before publication, who does them and when, is unconfirmed with MAP and OGTIC. The prototype says only that it does not know. | `[VERIFY WITH POLICY]` | all | Ask MAP and OGTIC. Do not present any prerequisite as required |
| P3 | Staff accounts and what staff type are personal data. The data-protection basis for a real sandbox has not been checked, and no cyber review exists. | `[VERIFY WITH POLICY]` | all | Ask the cyber engineer for flags before alpha is shown outside the team |

### About the data

| ID | Assumption | Tag | Variants | How to check |
|---|---|---|---|---|
| D1 | All content is invented. Plazos are marked ESTIMACIÓN ILUSTRATIVA and are **unsourced placeholders**. | `[VERIFY WITH DATA]` | all | Never quote them as findings |
| D2 | No baseline exists for time to publish a service, number of OGTIC sessions or help requested today. None is claimed. Reduction of help can only be compared between P1 and P2, or with a real task if one is available. | `[VERIFY WITH DATA]` | all | Record help observed; compare only with an equivalent task |

### Known gaps

| ID | Gap | Tag | Variants |
|---|---|---|---|
| G1 | The pending list flags only empty fields and «No lo sé». It does not detect the seeded inconsistency, by design. An automatic consistency check is a candidate variant. | `[KNOWN GAP]` | P1, P2 |
| G2 | The tabs, config form, preview frame, example flag and read-only description list are not in the house style. Built from tokens. Candidates for the pattern library. | `[KNOWN GAP]` | all |
| G3 | No side-by-side configure and preview on wide screens. | `[KNOWN GAP]` | P1 |
| G4 | P1 has a live pending tab. P2 has a static box with the same starting result. That difference is a confound. | `[KNOWN GAP]` | P1, P2 |
| G5 | Not opened in a browser, on a phone, on a slow connection or with assistive technology. JavaScript not executed. | `[KNOWN GAP]` | all |
| G6 | Case equivalence not piloted. | `[KNOWN GAP]` | all |
| G7 | State is in memory. The two files do not share answers in a two-condition session. Merge by hand. | `[KNOWN GAP]` | all |

## Cyber hygiene

- No real data anywhere. The institution, service, e-mail (`participante@ejemplo.example`) and reference number are invented and labelled FICTICIO.
- The sign-in is a labelled fake. It checks nothing. The page says not to type real data.
- Participants are asked not to write data about people. Facilitators must not accept real figures or documents. If a participant brings a real case, do not record personal data.
- Nothing is stored or sent. There are no cookies, no network calls apart from the Poppins font, and no analytics.
- Placeholders without a source are flagged: plazos (D1). No amounts, retention periods or legal citations are used.
- Facilitator notes and recordings follow the E1 rules: store securely, share by participant code and role, not by name.
- No cyber review of E4 has happened (P3).
