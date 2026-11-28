# Exercise 04 — Privacy Review Board — Pre-Read and Decision Log — Reference Solution

## 1. Solution overview

This is a **design + authoring exercise**. The learner stands
up the operating shape of a **Privacy Review Board** (PRB): the
recurring, cross-functional forum where meaningful AI privacy
decisions are made, recorded, and tracked. The exercise produces
two linked artefacts:

- a **pre-read template** engineering uses to bring a request
  to the PRB, and
- a **decision-log template** the PRB maintains so decisions,
  dissent, and residual risk are observable afterward.

Scope note: the PRB is *not* the DPO. The DPO is a legal role
(GDPR Art. 37–39) and has independent decision rights. The PRB
is an **engineering governance venue** whose decisions include
the DPO as a chair or standing member — the PRB is where a
cross-functional group converges on a decision the DPO is
willing to sign; where the DPO refuses, the PRB routes the
decision upward per [[exercise-02]] §2.4.

The PRB is also not the AI governance committee for the full
AIMS; the AI governance lead chairs that. The PRB is the
privacy-focused subcommittee (or, for smaller orgs, the same
venue with a privacy agenda).

The assessable output is five artefacts:

1. **PRB charter** (§2.2) — membership, cadence, scope,
   quorum, decision rights.
2. **Pre-read template** (§2.3) — what engineering brings.
3. **Decision-log template + shape** (§2.4) — what the PRB
   records.
4. **A worked example** of both for one scenario (§2.5).
5. **A reviewer checklist** (§2.6) used quarterly.

## 2. Worked answer

### 2.1 Why both the pre-read and the decision log matter

A PRB without a pre-read makes decisions on verbal summaries
that drift from the record. A PRB without a decision log cannot
be reviewed: a regulator, an auditor, or a successor PRB chair
cannot see what was decided, by whom, with what dissent, under
what residual risk, and when the next review falls due. The two
templates are complementary:

- **Pre-read:** compresses an often-complex engineering
  proposal into a fixed shape so the PRB's hour-long meeting
  spends time on the decision, not on orientation.
- **Decision log:** compresses the discussion outcome into a
  fixed shape so later readers see decision + reasoning +
  residual risk + review trigger.

### 2.2 PRB charter — reference shape

```markdown
# Privacy Review Board — Charter v1.0

- Effective date: 2026-01-01
- Review: 2027-01-01

## Purpose
The PRB is the standing cross-functional forum in which the
AI engineering organisation reviews and decides privacy
questions that exceed a single team's scope.

## Scope (in)
- New AI systems processing personal data in design.
- Material changes to deployed AI systems.
- Vendor / processor onboarding where privacy risk is
  non-routine.
- Residual-risk acceptances beyond team charter authority.
- Cross-tenant, cross-border, or special-category processing
  decisions.
- Enforcement of [[exercise-02]] §2.4 tie-breakers where a
  single-shot DPO decision would benefit from cross-
  functional input.

## Scope (out)
- Routine DSR fulfilment (DPO office).
- Routine processor onboarding (DPO + procurement).
- Breach notification letter authorship (DPO + GC).
- Technical architecture decisions without personal-data
  exposure.

## Membership
- Chair: DPO (or designee).
- Vice-chair: AI governance lead.
- Standing: head of engineering (or director), security IR
  lead, legal counsel, product lead.
- Rotating: the engineering tech lead for the item on
  agenda (voice, not vote on their own item).
- Observers: internal audit, external DPO advisor (if any).

## Cadence
- Standing: fortnightly; 60 min.
- Out-of-band: by chair convocation within 3 bd for an
  Art. 36 prior-consultation question or a P1 privacy
  incident decision.

## Quorum
- Chair, vice-chair, legal counsel, one engineering
  director. A quorum must include the chair or an explicit
  delegation by the chair.

## Decision rights
- The PRB produces a decision for each agenda item: approve,
  approve with conditions, defer with questions, reject.
- Where the DPO (chair) dissents, the item is not approved
  by the PRB; the DPO's dissent travels forward per
  [[exercise-02]] §2.4 whether or not other members would
  have approved.
- Residual-risk acceptance requires a dated review trigger
  and an owner.
- Major business-impact overrides are ExCo decisions; the
  PRB records the override as recorded, not approved.

## Record-keeping
- Agenda published 2 bd ahead with pre-reads attached.
- Decision log updated within 2 bd after meeting.
- Quarterly summary to ExCo and to audit.
```

### 2.3 Pre-read template

A pre-read is produced by the requesting team's tech lead and
reviewed by the DPO office at least 3 bd before the PRB meeting.
The pre-read is bounded: one to three pages, no more. Appendices
link to the full artefacts (DPIA, model card, DP report, etc.).

```markdown
# PRB Pre-Read — <item> — <date>

## 1. Request (one sentence)
Example: "Approve launch of Atlas-Retrieve v2.4 to add
inbound email ingestion as a retrievable corpus source."

## 2. Decision sought
One of: approve, approve-with-conditions, defer, reject.

## 3. Submitter
- Requesting team / tech lead.
- DPO office reviewer (named).

## 4. Summary of change
Three to five sentences on what is new vs. the current
baseline.

## 5. Personal-data change (table)
| Dimension | Before | After |
|---|---|---|
| Data categories |  |  |
| Special categories |  |  |
| Lawful basis per purpose |  |  |
| Retention |  |  |
| Transfers |  |  |
| Processors added |  |  |
| Subjects affected |  |  |

## 6. Privacy controls
Enumerate the controls in scope: existing (with evidence
pointer) and newly introduced (with evidence pointer and
responsible owner).

## 7. DPIA status
- Current DPIA: path and version.
- Delta assessment required? yes/no.
- If yes, delta DPIA attached: path.
- Art. 36 prior-consultation triggered? yes/no + reasoning.

## 8. Residual risks (table)
| ID | Risk | Likelihood | Impact | Treatment | Residual | Owner | Next review |
|---|---|---|---|---|---|---|---|

## 9. Alternatives considered
Bulleted list: alternative A/B/C; why not taken.

## 10. Conditions proposed
Any conditions the team is offering up front (e.g., "roll-
out gated behind feature flag", "quarterly re-eval of
memorisation metric").

## 11. Appendices
- A: DPIA (pin to version).
- B: Model/system card privacy slice ([[exercise-03]]).
- C: DP report (if DP engaged).
- D: ACL / consent / retention diffs.
- E: Vendor DPA (if processor added).
- F: Legal basis / LIA.
- G: Threat model (if security-relevant).

## 12. Submission metadata
- Submitted: <date>
- Target PRB meeting: <date>
- Priority: routine / urgent / Art. 36
```

The pre-read is **mandatory**. The PRB does not take a verbal
submission; if no pre-read, the item defers to the next
meeting.

### 2.4 Decision-log template

The decision log is append-only, one row per decision. The log
is the record of what the PRB did; it is not the minutes.
Minutes record the meeting; the log records the decisions.

Column set:

```csv
decision_id,date,item_title,requesting_team,chair,vote_summary,decision,conditions,residual_risk_ids,residual_owner,next_review,escalation,artefact_version,notes
PRB-2026-014,2026-02-13,Atlas-Retrieve v2.4 email ingestion,Retrieval Serving,DPO,approve (chair+legal+AI gov; eng dir abstain),approve-with-conditions,"C1 roll-out gated on feature flag; C2 memorisation re-eval at 30 days; C3 opt-out banner before indexing","R-14-01,R-14-02,R-14-03",DPO + Retrieval tech lead,2026-05-13,—,atlas-retrieve-v2.4-rc1,"R-14-03 accepted residual risk; next review 2026-05-13"
```

Field notes:

- `vote_summary` records attendance + positions; dissent is
  recorded by name-role, not anonymously.
- `decision` is one of {approve, approve-with-conditions,
  defer, reject, recorded-override}.
- `conditions` is a semicolon-separated list; each condition
  has an owner and a verification method.
- `residual_risk_ids` link to the risk register (per
  [[mod-111]]).
- `next_review` is populated for every approve-with-conditions
  decision and for every accepted residual risk.
- `escalation` carries the forward route for dissent (ExCo,
  Art. 36 regulator consultation).
- `artefact_version` pins the thing the PRB said "yes" to.

A **companion minutes file** in each meeting directory holds
the discussion narrative; the log is the structured record.

### 2.5 Worked example — pre-read + decision log + minutes

Scenario: Atlas-Retrieve v2.4 proposes to add inbound email
ingestion so that employees' Atlas queries can retrieve emails
they are authorised to see.

#### 2.5.1 Pre-read (populated)

```markdown
# PRB Pre-Read — Atlas-Retrieve v2.4 email ingestion — 2026-02-13

## 1. Request
Approve the roll-out of inbound email ingestion as a new
retrievable corpus source for Atlas-Retrieve v2.4.

## 2. Decision sought
Approve-with-conditions or defer.

## 3. Submitter
- Retrieval Serving (tech lead: J. Chen).
- DPO office reviewer: R. Mendes.

## 4. Summary of change
Atlas-Retrieve today indexes documents stored in the
tenant's document platform. v2.4 adds the tenant's email
system as a source; the embedder ingests email bodies and
subjects and stores them in the per-tenant retrieval index.
ACL respects the mailbox owner's permissions. Retention
inherits the tenant's email retention policy (not Atlas's
default).

## 5. Personal-data change

| Dimension | Before | After |
|---|---|---|
| Data categories | Document body text, author metadata | + Email body, sender/recipient, timestamps |
| Special categories | None (tenant-declared) | Potential incidental special categories in email bodies — treated per [[mod-104]] redactor at ingest |
| Lawful basis per purpose | Art. 28 processor (P1 retrieval), LI for logs (P2) | Unchanged |
| Retention | 180d index default; tenant-configurable | Email index follows mailbox retention; log retention per [[mod-109]] exercise-03 unchanged |
| Transfers | None (tenant region) | None |
| Processors added | None | None |
| Subjects affected | Tenant staff; customers mentioned in docs | + Any correspondent in employee mailbox (external) |

## 6. Privacy controls
Existing:
- Per-tenant ACL design (`docs/retrieval/acl-design.md`)
- Cross-tenant negative tests (`tests/retrieval/cross-tenant/`)
- Redact-before-log pipeline (`redactors/logs/retrieval.yaml`)
- Output filter (`filters/output.yaml`)

New:
- Per-mailbox ACL inheritance test — `tests/retrieval/acl/
  mailbox/`.
- Ingest-time PII redactor extended for email headers —
  `redactors/ingest/retrieval.yaml`.
- Opt-out banner shown to employees before ingestion begins
  for their mailbox — `product/opt-out-mailbox.md`.
- Art. 14 notice flow to external correspondents — tenant
  admin tool `admin/notice-recipients.md`.

## 7. DPIA status
- Current DPIA: `dpia/atlas-retrieve.pdf` v2.3-2025-10-01.
- Delta assessment required: yes.
- Delta DPIA attached: `dpia/atlas-retrieve-v2.4-delta.pdf`.
- Art. 36 prior-consultation triggered: no — residual risks
  below do not clear threshold under EDPB Guidelines 4/2017.

## 8. Residual risks

| ID | Risk | Likelihood | Impact | Treatment | Residual | Owner | Next review |
|---|---|---|---|---|---|---|---|
| R-14-01 | Email body may contain special-category incidental data | Medium | Medium | Ingest redactor + output filter | Low | DPO + Retrieval tech lead | 2026-05-13 |
| R-14-02 | Memorisation of newly-seen email content | Low | Medium | Pre-release MIA; filter | Low | Retrieval tech lead | 2026-05-13 |
| R-14-03 | External correspondents indirectly surfaced | Medium | Low | Art. 14 notice via tenant | Low | DPO + tenant admin | 2026-05-13 |

## 9. Alternatives considered
- Alt A: Keep email out of retrieval scope. Rejected — core
  product ask from three paying tenants.
- Alt B: On-demand retrieval (no ingest); do IMAP fetch
  per query. Rejected — ACL/latency; produces a different
  kind of privacy footprint (persistent IMAP access).
- Alt C: Metadata-only ingestion (subject lines, no
  bodies). Rejected — insufficient utility.

## 10. Conditions proposed
- C1. Feature-flag gated roll-out to 3 opt-in tenants for
  30 days before GA.
- C2. Memorisation re-eval at day 30.
- C3. Ingest redactor parity report attached before GA.
```

#### 2.5.2 Minutes (narrative) excerpt

```markdown
# PRB Minutes — 2026-02-13

Attendance: DPO (chair), AI gov lead (vice), Legal counsel,
Director of Eng, Security IR lead, Product lead, Retrieval
tech lead (voice only on Atlas item).

## Agenda item 3 — Atlas-Retrieve v2.4 email ingestion
Pre-read: PRB-prereads/2026-02-13-atlas-v2.4.md

Discussion:
- Director of Eng questioned feasibility of the
  ingest-redactor extension to cover email-header PII
  classes; tech lead confirmed existing class list
  covers the required patterns with minor additions
  queued for the sprint.
- Legal flagged need for Art. 14 flow to external
  correspondents; tenant admin tool Art. 14 workflow
  already in product backlog; agreed as C4.
- Security IR lead raised exfiltration surface (`AML.T0024`)
  given new ingest path; existing output filter + per-mailbox
  ACL deemed sufficient; agreed to re-review at day 30.
- DPO proposed opt-out banner (C3) and tenant-admin
  notification flow; tech lead accepted.

Decision: approve-with-conditions. Conditions C1–C4.

Dissent: none.

Next review: 2026-05-13.

Follow-up: Director of Eng to ensure C1 flag; DPO to confirm
Art. 14 flow with tenant; Retrieval tech lead to run C2 eval.
```

#### 2.5.3 Decision log row

```csv
PRB-2026-014,2026-02-13,Atlas-Retrieve v2.4 email ingestion,Retrieval Serving,DPO,"approve: DPO + AI gov + Legal + Eng dir + Product; no dissent",approve-with-conditions,"C1 FF-gated roll-out; C2 day-30 memorisation re-eval; C3 ingest redactor parity report; C4 Art. 14 flow confirmed with tenant","R-14-01,R-14-02,R-14-03",DPO + Retrieval tech lead,2026-05-13,—,atlas-retrieve-v2.4-rc1,ingest-redactor parity report to be filed under dpia/v2.4/parity.md
```

### 2.6 Review checklist (quarterly, used by audit)

- [ ] Every PRB decision in the quarter has a pre-read on file
      and a decision-log row.
- [ ] Every `approve-with-conditions` row names each condition
      with an owner and a verification method.
- [ ] Every condition from the prior quarter is marked met,
      missed, or waived (and waivers are PRB-approved).
- [ ] Every `next_review` date that has elapsed has either a
      new decision-log row or a dated extension.
- [ ] Every residual-risk ID resolves to a risk-register
      entry.
- [ ] Every `recorded-override` row has an ExCo signature.
- [ ] Any `defer` row has a next-steps owner.
- [ ] No decision row is missing the chair's name.
- [ ] Dissent is recorded by role-name, not anonymously.
- [ ] Quarterly summary filed to ExCo and to audit.
- [ ] PRB membership roster matches the charter (§2.2).
- [ ] Quorum met at every meeting; gaps documented.

### 2.7 Framework hooks

| Framework | Hook | PRB artefact |
|---|---|---|
| GDPR | Art. 35(2), 35(7) consultation of DPO | PRB charter §Membership, decision log |
| GDPR | Art. 36 prior consultation decisions | Pre-read §7; decision log `escalation` |
| GDPR | Art. 38(3) DPO independence | PRB chair = DPO; dissent recorded |
| ISO 42001 | clause 6.1.4 impact assessment | Pre-read §7 |
| ISO 42001 | clause 9.3 management review | Quarterly summary to ExCo |
| ISO 42001 | A.3.3 reporting of concerns | PRB is the venue |
| NIST AI RMF | `GOVERN-4.1` policies and procedures | Charter §2.2 |
| NIST AI RMF | `MANAGE-1.3` prioritisation of risk | Decision log |
| NIST Privacy Framework | `GV.AT-P` awareness and training | Minutes archive |

## Implementation

The PRB machinery is implemented as four co-located artefacts
in the governance repository under `privacy/prb/`:

1. `charter.md` — the signed PRB charter from §2.2. Dated.
   Approvers: DPO, AI governance lead, Director of
   Engineering. Versioned.
2. `pre-read-template.md` — the §2.3 template kept in the
   repo so each submission is created by copying it and
   filling the sections. A submission missing any required
   section is rejected at agenda-build time.
3. `decision-log.csv` — the §2.4 decision log as CSV
   (columns match §2.4). One row per decision. Append-only;
   corrections land as new rows referencing the superseded
   row.
4. `minutes/<YYYY-MM-DD>-prb.md` — per-meeting minutes
   following the §2.5.2 shape. Links the pre-read PR,
   decision-log rows written at the meeting, and attendance.

CI / tooling:

- `prb-submission-lint` — rejects a pre-read PR when any
  §2.3 section is empty, when appendix pointers do not
  resolve, or when a residual-risk table row has no
  next-action deadline.
- `decision-log-lint` — rejects a decision-log PR when
  decision text lacks the "reasoning", "conditions", or
  "escalation" fields, or when a conditioned-approval has
  no deadline.
- `prb-quarterly-report.py` — aggregates `decision-log.csv`
  for the quarterly §2.6 audit view (counts, SLA
  compliance, condition-close rate).

Sequencing:

- **Standing up the PRB:** publish `charter.md` (week 1);
  publish `pre-read-template.md` and the two linters
  (week 2); run first PRB with a seeded submission so the
  flow is exercised before real decisions ride on it
  (week 3).
- **Per cadence:** submitter raises PR against
  `pre-read-template.md`-populated file by T−5 business
  days (SLA from §2.2); PRB chair approves agenda T−3;
  meeting at T; `decision-log.csv` row and
  `minutes/*.md` land in the same PR within 2 business
  days after the meeting (conforms to the §2.4
  2-business-day SLA).
- **Quarterly:** run `prb-quarterly-report.py`; §2.6
  checklist against the archive; publish summary to ExCo
  (ISO 42001 clause 9.3 management-review input).

A PRB implemented without CI linting on pre-reads and the
decision log is a PRB that fails the next external audit —
the linters are what make the process evidentiarily
load-bearing, not the templates themselves.

## 3. Validation steps

1. **Charter signed.** §2.2 charter dated and signed by DPO,
   AI governance lead, Director of Engineering.
2. **Pre-read template enforced.** No item accepted onto the
   agenda without the template populated.
3. **Pre-read is bounded.** 1–3 pages; longer narratives live
   in appendices.
4. **Appendices pinned.** Every appendix cites a path + version.
5. **Residual-risk table populated.** Every row has a next-
   review date in the future (≤ 6 months out).
6. **Decision log append-only.** No edits to prior rows; new
   rows supersede.
7. **Dissent captured by name-role.** Not "one member
   objected".
8. **Conditions have owners and verification.** No condition
   with "team" as owner; conditions are tested or inspected,
   not promised.
9. **Overrides routed, not buried.** Every ExCo override is
   recorded as `recorded-override`, not `approve`.
10. **Quorum logged.** Each meeting's quorum roster is on file.
11. **Quarterly summary filed.** Audit can pull one
    summary per quarter.
12. **Framework hooks referenced.** Decision log's
    `notes` column cites relevant framework hooks on
    non-routine items.

## 4. Rubric

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| Charter present with membership, scope, quorum, decision rights | 2 | §2.2 |
| Pre-read template covers §§1–12 and enforces residual-risk table | 2 | §2.3 |
| Decision-log column set is complete and append-only | 2 | §2.4 |
| Worked example walks through pre-read → minutes → log row | 2 | §2.5 |
| Review checklist present and runnable by audit | 1 | §2.6 |
| Framework hooks mapped | 1 | §2.7 |

Automatic failures:

- Verbal PRB (no pre-read) accepted as decision mechanism.
- Decision log missing `conditions` or `residual_risk_ids`
  columns.
- Dissent recorded as anonymous or absent.
- Any `approve-with-conditions` row with no owner.
- Overrides recorded as `approve` (burying the override).
- Charter does not place DPO as chair or standing member.
- No quarterly summary artefact.

## 5. Common mistakes

- **Meeting-as-review.** Treating the PRB as a rubber-stamp
  review where engineering presents and the chair nods.
  The pre-read forces the debate to happen; the decision log
  forces the outcome to stick.
- **No "defer" discipline.** Pre-reads that are incomplete
  should defer, not be "approved with gap". Deferrals surface
  the actual blocker.
- **Decision drift.** A decision taken and later softened by
  verbal discussion must appear as a new decision-log row
  (superseding), not an edit.
- **Residual-risk loss.** Each accepted residual risk needs
  a next-review date and an owner. Without them, residuals
  silently accumulate.
- **Chair ≠ DPO.** If the chair is the Director of
  Engineering, DPO independence is degraded. The chair is
  the DPO (or DPO designee) and the agenda is co-owned
  with the AI governance lead.
- **Pre-read appendices as prose.** Appendices are paths to
  pinned artefacts, not re-written narratives. If the DPIA
  appears in the appendix as a fresh write-up, it drifts
  from the master DPIA.
- **No link to incident drill.** Pre-read should reference
  the latest [[exercise-05]] drill outcomes where the
  incident surface changes.
- **Treating PRB as the only forum.** [[exercise-02]] §2.2
  interaction catalogue continues to operate; the PRB is
  for items that need cross-functional alignment, not for
  every decision.
- **No audit trail for conditions.** Each condition needs a
  verification method (CI check, inspection, report).
  Promises without verification are theatre.
- **Over-populating membership.** 10+ attendees means no
  one is accountable. Keep membership ≤ 8 and rotate the
  item-specific tech lead in as voice.
- **PRB that never says no.** If the PRB has never issued
  a `reject` decision, either the pre-read quality is very
  high (unlikely) or the PRB is a rubber stamp. The chair
  should be ready to reject and the engineering org should
  understand rejections as a productive outcome.
- **Confusing the PRB with the AI governance committee.**
  The PRB is privacy-focused. Model-performance, bias,
  safety-filter decisions outside personal-data scope belong
  to the AI governance committee. Split explicitly.

## 6. References

Primary standards and upstream sources:

- Regulation (EU) 2016/679 — General Data Protection Regulation
  (Articles 24, 35, 36, 37–39).
  <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- EDPB Guidelines 4/2017 on Data Protection Impact Assessment
  (specifically the Art. 36 prior-consultation threshold).
  <https://edpb.europa.eu/our-work-tools/general-guidance/guidelines-recommendations-best-practices_en>
- ISO/IEC 42001:2023 — AI management system (clauses 6.1.4,
  9.3; Annex A.3.3).
  <https://www.iso.org/standard/81230.html>
- ISO/IEC 27701:2019 — Privacy information management.
  <https://www.iso.org/standard/71670.html>
- NIST AI Risk Management Framework 1.0.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST Privacy Framework 1.0.
  <https://www.nist.gov/privacy-framework>
- OWASP Machine Learning Security Top 10.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS.
  <https://atlas.mitre.org/>

Related solutions in this track: [[exercise-01]] (team
charter — the PRB is the escalation venue referenced in §6
Interfaces); [[exercise-02]] (DPO partnership — §2.4 tie-
breakers often resolve at the PRB); [[exercise-03]] (model-
card privacy slice — appendix of pre-reads); [[exercise-05]]
(incident drill — PRB reviews outcomes); [[exercise-06]]
(evidence crosswalk — PRB decisions evidence ISO 42001
clause 9.3). Cross-references: [[mod-111]] exercise-01 (DPIA
cited in pre-read §7); [[mod-109]] (ACL + logging artefacts);
[[mod-110]] (DSR workflows).
