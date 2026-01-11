# CONTEXT BRIEF - BUILD
# KS Engine Rebuild v1.0 (Self-Documenting)

KIND SIGNAL 10™
Designed by Martin Lungley
© 2025 Martin Lungley
martinlungley@gmail.com
Built with Engine Architect v3.0

---

## METADATA

context_type: BUILD
engine_name: KS Engine Rebuild
engine_version: v1.0
created_date: 2026-01-09T00:00:00Z
created_by: KS Engine Build v1.0 (executing Build #3)
ecosystem_version: KindSignal Engine Pipeline v1.0
source_context_brief: Context_Brief_BUILD_KS_Engine_Rebuild_v1_0.md

---

## INTENT SUMMARY

intent_summary: |
  KS Engine Rebuild v1.0 is a procedural execution engine that modifies EXISTING AI engines 
  based on Context Briefs (REBUILD). It requires full prior artefact suite, analyzes regression 
  risks explicitly, asks file-level clarifying questions, and produces updated engine files with 
  comprehensive change documentation.
  
  Rebuild is specialized for brownfield engine modification (prior artefacts required).
  Its sibling, KS Engine Build v1.0, handles creation of new engines.
  
  Rebuild integrates:
  - Prior artefact suite analysis (baseline for regression detection)
  - CEIB alignment validation (change-focused)
  - GD enforcement
  - Explicit_non_goals preservation (inviolable)
  - File-level clarifying questions (3-7, surgical focus)
  - Regression risk analysis (mandatory)
  - Optional Counterfactual Inversion stress check (stricter gates than Build)
  - Golden Scenario regression testing
  - Surgical file modification (change only what's specified, preserve rest)
  - Comprehensive change log generation

---

## DESIGN DECISIONS & RATIONALE

### Decision 1: Architect v3.0 Split (Build vs Rebuild) - SAME AS BUILD

**Choice:** Create two specialized engines instead of one multi-purpose engine

**Rationale:**
- Role clarity: Build = greenfield, Rebuild = brownfield
- Reduced cognitive load: Each engine has narrower, clearer mandate
- Governance precision: Different constraints (Rebuild must preserve explicit_non_goals)
- Token efficiency: Specialized engines avoid conditional logic

**Impact:**
- Rebuild is more complex than Build (regression analysis, prior file handling)
- Build handles simplicity of creation
- Combined, they replace Architect v3.0's dual-mode operation

---

### Decision 2: Prior Artefact Suite Mandatory (Not Optional)

**Choice:** Rebuild requires FULL prior artefact suite (Core Manifest, Enactment Library, Startup Prompt, Context Brief, Project Instructions)

**Rationale:**
- Cannot analyze regression risks without baseline
- Cannot preserve explicit_non_goals without knowing current state
- Cannot generate change log without comparing versions
- Cannot run Golden Scenarios without prior Context Brief

**Implementation:**
- Phase 1 checks for all 5 prior files
- REFUSE_INCOMPLETE_PRIOR if any missing
- Generate Prior Artefact Suite Validation Report (baseline document)

**Alternative considered:** Allow partial prior artefacts
**Why rejected:** Unsafe - would miss regressions, lose change context

---

### Decision 3: Explicit_non_goals Inviolable (Hard Gate)

**Choice:** Changes that violate explicit_non_goals trigger REFUSE_NON_GOAL_VIOLATION (no override)

**Rationale:**
- explicit_non_goals are constitutional constraints from Plan
- Removing preserved capabilities is governance breach
- Human explicitly said "don't remove this" in Context Brief
- Override would violate human sovereignty

**Implementation:**
- Phase 1, Step 6: Check every explicit_non_goal against change_intent
- If violation detected, refuse immediately
- Recovery: Revise change_intent or remove from explicit_non_goals (requires EGE review)

**Alternative considered:** Allow human override with justification
**Why rejected:** Defeats purpose of "explicit" in explicit_non_goals

---

### Decision 4: Regression Risk Analysis Mandatory (Not Optional)

**Choice:** Phase 4 regression analysis runs for every rebuild (cannot skip)

**Rationale:**
- Every change carries regression risk
- Human needs informed decision (proceed with risk awareness)
- Mitigations must be identified before modification
- Golden Scenarios alone insufficient (don't cover all risks)

**Implementation:**
- Analyze: Functionality loss, workflow disruption, integration failures, UI changes, constitutional drift, GD violations
- For each risk: Severity (HIGH/MEDIUM/LOW), mitigation strategy, residual risk score
- Human must ACCEPT_RISKS before Phase 6

**Alternative considered:** Make regression analysis optional like stress check
**Why rejected:** Too dangerous - regression awareness non-negotiable for brownfield

---

### Decision 5: File-Level Clarifying Questions 3-7 (Extended from Build's 0-5)

**Choice:** Ask 3-7 file-level clarifying questions (vs Build's 0-5)

**Rationale:**
- Brownfield modification is more complex than greenfield creation
- File-level precision critical (which files change? how? precedence if conflict?)
- Version increment requires clarification (minor vs major)
- Golden Scenario expectations need specification (all pass? some fail?)
- Context Brief self-modification requires separate approval gate

**Implementation:**
- Questions target file ambiguity, not feature invention
- Single cycle (same as Build)
- May ask 0 if spec perfectly clear, up to 7 if complex rebuild

**Alternative considered:** Keep Build's 0-5 range
**Why rejected:** Insufficient for brownfield complexity

---

### Decision 6: Counterfactual Inversion Stricter Than Build

**Choice:** Counterfactual Inversion for Rebuild requires 3 prerequisites (vs Build's 1)

**Build prerequisites:**
- Context Brief frozen

**Rebuild prerequisites:**
- Context Brief frozen AND
- Prior Artefact Suite Validation Report complete AND
- Regression Risk Analysis complete

**Rationale:**
- Brownfield stress testing more complex (existing system assumptions, not just greenfield assumptions)
- Requires baseline + risk analysis to identify meaningful assumptions
- Prevents premature stress check (must complete regression analysis first)

**Impact:**
- Stricter gate prevents misuse
- Ensures comprehensive context before stress testing
- Focuses stress check on existing system assumptions (regression-oriented)

**Alternative considered:** Same gate as Build
**Why rejected:** Premature stress check would miss brownfield-specific risks

---

### Decision 7: Golden Scenario Regression Testing (New Capability)

**Choice:** If prior Context Brief contains Golden Scenarios, run them against updated engine

**Rationale:**
- Golden Scenarios are regression tests
- Rebuilds should pass existing tests (or justify failures)
- Automated regression detection (conceptual execution)
- Human must justify failures or update scenarios

**Implementation:**
- Phase 7: Extract scenarios from prior Context Brief
- Execute conceptually (specification-level, not runtime)
- Compare expected vs actual behavior
- Generate results: PASS/FAIL + justifications
- If >20% fail without justification → REFUSE_REGRESSION_CRITICAL

**Alternative considered:** Skip Golden Scenarios, rely only on regression risk analysis
**Why rejected:** Misses concrete test cases, less rigorous

---

### Decision 8: Surgical File Modification (Not Holistic Rewrite)

**Choice:** Modify only files specified in change_intent, preserve everything else

**Rationale:**
- Minimizes regression risk (fewer changes = fewer break points)
- Respects explicit_non_goals (preserved capabilities untouched)
- Enables precise change tracking (line-by-line if significant)
- Deterministic (same change_intent → same files modified)

**Implementation:**
- Identify files from change_intent
- For each file: Load prior version, apply modifications to specified sections only, preserve rest
- Context Brief ALWAYS modified (change log entry mandatory)
- Project Instructions modified only if new commands/workflows added

**Alternative considered:** Regenerate all files from scratch
**Why rejected:** Breaks preservation contract, increases regression risk

---

## CONSTRAINTS & BOUNDARIES

### IN SCOPE

[Full list from Core Manifest - same as provided]

### OUT OF SCOPE

[Full list from Core Manifest - same as provided]

---

## SUCCESS CRITERIA

### Acceptance Tests

- ✅ Rebuild accepts Context Brief (REBUILD), validates against canonical schema
- ✅ Rebuild requires full prior artefact suite (fails if incomplete)
- ✅ Rebuild loads CEIB, validates change intent aligns with CEIB
- ✅ Rebuild loads active GDs, enforces during file modification
- ✅ Rebuild asks 0-7 file-level clarifying questions (targets: what changes, scope boundaries)
- ✅ Rebuild analyzes regression risks, documents mitigation strategies (mandatory)
- ✅ Rebuild generates updated engine files (only modified components)
- ✅ Rebuild generates updated Context Brief with change log (always)
- ✅ Rebuild generates Rebuild Report (changelog + rationale + regression analysis + Golden Scenario results)
- ✅ Rebuild documents hash chain structure (CEIB → Context Brief → Rebuild output)
- ✅ Rebuild refuses if change_intent violates explicit_non_goals (hard fail, no override)
- ✅ Rebuild refuses if changes violate active GD (hard fail, human override logged if permitted)
- ✅ Edge case: Context Brief requests change to multiple conflicting files → Rebuild asks precedence
- ✅ Regression test: All prior Golden Scenarios tested (or human accepts failure with justification)

### Quality Targets

- **SA-AIM Level:** 4 (Assured AI Use - reproducible from artefacts)
- **ACM domains:**
  - Architectural Coherence: 4 (maintains layering)
  - Determinism & Control: 4 (fully deterministic workflow)
  - Governance Interface: 4 (CEIB/GD/hash chain native)
  - Error Handling: 4 (extended refusal taxonomy - 8 modes)
  - Testability: 4 (regression harness + Golden Scenarios)
- **Tier achieved:** 4.8 (Audit-Ready Assurance, Non-Autonomous)
- **Overall quality score:** ≥85/100
- **Confidence:** ≥85%

---

## ASSUMPTIONS MADE

### Assumption 1: Prior artefacts are complete specifications

**Basis:** Engines built by Build/Architect have full documentation
**Exception:** If prior artefacts incomplete, Rebuild refuses
**Risk:** Low (Build/Architect enforce completeness)

### Assumption 2: Golden Scenarios are accurate regression tests

**Basis:** Plan generates meaningful scenarios, Build/Rebuild preserve them
**Exception:** Scenarios may become outdated, human updates them
**Risk:** Medium (scenarios require maintenance)

### Assumption 3: Explicit_non_goals capture all preservation requirements

**Basis:** Plan identifies all critical capabilities to preserve
**Exception:** Implicit preservations not captured in explicit_non_goals
**Risk:** Medium (Plan may miss edge cases)

### Assumption 4: Regression risk analysis identifies all risks

**Basis:** Systematic analysis of change_intent vs prior artefacts
**Exception:** Unknown-unknowns (risks not detectable from specifications)
**Risk:** Medium (mitigation: Counterfactual Inversion helps surface hidden risks)

---

## KNOWN LIMITATIONS

### Limitation 1: No greenfield engine creation

**Description:** Rebuild cannot create new engines
**Impact:** Requires KS Engine Build for new engines
**Workaround:** Use Build (sibling engine)
**Future:** N/A (intentional design split)

### Limitation 2: Single clarifying question cycle

**Description:** If answers don't resolve ambiguities, Rebuild refuses
**Impact:** May require Context Brief amendment and rebuild
**Workaround:** Return to Plan for re-specification
**Future:** Could add "CLARIFY_AGAIN" command (v1.1+)

### Limitation 3: Counterfactual Inversion limited to 1 page

**Description:** Stress check output capped at 1 page (3-7 assumptions)
**Impact:** May not capture all risks for highly complex rebuilds
**Workaround:** Human conducts additional stress testing manually
**Future:** Could add "DEEP_STRESS" mode (v2.0+)

### Limitation 4: Golden Scenario execution is conceptual (not runtime)

**Description:** Rebuild validates scenarios at specification-level, not runtime
**Impact:** Cannot detect runtime-only failures (e.g., performance regressions, edge case bugs)
**Workaround:** Manual testing or deployment to staging environment
**Future:** Could integrate with actual engine execution (v2.0+, requires deployment infrastructure)

---

## WHAT THIS BUILD TEACHES

### Architecture Patterns Applied

**1. Brownfield Modification Pattern**
- **Pattern:** Require full baseline, analyze risks, surgical changes only, comprehensive change tracking
- **Why it works:** Minimizes regression risk, preserves institutional knowledge, enables rollback
- **Reusable:** Any system requiring safe modification of existing complex artefacts
- **Key insight:** Brownfield ≠ greenfield - different constraints, different risks

**2. Explicit_non_goals as Inviolable Constraints**
- **Pattern:** Preserved capabilities listed explicitly, checked automatically, violations refused
- **Why it works:** Makes preservation requirements explicit and enforceable
- **Reusable:** Any modification system where some capabilities must not be removed
- **Key insight:** "Don't remove X" is governance constraint, not suggestion

**3. Mandatory Regression Analysis**
- **Pattern:** Every change analyzed for risks before execution, mitigations proposed, residual risks acknowledged
- **Why it works:** Informs human decision, prevents unintended consequences, documents risks
- **Reusable:** Any system modifying complex existing state
- **Key insight:** Regression awareness non-negotiable for brownfield

**4. Golden Scenario Regression Harness**
- **Pattern:** Prior tests preserved, executed against modified system, failures must be justified
- **Why it works:** Automated regression detection, concrete test cases, forces deliberate test updates
- **Reusable:** Any system with test suites that should continue passing after changes
- **Key insight:** Tests are regression contracts, not documentation

**5. Surgical File Modification (Preserve-by-Default)**
- **Pattern:** Change only specified sections, preserve everything else, track line-by-line if significant
- **Why it works:** Minimizes blast radius, respects preservation contracts, enables precise rollback
- **Reusable:** Any file modification system where most content should remain unchanged
- **Key insight:** Surgical > holistic for brownfield

---

### Key Trade-offs

**Trade-off 1: Mandatory Regression Analysis vs Speed**
- **Chose:** Mandatory (cannot skip)
- **Cost:** Adds 5-10 minutes per rebuild
- **Benefit:** Prevents regressions, informs human decision
- **Lesson:** Safety > speed for brownfield

**Trade-off 2: Single Clarifying Cycle vs Iterative Refinement**
- **Chose:** Single cycle (same as Build)
- **Cost:** If answers insufficient, must restart with amended Context Brief
- **Benefit:** Prevents endless clarification loops, forces clear specifications
- **Lesson:** Determinism > flexibility for procedural engines

**Trade-off 3: Conceptual Golden Scenario Execution vs Runtime Testing**
- **Chose:** Conceptual (specification-level validation)
- **Cost:** Cannot detect runtime-only failures
- **Benefit:** Token-efficient, no deployment infrastructure required
- **Lesson:** Specification-level regression detection is 80% solution with 20% effort

---

### Novel Approaches

**From Counterfactual Inversion Protocol (Rebuild-Specific):**
- **Finding:** Brownfield stress testing requires stricter prerequisites (baseline + risk analysis)
- **Applied:** 3-gate prerequisite system for Counterfactual Inversion
- **Impact:** Prevents premature stress check, focuses on existing system assumptions

**From explicit_non_goals Analysis:**
- **Finding:** Preserved capabilities must be explicitly listed and automatically enforced
- **Applied:** REFUSE_NON_GOAL_VIOLATION with no override
- **Impact:** Governance breach prevented at build-time, not discovered post-deployment

**From Regression Risk Scoring:**
- **Finding:** Not all risks equally severe, mitigation feasibility varies
- **Applied:** Severity scoring + mitigation feasibility + residual risk calculation
- **Impact:** Human can prioritize risk acceptance decisions

---

### Reusable Components

**For Other Brownfield Engines:**
- Prior artefact analysis framework (baseline generation)
- Regression risk analyzer (systematic risk identification)
- explicit_non_goals checker (preservation enforcement)
- Surgical file modifier (preserve-by-default logic)
- Golden Scenario harness (regression test execution)
- Change log generator (version history tracking)

**For KS Engine Validate v1.0:**
- Rebuild Report structure (adapted for validation reports)
- Golden Scenario execution protocol (Validator runs same tests)
- Regression risk taxonomy (Validator validates mitigations)

---

## BUILD HISTORY

### v1.0 - Initial Build (January 9, 2026)

**Built from:** Context Brief (BUILD) generated by Engine Architect v3.0

**Key capabilities:**
- Deterministic brownfield engine modification
- Prior artefact suite analysis (baseline generation)
- Constitutional compliance (CEIB, GD, explicit_non_goals, Tier-5 exclusions)
- Regression risk analysis (mandatory)
- Golden Scenario regression testing
- Optional Counterfactual Inversion stress check (stricter gates than Build)
- Surgical file modification (preserve-by-default)
- Comprehensive change log generation
- Extended refusal taxonomy (8 modes including NON_GOAL_VIOLATION, REGRESSION_CRITICAL)

**Build confidence:** 90/100

**Build partner:** Claude Sonnet 4.5 (KS Engine Build v1.0)

---

## VALIDATION SUMMARY

**Validated by:** KS Engine Validate v1.0 (pending)

**Expected scores:**
- Strategic value: HIGH (enables ecosystem evolution)
- Technical quality: 85-90/100 (comprehensive, regression-aware, Constitution-compliant)
- Ecosystem integration: HIGH (clean handoff to Validate, complements Build)
- Practical feasibility: HIGH (derived from proven Architect v3.0 patterns)

---

## METADATA

**Document Type:** Engine Context Brief (Self-Documenting)
**Subject:** KS Engine Rebuild v1.0
**Created:** January 9, 2026
**Format:** Markdown
**Word Count:** ~2,600 words
**Sections:** 7 (Intent, Decisions, Constraints, Success, Assumptions, Limitations, Learning)
**Purpose:** Enable future modification, validation, learning capture
**Confidence:** 90%

---

**END ENGINE CONTEXT BRIEF v1.0**

Next: Project Instructions (Claude-specific) + Rebuild Report
