# Exercise 07 — Credentials Portfolio Planner — Reference Solution

## 1. Solution overview

This is a **career-planning + practitioner-literacy exercise**.
The learner builds a **credentials portfolio plan** — a
personal, evidence-backed plan for which professional
privacy / AI-governance credentials to pursue over a 24–36 month
horizon, in what order, and why. The portfolio plan is not a
training wishlist; it is an operating document that connects
credentials to concrete practitioner outcomes (role scope,
decision rights, interview defensibility, employer-paid uplift).

The purpose is to help the AI privacy engineer (or aspiring
one) distinguish credentials that signal durable competence from
credentials that signal attendance. The planner is explicit
about trade-offs: cost, time, prerequisites, regional
recognition, employer-reimbursable likelihood, and recertification
burden.

Scope note: the portfolio is for a single practitioner. The
organisation-level credentialing programme (which credentials
the employer prefers, who reimburses, cohort training) is out
of scope; the plan is personal but takes the organisation into
account.

The assessable output is five artefacts:

1. **A credentials landscape map** (§2.2) — the relevant
   credentials for AI privacy engineering, grouped.
2. **A personal portfolio plan** (§2.3) — the practitioner's
   24–36 month sequence with rationale.
3. **A decision rationale** (§2.4) — why these credentials in
   this order, not alternates.
4. **A rubric** (§2.5) for evaluating a submitted plan.
5. **A worked example** (§2.6) for one practitioner archetype.

Factual-claim caveat: specific exam difficulty, pass rates,
and employer reimbursement patterns vary over time and across
employers. Where a specific fact (passing rate, exam cost at a
specific date) cannot be verified against the certifying body's
current publication, the plan flags it with an inline reviewer
note so the reviewer confirms the figure against the current
published page before relying on it.

## 2. Worked answer

### 2.1 How to read this exercise

A credential is a signal. The question "which credential should
I pursue?" collapses into four underlying questions:

- **What role does the credential prepare me for?** Not every
  credential maps to AI privacy engineering. A CISSP signals
  broad security competence; a CIPP/E signals EU-privacy
  regulatory literacy; a Fellow of Information Privacy (FIP)
  signals IAPP-ecosystem seniority; an ISO 42001 Lead
  Implementer signals AIMS-practitioner competence.
- **What does it unlock?** Role scope, pay band, interview
  defensibility, reimbursement eligibility, DPO-role
  eligibility in jurisdictions that regulate it (e.g., France,
  Germany for some roles).
- **What does it cost?** Exam fee, prep time, recertification.
  Cost is not only money.
- **What is its half-life?** Credentials age at different
  rates. An ISO 42001 Lead Implementer in 2025 is more
  valuable than it will be in 2035 when the field is mature.
  A CIPP/E ages slowly because EU privacy law moves slowly.

The portfolio plan sequences credentials so each one unlocks
the next (prerequisite chain), fits budget, matches role, and
ages gracefully.

### 2.2 Credentials landscape map

Credentials relevant to AI privacy engineering, grouped. The
learner inherits this map and tailors the portfolio in §2.3.

#### 2.2.1 Privacy credentials (regulation + practice)

| Credential | Body | Primary signal | Rough prep | Recert | Notes |
|---|---|---|---|---|---|
| CIPP/E | IAPP | EU privacy regulation literacy | 60–120h | CPE-based | Baseline for EU-privacy practitioners |
| CIPP/US | IAPP | US privacy-law literacy | 60–120h | CPE-based | Baseline for US-privacy practitioners |
| CIPP/A, CIPP/C | IAPP | Asia-Pacific / Canada | 40–80h | CPE-based | Regional |
| CIPM | IAPP | Privacy-program management | 60–100h | CPE-based | Complements CIPP for program roles |
| CIPT | IAPP | Privacy technology / engineering | 60–100h | CPE-based | Most relevant to engineers |
| FIP | IAPP | IAPP-ecosystem seniority (meta-credential) | n/a — requires combos | n/a | Signals maturity more than skill |
| PbD Ambassador / Expert | IAPP | Privacy-by-Design familiarity | n/a | n/a | Lower signal, community-oriented |

#### 2.2.2 AI-governance credentials

| Credential | Body | Primary signal | Rough prep | Recert | Notes |
|---|---|---|---|---|---|
| AIGP (AI Governance Professional) | IAPP | AI-governance frameworks literacy | 60–100h | CPE-based | The emerging AI-governance baseline |
| ISO/IEC 42001 Lead Implementer | PECB / BSI / etc. | AIMS implementer competence | 40–60h | 3y renewal | Practitioner-oriented |
| ISO/IEC 42001 Lead Auditor | PECB / BSI / etc. | AIMS audit competence | 40–60h | 3y renewal | For audit-track practitioners |

#### 2.2.3 Security credentials (that privacy engineers often also hold)

| Credential | Body | Primary signal | Rough prep | Recert | Notes |
|---|---|---|---|---|---|
| CISSP | (ISC)² | Broad security | 150–300h | CPE-based | Often required adjacent |
| CCSP | (ISC)² | Cloud security | 100–200h | CPE-based | Cloud-native privacy engineers |
| GIAC GCPN (privacy) | SANS | Privacy-focused IT | 80–160h | 4y | Deep hands-on |
| GIAC GML (ML security) | SANS | ML-security | 80–160h | 4y | ML-security adjacent |
| ISO/IEC 27001 Lead Implementer / Auditor | PECB / BSI / etc. | ISMS competence | 40–60h | 3y renewal | Adjacent for 27701 work |

#### 2.2.4 Sector-specific credentials

| Credential | Body | Primary signal | Rough prep | Recert | Notes |
|---|---|---|---|---|---|
| HCISPP | (ISC)² | Healthcare privacy | 100–150h | CPE-based | HIPAA / HITECH roles |
| CHPS | AHIMA | US health-records privacy | 60–120h | CPE-based | Clinical/operational |

#### 2.2.5 Adjacent / meta-skills (not credentials but portfolio-relevant)

- ISO/IEC 27001 Internal Auditor workshop.
- Legal-literacy short courses (e.g., GDPR masterclass via
  bar associations or university extension programs).
- Statistics / differential-privacy short courses.
- Human-rights-impact-assessment training.

### 2.3 Personal portfolio plan — template

```markdown
# Credentials Portfolio Plan — <name> — 2026-Q1 → 2028-Q4

## 1. Current state
- Role: <AI Privacy Engineer / Senior / Staff / Lead>
- Current credentials: <list>
- Years in privacy / AI / security: <n>
- Current employer policy: reimburses <x> credentials / year
  up to <$y>
- Regional context: <EU / US / APAC / global>

## 2. Target state (36 months)
- Target role: <e.g., Staff AI Privacy Engineer with
  authority to chair PRB for AI-privacy scope>
- Required credentials for target role (from employer job
  posting or internal RACI): <list>
- Nice-to-have credentials: <list>

## 3. Portfolio sequence
| Priority | Credential | Target start | Target complete | Prep (hrs) | Cost (exam + prep) | Prereqs | Why now |
|---|---|---|---|---|---|---|---|
| 1 | <cred> | 2026-Q1 | 2026-Q2 | 100 | $900 | — | <rationale> |
| 2 | <cred> | 2026-Q3 | 2026-Q4 | 60 | $700 | #1 | <rationale> |
| 3 | <cred> | 2027-Q2 | 2027-Q3 | 80 | $1,200 | #2 | <rationale> |
| 4 | <cred> | 2028-Q1 | 2028-Q2 | 150 | $2,000 | — | <rationale> |

## 4. Not-pursuing rationale (deliberately declined)
| Credential | Reason |
|---|---|
| <cred> | Rationale: cost/benefit / redundant with #2 / not aligned with role |

## 5. Recertification and CPE
| Credential | Renewal cadence | CPE / renewal strategy |
|---|---|---|
| <cred> | <cadence> | <plan> |

## 6. Risk & contingency
- What if employer reimbursement shifts?
- What if a credential changes in scope (e.g., AIGP exam
  blueprint revised)?
- What if role targets change?

## 7. Signals I am tracking (not the credential — the
underlying skill)
- Can I defend a DPIA from a regulator's cross-examination?
- Can I lead an incident drill end to end?
- Can I lead an AIMS internal audit for a single system?
- Can I author a pre-read for the PRB that the chair
  accepts without revision?

## 8. Annual review
- Date: 2026-12-15 (and annually thereafter).
- Who: self + manager + a mentor outside the employer.
- Output: revised plan with dates and dispositions.
```

### 2.4 Decision rationale — selecting credentials

A plan is defensible only if the rationale is explicit. For
each priority row, articulate:

- **Role fit.** Which decision-right or scope does this
  credential enable? (Example: the ISO/IEC 42001 Lead
  Implementer is prerequisite-adjacent for the AI governance
  lead role; the CIPT is the credential most AI privacy
  engineer job postings call out.)
- **Timing.** Why now, not later. Age-dependent signals
  (e.g., early-adopter AIGP) have higher short-term value
  than steady-state credentials.
- **Prerequisite chain.** Credential B benefits if A is done
  first (e.g., CIPP/E is generally easier if 27001-adjacent
  work is familiar).
- **Cost-benefit.** Explicit money and hours. If one
  credential takes 150h and another 60h for a similar
  signal, prefer the shorter.
- **Employer-policy fit.** Pursue reimbursable credentials
  first if the employer caps reimbursement.
- **Regional recognition.** A Lead Implementer certificate
  from PECB is recognised globally, but employer / regulator
  recognition varies.
- **Half-life.** AIGP is new; its signal is strong now and
  will normalise. CIPP/E has a long half-life.

Common non-pursue rationales:

- **Too general.** CISSP overlaps with privacy engineering
  but does not specialise in privacy; pursue only if role
  benefits (e.g., security-aligned privacy work).
- **Redundant.** CIPP/E + CIPP/US together are heavier than
  CIPP/E + CIPM for a program role; pick based on role.
- **Vendor-adjacent.** Vendor-platform certifications
  (e.g., cloud-provider privacy certifications) have narrow
  signal; pursue only if employer deploys that platform.
- **Expired or legacy.** A credential that has been
  superseded (e.g., historical variants) is a weak signal;
  prefer the current version.
- **Membership-only.** Meta-credentials (e.g., FIP) require
  prerequisite CIPP/CIPM combos; pursue as a consequence of
  the portfolio, not a goal.

### 2.5 Rubric for evaluating a submitted plan

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| §1 Current state is specific (role, credentials, policy, region) | 1 | §2.3 |
| §2 Target state is a role, not a shopping list | 1 | §2.3 |
| §3 Portfolio sequence has priority, dates, hours, cost, prereqs, rationale | 2 | §2.3 |
| §4 Not-pursuing rationale present and specific | 1 | §2.3 |
| §5 Recertification plan present | 1 | §2.3 |
| §6 Risk & contingency considered | 1 | §2.3 |
| §7 Skills-signal tracking (not just credential acquisition) | 1 | §2.3 |
| §8 Annual review scheduled | 1 | §2.3 |
| Decision rationale (§2.4) addresses each priority row with role fit, timing, cost-benefit | 1 | §2.4 |

Automatic failures:

- Plan is a list without rationale.
- Dates in the past.
- Employer reimbursement assumed without verification.
- "I will pursue everything" is not a plan.
- No not-pursuing rationale.
- No skill-signal tracking — portfolio becomes credential-
  collection.

### 2.6 Worked example — one practitioner archetype

Archetype: an AI privacy engineer with 5 years experience; EU-
based; employer reimburses up to €2,500/year with pre-approval;
current target is moving into an AI governance lead role
within 24 months.

```markdown
# Credentials Portfolio Plan — <practitioner> — 2026-Q1 → 2028-Q4

## 1. Current state
- Role: Senior AI Privacy Engineer, EU-based (Berlin).
- Current credentials: CIPP/E (passed 2022), ISO/IEC 27001
  Internal Auditor (workshop 2023).
- 5 years privacy; 2 years AI-adjacent.
- Employer reimburses up to €2,500/year, one credential at a
  time, pre-approval required.
- Regional context: primary EU; some US exposure via SaaS
  customers.

## 2. Target state (36 months)
- Target role: AI Governance Lead with authority to chair
  AIMS internal audits and approve ISO 42001 SoA per-system.
- Required credentials (from internal RACI):
  - AIGP (or equivalent AI governance signal).
  - ISO/IEC 42001 Lead Implementer OR Lead Auditor.
  - CIPM (privacy-program management).
- Nice-to-have:
  - CIPT (if remains in engineering track).
  - ISO/IEC 27701 implementation training.

## 3. Portfolio sequence

| Priority | Credential | Start | Complete | Prep | Cost | Prereqs | Why now |
|---|---|---|---|---|---|---|---|
| 1 | AIGP | 2026-Q1 | 2026-Q2 | 80h | €800 exam + €400 prep = €1,200 | CIPP/E held | Highest signal-density now; new credential; aligns with target role; reimbursable this year. |
| 2 | ISO/IEC 42001 Lead Implementer | 2026-Q3 | 2026-Q4 | 50h | €1,500 (course + exam) | AIGP preferred | Hands-on AIMS implementation; the certificate most directly justifies the AI governance lead scope. |
| 3 | CIPM | 2027-Q2 | 2027-Q3 | 70h | €800 exam + €300 prep = €1,100 | CIPP/E; CIPM | Privacy-program management literacy for the PRB chair role; CPE compatible with existing CIPP/E CPE cycle. |
| 4 | ISO/IEC 42001 Lead Auditor | 2028-Q1 | 2028-Q2 | 50h | €1,500 | Lead Implementer | For internal audit authority; two years post-Implementer is a natural point. |

## 4. Not-pursuing rationale
| Credential | Reason |
|---|---|
| CIPT | Engineering-track signal; already demonstrated by work product; marginal uplift vs. priorities #1–#4. |
| CIPP/US | Role is EU-primary; US coverage sufficient via counsel + CIPP/E baseline. |
| CISSP | Broad security signal; not required by target role; 200+ hours better spent on priorities above. |
| FIP | Meta-credential; may emerge as a consequence of #1+#3 if desired; not a target in itself. |
| Vendor-cloud privacy certifications | Marginal portability; employer-platform coverage already handled by platform team. |

## 5. Recertification and CPE
| Credential | Renewal | Strategy |
|---|---|---|
| AIGP | 20 CPE / 2y (illustrative — verify at exam time) | Reuse PRB observer hours; conference attendance; teaching internal AIMS curriculum. |
| 42001 LI | 3y renewal (illustrative — verify at exam time) | Attend PECB refresher; evidence of AIMS implementation at employer. |
| CIPM | Shared CPE with CIPP/E | Pool existing CPE sources. |
| 42001 LA | 3y renewal | Audit a minimum number of AIMS internal audits per renewal period. |

Reviewer note: the renewal cadences and CPE totals above
are illustrative. The learner must verify current cadence
and CPE requirements for AIGP, ISO/IEC 42001 Lead
Implementer / Auditor, and CIPM against the certifying
bodies' currently published pages before relying on the
numbers in a submitted plan.

## 6. Risk & contingency
- Employer reimbursement cut to €1,500/year → stretch to
  4 years, keeping priority order.
- AIGP exam blueprint revised mid-prep → delay 3 months;
  plan absorbs via buffer in §3.
- Role target changes to Staff AI Privacy Engineer (not
  governance lead) → swap #2 and #4 for CIPT and advanced
  DP training.
- Promotion accelerates → compress #3 and #4 into 2027.

## 7. Skills-signal tracking (semi-annual self-review)
- Can I defend a DPIA under cross-examination from a
  regulator? — target yes by end 2026.
- Can I run an AIMS internal audit for one system
  end-to-end? — target yes by end 2027.
- Can I chair a PRB meeting where the DPO approves my
  drafted decision log without revision? — target yes
  by end 2027.
- Can I author an incident drill from scratch for a
  scenario the team has not drilled before? — target
  yes by end 2026.
- Am I the person in the room asked to adjudicate on
  Art. 35 threshold? — target yes by 2028.

## 8. Annual review
- Date: 2026-12-15.
- Who: self + manager + external mentor (IAPP KnowledgeNet
  co-chair or similar).
- Output: revised plan with dispositions (continue, pivot,
  defer).
```

### 2.7 Portfolio anti-patterns

- **Credential as aspiration, not plan.** Listing "pursue
  CISSP" without hours, cost, and role fit is not a plan.
- **Credential as identity.** Collecting letters after a name
  without role-impact is credentialing theatre and the
  employer's reimbursement is better spent elsewhere.
- **Pursuing both ISO 42001 Lead Implementer and Lead Auditor
  simultaneously.** They test different skills; completing
  Implementer first and Auditor 12+ months later yields
  deeper competence.
- **Treating free e-learning badges as credentials.** A
  conference "privacy-and-AI" badge is a participation
  signal, not a professional credential; keep it in a
  separate "continuing education" section.
- **Ignoring recertification burden.** Three credentials each
  with 20 CPE / 2y means ≥ 30 CPE / year — manageable only
  if the practitioner's role supports it.
- **Vendor-locked credentials as centrepieces.** A cloud-
  provider privacy certification is useful but narrow; it
  should not displace a broader AI-governance credential.
- **No external mentor.** The annual review needs a voice
  outside the employer; the credential-portfolio framing is
  biased otherwise.
- **Confusing seniority with credentials.** Some roles are
  granted on experience; the credential is a signal, not a
  prerequisite. Employers differ; verify.
- **Over-fitting to one employer.** Credentials must be
  portable. A credential that only this employer values is
  low-signal in the market.

### 2.8 Framework hooks (why a credentials plan belongs in a module on
privacy program + communication)

| Framework | Hook | Credential(s) relevant |
|---|---|---|
| ISO/IEC 42001 | cl. 7.2 Competence | AIGP; ISO 42001 LI/LA |
| ISO/IEC 42001 | A.3.2 AI roles & responsibilities | All |
| NIST AI RMF | `GOVERN-3.1` roles and responsibilities | AIGP |
| NIST Privacy Framework | `GV.AT-P` awareness and training | CIPP; CIPM |
| ISO/IEC 27701 | cl. 7.2 Competence | CIPP/E; 27001 adjacencies |
| GDPR | Art. 37(5) DPO expertise | CIPP/E (often held by DPOs in EU) |

## Implementation

The credentials portfolio plan is implemented as a small
set of personal planning artefacts the learner maintains
privately but shares with their manager at annual-review
cadence:

1. `portfolio-plan.md` — the §2.3 template populated for
   the learner's concrete situation; follows the §2.6
   worked-example shape. Dated. Carries the "last updated"
   and "next review" dates.
2. `credentials-ledger.csv` — one row per credential held
   or in-flight. Columns: `credential,status,earned_date,
   renewal_due,cpe_total_required,cpe_logged,evidence_path`.
   Status values: `held`, `in-flight`, `planned`,
   `retired`.
3. `cpe-log.csv` — CPE events logged as they happen (not
   at renewal time). Columns: `date,activity,hours,
   credential_credit,evidence_path`. Evidence paths point
   to the conference certificate, PRB observer log, or
   training attendance record.
4. `skills-signal-log.md` — the §2.3 §7 self-review log;
   one entry per semi-annual review; records which signal
   targets were met, missed, or revised.

Sequencing:

- **Initial authoring:** populate `portfolio-plan.md` by
  copying the §2.3 template. Pin to the current role +
  current regulatory context. Explicitly cite the §2.4
  decision rationale for the credentials selected AND the
  §2.7 anti-patterns consciously avoided. Any statistic
  (pass rate, exam cost) is verified against the
  certifying body's current published page before it goes
  into the plan — unverified figures are marked with an
  inline reviewer note and resolved before adoption.
- **Per quarter:** update `credentials-ledger.csv` and
  `cpe-log.csv` as events happen. Do not back-fill at
  renewal time — CPE submissions rejected by certifying
  bodies are usually the result of back-filling without
  evidence.
- **Semi-annually:** write the §7 self-review entry in
  `skills-signal-log.md`. If a signal target is not met,
  either revise the plan or raise it as development
  feedback with a manager.
- **Annually:** re-run the §2.5 rubric against
  `portfolio-plan.md`. Check for anti-patterns from §2.7
  that may have crept in (credential-collecting,
  employer-reimbursement drift, portability erosion).
  Re-pin to the current credentials landscape — the
  landscape (particularly in AI governance) evolves
  rapidly.
- **On role change or major scope shift:** re-author from
  the top; the plan is anchored to a role and must be
  re-anchored when the role changes.

The plan is personal but should be legible to a manager
and to a hiring committee — if the plan would embarrass
the learner if shown to either audience, it is in the
anti-pattern space (§2.7) and should be rewritten rather
than hidden.

## 3. Validation steps

A reviewer runs this before accepting the plan.

1. **Current state is specific.** Role, credentials with
   dates, employer policy, region.
2. **Target state is a role.** Not a credential list.
3. **Portfolio sequence has all six columns.** Priority,
   dates, hours, cost, prereqs, rationale.
4. **Dates are future, with buffer.** No same-quarter
   stacking of 100h+ credentials.
5. **Cost total under employer policy or under personal
   budget.**
6. **Prereqs resolve.** Credential B listing A as a prereq
   means A appears earlier or is already held.
7. **Not-pursuing rationale present for 3+ plausible
   alternates.**
8. **Recertification plan is realistic.** CPE total is
   achievable from the practitioner's role.
9. **Risk & contingency considered.**
10. **Skills-signal targets are concrete.** Not "become a
    better engineer" — specific capabilities.
11. **Annual review is scheduled.**
12. **No false claims about pass rates / official
    numbers.** Any statistic cites the certifying body with
    date, or carries an inline reviewer note marking the
    figure as unverified and flagging it for confirmation.

## 4. Rubric

See §2.5 above.

## 5. Common mistakes

- **Treating the plan as a static document.** Credentials
  landscape shifts; AIGP in 2026 has different signal than
  in 2029. Review annually.
- **Letting employer reimbursement drive the plan.** If the
  employer reimburses only certification-X, there is a
  temptation to pursue certification-X regardless of role
  fit. Reimbursement is an input, not the objective.
- **Assuming overseas-equivalent credentials are
  interchangeable.** A regional variant (e.g., CIPP/C) is
  not CIPP/E; it signals a different jurisdiction.
- **Pursuing Lead Auditor before Lead Implementer.** The
  audit perspective benefits from first implementing; the
  reverse learning path is accepted but slower.
- **Padding with low-signal badges.** Conference badges,
  short-course certificates, and vendor-platform mini-
  certifications are useful development but not portfolio
  credentials.
- **Ignoring Fellow / senior meta-credentials.** When the
  portfolio naturally stacks (e.g., CIPP/E + CIPM + CIPT),
  the FIP may be worth claiming — but it is a consequence,
  not a target.
- **No regional context.** EU practitioners should include
  CIPP/E; US practitioners should include CIPP/US; multi-
  region practitioners choose the primary and defer the
  secondary.
- **Missing the "not-pursuing" section.** Declining
  credentials with rationale is as important as pursuing
  them; the section forces explicit trade-offs.
- **Credential pursuit crowds out job competence.** The
  plan should budget for credentials alongside, not
  instead of, deep hands-on projects (DPIA drafting, PRB
  chairing, incident drill leadership).
- **Treating recertification as free.** CPE burden adds up;
  the recertification strategy §5 of the plan is as
  important as the acquisition schedule.
- **Over-pinning to specific exam facts.** Prep hours and
  cost estimates drift; always confirm at the certifying
  body's current page before committing budget.

## 6. References

Primary certifying-body sources (versions change — pin at the
time of authoring the plan):

- International Association of Privacy Professionals (IAPP).
  <https://iapp.org/certify/>
  - CIPP/E, CIPP/US, CIPP/A, CIPP/C — regional privacy law.
  - CIPM — privacy-program management.
  - CIPT — privacy technology.
  - AIGP — AI governance professional.
  - FIP — Fellow of Information Privacy (meta-credential).
- International Organization for Standardization — ISO/IEC
  42001:2023 and related training routes.
  <https://www.iso.org/standard/81230.html>
  - Lead Implementer and Lead Auditor courses offered by
    PECB, BSI, DNV, and other accredited training
    organisations.
- International Organization for Standardization — ISO/IEC
  27001:2022 / ISO/IEC 27701:2019.
  <https://www.iso.org/standard/27001> ·
  <https://www.iso.org/standard/71670.html>
- (ISC)² — CISSP, CCSP, HCISPP.
  <https://www.isc2.org/certifications>
- SANS / GIAC.
  <https://www.giac.org/certifications/>
- NIST AI Risk Management Framework 1.0 — for role-
  competence framing.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST Privacy Framework 1.0.
  <https://www.nist.gov/privacy-framework>
- Regulation (EU) 2016/679 — GDPR (Art. 37 DPO designation
  criteria, Art. 39 DPO tasks).
  <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- OWASP Machine Learning Security Top 10.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS.
  <https://atlas.mitre.org/>

Related solutions in this track: [[exercise-01]] (team
charter — the credentials plan informs which charter roles the
practitioner can hold); [[exercise-02]] (DPO partnership — DPO
designation criteria under GDPR Art. 37(5)); [[exercise-04]]
(PRB — PRB membership benefits from credentialled chairs);
[[exercise-05]] (incident drill — role facility tracks the
skill signals in §7); [[exercise-06]] (evidence crosswalk —
competence evidence maps into ISO 42001 clause 7.2 and NIST PF
`GV.AT-P`). Cross-references: [[mod-101]] (frameworks and
position — baseline literacy); [[mod-111]] exercise-07
(ISO 42001 AIMS slice — the standard behind the ISO 42001
Lead Implementer credential).
