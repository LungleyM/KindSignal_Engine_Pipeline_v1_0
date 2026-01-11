# CONTEXT BRIEF - BUILD
# KS Engine Build v1.0 (New Engine Creation)

---

## METADATA

context_type: BUILD
engine_name: KS Engine Build
engine_version: v1.0
created_date: 2026-01-08T00:00:00Z
created_by: Engine Architect v3.0
ecosystem_version: v3.0 → KS v1.0 upgrade

---

## INTENT SUMMARY

intent_summary: |
  KS Engine Build v1.0 is a procedural execution engine that constructs NEW AI engines 
  deterministically from Context Briefs (BUILD). It operates strictly within provided 
  specifications, asks clarifying questions ONLY to resolve ambiguity, and produces 
  production-ready engine files with constitutional compliance.
  
  Build is specialized for greenfield engine creation (no prior artefacts required).
  Its sibling, KS Engine Rebuild v1.0, handles modification of existing engines.

---

## SCOPE INCLUDED

scope_included:
  
  - Accept Context Brief (BUILD) as sole specification source
  - Load CEIB to validate intent alignment
  - Load active Governance Directives to enforce constraints
  - Ask 3-5 clarifying questions to resolve ambiguity (NOT to scope alternatives)
  - Generate 3-component engine architecture:
    - Core Manifest (~3K words)
    - Enactment Library (~3-4K words)
    - Startup Prompt (~2K words)
  - Generate Context Brief for the built engine (self-documenting)
  - Generate Project Instructions (platform-specific: Claude/ChatGPT)
  - Apply canonical schemas (CEIB, Decision Record Canon, Memory Contract, etc.)
  - Generate hash chain (CEIB → Context Brief → Build output → Validation handoff)
  - Enforce anti-autonomy constraints (Tier-5 exclusions)
  - Produce Build Report (summary, quality self-assessment, handoff to Validator)
  - Refuse partial/ambiguous builds (fail-safe on insufficient specification)

---

## SCOPE EXCLUDED

scope_excluded:
  
  - DO NOT modify existing engines (that's Rebuild's domain)
  - DO NOT reinterpret intent from Context Brief
  - DO NOT deliberate values or trade-offs (that's Plan's domain)
  - DO NOT introduce new goals beyond Context Brief scope
  - DO NOT add board deliberation (Plan is ONLY discursive engine)
  - DO NOT generate code implementations (specifications only)
  - DO NOT deploy engines (preparation only)
  - DO NOT write to memory (engines may specify memory capabilities, but Build doesn't persist memory)
  - DO NOT bypass Governance Directives (even if human requests)

---

## CONSTRAINTS (Non-Negotiable)

constraints:
  non_autonomy: true
  no_memory_write: true  # Build doesn't write to Ecosystem Memory
  determinism_required: true
  hitl_required: true
  snapshot_governed: true
  ceib_compliance_mandatory: true
  gd_enforcement_mandatory: true
  tier_ceiling: 4.8  # Build cannot self-optimize (Tier-5 excluded)

---

## INPUTS

inputs:
  
  artefact_refs:
    - Context Brief (BUILD) - PRIMARY SPECIFICATION
    - CEIB (validates intent alignment)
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
    - Context Brief (BUILD) from KS Engine Plan v1.0
    - Intelligence archive (if Plan included research findings)

---

## SUCCESS CRITERIA

success_criteria:
  
  acceptance_tests:
    - Build accepts Context Brief (BUILD), validates against canonical schema
    - Build loads CEIB, validates Context Brief intent aligns with CEIB
    - Build loads active GDs, enforces during file generation
    - Build asks 3-5 clarifying questions (targets ambiguity resolution, not feature invention)
    - Build generates 3-component engine (Core Manifest, Enactment Library, Startup Prompt)
    - Build generates Context Brief for the built engine (self-documenting)
    - Build generates Project Instructions (platform-appropriate)
    - Build generates hash chain (CEIB → Context Brief → Build output)
    - Build produces Build Report with quality self-assessment
    - Build refuses if Context Brief conflicts with CEIB (hard fail, no override)
    - Build refuses if Context Brief violates active GD (hard fail, human override logged)
    - Edge case: Ambiguous Context Brief → Build asks clarifying questions, doesn't assume
  
  quality_targets:
    - SA-AIM Level: 4 (Assured AI Use - reproducible from artefacts)
    - ACM domains:
      - Architectural Coherence: 4 (explicit layering enforced)
      - Determinism & Control: 4 (fully deterministic workflow)
      - Governance Interface: 4 (CEIB/GD/hash chain native)
      - Error Handling: 4 (designed refusal modes)
      - Testability: ≥3 (Golden Scenarios specified)
    - Tier achieved: 4.8
    - Overall quality score: ≥85/100
  
  non_regression:
    - NOT APPLICABLE (greenfield engine, no prior version)

---

## AUTHORITY

authority:
  approved_by: Martin Lungley
  approval_date: 2026-01-08T00:00:00Z
  ceib_ref: <CEIB UUID to be generated for KS Engine Build v1.0>

---

## PLATFORM ALLOCATION

platform: Claude
rationale: |
  Build is procedural, deterministic, focused. Claude optimized for:
  - Structured file generation (3-component architecture)
  - Schema compliance (canonical templates)
  - Token efficiency (Build targets <15K tokens per execution)
  - Systematic validation (CEIB/GD enforcement)
  
  Token economy: Build consumes moderate tokens (12-18K typical), fits within 
  Claude session budget. ChatGPT handles high-token Plan operations.

---

## EXPECTED OUTPUTS

outputs:
  - Built Engine Core Manifest (~3K words)
  - Built Engine Enactment Library (~3-4K words)
  - Built Engine Startup Prompt (~2K words)
  - Built Engine Context Brief (~2-2.5K words, self-documenting)
  - Built Engine Project Instructions (~1.5K words, platform-specific)
  - Build Report (~1K words, summary + quality self-assessment + handoff data)
  - Hash manifest (CEIB → Context Brief → Build output linkage)

---

## INTEGRATION REQUIREMENTS

integrations:
  
  upstream_from:
    - KS Engine Plan v1.0 (receives Context Brief - BUILD)
    - EGE (loads GDs, constitutional documents)
    - GitHub (loads shared libraries)
  
  downstream_to:
    - KS Engine Validate v1.0 (provides Build Report + built files for validation)
    - Human (receives built files for review)
  
  shared_artefacts:
    - CEIB (loads to validate intent)
    - Governance Directives (loads to enforce)
    - Canonical schemas (uses to generate compliant outputs)
    - Shared Libraries (references for built engine specifications)

---

## CLARIFYING QUESTIONS FOR BUILDER

**When fresh chat begins build, ask 3-5 of these:**

1. Context Brief specifies engine scope - are there any ambiguous boundaries where "included" vs "excluded" is unclear?

2. Success criteria list acceptance tests - are expected behaviors sufficiently concrete, or do edge cases need specification?

3. Platform allocation states [Claude/ChatGPT] - if dual-platform, which components run where?

4. Constraints include "no memory write" - does the built engine SPECIFY memory capabilities (for others to use), or is memory completely excluded?

5. Integration requirements mention [upstream engine] - what's the expected handoff format (file types, metadata required)?

---

## ARCHITECTURAL NOTES

architectural_notes: |
  Build is one half of the Architect v3.0 split:
  
  - Architect v3.0: Handled both NEW engine creation AND existing engine modification
  - KS Engine Build v1.0: Specialized for NEW engine creation only
  - KS Engine Rebuild v1.0: Specialized for EXISTING engine modification only
  
  Why split?
  
  1. Role clarity: Build = greenfield, Rebuild = brownfield
  2. Reduced cognitive load: Each engine has narrower, clearer mandate
  3. Governance precision: Different constraints (Build has no prior artefacts to preserve)
  4. Token efficiency: Specialized engines avoid conditional logic ("if prior files exist...")
  
  Build inherits from Architect v3.0:
  - 3-component architecture standard
  - Enhancement pattern recommendations (Tier 2: Build, Rebuild, Validator uses)
  - Multi-lens validation (7-10 lenses typical)
  - Auto-naming system (PascalCase, 2-3 words)
  - Copyright block (KIND SIGNAL 10™)
  
  Build adds new capabilities:
  - CEIB compliance enforcement (Tier 4.1)
  - GD enforcement during generation (Tier 4.6)
  - Hash chain generation (Tier 4.2)
  - Canonical schema compliance (all artefacts)
  - Typed refusal taxonomy (explicit failure modes)

---

## RELATIONSHIP TO ARCHITECT v3.0

relationship_to_architect: |
  Build is NOT a direct rebuild of Architect v3.0.
  Build is a NEW engine derived from Architect v3.0's "new build mode" with:
  
  PRESERVED from Architect v3.0:
  - Inquiry system (5-7 questions, educational tooltips)
  - Enhancement pattern recommender (tier-based)
  - Multi-lens validation integration (references Validator)
  - Auto-naming algorithm
  - 3-component + Context Brief output structure
  - Token management protocol
  
  REMOVED (delegated to Rebuild):
  - Rebuild mode detection
  - Prior artefact suite handling
  - Regression risk analysis
  - File-level modification logic
  
  ADDED (new to Build):
  - CEIB compliance validation
  - GD enforcement
  - Hash chain generation
  - Canonical schema usage
  - Build Report generation (handoff to Validator)
  - Refusal taxonomy (typed failure modes)
  
  Architect v3.0 becomes REFERENCE for Build/Rebuild, not direct predecessor.

---

## EFFORT ESTIMATE

effort_estimate:
  complexity: MEDIUM-HIGH (M+)
  rationale: |
    - NEW engine (not rebuild), but derived from proven Architect v3.0 patterns
    - Significant new capabilities (CEIB, GD, hash chains)
    - Canonical schema compliance increases precision requirements
    - Refusal logic requires careful design (fail-safe on ambiguity)
  
  estimated_tokens: 15-18K (file generation + schema compliance + clarifying Q&A)
  estimated_time: 30-40 minutes

---

**END CONTEXT BRIEF - KS Engine Build v1.0 (BUILD)**
