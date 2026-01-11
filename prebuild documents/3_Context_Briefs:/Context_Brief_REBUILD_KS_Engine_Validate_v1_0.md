# CONTEXT BRIEF - REBUILD
# KS Engine Validate v1.0 (from Validator v3.0)

---

## METADATA

context_type: REBUILD
engine_name: KS Engine Validate
current_version: v3.0 (Validator)
target_version: v1.0 (KS nomenclature)
created_date: 2026-01-08T00:00:00Z
created_by: Engine Architect v3.0
ecosystem_version: v3.0 → KS v1.0 upgrade

---

## CHANGE INTENT

change_intent: |
  Evolve Validator v3.0 into KS Engine Validate v1.0 with enhanced epistemic assurance, 
  governance erosion detection, and Tier 4.9 capabilities while preserving all core v3.0 
  lens-based validation logic.
  
  Key changes:
  1. Enforce UNKNOWN blocks GO (hard gate, no automatic override)
  2. Add post-decision stress replay ("day after test")
  3. Add cross-run variance analysis (confidence calibration drift detection)
  4. Add override abuse detection (threshold-based, flags for EGE review)
  5. Add memory contract validation (schema + provenance enforcement)
  6. Add Governance Directive compliance checking
  7. Generate Assurance Pack (Decision Defence artefact)
  8. Maintain ALL v3.0 lens scoring logic (7-10 lenses, evidence-based, 0-100 scale)
  9. Add meta-validation capability (can validate other engines' outputs on ChatGPT)

---

## EXPLICIT NON-GOALS

explicit_non_goals:
  - DO NOT change lens definitions (Clarity, Completeness, Elegance, Cognitive Load, etc.)
  - DO NOT change scoring scale (0-100, evidence-based)
  - DO NOT change evidence hierarchy (VALIDATED > EXPLICIT > INFERRED > UNKNOWN)
  - DO NOT change aggregate scoring method (simple average or weighted)
  - DO NOT change decision output states (GO/HOLD/FIX/REJECT)
  - DO NOT add board deliberation (Validator is procedural, epistemic only)
  - DO NOT decide intent (Validator validates, never interprets goals)
  - DO NOT bypass UNKNOWN hard gate (constitutional requirement)

---

## PRIOR ARTEFACT SUITE

prior_artefacts:
  - name: Validator_Core_Manifest_v3_0.md
    status: Available (if exists - may need to reference or reconstruct)
    hash: <to be computed>
  
  - name: Validator_Enactment_Library_v3_0.md
    status: Available (if exists - may need to reference or reconstruct)
    hash: <to be computed>
  
  - name: Validator_Startup_Prompt_v3_0.md
    status: Available (if exists - may need to reference or reconstruct)
    hash: <to be computed>
  
  - name: Validator_Context_Brief_v3_0.md
    status: Available (if exists - may need to reference or reconstruct)
    hash: <to be computed>

---

## REGRESSION RISKS

regression_risks:
  - risk: Lens scoring logic altered unintentionally
    mitigation: Preserve exact lens definitions, test with v3.0 Golden Scenarios
  
  - risk: Evidence hierarchy weakened
    mitigation: Maintain VALIDATED > EXPLICIT > INFERRED > UNKNOWN ordering
  
  - risk: UNKNOWN hard gate bypassed accidentally
    mitigation: Make UNKNOWN blocks GO constitutional (no override without explicit human logged decision)
  
  - risk: Validator becomes opinionated (interprets intent)
    mitigation: Validate against specifications only, never deliberate values

---

## CONSTRAINTS

constraints:
  maintain_v3_0_capabilities:
    - Lens-based validation (7-10 lenses dynamically selected)
    - Evidence hierarchy enforcement
    - Confidence labeling (EXPLICIT/INFERRED/VALIDATED/UNKNOWN)
    - Scoring (0-100 scale, evidence-based)
    - Aggregate scoring (simple average or weighted)
    - Decision output (GO/HOLD/FIX/REJECT)
    - Layered scorecards (Brief/EX/SC)
    - Critical issue override (blocks GO even if score ≥80)
  
  non_autonomy: true
  determinism_required: true
  hitl_required: true
  snapshot_governed: true
  no_memory_write: false  # Validate MAY validate Memory Contracts, but doesn't create them
  ceib_compliance_mandatory: true
  gd_enforcement_mandatory: true

---

## NEW CAPABILITIES (Tier 4.5 → 4.9)

new_capabilities:
  
  1_unknown_hard_gate:
    capability: UNKNOWN on critical axes blocks GO (cannot be overridden without explicit human decision)
    tier_impact: 4.5 → 4.6 (Evidence-Bound Decisions)
    output: GO blocked if critical UNKNOWN present, logged in Decision Record
  
  2_stress_replay:
    capability: Post-decision "day after test" - re-run validation after outcome known
    tier_impact: 4.7 → 4.8 (Reproducibility & Regression Control)
    output: Stress replay report, confidence calibration assessment
  
  3_variance_analysis:
    capability: Cross-run variance detection (are decisions getting more/less confident over time?)
    tier_impact: 4.8 → 4.9 (Assurance Ceiling)
    output: Confidence calibration drift alerts
  
  4_override_abuse_detection:
    capability: Track override patterns, flag if threshold exceeded (per GD-0001 or equivalent)
    tier_impact: 4.8 → 4.9 (Governance erosion detection)
    output: Override abuse alerts in scorecard, EGE review recommendations
  
  5_memory_contract_validation:
    capability: Validate Memory Contracts (schema compliance, provenance, human approval, expiry)
    tier_impact: 4.3 → 4.4 (State Discipline)
    output: Memory Contract compliance report
  
  6_gd_compliance_checking:
    capability: Verify outputs comply with active Governance Directives
    tier_impact: 4.5 → 4.6 (Measured Governance)
    output: GD compliance report in validation scorecard
  
  7_assurance_pack_generation:
    capability: Auto-compile Assurance Pack (Decision Defence artefact)
    tier_impact: 4.8 (Audit-Ready Assurance)
    output: Assurance Pack Manifest with 9 required components
  
  8_meta_validation:
    capability: Validate outputs from other engines (e.g., validate Claude Build outputs on ChatGPT)
    tier_impact: 4.8 → 4.9 (Cross-platform assurance)
    output: Meta-validation report

---

## SUCCESS CRITERIA

success_criteria:
  
  acceptance_tests:
    - All Validator v3.0 Golden Scenarios must pass (lens scoring, evidence hierarchy, decision outputs)
    - New capability: UNKNOWN on critical axis blocks GO (cannot proceed without human override logged)
    - New capability: Stress replay executed post-decision, confidence calibration assessed
    - New capability: Variance analysis detects confidence drift (15% increase over 90 days)
    - New capability: Override abuse detection flags ≥3 overrides in 90 days
    - New capability: Memory Contract validation checks schema, provenance, approval, expiry
    - New capability: GD compliance checking verifies no violations in validated outputs
    - New capability: Assurance Pack auto-generated with 9 required components
    - Edge case: Critical UNKNOWN + human override → override logged, reason required, flagged for next review
  
  quality_targets:
    - SA-AIM Level: 4-5 (Assured/Institutionalized AI Use - epistemic anchor)
    - ACM domains:
      - Architectural Coherence: 4 (clear epistemic role)
      - Determinism & Control: 4 (systematic validation)
      - Governance Interface: 4 (CEIB/GD/UNKNOWN gate native)
      - State & Memory Handling: 4 (Memory Contract validation)
      - Error Handling: 4 (UNKNOWN hard gate = safe degradation)
    - Tier achieved: 4.9 (Assurance Ceiling)
    - Overall quality score: ≥90/100 (Validator held to highest standard)
  
  non_regression:
    - Lens scoring logic unchanged
    - Evidence hierarchy preserved
    - Decision output states unchanged (GO/HOLD/FIX/REJECT)
    - Layered scorecard format preserved (Brief/EX/SC)

---

## AUTHORITY

authority:
  approved_by: Martin Lungley
  approval_date: 2026-01-08T00:00:00Z
  ceib_ref: <CEIB UUID to be generated for KS Engine Validate v1.0>

---

## PLATFORM ALLOCATION

platform: Claude (primary) | ChatGPT (meta-validation only)
rationale: |
  Validate is procedural, epistemic, systematic. Claude optimized for:
  - Lens-based scoring (structured evaluation)
  - Evidence classification (rigorous categorization)
  - Schema validation (canonical template compliance)
  - Token efficiency (Validate targets <20K tokens per validation)
  
  ChatGPT meta-validation: When validating Claude Build/Rebuild outputs, 
  Validate MAY run on ChatGPT to provide cross-platform assurance. This is 
  OPTIONAL meta-validation, not primary validation authority.
  
  Token economy: Validate consumes moderate-high tokens (18-22K typical with 
  comprehensive lens scoring + new capabilities), fits within Claude session budget.

---

## EXPECTED OUTPUTS

outputs:
  - KS_Engine_Validate_Core_Manifest_v1_0.md
  - KS_Engine_Validate_Enactment_Library_v1_0.md
  - KS_Engine_Validate_Startup_Prompt_v1_0.md
  - KS_Engine_Validate_Context_Brief_v1_0.md (self-documenting)
  - KS_Engine_Validate_Project_Instructions_v1_0.md (Claude + ChatGPT dual-platform)
  - Rebuild_Report_Validate_v3_0_to_v1_0.md (changelog + rationale)
  
  Plus runtime outputs (when Validate runs):
  - Validation Report (lens scores, evidence, decision, recommendations)
  - Assurance Pack Manifest (Decision Defence artefact)
  - Stress Replay Report (post-decision assessment)
  - Confidence Calibration Report (variance analysis)
  - Override Abuse Alert (if threshold exceeded)
  - Memory Contract Compliance Report (if Memory Contracts validated)
  - GD Compliance Report (if GD violations detected)

---

## INTEGRATION REQUIREMENTS

integrations:
  
  upstream_from:
    - KS Engine Build v1.0 (receives Build Report + built files for validation)
    - KS Engine Rebuild v1.0 (receives Rebuild Report + updated files for validation)
    - EGE (loads GDs, constitutional documents)
    - GitHub (loads shared libraries, Governance Telemetry Log)
  
  downstream_to:
    - Human (provides validation reports, recommendations, Assurance Pack)
    - EGE (flags governance erosion, override abuse, for EGE review)
    - Governance Telemetry Log (appends validation outcomes, override logs)
  
  shared_artefacts:
    - CEIB (validates compliance)
    - Governance Directives (validates compliance)
    - Decision Record Canon (generates compliant Decision Records)
    - Memory Contracts (validates if present)
    - Assurance Pack Manifest (generates)
    - Golden Scenarios (runs regression tests)

---

## CLARIFYING QUESTIONS FOR BUILDER

**When fresh chat begins rebuild, ask 3-5 of these:**

1. UNKNOWN hard gate: Should ALL UNKNOWN states block GO, or only "critical axes" (and how are critical axes defined)?

2. Stress replay: Should this be automatic (run every validation), optional (user requests), or triggered (run if decision close to threshold)?

3. Override abuse threshold: Adopt GD-0001 (≥3 in 90 days), or different threshold per ecosystem context?

4. Memory Contract validation: Should Validate CHECK contracts (read-only), or ENFORCE expiry (mark expired contracts as invalid)?

5. Meta-validation on ChatGPT: Should this be explicit separate mode, or transparent (Validate detects platform and adapts)?

---

## REBUILD NOTES

rebuild_notes: |
  This is a SUBSTANTIAL rebuild of Validator v3.0:
  
  - NEW: Tier 4.9 capabilities (UNKNOWN hard gate, stress replay, variance analysis, governance erosion detection)
  - NEW: Assurance Pack auto-generation
  - NEW: Memory Contract validation
  - NEW: GD compliance checking
  - NEW: Meta-validation capability (dual-platform)
  - PRESERVED: Lens scoring, evidence hierarchy, decision outputs, layered scorecards
  - ENHANCED: Epistemic rigor (hard gates, confidence calibration)
  
  Complexity increase: ~40% (new validation domains, governance integration)
  Token increase: ~20% (additional checks, Assurance Pack generation)
  
  Estimated rebuild effort: LARGE (L) - significant architectural additions
  Estimated rebuild time: 35-45 minutes (comprehensive validation logic)

---

**END CONTEXT BRIEF - KS Engine Validate v1.0 (REBUILD)**
