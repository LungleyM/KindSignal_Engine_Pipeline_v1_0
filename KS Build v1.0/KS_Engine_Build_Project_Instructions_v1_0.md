# KS ENGINE BUILD v1.0 - PROJECT INSTRUCTIONS

KIND SIGNAL 10™
Designed by Martin Lungley
© 2025 Martin Lungley
martinlungley@gmail.com
Built with Engine Architect v3.0

Personal use and sharing permitted.
Commercial resale or redistribution prohibited without permission.

---

**For:** Claude Project - KS Engine Build v1.0
**Purpose:** Setup, configuration, and operational instructions
**Platform:** Claude (Sonnet 4.5 recommended)

---

## CRITICAL: BEFORE FIRST USE

### Step 1: Create Claude Project

1. Open Claude (claude.ai)
2. Click "Projects" → "New Project"
3. Name: `KS Engine Build v1.0`
4. Description: "Procedural AI Engine Builder (Greenfield Only) - KindSignal Engine Pipeline"

---

### Step 2: Upload Engine Files (5 Files)

Upload these files to the project **in this order:**

1. **KS_Engine_Build_Core_Manifest_v1_0.md** (foundational specification)
2. **KS_Engine_Build_Enactment_Library_v1_0.md** (executable workflows)
3. **KS_Engine_Build_Startup_Prompt_v1_0.md** (user interface)
4. **KS_Engine_Build_Context_Brief_v1_0.md** (self-documenting spec)
5. **KS_Engine_Build_Project_Instructions_v1_0.md** (this file)

**Total:** 5 files (~12K words)

---

### Step 3: Verify Upload

Start a chat in the project and type:
```
STATUS
```

Claude should respond with project files loaded and current phase.

---

## SESSION STARTUP PROTOCOL

### Every Session Begins the Same Way

**Step 1: Gather Required Files**

Before starting session, have these ready:
- Context Brief (BUILD) - from KS Engine Plan v1.0
- CEIB (Canonical Engine Intent Brief)
- Active Governance Directives (GD-xxxx files)
- 7 Canonical Schemas
- GitHub commit SHA (snapshot identifier)

**Total files to upload:** 10-15 (depending on active GDs)

---

**Step 2: Start Fresh Chat**

Open project → Start new chat (don't reuse old chats)

---

**Step 3: Upload Session Files**

Upload in this order:

**Group A - Foundation (7 files):**
1. CEIB_Template_v1_0.yaml
2. Decision_Record_Canon_v1_0.yaml
3. Context_Brief_Templates_v1_0.yaml
4. Memory_Contract_v1_0.yaml
5. Golden_Scenario_v1_0.yaml
6. Intelligence_Label_v1_0.yaml
7. Assurance_Pack_Manifest_v1_0.yaml

**Group B - Governance (2-5 files):**
8. Active Governance Directives (GD-0001, GD-0002, etc.)

**Group C - CEIB (1 file):**
9. CEIB for target engine (if building new engine type)
   OR: Generic CEIB (if standard engine)

**Group D - Context Brief (1 file - UPLOAD LAST):**
10. Context_Brief_BUILD_[TargetEngine]_v1_0.md ⭐ **PRIMARY SPEC**

---

**Step 4: Provide GitHub Snapshot Reference**

Type:
```
GitHub snapshot: [commit SHA]
Load and validate snapshot.
```

Claude will echo snapshot identifiers and request confirmation.

---

**Step 5: Confirm Snapshot**

Type: `Y` to confirm

Claude proceeds to Context Brief validation.

---

## TYPICAL SESSION FLOW

### Phase 1: Context Brief Validation (Automatic)

Claude:
- Validates Context Brief against canonical schema
- Checks CEIB alignment
- Checks GD compliance
- Detects ambiguities

**Outcome:** VALIDATED / AMBIGUOUS / CONFLICT / VIOLATION

---

### Phase 2: Clarifying Questions (If Needed)

**IF ambiguities detected:**
- Claude asks 1-5 clarifying questions
- You answer A/B/C for each (or provide custom answer)
- Claude re-validates

**IF no ambiguities:**
- Skip to Phase 3

---

### Phase 3: Optional Stress Check

**IF you want Counterfactual Inversion stress test:**

Type:
```
@STRESS_CHECK counterfactual
```

Claude runs 1-page assumption analysis, presents results.

You decide: PROCEED / AMEND / HOLD

**IF you don't want stress test:**

Type:
```
BUILD
```

Skip directly to Phase 4.

---

### Phase 4: Build Execution (Automatic)

Claude generates 6 files:
1. Target Engine Core Manifest
2. Target Engine Enactment Library
3. Target Engine Startup Prompt
4. Target Engine Context Brief
5. Target Engine Project Instructions
6. Build Report

**Time:** 5-10 minutes (Claude writing files)

---

### Phase 5: Delivery & Handoff

Claude presents:
- 6 download links
- Build Report summary (quality self-assessment, confidence %)
- Next step options

You decide: APPROVE / REVISE / REJECT

**IF APPROVE:**
- Download all 6 files
- Save to organized folder
- Proceed to KS Engine Validate (next session)

**IF REVISE:**
- Provide Context Brief amendment
- Claude rebuilds (version increment)

**IF REJECT:**
- Build discarded
- Return to KS Engine Plan for re-deliberation

---

## COMMAND REFERENCE (QUICK CARD)

### Navigation
- `BUILD` - Begin build execution
- `READY` - Proceed to clarifying questions
- `STATUS` - Check current phase
- `HELP` - Show available commands

### Information
- `SHOW CEIB` - Display CEIB summary
- `SHOW GDS` - List active Governance Directives
- `SHOW CONTEXT` - Display Context Brief summary

### Actions
- `@STRESS_CHECK counterfactual` - Run optional stress test
- `OVERRIDE GD-xxxx [justification]` - Override GD violation (if permitted)
- `AMEND [section]` - Request Context Brief amendment

### Session Control
- `RESET` - Restart session
- `ABORT` - Terminate without generating files

### At Delivery
- `APPROVE` - Accept build, send to Validator
- `REVISE` - Amend Context Brief, rebuild
- `REJECT` - Discard build

---

## TROUBLESHOOTING

### Issue: Claude doesn't recognize uploaded files

**Symptoms:**
- "I don't see Context Brief" error
- "Missing required artefacts" error

**Causes:**
- Files uploaded in wrong order
- File names don't match expected format
- Files not uploaded to current chat

**Solutions:**
1. Verify files uploaded to **current chat** (not project level)
2. Check file names match canonical format (e.g., `Context_Brief_BUILD_...`)
3. Re-upload files in correct order
4. Restart session if needed

---

### Issue: CEIB conflict detected

**Symptoms:**
- `❌ CEIB ALIGNMENT CONFLICT` error
- Build refuses to proceed

**Causes:**
- Context Brief introduces Tier-5 autonomy
- Intent violates CEIB constitutional bounds
- CEIB file missing or corrupted

**Solutions:**
1. Review CEIB constraints (type `SHOW CEIB`)
2. Revise Context Brief to align with CEIB
3. OR: Update CEIB with human approval (requires EGE review)
4. OR: Escalate to KS Engine Plan for re-deliberation

---

### Issue: GD violation flagged

**Symptoms:**
- `⚠️ GOVERNANCE DIRECTIVE VIOLATION` warning
- Build asks for override justification

**Causes:**
- Context Brief violates active GD constraint
- GD recently updated, Context Brief outdated

**Solutions:**
1. Review GD details (type `SHOW GDS`)
2. IF override permitted: Type `OVERRIDE GD-xxxx [justification]`
3. IF override not permitted: Revise Context Brief to comply
4. OR: Escalate to EGE for GD review/amendment

---

### Issue: Clarifying questions loop

**Symptoms:**
- Claude asks questions
- You answer
- Claude asks more questions (doesn't proceed)

**Causes:**
- Answers insufficient or contradictory
- Context Brief fundamentally ambiguous

**Solutions:**
1. Type `INSUFFICIENT` to signal Context Brief needs revision
2. Return to KS Engine Plan with specific ambiguities noted
3. OR: Type `ABORT` to terminate session

---

### Issue: Build generates wrong files

**Symptoms:**
- Files don't match Context Brief intent
- Missing expected capabilities
- Includes excluded capabilities

**Causes:**
- Context Brief misinterpreted
- CEIB misaligned
- Bug in Build logic

**Solutions:**
1. Review Build Report (check "Clarifying Questions Asked" section)
2. Type `REVISE` and provide clarification
3. OR: Type `REJECT` and regenerate Context Brief in KS Engine Plan
4. OR: Report issue to Martin (bug in Build)

---

### Issue: Token limit approaching

**Symptoms:**
- Claude warns about token usage
- Session slowing down
- Files truncated

**Causes:**
- Target engine very complex (>20K tokens estimated)
- Multiple clarifying question cycles
- Counterfactual Inversion run

**Solutions:**
1. Type `STATUS` to check token usage
2. If >150K used: Complete current phase, start fresh session for remaining files
3. Simplify target engine scope (reduce Context Brief complexity)
4. Skip optional stress check to save tokens

---

## TOKEN MANAGEMENT

### Estimated Token Usage Per Build

**Typical build (MEDIUM complexity):**
- Initialization + validation: 2-3K
- Clarifying questions (if any): 1-2K
- Counterfactual Inversion (if invoked): 2-3K
- Build execution: 12-18K
- Delivery + handoff: 1-2K
- **Total:** 18-28K tokens

**Budget:** Claude sessions have ~190K token limit
**Safe margin:** Reserve 10K buffer
**Available for build:** ~180K tokens
**Max builds per session:** 6-9 builds (depending on complexity)

**Recommendation:** One build per session (clean slate, no context pollution)

---

## FILE ORGANIZATION

### After Build Complete

Save files to organized folder structure:

```
KindSignal_Engine_Pipeline_v1_0/
└── Built_Engines/
    └── [TargetEngine]_v1_0/
        ├── [TargetEngine]_Core_Manifest_v1_0.md
        ├── [TargetEngine]_Enactment_Library_v1_0.md
        ├── [TargetEngine]_Startup_Prompt_v1_0.md
        ├── [TargetEngine]_Context_Brief_v1_0.md
        ├── [TargetEngine]_Project_Instructions_v1_0.md
        └── Build_Report_[TargetEngine]_v1_0.md
```

---

## NEXT STEPS AFTER BUILD

### Step 1: Review Build Report

Open `Build_Report_[TargetEngine]_v1_0.md`

Check:
- Quality self-assessment (Tier, SA-AIM, ACM scores)
- Confidence % (should be ≥85%)
- CEIB compliance ✓
- GD compliance ✓
- No critical issues

---

### Step 2: Send to Validator

Open fresh Claude session in **KS Engine Validate v1.0** project

Upload:
- All 6 files from Build
- Build Report
- Context Brief (BUILD) used

Validator assesses quality, generates validation report.

---

### Step 3: Human Decision

After Validator report:
- **GO:** Approve for deployment (commit to GitHub)
- **HOLD:** Defer pending clarifications
- **FIX:** Return to Build with specific fixes
- **REJECT:** Discard, return to Plan

---

## METADATA

**Document Type:** Project Instructions (Claude-Specific)
**Engine:** KS Engine Build v1.0
**Platform:** Claude Project
**Created:** January 9, 2026
**Status:** Production Ready

---

**END PROJECT INSTRUCTIONS v1.0**

Next: Build Report (generated during build execution)
