# Exercise 03 — Model Card Privacy Slice Authoring — Reference Solution

## 1. Solution overview

This is a **design + authoring exercise**. The learner authors
the **privacy slice** of a model card (and, where relevant,
system card) for one AI system. A full model card covers
training, evaluation, intended use, limitations, and more; the
privacy slice is the subset that answers, for a reader who
cares about personal-data processing:

- what personal data went in,
- under what basis,
- what the model may expose,
- what the controls are,
- what the subject-rights pathway is, and
- what the operational guarantees around the model are.

Scope note: this exercise authors the slice as a stand-alone
document that embeds into model-card frameworks (Model Cards
for Model Reporting, Google's Model Card Toolkit, Hugging Face
Model Card, Microsoft Responsible AI Transparency Notes, the
NIST AI RMF `MANAGE-4.2` transparency expectation). It also
plugs into system-card patterns such as the one authored in
[[mod-109]] exercise-06 (RAG system card). The exercise does
*not* author the full card; only the privacy slice.

The assessable output is three artefacts:

1. **The privacy slice itself** (§2.2), authored to the
   section skeleton in §2.1.
2. **A content-validation checklist** (§2.5) a reviewer runs
   before publication.
3. **A worked example** (§2.3) for one concrete system plus
   a reduced-scope variant (§2.4) for a small or internal
   model.

## 2. Worked answer

### 2.1 Section skeleton — privacy slice

Every privacy slice has these sections, in this order. Each
section's content is bounded (sentences, not paragraphs) and
each claim is traceable to an underlying artefact.

1. **Model/system identity** — name, version, build hash,
   issued-by, issued-on, supersedes, next review.
2. **Intended use (personal-data lens)** — purposes that
   process personal data; permitted deployment contexts;
   explicit out-of-scope deployments.
3. **Data provenance (personal-data slice)** — sources,
   categories, special-category handling, retention, lineage
   pointer (ML-BoM from [[mod-103]] exercise-06).
4. **Processing lawful basis summary** — per purpose; pointer
   to full legal-basis assessment.
5. **Personal-data exposure surface** — what the model may
   output that is personal data; enumerated categories;
   referenced evaluation (memorisation / extraction MIA from
   [[mod-105]]).
6. **Privacy controls** — redaction, DP engagement, ACLs,
   output filters; reference to the evaluators that enforce
   them.
7. **Subject rights pathway** — access / rectification /
   erasure / portability / restriction / objection; DSR
   endpoint; SLA.
8. **Transparency to the subject** — pointer to the public
   privacy notice; AI-specific disclosure if any.
9. **Automated-decision disclosure (Art. 22)** — whether the
   system produces decisions with legal or similarly
   significant effects; if so, logic-summary + significance
   + consequences.
10. **Known privacy limitations** — what the controls do not
    cover; residual risks; next planned improvements.
11. **Change log** — one row per published revision of the
    slice.

### 2.2 Worked example — privacy slice (full card privacy section)

Below is a full slice for a fictional system "Atlas-Retrieve
v2.3", a RAG-based internal knowledge-assistant. The learner
adapts the fields but preserves the section shape.

```markdown
# Atlas-Retrieve v2.3 — Privacy Slice

- Issued: 2026-02-01 by DPO office + Retrieval Serving team
- Supersedes: v2.2 (2025-10-01)
- Next review: 2026-08-01 or upon material change
- Build hash: sha256:78f3a2…c41
- Pinned model IDs: embedder=`emb-nv-a-ft-1.2.0`;
  reranker=`rr-ms-b-1.0.4`; generator=`gen-mx-c-1.1.0`
- Full card: `cards/atlas-retrieve-v2.3.md`

## 1. Intended use (personal-data lens)

Atlas-Retrieve is deployed exclusively as an internal
knowledge assistant to employees of the contracting tenant.
Personal data is processed on two purposes:

- P1. Answering employee queries using the tenant's own
  corpus of documents (which may contain personal data of
  tenant staff, customers, or third parties referenced in
  the corpus).
- P2. Operational monitoring and quality improvement, via
  prompt and completion logs (see §5).

Explicitly out of scope:

- Consumer deployments. Atlas-Retrieve is not released for
  consumer-facing use.
- Profiling or automated decision-making about data subjects
  (see §9).
- Cross-tenant retrieval, aggregation, or training (see §6).

## 2. Data provenance (personal-data slice)

- Training data: not applicable — the models are pre-
  trained external models (no further training on tenant
  data). See lineage: `mlbom/atlas-retrieve-v2.3.json`.
- Fine-tuning data: none.
- Retrieval index data: per-tenant documents supplied by the
  tenant under the DPA; categories include employee contact
  details, customer records referenced in support docs, and
  free-form notes that may contain third-party personal data.
- Special-category handling: tenants attest at onboarding
  whether their corpus is intended to contain special
  categories (GDPR Art. 9); where yes, the tenant
  configuration enables stricter retention and ACL rules
  per `docs/retrieval/acl-design.md`.
- Retention: index data is retained for the tenant's
  configured retention period (default 180 days from source-
  document update); logs §5 retained per §6.
- Lineage: `mlbom/atlas-retrieve-v2.3.json`, pinned to the
  build hash above.

## 3. Lawful-basis summary

| Purpose | Role | Basis | Reference |
|---|---|---|---|
| P1 Retrieval | Processor for tenant's corpus | Art. 28 processor; tenant is controller | DPA §3 |
| P2 Logging | Processor for tenant's corpus logs | Art. 28 processor + legitimate interest for aggregated metrics | DPA §4; LIA `legal/lia-atlas-logs.pdf` |

Full assessment: `legal/legal-basis-atlas-retrieve.pdf`.

## 4. Personal-data exposure surface

The system can surface personal data to a querying employee in
three ways:

- E1. Direct retrieval: the employee asks for information
  about a person indexed in the tenant's corpus.
- E2. Incidental surfacing: a document retrieved for one
  purpose mentions a person incidentally.
- E3. Model memorisation of pre-training data: the generator
  may reproduce personal data from its training corpus. This
  risk is mitigated by the pre-training privacy evaluation
  carried out by the model provider (see `mlbom/*`
  provenance for the provider's published memorisation
  evaluation) and by output-side filters in §5.

E1 is governed by ACLs (see §5). E2 is governed by the
tenant's retention policy (§2) and by the ability to request
removal of specific documents from the index. E3 is governed
by output filters and by the model provider's memorisation
evaluation (see [[mod-105]] for the evaluator reused in
`tests/memorisation/`).

## 5. Privacy controls

| Control | What it does | Evidence |
|---|---|---|
| Per-tenant ACL | Enforces that retrieval returns only documents the asking identity is authorised to see | `docs/retrieval/acl-design.md`; `tests/retrieval/acl/` |
| Cross-tenant negative tests | Confirms no document crosses tenants | `tests/retrieval/cross-tenant/` |
| Redact-before-log | Removes PII classes from logs before persistence | `redactors/logs/retrieval.yaml`; `tests/redactors/` |
| Log retention | Logs purged after 30 days unless pinned for incident | `pipelines/logs/retention.yaml` |
| Output filter | Blocks surfaced email / phone / SSN patterns the asking identity does not have ACL to | `filters/output.yaml`; `tests/filters/output/` |
| Memorisation evaluation | Pre-release MIA + extraction test | `tests/memorisation/` ([[mod-105]]) |
| DP (where engaged) | Not engaged for retrieval; retriever is non-training | — |
| Agent-tool scope | Tool boundaries declared; no write-back to corpus by default | `docs/agents/tool-scope-matrix.md` |

## 6. Subject rights pathway

The tenant is the controller for its corpus. Subject rights
are exercised by subjects to the tenant; the tenant then
exercises processor-side rights against Atlas-Retrieve:

- Access (Art. 15): tenant admin tool `admin/subject-export`
  returns indexed content referencing the data subject.
- Rectification (Art. 16): source-document update; re-index
  cycle completes within 24h.
- Erasure (Art. 17): source-document delete + re-index;
  index TTL ensures stale references removed within 24h.
  Log lines referring to the subject are purged per §5.
- Portability (Art. 20): N/A for retrieval over tenant-
  supplied corpus (data already resides with tenant).
- Restriction (Art. 18): tenant admin sets `exclude_from_
  retrieval=true` on the document; index drops it on next
  cycle.
- Objection (Art. 21): same mechanism; adjudication is the
  tenant's; technical fulfilment is immediate.
- Automated decision not-subject (Art. 22): N/A — see §9.

Fulfilment SLA: statutory 30 days; technical fulfilment within
24h of tenant request.

DSR endpoint: `https://admin.<tenant>.example/privacy/dsr`.

## 7. Transparency to the subject

Tenant staff visible in the corpus are informed via the
tenant's internal privacy notice; the external individuals
referenced incidentally are informed via Art. 14 where
applicable (indirect collection). Atlas-Retrieve does not
author tenant-side notices; model provider provides a
per-tenant disclosure template at
`docs/tenant/disclosure-template.md`.

## 8. Automated-decision disclosure (Art. 22)

Atlas-Retrieve does not take decisions with legal or similarly
significant effects on data subjects. It surfaces information
in response to queries. It is not a hiring, credit, access-
control, or benefits decision system.

If an operating tenant intends to use outputs of Atlas-Retrieve
as input to such a decision, the tenant is required to
perform its own Art. 22 assessment; the DPA §6 prohibits
wrapper products that take such decisions without such
assessment.

## 9. Known privacy limitations

- L1. Incidental surfacing cannot be prevented entirely; the
  log redactor catches the operational-logging surface, but a
  requester with legitimate ACL can still see a document that
  incidentally mentions a third party. Residual risk is
  accepted by the tenant in the DPA §7; next-review 2026-08-01.
- L2. Memorisation by the pre-trained generator cannot be
  tested exhaustively; the pre-release evaluator covers the
  high-probability cases documented in [[mod-105]] but is
  not a guarantee.
- L3. The redactor is tuned for the pattern set in the
  current config; novel PII patterns observed in logs may
  pass through until the redactor is retrained — mean lag is
  under one refresh cycle (two weeks).
- L4. Tenant admin decisions (ACL grants, document retention
  settings) are the tenant's responsibility; misconfiguration
  is outside Atlas-Retrieve's privacy claims.

## 10. Change log

| Version | Date | Change | Reason |
|---|---|---|---|
| v2.3 | 2026-02-01 | Added §5 output filter row; refreshed memorisation eval | [[mod-105]] evaluator upgrade |
| v2.2 | 2025-10-01 | Added §8 Art. 22 explicit N/A statement | DPO review |
| v2.1 | 2025-07-01 | Initial public slice | Launch |
```

### 2.3 Where each slice section's claim comes from

The slice is not independently authored — it reports facts
already evidenced elsewhere. The learner's job is to assemble,
not invent.

| Slice section | Source of claim |
|---|---|
| §1 Identity | Release manifest |
| §2 Intended use | Product spec + [[exercise-01]] charter §2 |
| §3 Provenance | [[mod-103]] exercise-01 datasheet; [[mod-103]] exercise-06 ML-BoM |
| §4 Lawful basis | DPO-office legal-basis assessment |
| §5 Exposure surface | [[mod-105]] memorisation evaluation + [[mod-109]] exercise-01 ACL design |
| §6 Privacy controls | [[mod-104]] redactors; [[mod-109]] exercise-01/02 ACL + negative tests; [[mod-109]] exercise-04 log redactors; [[mod-106]] DP where engaged |
| §7 Subject rights | [[mod-110]] exercise-01 runbook |
| §8 Transparency | External privacy notice; Art. 14 flow |
| §9 Art. 22 | [[mod-111]] exercise-01 DPIA Art. 22 analysis |
| §10 Limitations | [[mod-111]] exercise-01 residual-risk register |
| §11 Change log | This slice |

### 2.4 Reduced-scope variant (small or internal model)

Teams do not need every section when the system is narrow in
scope. A reduced slice for a small internal classifier
compresses to:

```markdown
# <system> v<version> — Privacy Slice (reduced)

- Issued / supersedes / build / review: as §1 above.

## Intended use
<one paragraph; declared out-of-scope items>

## Personal data in / out
<one table: data categories in; outputs; recipients>

## Controls (named, with evidence pointers)
<bulleted list: 5–8 bullets>

## Subject rights
<one paragraph pointing to the DSR endpoint>

## Known limitations
<bulleted list; residual risk register pointer>
```

Reduced slices are permitted only when (a) processing is
non-special-category, (b) no Art. 22 effects, (c) deployment is
internal and bounded. Any one of these failing triggers the
full slice.

### 2.5 Validation / review checklist

Used by the DPO (and, where relevant, the AI governance lead)
before publication.

- [ ] §1 Identity: version pinned to build hash; dates present.
- [ ] §2 Intended use enumerates permitted purposes AND out-
      of-scope deployments.
- [ ] §3 Provenance cites ML-BoM / datasheet; special-category
      handling addressed.
- [ ] §4 Lawful basis per purpose; LIA cited where LI used.
- [ ] §5 Exposure surface enumerates E1..E3 (direct, incidental,
      memorisation) or justifies why a category is N/A.
- [ ] §6 Controls table rows each cite evidence under a path.
- [ ] §7 Subject-rights pathway names the DSR endpoint; SLA
      is statutory + an internal target.
- [ ] §8 Transparency cites the privacy notice URL; Art. 14
      indirect-collection flow addressed where applicable.
- [ ] §9 Art. 22 states "N/A" with reasoning OR provides logic
      summary + significance + consequences + operator-side
      flow.
- [ ] §10 Known limitations are concrete; residual risk cites
      next-review date.
- [ ] §11 Change log: current revision added; supersedes
      pointer resolves.
- [ ] Framework hooks: NIST AI RMF `GOVERN-1.4`, `MANAGE-4.2`;
      ISO 42001 A.8.5.

### 2.6 Framework-hook map

| Framework | Hook | Slice section |
|---|---|---|
| NIST AI RMF 1.0 | `GOVERN-1.4` documented information | §§1–11 |
| NIST AI RMF 1.0 | `MAP-2.3` data mapping | §3 |
| NIST AI RMF 1.0 | `MAP-5.1` impact on individuals | §5, §9 |
| NIST AI RMF 1.0 | `MEASURE-2.10` privacy risk | §5, §6 |
| NIST AI RMF 1.0 | `MANAGE-4.2` transparency | §§7–9 |
| ISO/IEC 42001:2023 | A.8.5 information for interested parties | §§7–9 |
| ISO/IEC 42001:2023 | A.5.3 documentation of impact assessments | §§5, 9, 10 |
| GDPR | Art. 13 / 14 transparency | §7, §8 |
| GDPR | Art. 15–22 subject rights | §6 |
| GDPR | Art. 22 automated-decision | §8 |
| NIST Privacy Framework | `CT.PO-P1` data processing policies | §6 |
| OWASP ML Top 10 | ML02 data leakage | §5, §6 |
| MITRE ATLAS | `AML.T0024` exfiltration via inference API | §5, §6 |

## Implementation

The privacy slice is implemented as a block inside the
existing model card source, not as a separate document.
Artefacts to produce:

1. `model-cards/<model-id>/CARD.md` — the model card itself,
   with the privacy slice inserted using the §2.1 skeleton.
   The slice is one `## Privacy slice` section with §§1–11
   subsections.
2. `model-cards/<model-id>/privacy/evidence.csv` — the
   evidence index that each §§3–6 pointer resolves against;
   columns: `slice_section,pointer,artefact_path,
   framework_hook,last_refresh`.
3. `model-cards/<model-id>/privacy/dpia-link` — symlink or
   pointer file to the live DPIA for the model (§5, §9).
4. CI check `privacy-slice-lint` — a job that fails the
   build if (a) any slice pointer in §§3–6 does not resolve
   to a file in the repo, (b) any field in §1 contains the
   string "TBD", (c) build hash in §1 does not match the
   current release manifest.

Sequencing:

- **Before training run completes:** draft §§2, 3, 4, 10
  (purpose, data, legal basis, retention) — these are
  decided by design, not by training outcome. Link §3 to
  the DPIA §A3 data flow.
- **After training completes:** fill §§1, 5, 6, 11 with the
  concrete model ID, evaluated risks, and automated-decision
  behaviour. §5 cites the risk register run on the actual
  artefact, not a planned one.
- **At release-gate review:** DPO signs §§3–7; AI governance
  lead signs §§5, 9–11; the model card PR cannot merge until
  both signatures land and `privacy-slice-lint` is green.
- **At each retrain / fine-tune:** re-run §2.5 review
  checklist; bump §1 version; append to `evidence.csv` with
  new `last_refresh` dates on every row that changes.

The slice must sit inside the model card rather than live
as a sibling file — the card is the artefact that ships
with the model, and a privacy slice separated from the card
is invisible to downstream consumers reading the card.

## 3. Validation steps

1. **Pinning.** Build hash and model IDs in §1 resolve in the
   release manifest for the current version.
2. **Evidence pointers resolve.** Every pointer in §§3–6 is a
   file under version control and loads.
3. **No "TBD".** The slice carries no placeholders. "N/A with
   reasoning" is acceptable; "TBD" is not.
4. **Subject-rights endpoint lives.** `GET` or equivalent
   lookup against the endpoint named in §7 succeeds.
5. **Art. 22 answer is unambiguous.** §9 is either "N/A
   because…" or a full disclosure; no middle ground.
6. **Change log monotonic.** §11 has one row per revision,
   dates increase monotonically.
7. **Framework hooks mapped.** §2.6 map is populated for the
   edition of the standard in force.
8. **DPO sign-off.** The DPO has signed §6 and §7 since the
   last material change.
9. **AI governance lead sign-off.** For systems in the AIMS
   scope, the AI governance lead has signed §2 and §10.
10. **Review window.** Next-review date in §1 is ≤ 12 months
    out, or a documented exception with a replacement date.
11. **Consistency with full card.** Slice claims do not
    contradict the full card's other sections (dataset
    description, intended use, evaluation).
12. **Consistency with DPIA.** Residual risks in §10 match the
    DPIA's residual-risk register ([[mod-111]] exercise-01).

## 4. Rubric

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| Section skeleton (§2.1) followed; all sections present or justified as N/A | 2 | §2.1 |
| Identity block pinned to build hash + model IDs + dates | 1 | §2.2 §1 |
| Data provenance cites ML-BoM / datasheet + special-category handling | 1 | §2.2 §3 |
| Lawful-basis per purpose with LIA where applicable | 1 | §2.2 §4 |
| Exposure surface enumerates direct / incidental / memorisation | 1 | §2.2 §5 |
| Controls table rows each have an evidence pointer | 1 | §2.2 §6 |
| Subject-rights pathway names endpoint + SLA + rectification mechanism | 1 | §2.2 §6 |
| Art. 22 statement unambiguous | 1 | §2.2 §8 |
| Framework-hook map populated | 1 | §2.6 |

Automatic failures:

- Any section present as a placeholder ("TBD", "to-be-done").
- No build hash in §1.
- Evidence pointers that do not resolve.
- Art. 22 fudged (neither N/A-with-reasoning nor full
  disclosure).
- Memorisation risk omitted entirely (no §5 mention, no
  [[mod-105]] pointer).
- No change log.
- "This system is GDPR compliant" or similar unsupported
  blanket claim.

## 5. Common mistakes

- **Marketing-tone content.** The slice is a technical
  disclosure, not a brochure. "We take privacy seriously" is
  not a control. Name the control, cite the evidence.
- **Omitting memorisation surface.** The most common gap in
  AI model cards is treating memorisation as a research-level
  concern rather than a production privacy risk. §5 E3 is the
  hook.
- **Over-redaction of the slice.** Claiming "trade secret" on
  §5 prevents a regulator from assessing the risk and
  invalidates the slice's purpose. The slice must be
  publishable at least to the regulator and to the
  contracting party; external-public slices can summarise
  but must link to the full one.
- **Mis-scoping Art. 22.** "This is informational, not a
  decision" is a judgement, not an answer. If an operator
  routinely feeds the output into a decision, the operator
  may be making an Art. 22 decision — the slice should
  flag this and route to the operator-side DPIA.
- **Treating the slice as the DPIA.** The slice reports; the
  DPIA ([[mod-111]] exercise-01) assesses. One does not
  substitute for the other.
- **Missing the system-card wrapper.** A model card describes
  a model; a system card describes a deployed system of
  models + infra + controls. For RAG or agent systems, the
  system card is the primary artefact and the model card is
  a component. [[mod-109]] exercise-06 handles this; the
  slice plugs in as the system-card privacy section.
- **No supersedes pointer.** If v2.3 does not point to v2.2,
  the publication history is lost. Supersedes is a chain.
- **Pinning to a model ID that drifts.** Pin to the model
  identifier the provider commits to being immutable (not a
  "latest" alias). If the provider releases minor updates
  under the same ID, state that in §1.
- **Unpublished slice.** A slice retained internally without
  a surface where the subject or regulator can read it does
  not discharge Art. 13 / 14. Even if the full URL is on the
  customer dashboard, the slice should be discoverable.
- **No Art. 14 flow for indirect-collection.** AI systems
  often process personal data about non-users (third-party
  references, aggregated web data). §8 must address the Art.
  14 flow or disable the processing.
- **Confusing the slice with the DPO office's prerogative.**
  The slice is authored by engineering + product with DPO
  review. If the DPO office drafts the entire slice, the
  team has not built the muscle to maintain it.

## 6. References

Primary standards and upstream sources:

- Regulation (EU) 2016/679 — General Data Protection Regulation
  (Articles 5, 13, 14, 15–22, 30, 35).
  <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- NIST AI Risk Management Framework 1.0 — Govern / Map /
  Measure / Manage.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST Privacy Framework 1.0.
  <https://www.nist.gov/privacy-framework>
- ISO/IEC 42001:2023 — AI management system.
  <https://www.iso.org/standard/81230.html>
- ISO/IEC 27701:2019 — Privacy information management.
  <https://www.iso.org/standard/71670.html>
- Model Cards for Model Reporting (Mitchell et al., 2019).
  <https://arxiv.org/abs/1810.03993>
- OWASP Machine Learning Security Top 10 (ML02 Data Leakage;
  ML06 AI Supply Chain Attacks).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS (`AML.T0024` Exfiltration via ML Inference API;
  `AML.T0019` Publish Poisoned Datasets).
  <https://atlas.mitre.org/>

Related solutions in this track: [[exercise-01]] (charter —
§4 deliverable R-CARD-01); [[exercise-02]] (DPO partnership —
§2.3 RACI row); [[exercise-04]] (review board — the slice is
part of the pre-read); [[exercise-06]] (evidence crosswalk —
the slice is evidence for A.8.5 and A.5.3); cross-references:
[[mod-103]] (datasheet, ML-BoM); [[mod-104]] (redactor);
[[mod-105]] (memorisation evaluation); [[mod-106]] (DP);
[[mod-109]] exercise-06 (system-card privacy slice this
plugs into); [[mod-110]] (DSR); [[mod-111]] exercise-01 (DPIA).
