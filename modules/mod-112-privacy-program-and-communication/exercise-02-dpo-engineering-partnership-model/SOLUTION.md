# Exercise 02 — DPO ↔ Engineering Partnership Model — Reference Solution

## 1. Solution overview

This is a **design + operating-model exercise**. The learner
defines the **partnership model** between the Data Protection
Officer (or equivalent privacy office) and the AI engineering
org. The partnership model is the contract that says, for every
recurring interaction between the DPO and engineering:

- what the DPO asks for,
- what engineering delivers,
- in what shape, through which channel, and on what SLA,
- who owns the decision when the two disagree, and
- how friction is surfaced (not suppressed) at the quarterly
  governance review.

Scope note: this is *not* a job description for the DPO (GDPR
Art. 37–39 defines that). It is the engineering-facing side of
the interface — the thing a new engineering hire reads to
understand "when I touch personal data, what does the DPO want
from me and what can I expect in return." The DPO's internal
process is out of scope.

The assessable output is five artefacts:

1. **An interaction catalogue** (§2.2) — every recurring DPO
   ↔ engineering interaction with trigger, inputs, outputs,
   SLA, and escalation path.
2. **A RACI** (§2.3) over the privacy artefacts the engineering
   org produces or consumes.
3. **A decision-rights table** (§2.4) covering the cases where
   DPO and engineering can hold different views, with the tie-
   breaker rule for each.
4. **A joint-metric scorecard** (§2.5) so the partnership is
   observable, not just declared.
5. **A reviewer checklist** (§2.6) used quarterly to confirm
   the partnership is still operating as designed.

## 2. Worked answer

### 2.1 The failure modes the partnership model forecloses

Four recurring failures at the DPO ↔ engineering seam:

- **Discovery via outage.** DPO learns of a new AI system when
  a regulator inquiry arrives, not at design time. The
  partnership makes early-engagement the default by catalogued
  trigger (§2.2 row "new-system intake").
- **Evidence sprint.** DPO asks for Art. 30 records mid-
  investigation; engineering spends two weeks reconstructing
  from logs. The partnership makes Art. 30 records a standing
  artefact maintained to a cadence (§2.2 row "ROPA refresh").
- **Veto-by-silence.** DPO raises a concern; engineering ships
  anyway; the concern is forgotten; a post-launch issue
  surfaces. The partnership makes DPO objection either (a)
  block, (b) accept-with-residual-risk + dated review, or (c)
  escalate — never silent (§2.4).
- **Metric-free partnership.** No one knows whether the
  partnership is working. The joint scorecard (§2.5) makes it
  observable.

### 2.2 Interaction catalogue

One row per recurring interaction. Ad-hoc interactions are
captured but not catalogued; the catalogue is the observable
backbone.

| Trigger | Interaction | Inputs (engineering) | Outputs (DPO) | SLA | Escalation |
|---|---|---|---|---|---|
| New AI-processing system entering design | New-system intake | 1-page intake form; architecture sketch; purposes | Lawful-basis preliminary opinion; DPIA threshold decision | 5 bd | Director of Eng + General Counsel |
| Material change to system in scope | Change notification | Change ticket + diff + risk summary | DPIA re-assessment decision (full / delta / none) | 3 bd | Same |
| Quarterly | ROPA refresh | Current `records-of-processing.csv` row per system | Confirmation or diff with required updates | 10 bd | — |
| Quarterly | Team-charter evidence sync | §4 artefacts of [[exercise-01]] charter | Attestation of review | 10 bd | — |
| On DSR receipt | DSR fulfilment | Technical fulfilment log; identity-match evidence; redaction evidence | Adjudication; response letter | Statutory (usu. 30d) | Legal |
| On incident ≥ P2 with privacy limb | Incident liaison | SRE timeline; blast radius; containment evidence | Art. 33 notification decision; letter authorship | Statutory (72h to SA) | CISO + GC |
| On new vendor / processor | Processor intake | Vendor security questionnaire; data flow; DPA draft | DPA sign-off; Art. 28 confirmation; TIA if transfers | 10 bd | Procurement |
| On new high-risk feature | DPIA authoring | DFD; threat model; residual-risk statement | DPIA sign-off or regulator prior-consultation decision | 15 bd for sign-off; Art. 36 clock for consultation | Same |
| Annually | Charter + partnership review | All §2.5 metrics; non-conformity log | Updated partnership + new signatures | 20 bd | ExCo |
| Semiannually | Incident drill ([[exercise-05]]) | Drill scenario; team roster | Observer notes; findings log | 10 bd post-drill | — |
| Ad hoc | Advice request | Question with context | Written opinion or "re-ask after X" | 3 bd for ack; 10 bd for opinion | — |

Each row has one default channel. The default is written: email
distribution list, ticketing project, or a document under
version control. Verbal advice is not an interaction; if it
matters, it is written up.

### 2.3 RACI over privacy artefacts

R = responsible; A = accountable; C = consulted; I = informed.
Rows are the artefacts the organisation maintains; columns are
roles. Only one A per row.

| Artefact | Eng tech lead | Eng director | DPO | Legal | AI governance lead | Security IR |
|---|---|---|---|---|---|---|
| Team charter ([[exercise-01]]) | R | C | C | I | I | I |
| Per-system ROPA row (Art. 30) | R | I | A | C | I | I |
| DPIA ([[mod-111]] exercise-01) | R | I | A | C | C | I |
| Legal-basis assessment | C | I | A | R | I | I |
| Legitimate-interests assessment (where used) | C | I | A | R | I | I |
| Transfer impact assessment | C | I | A | R | I | I |
| Processor DPA | I | I | A | R | I | I |
| Model/system card privacy slice ([[exercise-03]]) | R | C | C | I | A | I |
| Privacy review board decision log ([[exercise-04]]) | C | C | R | C | A | I |
| Incident response plan — privacy limb | C | C | A | C | I | R |
| Art. 33 breach notification letter | C | C | R | A | I | C |
| Subject privacy notice (external-facing) | C | I | A | R | I | I |
| DSR adjudication decision | C | I | A | R | I | I |
| DSR technical fulfilment ([[mod-110]]) | R | I | A | I | I | I |
| AIMS SoA row (ISO/IEC 42001) | C | I | C | I | A, R | I |
| ISO 27701 PIMS evidence | C | I | A | I | C | R |
| Regulator-facing bundle ([[mod-111]] exercise-06) | C | C | A, R | C | C | C |

The RACI is binding on both sides: engineering does not sign
DPAs, and the DPO does not merge pull requests. The partnership
survives role churn because rows name roles.

### 2.4 Decision-rights table

The partnership works only if disagreements resolve, not
simmer. For each recurring disagreement, the tie-breaker is
named in advance.

| Disagreement | Tie-breaker | Fallback |
|---|---|---|
| DPO says a DPIA is required; engineering says it is not | DPO decides; GDPR Art. 35 threshold is their call | Escalate to GC if engineering believes DPO is misapplying threshold |
| Engineering proposes lawful basis X; DPO proposes basis Y | DPO decides; GDPR Art. 6 determination sits with controller via DPO | Escalate to GC |
| DPO requests a technical control engineering says is infeasible in sprint window | Director of Engineering decides, with residual-risk accepted by DPO and dated for re-assessment | Escalate to ExCo if residual risk would exceed risk-appetite |
| DPO requests evidence engineering cannot produce without architecture change | Tech lead proposes alternatives; DPO confirms acceptability; architectural change goes into roadmap with a dated commitment | Escalate to Director of Engineering |
| Engineering wants to ship before DPIA sign-off | Blocked; DPO decides | Escalate to ExCo; regulator prior-consultation if required |
| DPO wants to pause processing; engineering says business-critical | DPO decides on privacy grounds; business-impact decision is ExCo's, DPO's privacy decision stands until ExCo documents an accepted-risk override | DPO records override in advice register; Art. 38(3) protection stands |
| Engineering vendor choice vs. DPO processor-risk view | DPO decides for Art. 28 purposes; procurement enforces | Escalate to GC + Procurement |
| Incident severity classification (does Art. 33 clock start?) | DPO decides; Art. 33 is controller obligation | Legal consulted on timing |
| Model release gate (card not current, SoA row stale) | Eng tech lead can hold release; DPO can request hold | Director of Engineering if both agree to release-with-risk; must be dated |
| Charter scope boundary (which team owns an artefact) | AI governance lead decides; charter updated | ExCo if cross-charter dispute |

Two design properties of this table:

- **The DPO has decision rights on privacy, not on
  engineering.** The DPO decides *that* a control is required;
  engineering decides *how* to implement it, subject to the
  outcome.
- **Accepted residual risk is dated.** Every override carries
  a next-review date so accepted risk does not become invisible
  risk.

### 2.5 Joint scorecard

The partnership is instrumented. Metrics are reported jointly
at the quarterly governance review.

| Metric | Definition | Source | Target (initial) |
|---|---|---|---|
| J1. Intake latency | Days from "new system idea" (JIRA label) to DPO intake completion | Ticket system | ≤ 5 bd median |
| J2. DPIA throughput | DPIAs completed within SLA (15 bd sign-off) | DPO log | ≥ 90% |
| J3. ROPA freshness | Fraction of in-scope systems with ROPA row reviewed in last quarter | ROPA CSV mtimes | ≥ 95% |
| J4. Advice SLA | DPO ack within 3 bd on advice requests | Advice register | ≥ 95% |
| J5. Residual risk ageing | Open accepted-risk overrides past next-review date | Risk register | 0 |
| J6. Drill cadence | Days since last incident drill with privacy limb | Drill log | ≤ 180 |
| J7. Charter sync | Engineering team charters with current signed version | Charter CSVs | 100% |
| J8. SoA back-reference | AIMS SoA rows citing a current charter | AIMS SoA | 100% of in-scope rows |
| J9. Disagreement log coverage | Disagreements resolved via §2.4 vs. via silence | Decision log | 100% via §2.4 |
| J10. Vendor DPA age | Processor DPAs older than 24 months | DPA register | 0 |

A score below target on three consecutive quarters is a
partnership non-conformity logged into the annual review.

### 2.6 Reviewer checklist (quarterly)

Run against the latest quarter's partnership artefacts.

- [ ] §2.2 interaction catalogue is current; each row's SLA is
      a number (not "ASAP").
- [ ] Each catalogue row's default channel is set and in use.
- [ ] §2.3 RACI has exactly one A per row.
- [ ] §2.4 decision-rights table has no row with no tie-
      breaker.
- [ ] §2.5 scorecard is populated with real numbers for every
      metric.
- [ ] J5 (residual risk ageing) is zero OR aged items are
      being carried forward with an owner-signed extension.
- [ ] All P1 incidents in the quarter had DPO liaison per
      §2.2 row.
- [ ] Every new system shipped in the quarter appears in the
      intake log and the ROPA.
- [ ] Every processor onboarded in the quarter has a signed
      DPA logged against the DPA register.
- [ ] Every DSR received in the quarter has a DPO adjudication
      and an engineering fulfilment log, linked.
- [ ] Every disagreement in the quarter has a decision log
      entry under §2.4 rules (none resolved by silence).

### 2.7 Three partnership shapes at different scale

The catalogue in §2.2 is calibrated for a mid-size AI
engineering org (≈ 100–400 engineers, dedicated DPO). The
shape adjusts with scale:

- **Small (< 50 engineers, no dedicated DPO).** Fewer
  catalogue rows; the DPO role is held in part by GC or
  by an outsourced DPO. Keep §2.4 intact — tie-breakers
  survive the smaller team. Replace quarterly reviews with
  monthly.
- **Mid (as above).** The reference shape.
- **Large (> 400 engineers, multiple DPOs or privacy
  office).** The catalogue is replicated per business unit;
  one unified §2.3 RACI; §2.5 scorecard rolls up. Add a
  partnership tier (DPO office POC per BU).

### 2.8 Known-friction anti-patterns

- **DPO becomes an escalation sink.** Every engineering
  decision escalates "to be safe." Catalogue entries must
  specify the inputs engineering produces before invoking
  the DPO, so the DPO does not design engineering decisions.
- **DPO becomes a reviewer-of-last-resort.** Engineering
  ships without inviting review, DPO reviews at Art. 33
  trigger. §2.2 "new-system intake" must be a mandatory
  gate, not a courtesy.
- **DPO independence violated by RACI.** GDPR Art. 38(3)
  requires DPO to be independent. A RACI that makes DPO
  accountable *to* engineering (e.g., Director of Eng is A
  on DPIA sign-off) is non-conformant. The reverse — DPO is
  A, engineering is R — is correct.
- **Partnership without metrics.** §2.5 is what distinguishes
  a running partnership from a document.
- **Partnership that lives only on paper.** The document is
  dated and signed; §2.2 catalogue rows are either observed
  in the quarter or marked as not-triggered. A row that has
  not fired in a year and is not expected to fire indicates
  either the row is obsolete or engineering is routing around
  it.
- **Verbal-only advice.** Every DPO advice has a written
  trace. The register may be short, but it must exist
  (Art. 38(3) + good-order requirement).

## Implementation

The partnership model is implemented as a bundle of artefacts
checked into `privacy/partnership/` and referenced from both
the DPO's working directory and the AIMS SoA:

1. `partnership-model.md` — the signed document comprising
   §§2.2–2.5 (interaction catalogue, RACI, decision-rights,
   scorecard). Dated. Approvers: DPO + VP Engineering.
2. `raci.csv` — the §2.3 RACI rendered as CSV so individual
   rows can be diffed when ownership shifts. Columns:
   `artefact,responsible,accountable,consulted,informed,
   framework_hook`.
3. `decision-rights.csv` — §2.4 as CSV; columns:
   `decision_type,decider,required_consultation,override_
   path,evidence_location`.
4. `scorecard.csv` — the §2.5 metrics with target bands.
   Updated monthly from the systems of record named in §2.5
   ("source of number" column).
5. `advice-register.md` — the append-only log where every
   DPO written advice lands (Art. 38(3) trace). One row per
   advice: date, subject, advice text, engineering
   acknowledgement, final decision.
6. `escalation-log.md` — every time §2.4 escalation path is
   exercised (DPO objects, engineering overrides, etc.).
   Reviewed quarterly at the §2.6 cadence.

Sequencing:

- **Week 1:** draft §§2.2–2.4 with DPO + engineering lead;
  bind RACI rows to artefacts that already exist in the
  team's repositories — do not invent new artefacts just to
  populate rows.
- **Week 2:** stand up `scorecard.csv` against the existing
  CI, incident, and DSR systems. If a metric cannot be
  sourced from an existing system, replace the metric;
  unmeasurable metrics are theatre.
- **Week 3:** run the first quarterly review checklist
  (§2.6) as a dry-run so the cadence has a baseline.
- **Thereafter (quarterly):** re-run §2.6 checklist; update
  `scorecard.csv`; raise RACI amendments as PRs with dual
  DPO + engineering lead approval. Any exception in the
  quarter (a DSR SLA missed, a DPIA escalated, a decision
  overridden) is already in `escalation-log.md` or
  `advice-register.md` before the quarterly starts.

A partnership model that lands without the advice-register
and escalation-log files is non-conformant with Art. 38(3)
written-trace requirements regardless of how well the RACI
is drafted.

## 3. Validation steps

A reviewer runs this before the partnership is adopted and at
each annual re-sign.

1. **Catalogue covers the minimum set.** §2.2 includes rows
   for intake, DPIA, ROPA refresh, DSR, incident, processor,
   advice.
2. **Every row has a SLA that is a number.** No "ASAP" or
   "when possible".
3. **Every row has a default channel.** Channel is a URL or a
   ticket project, not "ask around".
4. **Every row has an escalation path.** Escalation names a
   role; the role resolves to a named person in a RACI.
5. **RACI (§2.3) has exactly one A per row.**
6. **RACI respects DPO independence.** DPO is not R or A on
   anything they must independently review (Art. 38(3)).
7. **Decision-rights (§2.4) names every recurring
   disagreement with a tie-breaker.** No rows with blank tie-
   breakers.
8. **Residual-risk entries are dated.** §2.4 fallbacks name a
   next-review date discipline.
9. **Scorecard (§2.5) is populated.** Every metric has a
   definition, a source, and a target.
10. **Metrics are measurable in the quarter they are
    reported.** No metric relies on data that will not
    exist until next year.
11. **Charter cross-references resolve.** The partnership
    model is referenced by name in [[exercise-01]] §6 of each
    team charter.
12. **ROPA + DPIA inventories reconcile.** Every system in
    DPIA inventory appears in ROPA; absent rows trigger
    intake per §2.2.

## 4. Rubric

Score out of 10. Below 7 → rework.

| Criterion | Points | Notes |
|---|---|---|
| Interaction catalogue (§2.2) with trigger / IO / SLA / channel / escalation for ≥ 10 rows | 2 | §2.2 |
| RACI (§2.3) with exactly one A per row; DPO independence respected | 2 | §2.3 |
| Decision-rights table (§2.4) covering ≥ 8 recurring disagreements with tie-breakers | 2 | §2.4 |
| Joint scorecard (§2.5) with target bands and named sources | 1 | §2.5 |
| Review checklist (§2.6) populated quarterly | 1 | §2.6 |
| Three-scale instantiation (small / mid / large) discussed | 1 | §2.7 |
| Charter back-reference wired to [[exercise-01]] | 1 | §2.6 |

Automatic failures:

- Any RACI row where DPO is A on something and also R —
  independence violation.
- Any §2.4 row with no tie-breaker.
- "Verbal advice" accepted as a valid channel.
- No scorecard, or scorecard with no targets.
- Catalogue row with no SLA.

## 5. Common mistakes

- **Treating the DPO as a reviewer, not a partner.** A review-
  only model yields pre-launch bottlenecks and post-launch
  surprises. The partnership shifts the DPO left into intake
  and quarterly cadence.
- **RACI over-populated.** A RACI with four accountable owners
  per row is theatre. One A, forced.
- **Decision-rights phrased as diplomacy.** "The DPO and
  engineering will work together" is not a tie-breaker. "The
  DPO decides, with escalation to GC if engineering believes
  the determination is misapplied" is.
- **Scorecard rolled up to a single score.** A single "privacy
  score" is unactionable. Report the ten metrics; let the
  review discuss which to fix first.
- **Ignoring Art. 38(3).** The partnership model must preserve
  the DPO's independence. The DPO reports to the highest
  management level (Art. 38(3)); the engineering org cannot
  be their manager.
- **Catalogue missing the drill row.** [[exercise-05]] drills
  the incident liaison row. If the catalogue has no drill
  row, the first time the liaison runs is during a real
  incident.
- **Partnership document with no owner.** The partnership
  itself is owned by the DPO office + Director of
  Engineering (co-owned). Co-owned documents survive role
  churn because two roles are signatories.
- **Metric targets copied from elsewhere.** The initial
  target band is a hypothesis; the annual review reconsiders
  it against observed data.
- **No intake for internal tools.** "Internal only" systems
  still process personal data (employees, candidates,
  interviews). The intake catalogue row applies.
- **One partnership for all teams.** The partnership model
  can be shared, but each team's instantiation — the
  catalogue rows that actually trigger for them — differs
  (serving vs. training vs. agents). The joint scorecard is
  per-team then rolled up.
- **DPO without written channels.** If the DPO contact is a
  Slack DM, there is no audit trail for Art. 38(1)
  ("involved in a timely manner"). The catalogue defines
  written channels.
- **Veto by silence.** A DPO concern not resolved under §2.4
  creates ambiguous risk. The decision-rights table does not
  let a question sit; it routes.

## 6. References

Primary standards and upstream sources:

- Regulation (EU) 2016/679 — General Data Protection Regulation
  (Articles 24, 25, 28, 30, 32, 33, 34, 35, 36, 37, 38, 39).
  <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- EDPB Guidelines 1/2019 on the designation, position and
  tasks of data protection officers (WP243 rev.01, adopted).
  <https://edpb.europa.eu/our-work-tools/general-guidance/guidelines-recommendations-best-practices_en>
- ISO/IEC 27701:2019 — Privacy information management.
  <https://www.iso.org/standard/71670.html>
- ISO/IEC 42001:2023 — AI management system.
  <https://www.iso.org/standard/81230.html>
- NIST AI Risk Management Framework 1.0.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST Privacy Framework 1.0.
  <https://www.nist.gov/privacy-framework>
- OWASP Machine Learning Security Top 10.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS.
  <https://atlas.mitre.org/>

Related solutions in this track: [[exercise-01]] (team
charter — §6 Interfaces consumes this partnership model);
[[exercise-03]] (model-card privacy slice — a §2.2 catalogue
output); [[exercise-04]] (review board — the formal venue for
§2.4 escalations); [[exercise-05]] (incident drill — exercises
§2.2 incident-liaison row); [[exercise-06]] (evidence crosswalk
— the AIMS back-reference for §2.3); [[exercise-07]]
(credentials — informs DPO-office role requirements).
