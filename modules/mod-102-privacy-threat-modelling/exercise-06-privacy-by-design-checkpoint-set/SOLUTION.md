# Exercise 06 — Privacy by Design Checkpoint Set — Reference Solution

## 1. Solution overview

This is a **design + authoring exercise**. The learner takes the
DFD ([[exercise-01]]), the LINDDUN threat register ([[exercise-02]]
re-tagged in [[exercise-04]]), the MAESTRO deep-dive
([[exercise-03]]), and the persona-plus-routing ([[exercise-05]])
and produces a **Privacy by Design (PbD) checkpoint set** —
the per-SDLC-phase gates that convert the threat-modelling output
into enforceable engineering practice.

A "checkpoint" is a specific, named, inspectable moment in the
SDLC (a step in a template, a required artefact, a CI gate, a
review signature) that answers: *if this checkpoint is green,
what have we demonstrated?* Not "we care about privacy" — but
"the DFD lives at `dfd/`; the register lives at `linddun-go/`;
the controls catalogue lives at `personas/control-inventory.md`
with Status tags; the Art. 13 notice copy was reviewed on 2026-05."

The checkpoint set is the day-to-day privacy-engineering artefact.
LINDDUN and PRAM produce findings; the checkpoint set turns
findings into recurring gates so the findings do not re-open
next release.

The reference is grounded in two concrete frameworks:

- **Ann Cavoukian's 7 Foundational Principles of Privacy by
  Design** (2009) — Proactive not Reactive; Privacy as the
  Default; Privacy Embedded into Design; Full Functionality
  (positive-sum); End-to-End Security — Full Lifecycle Protection;
  Visibility and Transparency; Respect for User Privacy. The
  principles are not a rulebook; they are a vocabulary for
  structuring the checkpoints.
- **ISO/IEC 31700-1:2023** *Consumer protection — Privacy by
  design for consumer goods and services* — the international
  standard that formalises the Cavoukian principles as auditable
  requirements. Where ISO 31700-1 names a requirement, the
  checkpoint references it.

The assessable output:

```
pbd/
├── principles-map.md       # 7 Cavoukian principles → ISO 31700-1 → engineering checkpoints
├── sdlc-checkpoints.md     # per-phase checkpoints (gates, artefacts, reviewers)
├── checkpoint-catalogue.md # one row per checkpoint: owner, trigger, pass/fail criteria
├── ci-gates.md             # the mechanisable subset (CI jobs, invariants)
├── review-signatures.md    # the non-mechanisable subset (reviews, sign-offs)
├── evidence-bundle.md      # how a reviewer reads the evidence end-to-end
└── README.md               # how-to-run; refresh cadence
```

Reads from: [[exercise-01]]–[[exercise-05]]; GDPR Art. 25 (PbD/default);
ISO/IEC 31700-1; Cavoukian 7 principles.
Feeds: [[mod-111]] ex-01 DPIA (the checkpoint set is the "measures
implementing data-protection by design and by default" section);
[[mod-111]] ex-06 regulator-facing bundle (the evidence bundle is
the regulator-ready view); [[mod-112]] ex-04 privacy review board
pre-read.

## 2. Worked answer

### 2.1 Cavoukian 7 principles → ISO 31700-1 → engineering checkpoints

The map is one-to-many: each principle resolves to 2–5
checkpoints. ISO 31700-1 anchors the principles to
auditable clauses.

| Cavoukian principle | ISO 31700-1 (indicative clause) | Engineering checkpoints (ids below) |
|---|---|---|
| **1. Proactive not Reactive; Preventative not Remedial** | Design-phase requirements; threat-model mandate | CP-01 DFD present at design review; CP-02 LINDDUN GO register current; CP-03 deep-dive triggered on load-bearing rows |
| **2. Privacy as the Default Setting** | Default settings favour privacy; consent is granular | CP-04 Opt-out defaulted on for secondary purposes; CP-05 purpose-tag CI gate; CP-06 retention policy per element with named default |
| **3. Privacy Embedded into Design** | Controls are integrated, not bolted-on | CP-07 Control-inventory status tags enforced; CP-08 system-prompt invariant CI gate; CP-09 output filter runtime invariant |
| **4. Full Functionality — Positive-Sum, not Zero-Sum** | Privacy and functionality co-optimised | CP-10 Opt-out does not disable primary purpose; CP-11 decision log of accepted trade-offs with signer |
| **5. End-to-End Security — Full Lifecycle Protection** | Data protection over the full lifecycle | CP-12 Retention per element; CP-13 encryption at rest + in transit; CP-14 cross-tenant / cross-region invariants; CP-15 incident-response runbook refreshed |
| **6. Visibility and Transparency — Keep it Open** | Information to subjects; third-party transparency | CP-16 Art. 13/14 notice up-to-date; CP-17 model/system card privacy slice; CP-18 sub-processor list current |
| **7. Respect for User Privacy — Keep it User-Centric** | Subject access, rectification, erasure, objection, portability; subject consultation | CP-19 DSR runbook + SLA; CP-20 subject consultation panel annually; CP-21 opt-out backfill job; CP-22 workforce-subject LIA + Works Council |

ISO/IEC 31700-1:2023 is organised as eight clauses, five of
which carry roughly thirty high-level requirements grouped under
design, default settings, controls integration, trade-off
records, lifecycle protection, transparency, and subject-rights
themes (see the ISO preview at
<https://webstore.ansi.org/preview-pages/ISO/preview_ISO+31700-1-2023.pdf>).
The CP-01..CP-22 checkpoints below map to those themes in that
order; learners should align each checkpoint with the exact
clause number from a licensed copy of the standard when
producing an audit-ready crosswalk.

### 2.2 SDLC checkpoints

A compact view of the SDLC with the checkpoints attached. The
column "Mechanisable" says whether the checkpoint runs in CI
(automated) or is a human review (sign-off).

| Phase | Checkpoint | Mechanisable? | Pass criterion | Owner |
|---|---|---|---|---|
| Discovery / scoping | CP-01 DFD present (current ver) | Partly (presence) | `dfd/diagram.md` + `elements.md` + `flows.md` current; CI checks modification date vs. open PR | Privacy Eng |
| Discovery / scoping | CP-02 LINDDUN GO register current | Partly | `linddun-go/threat-register.md` refreshed within 6 months, or diff'd with current DFD | Privacy Eng |
| Design review | CP-03 MAESTRO deep dive on load-bearing rows | Human | Deep dive exists for any row with composite ≥ 12 or org-impact ≥ 4 | Privacy Eng |
| Design review | CP-04 Secondary-purpose default = opt-out | Mechanisable | Config invariant: `secondary_purposes.default == 'opt_out'` | Privacy Eng |
| Design review | CP-11 Trade-off decision log entry | Human | Each "positive-sum" claim has a signer and an alternative considered | Privacy Eng + Eng Lead |
| Design review | CP-17 Model/system card privacy slice present | Human (ref: [[mod-112]] ex-03) | Card has intended use, training data, privacy threats, mitigations, limits | Product + Privacy Eng |
| Implementation | CP-05 Purpose_tag CI gate | Mechanisable | `tests/purpose-tag.spec` fails build on `purpose_tag` drift | Data Platform |
| Implementation | CP-06 Retention per element | Mechanisable | Data catalog has `retention_days` on every PD column; missing → build fail | Data Platform |
| Implementation | CP-07 Control-inventory status tags | Mechanisable | `personas/control-inventory.md` parsable; every "Enforced" has an artefact pointer | Privacy Eng |
| Implementation | CP-08 System-prompt invariant | Mechanisable | `tests/prompt_assembly.spec` asserts delimiter + source_role tags | Orchestrator |
| Implementation | CP-09 Output filter runtime invariant | Mechanisable | Integration test asserts filter is on; filter cannot be disabled by env | Orchestrator |
| Implementation | CP-13 Encryption at rest + in transit | Mechanisable | IaC asserts TLS + CMEK config | SRE |
| Implementation | CP-14 Cross-tenant / cross-region invariants | Mechanisable | `tests/tenant-isolation.spec`, `tests/region-pinning.spec` scheduled monthly + pre-release | SRE |
| Testing / eval | CP-07a Evaluation artefacts current | Mechanisable | Red-team, MIA, retrieval-partition, severe-advice evals present within quarter | ML Lead |
| Testing / eval | CP-07b Residual within threshold | Mechanisable + human | Injection ASR, cross-subject rate, re-id baselines all within thresholds; signed off | ML Lead + Priv Eng |
| Release | CP-16 Notice current (Art. 13/14) | Human | Notice reviewed within 12 months; references current sub-processors; references AI use | Priv Eng + Legal |
| Release | CP-18 Sub-processor list current | Partly | Trust page list matches vendor register; CI lint on manifest | Procurement |
| Release | CP-11a Release-blocking control gate | Mechanisable | Any "Enforced" control missing from runtime blocks release | SRE |
| Operation | CP-10 Opt-out does not disable primary purpose | Mechanisable + human | E2E test: opt-out on purpose #2 preserves purpose #1 functionality | Priv Eng |
| Operation | CP-15 Incident-response runbook current | Human | Runbook reviewed within 12 months; tabletop within 12 months | Sec Eng + Priv Eng |
| Operation | CP-19 DSR runbook + SLA | Mechanisable + human | DSR SLA green; access/erasure/rectify endpoints tested quarterly | DSR team |
| Operation | CP-20 Subject consultation panel | Human | Panel conducted within 12 months; notes published | Priv Eng + Product |
| Operation | CP-21 Opt-out backfill job | Mechanisable | Backfill job runs on opt-out toggle; monitored | Priv Eng |
| Operation | CP-22 Workforce LIA + Works Council | Human | LIA current; Works Council agreement in file | HR Ops + Priv Eng |
| Change management | CP-23 System-prompt change triggers re-run of CP-03 | Mechanisable | PR label `privacy-material:prompt` forces deep-dive review | Privacy Eng |
| Change management | CP-24 Sub-processor change triggers re-run of CP-16 + CP-18 | Mechanisable | PR label `privacy-material:vendor` forces notice + list update | Priv Eng + Legal |
| Change management | CP-25 Model-version change triggers eval refresh | Mechanisable | Model pin change label blocks on re-run of injection ASR + drift eval | ML Lead |

### 2.3 Checkpoint catalogue

The catalogue is one row per checkpoint with: id; principle(s); SDLC
phase; mechanisable; trigger; pass; fail; owner; evidence. Sample
rows below; full catalogue sits in `checkpoint-catalogue.md`.

#### CP-01 — DFD present and current

```
Id:            CP-01
Principle:     Proactive not Reactive
ISO 31700-1:   design-phase requirements  <!-- needs-research: cite clause -->
SDLC phase:    Discovery / scoping
Mechanisable:  Partly (presence + mod-date checked by CI; content is human)
Trigger:
  - on every design-review PR
  - on every DFD-touching PR (label `dfd:change`)
Pass:
  - `dfd/diagram.md`, `dfd/flows.md`, `dfd/elements.md`,
    `dfd/trust-boundaries.md`, `dfd/data-elements.md` all exist
  - file mod-dates within 6 months OR a CHANGELOG entry since
    last design review
  - all elements in diagram appear in `elements.md` (CI lint)
Fail:
  - presence check fails
  - staleness check fails
  - element drift between diagram and catalogue
Owner:         Privacy Engineering
Evidence:      `dfd/*`, CI job `privacy-dfd-lint`, PR template
Reference:     [[exercise-01]]
```

#### CP-08 — System-prompt invariant

```
Id:            CP-08
Principle:     Privacy Embedded into Design
ISO 31700-1:   controls-integration clauses  <!-- needs-research -->
SDLC phase:    Implementation
Mechanisable:  Yes
Trigger:
  - on every PR touching `services/orchestrator/**`
  - on every PR touching `docs/sys-prompt-v*.md`
Pass:
  - unit test `test_prompt_assembly::source_role_tag_present` green
  - unit test `test_prompt_assembly::delimiter_present` green
  - `sys-prompt-v*.md` loads a known-good fingerprint; drift
    fails the build unless `privacy-material:prompt` label
    (routes to CP-23)
Fail:
  - any test red
  - fingerprint drift without label
Owner:         Orchestrator team (co-signed by Privacy Eng)
Evidence:      CI run; `tests/prompt_assembly.spec`
Reference:     [[exercise-03]] L3-1/L3-2; [[exercise-05]] C-04
```

#### CP-20 — Subject consultation panel

```
Id:            CP-20
Principle:     Respect for User Privacy
ISO 31700-1:   subject consultation clauses  <!-- needs-research -->
SDLC phase:    Operation
Mechanisable:  No (human process)
Trigger:
  - annually
  - on any Art. 35 trigger (new processing, new technology)
Pass:
  - panel convened within last 12 months
  - representative of subject population (n ≥ 20 for a nontrivial
    product; pre-registered demographic mix)
  - results published to `reports/panel-YYYY-MM.md` with the
    privacy-notice uplift recommendations addressed
Fail:
  - no panel within 12 months
  - panel conducted but results not integrated
Owner:         Privacy Engineering + Product
Evidence:      `reports/panel-*.md`; notice-uplift tracker
Reference:     [[mod-111]] ex-01
```

Full catalogue has one entry per CP-01..CP-25. Every entry
answers: when does this fire; how does a reviewer check it; what
is the evidence; who signs.

### 2.4 CI gates — the mechanisable subset

The CI jobs that enforce the mechanisable checkpoints. The point
is that at merge time, a human does not have to remember the
gates — the gates block the merge if green, let it through if
all pass.

```yaml
# .github/workflows/privacy-gates.yml  (schematic)

name: privacy-gates
on:
  pull_request:
    paths:
      - 'services/**'
      - 'dfd/**'
      - 'linddun-go/**'
      - 'personas/**'
      - 'pbd/**'
      - 'docs/sys-prompt-*.md'
      - 'docs/retention-*.md'
jobs:
  dfd-lint:
    # CP-01: presence + element consistency
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: scripts/privacy/dfd_lint.py --fail-on-drift

  register-freshness:
    # CP-02
    steps:
      - uses: actions/checkout@v4
      - run: scripts/privacy/register_freshness.py --max-age-days 180

  deep-dive-coverage:
    # CP-03: any row with composite >= 12 has a maestro doc
    steps:
      - uses: actions/checkout@v4
      - run: scripts/privacy/deep_dive_coverage.py

  purpose-tag:
    # CP-05
    steps:
      - uses: actions/checkout@v4
      - run: pytest tests/purpose-tag.spec

  retention-column:
    # CP-06
    steps:
      - uses: actions/checkout@v4
      - run: scripts/privacy/retention_lint.py

  control-inventory:
    # CP-07
    steps:
      - uses: actions/checkout@v4
      - run: scripts/privacy/control_inventory_lint.py

  prompt-assembly:
    # CP-08
    steps:
      - uses: actions/checkout@v4
      - run: pytest tests/prompt_assembly.spec

  output-filter-invariant:
    # CP-09
    steps:
      - uses: actions/checkout@v4
      - run: pytest tests/output_filter.spec

  tenant-isolation:
    # CP-14 (schedule separately as monthly)
    steps:
      - uses: actions/checkout@v4
      - run: pytest tests/tenant-isolation.spec

  region-pinning:
    # CP-14
    steps:
      - uses: actions/checkout@v4
      - run: pytest tests/region-pinning.spec

  privacy-material-label-handler:
    # CP-23/24/25
    steps:
      - uses: actions/checkout@v4
      - run: scripts/privacy/handle_privacy_material_label.py
```

The scripts enumerated above are referenced; each has a stub
specification in `ci-gates.md` so an engineer can implement
without re-reading this exercise:

- `scripts/privacy/dfd_lint.py` — checks that every element id in
  `dfd/diagram.md` appears in `dfd/elements.md` and vice versa;
  that every flow has a data-elements list; that every TB has a
  reason.
- `scripts/privacy/register_freshness.py` — looks at
  `linddun-go/threat-register.md` `Last session: YYYY-MM-DD`
  front-matter and fails if older than N days.
- `scripts/privacy/deep_dive_coverage.py` — for every row in
  `linddun-go/threat-register.md` with composite ≥ 12 or
  org-impact ≥ 4, asserts a corresponding `maestro/*.md`.
- `scripts/privacy/retention_lint.py` — joins the data catalog
  with `dfd/data-elements.md`; every PD element must have a
  `retention_days` value (no TBD).
- `scripts/privacy/control_inventory_lint.py` — every entry in
  `personas/control-inventory.md` has (C-id, Kind, Status,
  Artefact); every Enforced entry has a non-empty Artefact.
- `scripts/privacy/handle_privacy_material_label.py` — detects
  the `privacy-material:*` PR labels and enforces the
  corresponding re-run requirements.

### 2.5 Review signatures — the non-mechanisable subset

Checkpoints that cannot be automated and must be reviewed by
named reviewers. Each has a schedule and a "stale" alert path.

| CP | Reviewer(s) | Cadence | Evidence storage |
|---|---|---|---|
| CP-03 | Privacy Eng (deep-dive author + reviewer) | On trigger | `maestro/*.md` with decision log |
| CP-11 | Eng Lead + Privacy Eng | Per design review | `pbd/decision-log.md` |
| CP-15 | Sec Eng + Privacy Eng | Annual + tabletop | `docs/incident-response/*.md` |
| CP-16 | Privacy Eng + Legal | Annual + on `privacy-material:vendor` label | `docs/notice/YYYY-MM.md` |
| CP-17 | Product + Privacy Eng | Per release | `docs/model-card/*.md` |
| CP-20 | Privacy Eng + Product | Annual | `reports/panel-*.md` |
| CP-22 | HR Ops + Privacy Eng | Annual | `docs/lia-workforce-*.md`, union agreement |

A stale signature is auto-flagged on the privacy-review dashboard
([[mod-111]] ex-02).

### 2.6 Evidence bundle — reviewer walkthrough

The evidence bundle is the artefact set a reviewer (internal
auditor, regulator, acquirer) reads to verify PbD compliance.
It is not a new document; it is a navigation path through the
artefacts the checkpoints have already produced.

```
Reviewer path (reader order):

1. dfd/README.md                         -- "what is the system"
2. dfd/diagram.md                        -- "what moves where"
3. linddun-go/threat-register.md         -- "what are the threats"
4. pram-overlay/two-impact-scores.md     -- "how are they scored"
5. maestro/*.md                          -- "where is the deep work"
6. personas/routing.md                   -- "who defends what"
7. personas/control-inventory.md         -- "what controls exist"
8. pbd/sdlc-checkpoints.md               -- "how do controls stay"
9. pbd/ci-gates.md + CI run history      -- "enforcement evidence"
10. pbd/review-signatures.md             -- "human-review evidence"
11. docs/incident-response/*.md          -- "what happens if it breaks"
12. reports/panel-*.md                   -- "what subjects think"
13. DPIA ([[mod-111]] ex-01)             -- "legal integration"
14. reg-bundle ([[mod-111]] ex-06)       -- "regulator-facing"
```

### 2.7 Three load-bearing design decisions

The checkpoints embed three decisions worth calling out
explicitly; a controller that disagrees should document the
divergence.

- **Privacy-material PR labels drive re-runs.** `privacy-material:
  prompt`, `:vendor`, `:model` are human-set labels that CI reads
  to force re-runs of the right checkpoints. A system that relies
  on reviewer memory for which artefacts to update after a
  prompt change is a system that quietly loses them.
- **Mechanisable + human are listed separately.** It is a
  temptation to list every checkpoint as "reviewed" and hope the
  review happens. Separating the two columns in §2.4/§2.5 shows
  a reviewer which gates are enforced vs. dependent on the
  human.
- **Residual acceptance is in the checkpoint set, not outside it.**
  CP-11 (trade-off decision log) and CP-07b (residual within
  threshold) are the gates; if the controller accepts a residual,
  the acceptance lives here, signed, dated, and conditional. See
  [[exercise-03]] §2.12.

### 2.8 Refresh and lifecycle

The checkpoint set itself has a refresh cadence:

- **Annually or on major system change** — review the set as a
  whole; add / remove checkpoints as the system shape changes.
- **On every LINDDUN refresh** — the checkpoint set may grow to
  cover a newly identified threat row.
- **On regulatory change** — a new state law, a new DPA clause,
  a new AI RMF profile may introduce a checkpoint.
- **On incident** — a post-incident review may introduce a new
  checkpoint to close a gap the incident exposed.

The owner of the checkpoint set is Privacy Engineering. The
set is in version control; an edit is a PR; the PR is reviewed
by the DPO.

### 2.9 How this feeds downstream

| Downstream | What it consumes |
|---|---|
| [[mod-111]] ex-01 DPIA | §2.1 principles-map and §2.2 checkpoint table populate the "measures by design and by default" section (Art. 35(7)(d)) |
| [[mod-111]] ex-02 privacy review | §2.5 review signatures become the review-board agenda |
| [[mod-111]] ex-06 regulator-facing bundle | §2.6 evidence bundle navigation is the bundle manifest |
| [[mod-112]] ex-03 model card privacy slice | CP-17 is the contract between PbD and the model card |
| [[mod-112]] ex-04 privacy review board | CP-07b residual acceptance feeds the board's decision log |

## 3. Implementation / artefact shape

```
pbd/
├── principles-map.md       # §2.1
├── sdlc-checkpoints.md     # §2.2
├── checkpoint-catalogue.md # §2.3
├── ci-gates.md             # §2.4
├── review-signatures.md    # §2.5
├── evidence-bundle.md      # §2.6
├── decision-log.md         # §2.7
└── README.md               # how-to-run; refresh cadence
```

All markdown; CI workflow lives next to the application CI; the
privacy-review dashboard ([[mod-111]] ex-02) subscribes.

## 4. Validation steps

1. **Every Cavoukian principle maps to ≥ 2 checkpoints.** A
   principle with one or zero checkpoints is under-operationalised.
2. **Every checkpoint has: id, principle(s), SDLC phase,
   mechanisable flag, trigger, pass criterion, fail criterion,
   owner, evidence pointer.** Missing any field invalidates the
   row.
3. **Mechanisable checkpoints have a CI gate or runtime
   invariant.** A checkpoint labelled Mechanisable without a
   script / test is misnamed.
4. **Non-mechanisable checkpoints have a human reviewer and a
   cadence.** A review without a reviewer or a cadence is a
   wish.
5. **Privacy-material PR labels wired to re-run requirements.**
   A system-prompt change that does not force CP-03 is a known
   failure mode; the label mechanism prevents it.
6. **Evidence bundle is a navigable reader path**, not a fresh
   document. Every step cites an existing artefact.
7. **Every load-bearing design trade-off has a dated,
   signed decision-log entry** (CP-11).
8. **Residual acceptance is inside the checkpoint set** (CP-07b),
   with signer and condition.
9. **ISO 31700-1 references** (even indicative) appear on the
   principles map.
10. **Refresh cadence is explicit** — the set is a living
    artefact.

## 5. Rubric

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| 7 Cavoukian principles mapped to engineering checkpoints with ISO 31700-1 reference | 2 | At least one checkpoint per principle; two or more preferred |
| Checkpoint catalogue has all required fields (id, principle, SDLC, mech flag, trigger, pass, fail, owner, evidence) | 2 | Field completeness |
| Mechanisable vs human columns separated; CI gates listed with scripts/tests; human reviews listed with reviewer + cadence | 2 | — |
| Privacy-material PR label mechanism wired to re-run requirements (prompt, vendor, model) | 1 | — |
| Evidence bundle is a navigation path over existing artefacts | 1 | — |
| Residual acceptance and trade-off decisions are themselves checkpoints (CP-07b, CP-11) with signers | 1 | — |
| Refresh cadence of the checkpoint set is stated | 1 | — |

Automatic failures:

- A principle mapped to zero checkpoints.
- Mechanisable claims without a script / test.
- Human reviews without a reviewer or a cadence.
- Residual accepted "outside" the checkpoint set.
- Evidence bundle written as a fresh document rather than a
  reader path.

## 6. Common mistakes

- **Cavoukian principles as decoration.** Writing the seven
  principles at the top and then producing an unrelated checklist.
  The map (§2.1) binds the two; keep the binding.
- **Everything is a review.** A set in which every checkpoint is
  "human review" is the set the engineer ignores at 4 pm on a
  Friday. Mechanise what can be mechanised.
- **Nothing is a review.** A set that is purely CI misses the
  checkpoints that genuinely cannot be mechanised (CP-20 subject
  consultation, CP-22 workforce LIA, CP-15 incident drill).
- **No label mechanism for privacy-material PRs.** System-prompt,
  vendor, and model-version changes are the three canonical
  "silent" privacy-material changes. A label + CI handler forces
  the re-runs.
- **Residual acceptance outside the set.** A residual accepted
  in a one-off email is not an accepted residual. Put it in
  CP-11 / CP-07b with signer and condition.
- **Evidence bundle as a fresh document.** The bundle is a
  reader path. Rewriting the evidence into a new document
  invites drift.
- **Checkpoint set treated as a one-off.** A set that does not
  refresh under incident or regulatory change is a frozen
  artefact. Refresh.
- **No ISO 31700-1 reference.** The standard formalises what
  Cavoukian articulated. A PbD set that does not cite the
  standard is behind the state of the art as of 2023.
- **Owner = "privacy".** Named teams or roles.

## 7. References

- Cavoukian, A. — *Privacy by Design: The 7 Foundational
  Principles* (2009; 2011 update). IPC Ontario.
  <https://www.ipc.on.ca/wp-content/uploads/resources/7foundationalprinciples.pdf>.
- ISO/IEC 31700-1:2023 — *Consumer protection — Privacy by design
  for consumer goods and services — Part 1: High-level
  requirements*. <https://www.iso.org/standard/84977.html>.
- ISO/IEC 29100:2024 — *Information technology — Security
  techniques — Privacy framework*.
  <https://www.iso.org/standard/85938.html>.
- GDPR — Article 25 (data protection by design and by default)
  and Article 35 (DPIA).
- LINDDUN — official project site.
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
- MITRE — *ATLAS*.
  <https://atlas.mitre.org/>.
