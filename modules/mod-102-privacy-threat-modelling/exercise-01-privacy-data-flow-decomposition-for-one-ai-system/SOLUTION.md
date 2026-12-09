# Exercise 01 — Privacy Data Flow Decomposition for One AI System — Reference Solution

## 1. Solution overview

This is a **modelling + authoring exercise**. The learner takes a
single AI system and produces the privacy-annotated data-flow
decomposition that every downstream privacy-threat-modelling pass
in this module ([[exercise-02]] LINDDUN GO, [[exercise-03]]
LINDDUN MAESTRO, [[exercise-04]] NIST PRAM overlay) will read as
its ground truth.

A privacy DFD is a security DFD plus four discipline moves:

1. Every **data element** on every flow and in every store is listed
   by name with a privacy classification (not just "payload").
2. Every element carries **purpose, lawful basis, retention, and
   subject category** (end user, non-user subject, workforce, etc.).
3. Trust boundaries are drawn where **privacy obligations change**
   (subject ↔ controller, controller ↔ processor, controller ↔ sub-
   processor, intra-controller role boundaries), not only where
   authentication does.
4. **AI-specific elements** are first-class: training corpus, model
   weights, embeddings/vector index, prompt + completion logs,
   feedback/RLHF data, system prompt, tool-call boundary.

LINDDUN PRO Step 1 and NIST PRAM Worksheet 2 both consume this
artefact; a sloppy DFD silently corrupts every downstream threat
rating, so the time is well spent.

The assessable output is a single directory:

```
dfd/
├── diagram.md              # DFD (ASCII or mermaid), element IDs labelled
├── elements.md             # external entities, processes, data stores
├── flows.md                # flow catalogue (ID, elements, trust boundaries)
├── trust-boundaries.md     # one row per boundary, justification
├── data-elements.md        # per-element privacy annotations
└── open-questions.md       # unresolved items that block threat modelling
```

The running example is **Support-RAG v2.1**, a customer-support
retrieval-augmented LLM assistant that drafts replies for a human
support agent to review and send. The same system is reused in
[[exercise-02]]–[[exercise-06]] of this module and in `mod-111`
exercise-01/exercise-03, so the DFD here is the module's canonical
reference model.

## 2. Worked answer

### 2.1 System one-liner and assumptions

> Support-RAG v2.1 is a controller-operated, cloud-hosted customer-
> support assistant. When a subject submits a ticket through the
> web form, Support-RAG retrieves similar historical tickets and
> knowledge-base passages and asks a hosted foundation model to
> draft a reply. A human support agent reviews, edits, and sends
> every reply. Operational telemetry (prompt, retrieval list,
> completion, latency) is logged for 14 days. Topic-level analytics
> and agent-coaching highlights are derived from retained telemetry.

Explicit assumptions (recorded so threat modelling is reproducible):

- **Controller / processor shape.** Acme is controller. Anthropic
  is sub-processor (hosted model API). Qdrant Cloud is sub-
  processor (vector index). Snowflake is sub-processor (analytics
  warehouse). All three have signed DPAs and are listed on the
  product trust page.
- **Subjects.** (a) end-user subjects who submit tickets; (b) non-
  user subjects mentioned in ticket content (a family member, a
  business contact); (c) workforce subjects — support agents whose
  draft-review behaviour is observed for coaching purpose #3.
- **Jurisdictions.** EEA, UK, California, Virginia, Colorado,
  Connecticut, Utah, Texas subjects in scope. HIPAA-covered-entity
  content is explicitly refused (no BAA).
- **Purposes.**
  1. Service delivery (generating draft replies) — Art. 6(1)(b).
  2. Topic analytics (aggregate) — Art. 6(1)(f) + opt-out.
  3. Agent coaching (per-agent) — Art. 6(1)(f) + workforce LIA.
- **Retention baselines.** Prompt+completion logs 14 days; retrieval
  index persists while source ticket is retained (120 days post-
  closure); embedding re-materialised on rectification/erasure.

### 2.2 DFD — the diagram

```
                              ┌───────────── TB-1: Subject ↔ Controller ────────────┐
                              │                                                     │
         ┌──────────────┐     │     ┌────────────────┐        ┌──────────────┐     │
         │ EE-1         │     │     │ P1  Ticket     │        │ DS-1         │     │
         │ End-user     │─F1──┼────▶│  intake API    │──F2───▶│ Ticket store │     │
         │ (subject)    │     │     │ (web + mobile) │        │ (RDBMS)      │     │
         └──────────────┘     │     └────────────────┘        └──────────────┘     │
                              │              │   ▲                   │             │
                              │           F3 │   │ F8                │ F4          │
                              │              ▼   │                   ▼             │
                              │     ┌────────────────┐        ┌──────────────┐     │
                              │     │ P2  Index      │──F5───▶│ DS-2 Vector  │     │
                              │     │  builder       │        │ index        │     │
                              │     │ (chunk+embed)  │        │ (Qdrant)     │     │
                              │     └────────────────┘        └──────────────┘     │
                              │                                      │             │
                              │                             F6       │             │
                              │                                      ▼             │
                              │     ┌────────────────┐        ┌──────────────┐     │
                              │     │ P3  Retriever  │◀──F7───│ P4  Draft    │     │
                              │     │ (kNN + rerank) │        │  orchestrator│     │
                              │     └────────────────┘        └──────────────┘     │
                              │                                 │   │   ▲          │
                              │                             F10 │   │F9 │ F14      │
                              │                                 │   ▼   │          │
                              │     ┌──────────────┐            │  ┌───────────┐   │
                              │     │ EE-3         │◀─ F11 ─────┘  │ EE-2      │   │
                              │     │ Hosted LLM   │               │ Agent     │   │
                              │     │ (Anthropic)  │─── F12 ─────▶ │ (workforce│   │
                              │     └──────────────┘               │  subject) │   │
                              │           ▲                        └───────────┘   │
                              │           │ TB-3: Controller ↔ Sub-processor      │
                              │           │                                        │
                              └───────────┼────────────────────────────────────────┘
                                          │
                                          │  F13: Agent sends reply to end user
                                          ▼
                                      ┌──────────────┐
                                      │ EE-1 (again) │
                                      └──────────────┘

              ┌───────── TB-4: Prod ↔ Analytics plane ──────────┐
              │                                                 │
              │     ┌────────────────┐        ┌──────────────┐  │
              │     │ P5 Telemetry   │──F15──▶│ DS-3 Log     │  │
              │     │  ingest        │        │ store (14d)  │  │
              │     └────────────────┘        └──────────────┘  │
              │             ▲                        │          │
              │             │ F16                    │ F17      │
              │             │                        ▼          │
              │             │                 ┌──────────────┐  │
              │   (from P4) │                 │ P6 Analytics │  │
              │             │                 │  + coaching  │  │
              │             │                 └──────────────┘  │
              │                                       │         │
              │                            F18        ▼         │
              │                                 ┌──────────────┐│
              │                                 │ DS-4 Topic   ││
              │                                 │ MV + coach   ││
              │                                 │ MV (Snflk)   ││
              │                                 └──────────────┘│
              │                                       │         │
              │                                   F19 ▼         │
              │                                 ┌──────────────┐│
              │                                 │ EE-4         ││
              │                                 │ Internal     ││
              │                                 │ consumers    ││
              │                                 └──────────────┘│
              └─────────────────────────────────────────────────┘

TB-1 Subject ↔ Controller            TB-3 Controller ↔ Sub-processor (Anthropic)
TB-2 Public internet ↔ Prod (gateway) TB-4 Prod plane ↔ Analytics plane (purpose boundary)
TB-5 Controller ↔ Workforce (agent surface)
TB-6 Cross-border transfer boundary (EEA → US) — overlaid on F11/F12
```

A mermaid version is kept alongside for readers who prefer rendered
diagrams; the ASCII version is the one reviewers touch in PRs.

### 2.3 Element inventory

**External entities (EE)**

| ID | Name | Role | Subject category | Notes |
|---|---|---|---|---|
| EE-1 | End user | Ticket author; reply recipient | End-user subject | Also appears as mentioning-party in some ticket content → generates non-user subjects |
| EE-2 | Support agent | Reviews and sends every reply | Workforce subject | Agent's review behaviour is observed for purpose #3 |
| EE-3 | Hosted LLM API (Anthropic) | Produces draft text from prompt | Sub-processor | Cross-border (EEA → US) transfer boundary |
| EE-4 | Internal analytics consumers | Product research, CS leadership | — | Read topic MV; purpose #2 |

**Processes (P)**

| ID | Name | Function |
|---|---|---|
| P1 | Ticket intake API | Authn, input validation, PII pre-scan, persistence |
| P2 | Index builder | Chunk ticket body, embed, upsert to vector index |
| P3 | Retriever | kNN search + per-subject-partition reranker + policy gates |
| P4 | Draft orchestrator | Build prompt, call hosted LLM, enforce output filter |
| P5 | Telemetry ingest | Collect prompt/completion/latency; apply redaction rules |
| P6 | Analytics + coaching | Build topic MV and agent-coaching aggregates |

**Data stores (DS)**

| ID | Name | Backing tech | Element set (see §2.5) | Retention |
|---|---|---|---|---|
| DS-1 | Ticket store | Postgres (per-region) | DE-1, DE-2, DE-3, DE-4, DE-5 | 120 days post-closure |
| DS-2 | Vector index | Qdrant Cloud | DE-6, DE-2 (metadata) | Co-terminous with DS-1 |
| DS-3 | Log store | OpenSearch | DE-7, DE-8, DE-9 | 14 days (reduced from 180) |
| DS-4 | Topic / coach MVs | Snowflake | DE-10, DE-11 | 400 days |

### 2.4 Flow catalogue

Each flow is identified; source and sink elements are named; trust
boundaries crossed are listed; the data elements carried on the
flow are enumerated so downstream LINDDUN/PRAM analysis has a
non-ambiguous target.

| Flow | From → To | Crosses | Data elements | Protocol / channel |
|---|---|---|---|---|
| F1 | EE-1 → P1 | TB-1, TB-2 | DE-1 (ticket body), DE-2 (subject_id), DE-3 (contact email), DE-4 (metadata), DE-5 (attachments) | HTTPS/TLS; app auth |
| F2 | P1 → DS-1 | — | DE-1..DE-5 | internal; TLS |
| F3 | DS-1 → P2 | TB-4 (purpose #1 ↔ #1 indexing) | DE-1, DE-2, DE-4 | internal; CDC stream |
| F4 | P2 → DS-1 (metadata back-write) | — | DE-4 (chunk_offsets) | internal |
| F5 | P2 → DS-2 | — | DE-6 (embedding), DE-2, DE-4 | internal; TLS |
| F6 | DS-2 → P3 | — | DE-6, DE-2, DE-4 | internal |
| F7 | P3 → P4 | — | DE-1 (retrieved chunks), DE-2, DE-4 | internal |
| F8 | DS-1 → P4 | — | DE-1 (ticket body for current ticket), DE-2 | internal |
| F9 | P4 → EE-2 | TB-5 | DE-12 (draft reply), DE-1, DE-2 | agent UI |
| F10 | EE-2 → P4 (edit / approve) | TB-5 | DE-13 (agent action, edits) | agent UI |
| F11 | P4 → EE-3 | TB-3, TB-6 | DE-14 (prompt = system prompt + retrieved chunks + ticket body) | HTTPS; API key |
| F12 | EE-3 → P4 | TB-3, TB-6 | DE-15 (completion) | HTTPS |
| F13 | EE-2 → EE-1 (via messaging) | TB-1 | DE-16 (final reply) | existing reply channel |
| F14 | P4 → P5 | TB-4 | DE-7 (prompt log), DE-8 (completion log), DE-9 (latency + metadata) | async queue |
| F15 | P5 → DS-3 | — | DE-7, DE-8, DE-9 | internal |
| F16 | DS-1 (agent action) → P5 | TB-4 | DE-13 | async queue |
| F17 | DS-3 → P6 | — | DE-7, DE-8, DE-9 | batch |
| F18 | P6 → DS-4 | — | DE-10 (topic cluster id, label), DE-11 (coach aggregate) | batch |
| F19 | DS-4 → EE-4 | TB-5 (role boundary) | DE-10, DE-11 | BI tool |

The flow catalogue is nontrivial to construct; it is the asset the
rest of the module reads from. Nineteen flows is in the expected
band for a RAG-with-telemetry system (10–25).

### 2.5 Data element inventory (privacy annotations)

The privacy annotations are what distinguish a privacy DFD from a
security DFD. The columns below are the minimum set; a mature
inventory also carries an "upstream source" column and a
"downstream consumers" column so a lineage query is answerable.

| ID | Element | Classification | Subject category | Purpose(s) | Lawful basis | Retention | Notes |
|---|---|---|---|---|---|---|---|
| DE-1 | Ticket body (free text) | PD / occasionally Art. 9 | End-user, non-user | #1, #2 | Art. 6(1)(b); Art. 6(1)(f) for #2 | 120 d post-closure | Occasional health / safety content |
| DE-2 | `subject_id` | Pseudonymous identifier | End-user | #1, #2, #3 | Art. 6(1)(b) | Co-terminous | Linkable to account |
| DE-3 | Contact email | PD | End-user | #1 | Art. 6(1)(b) | 120 d post-closure | Direct identifier |
| DE-4 | Ticket metadata (ticket_id, created_at, locale, product_sku) | Weak PD (linkable) | End-user | #1, #2 | Art. 6(1)(b) | 120 d post-closure | — |
| DE-5 | Attachments | PD; variable sensitivity | End-user, non-user | #1 | Art. 6(1)(b) | 120 d post-closure | Scanned for sensitive content at intake |
| DE-6 | Embedding (chunk vector) | Derived; re-identifiable under similarity attack | End-user, non-user | #1 | Art. 6(1)(b) | Co-terminous with DE-1 | Not disclosed externally |
| DE-7 | Prompt log | Derived PD; includes DE-1 + DE-14 | End-user, non-user | Debug | Art. 6(1)(f) + opt-out | 14 d | Redaction rules applied at ingest |
| DE-8 | Completion log | Derived PD | End-user, non-user | Debug | Art. 6(1)(f) + opt-out | 14 d | — |
| DE-9 | Latency + request metadata | Operational | — | Debug | Art. 6(1)(f) | 14 d | Low sensitivity but linkable |
| DE-10 | Topic cluster label + size + examples | Derived | End-user (aggregate; small-k risks re-id) | #2 | Art. 6(1)(f) + opt-out | 400 d | Small clusters suppressed (k ≥ 50) |
| DE-11 | Agent coaching aggregate | Workforce derived | Workforce | #3 | Workforce LIA | 400 d | Observes agent, not subject |
| DE-12 | Draft reply (pre-approval) | Derived PD (contains DE-1 + retrieved chunks) | End-user, non-user | #1 | Art. 6(1)(b) | Session-ephemeral | Never leaves the controller edge |
| DE-13 | Agent action (approve / edit) | Workforce behaviour | Workforce | #3 | Workforce LIA | Co-terminous with DE-1 | — |
| DE-14 | Prompt (to LLM) = system prompt + retrieved chunks + DE-1 | PD, Art. 9 possible | End-user, non-user | #1 | Art. 6(1)(b) | Session-ephemeral (also logged as DE-7) | Crosses TB-3, TB-6 |
| DE-15 | Completion (from LLM) | Derived PD | End-user | #1 | Art. 6(1)(b) | Session-ephemeral (also logged as DE-8) | Crosses TB-3, TB-6 |
| DE-16 | Final reply sent | PD | End-user | #1 | Art. 6(1)(b) | Co-terminous with DE-1 | Supervised by agent |

Rule of thumb: if a reviewer can point at a line in `elements.md`
or `flows.md` and ask "what's the data?", `data-elements.md` must
answer with a listed DE-id. No handwaving.

### 2.6 Trust boundaries

Trust boundaries are drawn where a **privacy obligation changes**,
not only where an authentication boundary sits. Six boundaries
are load-bearing here.

| ID | Boundary | Why it matters |
|---|---|---|
| TB-1 | End-user subject ↔ Controller | Subject expectations / Art. 13 notice applies here; consent/opt-out collected here |
| TB-2 | Public internet ↔ Prod gateway | Classical security boundary; relevant to C2/C3 disclosure analysis |
| TB-3 | Controller ↔ Sub-processor (Anthropic) | Art. 28 DPA; SCCs for Chapter V; vendor-incident attack path |
| TB-4 | Production (purpose #1) ↔ Analytics plane (purpose #2/#3) | Purpose-limitation boundary; opt-out on purpose #2 must enforce here |
| TB-5 | Controller ↔ Workforce (agent surface) | Workforce LIA (Art. 88 / WP29 2/2017); employee-monitoring rules |
| TB-6 | Cross-border (EEA → US) | Chapter V transfer mechanism (SCCs); overlay on F11/F12 |

Every flow in §2.4 lists the boundaries it crosses. A flow that
crosses TB-3 or TB-6 is marked in red in the diagram and is
load-bearing for Insecurity / Non-compliance threats in LINDDUN.

### 2.7 AI-specific decomposition notes

AI systems collapse a lot of value into opaque elements; a DFD that
ignores the AI-specific decomposition will miss half the threats.
The decisions below apply to Support-RAG and generalise:

- **Training is excluded as a data action.** Support-RAG does not
  self-train; the hosted model receives no training data from the
  controller. If the system self-trained (e.g., fine-tuned on
  ticket content), a `P7 Training pipeline` process and a
  `DS-5 Training corpus / checkpoints` store would appear here and
  all downstream analysis would carry three additional data actions
  (train-time collection, train, publish derivative). See `mod-103`
  for the training-corpus governance that then applies.
- **Embeddings are first-class.** DE-6 is an inferrable, linkable,
  disclosure-sensitive element. Embedding stores are not just
  "search indexes"; they carry re-identification risk (see
  [[mod-105]]) and must appear in the DFD.
- **The prompt is a composite personal data element.** DE-14 = system
  prompt + retrieved chunks + ticket body. Threat modelling against
  "the prompt" without naming the composition leads to inconsistent
  analysis. Always decompose.
- **System prompt is itself a design asset.** It is not personal
  data, but it carries the policy boundaries that enforce purpose
  #1; a change to it changes several threat ratings. We do not list
  it as a DE but reference it as an invariant artefact
  (`docs/sys-prompt-v2.1.md`).
- **Human review is a mitigation, not a decomposition move.** The
  agent at EE-2 does not disappear the C1 (disclosure to subject)
  flow; it modulates the risk. Draw the flow then score the
  mitigation.
- **Feedback / RLHF is present even if you don't call it that.**
  DE-13 (agent action) is the de-facto feedback signal; if it is
  ever used to retrain or fine-tune (today: no), the DFD grows a
  new flow and an F-G new data action.

### 2.8 Open questions block

A DFD inherits uncertainty. Record it so the next pass sees it.

```
- What is the retention policy on attachment thumbnails rendered in
  the agent UI? (Owner: agent surface team; due before
  [[exercise-02]].)
- Are Anthropic request/response records logged on their side under
  the "no training on business API" clause? (Open; cross-check DPA
  §5.2.)
- Is the topic-MV k-anonymity threshold (k ≥ 50) enforced or just
  reported? (Open; CI gate missing.)
- For which jurisdictions does the agent-coaching purpose #3
  require Works-Council / Union notification before deployment?
```

Open questions must not be silently closed. They block threat
modelling and feed the DPIA ([[mod-111]] exercise-01).

### 2.9 How this DFD feeds the module

| Downstream exercise | Reads from | Uses for |
|---|---|---|
| [[exercise-02]] LINDDUN GO | §2.4 flow catalogue + §2.6 TBs | Pick one per-flow threat card per LINDDUN category |
| [[exercise-03]] LINDDUN MAESTRO | One flow (recommended: F11/F12) | Deep decomposition, layered agentic analysis |
| [[exercise-04]] NIST PRAM overlay | §2.4 catalogue → PRAM data actions | Cross-map LINDDUN categories to PRAM 9-PDA taxonomy |
| [[exercise-05]] misuse persona + control routing | §2.3 external entities | Attach adversarial personas to EE-1/EE-2/EE-3 |
| [[exercise-06]] PbD checkpoint set | All of §2.3–§2.5 | Checkpoints are keyed by element id |

A refactor that changes an element ID or renames a flow invalidates
downstream state and must be signalled in `dfd/CHANGELOG.md`.

## 3. Implementation / artefact shape

```
dfd/
├── diagram.md              # ASCII + mermaid; element IDs match elements.md
├── elements.md             # §2.3 (EE, P, DS)
├── flows.md                # §2.4
├── trust-boundaries.md     # §2.6
├── data-elements.md        # §2.5
├── open-questions.md       # §2.8
├── CHANGELOG.md            # refactor signals for downstream exercises
└── README.md               # system one-liner + how-to-read
```

Versioned alongside the system in git. Diffs on this directory
auto-ping the privacy-review distribution list ([[mod-111]]
exercise-02). `diagram.md` is markdown so PR reviewers do not need
a diagramming tool.

## 4. Validation steps

1. **Every flow lists its data elements by ID.** `rg -n "^\| F" flows.md`
   and grep for rows where the "Data elements" column is empty or
   says "payload" — fail.
2. **Every external entity has a subject-category tag** (end-user,
   non-user, workforce, or none). An EE without a tag silently
   loses downstream threat coverage.
3. **Every trust boundary has a one-sentence reason.** A TB without
   a reason is decoration.
4. **Every data store has a retention value** (either in days or
   co-terminous with a parent). "TBD" is an open question, logged.
5. **AI-specific elements are first-class.** Check: embeddings
   appear as their own DE id; prompt is decomposed; log elements
   exist for prompt and completion if logs are kept.
6. **Purpose-limitation boundary exists.** If the system has more
   than one purpose, there is a trust boundary where purpose
   switches (here: TB-4). A flow that crosses TB-4 without a
   gating control is a threat candidate for [[exercise-02]].
7. **Sub-processor flows crossed by a transfer boundary are
   flagged.** Here, F11/F12 cross TB-3 and TB-6; both are listed.
8. **Diagram and catalogue are consistent.** Every element in the
   diagram appears in `elements.md`; every element in `elements.md`
   appears in the diagram.
9. **Open questions are listed, not hidden.** A DFD with zero open
   questions on a non-trivial system is suspicious; something was
   silently assumed.
10. **CHANGELOG.md exists and the system version is pinned.** A DFD
    without a version is unversioned threat modelling.

## 5. Rubric

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| Diagram covers subject intake, processing, storage, disclosure (C*) paths; element IDs are consistent | 2 | Pattern: no end-to-end gap |
| Every flow row carries a data-element list (DE IDs) | 1 | Not "payload" |
| Every data element has classification + subject category + purpose + lawful basis + retention | 2 | 5 columns — all 5 or fail |
| Trust boundaries include subject↔controller, controller↔(sub)processor, purpose-limitation, workforce, cross-border (at least 4 of 5 where applicable) | 2 | Named + one-line reason |
| AI-specific elements decomposed: embedding, prompt (composition), completion, prompt/completion logs, system prompt referenced; training path either present or explicitly N/A | 2 | Decomposition discipline |
| Open-questions list is present and non-empty | 1 | Honest uncertainty |

Automatic failures:

- Flow catalogue missing. The DFD is only a picture without the
  catalogue.
- Embedding store listed only as "search index" without a data
  element.
- Sub-processor or cross-border flow drawn without the transfer
  trust boundary.
- Purpose-limitation boundary absent on a system with more than one
  purpose.
- Diagram and catalogue drift (element in one, not the other).
- Retention "TBD" without a corresponding open-questions entry.

## 6. Common mistakes

- **Collapsing "prompt" into one bubble.** DE-14 is a composite of
  the system prompt, retrieved chunks, and the ticket body. Threat
  modelling the "prompt" instead of the composition gives wrong
  ratings — the ticket body carries different sensitivity from the
  system prompt.
- **Omitting telemetry.** P5/DS-3 and the prompt/completion logs
  are where Surveillance and Insecurity threats land. A system
  "without logs" is a common omission that makes the retention /
  Surveillance analysis in [[exercise-02]] vacuous.
- **Treating the agent as the subject.** The agent at EE-2 is a
  workforce subject under purpose #3 and a workforce role under
  purpose #1. Modelling the agent as a controller insider only
  loses the workforce-privacy obligations (Art. 88, WP29 2/2017).
- **Drawing sub-processors as internal.** Anthropic (EE-3) is an
  external entity that crosses TB-3 (and here TB-6). Drawing the
  hosted-LLM call as a process inside the trust envelope loses the
  Art. 28 + Chapter V analysis.
- **Missing non-user subjects.** Ticket bodies occasionally mention
  a third party (family member, business contact). Subject
  category "non-user" must be carried on DE-1, DE-5, DE-14, DE-15.
  Many DFDs forget this and the downstream PRAM in [[exercise-04]]
  (and [[mod-111]] exercise-03) then under-weights disclosure risk.
- **One huge trust boundary.** A single "prod VPC" boundary is a
  security boundary. The privacy obligations don't change at the
  VPC edge; they change at the subject edge, the processor edge,
  the purpose edge, the workforce edge, and the border. Draw them.
- **Retention as "default".** "Default retention" is a policy
  statement, not a data-element annotation. The DFD must carry the
  actual number (or a pointer to the policy row that resolves to
  one).
- **Hiding uncertainty.** Open questions are a sign of maturity, not
  weakness. A DFD without open questions is either exhaustively
  stabilised (rare) or silently assuming.

## 7. References

- LINDDUN — official project site, methodology, and PRO guide.
  <https://linddun.org/>.
- NIST — *Privacy Framework v1.0* (2020).
  <https://www.nist.gov/privacy-framework>.
- NIST — *Privacy Risk Assessment Methodology (PRAM)* resource page
  and workbook.
  <https://www.nist.gov/privacy-framework/resource-repository/browse/privacy-risk-assessment-methodology-pram>.
- NIST — NISTIR 8062, *An Introduction to Privacy Engineering and
  Risk Management in Federal Systems* (2017).
  <https://nvlpubs.nist.gov/nistpubs/ir/2017/NIST.IR.8062.pdf>.
- NIST — *AI Risk Management Framework 1.0* (2023).
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- OWASP — *Machine Learning Security Top 10*.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE — *ATLAS* (Adversarial Threat Landscape for AI Systems).
  <https://atlas.mitre.org/>.
- Article 29 Working Party — *Opinion 2/2017 on data processing at
  work* (WP249). <https://ec.europa.eu/newsroom/article29/items/610169>.
