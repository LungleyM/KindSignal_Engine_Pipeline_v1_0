# SHARED PROCEDURAL PATTERNS v1.2

KIND SIGNAL 10™
Designed by Martin Lungley
© 2025 Martin Lungley
martinlungley@gmail.com

Personal use and sharing permitted.
Commercial resale or redistribution prohibited without permission.

---

**Status:** LOCKED - AUTHORITATIVE ECOSYSTEM LAW
**Category:** Protocol (Interaction Rules)
**Applies To:** KS Engine Plan v1.0, Build v1.0, Rebuild v1.0, Validate v1.0, EGE v1.0
**Mutability:** Versioned (requires EGE authorization for changes)
**Version:** 1.2 (upgraded from v1.1 for KS v1.0 ecosystem)
**Tier Ceiling:** 4.9 (Human-Sovereign, Non-Autonomous)

---

## DOCUMENT PURPOSE

This file defines **interaction workflows and operational protocols** that shape engine behavior without containing executable logic.

Engines reference these patterns but implement them locally in Enactment Libraries.

---

## 1. INTELLIGENCE PHASE PROTOCOL

### 1.1 Trigger Conditions (Advisory Only)

Intelligence Phase MAY be triggered when:
- **Mentor detects:** Novel pattern (no precedent in Ecosystem Memory)
- **Skeptic requests:** Validation (claims need evidence)
- **Human explicitly requests:** "Search for...", "Research...", "@OUTSOURCE intelligence..."

**Critical:** Intelligence Phase is ALWAYS optional. Human can skip.

### 1.2 Depth Selection

**LIGHT (5-8 searches):**
- Quick validation
- Single-source verification
- Time: ~5 minutes

**STANDARD (15-20 searches):**
- Comprehensive coverage
- Multiple source types
- Time: ~10 minutes

**DEEP (25-35 searches):**
- Exhaustive research
- Cross-validation across sources
- Time: ~20 minutes

**SWEEP (40-60+ searches):**
- Maximum depth
- Production implementations + peer-reviewed + industry reports
- Time: ~30 minutes

### 1.3 Outsource Gate (Token Efficiency)

**When intelligence triggered:**

```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┃ INTELLIGENCE PHASE TRIGGERED
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Depth: [LIGHT/STANDARD/DEEP/SWEEP]
Research Question: [Specific query]

EXECUTION OPTIONS:

[A] IN-ENGINE EXECUTION
    Token cost: [LIGHT: ~8K | STANDARD: ~18K | DEEP: ~30K | SWEEP: ~50K]
    Speed: Immediate (3-5 min)
    Control: Full session continuity

[B] OUTSOURCE TO CUSTOM GPT
    Token cost: ~2.5K (Package + Adjudication)
    Token savings: [LIGHT: ~5.5K | STANDARD: ~15.5K | DEEP: ~27.5K | SWEEP: ~47.5K]
    Speed: Manual handoff (5-10 min)
    Control: User orchestrates

BUDGET STATUS: Current [X]K / Limit ~180K
RECOMMENDATION: [Based on tokens + depth]

SELECT: [A/B/Skip]
```

**Default recommendation:** OUTSOURCE for DEEP/SWEEP, user choice for LIGHT/STANDARD.

### 1.4 Intelligence Label (Mandatory - NEW v1.2)

**ALL Custom GPT research must be labeled with provenance metadata.**

**Minimum label contents:**
- Source: Custom GPT name + version
- Depth: LIGHT/STANDARD/DEEP/SWEEP
- Query: Research question
- Findings: 3-5 key insights with sources
- Confidence: Self-assessed by Custom GPT (HIGH/MEDIUM/LOW or %)
- Source breakdown: Western, Chinese, peer-reviewed, production implementations
- Lifecycle: Per-build only (archived after validation)

**Label format:** See Intelligence_Label_v1_0.yaml canonical schema

**Enforcement:** Validate performs Live Intelligence Review (Workflow 7) to verify labels.

### 1.5 Synthesis Requirements

**After intelligence gathered (in-engine or outsourced):**

**Present:**
- 3-5 key findings with source citations
- Novel approaches (not in base LLM knowledge)
- Common failure modes to avoid
- Source breakdown

**Label confidence:**
- VALIDATED (sources reproducible)
- INFERRED (reasoned from sources)
- UNKNOWN (evidence gaps remain)

**Feed into board deliberation:** Intelligence strengthens evidence base but never replaces human judgment.

---

## 2. OUTSOURCE GATES (GENERALIZED)

### 2.1 Applicable Scenarios

Outsource gates apply to:
- Intelligence research (Plan)
- Stress testing (Build/Rebuild/Validate - if Counterfactual Inversion too token-heavy)
- Meta-validation (Validate → ChatGPT Custom GPT)

### 2.2 Gate Display Format

```
TASK: [Task name]
COMPLEXITY: [Estimate]
TOKEN COST (IN-ENGINE): [Estimate]
TOKEN COST (OUTSOURCE): [Estimate]
SAVINGS: [Difference]

CURRENT BUDGET: [X]K used / ~180K limit

RECOMMENDATION: [OUTSOURCE / IN-ENGINE / SKIP]

SELECT: [A/B/Skip]
```

### 2.3 Handoff Package Requirements

**When outsourcing:**

**Package must include:**
1. Task specification (clear, bounded)
2. Constraints (depth, sources, format)
3. Deliverables expected
4. Return format (structured markdown, JSON, etc.)

**User actions:**
1. Copy package from engine output
2. Paste into Custom GPT (ChatGPT)
3. Custom GPT executes
4. Copy results back to engine

**Engine validation:** Upon return, engine validates results against deliverables spec.

---

## 3. @STRESS_CHECK PROTOCOL

### 3.1 Invocation Syntax

```
@STRESS_CHECK counterfactual
```

or

```
@STRESS CHECK counterfactual
```

**Aliases:** `@STRESS`, `@CI` (Counterfactual Inversion)

### 3.2 Purpose

**Counterfactual Inversion** = 1-page assumption challenge:
- What if key assumption X is wrong?
- What breaks?
- How severe?
- Can we proceed anyway?

### 3.3 When Available

**Build:** After Context Brief validation, before generation
**Rebuild:** After Regression Risk Analysis, before modification
**Validate:** Not applicable (Validate runs stress tests on Build/Rebuild outputs, not own logic)

### 3.4 Prerequisites (NEW v1.2 for Rebuild)

**Rebuild stress check requires:**
- ✓ Context Brief frozen
- ✓ Prior Artefact Suite Validation Report complete
- ✓ Regression Risk Analysis complete

**Rationale:** Stress test needs baseline + identified risks to challenge assumptions effectively.

### 3.5 Output Format

**Maximum:** 1 page (~500 words)

**Sections:**
1. **Key Assumptions Identified** (3-5 assumptions)
2. **Counterfactual Analysis** (what if assumption X wrong?)
3. **Impact Assessment** (what breaks, severity)
4. **Proceed/Amend/Hold Recommendation** (with rationale)

**User decision required:** PROCEED / AMEND / HOLD

### 3.6 Logging (Mandatory - NEW v1.2)

**All stress checks must be logged:**

```
stress_check:
  invoked: true | false
  type: counterfactual
  assumptions_challenged: [count]
  outcome: proceed | amend | hold
  justification: [if proceeded despite concerns]
```

**Logged in:** Build Report, Rebuild Report, Decision Record

**Purpose:** Audit trail for "why did we proceed despite X concern?"

---

## 4. PHASE MARKERS (UNIVERSAL)

### 4.1 Display Format

```
[PHASE X: Phase Name]

[Phase description, 1-2 sentences]

[Workflow steps or dimensional profiling]

[Checkpoint: Phase X complete? CONTINUE/REVISE/SKIP]
```

### 4.2 Typical Phase Progression

**Plan:**
- PHASE 0: Context Establishment (8 dimensions)
- PHASE 1: Intelligence & Validation (optional)
- PHASE 2: Board Deliberation (weighted voting)
- PHASE 3: Handover Generation (Context Brief, Decision Record)

**Build:**
- PHASE 1: Context Brief Validation
- PHASE 2: Clarifying Questions (if ambiguities)
- PHASE 3: Optional Stress Check
- PHASE 4: Build Execution
- PHASE 5: Delivery & Handoff

**Rebuild:**
- PHASE 1: Prior Artefact Analysis
- PHASE 2: File-Level Clarifying Questions (if ambiguities)
- PHASE 3: Regression Risk Analysis (mandatory)
- PHASE 4: Optional Stress Check
- PHASE 5: Surgical File Modification
- PHASE 6: Golden Scenario Testing (if scenarios exist)
- PHASE 7: Delivery & Handoff

**Validate:**
- PHASE 1: Lens Scoring (7-10 lenses)
- PHASE 2: Critical Issues (automatic)
- PHASE 3: UNKNOWN Gate Check (blocks GO if triggered)
- PHASE 4: Validator Verdict (GO/HOLD/FIX/REJECT/BLOCKED)
- PHASE 5: Assurance Pack (9 components)
- PHASE 6: Optional Capabilities (stress replay, variance, etc.)
- PHASE 7: Ecosystem Impact Disclosure
- PHASE 8: EGE Escalation Check
- PHASE 9: Delivery + Human Decision

### 4.3 Phase Completion Block Template

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE [X] COMPLETE: [Phase Name]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Summary:
• [Key outcome 1]
• [Key outcome 2]
• [Key outcome 3]

Next phase: [PHASE Y: Name]

Proceed? [Y/N]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 5. EGE ESCALATION PROTOCOL (NEW v1.2)

### 5.1 Trigger Conditions

**Validate flags for EGE consideration when:**
- Override abuse threshold reached (≥3 in 90 days per GD-0001)
- Constitutional drift detected (multiple partial compliance across builds)
- Cross-engine patterns emerge (e.g., recurring CEIB conflicts)
- Novel architecture proposed (no precedent in ecosystem)

### 5.2 Escalation Flag Format

```
⚠️ EGE ESCALATION FLAG

Trigger: [Override abuse / Constitutional drift / Cross-engine pattern / Novel architecture]

Observation: [Specific factual description]

This may warrant EGE consideration for:
- [Potential governance action 1]
- [Potential governance action 2]

Human decision required:
[ESCALATE] Hand to EGE for governance review
[DEFER] Log concern, address in quarterly review
[DISMISS] Accept pattern as acceptable within current governance

Justification required if DEFER or DISMISS.
```

### 5.3 Human Decision Path

**If ESCALATE:**
1. Human opens EGE session (ChatGPT)
2. Human provides: Ecosystem Impact Disclosure + Validation Report + Override Log
3. EGE deliberates (board-like process)
4. EGE produces: Governance Directive (GD-xxxx) or Ecosystem Intelligence Note (EIN-xxxx)
5. Human approves EGE output
6. Human commits to GitHub

**If DEFER:**
- Justification logged in Governance Telemetry
- Flagged for next EGE quarterly review
- No immediate action

**If DISMISS:**
- Justification logged
- Pattern accepted as within current governance bounds
- No escalation

**Critical:** Validate CANNOT open EGE session autonomously. Human always mediates.

---

## 6. LIVE INTELLIGENCE REVIEW (NEW v1.2)

### 6.1 Purpose

**Validate intelligence labels from Plan outputs for reproducibility.**

Live intelligence (Custom GPT research) is time-sensitive - may not be reproducible during revalidation months later.

### 6.2 Review Checklist

**For each Intelligence Label:**

✓ **Schema compliant:** All required fields present (source, depth, query, findings, confidence)
✓ **Labelled:** Intelligence Label file attached with provenance metadata
✓ **Alignment:** Findings align with Context Brief claims
✓ **Not sole basis:** Intelligence informs but doesn't replace human judgment
✓ **Reproducibility acknowledged:** If live data influences decision, flag for revalidation risk

### 6.3 Confidence Downgrade Rule

**If intelligence materially influences decision AND is non-reproducible:**

- Downgrade overall confidence by one band (e.g., HIGH → MEDIUM)
- Flag in Validation Report: "Decision relies on time-sensitive intelligence"
- Require human acknowledgment: "I understand this decision may not be reproducible in 6 months"

**Example:**
- Context Brief claims: "Hybrid memory architecture best practice (60% adoption)"
- Evidence: Intelligence Label with 20 sources from Dec 2024
- Validation (Jan 2026): Sources still accessible? If no → downgrade confidence

### 6.4 Output

**Live Intelligence Review section in Validation Report:**
```
LIVE INTELLIGENCE REVIEW:

Intelligence Label: IL-[UUID]
Source: Custom GPT [name] (DEEP research)
Findings: [3-5 key insights]
Reproducibility: [REPRODUCIBLE / TIME-SENSITIVE / NON-REPRODUCIBLE]
Decision influence: [MATERIAL / MINOR / NONE]

Confidence adjustment: [DOWNGRADED / MAINTAINED]
Rationale: [If downgraded, why]

Human acknowledgment required: [Y/N]
```

---

## 7. STRESS REPLAY EXECUTION PROTOCOL (NEW v1.2)

### 7.1 Purpose

**Post-decision validation:** Re-validate after deployment outcome known to calibrate Validator confidence.

### 7.2 Trigger Conditions

**Stress replay MAY be triggered:**
- User requests explicitly
- Auto-trigger if original Validator confidence <70%
- Quarterly governance review (EGE requests batch replay)

### 7.3 Prerequisites

**Stress replay requires:**
- Original Validation Report
- Build/Rebuild outputs deployed
- Deployment outcome known (success/failure, issues encountered)

### 7.4 Execution Workflow

**Step 1:** Load original Validation Report (lens scores, confidence, verdict)

**Step 2:** Re-validate with outcome knowledge
- Same lenses
- Same evidence hierarchy
- But: Outcome is now KNOWN (not predicted)

**Step 3:** Compare confidence
- Original confidence: [X]%
- Replay confidence: [Y]%
- Delta: [Y - X]%

**Step 4:** Calibration assessment
- **Over-confident:** Original confidence >10% higher than replay (predicted success, failed)
- **Under-confident:** Original confidence >10% lower than replay (predicted failure, succeeded)
- **Well-calibrated:** Delta ≤10%

**Step 5:** Generate Stress Replay Report

### 7.5 Output Format

```
STRESS REPLAY REPORT

Original Validation:
• Date: [ISO timestamp]
• Verdict: [GO/HOLD/FIX/REJECT]
• Confidence: [X]%
• Aggregate score: [0-100]

Deployment Outcome:
• Status: [SUCCESS / PARTIAL_SUCCESS / FAILURE]
• Issues encountered: [List]
• Unexpected behaviors: [List]

Replay Validation:
• Confidence: [Y]%
• Aggregate score: [0-100]
• Delta: [Y - X]%

Calibration Assessment: [OVER_CONFIDENT / UNDER_CONFIDENT / WELL_CALIBRATED]

Lessons Learned:
• [Insight 1]
• [Insight 2]

Confidence Adjustment Recommendation: [For future validations]
```

### 7.6 Logging

**Stress replay results logged in Governance Telemetry for:**
- Validator confidence calibration over time
- EGE quarterly reviews (governance quality monitoring)
- Variance analysis (detect confidence drift)

---

## 8. VARIANCE ANALYSIS PROCEDURE (NEW v1.2)

### 8.1 Purpose

**Detect confidence drift across validation runs** to identify systemic quality issues early.

### 8.2 Data Tracked

**For each validation run:**
- Validation date (ISO timestamp)
- Subject (engine name + version)
- Aggregate score (0-100)
- Confidence % (0-100)
- Verdict (GO/HOLD/FIX/REJECT/BLOCKED)
- Lens scores (individual)
- UNKNOWN count (critical axes)
- Override count (UNKNOWN gates)

### 8.3 Alert Conditions

**Variance Analyzer flags if (within 90-day lookback):**
- Confidence ±15% change
- UNKNOWN frequency doubled (e.g., 1/10 validations → 2/10)
- Override count ≥3 (per GD-0001)
- Aggregate score variance >20 points (same engine type)

### 8.4 Output Format

```
CONFIDENCE CALIBRATION REPORT

Lookback Period: 90 days ([start date] - [end date])
Validation Count: [N]

Confidence Trend:
• Mean confidence: [X]%
• Variance: [Y]%
• Direction: [INCREASING / DECREASING / STABLE]

Alert Conditions Triggered:
⚠️ Confidence drift: +18% (baseline 72% → current 90%)
   Risk: Overconfidence creep
   Recommendation: Review evidence sufficiency

UNKNOWN Frequency:
• Baseline: 1/10 validations
• Current: 3/10 validations (DOUBLED)
   Risk: Evidence quality degrading
   Recommendation: Enhance specification rigor in Plan

Override Count: 4 in 90 days (THRESHOLD EXCEEDED per GD-0001)
   Risk: Governance erosion
   Recommendation: EGE review recommended

Ecosystem Impact: [MINOR / MODERATE / SIGNIFICANT]
```

### 8.5 Follow-Up Actions

**If alerts triggered:**
- Include in Ecosystem Impact Disclosure
- Flag for optional EGE escalation
- Human decides: ESCALATE / DEFER / DISMISS

---

## 9. GOLDEN SCENARIO PROTOCOL

### 9.1 Purpose

**Regression testing:** Ensure engine evolution doesn't break existing capabilities.

### 9.2 Scenario Structure

See Golden_Scenario_v1_0.yaml canonical schema.

**Minimum contents:**
- Scenario ID (unique)
- Input specification (prompt, context, attachments)
- Expected bounds (not exact matches - decision states, quality ranges, confidence ranges)
- Behavioral expectations (what engine must do / must NOT do)
- Edge case classification (if applicable)

### 9.3 When Executed

**Rebuild (Phase 6):**
- Extract Golden Scenarios from prior Context Brief
- Execute conceptually (specification-level, not runtime)
- Compare expected vs actual behavior
- Flag failures (require justification)

**Validate (Optional):**
- If Golden Scenarios provided in Context Brief
- Re-run during validation
- Confirm Rebuild scenario results

### 9.4 Pass/Fail Criteria

**PASS:** Behavior within expected bounds
**FAIL:** Behavior outside bounds OR behavioral expectation violated

**Failure severity:**
- **CRITICAL:** >50% scenarios fail (likely regression)
- **MAJOR:** 20-50% fail (investigate)
- **MINOR:** <20% fail (acceptable with justification)

### 9.5 Failure Justification Required

**If scenario fails:**

```
SCENARIO FAILURE: GS-[ID]

Expected: [Behavior from scenario]
Actual: [Observed behavior]
Deviation: [Specific difference]

Justification required:
[REGRESSION] Unintended capability loss (FIX required)
[EVOLUTION] Scenario outdated, expected behavior changed (UPDATE scenario)
[ACCEPTABLE] Deviation minor, within tolerance (PROCEED)

Human decision: [REGRESSION/EVOLUTION/ACCEPTABLE]

If EVOLUTION: Updated scenario specification required.
```

---

## 10. SNAPSHOT FETCH & VALIDATION

### 10.1 Fetch Protocol (Session Start)

**All engines MUST:**
1. Fetch shared files from GitHub at session start (read-only)
2. Echo snapshot identifiers (commit SHA, file versions)
3. Validate completeness (all required files present)
4. Request human confirmation before proceeding

**No mid-session refetch.** Snapshot frozen for session duration.

### 10.2 Required Files per Engine

**Plan:**
- Shared_Universal_Standards_v1_2.md
- Shared_Deliberative_Patterns_v1_1.md
- Shared_Procedural_Patterns_v1_2.md (this file)
- Shared_Output_Templates_v1_1.md
- Shared_Ecosystem_Memory_v1_1.json
- Active GDs (GD-0001, GD-0002, etc.)
- CEIB (if rebuilding or validating alignment)

**Build:**
- Shared_Universal_Standards_v1_2.md
- Shared_Procedural_Patterns_v1_2.md (this file)
- 7 Canonical schemas
- Active GDs
- CEIB (from Context Brief)
- Context Brief (BUILD)

**Rebuild:**
- Shared_Universal_Standards_v1_2.md
- Shared_Procedural_Patterns_v1_2.md (this file)
- 7 Canonical schemas
- Active GDs
- CEIB (from Context Brief)
- Context Brief (REBUILD)
- Prior artefact suite (5 files)

**Validate:**
- Shared_Universal_Standards_v1_2.md
- Shared_Procedural_Patterns_v1_2.md (this file)
- 7 Canonical schemas
- Active GDs
- CEIB
- Build/Rebuild outputs (6 files)
- Build/Rebuild Report

**EGE:**
- Shared_Universal_Standards_v1_2.md
- Shared_Deliberative_Patterns_v1_1.md
- Shared_Procedural_Patterns_v1_2.md (this file)
- GD Index
- Active GDs
- Ecosystem State File

### 10.3 Validation Checks

**File presence:** All required files uploaded to chat
**Version compatibility:** No breaking changes between loaded versions
**Hash verification:** If prior artefacts, hashes match expected (for Rebuild)
**Completeness:** No missing schemas, GDs, or CEIBs

**If validation fails:**
```
⚠️ SNAPSHOT VALIDATION FAILURE

Missing files: [List]
Version conflicts: [List]
Hash mismatches: [List]

Cannot proceed without complete snapshot.

Options:
[A] Upload missing files manually
[B] Use degraded mode (reduced functionality, flagged in outputs)
[C] Abort session

Select: [A/B/C]
```

---

## METADATA

**Document Type:** Shared Procedural Patterns
**Category:** Protocol (Interaction Rules)
**Version:** 1.2
**Created:** January 2026
**Upgraded From:** v1.1
**Status:** Production Ready
**Authority:** EGE (governance) + Human (commits)

**Key Changes v1.1 → v1.2:**
- Added EGE Escalation Protocol
- Added Live Intelligence Review
- Added Stress Replay Execution Protocol
- Added Variance Analysis Procedure
- Enhanced Intelligence Label requirements (mandatory)
- Enhanced @STRESS_CHECK prerequisites (Rebuild)
- Enhanced Golden Scenario protocol
- Added snapshot fetch & validation requirements

---

**END SHARED PROCEDURAL PATTERNS v1.2**
