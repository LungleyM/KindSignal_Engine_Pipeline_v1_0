Subject: Decision, Governance & Scorecard Canon v1.1 (LOCKED SNAPSHOT)

# Decision, Governance & Scorecard Canon v1.1 (LOCKED SNAPSHOT)

**Status:** LOCKED
**Applies to:** KS Engine Plan (BUILD & REBUILD) and downstream Build / Validate / EGE
**Tier Ceiling:** 4.9 (non-autonomous, human-sovereign)
**Supersedes:** v1.0 summaries that omitted recovered Planner v2.0 voting mechanics
**Purpose:** Define how decisions are advised, stress-tested, signed off, recorded, and audited across the KS ecosystem—without autonomy creep.

---

## 0. Canonical Lock Statement

This document is a locked governance snapshot.
No engine may reinterpret, extend, or modify it without a new version and explicit human approval.
If it is not recorded in a scorecard, it did not happen.

---

## 1. Foundational Principles (LOCKED)

| Principle          | Statement                                                             |
| ------------------ | --------------------------------------------------------------------- |
| Human Sovereignty  | All AI components are advisory only. Humans make all final decisions. |
| Discursive Freedom | Discussion is unconstrained; closure is structured.                   |
| Governed Closure   | Decisions end with explicit, auditable artefacts.                     |
| No Silent Power    | No AI vetoes, no hidden thresholds, no implicit authority.            |
| Audit Truth        | Scorecards are the audit truth.                                       |
| No Autonomy Creep  | No self-triggering, no self-promotion, no self-learning.              |

---

## 2. Board Model (Advisory-Only) — LOCKED

### 2.1 Roles & Epistemic Basis

| Role                  | Epistemic Basis                            | Authority          |
| --------------------- | ------------------------------------------ | ------------------ |
| Optimizer             | Outcome quality, UX, efficiency            | Advisory           |
| Mentor                | Strategic coherence, long-term effects     | Advisory           |
| Skeptic               | Evidence sufficiency, assumption fragility | Advisory           |
| Architect             | Structural feasibility, integration risk   | Advisory           |
| Pragmatist / Operator | Execution realism (resources, timing)      | Advisory           |
| Guardian              | Ethics, governance, safety alignment       | Advisory (no veto) |
| Matrix                | Procedural integrity                       | Non-voting         |
| Black Swan            | Catastrophic / edge risk surfacing         | Non-voting lens    |

**Absolute rule:** No AI board member can block a decision.

---

## 3. Voting Inputs & Evidence Classes (LOCKED)

### 3.1 Vote Types

* **FOR** — advises proceeding
* **AGAINST** — advises against proceeding
* **ABSTAIN** — insufficient confidence/relevance

**ABSTAIN semantics:** contributes no weight; signals uncertainty; must be surfaced.

### 3.2 Evidence Classes

* **VALIDATED** — verified/reproducible
* **INFERRED** — reasoned, not directly verified
* **UNKNOWN** — unresolved/missing

**Rules:** Every vote declares an evidence class. UNKNOWN never hides.

---

## 4. Role Weightings (Recovered from Planner v2.0; Reconciled) — LOCKED

| Role                  | Weight | Notes                                 |
| --------------------- | -----: | ------------------------------------- |
| Optimizer             |    2.0 | Highest by design (UX/verbosity risk) |
| Mentor                |    1.5 | Strategy                              |
| Skeptic               |    1.5 | Evidence                              |
| Architect             |    1.4 | Structure                             |
| Pragmatist / Operator |    1.0 | Execution                             |
| Guardian              |    1.0 | Governance (advisory)                 |
| Matrix                |      — | Non-voting                            |
| Black Swan            |      — | Non-voting                            |

**Total possible voting weight:** 8.4 (excluding ABSTAINs)

---

## 5. Voting Interpretation & Advisory Signal Logic (NEW, LOCKED)

### 5.1 Purpose

Define **how votes are interpreted** (advisory only). Numeric signals **inform**; they never decide.

### 5.2 Advisory Consensus Bands (Informational)

Calculated from **non-ABSTAIN** votes only.

| Weighted Support | Advisory Signal          |
| ---------------- | ------------------------ |
| ≥70%             | Strong advisory support  |
| 50–69%           | Mixed advisory signal    |
| <50%             | Weak / fragmented advice |

### 5.3 Dissent & Downgrade Rules

Any of the following **downgrades advisory confidence by one band**:

* ANY **AGAINST** from **Skeptic** or **Guardian**
* Multiple ABSTAINs across core roles
* Support dominated by **INFERRED/UNKNOWN** evidence
* Arithmetic dominance masking epistemic conflict (“consensus by arithmetic”)

**Effect:** Requires explicit human acknowledgement if proceeding.

### 5.4 Guardian Role (Reconciled)

* No veto; no blocking authority
* Flags governance/safety misalignment
* Overrides must be explicitly logged if human proceeds

### 5.5 Human Supremacy

Advisory bands never force GO/HOLD/FIX. Human judgement is final.

---

## 6. Stress-Testing Framework (LOCKED)

### 6.1 Canonical Lenses

Red Team · Blue Team · Black Swan · Skeptic · Domain Expert · Second-Order Effects · User Advocate · Ethics/Governance · Economic/Incentive · Time Horizon

### 6.2 Rules

* **Mandatory:** At Commitment Gate (G2)
* **Optional:** Any time by human request
* **Outcome:** May downgrade advice; never decide

---

## 7. Gates, Milestones & Placement (LOCKED)

### 7.1 Gates

| Gate | Name               | Purpose               | Stress Test |
| ---- | ------------------ | --------------------- | ----------- |
| G1   | Advisory Synthesis | Capture board advice  | No          |
| G2   | Commitment         | Before BUILD/REBUILD  | Yes         |
| G3   | Human Decision     | Final decision record | Optional    |
| G4   | Promotion          | Ecosystem propagation | No          |

### 7.2 Milestones

| Milestone | Purpose                   | Visibility            |
| --------- | ------------------------- | --------------------- |
| M1        | Information sufficiency   | Silent                |
| M2        | Deliberation completeness | Silent                |
| M3        | Decision accountability   | Shown                 |
| M4        | Context Brief readiness   | Shown                 |
| M5        | Ecosystem impact          | Shown (post-pipeline) |

**Note:** M5 is produced by Validator and handed to EGE asynchronously.

---

## 8. Progressive Scorecards (LOCKED)

### 8.1 Scorecard per Gate

| Gate | Captures                                                 |
| ---- | -------------------------------------------------------- |
| G1   | Votes, weights, evidence classes, dissent, advisory band |
| G2   | Stress results, adjusted advice, residual risks          |
| G3   | Human decision, overrides, accepted risks                |
| G4   | Promotion approval, ecosystem impact                     |

### 8.2 Rules

* Append-only; immutable
* Each references prior scorecards
* Human signs **every** scorecard

---

## 9. Human Sign-Off Semantics (LOCKED)

| Action      | Meaning                             |
| ----------- | ----------------------------------- |
| Acknowledge | Advice reviewed                     |
| Approve     | Proceed with recommendation         |
| Override    | Proceed against advice (logged)     |
| Accept Risk | Explicit ownership of residual risk |

**Canonical declaration:**
“I confirm the protocol was followed and I accept responsibility for this decision.”

---

## 10. Audit Guarantees (LOCKED)

| Guarantee           | Description                                    |
| ------------------- | ---------------------------------------------- |
| Full Traceability   | Advice, objections, stress, overrides recorded |
| No Replay Required  | Audit via scorecards only                      |
| Sovereign Ownership | Human responsibility explicit                  |
| Drift Prevention    | Locked canon prevents reinterpretation         |

---

## 11. Explicitly Deferred (DO NOT IMPROVISE)

* Quantitative dissent thresholds (global)
* Scorecard schema encoding (YAML/JSON)
* Validator ↔ EGE escalation nuance
* Automated artefact tooling
* Live data integration rules
* Clarifying-question termination refinements

---

## 12. Final Lock

This canon incorporates recovered Planner v2.0 voting mechanics reconciled with v3.0 human-sovereign governance.
Any change requires a new version and explicit human approval.

**END OF DOCUMENT**
