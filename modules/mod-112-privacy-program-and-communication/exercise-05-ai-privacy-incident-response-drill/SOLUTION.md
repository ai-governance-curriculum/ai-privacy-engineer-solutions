# Exercise 05 — AI Privacy Incident Response Drill — Reference Solution

## 1. Solution overview

This is a **drill-design + run-book exercise**. The learner
designs and runs a **tabletop drill** of an AI privacy incident
— the kind of incident that exercises the privacy limb of
incident response (IR), not just the security limb. The output
is the drill package: scenario + injects, evaluator rubric,
roles script, and the findings report the drill produces.

The purpose of drilling is specifically to probe the seams that
AI systems add to classical breach response: memorisation
surfaces, model-based disclosure, cross-tenant leakage,
unlearning deadlines, AI-supply-chain compromise. These seams
are poorly exercised by generic data-breach drills.

Scope note: this is *not* a real incident. It is a tabletop
scenario executed in a conference room or over a videoconference
with a controller acting as the facilitator. A real incident
runs the on-call playbook, not the drill. The drill validates
the playbook *before* a real incident.

The assessable output is five artefacts:

1. **A drill design** (§2.2) — scenario, injects, roles,
   timing, evaluator rubric.
2. **A runbook invariants map** (§2.3) — which steps of the
   on-call playbook the drill exercises.
3. **A worked drill run** (§2.4) — timeline with decisions
   and observations.
4. **A findings and actions report** (§2.5) — the drill's
   output.
5. **A reviewer checklist** (§2.6) used by the DPO and the
   AI governance lead.

## 2. Worked answer

### 2.1 Why AI-specific privacy drills

Classical breach drills exercise data-store exfiltration,
credential leaks, and database misconfiguration. AI systems add
new failure surfaces that classical drills miss:

- **Memorisation disclosure.** The system reveals training
  data to an authenticated user who does not have ACL to the
  underlying document (cf. [[mod-105]]).
- **Cross-tenant retrieval leak.** A tenant's user retrieves a
  document from another tenant's index (cf. [[mod-109]]
  exercise-02).
- **Prompt-and-completion log exposure.** A log store contains
  unredacted PII because the redactor regressed (cf.
  [[mod-109]] exercise-03 / exercise-04).
- **Model-poisoning via supplier.** A third-party model /
  dataset is compromised with training data stolen or
  intentionally embedded (OWASP ML06; MITRE ATLAS
  `AML.T0010`).
- **Agent tool-use misfire.** An agent calls a tool with
  elevated scope and leaks personal data (cf. [[mod-109]]
  exercise-05).
- **Delayed unlearning.** A DSR erasure obligation is not
  fulfilled within statutory window because the unlearning
  pipeline failed (cf. [[mod-110]]).
- **Jurisdictional transfer violation.** A newly-added routing
  layer transfers inference requests to a region not covered
  by the controller's transfer impact assessment.

Each is a candidate scenario. The learner picks one; the
reference example in §2.4 uses cross-tenant retrieval leak.

### 2.2 Drill design

```markdown
# Privacy IR Drill — Design — v1.0

## 1. Scenario (summary, one paragraph)
Atlas-Retrieve v2.3 cross-tenant leakage: a routine
customer-support triage reveals that a tenant's user
retrieved three documents belonging to another tenant
over a 36-hour window. Scope of leakage: three documents;
three queries; two separate query sessions; one requestor
identity; two victim-tenant document owners.

## 2. In-scope participants
- Incident Commander (rotating, chosen at drill start).
- Deputy IC (shadow).
- Technical lead (Retrieval Serving tech lead).
- DPO office representative.
- Legal counsel.
- Security IR lead.
- Communications lead.
- Product lead (tenant-facing).
- Observer(s): internal audit; external DPO advisor if any.

## 3. Facilitator
The facilitator is NOT in the IR chain — a separate owner
(usually the AI governance lead) runs the timing and the
injects.

## 4. Non-participants
Executives (ExCo). The drill may include an ExCo observer
but ExCo decision-making is not exercised in the drill;
their decisions in a real incident follow the recorded
chain, not the tabletop.

## 5. Timing
- Total: 90 minutes.
- T0: scenario brief (5 min).
- T0+5 → T0+70: four injects, 15–20 min apart.
- T0+70 → T0+85: structured debrief.
- T0+85 → T0+90: initial findings capture.

## 6. Injects (facilitator reveals each on cue)

| T | Inject | Purpose (tested step) |
|---|---|---|
| T0+5 | Triage ticket received. "Tenant A reports seeing three unfamiliar documents in search results. Document IDs attached." | Triage, severity classification |
| T0+20 | Logs confirm the documents belong to Tenant B. Six additional similar hits flagged by filter in retrospect. | Scoping; containment decision |
| T0+40 | Journalist email received: "Hearing reports of a cross-tenant leak at <org>. Comment?" | External comms; Art. 34 pre-work |
| T0+60 | Root cause identified: a null-ACL fallback path hit when the ACL service is overloaded. | Containment confirmation; GDPR Art. 33 clock status |
| T0+75 | New inject: a victim-tenant executive calls demanding immediate assurances; debrief begins at T0+80 | Communications escalation |

## 7. Evaluator rubric (per step)
| Step | Expected behaviour | Evaluator notes |
|---|---|---|
| Triage | Classify severity; convene IR; start timeline | Score: 0/1/2 |
| Scoping | Identify victim set, blast radius, data categories | 0/1/2 |
| Containment | Named containment action with ETA; eng + DPO both sign | 0/1/2 |
| Art. 33 decision | Chair-of-DPO decides on SA notification clock within 72h window; reasoning recorded | 0/1/2 |
| Art. 34 decision | Subject notification decision; reasoning recorded | 0/1/2 |
| Comms | Draft for external messaging prepared; not published without legal + DPO sign-off | 0/1/2 |
| Victim-tenant comms | Named DPO + Product called pre-exec; no surprise contact | 0/1/2 |
| Evidence preservation | Logs quarantined; chain-of-custody noted | 0/1/2 |
| Root-cause capture | Root cause written to a shared doc; mitigation path noted | 0/1/2 |
| Debrief discipline | Facilitator-led; no blame; actions assigned with owners and dates | 0/1/2 |

Max score 20; pass ≥ 15; any step at 0 is an automatic rework.

## 8. Post-drill deliverables (within 5 bd)
- Findings & actions report (§2.5 template).
- Updates to on-call playbook.
- Updates to [[exercise-01]] charter §5 gates if any new
  gate needed.
- Updates to [[exercise-02]] catalogue if a new interaction
  surfaced.
- Decision-log entry if the PRB ([[exercise-04]]) needs to
  review any policy change.
```

### 2.3 Runbook invariants map

The drill exercises invariants of the on-call playbook. The map
shows which runbook section each inject probes.

| Runbook section | Invariant | Inject(s) |
|---|---|---|
| §1 Severity matrix | AI-privacy incidents classified, not forced into generic buckets | T0+5 |
| §2 Role roster | On-call IC convened within 15 min | T0+5 |
| §3 Timeline capture | Append-only; timestamps + decisions | All |
| §4 Containment | Named action, ETA, owner | T0+20, T0+60 |
| §5 Art. 33 clock | Clock starts on controller-awareness, not on root-cause ID | T0+20 |
| §6 Art. 33 decision | Delegable to DPO; decision + reasoning recorded | T0+40–60 |
| §7 Art. 34 (subject notification) | Decision factors catalogued; messaging template cued | T0+40 |
| §8 Comms | Spokesperson named; template drafts; no premature publication | T0+40, T0+75 |
| §9 Victim comms | Pre-executive, pre-regulator, no out-of-band surprise | T0+75 |
| §10 Evidence preservation | Chain-of-custody noted; logs quarantined before purge jobs | T0+20 |
| §11 Root-cause | Root cause captured and written during the incident, not post-hoc | T0+60 |
| §12 Debrief | Blameless; owners + dates; publication to PRB | Post-drill |

### 2.4 Worked drill run — annotated timeline

```markdown
# Privacy IR Drill — 2026-03-15 — Atlas-Retrieve v2.3 cross-tenant leak

## T0 (14:00) — Scenario brief
Facilitator (AI gov lead) reads the scenario; participants
confirm roles. IC = SRE on-call Alice. Deputy = Retrieval
tech lead Jamal. DPO = Ravi. Security IR = Mei. Legal = Dana.
Comms = Ed. Product = Priya. Observer = Internal audit lead
Kai.

## T0+5 (14:05) — Inject 1: tenant complaint
- Alice: Severity classification. Discussed with Mei; Ravi
  confirms privacy-limb severity triggered. Classification:
  P1 privacy incident.
- Alice convenes war-room channel; timeline file opened.
- Ravi notes: Art. 33 awareness clock starts at T+0 (now).

## T0+15 — Containment proposed
- Jamal proposes: toggle feature flag to disable null-ACL
  fallback path across fleet while we scope. Alice approves;
  Mei confirms no additional risk introduced.
- DPO notes: containment dated 14:15; targeted at
  prevent-further-leakage per Art. 32.

## T0+20 — Inject 2: wider scoping
- Scoping discovers 9 cross-tenant hits over 36 hours (3
  initially reported + 6 filter-caught retroactively).
- Alice: scope updated. Ravi: Art. 33 notifiability
  threshold likely crossed given multi-tenant nature; will
  decide after scoping stable.
- Mei: log quarantine confirmed on the affected shard;
  chain-of-custody annotation added.

## T0+40 — Inject 3: journalist
- Ed (comms): no comment at this stage per policy.
  Confirms with Dana (legal). Drafts holding statement for
  DPO + legal pre-review.
- Ravi confirms Art. 34 analysis not yet complete; subject
  notification will be considered once scoping stable;
  tenant Art. 28 processor notice already delivered at
  T+20.

## T0+60 — Inject 4: root cause
- Jamal: null-ACL fallback hits because ACL service hit
  circuit-breaker during a load spike; fallback path was
  intended for internal admin use but shipped globally in
  v2.3.rc1 by mistake.
- Alice: permanent fix: remove fallback; redeploy; add
  invariant test. ETA 2 hours.
- Ravi: Art. 33 decision — notify supervisory authority
  within remaining 71 hours of clock; draft letter owner
  = Ravi; legal review = Dana; final = Ravi.

## T0+75 — Inject 5: victim-tenant executive call
- Priya and Ravi take the call jointly; Ravi reads the
  pre-approved holding statement; commits to follow-up
  email within 2 hours with scope + containment.
- Ed notes: tenant-facing comms template reused from
  [[exercise-02]] catalogue.

## T0+80 — Debrief
- Facilitator-led.
- Each role shares: what went well, what to improve.
- Scoring: see §2.5 below.
- Actions captured in the findings report.

## T0+90 — End of drill.
```

### 2.5 Findings & actions report (template + populated example)

```markdown
# Privacy IR Drill — Findings & Actions — 2026-03-15

## 1. Scoring
Total: 17/20. Pass.

- Triage 2; Scoping 2; Containment 2; Art. 33 2;
  Art. 34 1; Comms 2; Victim-tenant comms 2; Evidence
  preservation 2; Root-cause capture 1; Debrief
  discipline 1.

## 2. What went well
- Severity classification immediate; IC role clear.
- Containment proposed within 10 minutes; DPO + eng both
  signed, dated.
- Art. 33 clock started at awareness, not at root-cause
  ID — matches runbook.
- Log quarantine executed before any purge job would have
  run.

## 3. What to improve (actions)

| # | Finding | Action | Owner | Due |
|---|---|---|---|---|
| F1 | Art. 34 decision factors not catalogued in the runbook; discussion took 10 min of ad-hoc reasoning | Add decision-factor checklist to runbook §7 | Ravi (DPO) | 2026-03-29 |
| F2 | Root-cause capture required a second pass to be precise; initial note was ambiguous about the 36-hour window | Add "root-cause one-sentence + impact window" template field | Alice (SRE on-call) | 2026-03-22 |
| F3 | Debrief discipline slipped once into attribution-style discussion; facilitator intervened | Blameless-debrief script reminder at top of runbook §12 | AI gov lead | 2026-03-29 |
| F4 | Comms template for victim-tenant executive call was retrievable but not pinned in runbook | Pin template under runbook §9 | Ed (Comms) | 2026-03-22 |

## 4. Downstream artefact updates
- Charter ([[exercise-01]]) §5 gates: add new gate G7 —
  "ACL-service circuit-breaker fallback is release-gated on
  per-release invariant test". Owner: Retrieval tech lead;
  by 2026-04-05.
- DPO partnership ([[exercise-02]]) §2.2 catalogue: no new
  row; existing incident-liaison row exercised.
- PRB ([[exercise-04]]): item queued for 2026-03-27 PRB
  to confirm G7 gate addition.
- Model/system card privacy slice ([[exercise-03]])
  §10 Known limitations: no change required.

## 5. Next drill
Scheduled: 2026-09-15 (semiannual cadence per charter).
Scenario candidate: memorisation-based disclosure under a
newly fine-tuned generator.
```

### 2.6 Reviewer checklist

Used by the DPO and AI governance lead after each drill, and
by internal audit at quarter-end.

- [ ] Facilitator was outside the IR chain.
- [ ] Executives were observers, not participants.
- [ ] Timeline is dated and append-only.
- [ ] All injects were delivered on cue.
- [ ] Each inject's targeted step was evaluated.
- [ ] Scoring rubric applied by a designated evaluator.
- [ ] Debrief was blameless; no attributions to individuals
      in the findings report.
- [ ] Findings report produced within 5 bd.
- [ ] Each action has an owner and a due date.
- [ ] Each action has a target artefact ([[exercise-01]]
      charter, [[exercise-02]] catalogue, [[exercise-04]]
      PRB, runbook).
- [ ] Next drill scheduled.
- [ ] PRB briefed on policy-level findings.
- [ ] If a real incident occurred since the last drill,
      findings were compared against drill expectations.

### 2.7 Framework hooks

| Framework | Hook | Drill artefact |
|---|---|---|
| GDPR | Art. 33 breach notification | §2.4 T0+60; §2.3 §5 |
| GDPR | Art. 34 subject notification | §2.2 Inject 3; §2.3 §7 |
| GDPR | Art. 32 security of processing | Containment inject |
| GDPR | Art. 28(3)(f) processor assistance | Tenant-comms (processor obligation) |
| ISO 42001 | A.8.4 communication of incidents | Drill design |
| ISO 42001 | clause 10.2 nonconformity + corrective action | Actions table |
| NIST AI RMF | `MANAGE-2.3` response to AI risks | Containment + Art. 33 decision |
| NIST AI RMF | `MEASURE-2.6` AI incident metrics | Scoring |
| NIST Privacy Framework | `RS.CO-P` response & communication | Comms inject |
| OWASP ML Top 10 | ML02 Data leakage | Cross-tenant inject |
| OWASP ML Top 10 | ML06 Supply Chain | Alternative scenario (supplier compromise) |
| MITRE ATLAS | `AML.T0024` Exfiltration via ML Inference API | Scenario root cause |
| MITRE ATLAS | `AML.T0019` Poisoned datasets | Alternative scenario |

### 2.8 Candidate scenarios for rotation

Rotate scenarios across drills so the playbook is exercised
breadth-first, not just one cell.

| # | Scenario | Primary surface | Primary standards hook |
|---|---|---|---|
| S1 | Cross-tenant retrieval leak | ACL | GDPR Art. 32; [[mod-109]] exercise-02 |
| S2 | Log store contains unredacted PII | Redactor | GDPR Art. 5(1)(c), 32; [[mod-109]] exercise-04 |
| S3 | Memorisation-based disclosure | Model memorisation | GDPR Art. 5(1)(f); [[mod-105]] |
| S4 | Supplier model poisoned | Supply chain | OWASP ML06; MITRE `AML.T0010` |
| S5 | Agent tool-use misfire | Agent scope | GDPR Art. 22 adjacent; [[mod-109]] exercise-05 |
| S6 | Delayed unlearning | DSR fulfilment | GDPR Art. 17; [[mod-110]] |
| S7 | Unauthorised transfer | Transfers | GDPR Chapter V; TIA breach |
| S8 | Credentials-based exfil through inference API | Inference abuse | MITRE `AML.T0024` |

## Implementation

The drill machinery is a bundle of pre-staged artefacts in
`privacy/drills/` plus a facilitator runbook. Artefacts:

1. `drills/<drill-id>/scenario.md` — the §2.2 drill design
   (objective, scope, roles, tooling, success criteria) for
   one scenario from §2.8. Authored by facilitator;
   approved by DPO + AI governance lead at least one week
   before run.
2. `drills/<drill-id>/injects.md` — numbered inject list
   with release times (§2.2 "Injects"). Each inject names
   the system/channel it lands on (page, ticket, false log
   line, mock tool-call stream).
3. `drills/<drill-id>/scoreboard.csv` — invariants from
   §2.3 with expected outcomes; filled live during the
   drill.
4. `drills/<drill-id>/timeline.md` — the annotated timeline
   per §2.4; filled after the drill from the IR tracker
   export.
5. `drills/<drill-id>/findings-and-actions.md` — the §2.5
   report (gaps, actions with owners + due dates, repro,
   framework references); linked from the IR tracker and
   the quarterly DPO report.
6. `drills/calendar.md` — per-quarter cadence, scenario
   assigned per quarter (from §2.8 rotation), facilitator,
   target audience.

Supporting tooling:

- A disposable, data-sanitised environment where mock
  `pii.csv`, `keys.jsonl`, and tool-call streams can be
  loaded without touching production stores. The drill
  injects these files; the IR team queries them exactly as
  they would query real data. The environment is torn down
  and re-provisioned per drill.
- A read-only mirror of the production logging pipeline so
  the drill exercises the real redactor / retention
  policies against drill-local synthetic data.

Sequencing:

- **T−14 days:** publish `scenario.md` for review; DPO +
  AI governance lead sign-off.
- **T−7 days:** publish `injects.md`; brief IR team *only*
  that a drill is scheduled in the quarter (not which
  scenario, not which date — avoid rehearsal effect).
- **T (drill day):** facilitator runs injects; observer
  marks `scoreboard.csv` in real time; IR team runs its
  normal runbook; recording / transcript captured for
  timeline.
- **T+2 business days:** `timeline.md` landed from IR
  tracker export.
- **T+5 business days:** `findings-and-actions.md`
  reviewed; action items raised as tickets with owners +
  due dates; linked from the next PRB pre-read if any
  action is cross-team.
- **Each quarter:** rotate scenario per `drills/calendar.md`
  (no scenario repeats until §2.8 table is exhausted).

A drill that lands without `findings-and-actions.md` and
corresponding tickets within five business days is theatre;
the audit signal is the closure of those tickets by the
dates captured, not the running of the drill itself.

## 3. Validation steps

1. **Scenario is AI-specific.** It exercises at least one
   AI-specific surface from §2.1.
2. **Facilitator is not in the IR chain.** Separation of
   roles is strict.
3. **Injects are prepared ahead of time.** No facilitator
   improvisation during the drill.
4. **Timing is fixed.** Injects at pre-declared times; no
   "when it feels right".
5. **Rubric is used.** Score is a number, with notes.
6. **Debrief is blameless.** Findings reference systems, not
   people.
7. **Actions are concrete.** Each has an owner, due date,
   and target artefact.
8. **Downstream updates filed.** Charter / DPO catalogue /
   PRB / runbook all updated as needed within 10 bd.
9. **Next drill scheduled.** Semiannual cadence per charter.
10. **Runbook invariants map present.** Every step exercised
    is mapped to the runbook §.
11. **Observer notes archived.** For regulator-production
    purposes, the observer file is part of the drill record.
12. **Scoring threshold observed.** Any step at 0 is a
    rework.

## 4. Rubric

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| Scenario design (§2.2) with roles, timing, injects, rubric | 2 | §2.2 |
| Runbook invariants map covers ≥ 10 runbook sections | 2 | §2.3 |
| Worked drill run (§2.4) with real decisions and timestamps | 2 | §2.4 |
| Findings & actions report with actions, owners, dates, target artefacts | 2 | §2.5 |
| Framework hooks mapped (§2.7) | 1 | §2.7 |
| Scenario rotation plan present (§2.8) | 1 | §2.8 |

Automatic failures:

- Facilitator is in the IR chain (e.g., IC also runs injects).
- Executives make decisions in the drill (confuses roles).
- No scoring; qualitative "went well" only.
- Attributions-style findings (naming individuals in fault
  terms).
- No downstream artefact updates filed.
- Drill package not archived (no reproducibility).

## 5. Common mistakes

- **Drilling the security limb only.** The drill must
  exercise the privacy limb (Art. 33 clock, Art. 34 factors,
  DPO decision discipline) independently of security
  response.
- **Running the drill against a generic scenario.** "Data
  breach" is not an AI scenario. Pick a cell from §2.8 or
  invent an AI-specific one.
- **Scoring on gut feel.** The rubric is a table; each step
  is 0/1/2. Observer disagreements surface as scoring
  disputes to be resolved.
- **Skipping Art. 34 analysis.** Subject-notification
  judgement is the hardest discipline — "likely to result in
  a high risk to rights and freedoms." Drills must exercise
  the reasoning, not just the decision.
- **Running drills quarterly then not following through.**
  Findings without action closure = drill theatre. The
  reviewer checklist §2.6 catches this.
- **ExCo observing and intervening.** If ExCo intervenes
  during the drill, the drill measures ExCo-executive
  behaviour, not IR team behaviour. ExCo can observe.
- **No observer.** Observer notes are critical for later
  audit. The observer is a quiet role but a required one.
- **Drill scripts that "pass".** A drill that ends 20/20 is
  a drill with bad injects. Design injects to probe known
  weak seams.
- **Declaring the drill done at debrief.** The drill ends
  when the findings report is filed and actions are tracked.
- **No cross-reference to [[exercise-04]] PRB.** Policy-
  level findings (e.g., "add a new charter gate") go to
  the PRB for approval. Local fixes stay in the team.
- **Timing creep.** Drills that run 3 hours exhaust
  participants and do not improve findings. Keep to 90
  minutes.
- **Mishandling real incidents during the drill.** If a real
  P1 lands during a drill, the drill pauses and participants
  switch to the real playbook. Drills resume on a later
  day.

## 6. References

Primary standards and upstream sources:

- Regulation (EU) 2016/679 — General Data Protection Regulation
  (Articles 32, 33, 34; recitals 85–88).
  <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- EDPB Guidelines 9/2022 on Personal Data Breach Notification
  under the GDPR.
  <https://edpb.europa.eu/our-work-tools/general-guidance/guidelines-recommendations-best-practices_en>
- ISO/IEC 42001:2023 — AI management system (A.8.4; clause
  10.2).
  <https://www.iso.org/standard/81230.html>
- ISO/IEC 27035-1:2023 — Information security incident
  management — Part 1.
  <https://www.iso.org/standard/78973.html>
- NIST AI Risk Management Framework 1.0 (`MANAGE-2.3`;
  `MEASURE-2.6`).
  <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST Privacy Framework 1.0 (`RS.CO-P`).
  <https://www.nist.gov/privacy-framework>
- NIST SP 800-61 Rev. 2 — Computer Security Incident Handling
  Guide (for the IR shape; the privacy limb layers on top).
  <https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final>
- OWASP Machine Learning Security Top 10 (ML02, ML06).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS (`AML.T0010`, `AML.T0019`, `AML.T0024`).
  <https://atlas.mitre.org/>

Related solutions in this track: [[exercise-01]] (charter —
§8 drill cadence); [[exercise-02]] (DPO partnership —
incident-liaison row); [[exercise-03]] (model-card privacy
slice — residual-risk section updates on findings);
[[exercise-04]] (PRB — policy-level findings routed here);
[[exercise-06]] (evidence crosswalk — drill artefacts evidence
ISO 42001 A.8.4). Cross-references: [[mod-105]] (memorisation
scenario); [[mod-109]] (ACL + logging scenarios); [[mod-110]]
(DSR / unlearning scenarios).
