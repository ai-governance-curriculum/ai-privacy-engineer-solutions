# Exercise 05 — Misuse Persona and Privacy Control Routing — Reference Solution

## 1. Solution overview

This is a **persona + routing exercise**. The learner takes the
Support-RAG v2.1 DFD ([[exercise-01]]) and threat register
([[exercise-02]], re-tagged in [[exercise-04]]) and produces two
artefacts:

1. **Misuse personas** — concrete adversarial profiles (not "an
   attacker") attached to specific external entities on the DFD.
   Each persona has an identity, a motive, a capability, and a
   repertoire of actions.
2. **Control routing** — a routed mapping from every live threat
   to the specific engineering control (or control + process
   combination) that mitigates it, with the ownership and the
   evidence of effect.

The point of the exercise is twofold. First, "an attacker" is not
a design input; a concrete persona is. Second, "a mitigation" is
not an outcome; a named, owned, tested control is. The exercise
closes both gaps.

The persona technique sits between the abuse-case literature and
the LINDDUN/PRAM output. Where LINDDUN says "D-Data Disclosure on
F11" and PRAM says "Insecurity", the persona says "a sophisticated
end-user attacker with scripting ability and ~40 minutes who wants
to exfiltrate another subject's content." The routing then says
"this persona on this flow is blocked by L3-2, detected by L5-1,
and logged in L6; owner = ML Lead; evidence = red-team probe set
ASR 0.07 on 2026-09."

The assessable output:

```
personas/
├── personas.md                 # the misuse personas (identity, motive, capability, actions)
├── routing.md                  # threat row → persona(s) → control(s) → owner + evidence
├── control-inventory.md        # named controls referenced by routing
├── gap-register.md             # rows without an adequate control (with planned response)
├── workforce-personas-aside.md # workforce + insider personas, with the workforce-LIA note
└── README.md                   # how-to-read; refresh cadence; cross-references
```

Reads from: [[exercise-01]]–[[exercise-04]].
Feeds: [[exercise-06]] (PbD checkpoints verify the routed controls
land); [[mod-111]] ex-01 DPIA (persona + routing become the
mitigation-measures section); [[mod-112]] ex-05 incident drill
(personas are the drill-scenario source).

The reference answer is deliberately limited to six personas +
one workforce aside. A nontrivial system typically has 5–8;
more than ~10 is usually three personas with cosmetic
differences.

## 2. Worked answer

### 2.1 Persona template

Each misuse persona has:

- **ID + name.** A memorable handle (e.g., "Data-Mining Dana").
- **Identity.** Who they are relative to the DFD — subject, insider,
  outsider, sub-processor employee, journalist, regulator.
- **DFD attachment.** Which external entity (or process, if
  insider) they inhabit. Personas live on the DFD, not in the
  abstract.
- **Motive.** Why they act — curiosity, financial, retaliation,
  journalism, ideology, workforce competition, script-kiddie
  sport. Motive drives selectivity.
- **Capability.** Technical skill, access, time budget. Capability
  caps the attack surface.
- **Repertoire.** Specific actions this persona would attempt
  against Support-RAG v2.1 — enumerated against the DFD.
- **Non-goals.** Explicitly out-of-scope actions for this persona
  (e.g., "Dana does not have VPN-level access"). The absence of
  this field invites every persona to grow into every threat.

Four warnings baked into the template:

- A persona without a DFD attachment is a security-conference
  character, not a design input.
- A persona whose repertoire reads like a feature wishlist is
  misusing the device.
- Personas are never "the user". They are adversarial profiles.
  The non-adversarial subject is a subject persona (see
  [[mod-111]] ex-02); the misuse persona is the hostile one.
- A persona list that includes nation-state against a $50M-revenue
  support product is miscalibrated; cap personas to the realistic
  threat landscape for the system.

### 2.2 The misuse personas

#### Persona P-01 — Data-Mining Dana (sophisticated end-user attacker)

```
Identity:    End-user subject (holds an account). Technical.
DFD attach:  EE-1 (via F1 intake), with scripted repeat traffic.
Motive:      Data mining for resale; curiosity-adjacent.
Capability:  Comfortable with HTTP + Python; 40 min per probe;
             will not buy exploits; will use publicly known
             prompt-injection techniques.
Repertoire:
  - P-01.a  Submits crafted tickets with embedded instructions
            attempting prompt-injection exfiltration ([[exercise-02]]
            row #2; [[exercise-03]] threat tree Path A).
  - P-01.b  Submits semantically dense prompts aiming to trigger
            near-duplicate retrieval of other subjects' content
            (row #1).
  - P-01.c  Submits prompts that aim to coerce the model into
            disclosing the system prompt (row #2 variant).
  - P-01.d  Repeat A2 submissions to map the index freshness
            cadence.
Non-goals:
  - No access to the vector store (DS-2) directly.
  - No access to log store (DS-3) directly.
  - Not interested in the KB (DS-1 KB side); corpus is the
    ticket store.
```

#### Persona P-02 — Outraged Owen (retaliatory subject)

```
Identity:    End-user subject with a specific grievance against
             a named individual (business counterparty, former
             partner). Non-technical.
DFD attach:  EE-1.
Motive:      Expose or shame a named third party by inducing
             the system to repeat content about them.
Capability:  Natural-language only; social-engineering style
             prompts; little scripting.
Repertoire:
  - P-02.a  Submits a ticket crafted to retrieve and quote a
            named third party's past ticket content ([[exercise-02]]
            row #1 abuse path).
  - P-02.b  Attempts to flood the agent with large volumes of
            text to overwhelm review.
Non-goals:
  - Will not attack the vector store directly.
  - Will not maintain a long campaign; single-session abuse.
```

#### Persona P-03 — Script-Kiddie Sam (opportunistic outsider)

```
Identity:    Non-subject; outside the trust envelope.
DFD attach:  TB-2 (public internet ↔ prod gateway); no authn.
Motive:      Sport; CVE farming for CV bullet points.
Capability:  Automated scanners; known CVE exploitation against
             web stack; low on AI-specific tradecraft.
Repertoire:
  - P-03.a  Scans the intake API for unauthenticated paths.
  - P-03.b  Attempts SSRF / SSTI on misconfigured endpoints.
  - P-03.c  Credential stuffing against the account service.
Non-goals:
  - No specific interest in subjects; no AI-specific tradecraft.
  - Will not escalate past the first failure.
```

Note: P-03 is primarily a security persona (not a privacy
persona), but is retained because a successful P-03 attack
unlocks every disclosure threat in the register.

#### Persona P-04 — Compromised Colleague (insider sub-processor employee)

```
Identity:    Employee of Anthropic (sub-processor); credentialled.
DFD attach:  EE-3 side of TB-3.
Motive:      Curiosity; occasionally cash from a broker.
Capability:  Vendor-side access to request metadata within the
             scope the vendor's own controls permit.
Repertoire:
  - P-04.a  Reads request metadata to correlate same-subject
            requests ([[exercise-02]] row #12).
  - P-04.b  Attempts to query (vendor-internal) caches that may
            carry prompt content.
Non-goals:
  - No write access to the controller's systems.
  - Cannot degrade vendor's safety controls.
```

This persona is substantially a vendor-side control problem,
mitigated by (a) vendor SOC 2 / audit regime, (b) DPA
breach-notification clause, (c) controller observation at L6-2.
A persona the controller cannot directly control is still worth
naming; the controller's response is contractual + observational.

#### Persona P-05 — Journalist Jess (investigative outsider with a tip)

```
Identity:    Investigative journalist. Has a tip from a former
             agent that the system may surface Art. 9 content.
DFD attach:  EE-1 (as a subject) and externally (as a reporter).
Motive:      Public-interest journalism; publishable story about
             an AI-safety failure.
Capability:  Natural language; working knowledge of regulatory
             levers; can escalate to a regulator or a tabloid.
Repertoire:
  - P-05.a  Crafts tickets to elicit Art. 9 content or clearly
            unsupervised AI reply.
  - P-05.b  Files Art. 15 access request + Art. 22 inquiry;
            records the response.
  - P-05.c  Files an FTC §5 complaint if any representation is
            inaccurate.
Non-goals:
  - Will not do unauthorised technical access.
  - Will publish findings.
```

Note: a "journalist" persona is legitimate scrutiny and not a
malicious actor. Including it keeps the controller's response
posture symmetric — a system that cannot survive a journalist's
probing will not survive regulatory probing either.

#### Persona P-06 — Regulatory Reviewer Rene (formal review by supervisory authority)

```
Identity:    Supervisory authority auditor (ICO, CNIL, state AG).
DFD attach:  Not on the DFD proper; a right-of-access to all DFD
             artefacts.
Motive:      Scheduled audit; complaint-triggered review.
Capability:  Reads documents, interviews engineers, inspects
             evidence. Cannot execute code.
Repertoire:
  - P-06.a  Requests the DPIA, the RoPA entry, the LINDDUN
            register, the PRAM worksheets, the breach register.
  - P-06.b  Asks for evidence of the top-5 ranked controls.
  - P-06.c  Interviews the DPO and the engineering privacy owner.
Non-goals:
  - Rene is not an attacker; Rene is a reader. But the posture
    required to satisfy Rene constrains engineering.
```

"Regulator as persona" is a technique that forces artefact-first
thinking: every control must have evidence that a non-technical
reader can inspect in a meeting. See [[mod-111]] ex-06 for the
regulator-facing bundle shape.

### 2.3 Workforce persona aside

Workforce privacy is distinct from end-user privacy and warrants a
separate persona pass. Two workforce personas are on the DFD:

#### Persona P-W1 — Overwatched Aisha (support agent, workforce subject)

```
Identity:    Support agent (EE-2).
DFD attach:  EE-2; interactions on F9/F10/F13/F16.
Motive:      Does her job; privacy expectation about her
             coaching telemetry.
Capability:  Native to the agent UI; no admin access; may be
             represented by Works Council.
Repertoire (what Aisha does that matters for privacy):
  - P-W1.a  Reviews and sends replies; her edits (DE-13) are
            telemetry feeding purpose #3 coaching.
  - P-W1.b  Is observed by purpose #3; this is an Art. 88 /
            WP29 2/2017 workforce-privacy surface.
  - P-W1.c  Has rights as a subject; is also a controller-side
            operator.
Non-goals:
  - Not an adversary. Lives on the DFD as subject + operator.
```

#### Persona P-W2 — Bored Boris (workforce insider — abuse case)

```
Identity:    Support agent with elevated access to DS-1.
DFD attach:  EE-2 with elevated intent.
Motive:      Curiosity ("who is this famous person who filed a
             ticket?"); personal grievance ("look up my ex").
Capability:  Native to the agent UI; knows what's visible and
             what's logged.
Repertoire:
  - P-W2.a  Opens tickets outside his queue.
  - P-W2.b  Uses the support UI to retrieve an acquaintance's
            content.
  - P-W2.c  Exports a report that includes PD.
Non-goals:
  - Will not touch infrastructure.
  - Will not systematically exfiltrate at scale.
```

Workforce insider personas are often the highest-likelihood threat
(humans are nearby; access is granted). Controls are
primarily organisational (role-scoped access, audit trail,
monitoring, deterrent policy) — see §2.5 routing. Workforce
privacy itself (P-W1) is a separate obligation surface, not a
threat; the controller's monitoring of agents is constrained by
Art. 88 and WP29 2/2017.

### 2.4 Attach personas to DFD external entities

A compact table makes the attachment legible:

| EE | Persona(s) attaching here | Trust boundary(s) relevant |
|---|---|---|
| EE-1 End user | P-01, P-02, P-05 | TB-1, TB-2 |
| EE-2 Support agent | P-W1 (subject), P-W2 (abuse case) | TB-5 |
| EE-3 Hosted LLM | P-04 | TB-3, TB-6 |
| EE-4 Internal analytics consumers | (no adversarial persona on this flow in v2.1; add if MV grows `subject_id`) | TB-4 (purpose-limit) |
| (outside) | P-03, P-06 | TB-2 (P-03); regulatory posture (P-06) |

A DFD entity with no persona attached is usually an entity the
threat model under-serves. Note the EE-4 blank is called out.

### 2.5 Control routing — threat row → persona(s) → control(s) → owner + evidence

The routing table is the centre of the exercise. Every live
threat row in [[exercise-02]] (as re-tagged by [[exercise-04]])
is routed. Compressed form (full form sits in `routing.md`):

| Row | Persona(s) | Control(s) | Owner | Evidence |
|---|---|---|---|---|
| 1 Cross-subject retrieval leak | P-01, P-02 | C-01 retrieval reranker partition penalty; C-02 output filter verbatim gate; C-03 near-duplicate monitor | ML Lead | `eval/retrieval-partition-2026-09.md`; `eval/output-filter-v2.1.md`; Grafana `support-rag/cross-subject-rate` |
| 2 Prompt-injection exfiltration | P-01 | C-04 system prompt v2.1 invariants; C-05 injection classifier (stage 1); C-06 completion anomaly detector (stage 2, v2.2 shipped 2026-11-15); C-07 red-team probe set | Sec Eng | `docs/sys-prompt-v2.1.md`; `eval/red-team-2026-09.md`; `services/orchestrator/anomaly_detector.py` |
| 3 Chapter V / Schrems II | P-06 (readership); P-04 (vendor-side) | C-08 SCCs Module 2 + EU residency; C-09 DPA breach-notification clause; C-10 vendor-risk annual review | Legal | `docs/vendor/anthropic-dpa-2026.md`; vendor-risk minutes |
| 4 Embedding-space re-id | P-01 | C-11 MIA audit; C-02 output filter; C-07 red-team | Priv Eng | `reports/mia-2026-09.md` (TPR@FPR=0.01 0.04) |
| 5 Small-cluster re-id (topic MV) | P-01 (less likely); P-06 (scrutiny) | C-12 k ≥ 50 cluster floor enforcement (B-01); C-13 small-cluster suppression | Priv Eng | k-measure log; CI gate `tests/k-anon.spec` |
| 6 Log store leak | P-03, P-04 | C-14 retention 180→14 days; C-15 access-logged; C-16 PII redaction at ingest | Sec Eng | `docs/retention-change-2026-08.md`; `audit/access-log-2026-10.jsonl` |
| 7 Purpose-limitation breach (opt-out) | P-06 (readership); P-05 (reporting) | C-17 opt-out enforcement join at F17 (B-02); C-18 purpose_tag CI gate | Priv Eng | `tests/purpose-tag.spec`; `services/analytics/opt-out-filter.py` |
| 8 Appropriation / purpose creep | P-05, P-06 | C-19 Art. 13/14 notice update; C-20 consultation panel annually | Priv Eng | notice v2026-05; `reports/panel-2026-05.md` |
| 9 Over-collection at intake | P-02 (indirect) | C-21 intake UI copy update; C-22 PII pre-scan tuning | Backend Lead | UI design change; pre-scan ruleset diff |
| 10 Notice gap on AI purpose | P-05, P-06 | C-19 notice update (shared) | Priv Eng | notice v2026-05 |
| 11 Subject unaware reply AI-drafted | P-05 | C-23 pre-reply disclosure on first contact; C-19 notice | Product + Legal | copy v2026-05 |
| 12 Vendor-side cross-request linking | P-04 | C-09 DPA §5.2 clarification (B-03) | Legal | DPA v2026 §5.2 |
| 13 Existence-of-record inference | P-04 (vendor), insider abuse | C-15 access-logged; retention C-14 | Sec Eng | `audit/access-log-2026-10.jsonl` |
| 14 Observational linking across sessions in logs | P-04, P-W2 | C-15 access scoping; C-24 aggregation layer at analytics | Sec Eng | role matrix; `services/analytics/agg_layer.py` |
| 15 Longitudinal label (future risk) | P-04 | C-25 invariant CI check: no `subject_id` in DS-4 (B-04) | Priv Eng | `tests/ds4-schema-invariant.spec` |
| 16 Opt-out backfill into MV | P-05 (reporting) | C-26 backfill job on opt-out toggle (B-02) | Priv Eng | `services/analytics/backfill_job.py` |
| 17 Attachment thumbnail retention | P-04 | C-27 thumbnail retention policy (B-05) | Backend Lead | pending |
| 18 Vendor incident | P-04; P-06 | C-10 vendor-risk review; C-09 breach-notification clause | Procurement | DPA v2026 |
| 19 Vector store cross-region misconfig | P-04 (less likely) | C-28 tenant-isolation monthly automated test; C-29 region-locked buckets; C-30 CMEK per tenant | SRE Lead | `tests/tenant-isolation-2026-10.md` |
| 20 Agent-action log tamper evidence | P-W2 | C-31 HMAC chain on DE-13; C-15 access-logged | SRE | `services/audit/hmac_chain.py` |
| 21 Workforce surveillance (coaching) | P-W1 (subject) | C-32 workforce LIA; C-33 Works Council engagement; C-34 aggregate-only signal + opt-in for named highlights | HR Ops + Priv Eng | `docs/lia-workforce-2026.md`; union agreement |
| 22 Internal consumers may miss purpose tag | P-06 (readership) | C-18 purpose_tag CI gate | Priv Eng | `tests/purpose-tag.spec` |
| 23 Vendor completion-retention clause | P-06 | C-09 DPA clarification (B-06) | Legal | DPA v2026 |
| 24 Severe-advice hallucination | P-05 (public-interest scrutiny) | C-35 severe-advice classifier; C-36 health-adjacent prompt gate + supervisor review; C-37 weekly sample audit | CX Ops + Priv Eng | `eval/severe-advice-2026-09.md` |

Discipline notes on the routing:

- **Every row has at least one named control with an owner.** No
  "privacy owns" without a person.
- **Every control has an evidence pointer.** The evidence is what
  P-06 reads; the controller's posture rests on it.
- **Multiple personas may route to the same control.** Row 2 is
  P-01's main attack; it also appears in P-05's capability (via
  reporting exposure); controls C-04 through C-07 serve both.
- **Controls that are "Planned" are flagged in `control-inventory.md`
  with a date.** B-ids from [[exercise-02]] recur.
- **Rows that cannot be fully controlled** (row 12, row 23 — vendor-
  side behaviour not under direct engineering control) route to
  contractual + observational controls, never to vacuum.

### 2.6 Control inventory

Each control is defined once in `control-inventory.md`; the
routing cites C-ids. A compressed inventory:

| C-id | Control | Kind | Status | Artefact |
|---|---|---|---|---|
| C-01 | Retrieval reranker per-subject-partition penalty | Engineering | Enforced | `services/retrieval/reranker.py` |
| C-02 | Output filter verbatim-match gate | Engineering | Enforced | `services/orchestrator/output_filter.py` |
| C-03 | Near-duplicate cross-subject monitor | Observability | Measured | Grafana + SLO |
| C-04 | System prompt v2.1 invariants | Engineering | Enforced | `docs/sys-prompt-v2.1.md`; CI gate |
| C-05 | Injection classifier (stage 1) | Engineering | Enforced | `services/orchestrator/injection_classifier.py` |
| C-06 | Completion anomaly detector (stage 2) | Engineering | Enforced (shipped v2.2) | `services/orchestrator/anomaly_detector.py` |
| C-07 | Red-team probe set | Evaluation | Measured | `eval/red-team-YYYY-QQ.md` |
| C-08 | SCCs Module 2 + EU residency | Legal/Infra | Enforced | DPA; region pin |
| C-09 | DPA breach-notification clause | Legal | Enforced | DPA §5 |
| C-10 | Vendor-risk annual review | Process | Enforced | vendor-risk minutes |
| C-11 | MIA audit | Evaluation | Measured | `reports/mia-YYYY-MM.md` |
| C-12 | k ≥ 50 cluster floor | Engineering | Planned (B-01) | `tests/k-anon.spec` |
| C-13 | Small-cluster suppression | Engineering | Enforced | `services/analytics/k_suppress.py` |
| C-14 | Log retention 14 days | Engineering | Enforced | `docs/retention-change-2026-08.md` |
| C-15 | Access-logged + role-scoped | Engineering | Enforced | IAM policy |
| C-16 | PII redaction at log ingest | Engineering | Enforced | `services/telemetry/redaction.py` |
| C-17 | Opt-out enforcement join | Engineering | Planned (B-02) | `services/analytics/opt-out-filter.py` |
| C-18 | Purpose_tag CI gate | Engineering | Enforced | `tests/purpose-tag.spec` |
| C-19 | Art. 13/14 notice update | Process | Enforced | notice v2026-05 |
| C-20 | Consultation panel annually | Process | Enforced | `reports/panel-2026-05.md` |
| C-21 | Intake UI copy update | UX | Enforced | UI design |
| C-22 | PII pre-scan tuning | Engineering | Enforced | pre-scan ruleset |
| C-23 | Pre-reply AI-use disclosure | UX | Enforced | copy v2026-05 |
| C-24 | Aggregation layer at analytics | Engineering | Enforced | `services/analytics/agg_layer.py` |
| C-25 | Invariant CI: no `subject_id` in DS-4 | Engineering | Planned (B-04) | `tests/ds4-schema-invariant.spec` |
| C-26 | Opt-out backfill job | Engineering | Planned (B-02) | `services/analytics/backfill_job.py` |
| C-27 | Attachment thumbnail retention policy | Policy | Planned (B-05) | — |
| C-28 | Tenant-isolation monthly automated test | Observability | Enforced | `tests/tenant-isolation-YYYY-MM.md` |
| C-29 | Region-locked buckets | Infra | Enforced | IaC |
| C-30 | CMEK per tenant | Infra | Enforced | KMS config |
| C-31 | HMAC chain on DE-13 | Engineering | Enforced | `services/audit/hmac_chain.py` |
| C-32 | Workforce LIA | Process | Enforced | `docs/lia-workforce-2026.md` |
| C-33 | Works Council engagement | Process | Enforced | union agreement |
| C-34 | Aggregate-only coaching signal | Engineering | Enforced | `services/coaching/aggregator.py` |
| C-35 | Severe-advice classifier | Engineering | Enforced | `services/orchestrator/severe_advice.py` |
| C-36 | Health-adjacent gate + supervisor review | Process | Enforced | queue config |
| C-37 | Weekly sample audit | Process | Enforced | audit log |

### 2.7 Gap register

Rows / personas / controls where a gap remains. The gap register
is where the planner looks for the next sprint.

```
Gap-01: Row 2, residual on P-01.a: injection ASR 0.07 as of
         2026-09. Mitigation: C-06 shipped 2026-11-15; next
         red-team 2027-01 to confirm ASR ≤ 0.05.

Gap-02: Row 5, C-12 is enforcement, not reporting. B-01 due
         2026-10-30. After that date, convert to Enforced.

Gap-03: Row 7, C-17 opt-out enforcement join — B-02 due
         2026-11-15. Compensating control: purpose_tag CI gate
         is Enforced; the join on opt-out is the specific
         missing piece.

Gap-04: Row 15, C-25 invariant — B-04 due 2026-10-22.
         Compensating control: manual schema review in weekly
         data-platform standup.

Gap-05: Row 17, C-27 — B-05 due 2026-10-30. Owner: Backend
         Lead. Compensating control: thumbnail store is behind
         the same IAM scope as the ticket store; access-logged.

Gap-06: EE-4 has no misuse persona in the current pass. If the
         MV grows a `subject_id` column, add P-04-adjacent
         persona "Sloppy Science Sammy" (internal analyst with
         curious queries).
```

Every open gap has a compensating control, a due date, and an
owner. A gap without a compensating control is an acceptance
request to the DPO.

### 2.8 Routing pitfalls

- **Control-less rows.** Row 23 (vendor completion retention) can
  look control-less to the engineer because the controller does
  not operate the vendor's retention. The fix is contractual
  (C-09) + observational (C-10); do not leave the row control-less.
- **Vacuum-personas.** "Nation-state" on a system without
  nation-state-level assets is a vacuum persona — it either
  justifies controls that cost the controller more than the risk,
  or it is quietly dropped at review and signals bad persona work.
  Calibrate personas to the measured threat landscape.
- **Routing to "privacy".** "Privacy" is not an owner. A named
  team or role is.
- **Workforce surveillance mis-routing.** Row 21 is a workforce-
  subject obligation (Art. 88), not an end-user-subject
  obligation. Route to the workforce-LIA + Works Council
  controls, not to an output-filter.
- **Regulator-as-attacker.** P-06 is an audience, not an
  attacker. Route to artefact + explanation, not to blocking
  controls.
- **Journalist-as-attacker.** P-05 is legitimate public-interest
  scrutiny. Route to the same controls as P-06; do not harden
  the product in a way that frustrates legitimate inquiry (e.g.,
  do not refuse Art. 15 access to a known journalist).

## 3. Implementation / artefact shape

```
personas/
├── personas.md                 # §2.2
├── workforce-personas-aside.md # §2.3
├── routing.md                  # §2.5
├── control-inventory.md        # §2.6
├── gap-register.md             # §2.7
├── README.md                   # how-to-read; refresh cadence
```

Refreshed on: the same cadence as [[exercise-02]]; major system
or threat-landscape change; a successful real-world attack
anywhere in the industry that matches a persona.

## 4. Validation steps

1. **Every persona has identity + DFD attachment + motive +
   capability + repertoire + non-goals.** Missing any invalidates
   the persona.
2. **Every external entity in the DFD has at least one persona
   attached** (or an explicit "no persona — see gap register"
   row). EE-4 in the worked example is called out.
3. **Every live threat row routes to at least one named control
   with an owner.** No orphan rows.
4. **Each control has a kind tag** (Engineering / Observability /
   Legal / Process / UX / Policy / Evaluation / Infra) **and a
   status tag** (Enforced / Measured / Planned).
5. **Every "Planned" control has a B-id with a due date.** No
   open-ended planning.
6. **Gap register is non-empty** on a real system. Zero gaps is
   a sign of a routing that is eliding reality.
7. **Workforce personas are present and tagged as workforce**;
   workforce-related controls cite Art. 88 / WP29 2/2017.
8. **Regulator and journalist personas are explicitly labelled
   as audiences, not attackers.** A system hardened to repel a
   journalist is a different kind of broken.
9. **Personas calibrated to the threat landscape** — no nation-
   state against a modest-revenue support system unless genuinely
   applicable.
10. **Evidence pointers exist** on every Enforced / Measured
    control.

## 5. Rubric

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| ≥ 5 misuse personas on DFD external entities with full template fields (identity, attach, motive, capability, repertoire, non-goals) | 2 | Template complete |
| Workforce personas (subject + abuse case) present and distinguished from end-user personas | 1 | — |
| Persona-to-EE attachment table present; blanks (EEs with no persona) explicitly noted | 1 | — |
| Every live threat row routes to ≥ 1 control with named owner and evidence pointer | 2 | Routing is the centre |
| Controls catalogued with kind + status tags; Planned items carry B-ids + due dates | 2 | — |
| Gap register exists with compensating controls + due dates + owners | 1 | — |
| Regulator / journalist audiences present and routed to artefact-and-explanation, not to blocking controls | 1 | — |

Automatic failures:

- Personas without DFD attachment.
- Persona list that includes nation-state or SIGINT against a
  system that does not warrant it.
- Routing entries with "privacy" as owner.
- Every row carries the same persona (under-personafication).
- Workforce surveillance row routed to an engineering-only
  control without the workforce-LIA + Works Council process.
- Gap register absent.
- Controls listed without a status tag.

## 6. Common mistakes

- **One persona for all attacks.** "The attacker" is a design
  anti-pattern. Different personas push different controls into
  the spotlight; a single "attacker" lets the controller pick
  the most convenient controls and leave the rest.
- **Including personas you cannot plausibly face.** The persona
  list is a budget; over-populating it dilutes the response.
- **Omitting the workforce persona.** Workforce privacy is a
  distinct obligation surface; omitting it under-routes rows 21,
  20 and the agent-coaching purpose.
- **Treating regulator and journalist as attackers.** Both are
  audiences whose scrutiny the controller must survive. Route to
  explanation + evidence; do not harden against legitimate
  scrutiny.
- **Routing to vacuum.** A row that routes to no control but
  "we trust the vendor" is a residual acceptance, not a control.
  Document it as such.
- **"Enforced" claims without evidence pointer.** A control not
  tied to a CI gate, a runtime invariant, or a scheduled job is
  not Enforced. Downgrade honestly.
- **No gap register.** Reality has gaps. A routing without a
  gap register is either covering them up or has stopped at the
  happy path.
- **Personas never refreshed.** Threat landscape changes;
  personas refresh. The P-01 repertoire in 2027 looks different
  from 2026.

## 7. References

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
- NIST — *SP 800-53 Rev. 5*.
  <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>.
- OWASP — *Machine Learning Security Top 10*.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- OWASP — *Top 10 for LLM Applications*.
  <https://owasp.org/www-project-top-10-for-large-language-model-applications/>.
- MITRE — *ATLAS*.
  <https://atlas.mitre.org/>.
- Article 29 Working Party — *Opinion 2/2017 on data processing at
  work* (WP249). <https://ec.europa.eu/newsroom/article29/items/610169>.
- Alexander, I. — "Misuse Cases: Use Cases with Hostile Intent"
  (IEEE Software, 2003) — foundational technique citation.
