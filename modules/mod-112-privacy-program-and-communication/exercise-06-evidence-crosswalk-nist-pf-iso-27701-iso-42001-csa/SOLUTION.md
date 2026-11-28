# Exercise 06 — Evidence Crosswalk — NIST PF / ISO 27701 / ISO 42001 / CSA — Reference Solution

## 1. Solution overview

This is a **crosswalk + evidence-management exercise**. The
learner builds the **one-system crosswalk** that lets a single
AI system evidence obligations across four widely used
frameworks at once:

- **NIST Privacy Framework 1.0** — the organisation-level
  privacy outcomes (Identify-P / Govern-P / Control-P /
  Communicate-P / Protect-P).
- **ISO/IEC 27701:2019** — the PIMS extension to ISO/IEC 27001,
  with Annex A (controller) and Annex B (processor) controls.
- **ISO/IEC 42001:2023** — the AI management-system standard,
  with clauses 4–10 and Annex A.
- **CSA AI Controls Matrix** — the Cloud Security Alliance's
  AI-specific control set (as a production-side AI-controls
  frame used alongside ISO 42001).

The crosswalk's purpose is single-source-of-truth evidence:
every piece of privacy engineering output (a DPIA, a datasheet,
an ML-BoM, a redactor golden test, a model card, a DSR audit
trail, a PRB decision log) evidences obligations in all four
frameworks simultaneously. The crosswalk maps each piece of
evidence to each framework's hook so the organisation never
duplicates evidence.

Scope note: this is not a comprehensive mapping of each
framework to the others; such a mapping exists at the
standards-body level. This is a *per-organisation* crosswalk
indexed by the **evidence artefact**, not by the clause.
Evidence-indexed crosswalks are what internal audit and
certification bodies actually consume.

The assessable output is five artefacts:

1. **The crosswalk itself** (§2.2) — artefact × framework-hook
   matrix for one system.
2. **An evidence-manifest file** (§2.3) — the pinned CSV an
   auditor reads.
3. **A gap report** (§2.4) — framework hooks with no evidence.
4. **A reconciliation plan** (§2.5) — how gaps become new
   evidence or justified non-applicability.
5. **A review checklist** (§2.6) used quarterly by the AI
   governance lead.

## 2. Worked answer

### 2.1 Why evidence-indexed crosswalks

Framework-indexed crosswalks (framework A clause 1.2 → framework
B clause 3.4) tell you the relationship between the two standards
but do not tell you whether you have evidence for either.
Evidence-indexed crosswalks flip the index: for each evidence
artefact your organisation actually maintains, which clauses of
which frameworks does it satisfy?

This makes four things true that framework-indexed crosswalks
cannot make true:

- **Observable.** The audit question "do you have evidence for
  CSA AI 3.1?" becomes a lookup, not a conversation.
- **Deduplicating.** If a redactor golden test satisfies NIST
  PF `PR.DS-P1`, ISO 27701 A.7.4.5, ISO 42001 A.7.6, and CSA
  AI DSP-02, you maintain one evidence artefact.
- **Gap-detecting.** Framework hooks with zero rows in the
  crosswalk are explicit gaps. The gap report (§2.4) surfaces
  them.
- **Reuse-enforcing.** New artefacts are checked against the
  crosswalk at authoring time, and reviewers ask "which
  crosswalk row does this fill or extend?" before accepting
  a new artefact into the manifest.

### 2.2 The crosswalk — matrix shape

The crosswalk is one row per evidence artefact, one column per
framework. Each cell is either a specific clause / control ID
(or a comma-separated list) or `—` for not-applicable.

Example — for the fictional Atlas-Retrieve v2.3 system from
[[exercise-03]]:

| Artefact | NIST PF 1.0 | ISO/IEC 27701:2019 | ISO/IEC 42001:2023 | CSA AI Controls Matrix |
|---|---|---|---|---|
| Per-system ROPA row (`records-of-processing/atlas.csv`) | `ID.IM-P1`, `ID.IM-P2` | A.7.2.8, B.8.2.6 | cl. 7.5, A.4.3 | DGV-03 |
| DPIA ([[mod-111]] exercise-01) | `ID.RA-P1..5` | A.7.2.5, B.8.2.3 | cl. 6.1.4, A.5.2, A.5.3 | RAM-01, RAM-02 |
| Dataset datasheet ([[mod-103]] exercise-01) | `ID.IM-P1`, `ID.IM-P8` | A.7.2.2, A.7.3.X | A.4.3, A.7.2 | DGV-01, DGV-02 |
| Consent & legal-basis propagation ([[mod-103]] exercise-02) | `CT.PO-P1`, `CT.DM-P1` | A.7.2.1, A.7.2.2 | A.7.2 | DGV-04 |
| Data minimisation gates ([[mod-103]] exercise-03) | `CT.DM-P4`, `PR.DS-P1` | A.7.4.5 | A.7.6 | DSP-02 |
| Tokenisation / privacy-vault ([[mod-103]] exercise-04) | `PR.DS-P2` | A.7.4.6 | A.7.6 | DSP-03 |
| ML-BoM / provenance slice ([[mod-103]] exercise-06) | `ID.IM-P1`, `ID.SC-P1` | A.7.2.4 | A.7.5 | DGV-05 |
| Redactor config & golden tests ([[mod-104]]) | `PR.DS-P1` | A.7.4.5, A.7.4.6 | A.7.6, A.6.2.8 | DSP-02, DSP-04 |
| Memorisation / MIA evaluation ([[mod-105]]) | `PR.DS-P4`, `DE.AE-P` | A.7.4.X | A.5.4, A.6.2.4 | MOG-03 |
| DP accountant & report ([[mod-106]]) | `PR.DS-P1`, `PR.DS-P2` | A.7.4.6 | A.7.6 | DSP-01 |
| Per-tenant ACL design + tests ([[mod-109]] exercise-01) | `PR.AC-P1..5` | A.6.X, A.7.3.X | A.6.2.4, A.6.2.8 | AIS-05, IAM-02 |
| Cross-tenant negative tests ([[mod-109]] exercise-02) | `PR.AC-P1`, `PR.PS-P5` | A.6.X | A.6.2.4 | AIS-06 |
| Prompt/completion logging policy ([[mod-109]] exercise-03) | `CT.PO-P1`, `CT.DM-P1` | A.7.3.2 | A.6.2.8 | DSP-04 |
| Redact-before-log pipeline ([[mod-109]] exercise-04) | `PR.DS-P1`, `PR.DS-P2` | A.7.4.5 | A.7.6 | DSP-02 |
| Agent tool-scope matrix ([[mod-109]] exercise-05) | `CT.PO-P3`, `PR.AC-P4` | A.7.4.X | A.9.X | AIS-04 |
| System card privacy slice ([[mod-109]] exercise-06, [[exercise-03]]) | `CM.PO-P1..3`, `CM.AW-P5` | A.7.3.2 | A.8.5 | AIS-03 |
| DSR runbook ([[mod-110]] exercise-01) | `CT.DM-P8`, `CM.AW-P` | A.7.3.X | A.9.X | DGV-06 |
| DSR audit trail ([[mod-110]] exercise-07) | `GV.AT-P1`, `DE.CM-P1` | A.7.3.X | A.6.2.8 | DGV-06, MOG-02 |
| Unlearning / erasure pipeline ([[mod-110]] exercise-02..06) | `CT.DM-P8` | A.7.3.X | A.7.6 | DGV-06 |
| GDPR Art. 35 DPIA ([[mod-111]] exercise-01) | `ID.RA-P3..5` | A.7.2.5, B.8.2.3 | cl. 6.1.4, A.5.2..5.5 | RAM-01, RAM-02 |
| ICO DPIA shape ([[mod-111]] exercise-02) | `ID.RA-P3` | A.7.2.5 | cl. 6.1.4 | RAM-02 |
| NIST PRAM worksheet ([[mod-111]] exercise-03) | `ID.RA-P1..5` | A.7.2.5 | cl. 6.1.4 | RAM-02 |
| EDPB Opinion 28 / CNIL sheets ([[mod-111]] exercise-04) | `ID.RA-P3` | A.7.2.5 | A.5.4, A.5.5 | RAM-02 |
| HIPAA trigger map ([[mod-111]] exercise-05) | `ID.RA-P3` | A.7.2.5 | A.5.4 | — (sector overlay) |
| Regulator-facing bundle ([[mod-111]] exercise-06) | `CM.PO-P2`, `CM.AW-P` | A.7.2.X | cl. 7.5, A.8.3 | AIS-03 |
| ISO 42001 AIMS SoA ([[mod-111]] exercise-07) | `GV.PO-P1..4` | cl. 5.2 | cl. 6.1.3 | GOV-01 |
| Team charter ([[exercise-01]]) | `GV.PO-P1..4` | cl. 5.2 | cl. 5.1, A.3.2 | GOV-02 |
| DPO partnership model ([[exercise-02]]) | `GV.MT-P1..2` | cl. 6.X | cl. 5.3, A.3.2 | GOV-03 |
| Model-card privacy slice ([[exercise-03]]) | `CM.PO-P1..3` | A.7.3.2 | A.8.5, A.5.3 | AIS-03 |
| PRB decision log ([[exercise-04]]) | `GV.MT-P` | cl. 9.X | cl. 9.3, A.3.3 | GOV-04 |
| Incident response drill ([[exercise-05]]) | `RS.CO-P` | A.5.X (27001) | cl. 10.2, A.8.4 | MOG-04 |

The crosswalk is maintained in the system's governance
directory; one CSV per system (see §2.3).

### 2.3 Evidence-manifest file (CSV)

The crosswalk is operationalised as a CSV so it is diffable,
queryable, and signed. One row per evidence artefact. Every
evidence pointer is a pinned path (file + version / hash).

```csv
artefact_id,title,path,pinned_version,owner_role,nist_pf,iso_27701,iso_42001,csa_ai,last_reviewed,next_review,notes
EV-001,Per-system ROPA row,records-of-processing/atlas.csv,2026-q1,DPO + Data platform lead,"ID.IM-P1,ID.IM-P2","A.7.2.8,B.8.2.6","cl.7.5,A.4.3","DGV-03",2026-01-15,2026-04-15,—
EV-002,DPIA Art. 35,dpia/atlas-retrieve.pdf,v2.3-2025-10-01,DPO,"ID.RA-P1,ID.RA-P2,ID.RA-P3,ID.RA-P4,ID.RA-P5","A.7.2.5,B.8.2.3","cl.6.1.4,A.5.2,A.5.3","RAM-01,RAM-02",2025-10-01,2026-10-01,delta required at v2.4
EV-003,Dataset datasheet,datasheets/atlas-corpus.md,v1.3-2025-12,Data platform lead,"ID.IM-P1,ID.IM-P8","A.7.2.2","A.4.3,A.7.2","DGV-01,DGV-02",2025-12-01,2026-06-01,—
EV-004,Consent & legal-basis propagation,pipelines/consent.yaml,sha256:a1b2…,Data platform lead + DPO,"CT.PO-P1,CT.DM-P1","A.7.2.1,A.7.2.2","A.7.2","DGV-04",2026-01-10,2026-04-10,—
EV-005,Data minimisation gates,pipelines/minimisation/,sha256:7c3e…,Data platform lead,"CT.DM-P4,PR.DS-P1","A.7.4.5","A.7.6","DSP-02",2026-01-15,2026-04-15,—
EV-006,Tokenisation / vault,services/tokenisation/config.yaml,sha256:9d1f…,Data platform lead,"PR.DS-P2","A.7.4.6","A.7.6","DSP-03",2026-01-10,2026-04-10,—
EV-007,ML-BoM / provenance,mlbom/atlas-retrieve-v2.3.json,v2.3,Retrieval tech lead,"ID.IM-P1,ID.SC-P1","A.7.2.4","A.7.5","DGV-05",2026-02-01,2026-05-01,—
EV-008,Redactor config + golden tests,redactors/logs/retrieval.yaml + tests/redactors/retrieval/,sha256:b4a0…,Retrieval tech lead,"PR.DS-P1","A.7.4.5,A.7.4.6","A.7.6,A.6.2.8","DSP-02,DSP-04",2026-01-20,2026-04-20,parity report quarterly
EV-009,Memorisation / MIA evaluation,tests/memorisation/,sha256:ab12…,Retrieval tech lead,"PR.DS-P4,DE.AE-P","A.7.4.X","A.5.4,A.6.2.4","MOG-03",2026-02-01,2026-05-01,next re-eval 2026-03-04
EV-010,DP accountant report,training/<not applicable>/dp.yaml,—,—,"PR.DS-P1,PR.DS-P2","A.7.4.6","A.7.6","DSP-01",—,—,DP not engaged for this system; marked N/A with reasoning
EV-011,Per-tenant ACL design + tests,docs/retrieval/acl-design.md + tests/retrieval/acl/,sha256:c6e3…,Retrieval tech lead,"PR.AC-P1,PR.AC-P2,PR.AC-P3,PR.AC-P4,PR.AC-P5","A.6.X,A.7.3.X","A.6.2.4,A.6.2.8","AIS-05,IAM-02",2026-01-15,2026-04-15,—
EV-012,Cross-tenant negative tests,tests/retrieval/cross-tenant/,sha256:f0b2…,Retrieval tech lead,"PR.AC-P1,PR.PS-P5","A.6.X","A.6.2.4","AIS-06",2026-01-15,2026-04-15,—
EV-013,Logging policy,docs/logging/policy.md,v1.4-2026-01,DPO + Retrieval tech lead,"CT.PO-P1,CT.DM-P1","A.7.3.2","A.6.2.8","DSP-04",2026-01-05,2026-07-05,—
EV-014,Redact-before-log pipeline,pipelines/logs/redact.yaml,sha256:d8a4…,Retrieval tech lead,"PR.DS-P1,PR.DS-P2","A.7.4.5","A.7.6","DSP-02",2026-01-10,2026-04-10,—
EV-015,Agent tool-scope matrix,docs/agents/tool-scope-matrix.md,v1.2-2025-11,Retrieval tech lead,"CT.PO-P3,PR.AC-P4","A.7.4.X","A.9.X","AIS-04",2025-11-15,2026-05-15,—
EV-016,System card privacy slice,cards/atlas-retrieve-v2.3.md,v2.3-2026-02,Retrieval tech lead + PM,"CM.PO-P1,CM.PO-P2,CM.PO-P3,CM.AW-P5","A.7.3.2","A.8.5","AIS-03",2026-02-01,2026-08-01,—
EV-017,DSR runbook,runbooks/dsr.md,v2.0-2026-01,DPO + Platform,"CT.DM-P8,CM.AW-P","A.7.3.X","A.9.X","DGV-06",2026-01-20,2026-07-20,—
EV-018,DSR audit trail,reports/dsr-audit/<quarter>.jsonl,2026-Q1,DPO + Platform,"GV.AT-P1,DE.CM-P1","A.7.3.X","A.6.2.8","DGV-06,MOG-02",2026-04-01,2026-07-01,—
EV-019,Unlearning / erasure pipeline,pipelines/erasure/,sha256:e2f1…,Data platform lead,"CT.DM-P8","A.7.3.X","A.7.6","DGV-06",2026-01-30,2026-04-30,—
EV-020,Regulator-facing bundle,bundles/atlas/2026-02-01.zip,sha256:7a9d…,DPO,"CM.PO-P2,CM.AW-P","A.7.2.X","cl.7.5,A.8.3","AIS-03",2026-02-01,2026-05-01,—
EV-021,ISO 42001 AIMS SoA (atlas rows),aims/soa.csv,v1.1-2026-01,AI governance lead,"GV.PO-P1,GV.PO-P2,GV.PO-P3,GV.PO-P4","cl.5.2","cl.6.1.3","GOV-01",2026-01-10,2027-01-10,—
EV-022,Team charter,charters/retrieval-serving.md,v1.0-2026-01,Retrieval tech lead,"GV.PO-P1,GV.PO-P4","cl.5.2","cl.5.1,A.3.2","GOV-02",2026-01-01,2027-01-01,—
EV-023,DPO partnership model,docs/dpo-partnership.md,v1.0-2026-01,DPO + Director of Eng,"GV.MT-P1,GV.MT-P2","cl.6.X","cl.5.3,A.3.2","GOV-03",2026-01-01,2027-01-01,—
EV-024,PRB decision log,governance/prb-log.csv,2026-Q1,DPO + AI governance lead,"GV.MT-P","cl.9.X","cl.9.3,A.3.3","GOV-04",2026-03-31,2026-06-30,—
EV-025,Incident response drill findings,drills/2026-03-15.md,2026-03-15,AI governance lead,"RS.CO-P","A.5.X (27001)","cl.10.2,A.8.4","MOG-04",2026-03-15,2026-09-15,—
```

Signing: the manifest file is signed by two roles — the DPO
and the AI governance lead — and the signature is a detached
file (`manifest.csv.sig`) under version control.

### 2.4 Gap report

The gap report lists framework hooks for which the manifest
has no row, grouped by framework and severity.

For the Atlas-Retrieve crosswalk above, example gaps that the
reviewer would flag:

```markdown
# Evidence Gap Report — Atlas-Retrieve v2.3 — 2026-02-01

## NIST PF 1.0 gaps
| Hook | Description | Severity | Proposed evidence | Owner | Due |
|---|---|---|---|---|---|
| `GV.AT-P2` | Workforce training | Medium | Add training record for Retrieval team + DPO | Retrieval tech lead + People Ops | 2026-04-01 |
| `CT.DM-P5` | Secure destruction | Low | Confirm log retention destruction evidence for 30-day purge | Retrieval tech lead | 2026-04-15 |

## ISO 27701 gaps
| Hook | Description | Severity | Proposed evidence | Owner | Due |
|---|---|---|---|---|---|
| A.7.5 | Transfers of PII | Medium | Add TIA pointer to manifest if any transfers exist | DPO | 2026-04-01 |
| A.7.2.4 | PII minimisation objectives | Low | Add minimisation-objective statement to datasheet | Data platform lead | 2026-05-01 |

## ISO 42001 gaps
| Hook | Description | Severity | Proposed evidence | Owner | Due |
|---|---|---|---|---|---|
| A.10.3 | Suppliers | Medium | Add processor register pointer (even if N/A); state so | DPO + legal | 2026-04-01 |
| A.5.5 | Societal impacts | Medium | Add short societal-impact memo to DPIA v2.4 | DPO | 2026-04-15 |

## CSA AI Controls Matrix gaps
| Hook | Description | Severity | Proposed evidence | Owner | Due |
|---|---|---|---|---|---|
| MOG-01 | Model monitoring | Medium | Add link to model-performance dashboard — not privacy-owned but cross-referenced | AI governance lead | 2026-04-15 |
| AIS-02 | Secure development lifecycle | Low | Add pointer to SDLC doc from AIMS | AI governance lead | 2026-05-15 |
```

### 2.5 Reconciliation plan

Each gap becomes one of three dispositions:

1. **Add evidence.** Author / collate the missing artefact;
   open a row in the manifest; cite the plan due date.
2. **Reuse existing evidence.** Point the manifest row at an
   artefact that already covers the hook; no new authoring.
3. **Non-applicability (with justification).** Mark the hook
   N/A with a specific condition that would flip it to
   applicable. Blanket "not relevant" is not acceptable.

The reconciliation plan is a dated to-do list under the
governance directory:

```markdown
# Reconciliation Plan — Atlas-Retrieve — 2026-02-01

| Gap | Disposition | Target evidence | Owner | Due |
|---|---|---|---|---|
| NIST PF `GV.AT-P2` | Add | training-records/retrieval-q1.md | Retrieval TL + People Ops | 2026-04-01 |
| NIST PF `CT.DM-P5` | Reuse | pipelines/logs/retention.yaml (already in EV-013 — update row) | Retrieval TL | 2026-02-15 |
| ISO 27701 A.7.5 | N/A with justification | No cross-border transfers; EU-only deployment confirmed in DPIA §2.5 | DPO | 2026-03-01 |
| ISO 27701 A.7.2.4 | Add | Add minimisation-objective statement to datasheet v1.4 | Data platform lead | 2026-05-01 |
| ISO 42001 A.10.3 | N/A with justification | No new processors for this system since v2.2 refresh; vendor register unchanged | DPO + legal | 2026-04-01 |
| ISO 42001 A.5.5 | Add | Societal-impact memo in DPIA v2.4 delta | DPO | 2026-04-15 |
| CSA MOG-01 | Cross-reference | Link model-performance dashboard URL as EV-026 | AI governance lead | 2026-04-15 |
| CSA AIS-02 | Add | Link to AIMS SDLC doc from EV-021 | AI governance lead | 2026-05-15 |
```

### 2.6 Review checklist (quarterly, used by AI governance lead)

- [ ] Every row in the manifest points to a path that exists
      and is on its pinned version.
- [ ] Every row's `last_reviewed` is within the stated review
      window.
- [ ] Every row's `next_review` is in the future and within 12
      months.
- [ ] Every framework hook that should apply is either
      covered by a row or explicitly justified N/A.
- [ ] Gap report is current (dated this quarter).
- [ ] Reconciliation-plan items past due are escalated.
- [ ] Signature file (`manifest.csv.sig`) resolves.
- [ ] DPO + AI governance lead both sign.
- [ ] Manifest + gap report filed into [[mod-111]]
      exercise-06 regulator bundle on the next refresh.
- [ ] AIMS SoA ([[mod-111]] exercise-07) rows cite the
      manifest row ID as `evidence_ref`.
- [ ] ISO 27701 PIMS evidence pack cites the manifest.
- [ ] No duplicate evidence authoring in the quarter (cross-
      check against prior-quarter manifest).

### 2.7 Framework-hook notes

Short notes on each framework the crosswalk uses — enough to
make the ID columns readable without opening the standard.

- **NIST Privacy Framework 1.0.** Core organised into
  five Functions: Identify-P, Govern-P, Control-P,
  Communicate-P, Protect-P. Each has Categories (e.g.,
  `ID.IM-P` inventory and mapping) and Subcategories (e.g.,
  `ID.IM-P1`). The crosswalk cites subcategories.
- **ISO/IEC 27701:2019.** Extension to ISO/IEC 27001 and
  ISO/IEC 27002. Clauses 5–8 extend the ISMS; Annex A adds
  controls for the controller; Annex B adds controls for the
  processor. Cite Annex A for controller roles, Annex B for
  processor roles.
- **ISO/IEC 42001:2023.** Management-system standard for AI.
  Clauses 4–10 are the management shell; Annex A lists the
  AIMS control reference set. Mandatory applicability
  declared in the SoA (clause 6.1.3).
- **CSA AI Controls Matrix.** Cloud Security Alliance's
  AI-specific control set. Control domains cited above
  include AIS (AI System), DGV (Data Governance), DSP (Data
  Security & Privacy), GOV (Governance), IAM (Identity &
  Access Management), MOG (Model Operations & Governance),
  RAM (Risk Assessment & Management). Control IDs used
  here are illustrative; the learner must pin to the
  current CSA AI Controls Matrix version and cite exact
  IDs as published. Reviewer note: the CSA AI Controls
  Matrix is versioned on CSA's own publication cadence;
  the mapping above reflects representative domain-level
  placement, not verbatim current-version IDs — verify
  exact control IDs against the current published matrix
  before relying on them in a crosswalk entry.

### 2.8 Framework reuse principles

Four principles the crosswalk enforces:

- **One artefact, many hooks.** If an artefact can be
  pointed-at from multiple frameworks, it is. Duplicating
  the artefact to satisfy each framework is drift.
- **No artefact without a hook.** Every evidence artefact
  the organisation maintains should map to at least one
  framework hook in the crosswalk. Unmapped artefacts have
  no framework-level consumer and should be audited for
  reason-to-exist.
- **Hooks with no artefact are gaps.** A framework hook with
  zero rows is a gap. The gap report (§2.4) surfaces it.
- **Non-applicability is justified.** Blanket "not
  applicable" reasoning is non-conformant. Each N/A
  justifies a specific condition.

## Implementation

The crosswalk is implemented as a signed, versioned bundle
in `privacy/crosswalk/` that the AI governance lead owns
and audit consumes:

1. `crosswalk.csv` — the §2.2 matrix exported as CSV, one
   row per framework hook. Columns: `framework,clause_id,
   intent_summary,evidence_rows,owner_role,review_cadence,
   last_review_date,next_review_date`. The `evidence_rows`
   column is a list of `evidence_id` values that join to
   `evidence-manifest.csv`.
2. `evidence-manifest.csv` — the §2.3 manifest (columns
   exactly as §2.3). One row per artefact. This is the
   canonical index that `aims/soa.csv`, DPIAs, PRB
   decisions, and the model cards all point at.
3. `gap-report.md` — §2.4 generated output: list of
   framework hooks with zero matching evidence rows plus
   owner + due date for each. Generated by a script
   (below), not hand-maintained.
4. `reconciliation-plan.md` — §2.5 as a living work plan;
   each item has owner, due date, and link to the gap it
   closes. Reviewed at the quarterly §2.6 cadence.

Supporting tooling:

- `crosswalk-lint.py` — fails CI when any row in
  `crosswalk.csv` cites an `evidence_id` not present in
  `evidence-manifest.csv`, when any manifest row has no
  framework hook (orphaned artefact — §2.8 principle 2),
  or when `next_review_date` is in the past.
- `gap-report.py` — joins the crosswalk and manifest to
  regenerate `gap-report.md` on every change; runs in CI
  so the gap report cannot drift from the live matrix.
- Pinned framework references: `frameworks/pinned.yaml`
  lists the exact editions / versions (NIST PF v1.0,
  ISO/IEC 27701:2019, ISO/IEC 42001:2023, CSA AI Controls
  Matrix with publication date). The crosswalk's
  `clause_id` values are checked against this file —
  unknown clause IDs fail the lint.

Sequencing:

- **Week 1:** pin frameworks in `frameworks/pinned.yaml`;
  seed `evidence-manifest.csv` from the existing artefacts
  the organisation already maintains (do NOT create new
  artefacts in week 1 — map what exists first).
- **Week 2:** author `crosswalk.csv`; stand up
  `crosswalk-lint.py` and `gap-report.py` in CI.
- **Week 3:** run first `gap-report.py`; land
  `reconciliation-plan.md` with owners and due dates for
  every gap; CSA AI Controls Matrix rows must have their
  control IDs pinned to the current published matrix
  before the crosswalk is accepted — do not merge a row
  whose `clause_id` is a placeholder or a domain-level
  pointer.
- **Quarterly thereafter:** re-run §2.6 checklist; rotate
  owners through the `review_cadence` column; close
  reconciliation items; add new rows for new artefacts.

A crosswalk that lands without the `crosswalk-lint.py` CI
check is a point-in-time artefact — the controls value
comes from the lint running on every PR that touches
`evidence-manifest.csv`, not from the matrix existing.

## 3. Validation steps

1. **Manifest is CSV, signed, in version control.** The file
   is diffable and auditable.
2. **Every row has a pinned version.** No "latest" or
   "current" pointers.
3. **Every row has an owner-role.** Not a person.
4. **Review dates exist and are in the future.**
5. **Framework-hook columns populated for all applicable
   frameworks.**
6. **N/A cells are justified.** Each N/A has a specific
   condition recorded in `notes` or in the reconciliation
   plan.
7. **Gap report is current.** Dated within the quarter.
8. **Reconciliation plan items are tracked.** Past-due
   items are escalated.
9. **AIMS SoA cross-references the manifest.** `aims/soa.csv`
   `evidence_ref` cites manifest row IDs.
10. **ISO 27701 PIMS evidence cites the manifest.** Avoids
    maintaining two systems.
11. **Regulator bundle refresh uses the manifest.**
    [[mod-111]] exercise-06 bundle pulls artefacts via their
    manifest row ID.
12. **Signatures resolve.** The detached signature validates
    against the manifest's current revision.

## 4. Rubric

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| Manifest CSV covers ≥ 20 artefacts with pinned versions | 2 | §2.3 |
| Framework-hook columns populated for all four frameworks | 2 | §2.2, §2.3 |
| Gap report current, with severity, owner, due dates | 2 | §2.4 |
| Reconciliation plan with disposition for every gap | 1 | §2.5 |
| Review checklist present and runnable quarterly | 1 | §2.6 |
| AIMS SoA and 27701 PIMS evidence back-reference the manifest | 1 | §3 cross-ref |
| N/A justifications are specific, not blanket | 1 | §2.8 |

Automatic failures:

- Manifest not signed or not versioned.
- Any row with no pinned version.
- Owners named as individuals, not roles.
- N/A cells with "not relevant" as justification.
- Any framework hook that is clearly applicable but has no
  row and is not in the gap report.
- Duplicate artefacts (same evidence rewritten for a different
  framework).
- CSA column left blank "because we don't use CSA" —
  the organisation declares in-scope frameworks; whichever
  are in-scope have a column.

## 5. Common mistakes

- **Framework-indexed crosswalk instead of evidence-
  indexed.** The former answers academic questions; the
  latter answers audit questions.
- **Duplicating evidence per framework.** Three redactor
  reports (one for GDPR, one for 27701, one for 42001)
  diverge. One redactor report pointed at three frameworks
  stays consistent.
- **Blanket non-applicability.** "We're not a bank, so this
  doesn't apply" — nobody applies this correctly without
  specific conditions. Each N/A names a specific condition.
- **Pinning to `main`.** Evidence pointers must pin to a
  commit SHA, a tag, or a release version. `main` moves.
- **Missing the CSA column because it feels niche.** Add
  the column if CSA is in-scope; remove it entirely if not.
  Partial coverage breeds confusion.
- **Letting the gap report stagnate.** The gap report is
  authored each quarter, not once. Items past due are the
  highest-signal part of the review.
- **No cross-reference to AIMS SoA.** ISO 42001's SoA is
  the backbone of the AIMS; if `evidence_ref` does not cite
  manifest rows, the slice carries two systems.
- **Reconciliation plan without owners.** An action without
  an owner is not an action.
- **Framework-version drift.** NIST PF is 1.0 as of time
  of writing; a 2.0 would renumber hooks. The manifest
  front-matter pins the framework version in use.
- **Treating the crosswalk as static.** New systems, new
  modules, new frameworks all extend the crosswalk. The
  crosswalk is a living artefact; drift is a non-conformity.
- **Overloading one artefact.** If a single artefact maps
  to 30 hooks across four frameworks, verify the mapping
  is real; otherwise, the crosswalk is fabricated.
- **Confusing the crosswalk with the SoA.** The SoA (ISO
  42001 clause 6.1.3) is a statement of applicability for
  AIMS controls. The crosswalk is evidence-indexed and
  spans four frameworks. The SoA cites the crosswalk; the
  crosswalk does not substitute for the SoA.
- **Non-current CSA references.** CSA's AI Controls Matrix
  versioning changes; always pin to the published version at
  the time of authoring, and refresh on new release.

## 6. References

Primary standards and upstream sources:

- NIST Privacy Framework 1.0 — Core Functions, Categories,
  Subcategories.
  <https://www.nist.gov/privacy-framework>
- ISO/IEC 27701:2019 — Privacy information management —
  Annex A (controller) and Annex B (processor).
  <https://www.iso.org/standard/71670.html>
- ISO/IEC 42001:2023 — AI management system — clauses 4–10,
  Annex A.
  <https://www.iso.org/standard/81230.html>
- Cloud Security Alliance — AI Controls Matrix.
  <https://cloudsecurityalliance.org/research/working-groups/ai-controls-framework>
- NIST AI Risk Management Framework 1.0 (as a measurement
  overlay used in companion mappings).
  <https://www.nist.gov/itl/ai-risk-management-framework>
- Regulation (EU) 2016/679 — GDPR (Art. 24, 30, 32, 35).
  <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- OWASP Machine Learning Security Top 10.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS.
  <https://atlas.mitre.org/>

Related solutions in this track: [[exercise-01]] (team
charter — an evidenced row in the manifest); [[exercise-02]]
(DPO partnership — an evidenced row); [[exercise-03]] (model-
card privacy slice — a high-mapping artefact across all four
frameworks); [[exercise-04]] (PRB decision log — evidence for
ISO 42001 clause 9.3 and NIST PF `GV.MT-P`); [[exercise-05]]
(incident drill — evidence for ISO 42001 A.8.4 and NIST PF
`RS.CO-P`); [[exercise-07]] (credentials — informs role-ownership
expectations on manifest rows). Cross-references: all mod-101
through mod-111 artefacts appear as rows.
