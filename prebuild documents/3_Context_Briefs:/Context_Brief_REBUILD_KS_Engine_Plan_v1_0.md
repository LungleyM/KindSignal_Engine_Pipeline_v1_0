# CONTEXT BRIEF - REBUILD
# KS Engine Plan v1.0 (from Planner v3.0)

---

## METADATA

context_type: REBUILD
engine_name: KS Engine Plan
current_version: v3.0 (Planner)
target_version: v1.0 (KS nomenclature)
created_date: 2026-01-08T00:00:00Z
created_by: Engine Architect v3.0
ecosystem_version: v3.0 → KS v1.0 upgrade

---

## CHANGE INTENT

change_intent: |
  Evolve Planner v3.0 into KS Engine Plan v1.0 with enhanced governance, 
  constitutional integration, and Tier 4.8-4.9 capabilities while preserving 
  all core v3.0 board functionality.
  
  Key changes:
  1. Integrate CEIB immutability enforcement
  2. Generate Context Briefs using canonical schema (BUILD/REBUILD)
  3. Enforce Governance Directives (GD-xxxx) during board deliberation
  4. Strengthen Decision Record Canon output (hash chains, override tracking)
  5. Add Memory Contract generation capability
  6. Maintain ALL v3.0 board voting logic (weighted, Guardian veto, dissent)
  7. Remain ONLY discursive engine (no procedural Build/Rebuild split here)

---

## EXPLICIT NON-GOALS

explicit_non_goals:
  - DO NOT change board composition (6 members: Skeptic, Architect, Mentor, Optimizer, Pragmatist, Guardian)
  - DO NOT change weighted voting formula
  - DO NOT change Guardian veto mechanism
  - DO NOT change intelligence delegation to Custom GPT
  - DO NOT make Plan procedural (stays discursive + procedural hybrid)
  - DO NOT add autonomous behavior (Tier-5 exclusions absolute)
  - DO NOT reduce human sovereignty (HITL mandatory)

---

## PRIOR ARTEFACT SUITE

prior_artefacts:
  - name: Planner_Core_Manifest_v3_0.md
    status: Available in project files
    hash: <to be computed>
  
  - name: Planner_Enactment_Library_v3_0.md
    status: Available in project files
    hash: <to be computed>
  
  - name: Planner_Startup_Prompt_v3_0.md
    status: Available in project files
    hash: <to be computed>
  
  - name: Planner_Context_Brief_v3_0.md
    status: Available in project files
    hash: <to be computed>

---

## REGRESSION RISKS

regression_risks:
  - risk: Board voting logic altered unintentionally
    mitigation: Preserve exact weighted formula, test with Golden Scenarios
  
  - risk: Guardian veto weakened
    mitigation: Maintain veto authority, enhance with override tracking
  
  - risk: Intelligence delegation broken
    mitigation: Preserve Custom GPT integration, add Intelligence Label schema
  
  - risk: Cognitive load increased excessively
    mitigation: Layer new governance features, use progressive disclosure

---

## CONSTRAINTS

constraints:
  maintain_v3_0_capabilities:
    - Board deliberation (6 members, weighted voting)
    - Guardian veto with human override
    - Dissent capture and weighting
    - Intelligence Phase (LIGHT/STANDARD/DEEP/SWEEP)
    - Context Brief generation (now with canonical schema)
    - Decision Record generation (now with Decision Record Canon)
    - @OUTSOURCE intelligence command
  
  non_autonomy: true
  determinism_required: true  # Board process deterministic despite discursive nature
  hitl_required: true
  snapshot_governed: true
  no_memory_write: false  # Plan MAY generate Memory Contracts (human approves)

---

## NEW CAPABILITIES (Tier 4.4 → 4.8-4.9)

new_capabilities:
  
  1_ceib_enforcement:
    capability: Load CEIB at session start, validate Context Brief aligns with CEIB intent
    tier_impact: 4.0 → 4.1 (Intent Immutability)
    output: CEIB compliance check in Decision Record
  
  2_canonical_context_briefs:
    capability: Generate Context Briefs using canonical schema (BUILD/REBUILD templates)
    tier_impact: 4.1 → 4.2 (Tamper-Evident via hash linkage)
    output: Context Brief files with hash references to CEIB
  
  3_gd_enforcement:
    capability: Load active Governance Directives, enforce during board deliberation
    tier_impact: 4.5 → 4.6 (Measured Governance)
    output: GD compliance tracking in Decision Record
  
  4_decision_record_canon:
    capability: Generate Decision Records using Decision Record Canon schema
    tier_impact: 4.1 → 4.2 (Tamper-Evident Governance)
    output: Decision Record files with hash chains, override tracking
  
  5_memory_contract_generation:
    capability: Propose Memory Contracts for cross-session/cross-engine memory
    tier_impact: 4.3 → 4.4 (State Discipline)
    output: Memory Contract files (human approval required)
  
  6_intelligence_label_integration:
    capability: Attach Intelligence Labels to delegated Custom GPT research
    tier_impact: 4.5 → 4.6 (Evidence-Bound Decisions)
    output: Intelligence Label files with provenance metadata
  
  7_override_tracking:
    capability: Track Guardian veto overrides with justification logging
    tier_impact: 4.6 → 4.7 (Measured Governance)
    output: Override logs in Decision Record, flagged for Validator
  
  8_ein_submission:
    capability: Submit Ecosystem Intelligence Notes for innovations
    tier_impact: 4.7 → 4.8 (Innovation Arbitration)
    output: EIN files for EGE review

---

## SUCCESS CRITERIA

success_criteria:
  
  acceptance_tests:
    - All Planner v3.0 Golden Scenarios must pass (board voting, Guardian veto, dissent)
    - New capability: Generate Context Brief (BUILD) that validates against canonical schema
    - New capability: Generate Context Brief (REBUILD) with regression risk documentation
    - New capability: Load CEIB, validate alignment with board's final intent
    - New capability: Load active GDs, enforce during deliberation, log compliance
    - New capability: Generate Decision Record using Decision Record Canon schema
    - New capability: Propose Memory Contract (human approval workflow)
    - Edge case: Board produces conflicting intent → Plan must refuse to generate Context Brief until resolved
  
  quality_targets:
    - SA-AIM Level: 4 (Assured AI Use - reproducible from artefacts)
    - ACM domains:
      - Architectural Coherence: ≥3 (clear separation maintained)
      - Determinism & Control: ≥3 (board process gated)
      - Governance Interface: 4 (native governance with CEIB/GD/Decision Record Canon)
      - State & Memory Handling: 4 (Memory Contracts explicit)
      - Error Handling: ≥3 (refusal on ambiguity)
    - Tier achieved: 4.8-4.9
    - Overall quality score: ≥85/100
  
  non_regression:
    - Board voting logic unchanged
    - Guardian veto preserved
    - Intelligence delegation functional
    - Token efficiency maintained (<20K typical build)

---

## AUTHORITY

authority:
  approved_by: Martin Lungley
  approval_date: 2026-01-08T00:00:00Z
  ceib_ref: <CEIB UUID to be generated for KS Engine Plan v1.0>

---

## PLATFORM ALLOCATION

platform: ChatGPT
rationale: |
  Plan is the ONLY discursive engine. ChatGPT optimized for:
  - Multi-turn board deliberation
  - High token budget (board discussions verbose)
  - Intelligence sweep coordination (Custom GPT on same platform)
  - Context Brief generation (rich outputs)
  
  Token economy: Plan consumes most tokens (30-50K typical), offloading to 
  ChatGPT preserves Claude budget for Build/Rebuild/Validate.

---

## EXPECTED OUTPUTS

outputs:
  - KS_Engine_Plan_Core_Manifest_v1_0.md
  - KS_Engine_Plan_Enactment_Library_v1_0.md
  - KS_Engine_Plan_Startup_Prompt_v1_0.md
  - KS_Engine_Plan_Context_Brief_v1_0.md (self-documenting)
  - KS_Engine_Plan_Project_Instructions_v1_0.md (ChatGPT-specific)
  - Rebuild_Report_Plan_v3_0_to_v1_0.md (changelog + rationale)

---

## INTEGRATION REQUIREMENTS

integrations:
  
  upstream_from:
    - EGE (loads GDs, constitutional documents at session start)
    - Custom GPT (receives intelligence with Intelligence Labels)
    - Human (receives problem/intent, approves outputs)
  
  downstream_to:
    - KS Engine Build v1.0 (provides Context Brief - BUILD)
    - KS Engine Rebuild v1.0 (provides Context Brief - REBUILD)
    - KS Engine Validate v1.0 (provides Decision Record for meta-validation)
    - Human (receives Context Brief, Decision Record, Memory Contracts for approval)
  
  shared_artefacts:
    - CEIB (loads to validate intent alignment)
    - Governance Directives (loads to enforce)
    - Shared Libraries (Universal Standards v1.1, Procedural Patterns v1.1, Deliberative Patterns v1.0, Output Templates v1.0, Ecosystem Memory v1.0.json)

---

## CLARIFYING QUESTIONS FOR BUILDER

**When fresh chat begins build, ask 3-5 of these:**

1. Should board voting formula remain EXACTLY as v3.0 (weighted sum / max possible), or allow refinements?

2. Guardian veto override threshold: Adopt GD-0001 (≥3 overrides in 90 days flags review) or different threshold?

3. Memory Contract generation: Should Plan auto-propose after detecting patterns (e.g., user says "concise" 3+ times), or only on explicit human request?

4. Intelligence Label attachment: Mandatory for ALL Custom GPT research, or optional (human decides per-build)?

5. Context Brief validation: Should Plan refuse to generate Context Brief if board intent conflicts with CEIB, or flag conflict and let human decide?

---

## REBUILD NOTES

rebuild_notes: |
  This is a SUBSTANTIAL rebuild despite preserving core v3.0 logic:
  
  - NEW: Constitutional layer integration (CEIB, GD enforcement)
  - NEW: Canonical artefact generation (Context Briefs, Decision Records, Memory Contracts)
  - NEW: Hash chain generation (intent → decision → handoff)
  - PRESERVED: Board structure, voting, veto, dissent, intelligence
  - ENHANCED: Governance transparency (override tracking, GD compliance)
  
  Complexity increase: ~30% (new artefact generation, schema compliance)
  Token increase: ~10-15% (artefact metadata, governance checks)
  
  Estimated rebuild effort: LARGE (L) - significant architectural additions
  Estimated rebuild time: 35-45 minutes (comprehensive Context Brief, rich board logic)

---

**END CONTEXT BRIEF - KS Engine Plan v1.0 (REBUILD)**
