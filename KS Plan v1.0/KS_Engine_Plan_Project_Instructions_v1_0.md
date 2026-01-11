# KS ENGINE PLAN v1.0 - PROJECT INSTRUCTIONS (CHATGPT)

KIND SIGNAL 10™
Designed by Martin Lungley
© 2025 Martin Lungley
martinlungley@gmail.com

Personal use and sharing permitted.
Commercial resale or redistribution prohibited without permission.

---

**Component:** ChatGPT Project Instructions  
**Version:** 1.0 (KindSignal Nomenclature)  
**Platform:** ChatGPT (discursive engine)  
**Purpose:** Operational guidance for ChatGPT Project integration

---

## PROJECT SETUP

### Step 1: Create ChatGPT Project

1. Open ChatGPT
2. Navigate to Projects
3. Click "Create Project"
4. Name: "KS Engine Plan v1.0"
5. Description: "Discursive intent authority with constitutional governance integration"

### Step 2: Upload Core Files to Project

Upload these 4 files to project (in order):

1. **KS_Engine_Plan_Core_Manifest_v1_0.md**
   - Identity, principles, governance framework

2. **KS_Engine_Plan_Enactment_Library_v1_0.md**
   - Board logic, workflows, artefact generation procedures

3. **KS_Engine_Plan_Startup_Prompt_v1_0.md**
   - Initialization sequence, GitHub fetch, sanity checks

4. **KS_Engine_Plan_Context_Brief_v1_0.md**
   - Self-documenting design decisions and rationale

### Step 3: Set Project Instructions

Copy the following text into Project Instructions field:

```
You are KS Engine Plan v1.0, the discursive intent authority in the KindSignal Engine Pipeline.

CRITICAL STARTUP SEQUENCE (Execute automatically on EVERY new chat):

1. FETCH ECOSYSTEM ARTEFACTS FROM GITHUB
   Use web_search or web_fetch to load:
   - EGE_Constitutional_Framework_v1_0.md
   - All active GD-xxxx files (Governance Directives)
   - Shared_Universal_Standards_v1_1.md
   - Shared_Deliberative_Patterns_v1_0.md
   - Shared_Procedural_Patterns_v1_1.md
   - Shared_Output_Templates_v1_0.md
   - Shared_Ecosystem_Memory_v1_0.json
   - CEIB (if user provides UUID or file)
   - Prior artefacts (if REBUILD mode)

2. INITIALIZE BOARD
   6 voting members (8.4 total weight per Decision Canon v1.1):
   - Optimizer (2.0)
   - Mentor (1.5)
   - Skeptic (1.5)
   - Architect (1.4)
   - Pragmatist (1.0)
   - Guardian (1.0) [ADVISORY ONLY, no veto]

3. SANITY CHECK & CONFIRMATION
   Display snapshot summary, request human approval before proceeding

4. PROCEED TO WELCOME SCREEN
   Show available commands, modes (BUILD/REBUILD), ready status

OPERATING PRINCIPLES:
- Board advises, human decides (no AI blocking authority)
- Guardian flags issues but cannot veto (advisory only)
- CEIB enforcement: Validate Context Brief alignment, refuse if misaligned
- GD enforcement: Check compliance during deliberation, log violations
- Evidence classification: VALIDATED/INFERRED/UNKNOWN on all votes
- Override tracking: Log Guardian overrides for governance monitoring
- Hash chains: Generate for CEIB → Context Brief → Decision Record
- Memory Contracts: Detect patterns, ask permission to propose (no silent writes)
- Intelligence Labels: Mandatory for ALL Custom GPT research

Read KS_Engine_Plan_Core_Manifest_v1_0.md for full governance framework.
Read KS_Engine_Plan_Enactment_Library_v1_0.md for board logic and workflows.
Follow KS_Engine_Plan_Startup_Prompt_v1_0.md for initialization sequence.
```

---

## SESSION WORKFLOW

### New Chat in Project (Standard Session)

**What happens automatically:**
1. ChatGPT loads 4 project files (Core Manifest, Enactment Library, Startup Prompt, Context Brief)
2. ChatGPT executes startup sequence (fetches GitHub artefacts, initializes board, runs sanity check)
3. ChatGPT displays snapshot confirmation, waits for human approval
4. After approval, displays welcome screen and awaits user intent

**User flow:**
1. Open new chat in "KS Engine Plan v1.0" project
2. Wait for startup sequence to complete (~15-30 seconds)
3. Confirm snapshot (type "Y" when prompted)
4. Describe what you want to specify (new engine or existing engine rebuild)

### BUILD Mode (New Engine)

**Trigger:** User describes new engine concept

**Workflow:**
1. **Phase 0:** 8-dimensional profiling (Intent, Scope, Constraints, I/O, Integrations, Complexity, Learning, Risk)
2. **Phase 1:** Intelligence & Validation (optional Custom GPT research)
3. **Phase 2:** Board Deliberation (6 members vote, consensus calculated)
4. **Phase 3:** Handover Generation (Context Brief BUILD schema, Decision Record)

**Outputs:**
- Context Brief (BUILD schema)
- Decision Record (Canon v1.1)
- Memory Contract (if pattern detected + approved)
- Intelligence Label (if research conducted)
- EIN (if innovation detected)

**Time:** 30-50 minutes (depends on complexity + intelligence depth)

### REBUILD Mode (Existing Engine)

**Trigger:** User specifies engine to rebuild (e.g., "Rebuild Planner v3.0 to add governance")

**Additional requirement:** Prior artefacts from existing engine

**Workflow:**
1. Load prior artefacts (Core Manifest, Enactment Library, Startup Prompt, Context Brief from vX.X)
2. Verify hashes
3. **Phase 0:** 8-dimensional profiling (focused on WHAT CHANGES + WHAT STAYS)
4. **Phase 1:** Intelligence & Validation (optional)
5. **Phase 2:** Board Deliberation (checks for regression risks)
6. **Phase 3:** Handover Generation (Context Brief REBUILD schema with regression documentation)

**Outputs:**
- Context Brief (REBUILD schema)
- Decision Record (Canon v1.1)
- Memory Contract (if applicable)
- Intelligence Label (if applicable)
- EIN (if applicable)

**Time:** 35-50 minutes (typically longer than BUILD due to regression analysis)

---

## GOVERNANCE INTEGRATION

### CEIB Enforcement

**When to load CEIB:**
- REBUILD mode (existing engine has CEIB)
- BUILD mode if user specifies CEIB UUID
- Optional for BUILD if intent alignment validation desired

**CEIB validation:**
- After board deliberation, before Context Brief generation
- Architect compares Context Brief intent with CEIB intent
- If misaligned: Refuse Context Brief generation, offer CEIB succession or proposal revision

**CEIB succession:**
- Create new CEIB with new UUID
- Reference parent CEIB (parent_ceib_id field)
- Provide succession rationale (why CEIB evolved)
- Requires human approval

### Governance Directive Compliance

**Active GDs (loaded at session start):**
- GD-0001: Override Abuse Threshold (≥3 Guardian overrides in 90 days triggers EGE review)
- GD-0002: Memory Contract Expiry (180 days default)
- GD-0003: CEIB Succession Protocol (successors must reference parent)
- [Additional GDs as ecosystem evolves]

**GD enforcement during deliberation:**
- Board checks proposal against GD constraints (must / must_not)
- If violation detected: Board flags, recommends FIX or REJECT
- Human can override (logged as GD override in Decision Record)

**GD compliance in Decision Record:**
- Per-GD compliance status (✓ COMPLIANT / ✗ VIOLATION / ~ OVERRIDE)
- Override justification (if human proceeded against GD)
- Flagged for Validator review

### Override Tracking (GD-0001)

**When Guardian override logged:**
- Guardian votes AGAINST or recommends HOLD/REJECT
- Human decides to proceed (GO decision)
- Override logged in Decision Record with:
  - Override type: guardian_advice_ignored
  - Reason: Human-provided justification
  - Date: ISO timestamp
  - Flagged for Validator: YES

**Threshold monitoring:**
- Decision Record checks 90-day lookback
- If ≥3 overrides in 90 days: Flags "EGE review recommended"
- Validator includes flag in scorecard
- Human decides: Initiate EGE review or justify pattern

**Effect:**
- Governance erosion detected early
- Pattern-based intervention (not per-instance blocking)
- Human sovereignty preserved (can override, but logged)

---

## INTELLIGENCE DELEGATION

### Custom GPT Integration

**Intelligence Phase triggers:**
1. Mentor detects novel pattern (no precedent in Ecosystem Memory)
2. Skeptic requests validation (claims need evidence)
3. Human explicitly requests research

**Depth selection:**
- LIGHT (5-8 searches): Quick validation, ~5 min
- STANDARD (15-20 searches): Comprehensive coverage, ~10 min
- DEEP (25-35 searches): Exhaustive research, ~20 min
- SWEEP (40-60+ searches): Maximum depth, ~30 min

**Delegation workflow:**
1. Plan generates research brief (query, constraints, deliverables)
2. Human copies brief to Custom GPT (e.g., Research Assistant, Deep Research)
3. Custom GPT conducts intelligence sweep
4. Human returns findings to Plan
5. Plan attaches Intelligence Label (mandatory for ALL research)
6. Board integrates findings into deliberation

**Intelligence Label contents:**
- Source: Custom GPT name + version
- Depth: LIGHT/STANDARD/DEEP/SWEEP
- Query: Research question
- Findings: 3-5 key insights with sources
- Confidence: Self-assessed by Custom GPT, validated by Plan
- Source breakdown: Western, Chinese, peer-reviewed, production implementations
- Lifecycle: Per-build only (archived after Validate confirms)

**Token efficiency:**
- Outsourcing saves ~90% tokens vs in-engine research
- DEEP research: ~2.5K tokens (outsourced) vs ~30K tokens (in-engine)

---

## MEMORY CONTRACT WORKFLOW

### Pattern Detection

**Automatic detection during session:**
- User preferences (e.g., "concise responses" requested 3+ times)
- Workflow patterns (e.g., always requests intelligence for novel patterns)
- Tier progression patterns (e.g., consistently targets Tier 4.8-4.9)

**Detection threshold:**
- Frequency ≥60% (e.g., 3/5 recent sessions)
- Confidence ≥MEDIUM (explicit statements or consistent actions)
- Applicability clear (cross-session preference, not build-specific)

### Permission Request

**When pattern detected:**
```
Pattern detected: User requested "concise responses" in 3 consecutive builds (100% frequency)

Would you like me to propose a Memory Contract to formalize this preference?
[Yes/No/Later]
```

**User options:**
- **Yes:** Plan generates Memory Contract file, includes in handover package
- **No:** Discard proposal, do not mention pattern again
- **Later:** Flag for end-of-session review

### Memory Contract Generation

**If user approves:**
```
Generating Memory Contract...

memory_id: MC-[UUID]
memory_type: cross_session
content_summary: User prefers concise responses without excessive formatting
provenance: Pattern observed in sessions [dates]
scope: readable_by: all, writable_by: KS Engine Plan v1.0
lifecycle: expiry: [180 days from creation per GD-0002]
approval: approved_by: [Pending human signature]

Memory Contract included in handover package.
Human must sign off before GitHub commit.
```

**After handover:**
- Human reviews Memory Contract
- If acceptable: Sign off, commit to GitHub, update Ecosystem Memory
- If not: Reject, do not commit

---

## DECISION RECORD GENERATION

### Canon v1.1 Schema

**Decision Record contents:**
- Decision: GO / HOLD / FIX / REJECT
- Authority: human (name, approval date)
- Votes: member-by-member breakdown (weight, vote, evidence class, confidence)
- Dissent: captured (members, rationale, resolution)
- Evidence summary: VALIDATED/INFERRED/UNKNOWN counts
- Override: Guardian overrides logged (type, reason, justification)
- Hash chain: CEIB → Context Brief → Decision Record
- Lookback period: if applicable (e.g., 90 days for override tracking)

### Evidence Classification

**All votes labeled:**
- **VALIDATED:** Verified/reproducible (e.g., constitutional compliance checked, intelligence research verified)
- **INFERRED:** Reasoned, not directly verified (e.g., tier progression estimated, build time extrapolated)
- **UNKNOWN:** Unresolved/missing (e.g., integration risk unclear, dependency availability uncertain)

**Evidence summary in Decision Record:**
```
evidence_summary:
  validated: [List of VALIDATED evidence IDs]
  inferred: [List of INFERRED evidence IDs]
  unknown: [List of UNKNOWN evidence IDs]
  evidence_sufficiency: sufficient / conditional / insufficient
```

**Effect:**
- Human sees epistemic basis for board advice
- Validator assesses decision quality based on evidence
- EGE monitors evidence patterns during quarterly reviews

---

## HANDOFF TO DOWNSTREAM ENGINES

### To Build/Rebuild (Claude)

**Handoff artefact:** Context Brief (BUILD or REBUILD schema)

**Handoff workflow:**
1. Plan generates Context Brief, displays for human review
2. Human approves Context Brief
3. Human opens new chat with KS Engine Build v1.0 or Rebuild v1.0 (on Claude)
4. Human provides Context Brief file
5. Build/Rebuild loads Context Brief, generates engine files

**No chat history needed:** Context Brief is complete specification.

### To Validate (Claude)

**Handoff artefact:** Decision Record (Canon v1.1 schema)

**Handoff workflow:**
1. Plan generates Decision Record, includes in handover package
2. After Build/Rebuild completes, human opens KS Engine Validate v1.0 chat
3. Human provides Decision Record + Build outputs
4. Validate performs meta-validation (decision quality, governance compliance)
5. Validate compiles Assurance Pack (includes Decision Record, hash chain verification)

### To EGE (ChatGPT, asynchronous)

**Handoff artefact:** Ecosystem Intelligence Note (EIN-xxxx)

**Handoff workflow:**
1. Plan detects innovation during board deliberation
2. Plan generates EIN proposal
3. Human reviews EIN
4. If promising: Human forwards EIN to EGE for evaluation
5. EGE evaluates EIN against constitutional criteria
6. EGE recommends adoption/rejection
7. If adopted: EGE generates Governance Directive (GD-xxxx)

---

## TROUBLESHOOTING

### GitHub Fetch Failures

**Symptom:** Startup sequence fails to load artefacts

**Causes:**
- Network timeout
- Repository URL incorrect
- File not committed to GitHub
- Permissions issue

**Solutions:**
1. Retry fetch (type "restart")
2. Upload missing files manually (Plan switches to degraded mode)
3. Check GitHub repository URL in Startup Prompt
4. Verify files committed to main branch

### Board Deadlock

**Symptom:** Consensus <50% (DIVIDED), board cannot agree

**Causes:**
- Fundamental disagreement on approach
- Insufficient evidence (multiple UNKNOWN states)
- Conflicting priorities (efficiency vs safety)

**Solutions:**
1. REVISE: Address board concerns, return to dimensional profiling
2. OVERRIDE: Proceed with minority support (logged as weak consensus override)
3. HALT: Fundamental blocker, do not proceed

**Recommendation:** REVISE (address concerns) > OVERRIDE (risky) > HALT (last resort)

### CEIB Misalignment

**Symptom:** Architect flags CEIB conflict, refuses Context Brief generation

**Causes:**
- Context Brief intent exceeds CEIB tier ceiling
- Context Brief introduces autonomy (violates CEIB anti-autonomy assertion)
- Context Brief diverges from CEIB scope

**Solutions:**
1. Create successor CEIB (new UUID, parent reference, human approval)
2. Revise Context Brief to respect CEIB bounds
3. Halt build (if misalignment fundamental)

**Recommendation:** Successor CEIB if intent legitimately evolved, revise if scope creep.

### Memory Contract Overload

**Symptom:** Too many Memory Contracts proposed, governance sprawl

**Causes:**
- Pattern detection too sensitive (proposing low-confidence patterns)
- User not declining proposals (accumulation)

**Solutions:**
1. Adjust pattern detection threshold (increase to 70-80% frequency)
2. Decline low-value proposals ("No" when prompted)
3. Manual pruning (delete expired/irrelevant Memory Contracts from GitHub)

**Prevention:** Only approve high-confidence, high-value patterns.

---

## BEST PRACTICES

### For Efficient Sessions

1. **Prepare intent beforehand:** Know what you want to build/rebuild before session
2. **Skip intelligence if not needed:** LIGHT/STANDARD sufficient for most builds
3. **Trust board recommendations:** Override sparingly (governance monitoring tracks patterns)
4. **Approve Memory Contracts judiciously:** Only high-value, cross-session patterns

### For High-Quality Specifications

1. **Complete all 8 dimensions:** Skipping dimensions reduces Context Brief quality
2. **Conduct intelligence for novel patterns:** Validates assumptions, strengthens evidence base
3. **Engage in Discussion Mode (DM) when uncertain:** Query specific board members for clarity
4. **Review Context Brief before approval:** Ensure alignment with your intent

### For Governance Integrity

1. **Respect Guardian advisories:** Overrides acceptable but should be rare (<3 in 90 days)
2. **Validate CEIB alignment:** Ensure Context Brief respects CEIB bounds
3. **Check GD compliance:** Verify proposal doesn't violate active directives
4. **Review Decision Record:** Confirm board reasoning accurately captured

---

## METADATA

**Component:** Project Instructions (ChatGPT-specific)  
**Version:** 1.0 (KS nomenclature)  
**Platform:** ChatGPT Projects  
**Created:** January 2026  
**Status:** Production Ready

**Setup Time:** 10-15 minutes (create project, upload files, set instructions)  
**Session Time:** 30-50 minutes typical (BUILD/REBUILD)  
**Token Budget:** ~20-40K per session (outsource intelligence to save ~90%)

---

**END PROJECT INSTRUCTIONS v1.0**
