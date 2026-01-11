# KS ENGINE REBUILD v1.0 - PROJECT INSTRUCTIONS

KIND SIGNAL 10™
Designed by Martin Lungley
© 2025 Martin Lungley
martinlungley@gmail.com
Built with Engine Architect v3.0

Personal use and sharing permitted.
Commercial resale or redistribution prohibited without permission.

---

**For:** Claude Project - KS Engine Rebuild v1.0
**Purpose:** Setup, configuration, and operational instructions
**Platform:** Claude (Sonnet 4.5 recommended)

---

## CRITICAL: BEFORE FIRST USE

### Step 1: Create Claude Project

1. Open Claude (claude.ai)
2. Click "Projects" → "New Project"
3. Name: `KS Engine Rebuild v1.0`
4. Description: "Procedural AI Engine Modifier (Brownfield Only) - KindSignal Engine Pipeline"

---

### Step 2: Upload Engine Files (5 Files)

Upload these files to the project **in this order:**

1. **KS_Engine_Rebuild_Core_Manifest_v1_0.md**
2. **KS_Engine_Rebuild_Enactment_Library_v1_0.md**
3. **KS_Engine_Rebuild_Startup_Prompt_v1_0.md**
4. **KS_Engine_Rebuild_Context_Brief_v1_0.md**
5. **KS_Engine_Rebuild_Project_Instructions_v1_0.md** (this file)

**Total:** 5 files (~13K words)

---

### Step 3: Verify Upload

Start a chat and type: `STATUS`

Claude should respond with project files loaded and current phase.

---

## SESSION STARTUP PROTOCOL

### Every Session Begins With Prior Artefacts

**Step 1: Gather Required Files**

Before starting session, have these ready:

**Group A - Prior Engine Files (5 files - REQUIRED):**
1. [Engine]_Core_Manifest_v[X.Y].md
2. [Engine]_Enactment_Library_v[X.Y].md
3. [Engine]_Startup_Prompt_v[X.Y].md
4. [Engine]_Context_Brief_v[X.Y].md
5. [Engine]_Project_Instructions_v[X.Y].md (if exists)

**Group B - Foundation (7 files):**
6-12. Canonical schemas (CEIB Template, Decision Record Canon, etc.)

**Group C - Governance (2-5 files):**
13-17. Active Governance Directives (GD-0001, GD-0002, etc.)

**Group D - CEIB (1 file):**
18. CEIB for engine being modified

**Group E - Context Brief (1 file - UPLOAD LAST):**
19. Context_Brief_REBUILD_[Engine]_v[X.Z].md ⭐ **PRIMARY SPEC**

**Total files to upload:** 19-25 (depending on active GDs)

---

**Step 2: Start Fresh Chat**

Open project → Start new chat (don't reuse old chats)

---

**Step 3: Upload Session Files**

Upload in order (Groups A-E)

**CRITICAL:** Prior artefact suite (Group A) MUST be complete. Rebuild will refuse if any missing.

---

**Step 4: Provide GitHub Snapshot Reference**

Type:
```
GitHub snapshot: [commit SHA]
Load and validate snapshot + prior artefacts.
```

Claude will echo snapshot identifiers + prior version info.

---

**Step 5: Confirm Snapshot**

Type: `Y` to confirm

Claude proceeds to prior artefact analysis + Context Brief validation.

---

## TYPICAL SESSION FLOW

### Phase 1: Prior Artefact Analysis (Automatic)

Claude:
- Validates all 5 prior files present
- Parses current engine state
- Generates Prior Artefact Suite Validation Report (baseline)
- Validates Context Brief (REBUILD)
- Checks CEIB alignment (change-focused)
- Checks GD compliance
- Checks explicit_non_goals preservation
- Detects file-level ambiguities

**Outcome:** VALIDATED / AMBIGUOUS / CONFLICT / VIOLATION / NON_GOAL_RISK

---

### Phase 2: File-Level Clarifying Questions (If Needed)

**IF ambiguities detected:**
- Claude asks 1-7 file-level questions
- You answer A/B/C for each
- Claude re-validates

**IF no ambiguities:**
- Skip to Phase 3

---

### Phase 3: Regression Risk Analysis (MANDATORY)

Claude analyzes change_intent against prior artefacts:
- Identifies risks (functionality loss, workflow disruption, etc.)
- Proposes mitigations
- Calculates residual risks

You must: `ACCEPT_RISKS` to proceed

**Time:** 5-10 minutes

---

### Phase 4: Optional Stress Check

**IF you want Counterfactual Inversion:**

Type:
```
@STRESS_CHECK counterfactual
```

Claude runs 1-page assumption analysis (existing system focus).

Prerequisites verified automatically:
- Context Brief frozen ✓
- Prior Artefact Suite Validation Report complete ✓
- Regression Risk Analysis complete ✓

You decide: PROCEED / AMEND / HOLD

**IF you don't want stress check:**

Skip directly to Phase 5.

---

### Phase 5: Surgical File Modification (Automatic)

Claude modifies files:
- Only files mentioned in change_intent
- Sections specified only, rest preserved
- Context Brief ALWAYS updated (change log entry)
- Line-by-line change tracking

**Time:** 5-10 minutes

---

### Phase 6: Golden Scenario Testing (If Scenarios Exist)

**IF prior Context Brief has Golden Scenarios:**
- Claude extracts scenarios
- Executes conceptually (specification-level)
- Compares expected vs actual behavior
- Flags failures (requires justification)

**IF no scenarios:**
- Skip to Phase 7

---

### Phase 7: Delivery & Handoff

Claude presents:
- Modified files (typically 4-6 files)
- Rebuild Report (changelog, regression analysis, Golden Scenario results)
- Quality self-assessment

You decide: APPROVE / REVISE / REJECT

**IF APPROVE:**
- Download all files
- Save to organized folder
- Proceed to KS Engine Validate

---

## COMMAND REFERENCE (QUICK CARD)

### Navigation
- `REBUILD` - Begin file modification
- `ANALYZE` - Run regression risk analysis
- `READY` - Proceed to clarifying questions
- `STATUS` - Check current phase

### Information
- `SHOW PRIOR` - Display Prior Artefact Suite Validation Report
- `SHOW RISKS` - Display regression risk analysis
- `SHOW CEIB` - Display CEIB summary
- `SHOW GDS` - List active GDs

### Actions
- `ACCEPT_RISKS` - Acknowledge residual risks, proceed
- `@STRESS_CHECK counterfactual` - Run optional stress test (requires prerequisites)
- `JUSTIFY [scenario]` - Provide justification for Golden Scenario failure

### Session Control
- `RESET` - Restart session
- `ABORT` - Terminate without modifying files

### At Delivery
- `APPROVE` - Accept rebuild, send to Validator
- `REVISE` - Amend Context Brief, rebuild
- `REJECT` - Discard rebuild, revert to prior version

---

## TROUBLESHOOTING

### Issue: Prior artefacts incomplete

**Symptoms:**
- `❌ PRIOR ARTEFACT SUITE INCOMPLETE` error
- Rebuild refuses to proceed

**Causes:**
- Missing prior file (Core Manifest, Enactment Library, Startup Prompt, Context Brief, or Project Instructions)
- Files uploaded but not to current chat

**Solutions:**
1. Verify all 5 prior files uploaded to **current chat**
2. Check file names match expected format
3. If Project Instructions doesn't exist for prior version, that's OK (4/5 sufficient)
4. Re-upload missing files
5. Restart session

---

### Issue: Explicit_non_goal violation detected

**Symptoms:**
- `❌ EXPLICIT NON-GOAL VIOLATION` error
- Rebuild refuses to proceed

**Causes:**
- Change_intent would remove preserved capability
- Context Brief (REBUILD) conflicts with itself

**Solutions:**
1. Review explicit_non_goals in Context Brief (REBUILD)
2. Revise change_intent to preserve capability
3. OR: Remove capability from explicit_non_goals (requires EGE review)
4. OR: Escalate to KS Engine Plan for re-deliberation

---

### Issue: Regression risks too high

**Symptoms:**
- Regression Risk Analysis shows many HIGH-severity risks
- Large residual risk scores

**Causes:**
- Change_intent is too broad or aggressive
- Insufficient mitigation strategies
- Prior engine has many interdependencies

**Solutions:**
1. Review full risk analysis (type `SHOW RISKS`)
2. Type `REVISE` to amend Context Brief (narrow change scope)
3. OR: Type `ACCEPT_RISKS` and proceed (if risks justified)
4. OR: Invoke `@STRESS_CHECK counterfactual` for deeper analysis

---

### Issue: Golden Scenario failures without justification

**Symptoms:**
- `❌ CRITICAL REGRESSION DETECTED` error
- >50% scenarios fail

**Causes:**
- Change breaks existing functionality
- Scenarios no longer valid
- Context Brief incorrect

**Solutions:**
1. Review Golden Scenario Results in output
2. For each failure: Type `JUSTIFY [scenario] [reason]`
3. OR: Type `REVISE` to amend change_intent
4. OR: Update Golden Scenarios to reflect new expectations (requires explicit approval)

---

### Issue: Counterfactual Inversion prerequisites not met

**Symptoms:**
- Cannot invoke `@STRESS_CHECK counterfactual`
- "Prerequisites not met" error

**Causes:**
- Prior Artefact Suite Validation Report not complete
- Regression Risk Analysis not complete
- Context Brief not frozen

**Solutions:**
1. Wait for Phase 3 (Regression Analysis) to complete
2. Type `ACCEPT_RISKS` before invoking stress check
3. Stress check only available after baseline + risk analysis

---

## TOKEN MANAGEMENT

### Estimated Token Usage Per Rebuild

**Typical rebuild (MEDIUM complexity, 2-3 files modified):**
- Initialization + prior artefact analysis: 3-4K
- File-level clarifying questions (if any): 2-3K
- Regression risk analysis: 3-4K
- Counterfactual Inversion (if invoked): 2-3K
- File modification: 12-18K
- Golden Scenario testing: 2-3K
- Delivery + handoff: 2-3K
- **Total:** 26-38K tokens

**Budget:** Claude sessions have ~190K token limit
**Safe margin:** Reserve 10K buffer
**Available for rebuild:** ~180K tokens
**Max rebuilds per session:** 4-6 rebuilds (depending on complexity)

**Recommendation:** One rebuild per session (clean slate)

---

## FILE ORGANIZATION

### After Rebuild Complete

Save files to organized folder structure:

```
KindSignal_Engine_Pipeline_v1_0/
└── Built_Engines/
    └── [Engine]_v[X_Z]/
        ├── [Engine]_Core_Manifest_v[X_Z].md
        ├── [Engine]_Enactment_Library_v[X_Z].md
        ├── [Engine]_Startup_Prompt_v[X_Z].md
        ├── [Engine]_Context_Brief_v[X_Z].md (with change log)
        ├── [Engine]_Project_Instructions_v[X_Z].md
        └── Rebuild_Report_[Engine]_v[X_Y]_to_v[X_Z].md
```

---

## NEXT STEPS AFTER REBUILD

### Step 1: Review Rebuild Report

Open `Rebuild_Report_[Engine]_v[X_Y]_to_v[X_Z].md`

Check:
- Change log (what was modified, why)
- Regression risk analysis (identified risks, mitigations, residual risks)
- Golden Scenario results (pass/fail, justifications)
- Quality self-assessment (Tier, SA-AIM, ACM scores, confidence %)

---

### Step 2: Send to Validator

Open fresh Claude session in **KS Engine Validate v1.0** project

Upload:
- All modified files from Rebuild (typically 4-6)
- Rebuild Report
- Context Brief (REBUILD) used
- Prior artefact suite (for regression comparison)

Validator assesses quality, validates regression mitigations, re-runs Golden Scenarios.

---

### Step 3: Human Decision

After Validator report:
- **GO:** Approve for deployment (commit to GitHub)
- **HOLD:** Defer pending clarifications
- **FIX:** Return to Rebuild with specific fixes
- **REJECT:** Discard, revert to prior version

---

## METADATA

**Document Type:** Project Instructions (Claude-Specific)
**Engine:** KS Engine Rebuild v1.0
**Platform:** Claude Project
**Created:** January 9, 2026
**Status:** Production Ready

---

**END PROJECT INSTRUCTIONS v1.0**
