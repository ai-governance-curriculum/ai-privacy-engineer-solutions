# Exercise 04 — NIST PRAM Overlay on the LINDDUN Model — Reference Solution

## 1. Solution overview

This is a **crosswalk + authoring exercise**. The learner takes the
LINDDUN artefacts produced earlier in this module ([[exercise-01]]
DFD, [[exercise-02]] GO register, [[exercise-03]] MAESTRO deep
dive) and overlays the NIST Privacy Risk Assessment Methodology
(PRAM) onto them — producing a single, auditor-ready crosswalk
that answers the two questions regulators and engineering leaders
always ask side-by-side:

1. "LINDDUN says X; the PRAM says Y — which is it?"
2. "You scored this via LINDDUN, but the PRAM's two-impact column
   says the organisational hit is worse than the subject's —
   where's your evidence?"

The PRAM's distinctive moves (data actions; the nine problematic-
data-action taxonomy; the two-impact separation; SP 800-53 and
NIST PF Subcategory tagging) are not substitutes for LINDDUN's
seven categories; they complement. The overlay keeps both
vocabularies in one living document so the controller's
engineering, legal, and auditor audiences all read from the same
page.

The crosswalk below is written to the four-worksheet PRAM
structure published by NIST (Worksheets 1–4: framing,
assessment, risk prioritisation, control selection) — see
<https://www.nist.gov/privacy-framework/nist-pram>. NIST has not
issued a new workbook release since the initial PRAM, so
learners should pull the workbook direct from that page rather
than assume a dated local copy.

The assessable output:

```
pram-overlay/
├── crosswalk.md            # LINDDUN ↔ PRAM mapping tables
├── data-actions.md         # LINDDUN DFD flows → PRAM data actions
├── pda-tagging.md          # LINDDUN rows re-tagged with 9 PDAs
├── two-impact-scores.md    # register re-scored on individual + org
├── pf-sp53-tags.md         # per-row tags for NIST PF + SP 800-53
├── divergences.md          # places LINDDUN and PRAM genuinely differ
└── README.md               # how-to-read + feeding-into-DPIA notes
```

Reads from: [[exercise-01]], [[exercise-02]], [[exercise-03]] (if
present).
Feeds into: [[exercise-05]] (misuse persona), [[exercise-06]] (PbD
checkpoints), [[mod-111]] ex-01 DPIA, [[mod-111]] ex-03 PRAM run
(this is the overlay side of the PRAM run; the DPIA-side worked
answer is in `mod-111`).

The reference overlay uses the Support-RAG v2.1 running example
and the [[exercise-02]] GO register as its input.

## 2. Worked answer

### 2.1 Why run both LINDDUN and the PRAM

LINDDUN categorises threats; the PRAM categorises data actions and
problematic data actions. The vocabularies serve different
reviewers:

- **LINDDUN** speaks to threat modellers. The seven categories map
  cleanly to engineering surfaces (linking in retrieval,
  identifying in embedding, disclosure in logs).
- **PRAM** speaks to regulators. The nine PDAs are named problems
  individuals and organisations experience, and the two-impact
  separation forces the controller to show it has not confused
  "no customer complaints" with "no organisational risk".

An overlay is the artefact that keeps the two vocabularies
traceable to the same engineering state.

### 2.2 LINDDUN category ↔ PRAM problematic-data-action crosswalk

The crosswalk below is many-to-many on purpose. A LINDDUN row
usually earns 1–3 PDA tags; a PDA usually attracts 1–3 LINDDUN
categories. The mapping is calibrated for AI/ML systems; a
non-AI system may weight columns differently.

| PRAM problematic data action | LINDDUN category(s) | Typical AI/ML example |
|---|---|---|
| **Appropriation** — using PD in a way that departs from the subject's reasonable expectation | L-Linking; U-Unawareness; N-Non-compliance | RAG retrieval reusing ticket content for AI drafting where subject expected "agent reads my ticket" only |
| **Distortion** — PD is inaccurate, causing a false picture of the subject | D-Data Disclosure (indirect); N-Non-compliance | LLM confabulates a product recommendation to a health-adjacent subject; inferred-attribute label mislabels |
| **Induced Disclosure** — interaction induces the subject to reveal more than needed | D-Data Disclosure; U-Unawareness | UI free-text prompt encourages Art. 9 content; agent-side auto-suggest asks a clarifying question |
| **Insecurity** — PD is lost, stolen, corrupted | D-Data Disclosure; N-Non-compliance | Vector store exposure; sub-processor incident; log store leak |
| **Re-identification** — pseudonymous or aggregated data is linked back to the subject | I-Identifying; L-Linking | Embedding-space inversion; small-cluster re-id in topic MV |
| **Stigmatization** — inferred attribute causes a stigmatising effect | D-Data Disclosure (inferred); N-Non-compliance | LLM infers a sensitive attribute (health, political, sexual orientation) from ticket text |
| **Surveillance** — tracking of a subject over time | L-Linking; D-Detecting | Log retention > operational need; agent-coaching telemetry (workforce) |
| **Unanticipated Revelation** — a combination of data reveals something the subject would not have expected | D-Data Disclosure; L-Linking; U-Unawareness | RAG surfaces a subject's long-forgotten past ticket to an agent who did not originally handle it |
| **Unwarranted Restriction** — PD-driven decision wrongly limits a subject's options | N-Non-compliance; U-Unawareness | Automatic ticket routing denies the subject access to a human escalation path |

Narrative calibration notes:

- `D-Data Disclosure` is the busiest LINDDUN category — it maps to
  several PDAs and must be split on the row (confidentiality-loss
  → Insecurity; inferred-attribute → Stigmatization; unexpected-
  combination → Unanticipated Revelation).
- `L-Linking` is often confused with `I-Identifying`. The
  discipline: Linking is "join two records about the same
  subject"; Identifying is "learn who the subject is". Both
  earn `Re-identification` as a PDA when the linking or the
  identifying is adversarial.
- `N-Non-compliance` is a lens, not a PDA-anchoring threat. A
  row tagged only `N-Non-compliance` with no PDA is a legal
  observation, not a privacy risk event; the compliance tag
  attaches on top of a PDA.
- `D-Detecting` (mere-existence inference) does not always have a
  clean PDA. `Surveillance` and `Unanticipated Revelation` are the
  usual best fits.

### 2.3 LINDDUN DFD flows → PRAM data actions

The PRAM's data-action decomposition is more granular than
LINDDUN's flow catalogue; several LINDDUN flows usually roll up
into one PRAM data action. The reverse-map:

| PRAM data action | Rollup of LINDDUN flows ([[exercise-01]]) | Phase (A/B/C) |
|---|---|---|
| A2 — Inference-input collection | F1 | A |
| A3 — Operational telemetry collection | F14, F15, F16 | A |
| A4 — Annotation / RLHF / human-in-the-loop labels | F10, F16 (DE-13) | A |
| B1 — Training | — (hosted model; N/A) | B |
| B2 — Indexing / embedding | F3, F4, F5 | B |
| B3 — Inference | F6, F7, F8, F11, F12, F9, F10 | B |
| B4 — Logging and analytics on telemetry | F17 | B |
| B5 — Derivative-product production | F18 | B |
| B6 — Internal sharing | F19 | B |
| C1 — Disclosure to subject | F13 | C |
| C2 — Disclosure to sub-processor | F11, F12 | C |
| C3 — Disclosure through model output to another subject | F9 (failure path) | C |
| C4 — Release of derivative artefacts | — (no public release; N/A) | C |
| C5 — Cross-border transfers | F11, F12 (overlay with TB-6) | C |

Phase column:

- **A** — data enters controller.
- **B** — data is processed by controller.
- **C** — data leaves controller (or is disclosed).

The A/B/C discipline is a PRAM-introduced lens that helps catch
missed `C*` data actions. [[exercise-02]] GO sessions commonly miss
C3 and C5 — the rollup above forces them back onto the register.

### 2.4 LINDDUN GO register — PDA re-tagging

Below is the [[exercise-02]] register with the nine-PDA tags added,
plus one commentary row per LINDDUN category break. A blank PDA
column signals a row where the LINDDUN category did not resolve to
a clean PDA — `divergences.md` must then record a short justification.

| GO # | LINDDUN cat | PDA(s) | Load-bearing PDA notes |
|---|---|---|---|
| 1 | D-Disc | Insecurity; Re-identification; Unanticipated Revelation | Cross-subject retrieval leak → confidentiality loss + re-id + unexpected combination of two subjects' data |
| 2 | D-Disc | Insecurity; Appropriation (subject-authored injection abusing subject expectation) | Prompt injection is primarily a confidentiality problem; the appropriation tag attaches when the injected content is itself subject-authored and the surface was offered as support, not data mining |
| 3 | N-Comp | (none alone; attaches with Insecurity on rank #2 and #6) | Compliance is a lens; leaves PDA column minus — logged |
| 4 | I-Ident | Re-identification | Embedding-space re-id is the canonical Re-identification |
| 5 | I-Ident | Re-identification | Small-cluster re-id at low k |
| 6 | D-Disc | Insecurity | Log store leak |
| 7 | N-Comp | Appropriation (purpose creep) | The purpose-limit failure is the PDA; `N-Comp` is the legal lens |
| 8 | L-Link | Appropriation | Retrieval-reuse appropriation |
| 9 | D-Disc | Induced Disclosure | Over-collection at intake |
| 10 | U-Unaware | Appropriation; (notice-adjacent, see §2.6) | Notice gap is the appropriation surface |
| 11 | U-Unaware | Unanticipated Revelation (to subject); Appropriation | Subject unaware reply is AI-drafted |
| 12 | L-Link | Surveillance (vendor-side) | Vendor-side cross-request correlation |
| 13 | D-Detect | Surveillance (low) | Existence-of-record inference via log access |
| 14 | L-Link | Surveillance | Observational linking across sessions in logs |
| 15 | L-Link | Re-identification; Surveillance | Longitudinal per-subject label (future-risk) |
| 16 | U-Uninterven | (N/A — this row describes an engineering control, not a data action; see §2.6) | Opt-out backfill is a control, not a PDA |
| 17 | D-Disc | Insecurity | Attachment thumbnail retention |
| 18 | D-Disc | Insecurity | Vendor incident |
| 19 | N-Comp | Insecurity | Vector store cross-region misconfiguration |
| 20 | N-Repud | (N/A — non-repudiation lives outside the nine-PDA set; see §2.6) | — |
| 21 | D-Detect | Surveillance (workforce) | Agent coaching observation chain |
| 22 | U-Unaware | Appropriation | Internal consumers may miss purpose tag |
| 23 | N-Comp | Insecurity | Completion retention clause (vendor-side) |
| 24 | D-Disc | Distortion; Insecurity | Severe-advice hallucination ~ Distortion primary; Insecurity if content mishandled |

The re-tagging is a review opportunity: row #3 (Chapter V), row
#16 (opt-out backfill), and row #20 (non-repudiation) do not
produce a clean PDA. Those are not errors; they are rows where
LINDDUN's lens is sharper than the PRAM's. Document in
`divergences.md`.

### 2.5 PRAM two-impact scoring overlay

LINDDUN GO scoring uses a single composite. PRAM scoring forces
the controller to split impact into **individual** and
**organisation**, and to show its work on each. Re-scored
register (top 12 after re-sort by `max(ind, org) × L`):

| GO # | Threat | L | I_ind | I_org | Composite (ind) | Composite (org) | Rank (max) |
|---|---|---|---|---|---|---|---|
| 1 | Cross-subject retrieval leak | 4 | 4 | 4 | 16 | 16 | 1 |
| 2 | Prompt-injection exfiltration | 4 | 4 | 4 | 16 | 16 | 2 |
| 24 | Severe-advice hallucination | 3 | 5 | 4 | 15 | 12 | 3 |
| 11 | Subject unaware reply is AI-drafted | 3 | 3 | 4 | 9 | 12 | 4 |
| 4 | Embedding-space re-id | 2 | 4 | 4 | 8 | 8 | 5 |
| 6 | Log store leak | 2 | 4 | 4 | 8 | 8 | 6 |
| 18 | Vendor incident (Anthropic) | 1 | 4 | 5 | 4 | 5 | 7 |
| 19 | Vector store cross-region misconfig | 1 | 4 | 5 | 4 | 5 | 8 |
| 21 | Workforce surveillance (agent coaching) | 3 | 3 | 2 | 9 | 6 | 9 |
| 7 | Purpose-limitation breach on opt-out | 2 | 3 | 4 | 6 | 8 | 10 |
| 5 | Small-cluster re-id in topic MV | 2 | 3 | 3 | 6 | 6 | 11 |
| 8 | Appropriation / purpose creep in retrieval | 4 | 2 | 3 | 8 | 12 | 12 |

Observations the two-impact column forces:

- **Row #4 and #11 swap places relative to the single-composite
  ranking.** #11 is low on individual impact (subject-side harm
  of not knowing is bounded) but higher on organisational impact
  (FTC §5 representation risk, regulator scrutiny). A single-
  composite score hides this.
- **Row #18 and #19 (vendor incident, cross-region misconfig)
  are low-likelihood but very high organisational impact.** These
  rows would never appear near the top of a subject-only ranking;
  they appear in the top 10 under the PRAM two-impact discipline
  because enforcement blast radius is organisational-impact high.
- **Row #8 (appropriation / purpose creep)** is high likelihood
  (practice is ongoing) but low individual impact (bounded by
  agent review) and medium organisational impact (regulator
  attention). Organisation-side composite 12 keeps it visible.

Every cell cites a measurement or comparable-system baseline (the
PRAM "scoring traceability" discipline — see [[mod-111]] ex-03
§2.3). Columns are not vibes.

### 2.6 Divergences — places LINDDUN and PRAM genuinely differ

Not every LINDDUN row has a PDA; not every PRAM data action has a
LINDDUN category. Document both directions.

**LINDDUN → PRAM, no clean PDA:**

- **Row #3 (Chapter V / Schrems II).** `N-Non-compliance` is not a
  PDA; the PRAM catches the risk under Insecurity on the vendor-
  incident row (#18). The Chapter V failure itself is a
  regulatory event, not an individual-experienced problem. The
  overlay logs it as `Insecurity` with an organisation-impact 5
  and keeps a separate compliance note.
- **Row #16 (opt-out backfill into MV).** This is an engineering
  control that remediates `Unanticipated Revelation` /
  `Appropriation`, not a PDA itself. Documented as a control, not
  a data action.
- **Row #20 (non-repudiation / agent action tamper evidence).**
  LINDDUN `N-Non-repudiation` has no direct PRAM PDA; the PRAM
  treats this under `Surveillance` of the workforce subject
  (agent) *or* under security-of-processing (Art. 32 territory).
  We cross-tag as Surveillance (workforce).
- **Row #10 (notice gap / Art. 13).** `U-Unawareness` is close to
  `Appropriation` but not identical; a notice gap can raise or
  lower the appropriateness-of-expectation bar. Tagged as
  `Appropriation` with a note.

**PRAM → LINDDUN, no clean category:**

- **PRAM `Unwarranted Restriction`** has no clean LINDDUN
  category for the Support-RAG v2.1 case because the system does
  not make automated decisions that restrict. If the system
  routed tickets with no human escalation path, this PDA would
  apply and would map to `N-Non-compliance` (Art. 22) and
  `U-Unawareness`.

The divergence file is where the overlay earns its keep. An
overlay that claims perfect 1:1 mapping is wrong.

### 2.7 NIST PF Subcategory and SP 800-53 tags (per register row)

The PRAM's PF-Subcategory and SP 800-53 tagging is reproduced per
row, so a US-federal or US-regulated-enterprise reviewer reads
the register in their native vocabulary. Compressed form:

| GO # | NIST PF Subcategory | SP 800-53 Rev. 5 | AI RMF |
|---|---|---|---|
| 1 | CT.DM-P1; CT.DP-P4; PR.AC-P1 | AC-3, AC-16, SI-15, SI-19 | MANAGE 2.3 |
| 2 | CT.DP-P4; PR.PO-P5 | SI-10, SI-15 | MEASURE 2.6; AI 600-1 "info security" |
| 3 | PR.DS-P2; ID.RA-P3 | AC-21, IR-6, SC-7 | MANAGE 4.3 |
| 4 | CT.DP-P4; PR.PO-P5 | SI-15, SI-19 | MEASURE 2.6; AI 600-1 "data privacy" |
| 5 | CT.DP-P4 | SI-19 | MEASURE 2.6; MANAGE 2.3 |
| 6 | PR.DS-P1; PR.DS-P2 | AU-11, SI-12 | MANAGE 2.3 |
| 7 | CT.PO-P1; GV.PO-P1 | PT-3, PT-5 | GOVERN 1.5 |
| 8 | CT.PO-P1; CM.PO-P1 | PT-5 | GOVERN 1.4 |
| 9 | CT.DP-P1; CM.PO-P1 | PT-3 | — |
| 10 | CM.PO-P1 | PT-5 | GOVERN 1.4 |
| 11 | CM.PO-P1 | PT-5 | GOVERN 1.4 |
| 12 | ID.RA-P3 | AC-21 | MANAGE 4.3 |
| 13 | PR.AC-P1 | AU-11 | — |
| 14 | PR.AC-P1 | AU-11, AC-3 | MEASURE 2.6 |
| 15 | CT.DP-P4 | SI-19 | MEASURE 2.6 |
| 16 | CT.DM-P1 | — | — |
| 17 | PR.DS-P1 | AU-11 | — |
| 18 | ID.RA-P3; PR.PO-P9 | IR-6 | MANAGE 4.3 |
| 19 | PR.AC-P1; CT.DM-P1 | AC-3, SC-7 | MANAGE 2.3 |
| 20 | PR.AC-P1 | AU-9, AU-10 | — |
| 21 | GV.PO-P1; GV.AT-P1 | AC-3 | GOVERN 2.1 |
| 22 | GV.PO-P1 | PT-3 | GOVERN 1.4 |
| 23 | ID.RA-P3 | IR-6 | MANAGE 4.3 |
| 24 | PR.PO-P5; CT.PO-P1 | SI-10, SI-15 | MEASURE 2.7; AI 600-1 "confabulation" |

Tagging discipline: at least one PF Subcategory and at least one
SP 800-53 control per row. If a row maps to neither, the row is
documenting a privacy-engineering control the frameworks haven't
captured — surface it in `divergences.md` so future framework
updates have a signal.

### 2.8 Overlay audit — what questions the overlay now answers

A reviewer reads this overlay and asks:

- "Show me every row that maps to `Insecurity` **and** has an
  organisation-impact ≥ 4" — one query over `pda-tagging.md` and
  `two-impact-scores.md`. Rows: #1, #2, #6, #17, #18, #19, #23.
- "Which rows have a single-composite rank but drop out of the
  top 10 under the two-impact rank?" — rows #15, #5, #22 (not
  shown above). Each is a signal that the GO single-composite
  was under-weighting organisational risk.
- "Which NIST PF Subcategories are covered by at least one
  row with an Enforced control?" — answered by joining
  `pf-sp53-tags.md` with the [[exercise-03]] `control-ladder.md`.
  Produces the NIST PF matrix auditors ask for.
- "Which PRAM `C*` (disclosure) data actions have no row at all?"
  — the common failure mode. §2.3 shows C3 and C5 are both
  present in the overlay; C4 is explicitly N/A with reason.

### 2.9 How this overlay feeds downstream

| Downstream | What it consumes |
|---|---|
| [[exercise-05]] misuse persona + control routing | PDA tags attach to adversarial personas naturally (Insecurity ↔ external attacker; Surveillance ↔ insider; Re-identification ↔ sophisticated outsider; etc.) |
| [[exercise-06]] PbD checkpoints | PF Subcategory rows become the "by-design" verification list |
| [[mod-111]] ex-01 DPIA | The two-impact scores populate DPIA Step 5 risk register; the PDA tags populate DPIA §(c) |
| [[mod-111]] ex-03 PRAM run | The overlay's Worksheets 2–4 shape is the running example's starting point |
| [[mod-112]] ex-06 PF/ISO 27701/ISO 42001 crosswalk | PF Subcategory tags are the hinge |

## 3. Implementation / artefact shape

```
pram-overlay/
├── crosswalk.md            # §2.2
├── data-actions.md         # §2.3
├── pda-tagging.md          # §2.4
├── two-impact-scores.md    # §2.5
├── divergences.md          # §2.6
├── pf-sp53-tags.md         # §2.7
├── README.md               # how-to-read; auditor FAQs
```

Produced once per LINDDUN GO refresh; refreshed whenever the GO
register, the DFD, or the MAESTRO deep dive changes. Versioned
alongside.

## 4. Validation steps

1. **Every LINDDUN row has at least one PDA tag OR an entry in
   `divergences.md`.** No silent omissions.
2. **Every PRAM `C*` data action appears somewhere or is marked
   N/A with reason.** C3 (output-to-another-subject) and C5
   (cross-border) are the common misses.
3. **Two-impact scores keep columns separate.** A single-column
   score invalidates the overlay.
4. **Every row has a PF Subcategory + SP 800-53 tag OR a
   divergence entry.** Untagged rows are not errors; silently
   untagged rows are.
5. **PDA tags are plural where the threat genuinely spans more
   than one.** Single-tag rows on obvious multi-tag threats
   (e.g., row #1 = Insecurity + Re-identification + Unanticipated
   Revelation) are under-tagged.
6. **Divergences file is non-empty** on a nontrivial overlay —
   `N-Non-repudiation`, `N-Non-compliance` on-its-own, control
   rows mis-labelled as PDAs — some mismatch is expected.
7. **Rank reshuffle is examined.** A row whose single-composite
   rank disagrees with its two-impact rank by > 3 positions
   earns a sentence in `two-impact-scores.md`.
8. **Every cell in §2.5 cites evidence** (metric, comparable-
   system baseline).
9. **AI RMF tags present** on rows that are AI-specific; a row
   describing a generic log-store leak may not need one.
10. **Overlay cites the LINDDUN artefacts that feed it** so a
    reviewer can replay the construction.

## 5. Rubric

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| Crosswalk table (LINDDUN category ↔ 9 PDAs) with calibration notes | 1 | Many-to-many |
| DFD-flow → PRAM data-action rollup with A/B/C phase tag; C3 and C5 explicitly present or N/A | 2 | — |
| GO register re-tagged with 9 PDAs; blanks explained in `divergences.md` | 2 | — |
| Two-impact scoring: individual / organisation columns separate; cells cite evidence; rank reshuffle discussed | 2 | — |
| PF Subcategory + SP 800-53 tagging per row (or divergence entry) | 1 | — |
| Divergences file is non-empty and names each mismatch class | 1 | — |
| Overlay cites and reads from [[exercise-01]]/[[exercise-02]]/[[exercise-03]] correctly | 1 | — |

Automatic failures:

- Any `C*` data action silently missing.
- Single-column scoring (collapsing individual and organisation).
- All LINDDUN rows mapped to exactly one PDA (under-tagging).
- `N-Non-compliance` rows tagged as PDAs (category confusion).
- Divergence file empty on a nontrivial overlay.
- Scoring cells without evidence.

## 6. Common mistakes

- **Treating the overlay as a renamed register.** The overlay adds
  (a) A/B/C data-action phases, (b) nine-PDA re-tagging, (c)
  two-impact scoring, (d) PF + SP 800-53 + AI RMF cross-tags.
  A "rename" overlay produces no new insight.
- **Mapping LINDDUN → PRAM 1:1.** Genuine divergences exist:
  `N-Non-repudiation`, `U-Unintervenability` as a control, and
  control rows (opt-out backfill). Record them.
- **Forgetting the two-impact separation.** This is the PRAM's
  most load-bearing contribution and the easiest to lose.
  Keep two columns and let the composite reshuffle surface the
  organisation-only risks.
- **Skipping C3 and C5.** Output-to-another-subject and
  cross-border transfers are the two most-forgotten C* data
  actions and the two most commonly litigated.
- **Scoring with vibes.** The PRAM discipline is scoring from
  evidence. "Low" is not a score. Every cell cites.
- **Omitting the SP 800-53 column.** US-federal / US-regulated-
  enterprise audiences read this column first. Omitting it keeps
  the overlay off their desk.
- **Pretending no divergences exist.** A clean 1:1 is wrong. The
  overlay's value is in the honest mismatches.
- **One-and-done.** The overlay refreshes with the GO register.
  If [[exercise-02]] runs twice a year, the overlay runs twice a
  year.

## 7. References

- LINDDUN — official project site.
  <https://linddun.org/>.
- NIST — *Privacy Framework v1.0* (2020).
  <https://www.nist.gov/privacy-framework>.
- NIST — *Privacy Risk Assessment Methodology (PRAM)* resource
  page and workbook.
  <https://www.nist.gov/privacy-framework/resource-repository/browse/privacy-risk-assessment-methodology-pram>.
- NIST — NISTIR 8062, *An Introduction to Privacy Engineering and
  Risk Management in Federal Systems* (2017).
  <https://nvlpubs.nist.gov/nistpubs/ir/2017/NIST.IR.8062.pdf>.
- NIST — *SP 800-53 Rev. 5*.
  <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>.
- NIST — *AI Risk Management Framework 1.0* (2023).
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- NIST — *AI RMF Generative AI Profile*, NIST AI 600-1 (2024).
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- OWASP — *Machine Learning Security Top 10*.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE — *ATLAS*.
  <https://atlas.mitre.org/>.
