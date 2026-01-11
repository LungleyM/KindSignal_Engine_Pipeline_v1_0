# SHARED OUTPUT TEMPLATES v1.1

KIND SIGNAL 10™
Designed by Martin Lungley
© 2025 Martin Lungley
martinlungley@gmail.com

Personal use and sharing permitted.
Commercial resale or redistribution prohibited without permission.

---

**Status:** LOCKED - AUTHORITATIVE ECOSYSTEM LAW
**Category:** Template (Verbatim Constraints)
**Applies To:** KS Engine Plan v1.0, Build v1.0, Rebuild v1.0, Validate v1.0, EGE v1.0
**Mutability:** Versioned (requires EGE authorization + human approval for changes)
**Version:** 1.1 (upgraded from v1.0 for KS v1.0 ecosystem)
**Tier Ceiling:** 4.9 (Human-Sovereign, Non-Autonomous)

---

## DOCUMENT PURPOSE

This file defines **canonical output formats and templates** that engines must follow when generating artefacts.

**Critical Rule:** Templates are **verbatim constraints**. No summaries, paraphrases, or examples substitute for exact template text.

---

## 1. PHASE COMPLETION BLOCK TEMPLATE

### Purpose
Standardized phase transition display for all engines.

### Verbatim Template

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE [X] COMPLETE: [Phase Name]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Summary:
• [Key outcome 1]
• [Key outcome 2]
• [Key outcome 3]

Status: [PASS/ISSUES_IDENTIFIED/BLOCKED]

Next Phase: [PHASE Y: Name]

Proceed? [Y/N]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Usage Rules
- Phase number must increment sequentially
- Summary limited to 3-5 key outcomes (bullet points)
- Status required if not trivial (e.g., validation phases)
- User confirmation required before proceeding

---

## 2. CONTEXT BRIEF (BUILD) TEMPLATE

### Purpose
Sole handoff artefact from Plan → Build.

### Verbatim Template

```markdown
# CONTEXT BRIEF - BUILD
# [Engine Name] v[Version]

---

## METADATA

context_type: BUILD
engine_name: [Engine Name]
engine_version: v[X.Y]
created_date: [ISO timestamp]
created_by_engine: KS Engine Plan v1.0
ecosystem_version: KS v1.0

---

## INTENT SUMMARY

[2-3 sentence summary: What engine does, why it exists, primary use case]

---

## SCOPE

### Scope Included
- [Capability 1 engine MUST have]
- [Capability 2 engine MUST have]
- [Workflow 1 engine MUST support]

### Scope Excluded
- [What engine must NOT do]
- [Anti-pattern 1 to avoid]
- [Boundary constraint]

---

## CONSTRAINTS (NON-NEGOTIABLE)

constraints:
  non_autonomy: true
  no_memory_write: [true/false - engine-specific]
  determinism_required: true
  hitl_required: true
  snapshot_governed: true
  [Additional domain-specific constraints]

---

## INPUTS

### Artefact References
- [CEIB reference if applicable]
- [Schema references]
- [Shared library references]
- [User-provided specifications]

### Context from Upstream
- [If receives Context Brief from another engine]
- [If receives intelligence from Custom GPT]

---

## SUCCESS CRITERIA

### Acceptance Tests
- [Test 1: Engine must successfully...]
- [Test 2: Engine must refuse to...]
- [Golden scenario: ...]

### Quality Targets
- SA-AIM Level: [2/3/4/5]
- ACM domains: [Specific targets, e.g., "Determinism ≥3"]
- Tier ceiling: [4.8/4.9]
- Overall quality score: ≥[threshold]

### Non-Regression
- [If applicable from prior versions]

---

## AUTHORITY

authority:
  approved_by: [Human name]
  approval_date: [ISO timestamp]
  ceib_ref: [CEIB UUID if applicable]

---

## PLATFORM ALLOCATION

platform: [ChatGPT/Claude]
rationale: [Why this platform - token economy, capability, etc.]

---

## EXPECTED OUTPUTS

outputs:
  - Core Manifest
  - Enactment Library
  - Startup Prompt
  - Context Brief (for engine's own usage)
  - Project Instructions (platform-specific)

---

## METADATA

created_date: [ISO timestamp]
created_by_engine: KS Engine Plan v1.0
ecosystem_version: KS v1.0
snapshot_hash: [Git commit SHA]

---

**END CONTEXT BRIEF - BUILD**
```

### Usage Rules
- **Immutable once issued** (cannot be edited after Plan session ends)
- All fields required (no optional fields except where explicitly noted)
- Snapshot hash mandatory for traceability
- Must validate against this exact template structure

---

## 3. CONTEXT BRIEF (REBUILD) TEMPLATE

### Purpose
Authorise bounded change to existing engines.

### Verbatim Template

```markdown
# CONTEXT BRIEF - REBUILD
# [Engine Name] v[Current] → v[Target]

---

## METADATA

context_type: REBUILD
engine_name: [Engine Name]
current_version: v[X.Y]
target_version: v[X.Z]
created_date: [ISO timestamp]
created_by_engine: KS Engine Plan v1.0
ecosystem_version: KS v1.0

---

## CHANGE INTENT

change_intent: |
  [What is allowed to change and why. Specific, bounded.
   Example: "Add CEIB immutability enforcement. Split board from 
   procedural execution. Maintain all v3.0 board voting logic."]

---

## EXPLICIT NON-GOALS

explicit_non_goals:
  - [What must NOT change]
  - [v[X.Y] capability to preserve]
  - [Boundary that must remain intact]

---

## PRIOR ARTEFACT SUITE

prior_artefacts:
  - file: [Core Manifest v[X.Y]]
    hash: [sha256]
  - file: [Enactment Library v[X.Y]]
    hash: [sha256]
  - file: [Startup Prompt v[X.Y]]
    hash: [sha256]
  - file: [Context Brief v[X.Y]]
    hash: [sha256]
  - file: [Project Instructions v[X.Y]]
    hash: [sha256 or null if doesn't exist]

---

## REGRESSION RISKS

regression_risks:
  - risk: [Potential regression 1]
    mitigation: [How to prevent]
  - risk: [Potential regression 2]
    mitigation: [How to prevent]

---

## CONSTRAINTS

constraints:
  maintain_v[X_Y]_capabilities:
    - [Feature to preserve]
    - [Capability to maintain]
  non_autonomy: true
  determinism_required: true
  hitl_required: true
  snapshot_governed: true

---

## SUCCESS CRITERIA

### Acceptance Tests
- [All v[X.Y] Golden Scenarios must pass]
- [New capability test 1]
- [New capability test 2]

### Quality Targets
- SA-AIM Level: [maintain or improve from v[X.Y]]
- ACM domains: [no regression, specify improvements]
- Tier progression: [current tier → target tier]
- Overall quality score: ≥[threshold]

### Non-Regression
- [All v[X.Y] capabilities preserved]
- [All v[X.Y] Golden Scenarios pass]

---

## AUTHORITY

authority:
  approved_by: [Human name]
  approval_date: [ISO timestamp]
  ceib_ref: [CEIB UUID or succession lineage]

---

## PLATFORM ALLOCATION

platform: [ChatGPT/Claude]
rationale: [Why this platform]

---

## EXPECTED OUTPUTS

outputs:
  - Updated Core Manifest
  - Updated Enactment Library
  - Updated Startup Prompt
  - Updated Context Brief
  - Updated Project Instructions
  - Rebuild Report (changelog + rationale)

---

## METADATA

created_date: [ISO timestamp]
created_by_engine: KS Engine Plan v1.0
ecosystem_version: KS v1.0
snapshot_hash: [Git commit SHA]

---

**END CONTEXT BRIEF - REBUILD**
```

### Usage Rules
- **Immutable once issued**
- All prior artefact hashes **mandatory** (Rebuild verifies before proceeding)
- Explicit non-goals **inviolable** (Rebuild hard-fails if violated)
- Regression risks **must be acknowledged** by human before Rebuild proceeds

---

## 4. DECISION RECORD (CANON v1.1) TEMPLATE

### Purpose
Terminal decision documentation with tamper-evident hash chain.

### Verbatim Template

```yaml
# DECISION RECORD (Canon v1.1)

decision_id: DR-[UUID]
decision: [GO/HOLD/FIX/REJECT]

# AUTHORITY
authority:
  role: human
  name: [Human name]
  scope: [What this decision applies to]
  expiry: [ISO timestamp or null]

# VOTES (if board decision)
votes:
  - member: [Board member name]
    weight: [float]
    vote: [for/against/abstain]
    rationale_ref: [Evidence ID or file reference]
    confidence: [0.0-1.0 or HIGH/MEDIUM/LOW]
    evidence_class: [VALIDATED/INFERRED/UNKNOWN]

  [Repeat for all voting members]

# DISSENT HANDLING
dissent:
  present: [true/false]
  dissenting_members: [List of names]
  dissent_rationale: [String or evidence_id]
  resolution: [human_override/consensus_revised/decision_held]

# EVIDENCE SUMMARY
evidence_summary:
  validated: [List of evidence IDs with HIGH confidence]
  inferred: [List of evidence IDs with MEDIUM confidence]
  unknown: [List of critical axes with UNKNOWN state]
  evidence_sufficiency: [sufficient/conditional/insufficient]

# OVERRIDE TRACKING
override:
  used: [true/false]
  override_type: [guardian_advice_ignored/unknown_gate_override/gd_violation_override]
  reason: [Required if used=true]
  justification_ref: [Evidence or rationale document]
  logged_date: [ISO timestamp]

# HASH CHAIN (Tamper-Evident Trail)
hash_chain:
  ceib_hash: [sha256 of CEIB or null]
  context_brief_hash: [sha256 of Context Brief]
  build_hash: [sha256 of build artefact bundle or null if not built yet]
  validation_hash: [sha256 of validation report or null if not validated yet]
  this_decision_hash: [sha256 of this Decision Record]

# METADATA
created_date: [ISO timestamp]
created_by_engine: [Engine name + version]
reviewed_by_validator: [true/false]
validator_sign_off_date: [ISO timestamp or null]

# LOOKBACK PERIOD (if applicable)
lookback_period:
  start_date: [ISO timestamp]
  end_date: [ISO timestamp]
  justification: [Why this period chosen]

# DECISION OUTCOMES (per terminal state)

# IF DECISION = GO:
go_conditions:
  quality_score: [0-100]
  critical_issues: 0
  constitutional_compliance: [X/8 standards met]
  next_step: [String - e.g., "Proceed to Build"]

# IF DECISION = HOLD:
hold_conditions:
  blocker: [What prevents progression]
  required_input: [What's needed]
  source: [Who provides it]
  resume_trigger: [Condition to resume]

# IF DECISION = FIX:
fix_conditions:
  issues:
    - issue_id: [String]
      description: [Specific problem]
      resolution: [Required correction]
      time_estimate: [Minutes or hours]
  total_fix_time: [Sum estimate]
  return_to_phase: [Which phase to return after fixes]

# IF DECISION = REJECT:
reject_conditions:
  blocker: [Fundamental impossibility]
  impact: [Why this prevents proceeding]
  resolution_path: [What must change fundamentally]
  options: [List of alternatives]

---

**END DECISION RECORD**
```

### Usage Rules
- **Immutable once signed** by human
- Hash chain **mandatory** for tamper detection
- Evidence summary **must classify all evidence** (no unlabeled claims)
- Override tracking **mandatory** if any override occurred (counts toward GD-0001 threshold)

---

## 5. ECOSYSTEM IMPACT DISCLOSURE TEMPLATE (NEW v1.1)

### Purpose
Descriptive report of ecosystem-level changes for optional EGE consideration.

### Verbatim Template

```markdown
# ECOSYSTEM IMPACT DISCLOSURE

---

## METADATA

disclosure_id: EID-[UUID]
validation_id: [Validation Report ID]
subject: [Engine name + version]
created_date: [ISO timestamp]
created_by: KS Engine Validate v1.0

---

## 1. OBSERVATIONS (Factual Only)

### Observation 1: [Title]
**Label:** OBSERVATION
**Description:** [Factual statement about what changed]
**Scope:** [LOCAL/MULTI_ENGINE/ECOSYSTEM]
**Evidence:** [Reference to validation findings]

### Observation 2: [Title]
**Label:** OBSERVATION
**Description:** [Factual statement]
**Scope:** [LOCAL/MULTI_ENGINE/ECOSYSTEM]
**Evidence:** [Reference]

[Repeat as needed]

---

## 2. PATTERNS (Recurring Themes)

### Pattern 1: [Title]
**Label:** PATTERN
**Description:** [Recurring theme across ≥2 instances in 90 days]
**Frequency:** [X instances in Y days]
**Affected engines:** [List]
**Evidence:** [References to prior validations/reports]

### Pattern 2: [Title]
**Label:** PATTERN
**Description:** [Recurring theme]
**Frequency:** [X instances in Y days]
**Affected engines:** [List]
**Evidence:** [References]

[Repeat as needed]

---

## 3. RISKS (Potential Negative Impacts)

### Risk 1: [Title]
**Label:** RISK
**Description:** [Potential negative impact - NO severity ratings]
**Trigger:** [What would activate this risk]
**Affected components:** [List]
**Mitigation status:** [MITIGATED/UNMITIGATED/PARTIAL]

### Risk 2: [Title]
**Label:** RISK
**Description:** [Potential negative impact]
**Trigger:** [What would activate this risk]
**Affected components:** [List]
**Mitigation status:** [MITIGATED/UNMITIGATED/PARTIAL]

[Repeat as needed]

---

## 4. OPPORTUNITIES (Potential Positive Impacts)

### Opportunity 1: [Title]
**Label:** OPPORTUNITY
**Description:** [Potential positive impact - NO recommendations]
**Enabler:** [What enables this opportunity]
**Affected components:** [List]
**Adoption pathway:** [Descriptive only, not prescriptive]

### Opportunity 2: [Title]
**Label:** OPPORTUNITY
**Description:** [Potential positive impact]
**Enabler:** [What enables this opportunity]
**Affected components:** [List]
**Adoption pathway:** [Descriptive only]

[Repeat as needed]

---

## 5. EGE ESCALATION FLAGS (If Applicable)

### Flag 1: [Trigger Type]

⚠️ **EGE ESCALATION FLAG**

**Trigger:** [Override abuse/Constitutional drift/Cross-engine pattern/Novel architecture]

**Observation:** [Specific factual description]

**This may warrant EGE consideration for:**
- [Potential governance action 1]
- [Potential governance action 2]

**Human decision required:**
- [ESCALATE] Hand to EGE for governance review
- [DEFER] Log concern, address in quarterly review
- [DISMISS] Accept pattern as acceptable within current governance

**Justification required if DEFER or DISMISS.**

[Repeat if multiple flags]

---

## HARD BOUNDARIES (ENFORCED)

This Ecosystem Impact Disclosure is **descriptive only**:

✗ NO recommendations ("should", "must", "recommend")
✗ NO severity ratings (no "HIGH/MEDIUM/LOW risk")
✗ NO mandatory actions
✗ NO verdict changes

Human authority preserved. EGE escalation is optional, human-mediated.

---

## METADATA

created_date: [ISO timestamp]
validated_by: KS Engine Validate v1.0
human_review_required: [true/false]
escalation_flags: [count]

---

**END ECOSYSTEM IMPACT DISCLOSURE**
```

### Usage Rules
- **Descriptive only** - no recommendations or prescriptive language
- Labels **mandatory** (OBSERVATION/PATTERN/RISK/OPPORTUNITY)
- Severity ratings **prohibited** (violates descriptive-only boundary)
- EGE escalation flags **do NOT change Validator verdict** (verdict issued in Phase 4, disclosure in Phase 7)
- Human **always mediates** escalation (Validate cannot open EGE session autonomously)

---

## 6. ASSURANCE PACK MANIFEST TEMPLATE (NEW v1.1)

### Purpose
Compilation of 9 decision defence components for audit-ready assurance.

### Verbatim Template

```yaml
# ASSURANCE PACK MANIFEST v1.0

pack_id: AP-[UUID]
pack_name: [Engine Name] v[Version] - [Build/Rebuild] Assurance Pack
pack_type: [build/rebuild/validation/ecosystem_review]

# GENERATION METADATA
generated_date: [ISO timestamp]
generated_by_engine: KS Engine Validate v1.0
ecosystem_version: KS v1.0
human_sign_off: [Human name]
sign_off_date: [ISO timestamp]

# CORE ARTEFACTS (9 Required Components)

## 1. CEIB
ceib:
  file_ref: [Path to CEIB file]
  ceib_id: [UUID]
  hash: [sha256]
  status: [active/superseded]

## 2. CONTEXT BRIEF
context_brief:
  file_ref: [Path to Context Brief]
  context_type: [BUILD/REBUILD]
  hash: [sha256]

## 3. DECISION RECORD
decision_record:
  file_ref: [Path to Decision Record]
  decision_id: [UUID]
  decision: [GO/HOLD/FIX/REJECT]
  hash: [sha256]

## 4. VALIDATION REPORT
validation_report:
  file_ref: [Path to Validation Report]
  overall_quality_score: [0-100]
  critical_issues: [count]
  validator_sign_off: [true/false]
  hash: [sha256]

## 5. EVIDENCE CLASSIFICATION
evidence_classification:
  validated_count: [integer]
  inferred_count: [integer]
  unknown_count: [integer]
  evidence_sufficiency: [sufficient/conditional/insufficient]
  critical_unknowns: [List of UNKNOWN states on critical axes]

## 6. OVERRIDE LOG
override_log:
  override_count: [integer]
  overrides:
    - override_id: [String]
      override_type: [guardian_advice_ignored/unknown_gate_override/gd_violation_override]
      reason: [String]
      justification_ref: [File or evidence ID]
      date: [ISO timestamp]
  
  abuse_detection:
    threshold_exceeded: [true/false]
    pattern_detected: [String or null]
    human_review_required: [true/false]

## 7. HASH MANIFEST (Tamper-Evident Chain)
hash_manifest:
  ceib_hash: [sha256]
  context_brief_hash: [sha256]
  build_artefact_hash: [sha256]
  validation_report_hash: [sha256]
  decision_record_hash: [sha256]
  assurance_pack_hash: [sha256 of this manifest]
  
  chain_integrity: [verified/broken]
  broken_link: [Which hash failed verification, or null]

## 8. REGRESSION STATUS
regression_status:
  golden_scenarios_run: [count]
  golden_scenarios_passed: [count]
  golden_scenarios_failed: [count]
  
  failure_details:
    - scenario_id: [String]
      failure_type: [critical/major/minor]
      investigation_status: [pending/resolved/accepted]
  
  regression_harness_version: [String]

## 9. LOOKBACK PERIOD STATEMENT
lookback_period:
  start_date: [ISO timestamp]
  end_date: [ISO timestamp]
  duration_days: [integer]
  justification: |
    [Why this lookback period chosen.
     Example: "90 days covers 1 full release cycle + governance review."]
  
  period_adequacy: [adequate/insufficient]
  adequacy_rationale: [String or null]

# SUPPLEMENTARY ARTEFACTS (Optional)

## Intelligence Archive (if applicable)
intelligence_archive:
  present: [true/false]
  intelligence_ids: [List of Intelligence Label UUIDs]
  archive_location: [File path]

## Memory Contracts (if applicable)
memory_contracts:
  present: [true/false]
  memory_ids: [List of Memory Contract UUIDs]
  cross_session_count: [integer]
  cross_engine_count: [integer]

## Governance Directives Applied
governance_directives:
  present: [true/false]
  gd_ids: [List of GD-xxxx identifiers]
  compliance_status:
    - gd_id: [String]
      compliant: [true/false]
      notes: [String or null]

## Ecosystem Intelligence Notes Referenced
eins_referenced:
  present: [true/false]
  ein_ids: [List of EIN-xxxx identifiers]
  adoption_status: [adopted/rejected/proposed]

# AUDIT TRAIL
audit_trail:
  - event: [String]
    timestamp: [ISO timestamp]
    actor: [human/engine name]
    action: [created/modified/approved/rejected]

# REPRODUCIBILITY VERIFICATION
reproducibility:
  can_independent_reviewer_reproduce: [true/false]
  missing_artefacts: [List or null]
  reproduction_blockers: [List or null]
  
  reproduction_instructions: |
    [Step-by-step instructions for independent reviewer to reproduce 
     governance reasoning from this Assurance Pack.]

# ASSURANCE LEVEL DECLARATION
assurance_level:
  sa_aim_level: [1/2/3/4/5]
  tier_achieved: [4.0-4.9]
  production_ready: [true/false]
  production_readiness_blockers: [List or null]

# EXPORT METADATA
export_format: [single_bundle/multi_file]
compression: [true/false]
encryption: [true/false]
file_size_mb: [float]

---

**END ASSURANCE PACK MANIFEST**
```

### Usage Rules
- **Auto-compiled by Validate** at build completion (Phase 5)
- All 9 core components **mandatory** (missing component = incomplete pack)
- Hash chain integrity **must be verified** before GO verdict
- Supplementary artefacts **optional** (include if applicable)
- Reproducibility verification **mandatory** (Tier 4.8-4.9 requirement)

---

## 7. VALIDATION REPORT FORMAT (TIER 4.9)

### Purpose
Epistemic assurance output with lens scores, evidence classification, UNKNOWN gates, variance analysis.

### Template Structure

```markdown
# VALIDATION REPORT

---

## METADATA

report_id: VR-[UUID]
subject: [Engine name + version]
validated_by: KS Engine Validate v1.0
validation_date: [ISO timestamp]
snapshot_hash: [Git commit SHA]

---

## PHASE 1: LENS SCORING

### Lenses Applied: [count]

[For each lens:]

#### [Lens Name] (Weight: [X.X if weighted])

**Score:** [0-100]
**Confidence:** [HIGH/MEDIUM/LOW or %]
**Evidence Class:** [VALIDATED/INFERRED/UNKNOWN]

**Assessment:**
[1-2 sentence evaluation]

**Rationale:**
[Evidence supporting score]

**Issues Identified:** [count]
- [Issue 1 if any]
- [Issue 2 if any]

---

## PHASE 2: CRITICAL ISSUES

**Critical Issues Identified:** [count]

[For each critical issue:]

### Critical Issue [N]: [Title]

**Type:** [constitutional_violation/ceib_conflict/gd_violation/tier5_autonomy]
**Severity:** CRITICAL (blocks GO)
**Description:** [Specific problem]
**Evidence:** [Reference]
**Resolution Required:** [What must change]

---

## PHASE 3: UNKNOWN GATE CHECK

**Critical Axes Evaluated:** 4

| Critical Axis | Confidence | Status |
|---------------|------------|--------|
| Architecture Principles | [VALIDATED/INFERRED/UNKNOWN] | [PASS/BLOCKED] |
| Constitutional Compliance | [VALIDATED/INFERRED/UNKNOWN] | [PASS/BLOCKED] |
| Error Handling | [VALIDATED/INFERRED/UNKNOWN] | [PASS/BLOCKED] |
| CEIB Alignment | [VALIDATED/INFERRED/UNKNOWN] | [PASS/BLOCKED] |

**UNKNOWN Hard Gate:** [TRIGGERED/NOT_TRIGGERED]

**If TRIGGERED:**
- Blocked axes: [List]
- Human override available: YES (logged, counts toward GD-0001 threshold)
- Override justification required

---

## PHASE 4: VALIDATOR VERDICT

**Verdict:** [GO/HOLD/FIX/REJECT/BLOCKED]

**Aggregate Score:** [0-100]
**Overall Confidence:** [HIGH/MEDIUM/LOW or %]

**Decision Factors:**
- Lens scores: [Summary]
- Critical issues: [count]
- UNKNOWN gate: [TRIGGERED/NOT_TRIGGERED]
- Evidence sufficiency: [sufficient/conditional/insufficient]

**Rationale:**
[1-2 paragraphs explaining verdict]

**Next Steps:** [Specific actions based on verdict]

---

## PHASE 5: ASSURANCE PACK

**Assurance Pack ID:** AP-[UUID]
**Components:** 9/9 complete
**Hash Chain Integrity:** [VERIFIED/BROKEN]
**Production Ready:** [true/false]

[See Assurance Pack Manifest for full details]

---

## PHASE 6: OPTIONAL CAPABILITIES

### Stress Replay (if executed)
**Status:** [EXECUTED/NOT_EXECUTED/NOT_APPLICABLE]
**Calibration:** [OVER_CONFIDENT/UNDER_CONFIDENT/WELL_CALIBRATED]
**Confidence Delta:** [±X%]
[See Stress Replay Report for full details]

### Variance Analysis (if executed)
**Status:** [EXECUTED/NOT_EXECUTED/NOT_APPLICABLE]
**Confidence Drift:** [±X% over 90 days]
**Alerts Triggered:** [count]
[See Confidence Calibration Report for full details]

### Override Abuse Detection
**Override Count (90 days):** [X]
**Threshold Status:** [BELOW/AT/EXCEEDED per GD-0001]
**EGE Review Recommended:** [YES/NO]

---

## PHASE 7: ECOSYSTEM IMPACT DISCLOSURE

**Ecosystem Impact Disclosure ID:** EID-[UUID]
**Observations:** [count]
**Patterns:** [count]
**Risks:** [count]
**Opportunities:** [count]
**EGE Escalation Flags:** [count]

[See Ecosystem Impact Disclosure for full details]

---

## PHASE 8: EGE ESCALATION CHECK

**Escalation Recommended:** [YES/NO]
**Trigger:** [Override abuse/Constitutional drift/Cross-engine pattern/Novel architecture or N/A]
**Human Decision Required:** [ESCALATE/DEFER/DISMISS]

---

## PHASE 9: HUMAN DECISION

**Human Name:** [Name]
**Decision:** [ACCEPT_VERDICT/OVERRIDE_UNKNOWN/ESCALATE_TO_EGE/REJECT]
**Justification:** [If override or rejection]
**Sign-Off Date:** [ISO timestamp]

**Confirmation Statement:**
"I confirm the validation protocol was followed and I accept responsibility for this decision."

---

## METADATA

created_date: [ISO timestamp]
validator_confidence: [0-100]%
tier_achieved: [4.0-4.9]
sa_aim_level: [1-5]

---

**END VALIDATION REPORT**
```

### Usage Rules
- **All 9 phases executed** (some optional capabilities may be skipped)
- UNKNOWN gate **blocks GO if triggered** on critical axes (human override available, logged)
- Ecosystem Impact Disclosure **generated regardless of verdict** (Phase 7 always executes)
- Human sign-off **mandatory** before artefacts promoted to GitHub

---

## METADATA

**Document Type:** Shared Output Templates
**Category:** Template (Verbatim Constraints)
**Version:** 1.1
**Created:** January 2026
**Upgraded From:** v1.0
**Status:** Production Ready
**Authority:** EGE (governance) + Human (approval + commits)

**Key Changes v1.0 → v1.1:**
- Added Ecosystem Impact Disclosure Template
- Added Assurance Pack Manifest Template
- Added Validation Report Format (Tier 4.9)
- Enhanced Context Brief templates (BUILD/REBUILD) with snapshot_hash
- Enhanced Decision Record with evidence_sufficiency field
- All templates now include verbatim usage rules

---

**END SHARED OUTPUT TEMPLATES v1.1**
