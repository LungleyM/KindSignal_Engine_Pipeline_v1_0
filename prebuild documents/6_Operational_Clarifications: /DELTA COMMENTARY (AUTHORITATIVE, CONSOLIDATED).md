# Delta_Commentary_v1_0

This document records all authoritative clarifications and changes agreed
after initial schema and context brief drafting.
No rebuilds required.

---

## 1. EGE Platform Clarification

EGE is operated in **ChatGPT** as a discursive constitutional engine.
EGE outputs files only and never executes, builds, or validates.

Action:
- Add one sentence to EGE_Constitutional_Framework clarifying this intent.

---

## 2. Decision Expiry Enforcement (REMOVED)

Decision expiry is optional metadata only.
No automatic invalidation or enforcement is required.

Rationale:
- Snapshots are replaced, not expired.
- Enforced expiry adds friction without governance benefit.

Action:
- Remove hard expiry checks from KS Engine Validate acceptance tests.
- Retain expiry field for edge cases only.

---

## 3. CEIB Immutability (EVOLUTION-SAFE)

CEIBs are immutable individually but may be superseded.

Rule:
- New intent or autonomy bounds require a new, human-approved CEIB.
- Prior CEIBs remain auditable.

Action:
- Add one-line clarification to CEIB spec.

---

## 4. Override Abuse Detection (SUBJECTIVE BY DESIGN)

Validator may flag override patterns.
No global numeric threshold is mandated.

Rule:
- Detection ≠ prevention.
- Thresholds may be defined per Context Brief or left to human judgement.

Action:
- No schema change required.

---

## 5. Golden Scenario Review Protocol (LOCKED)

On major version changes:
- Validator replays Golden Scenarios.
- Unexpected results flagged for human review.
- No auto-deletion.

Action:
- Protocol accepted as final.

---

## 6. Artefact Flow & Friction Reduction (KEY CHANGE)

Adopt **Option 4** as production posture:

- GitHub is the single read source.
- Engines are read-only.
- Automatic refusal gates enforced.
- Single human approval artefact: Assurance Pack.

Outcome:
- No extra clicks.
- No extra uploads.
- No autonomy creep.
- Human error becomes detectable, not silent.

---

## 7. Sanity Checks (ZERO UX COST)

Engines must always echo:
- GitHub commit SHA
- Manifest hash
- CEIB hash
- Context Brief hash

Validator confirms identical values downstream.

Any ambiguity → refuse.

---

## 8. Documentation Addition

Add a single explanatory document:
- Artefact_Flow_Overview_v1_0.md

Purpose:
- Reduce cognitive load.
- Make system operation legible.
- No executable authority.

END OF DOCUMENT
