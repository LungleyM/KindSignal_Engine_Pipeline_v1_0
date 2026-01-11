# CONTEXT BRIEF - BUILD
# KS Engine Rebuild v1.0 (New Engine Creation)

---

## METADATA

context_type: BUILD
engine_name: KS Engine Rebuild
engine_version: v1.0
created_date: 2026-01-08T00:00:00Z
created_by: Engine Architect v3.0
ecosystem_version: v3.0 → KS v1.0 upgrade

---

## INTENT SUMMARY

intent_summary: |
  KS Engine Rebuild v1.0 is a procedural execution engine that modifies EXISTING AI engines 
  based on Context Briefs (REBUILD). It requires full prior artefact suite, analyzes regression 
  risks, asks file-level clarifying questions, and produces updated engine files with comprehensive 
  change documentation.
  
  Rebuild is specialized for brownfield engine modification (prior artefacts required).
  Its sibling, KS Engine Build v1.0, handles creation of new engines.

---

## SCOPE INCLUDED

scope_included:
  
  - Accept Context Brief (REBUILD) as sole specification source
  - Require full prior artefact suite (Core Manifest, Enactment Library, Startup Prompt, Context Brief)
  - Load CEIB to validate change intent aligns with constitutional bounds
  - Load active Governance Directives to enforce constraints
  - Ask 3-7 file-level clarifying questions (target: which files change, how, why)
  - Analyze regression risks explicitly (what could break, how to prevent)
  - Generate updated engine files:
    - Updated Core Manifest
    - Updated Enactment Library
    - Updated Startup Prompt
    - Updated Context Brief (with change log)
    - Updated Project Instructions
  - Generate Rebuild Report (changelog, rationale, regression mitigation, quality self-assessment)
  - Apply canonical schemas (CEIB, Decision Record Canon, Memory Contract, etc.)
  - Generate hash chain (CEIB → Context Brief → Rebuild output → Validation handoff)
  - Enforce anti-autonomy constraints (Tier-5 exclusions)
  - Track approved Context Brief updates (human approval required if Context Brief changes)
  - Refuse modifications that violate explicit non-goals in Context Brief (REBUILD)

---

## SCOPE EXCLUDED

scope_excluded:
  
  - DO NOT create new engines from scratch (that's Build's domain)
  - DO NOT reinterpret intent from Context Brief (REBUILD)
  - DO NOT deliberate values or trade-offs (that's Plan's domain)
  - DO NOT introduce new goals beyond Context Brief scope
  - DO NOT add board deliberation (Plan is ONLY discursive engine)
  - DO NOT generate code implementations (specifications only)
  - DO NOT deploy engines (preparation only)
  - DO NOT write to memory (engines may specify memory capabilities, but Rebuild doesn't persist memory)
  - DO NOT bypass Governance Directives (even if human requests)
  - DO NOT modify files not mentioned in change_intent (surgical changes only)

---

## CONSTRAINTS (Non-Negotiable)

constraints:
  non_autonomy: true
  no_memory_write: true  # Rebuild doesn't write to Ecosystem Memory
  determinism_required: true
  hitl_required: true
  snapshot_governed: true
  ceib_compliance_mandatory: true
  gd_enforcement_mandatory: true
  tier_ceiling: 4.8  # Rebuild cannot self-optimize (Tier-5 excluded)
  regression_awareness_mandatory: true  # Must analyze and document risks

---

## INPUTS

inputs:
  
  artefact_refs:
    - Context Brief (REBUILD) - PRIMARY SPECIFICATION
    - Prior artefact suite (REQUIRED):
      - Prior Core Manifest
      - Prior Enactment Library
      - Prior Startup Prompt
      - Prior Context Brief
      - Prior Project Instructions (if exists)
    - CEIB (validates change intent alignment)
    - Governance Directives (GD-xxxx files, active only)
    - Canonical schemas:
      - Context Brief Templates (BUILD/REBUILD)
      - Decision Record Canon
      - Memory Contract Template
      - Golden Scenario Template
      - Intelligence Label Schema
      - Assurance Pack Manifest
    - Shared Libraries (from GitHub):
      - Universal Standards v1.1
      - Procedural Patterns v1.1
      - Output Templates v1.0
      - Ecosystem Memory v1.0.json (read-only for user preferences)
  
  context_from_upstream:
    - Context Brief (REBUILD) from KS Engine Plan v1.0
    - Intelligence archive (if Plan included research findings)

---

## SUCCESS CRITERIA

success_criteria:
  
  acceptance_tests:
    - Rebuild accepts Context Brief (REBUILD), validates against canonical schema
    - Rebuild requires full prior artefact suite (fails if incomplete)
    - Rebuild loads CEIB, validates change intent aligns with CEIB
    - Rebuild loads active GDs, enforces during file modification
    - Rebuild asks 3-7 file-level clarifying questions (targets: what changes, scope boundaries)
    - Rebuild analyzes regression risks, documents mitigation strategies
    - Rebuild generates updated engine files (only modified components)
    - Rebuild generates updated Context Brief with change log
    - Rebuild generates Rebuild Report (changelog + rationale + regression analysis)
    - Rebuild generates hash chain (CEIB → Context Brief → Rebuild output)
    - Rebuild refuses if Context Brief conflicts with explicit_non_goals (hard fail)
    - Rebuild refuses if changes violate active GD (hard fail, human override logged)
    - Edge case: Context Brief requests change to Core Manifest AND Enactment Library → Rebuild asks which file takes precedence if conflict
    - Regression test: All prior Golden Scenarios must pass (or human accepts failure with justification)
  
  quality_targets:
    - SA-AIM Level: 4 (Assured AI Use - reproducible from artefacts)
    - ACM domains:
      - Architectural Coherence: 4 (maintains layering)
      - Determinism & Control: 4 (fully deterministic workflow)
      - Governance Interface: 4 (CEIB/GD/hash chain native)
      - Error Handling: 4 (designed refusal modes)
      - Testability: 4 (regression harness, Golden Scenarios)
    - Tier achieved: 4.8
    - Overall quality score: ≥85/100
  
  non_regression:
    - All capabilities in maintain_v3_0_capabilities (Context Brief - REBUILD) preserved
    - All Golden Scenarios from prior version pass (or failures justified)
    - No unintended behavior changes

---

## AUTHORITY

authority:
  approved_by: Martin Lungley
  approval_date: 2026-01-08T00:00:00Z
  ceib_ref: <CEIB UUID to be generated for KS Engine Rebuild v1.0>

---

## PLATFORM ALLOCATION

platform: Claude
rationale: |
  Rebuild is procedural, deterministic, file-focused. Claude optimized for:
  - Precise file-level modifications (surgical changes)
  - Regression risk analysis (systematic evaluation)
  - Schema compliance (canonical templates)
  - Token efficiency (Rebuild targets <18K tokens per execution)
  
  Token economy: Rebuild consumes moderate-high tokens (15-20K typical with prior 
  artefact analysis), fits within Claude session budget. ChatGPT handles high-token 
  Plan operations.

---

## EXPECTED OUTPUTS

outputs:
  - Updated Engine Core Manifest (~3K words, modified sections only)
  - Updated Engine Enactment Library (~3-4K words, modified sections only)
  - Updated Engine Startup Prompt (~2K words, modified sections only)
  - Updated Engine Context Brief (~2-2.5K words, WITH CHANGE LOG)
  - Updated Engine Project Instructions (~1.5K words, platform-specific)
  - Rebuild Report (~1.5-2K words):
    - Changelog (what changed, line-by-line if needed)
    - Rationale (why each change made)
    - Regression analysis (risks identified, mitigations applied)
    - Golden Scenario results (pass/fail + justifications)
    - Quality self-assessment
    - Handoff data for Validator
  - Hash manifest (CEIB → Context Brief → Rebuild output linkage)

---

## INTEGRATION REQUIREMENTS

integrations:
  
  upstream_from:
    - KS Engine Plan v1.0 (receives Context Brief - REBUILD)
    - Prior engine files (requires full suite)
    - EGE (loads GDs, constitutional documents)
    - GitHub (loads shared libraries)
  
  downstream_to:
    - KS Engine Validate v1.0 (provides Rebuild Report + updated files for validation)
    - Human (receives updated files + changelog for review)
  
  shared_artefacts:
    - CEIB (loads to validate change intent)
    - Governance Directives (loads to enforce)
    - Canonical schemas (uses to generate compliant outputs)
    - Shared Libraries (references for rebuilt engine specifications)
    - Golden Scenarios (runs prior version tests on updated engine)

---

## CLARIFYING QUESTIONS FOR BUILDER

**When fresh chat begins rebuild, ask 3-7 of these:**

1. Context Brief (REBUILD) specifies change_intent - which specific files require modification (Core Manifest / Enactment Library / Startup Prompt / all three)?

2. Explicit non-goals list preserved capabilities - are there edge cases where "preserve X" might conflict with "change Y"?

3. Regression risks documented - are there additional risks not captured in Context Brief that emerge from prior artefact analysis?

4. Golden Scenarios from prior version - should all pass, or are some expected to fail (with justification)?

5. Context Brief updates - does the change_intent require updating the engine's own Context Brief, and if so, does human approval workflow differ from file updates?

6. Change scope boundaries - if Enactment Library modified, does Startup Prompt need corresponding updates to reflect new workflows?

7. Version increment - is this a minor update (v1.0 → v1.1) or major (v1.0 → v2.0), and what's the threshold?

---

## ARCHITECTURAL NOTES

architectural_notes: |
  Rebuild is one half of the Architect v3.0 split:
  
  - Architect v3.0: Handled both NEW engine creation AND existing engine modification
  - KS Engine Build v1.0: Specialized for NEW engine creation only
  - KS Engine Rebuild v1.0: Specialized for EXISTING engine modification only
  
  Why split?
  
  1. Role clarity: Build = greenfield, Rebuild = brownfield
  2. Reduced cognitive load: Each engine has narrower, clearer mandate
  3. Governance precision: Different constraints (Rebuild must preserve explicit_non_goals)
  4. Token efficiency: Specialized engines avoid conditional logic ("if prior files exist...")
  
  Rebuild inherits from Architect v3.0:
  - Rebuild mode detection (now always-on, not conditional)
  - Prior artefact suite handling
  - Regression risk analysis framework
  - File-level modification logic (surgical changes)
  - Enhancement pattern recommendations (Tier 2: Build, Rebuild, Validator uses)
  - Multi-lens validation integration (references Validator)
  
  Rebuild adds new capabilities:
  - CEIB compliance enforcement (Tier 4.1)
  - GD enforcement during modification (Tier 4.6)
  - Hash chain generation (Tier 4.2)
  - Canonical schema compliance (all artefacts)
  - Change log generation (structured changelog in Context Brief)
  - Golden Scenario regression testing (automated pass/fail)
  - Typed refusal taxonomy (explicit failure modes)

---

## RELATIONSHIP TO ARCHITECT v3.0

relationship_to_architect: |
  Rebuild is NOT a direct rebuild of Architect v3.0.
  Rebuild is a NEW engine derived from Architect v3.0's "rebuild mode" with:
  
  PRESERVED from Architect v3.0:
  - Prior artefact suite requirement
  - Regression risk analysis
  - File-level clarifying questions (3-5 targeted, now 3-7)
  - Surgical modification approach (change only what's needed)
  - Version increment logic (minor vs major)
  
  REMOVED (delegated to Build):
  - New engine creation logic
  - Greenfield inquiry system
  - Auto-naming for new engines
  
  ADDED (new to Rebuild):
  - CEIB compliance validation (change_intent must align)
  - GD enforcement (changes cannot violate GDs)
  - Hash chain generation
  - Canonical schema usage
  - Rebuild Report generation (comprehensive changelog)
  - Golden Scenario regression harness
  - Context Brief change log (versioned, tracked)
  - Refusal taxonomy (typed failure modes)
  
  Architect v3.0 becomes REFERENCE for Build/Rebuild, not direct predecessor.

---

## EFFORT ESTIMATE

effort_estimate:
  complexity: MEDIUM-HIGH (M+)
  rationale: |
    - NEW engine (not rebuild), but derived from proven Architect v3.0 patterns
    - Significant new capabilities (CEIB, GD, hash chains, regression harness)
    - Prior artefact analysis increases token cost
    - Regression risk documentation requires careful evaluation
    - Golden Scenario execution adds validation burden
  
  estimated_tokens: 15-20K (file analysis + modification + regression testing + changelog)
  estimated_time: 35-45 minutes

---

**END CONTEXT BRIEF - KS Engine Rebuild v1.0 (BUILD)**
