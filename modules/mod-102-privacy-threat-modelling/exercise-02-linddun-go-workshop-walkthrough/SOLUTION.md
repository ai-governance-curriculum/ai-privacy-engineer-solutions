# Exercise 02 — LINDDUN GO Workshop Walkthrough — Reference Solution

## 1. Solution overview

This is a **workshop-facilitation + authoring exercise**. The
learner runs the LINDDUN GO lightweight privacy threat modelling
method end-to-end for the Support-RAG v2.1 DFD produced in
[[exercise-01]] and lands a reviewed threat register plus a
facilitator post-mortem.

LINDDUN GO is the card-based, time-boxed variant of LINDDUN
designed for the first pass — it trades the exhaustive coverage of
LINDDUN PRO for an interdisciplinary room of ~5 people getting
through a system in 2–4 hours. The seven LINDDUN categories drive
the deck:

- **L — Linking** — linking two or more actions/entities/items
  pertaining to the same subject.
- **I — Identifying** — learning the identity behind a
  pseudonymous record.
- **N — Non-repudiation** — subject is unable to deny an action.
- **D — Detecting** — the mere existence of a record about a
  subject is observable.
- **D — Data Disclosure** — personal data is disclosed to an
  unauthorised party (the LINDDUN 2022/2023 update renamed this
  from "Disclosure of Information").
- **U — Unawareness & Unintervenability** — subject is unaware of
  processing or unable to intervene (access, rectify, object,
  erase, port).
- **N — Non-compliance** — processing violates a legal, regulatory,
  or policy obligation.

<!-- needs-research: confirm the exact LINDDUN 2022/2023 rename
("Data Disclosure" vs the original "Disclosure of Information") and
the current card deck revision number on linddun.org before
shipping to learners. -->

The assessable output is a directory:

```
linddun-go/
├── session-plan.md         # agenda, roles, timebox, DFD print
├── threat-cards.md         # one row per pulled card + decision
├── threat-register.md      # consolidated (dedup, prioritised)
├── backlog.md              # follow-ups, PRs opened
├── facilitator-notes.md    # calibration, dissent, follow-ups
└── diff-vs-prior.md        # delta from the previous session
```

Downstream exercises consume the register:

- [[exercise-03]] LINDDUN MAESTRO picks one flow + one threat row
  for a deep dive.
- [[exercise-04]] NIST PRAM overlay cross-tags every row with the
  nine PRAM problematic data actions.
- [[exercise-05]] attaches misuse personas and routes each row to
  an engineering control.
- [[exercise-06]] PbD checkpoints verify the response landed.

## 2. Worked answer

### 2.1 Session plan

```
Session: Support-RAG v2.1 — LINDDUN GO — Workshop 1 of 2
Date:    2026-10-14  (10:00–13:30 room; 15 min buffer)
Facilitator: Privacy Engineering (rotating; not the system owner)
Scribe:  Privacy Engineering (separate person)
Attendees:
  - ML Lead (Retrieval Serving)      — technical owner of the DFD
  - Backend Lead                     — intake API, storage
  - SRE                              — telemetry, logs, infra
  - Support Ops Director             — process + agent reality
  - Privacy Counsel                  — legal / regulatory lens
  - DPO Office representative        — oversight, not scorer
Pre-read:
  - [[exercise-01]] DFD, specifically §2.2 diagram and §2.4 flows
  - System prompt v2.1 (docs/sys-prompt-v2.1.md)
  - Last session register (if any)
Materials:
  - LINDDUN GO card deck (printed; one set per two attendees)
  - A3 DFD print pinned on the wall
  - Timer on the screen
  - Threat-register template (threat-cards.md)
Timebox:
  - 0:00–0:20   Ground rules, DFD walkthrough, system elevator pitch
  - 0:20–2:30   Card-driven iteration (see §2.3)
  - 2:30–3:00   Triage & dedup
  - 3:00–3:30   Decisions — next-step owners, due dates
Ground rules:
  - "Yes, but …" not "no". Dissent is captured in notes, not
    adjudicated in-room.
  - Owner of a flow is not the only scorer for that flow.
  - "Not applicable" requires a one-sentence reason.
  - Everything logged. No off-record cards.
```

### 2.2 Prep — what the facilitator does before the session

1. **Pin the DFD.** The A3 diagram ([[exercise-01]] §2.2) is on the
   wall. Every attendee has a copy of the flow catalogue ([[exercise-01]]
   §2.4) and the data element inventory ([[exercise-01]] §2.5).
2. **Mark the high-value flows.** Pre-circle F11/F12 (sub-processor
   call), F3→F5 (indexing), F14/F15 (telemetry), F17/F18
   (analytics). Low-value flows (static assets, health checks)
   are greyed out.
3. **Load the register template.** `threat-cards.md` is pre-
   populated with (Flow, Category) header rows so scribe can fill
   as the room discusses.
4. **Set a "stop when" condition.** 60 ranked rows, or 2 hours of
   card-driven iteration, whichever comes first. LINDDUN GO
   coverage is deliberately less than LINDDUN PRO.

### 2.3 Card-driven iteration — the walkthrough

The LINDDUN GO deck is iterated flow-by-flow. For each flow, the
facilitator picks the ~3 highest-value category cards (not all 7;
LINDDUN GO is supposed to be fast). For each pulled card the
room decides: **Applies / Does-not-apply / Needs-follow-up**. The
scribe records the decision + one-sentence rationale.

Below is the walkthrough on the six highest-value flows. The full
session produces ~35 cards; this document reproduces a
representative subset so the pattern is unambiguous.

#### 2.3.1 Flow F1 — EE-1 → P1 (ticket intake)

| Card | Decision | Rationale |
|---|---|---|
| **D — Data Disclosure** (over-collection) | Applies | Intake UI invites free-text; subject may disclose more than needed. Ticket body often contains Art. 9 content. |
| **L — Linking** (correlating intake with other subject activity) | Applies (low) | `subject_id` links to account; standard, but recorded. |
| **U — Unawareness** (notice at collection) | Applies | Art. 13 notice must mention AI-drafting purpose and sub-processor. Verify text live in [[exercise-05]]. |
| I — Identifying | N/A | Intake is already identified (account). |
| D — Detecting | N/A | Not relevant at intake. |

#### 2.3.2 Flow F3→F5 — indexing (DS-1 → P2 → DS-2)

| Card | Decision | Rationale |
|---|---|---|
| **D — Data Disclosure** (vector store compromise) | Applies | Embedding store is a confidentiality-sensitive asset; model-inversion / near-duplicate retrieval can recover source chunks. |
| **I — Identifying** (embedding-space re-identification) | Applies | Known research direction; even without `subject_id`, chunks can re-identify. |
| **L — Linking** (cross-ticket by same subject) | Applies | Embedding similarity groups a subject's tickets. Purpose #2 intended; subject-expectation gap in purpose #1 chunks. |
| **N — Non-compliance** (purpose creep) | Follow-up | Ingest consent / notice coverage of retrieval-as-use is unclear. Flag for [[exercise-04]] cross-check with PRAM "Appropriation". |

#### 2.3.3 Flow F11 / F12 — P4 ↔ EE-3 (hosted LLM, Anthropic)

| Card | Decision | Rationale |
|---|---|---|
| **D — Data Disclosure** (sub-processor incident) | Applies | Any Anthropic-side incident exposes DE-14 / DE-15 which contain PD and occasional Art. 9. |
| **N — Non-compliance** (Chapter V / Schrems II) | Applies | EEA → US transfer; SCCs Module 2; EU region pinning at Anthropic. Needs ongoing verification. |
| **L — Linking** (cross-request linking by vendor) | Follow-up | Anthropic request metadata could correlate same-subject requests. Depends on vendor logging shape; cross-check DPA §5.2. |
| **D — Data Disclosure** (prompt-injection exfiltration) | Applies | Third-party content in retrieved chunks (ticket body often contains subject-authored content; also KB content) can inject instructions that exfiltrate other chunks. Known class ([[mod-109]] ex-05 adjacent). |
| **I — Identifying** (memorisation / extraction from hosted model) | N/A for Anthropic (no training on API) | Hosted model does not train on API traffic; recorded per contract. Non-applicable with explicit reason. |
| **U — Unintervenability** (how subject objects to third-country processing) | Applies | Opt-out on purpose #2 does not disable purpose #1; subject-facing opt-out limited to account closure. Log as rights-posture row. |

#### 2.3.4 Flow F14 / F15 — telemetry ingest (P4 → P5 → DS-3)

| Card | Decision | Rationale |
|---|---|---|
| **D — Detecting** (existence-of-record inference) | Applies (low) | Log retention 14d is a surface for existence inference; mitigated by access controls. |
| **D — Data Disclosure** (log store leak) | Applies | Logs contain DE-7 / DE-8 (prompt, completion) including Art. 9 content; redaction at ingest is imperfect. |
| **N — Non-compliance** (retention vs operational need) | Applies | 14d is already a retention reduction from 180d; justify operational need per log class; document. |
| **L — Linking** (observational linking across sessions) | Applies | Logs carry `subject_id`; join across requests gives a behavioural picture. |
| **U — Unawareness** (purpose #2 opt-out covers telemetry use for analytics) | Applies | Verify downstream analytics joins on opt-out (see F17/F18). |

#### 2.3.5 Flow F17 / F18 — analytics (DS-3 → P6 → DS-4)

| Card | Decision | Rationale |
|---|---|---|
| **I — Identifying** (small-cluster re-identification) | Applies | Topic clusters with k < 50 risk re-identification; need enforcement, not reporting. |
| **D — Data Disclosure** (MV downstream to EE-4) | Applies | Internal consumers read `DS-4`; MV queries can be joined with other internal identifiers. |
| **N — Non-compliance** (purpose-limitation + opt-out enforcement) | Applies | Opt-out on purpose #2 must filter at F17 or F18. CI gate exists on purpose tag; k-gate enforcement open. |
| **L — Linking** (longitudinal labels per subject) | Follow-up | If MV ever carries `subject_id` for a "per-subject topic profile", this becomes high-severity. Current design: no `subject_id`; verify. |
| **U — Unintervenability** (right to object to purpose #2) | Applies | Backfill on opt-out: on toggle, remove subject's records from DS-3/DS-4 aggregates. Open question from [[exercise-01]] §2.8. |

#### 2.3.6 Flow F9 / F10 / F13 — agent surface (P4 ↔ EE-2 → EE-1)

| Card | Decision | Rationale |
|---|---|---|
| **D — Data Disclosure** (cross-subject retrieval leak into reply) | Applies | Retrieval bug can surface another subject's chunk into current reply; human agent may miss. High severity. See [[mod-111]] ex-03 rank 1. |
| **N — Non-repudiation** (agent action on another subject's ticket) | Applies | Agent action log must be tamper-evident; log DE-13 with HMAC. Modest severity under current access controls. |
| **U — Unawareness** (subject unaware of AI-drafted content) | Applies | Art. 13 disclosure of AI-use is required; verify copy. |
| **I — Identifying** (agent-side re-identification of pseudonymised content) | N/A | Agent is authorised to see subject identity already. |
| **D — Detecting** (workforce monitoring observation chain) | Applies | Purpose #3 agent coaching telemetry — workforce privacy; WP29 2/2017 applies. |

### 2.4 Consolidated threat register (post-dedup)

After the room, scribe dedups and ranks. The register below is the
compressed result — 24 entries after dedup from the 35 cards
pulled. Each row has: flow, category, one-line threat, initial
score (L × I on 1–5), owner, decision.

| # | Flow | Category | Threat | Score | Owner | Decision |
|---|---|---|---|---|---|---|
| 1 | F9 | D-Disc | Cross-subject retrieval leak surfaces in agent-visible draft | 4 × 4 | ML Lead | Retrieval partition eval + output filter — maintained; see [[mod-111]] ex-03 |
| 2 | F11 | D-Disc | Prompt-injection exfiltration via retrieved content | 4 × 4 | Sec Eng | System prompt hardening + jailbreak classifier + indirect-injection probe set — maintained |
| 3 | F11 | N-Comp | Chapter V / Schrems II on EEA→US transfer | 1 × 5 | Legal | SCCs Module 2 + EU residency — in place |
| 4 | F3-F5 | I-Ident | Embedding-space re-id (model-inversion / near-duplicate) | 2 × 4 | Priv Eng | MIA audit + output filter; monitor new research |
| 5 | F17-F18 | I-Ident | Small-cluster re-id in topic MV (k-anonymity) | 2 × 3 | Priv Eng | k ≥ 50 cluster floor — enforce in CI (not just report); backlog item B-01 |
| 6 | F14-F15 | D-Disc | Log store leak (prompt/completion) | 2 × 4 | Sec Eng | Retention reduced 180 → 14 days; access-logged |
| 7 | F17-F18 | N-Comp | Purpose-limitation breach on opt-out | 2 × 3 | Priv Eng | Join on opt-out at F17; backfill on toggle — backlog B-02 |
| 8 | F3-F5 | L-Link | Appropriation / purpose creep in retrieval use | 4 × 2 | Priv Eng | Art. 13/14 notice updated; consultation panel refresh |
| 9 | F1 | D-Disc | Over-collection at intake (subject volunteers more than needed) | 3 × 3 | Backend Lead | Intake UI copy update; PII pre-scan tuning |
| 10 | F1 | U-Unaware | Notice does not mention AI purpose / sub-processor | 1 × 4 | Priv Eng | Notice copy verified — green |
| 11 | F9 | U-Unaware | Subject unaware reply is AI-drafted | 3 × 3 | Product + Legal | Pre-reply disclosure ("AI-drafted, agent-reviewed") on first contact |
| 12 | F11 | L-Link | Vendor-side cross-request linking | 2 × 3 | Legal | Clarify DPA §5.2 (vendor logging shape); backlog B-03 |
| 13 | F14-F15 | D-Detect | Existence-of-record inference via log access | 2 × 2 | Sec Eng | Access control + audit; accept |
| 14 | F14-F15 | L-Link | Observational linking across sessions in logs | 3 × 2 | Sec Eng | Access scoping; aggregation at analytics |
| 15 | F17-F18 | L-Link | Longitudinal per-subject label (if MV grows a `subject_id`) | 1 × 4 | Priv Eng | Invariant check in CI — no `subject_id` column in DS-4; backlog B-04 |
| 16 | F17-F18 | U-Uninterven | Opt-out backfill into existing MV | 3 × 3 | Priv Eng | Backfill job; backlog B-02 |
| 17 | F9 | D-Disc | Attachment thumbnail retention (open in DFD) | 2 × 3 | Backend Lead | Resolve retention; backlog B-05 |
| 18 | F11 | D-Disc | Vendor incident (SOC 2 scope not current) | 1 × 4 | Procurement | Annual vendor-risk review — in cadence |
| 19 | F5 F6 | N-Comp | Vector store cross-region misconfiguration | 1 × 4 | SRE | Tenant-isolation automated monthly test — maintained |
| 20 | F10/F16 | N-Repud | Agent action log tamper evidence | 2 × 2 | SRE | HMAC chain on DE-13 — in place |
| 21 | F10 | D-Detect | Workforce monitoring observation chain (purpose #3) | 3 × 2 | HR Ops | Workforce LIA; union agreement — in place |
| 22 | F18 | U-Unaware | Internal consumers may miss purpose tag | 1 × 3 | Priv Eng | Data catalog purpose_tag CI gate — in place |
| 23 | F11 | N-Comp | Completion retention clause in DPA (vendor-side) | 2 × 3 | Legal | Clarify DPA clause; backlog B-06 |
| 24 | F9 | D-Disc | Severe-advice (health-adjacent) hallucination into reply | 3 × 5 | CX Ops + Priv Eng | Severe-advice classifier + supervisor review — maintained |

Row count (24 after dedup) is in the expected band for a 2-hour
LINDDUN GO on a nontrivial AI system. More rows than ~40 suggests
the session over-ran; fewer than ~10 suggests the facilitator
pruned too aggressively.

### 2.5 Backlog — follow-ups the session opens

```
B-01  Enforce k ≥ 50 at F18 in CI (not reporting). Owner: Priv Eng. Due: 2026-10-30.
B-02  Opt-out enforcement join at F17; backfill on toggle. Owner: Priv Eng. Due: 2026-11-15.
B-03  Clarify Anthropic DPA §5.2 on vendor-side logging. Owner: Legal. Due: 2026-11-01.
B-04  Invariant CI check: no `subject_id` column in DS-4. Owner: Priv Eng. Due: 2026-10-22.
B-05  Resolve attachment thumbnail retention (open from [[exercise-01]] §2.8). Owner: Backend Lead. Due: 2026-10-30.
B-06  Clarify vendor completion-retention clause in DPA. Owner: Legal. Due: 2026-11-01.
```

Every row in the register that reads "backlog" ties to a B-id in
this file. Every B-id has an owner and a due date. A backlog item
that has drifted > 30 days past due flags red on the weekly
privacy-review dashboard ([[mod-111]] ex-02).

### 2.6 Facilitator notes

```
Calibration notes:
- The room initially rated #4 (embedding-space re-id) at 4×4 by
  analogy to recent LLM-memorisation press. We walked the group
  through the measured MIA rate (TPR@FPR=0.01 = 0.04 vs 0.10
  threshold; see [[mod-105]] ex-01) and settled on 2×4. Evidence-
  anchored scoring, not analogy.
- #5 (small-k re-id) was initially N/A because "we have a k gate"
  — the gate is reported, not enforced. Correction: Applies with
  mitigating control planned (B-01). Lesson: "we have X" requires
  "and X is enforced" to count.
- #11 (subject unaware of AI-drafted content) was debated. Legal
  position: Art. 13 requires disclosure in principle; Product
  position: subject expectation is set elsewhere. Resolution:
  log as Applies, Priv Eng + Legal co-own copy update.

Dissent captured:
- Backend Lead questioned #9 (over-collection at intake) — the
  subject chooses what to write. Logged as dissent; mitigation
  (UI copy + PII pre-scan tuning) still proceeds because the
  harm is a subject-side harm.

Session mechanics:
- Facilitator did not score cards. Owner of a flow did not score
  their own flow. Dissent surfaced on two cards and was captured.
- 35 cards pulled; 11 dedup'd into 24 register rows. Session
  ended 10 minutes under budget, which is correct for GO.

Follow-ups:
- B-01 through B-06 queued.
- Deep dive candidate for [[exercise-03]] MAESTRO: F11/F12
  prompt-injection path. Rationale: the row with the widest
  blast radius and the thinnest current defence.
- PRAM overlay ([[exercise-04]]) will cross-tag every row with
  the nine PDAs.
- Next GO session: 2027-01, or sooner on major model-version
  change.
```

### 2.7 Diff-vs-prior

If a previous session exists, `diff-vs-prior.md` captures:

```
- Closed: #4 (embedding-space re-id) previously planned; MIA audit
  now a measured ongoing control. Closed on 2026-09-11.
- New: #15 (longitudinal per-subject label in MV) — introduced by
  the purpose #2 opt-out backfill discussion.
- Rescored: #2 (prompt-injection) from 3×4 to 4×4 after 2026-09
  red-team report (ASR 0.07).
- Ownership change: #7 ownership moved from ML Lead to Priv Eng
  after the purpose-tag CI gate was handed to Priv Eng.
```

Diffs keep the register honest. A GO session that produces the
same register twice is not working.

### 2.8 How the register feeds downstream

| Downstream exercise | Reads | Uses for |
|---|---|---|
| [[exercise-03]] LINDDUN MAESTRO | One row (#2) + F11/F12 | Deep per-layer analysis |
| [[exercise-04]] NIST PRAM overlay | Every row | Cross-map to the 9-PDA taxonomy |
| [[exercise-05]] misuse personas | External entities + top rows | Attach adversarial persona per EE |
| [[exercise-06]] PbD checkpoints | Full register | Verify by-design controls landed |
| [[mod-111]] ex-01/02 DPIA | Register + DFD | Fold into DPIA §(c) and Step 5 |

A LINDDUN GO register that no downstream exercise reads is
unused output. The register is a live document, not a workshop
artefact.

## 3. Implementation / artefact shape

```
linddun-go/
├── session-plan.md         # §2.1
├── threat-cards.md         # §2.3 — one row per pulled card
├── threat-register.md      # §2.4 — consolidated
├── backlog.md              # §2.5 — B-ids
├── facilitator-notes.md    # §2.6 — calibration, dissent, follow-ups
├── diff-vs-prior.md        # §2.7 — delta from the prior session
└── README.md               # how-to-read; next session due date
```

All markdown. The file layout is the same each session so diffs
surface what changed. The directory is versioned alongside the
DFD; a DFD change ([[exercise-01]]) triggers a scheduled GO
refresh even if no code changed.

## 4. Validation steps

1. **Every pulled card has a decision.** Applies / Does-not-apply
   / Needs-follow-up — no blanks. A blank row is an abandoned
   card.
2. **"Does-not-apply" rows have a one-sentence reason.** "N/A"
   alone fails. "Intake is already identified, so I-Ident does
   not apply" passes.
3. **Dedup preserves the loudest card.** If two cards described
   the same threat, the row with the stricter rationale wins;
   dropped card is listed in `facilitator-notes.md`.
4. **Every register row has an owner** that is a person or team,
   not "privacy". Ownership ambiguity is the single biggest
   predictor that the row dies.
5. **Scores are evidence-anchored.** A score without an evidence
   pointer (metric, prior red-team, measured incident rate) is a
   calibration risk. Flag such rows in facilitator-notes.
6. **Backlog items tie back to register rows.** Every "Decision:
   backlog" row cites a B-id; every B-id has an owner, a due date,
   and a parent row.
7. **Diff-vs-prior is present** if a prior session exists. A GO
   session with no delta from a prior one is either stable (rare)
   or lazy.
8. **Session mechanics respected.** Facilitator did not score the
   cards; flow owner did not score their own flow. Dissent was
   logged in-session, not after.
9. **Row count is reasonable.** 10–40 rows after dedup is the
   expected band for a nontrivial system; outside the band triggers
   a facilitation review.
10. **Register feeds the next artefact.** At least one downstream
    exercise ([[exercise-03]]–[[exercise-06]]) cites a specific
    register row.

## 5. Rubric

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| Session plan names facilitator (not system owner), scribe, attendees spanning engineering + product + legal + ops; timebox explicit | 1 | — |
| Cards pulled cover all 7 LINDDUN categories on at least one flow each; high-value flows have ≥ 3 cards each | 2 | Coverage check |
| Decisions on every card (Applies / N/A / Follow-up) with one-line rationale; no blanks | 2 | — |
| Register dedupes cards into prioritised rows; each row has flow, category, threat line, score, owner, decision | 2 | — |
| Backlog items (B-ids) with owners, due dates; each maps to a register row | 1 | — |
| Facilitator notes capture calibration, dissent, and follow-up handoffs ([[exercise-03]]–[[exercise-06]]) | 1 | — |
| Diff-vs-prior present (or explicitly first-session) | 1 | — |

Automatic failures:

- One category completely absent from the register. LINDDUN GO
  covers all 7 at least once.
- Owner column empty.
- Scores applied without any evidence anywhere in the register.
- "Session plan" that lists the system owner as the facilitator.
  Facilitation and scoring are separate roles.
- Backlog without due dates.
- No handoff to any downstream exercise. The register is dead
  paper.

## 6. Common mistakes

- **Facilitator-as-system-owner.** The flow owner has the deepest
  model and the least objectivity. Rotate the facilitator role
  across privacy engineering, not the system team.
- **Pulling all 7 category cards for every flow.** LINDDUN GO is
  deliberately coarser than LINDDUN PRO. Pulling all 7 everywhere
  burns the timebox and dilutes the rationale. ~3 cards per
  high-value flow.
- **Scoring by analogy.** "That looks like the LLM-memorisation
  story in the press, so 4×4" is unanchored. Anchor on measured
  or comparable-system baseline (MIA rate, red-team ASR, vendor
  incident history).
- **"We have a control" without evidence it's enforced.** The
  k-anonymity-reported-not-enforced example in §2.6 is the
  canonical failure mode. Convert every "we have X" to "X is
  enforced at F# by this test".
- **Dropping follow-ups on the floor.** "Needs-follow-up" without
  a B-id is a buried finding. B-ids with due dates survive;
  bare prose does not.
- **No dissent recorded.** A LINDDUN GO session with zero dissent
  is either exceptionally aligned or (more likely) truncated.
  Dissent is signal, not noise.
- **One-and-done.** The register is a living document on the same
  refresh cadence as the DFD. Run GO on every major model-version
  change and at least yearly.
- **No evidence pointer on "closed" rows.** When a row is closed
  because a control shipped, the row cites the PR, the test, or
  the eval. Prose closure invites re-opening next quarter.

## 7. References

- LINDDUN — official project site, methodology, and LINDDUN GO
  card deck.
  <https://linddun.org/>.
- NIST — *Privacy Framework v1.0* (2020).
  <https://www.nist.gov/privacy-framework>.
- NIST — *Privacy Risk Assessment Methodology (PRAM)*.
  <https://www.nist.gov/privacy-framework/resource-repository/browse/privacy-risk-assessment-methodology-pram>.
- NIST — *AI Risk Management Framework 1.0* (2023).
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- NIST — *AI RMF Generative AI Profile*, NIST AI 600-1 (2024).
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- OWASP — *Machine Learning Security Top 10*.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- OWASP — *Top 10 for LLM Applications*.
  <https://owasp.org/www-project-top-10-for-large-language-model-applications/>.
- MITRE — *ATLAS*.
  <https://atlas.mitre.org/>.
- Article 29 Working Party — *Opinion 2/2017 on data processing at
  work* (WP249). <https://ec.europa.eu/newsroom/article29/items/610169>.
