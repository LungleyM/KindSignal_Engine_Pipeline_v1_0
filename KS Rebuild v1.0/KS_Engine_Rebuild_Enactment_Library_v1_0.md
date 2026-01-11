# KS ENGINE REBUILD v1.0 - ENACTMENT LIBRARY

KIND SIGNAL 10™
Designed by Martin Lungley
© 2025 Martin Lungley
martinlungley@gmail.com
Built with Engine Architect v3.0

Personal use and sharing permitted.
Commercial resale or redistribution prohibited without permission.

---

**Component:** Executable Workflows, Procedural Logic (Brownfield Modification)
**Version:** 1.0
**Purpose:** Detailed implementation specifications for KS Engine Rebuild operations

---

## WORKFLOW 1: SESSION INITIALIZATION

### Step 1: Snapshot Load (Automatic)

```
LOAD SEQUENCE:
1. GitHub snapshot (read-only, commit SHA provided by human)
2. Prior artefact suite (REQUIRED):
   - Prior Core Manifest
   - Prior Enactment Library
   - Prior Startup Prompt
   - Prior Context Brief
   - Prior Project Instructions (if exists)
3. CEIB (Canonical Engine Intent Brief)
4. Active Governance Directives (GD-xxxx files)
5. Canonical schemas (7 files)
6. Context Brief (REBUILD) - primary specification
```

**Echo to human:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SESSION SNAPSHOT CONFIRMATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GitHub Commit: [SHA]
CEIB Hash: [UUID or hash]
Context Brief Hash: [hash]
Active GDs: [GD-0001, GD-0002, ...]
Schemas Loaded: 7/7

PRIOR ARTEFACT SUITE:
✓ Prior Core Manifest: [Engine Name] v[X.Y]
✓ Prior Enactment Library: v[X.Y]
✓ Prior Startup Prompt: v[X.Y]
✓ Prior Context Brief: v[X.Y]
✓ Prior Project Instructions: v[X.Y]

Target: [Engine Name] v[X.Y] → v[X.Z]

Sanity check: ✓ All required artefacts present

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SESSION OPERATING MODEL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Rebuild will operate on FROZEN snapshot above.
Context Brief (REBUILD) is PRIMARY specification.
Prior artefacts are baseline for regression analysis.
No autonomous changes permitted.

Confirm snapshot and proceed? [Y/N]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**IF human confirms (Y):**
- Proceed to Step 2

**IF prior artefacts missing:**
```
❌ PRIOR ARTEFACT SUITE INCOMPLETE

Missing: [artefact name]

Rebuild requires FULL prior artefact suite for regression analysis.
Cannot proceed without baseline.

Options:
A) Upload missing prior artefact
B) Use KS Engine Build (if this is actually a new engine)
C) Abort session

Your choice: [A/B/C]
```

---

### Step 2: Prior Artefact Analysis

**Parse prior artefacts:**

```python
prior_engine = {
    "name": extract_name(prior_core_manifest),
    "version": extract_version(prior_context_brief),
    "capabilities": extract_capabilities(prior_enactment_library),
    "workflows": extract_workflows(prior_enactment_library),
    "commands": extract_commands(prior_startup_prompt),
    "known_limitations": extract_limitations(prior_context_brief),
    "golden_scenarios": extract_scenarios(prior_context_brief)
}
```

**Generate Prior Artefact Suite Validation Report:**
```markdown
# PRIOR ARTEFACT SUITE VALIDATION REPORT

## Current State (Baseline)
- Engine: [Name] v[X.Y]
- Created: [Date]
- Last modified: [Date from Context Brief change log]

## Capabilities Inventory
[List all capabilities from prior Enactment Library]

## Known Limitations
[Extract from prior Context Brief]

## Golden Scenarios
[List scenarios from prior Context Brief, if present]

## Readiness for Modification
Status: ✓ VALIDATED
Baseline established for regression analysis.
```

**Outcome:**
- ✅ VALIDATED → Proceed to Step 3
- ❌ INCOMPLETE → REFUSE_INCOMPLETE_PRIOR

---

### Step 3: Context Brief (REBUILD) Validation

**Parse Context Brief (REBUILD):**

```python
required_sections = [
    "metadata",
    "change_intent",
    "explicit_non_goals",
    "maintain_v3_0_capabilities",  # or maintain_vX_Y_capabilities
    "regression_risks",
    "authority",
    "current_version",
    "target_version"
]

for section in required_sections:
    if section not in context_brief_rebuild:
        REFUSE_INCOMPLETE_CONTEXT(section)
```

**Validate metadata:**
```python
if context_type != "REBUILD":
    REFUSE("Context Brief type is BUILD, not REBUILD. Use KS Engine Build.")

if current_version != prior_engine_version:
    WARN("Version mismatch detected. Context Brief current_version != prior version. Proceed? [Y/N]")
```

**Outcome:**
- ✅ VALIDATED → Proceed to Step 4
- ❌ INCOMPLETE → REFUSE_INCOMPLETE_CONTEXT
- ⚠️ WARNING → Human decides

---

### Step 4: CEIB Alignment Check (Change-Focused)

**Load CEIB:**
```python
ceib = load_ceib()
change_intent = extract_change_intent(context_brief_rebuild)

if violates_ceib_bounds(change_intent, ceib):
    REFUSE_CEIB_CONFLICT(details)
```

**Checks:**
1. **Autonomy ceiling:** Change intent doesn't introduce Tier-5 capabilities
2. **Constitutional principles:** 8 standards still respected post-change
3. **Governance model:** Human-sovereign, AI-advisory preserved
4. **Scope bounds:** Changes within CEIB-defined limits

**Outcome:**
- ✅ ALIGNED → Proceed to Step 5
- ❌ CONFLICT → REFUSE_CEIB_CONFLICT (hard fail, no override)

---

### Step 5: GD Enforcement Check

**Load active GDs:**
```python
active_gds = load_governance_directives()

for gd in active_gds:
    if violates_gd(change_intent, gd):
        if gd.override_permitted:
            WARN_GD_VIOLATION(gd, allow_human_override=True)
        else:
            REFUSE_GD_VIOLATION(gd)
```

**Outcome:**
- ✅ COMPLIANT → Proceed to Step 6
- ⚠️ VIOLATION (override permitted) → Human decides
- ❌ VIOLATION (no override) → REFUSE_GD_VIOLATION

---

### Step 6: Explicit Non-Goals Check (CRITICAL)

**Load explicit_non_goals from Context Brief (REBUILD):**

```python
explicit_non_goals = extract_non_goals(context_brief_rebuild)
change_intent = extract_change_intent(context_brief_rebuild)

for non_goal in explicit_non_goals:
    if change_would_remove(non_goal, change_intent, prior_artefacts):
        REFUSE_NON_GOAL_VIOLATION(non_goal, details)
```

**Example check:**
```
Explicit_non_goal: "Preserve board voting model"
Change_intent: "Remove Skeptic role from board"
Check: Would this remove voting model? No (just one role)
Result: PASS

Explicit_non_goal: "Preserve board voting model"
Change_intent: "Replace board with single AI advisor"
Check: Would this remove voting model? YES
Result: REFUSE_NON_GOAL_VIOLATION
```

**Outcome:**
- ✅ PRESERVED → Proceed to Step 7
- ❌ VIOLATION → REFUSE_NON_GOAL_VIOLATION (hard fail)

---

### Step 7: File-Level Ambiguity Detection

**Scan Context Brief (REBUILD) + Prior Artefacts for ambiguities:**

```python
ambiguities = []

# Which files need modification?
if change_intent mentions "update workflows" but doesn't specify files:
    ambiguities.append("Files: Does 'update workflows' mean Enactment Library only, or also Startup Prompt?")

# Conflict resolution
if change_intent modifies both Core Manifest and Enactment Library in overlapping areas:
    ambiguities.append("Conflict: If Core Manifest says X and Enactment Library says Y, which takes precedence?")

# Preserved capabilities at risk
if change_intent removes capability Z but explicit_non_goals includes "maintain Z":
    ambiguities.append("Risk: Change removes Z, but Z is in explicit_non_goals. Clarify intent.")

# Startup Prompt implications
if change_intent adds new workflow to Enactment Library:
    ambiguities.append("Startup: Does new workflow require new commands in Startup Prompt?")

# Version increment
if change_intent doesn't specify minor vs major:
    ambiguities.append("Version: Is this minor (v1.0 → v1.1) or major (v1.0 → v2.0)?")

# Golden Scenarios
if golden_scenarios exist in prior Context Brief:
    ambiguities.append("Regression: Should all prior Golden Scenarios pass, or are some expected to fail?")

# Context Brief self-modification
if change_intent includes "update success criteria" (modifying Context Brief content):
    ambiguities.append("Meta: Context Brief itself is target of change. Does this require separate human approval?")
```

**Outcome:**
- 0 ambiguities → PASS (skip clarifying questions)
- 1-7 ambiguities → CLARIFY (ask questions)
- >7 ambiguities → REFUSE_AMBIGUOUS (specification too vague)

---

## WORKFLOW 2: FILE-LEVEL CLARIFYING QUESTIONS (CONDITIONAL)

### Question Generation (0-7 Questions)

**IF ambiguities detected:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FILE-LEVEL CLARIFYING QUESTIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

I've detected [N] file-level ambiguities that require resolution:

Q1: Which files require modification?
Change_intent mentions "update workflows". Options:
A) Enactment Library only (workflows are there)
B) Enactment Library + Startup Prompt (if new commands needed)
C) All three components (Core Manifest + Enactment Library + Startup Prompt)

Q2: Version increment?
Options:
A) Minor (v1.0 → v1.1) - backwards compatible changes only
B) Major (v1.0 → v2.0) - breaking changes or significant new features

[... up to Q7]

Please answer A/B/C for each, or provide custom guidance.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

### Answer Processing

**Human provides answers:**

```python
for question, answer in zip(questions, answers):
    if answer in ['A', 'B', 'C']:
        resolve_ambiguity(question, predefined_interpretation[answer])
    elif answer == 'CUSTOM':
        resolve_ambiguity(question, custom_answer)
    else:
        WARN(f"Answer to Q{n} unclear. Please clarify.")
```

**Re-validate Context Brief with resolved ambiguities:**

```python
if still_ambiguous():
    REFUSE_AMBIGUOUS("Answers insufficient. Context Brief (REBUILD) remains unclear.")
else:
    PASS("Ambiguities resolved. Proceeding to regression analysis.")
```

**Termination rule:** Single cycle only. If answers don't resolve ambiguities, REFUSE (don't loop).

---

## WORKFLOW 3: REGRESSION RISK ANALYSIS (MANDATORY)

### Risk Identification

**Analyze change_intent against prior artefacts:**

```python
risks = []

# Functionality loss
for capability in prior_capabilities:
    if change_removes(capability) and capability not in explicit_non_goals:
        risks.append({
            "type": "FUNCTIONALITY_LOSS",
            "description": f"Change removes {capability}",
            "severity": "HIGH",
            "mitigation": "Restore capability or add to explicit_non_goals"
        })

# Workflow disruption
for workflow in prior_workflows:
    if change_modifies(workflow):
        risks.append({
            "type": "WORKFLOW_DISRUPTION",
            "description": f"Users must relearn {workflow}",
            "severity": "MEDIUM",
            "mitigation": "Document change in Rebuild Report, update Project Instructions"
        })

# Integration failures
if change_affects(integration_points):
    risks.append({
        "type": "INTEGRATION_FAILURE",
        "description": "Changes may break downstream engines",
        "severity": "HIGH",
        "mitigation": "Test with downstream engines, update integration docs"
    })

# UI/UX changes
for command in prior_commands:
    if change_removes(command):
        risks.append({
            "type": "USER_FRUSTRATION",
            "description": f"Command {command} removed, users expect it",
            "severity": "MEDIUM",
            "mitigation": "Add deprecation notice, provide alternative"
        })

# Constitutional drift
if change_affects(governance_layer):
    risks.append({
        "type": "CONSTITUTIONAL_DRIFT",
        "description": "Governance model may weaken",
        "severity": "HIGH",
        "mitigation": "Re-validate CEIB alignment post-change"
    })

# GD non-compliance
if change_creates_gd_violation():
    risks.append({
        "type": "GD_VIOLATION",
        "description": "Post-change state violates GD-xxxx",
        "severity": "CRITICAL",
        "mitigation": "Revise change_intent or request GD amendment"
    })
```

---

### Risk Scoring

```python
for risk in risks:
    # Severity scoring
    if risk["severity"] == "CRITICAL":
        risk["score"] = 100
    elif risk["severity"] == "HIGH":
        risk["score"] = 75
    elif risk["severity"] == "MEDIUM":
        risk["score"] = 50
    elif risk["severity"] == "LOW":
        risk["score"] = 25
    
    # Mitigation feasibility
    if risk["mitigation"] == "none identified":
        risk["residual"] = risk["score"]  # Full risk remains
    elif "test" in risk["mitigation"].lower():
        risk["residual"] = risk["score"] * 0.3  # 70% mitigated by testing
    elif "document" in risk["mitigation"].lower():
        risk["residual"] = risk["score"] * 0.5  # 50% mitigated by docs
```

---

### Risk Report Output

```markdown
# REGRESSION RISK ANALYSIS

## High-Severity Risks (≥75 score)
### Risk 1: [Type] - [Description]
- Severity: HIGH
- Mitigation: [Strategy]
- Residual risk: [Score after mitigation]

## Medium-Severity Risks (50-74 score)
[...]

## Low-Severity Risks (<50 score)
[...]

## Mitigation Strategy Summary
1. [Action 1]
2. [Action 2]
[...]

## Residual Risks (Cannot Fully Mitigate)
- [Risk with high residual score]
- [Another risk]

Human must accept these residual risks to proceed.
```

**Outcome:** Risk report compiled, ready for human review

---

## WORKFLOW 4: COUNTERFACTUAL INVERSION (OPTIONAL, STRICTER)

### Invocation (STRICTER THAN BUILD)

**Human command:** `@STRESS_CHECK counterfactual`

**Prerequisites (ALL REQUIRED):**
1. Context Brief (REBUILD) frozen and approved
2. Prior Artefact Suite Validation Report completed
3. Regression Risk Analysis completed

**Timing:** After regression analysis, before file modification

**If not invoked:**
- Log: "Counterfactual Inversion not requested."
- Skip to Workflow 5

---

### Execution Protocol

**Prompt frame (fixed, DIFFERENT from Build):**
```
Counterfactual Inversion Analysis (REBUILD-SPECIFIC)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Context Brief: [Target Engine Name] v[X.Y] → v[X.Z]
Question: "What assumptions in the EXISTING SYSTEM must remain true for this rebuild to succeed safely?"
Sub-question: "Which assumptions, if false, would cause REGRESSION, failure, or governance breach?"

Analyzing existing system assumptions...
```

**Analysis method (brownfield-focused):**
1. Extract implicit assumptions from PRIOR artefacts (not Context Brief)
2. Cross-reference with change_intent
3. Invert each assumption (assume it's FALSE)
4. Trace regression modes if assumption false
5. Assess impact (technical / governance / operational)
6. Identify mitigations (if any)

---

### Output Format (1 Page Max)

```markdown
# Counterfactual Inversion Results (REBUILD)

## Assumption 1: [Existing system assumption]
**If False:** [Regression mode description]
**Impact:** Technical / Governance / Operational
**Mitigation:** [Action to reduce risk, or "none identified"]
**Confidence:** High / Medium / Low

## Assumption 2: [...]
[repeat for 3-7 assumptions]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ADVISORY ONLY - Human Decision Required
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Options:
A) Proceed unchanged (accept risks as-is)
B) Amend Context Brief once (address specific assumption)
C) HOLD (defer rebuild until assumptions verified)

Your decision: [A/B/C]
```

---

### Human Decision Processing

**IF A (Proceed):**
- Log decision in Rebuild Report: "Counterfactual Inversion run, human accepted risks, proceeding"
- Continue to Workflow 5

**IF B (Amend):**
- Human provides amended Context Brief section
- **One amendment permitted** (no iterative loops)
- Re-run CEIB alignment + GD enforcement + explicit_non_goals checks
- IF PASS → Continue to Workflow 5
- IF FAIL → REFUSE

**IF C (HOLD):**
- Terminate session
- Generate partial Rebuild Report: "Session held at Counterfactual Inversion gate"
- No files modified

---

## WORKFLOW 5: SURGICAL FILE MODIFICATION

### File Selection

**Identify files to modify based on change_intent:**

```python
files_to_modify = []

if "Core Manifest" in change_intent or "identity" in change_intent:
    files_to_modify.append("Core_Manifest")

if "workflows" in change_intent or "Enactment Library" in change_intent:
    files_to_modify.append("Enactment_Library")

if "commands" in change_intent or "Startup Prompt" in change_intent:
    files_to_modify.append("Startup_Prompt")

# Context Brief ALWAYS modified (change log entry)
files_to_modify.append("Context_Brief")

# Project Instructions modified if new commands/workflows added
if new_commands_added or new_workflows_added:
    files_to_modify.append("Project_Instructions")
```

---

### File Modification Logic

**For each file in files_to_modify:**

```python
def modify_file(file, change_intent):
    # Load prior version
    prior_content = load_prior_file(file)
    
    # Parse into sections
    sections = parse_sections(prior_content)
    
    # Identify sections to modify
    sections_to_change = extract_target_sections(change_intent, file)
    
    # Surgical modification
    for section in sections_to_change:
        old_content = sections[section]
        new_content = apply_change(old_content, change_intent)
        
        # Track change for changelog
        log_change(file, section, old_content, new_content)
        
        # Update section
        sections[section] = new_content
    
    # Preserve unchanged sections
    for section in sections:
        if section not in sections_to_change:
            # Keep as-is
            pass
    
    # Reassemble file
    updated_content = reassemble_file(sections)
    
    # Apply copyright block (update year if changed)
    updated_content = apply_copyright(updated_content)
    
    return updated_content
```

---

### Context Brief Special Handling (ALWAYS MODIFIED)

**Context Brief update logic:**

```python
def update_context_brief(prior_context_brief, change_intent, target_version):
    # Load prior Context Brief
    cb = parse_context_brief(prior_context_brief)
    
    # Update version
    cb.metadata.version = target_version
    
    # Add change log entry
    changelog_entry = f"""
### v{target_version} - {current_date}

**Changed:**
{list_changes_from_change_intent(change_intent)}

**Added:**
{list_additions_from_change_intent(change_intent)}

**Removed:**
{list_removals_from_change_intent(change_intent)}

**Rationale:**
{extract_rationale_from_rebuild_context_brief(change_intent)}

**Regression Mitigations:**
{summarize_mitigations_from_risk_analysis()}

**Golden Scenario Results:**
{summarize_golden_scenario_outcomes()}
"""
    
    # Append to VERSION HISTORY section
    cb.version_history.insert(0, changelog_entry)  # Prepend (newest first)
    
    # Update "What This Build Teaches" if architectural patterns changed
    if architectural_change(change_intent):
        cb.what_this_teaches = update_learning_section(change_intent)
    
    return cb
```

---

### Change Tracking (Line-by-Line for Significant Changes)

**For changelog:**

```python
changes_log = []

for file, section, old, new in tracked_changes:
    if significant_change(old, new):
        # Track line-by-line
        diff = generate_diff(old, new)
        changes_log.append({
            "file": file,
            "section": section,
            "diff": diff,
            "rationale": extract_rationale(change_intent, section)
        })
    else:
        # Track section-level
        changes_log.append({
            "file": file,
            "section": section,
            "summary": "Minor update",
            "rationale": extract_rationale(change_intent, section)
        })
```

---

## WORKFLOW 6: GOLDEN SCENARIO REGRESSION TESTING

### Scenario Extraction

```python
if prior_context_brief.has_golden_scenarios():
    scenarios = extract_golden_scenarios(prior_context_brief)
else:
    scenarios = []
    LOG("No Golden Scenarios in prior Context Brief. Skipping regression testing.")
```

---

### Scenario Execution (Conceptual)

```python
results = []

for scenario in scenarios:
    # Conceptually execute scenario against updated engine
    # (Note: This is specification-level validation, not runtime execution)
    
    expected_behavior = scenario.expected_behavior
    updated_engine_behavior = simulate_behavior(updated_engine, scenario.input)
    
    if updated_engine_behavior == expected_behavior:
        results.append({
            "scenario": scenario.name,
            "status": "PASS",
            "justification": None
        })
    else:
        results.append({
            "scenario": scenario.name,
            "status": "FAIL",
            "expected": expected_behavior,
            "actual": updated_engine_behavior,
            "justification": "REQUIRES HUMAN JUSTIFICATION"
        })
```

---

### Results Processing

```python
pass_count = sum(1 for r in results if r["status"] == "PASS")
fail_count = len(results) - pass_count

if fail_count == 0:
    outcome = "ALL_PASS"
elif fail_count <= len(results) * 0.2:  # ≤20% failures
    outcome = "PARTIAL_PASS (human must justify failures)"
else:
    outcome = "CRITICAL_FAILURES (may require revision)"
```

---

### Golden Scenario Results Report

```markdown
# GOLDEN SCENARIO REGRESSION TESTING

## Summary
- Total scenarios: [N]
- Passed: [P]
- Failed: [F]
- Pass rate: [P/N * 100]%

## Passed Scenarios
1. [Scenario name]: ✓ PASS
2. [Scenario name]: ✓ PASS
[...]

## Failed Scenarios (Require Justification)
1. [Scenario name]: ✗ FAIL
   - Expected: [behavior]
   - Actual: [behavior]
   - Justification: [HUMAN MUST PROVIDE]

## Outcome
[ALL_PASS / PARTIAL_PASS / CRITICAL_FAILURES]

[If PARTIAL_PASS or CRITICAL_FAILURES:]
Human must review failures and either:
A) Accept failures with justification
B) Revise change_intent to preserve scenarios
C) Update Golden Scenarios to reflect new expectations
```

---

## WORKFLOW 7: REBUILD REPORT COMPILATION

### Report Structure

```markdown
# REBUILD REPORT
# [Engine Name] v[Old] → v[New]

## 1. REBUILD SUMMARY
Rebuilt: [Engine name] v[Old] → v[New]
From: Context Brief (REBUILD) dated [date]
For: [Human name]
Platform: [Claude/ChatGPT]
Change scope: [Minor/Major]

## 2. PRIOR ARTEFACT SUITE ANALYSIS
[Copy from Workflow 1, Step 2]

## 3. FILE-LEVEL CLARIFYING QUESTIONS ASKED
[If any - list Q&A log]
[If none - "No ambiguities detected"]

## 4. FILES MODIFIED
[List files changed]
- Core Manifest: [Modified sections]
- Enactment Library: [Modified workflows]
- Startup Prompt: [Modified commands]
- Context Brief: [Always - change log added]
- Project Instructions: [Modified sections]

## 5. CHANGE LOG (Detailed)
[From change tracking system - line-by-line if significant]

## 6. REGRESSION RISK ANALYSIS
[Copy from Workflow 3]

## 7. GOLDEN SCENARIO RESULTS
[Copy from Workflow 6]

## 8. CEIB COMPLIANCE CHECK
CEIB UUID: [UUID]
Alignment: ALIGNED ✓ (post-change validation)
Issues: None

## 9. GD ENFORCEMENT LOG
[Copy from initialization checks]

## 10. QUALITY SELF-ASSESSMENT
[Tier, SA-AIM, ACM scores, confidence %]

## 11. HASH CHAIN STRUCTURE
[Linkage documentation]

## 12. HANDOFF DATA FOR VALIDATOR
[Files for validation, success criteria, recommended focus areas]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REBUILD COMPLETE
Ready for human review → Validator handoff
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## WORKFLOW 8: DELIVERY & HANDOFF

### File Presentation

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REBUILD COMPLETE - FILES READY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Modified Files ([N]):
1. [Engine]_Core_Manifest_v[X_Z].md [if modified]
2. [Engine]_Enactment_Library_v[X_Z].md [if modified]
3. [Engine]_Startup_Prompt_v[X_Z].md [if modified]
4. [Engine]_Context_Brief_v[X_Z].md [always - with change log]
5. [Engine]_Project_Instructions_v[X_Z].md [if modified]
6. Rebuild_Report_[Engine]_v[X_Y]_to_v[X_Z].md

Total tokens: ~[X]K
Rebuild confidence: [Y]%

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
QUALITY SELF-ASSESSMENT SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Tier: 4.8 (Audit-Ready Assurance)
SA-AIM: Level 4 (Assured AI Use)
Regression risks: [High/Medium/Low count]
Golden Scenarios: [Pass rate]%

[If critical issues:]
⚠️ CRITICAL: [Issue description]
Recommendation: [Action needed]

[If no critical issues:]
No critical issues detected.
Recommended: Send to KS Engine Validate for epistemic assurance + regression validation.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
NEXT STEPS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Human options:
A) APPROVE → Send to KS Engine Validate
B) REVISE → Amend Context Brief, rebuild
C) REJECT → Discard rebuild, revert to v[X.Y]

Your decision: [A/B/C]
```

**Present files using present_files tool**

---

### Human Decision Processing

**IF A (APPROVE):**
- Human downloads files
- Human uploads to KS Engine Validate (fresh session)
- Session complete

**IF B (REVISE):**
- Human provides amended Context Brief section
- Return to Workflow 1, Step 3 (re-validate)
- Generate updated files (version increment: v[X.Z] → v[X.Z+1])

**IF C (REJECT):**
- Log rejection in session notes
- Recommend: "Prior version v[X.Y] remains current. Archive rebuild attempt for review."
- Session complete

---

## ERROR HANDLING PROCEDURES

[Refusal modes identical structure to Build, but with extended codes:]

### REFUSE_INCOMPLETE_PRIOR

```markdown
❌ PRIOR ARTEFACT SUITE INCOMPLETE

Missing: [artefact name]

Rebuild requires FULL prior artefact suite for baseline analysis.

Required files:
- Prior Core Manifest
- Prior Enactment Library
- Prior Startup Prompt
- Prior Context Brief
- Prior Project Instructions (if exists)

Recovery path:
1. Upload missing prior artefact
2. Or: Use KS Engine Build if this is actually a new engine

Session terminated. No files modified.
```

---

### REFUSE_NON_GOAL_VIOLATION

```markdown
❌ EXPLICIT NON-GOAL VIOLATION

Change intent would remove preserved capability:

Explicit_non_goal: [Capability from Context Brief]
Change_intent: [Conflicting modification]
Violation: [How change removes capability]

Example: Explicit_non_goal="Preserve board voting model", Change="Replace board with single advisor"

Recovery path:
1. Revise change_intent to preserve capability
2. Or: Remove capability from explicit_non_goals (requires EGE review)
3. Or: Escalate to KS Engine Plan for re-deliberation

This is a HARD FAIL. No override permitted.

Session terminated. No files modified.
```

---

### REFUSE_REGRESSION_CRITICAL

```markdown
❌ CRITICAL REGRESSION DETECTED

Golden Scenario failures without justification:

Failed scenarios: [N]
Pass rate: [<50%]

Critical failures:
1. [Scenario name]: Expected [X], Got [Y]
2. [Scenario name]: Expected [X], Got [Y]

Recovery path:
1. Revise change_intent to preserve scenarios
2. Or: Provide justifications for failures (human acceptance required)
3. Or: Update Golden Scenarios to reflect new expectations

Cannot proceed without addressing critical regressions.

Session terminated. No files modified.
```

---

## METADATA

**Component:** Enactment Library
**Engine:** KS Engine Rebuild v1.0
**Created:** January 9, 2026
**Status:** Production Ready
**Word Count:** ~3,800 words
**Confidence:** 90%

---

**END ENACTMENT LIBRARY v1.0**

Next: Startup Prompt, Context Brief, Project Instructions, Rebuild Report
