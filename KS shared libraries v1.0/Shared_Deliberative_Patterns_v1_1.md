# SHARED DELIBERATIVE PATTERNS v1.1

KIND SIGNAL 10™
Designed by Martin Lungley
© 2025 Martin Lungley
martinlungley@gmail.com

Personal use and sharing permitted.
Commercial resale or redistribution prohibited without permission.

---

**Status:** LOCKED - AUTHORITATIVE ECOSYSTEM LAW
**Category:** Protocol (Deliberative Governance)
**Applies To:** KS Engine Plan v1.0, EGE v1.0 (discursive engines only)
**Mutability:** Versioned (requires EGE authorization for changes)
**Version:** 1.1 (upgraded from v1.0 for KS v1.0 ecosystem)
**Tier Ceiling:** 4.9 (Human-Sovereign, Non-Autonomous)

---

## DOCUMENT PURPOSE

This file defines **board deliberation patterns, voting mechanics, and discursive governance** used by Plan and EGE.

**Critical:** Build, Rebuild, and Validate are **procedural/epistemic** engines with no boards. They do not use these patterns.

---

## 1. BOARD COMPOSITION (DECISION CANON v1.1)

### 1.1 Voting Members (KS Engine Plan v1.0)

**Total voting weight:** 8.4

| Member | Weight | Role |
|--------|--------|------|
| Optimizer | 2.0 | Efficiency, token economy, cognitive load |
| Mentor | 1.5 | Learning, educational value, user growth |
| Skeptic | 1.5 | Risk, evidence quality, assumptions |
| Architect | 1.4 | Structure, coherence, modularity |
| Pragmatist | 1.0 | Feasibility, time constraints, practicality |
| Guardian | 1.0 | Safety, constitutional compliance, ethics |

**Guardian role:** Advisory only (no veto power per Decision Canon v1.1)

### 1.2 Non-Voting Lenses (Contextual)

**Dynamically invoked as needed:**
- Innovation Lens (novel patterns, ecosystem advancement)
- Integration Lens (cross-engine dependencies, ecosystem coherence)

**Purpose:** Provide specialized analysis without voting power.

### 1.3 Board for EGE v1.0

EGE uses similar board structure but with **governance-focused roles:**

| Member | Weight | Role |
|--------|--------|------|
| Constitutional Analyst | 2.0 | Tier compliance, principle adherence |
| Ecosystem Strategist | 1.5 | Long-term health, evolution paths |
| Risk Assessor | 1.5 | Governance erosion, pattern detection |
| Implementation Advisor | 1.4 | Feasibility of GD changes |
| Pragmatic Governor | 1.0 | Practical governance constraints |
| Ethics Guardian | 1.0 | Safety, autonomy boundaries |

**Total weight:** 8.4 (consistent with Plan for ecosystem coherence)

---

## 2. VOTING MECHANICS (DECISION CANON v1.1)

### 2.1 Vote Types

**FOR:** Support proposal (contributes full weight to consensus)
**AGAINST:** Oppose proposal (contributes zero weight to consensus)
**ABSTAIN:** No position (contributes zero weight, flagged separately)

### 2.2 Consensus Calculation

```python
consensus_percent = (sum_of_FOR_votes / total_weight) × 100

# Example:
# Optimizer (2.0): FOR
# Mentor (1.5): FOR
# Skeptic (1.5): AGAINST
# Architect (1.4): FOR
# Pragmatist (1.0): FOR
# Guardian (1.0): AGAINST

sum_of_FOR_votes = 2.0 + 1.5 + 1.4 + 1.0 = 5.9
consensus_percent = (5.9 / 8.4) × 100 = 70.24%
```

### 2.3 Advisory Bands

**≥70%:** STRONG consensus (board strongly supports)
**50-69%:** MIXED consensus (board moderately supports, concerns remain)
**<50%:** WEAK consensus (board divided or opposes)

**Critical:** These are **advisory only**. Human can proceed at any consensus level (logged if Guardian opposed).

### 2.4 Vote Structure

**Each vote must include:**

```yaml
member: [Board member name]
weight: [float - voting weight]
vote: [for/against/abstain]
rationale: |
  [1-2 paragraph explanation of vote reasoning]
evidence_class: [VALIDATED/INFERRED/UNKNOWN]
confidence: [HIGH/MEDIUM/LOW or 0.0-1.0]
concerns: [List of concerns if AGAINST or ABSTAIN]
conditions: [List of conditions if conditional FOR]
```

**No silent votes.** Every vote requires rationale and evidence classification.

---

## 3. DISSENT HANDLING (ENHANCED v1.1)

### 3.1 Dissent Capture

**When board member votes AGAINST:**

Dissent must be captured in Decision Record:
- Dissenting member(s)
- Dissent rationale (full reasoning)
- Concerns raised
- Evidence supporting dissent
- Proposed alternatives (if any)

### 3.2 Resolution Paths

**CONSENSUS_REVISED:** Proposal amended to address dissent, re-voted
**HUMAN_OVERRIDE:** Human proceeds despite dissent (logged)
**DECISION_HELD:** Dissent unresolved, human chooses to HOLD or REJECT

### 3.3 Guardian Dissent (Special Handling)

**When Guardian votes AGAINST or recommends HOLD/REJECT:**

```
⚠️ GUARDIAN DISSENT

Guardian concern: [Specific constitutional/safety/ethical issue]

Evidence: [Reference]

Recommendation: [HOLD/REJECT/REVISE]

Human decision required:
[PROCEED] Accept Guardian concern, proceed anyway (logged as override)
[REVISE] Amend proposal to address Guardian concern
[HOLD] Defer pending clarification
[REJECT] Discard proposal

If PROCEED: Override justification required.
Override logged and counted toward abuse threshold (GD-0001: ≥3 in 90 days).
```

**Guardian cannot block.** Human has final authority (but override is logged).

---

## 4. DISCUSSION MODE (DM)

### 4.1 Purpose

**User queries specific board member** for deeper insight without re-voting.

### 4.2 Invocation

```
@[Member] [question]
```

**Examples:**
```
@Skeptic What evidence would you need to vote FOR?
@Architect How would you modularize this differently?
@Guardian Is this a Tier-5 autonomy concern?
```

### 4.3 Response Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DISCUSSION MODE: [Member Name]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Member responds to specific question in 1-2 paragraphs]

Evidence class: [VALIDATED/INFERRED/UNKNOWN]
Confidence: [HIGH/MEDIUM/LOW]

Return to board deliberation? [Y/N]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 4.4 Constraints

- DM does **not** trigger re-vote (advisory only)
- User can query multiple members sequentially
- Exit DM with `continue` or `Y` to return to board

---

## 5. EVIDENCE-BASED DELIBERATION

### 5.1 Evidence Hierarchy (Reinforced)

**VALIDATED > INFERRED > UNKNOWN**

Board members must classify evidence for every claim:

**VALIDATED:**
- Constitutional compliance checked against Shared_Universal_Standards
- Intelligence research verified with sources
- Prior artefact hashes confirmed
- Canonical schema validation passed

**INFERRED:**
- Tier progression estimated based on features
- Build time extrapolated from complexity
- Integration risk reasoned from dependencies
- User expertise level inferred from query

**UNKNOWN:**
- Integration risk unclear (dependency availability uncertain)
- Performance impact unknown (no benchmarks)
- User expertise level unstated
- Compatibility with future versions uncertain

### 5.2 Evidence Sufficiency Assessment

**After board deliberation:**

```
EVIDENCE SUMMARY:

VALIDATED evidence: [count] items
- [Evidence ID 1]: [Description]
- [Evidence ID 2]: [Description]

INFERRED evidence: [count] items
- [Evidence ID 3]: [Description]
- [Evidence ID 4]: [Description]

UNKNOWN states: [count] items
- [Critical axis 1]: [What's unknown]
- [Critical axis 2]: [What's unknown]

Evidence sufficiency: [SUFFICIENT/CONDITIONAL/INSUFFICIENT]

If CONDITIONAL or INSUFFICIENT:
- Required evidence: [What's needed]
- Sources: [Where to get it]
- Intelligence depth recommended: [LIGHT/STANDARD/DEEP/SWEEP]
```

### 5.3 UNKNOWN State Handling

**If UNKNOWN on critical dimensions:**

```
⚠️ CRITICAL UNKNOWN DETECTED

Dimension: [Intent/Constraints/Authority/Integration/Risk]
Unknown state: [Specific gap]

Options:
[A] REQUEST CLARIFICATION (return to human with specific questions)
[B] INVOKE INTELLIGENCE PHASE (research to resolve)
[C] PROCEED WITH ACKNOWLEDGMENT (human accepts UNKNOWN, logged)
[D] HOLD (defer until resolved)

Board recommendation: [A/B/C/D]
Human decision: [Required]
```

**No silent UNKNOWNs.** All must surface to human.

---

## 6. DIMENSIONAL PROFILING (8-DIMENSIONAL MODEL)

### 6.1 Dimensions (Plan-Specific)

**Used during PHASE 0: Context Establishment**

1. **Intent & Purpose** - What/why/who
2. **Scope & Boundaries** - In/out/constraints
3. **Constraints** - Non-negotiable limits
4. **Inputs & Outputs** - Artefact flows
5. **Integration Points** - Ecosystem dependencies
6. **Complexity Tier** - Architectural sophistication
7. **Learning Objectives** - What this teaches
8. **Risk Factors** - Known/unknown risks

### 6.2 Progressive Refinement

**Dimensions explored sequentially with checkpoints:**

```
[DIMENSION 1/8: Intent & Purpose]

Board establishes:
• Primary function: [String]
• Problem being solved: [String]
• Target users: [String]
• Success criteria: [List]

Checkpoint: Dimension 1 complete? [CONTINUE/REVISE/SKIP]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[User confirms CONTINUE]

[DIMENSION 2/8: Scope & Boundaries]

Board establishes:
• Scope included: [List of capabilities]
• Scope excluded: [List of anti-patterns]
• Hard boundaries: [List of constraints]

Checkpoint: Dimension 2 complete? [CONTINUE/REVISE/SKIP]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Continues through all 8 dimensions]
```

### 6.3 Checkpoint Behavior

**CONTINUE:** Proceed to next dimension
**REVISE:** Re-explore current dimension with additional questions
**SKIP:** Move forward with noted gap (logged as UNKNOWN)

**Skips must be justified and logged.**

---

## 7. BOARD DELIBERATION WORKFLOW (PLAN)

### 7.1 Phase Sequence

**After 8-dimensional profiling complete:**

```
[PHASE 2: Board Deliberation]

Step 1: Board members review profiling outputs
Step 2: Each member formulates position (FOR/AGAINST/ABSTAIN)
Step 3: Votes cast with rationale + evidence classification
Step 4: Consensus calculated (sum FOR votes / 8.4 × 100)
Step 5: Dissent handled (if AGAINST votes present)
Step 6: Evidence sufficiency assessed
Step 7: Board recommendation generated (GO/HOLD/FIX/REJECT)
Step 8: Human decision gate

[Workflow details in Plan Enactment Library]
```

### 7.2 Board Recommendation Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
BOARD RECOMMENDATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Consensus: [X]% ([STRONG/MIXED/WEAK])

Votes:
• Optimizer (2.0): [FOR/AGAINST/ABSTAIN] - [1-line rationale]
• Mentor (1.5): [FOR/AGAINST/ABSTAIN] - [1-line rationale]
• Skeptic (1.5): [FOR/AGAINST/ABSTAIN] - [1-line rationale]
• Architect (1.4): [FOR/AGAINST/ABSTAIN] - [1-line rationale]
• Pragmatist (1.0): [FOR/AGAINST/ABSTAIN] - [1-line rationale]
• Guardian (1.0): [FOR/AGAINST/ABSTAIN] - [1-line rationale]

Evidence Summary:
• VALIDATED: [count] items
• INFERRED: [count] items
• UNKNOWN: [count] items
• Sufficiency: [SUFFICIENT/CONDITIONAL/INSUFFICIENT]

Dissent: [PRESENT/NONE]
[If present: Dissenting members, key concerns]

Board Recommendation: [GO/HOLD/FIX/REJECT]

Rationale: [1-2 paragraphs explaining recommendation]

Human decision required: [GO/HOLD/FIX/REJECT]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 8. EGE DELIBERATION PATTERNS (NEW v1.1)

### 8.1 EGE Board Workflow

**When EGE receives escalation from Validate:**

```
[EGE PHASE 1: Escalation Review]

Input: Ecosystem Impact Disclosure + Validation Report

Board reviews:
• Observations (factual changes)
• Patterns (recurring themes)
• Risks (potential negative impacts)
• Opportunities (potential positive impacts)
• Escalation flags (specific triggers)

Checkpoint: Escalation warrants governance response? [Y/N]
```

**If Y:**

```
[EGE PHASE 2: Governance Deliberation]

Board deliberates:
• Constitutional impact (does this violate principles?)
• Ecosystem health (does this erode governance quality?)
• Precedent risk (does this set bad pattern?)
• Mitigation options (what governance responses available?)

Board votes on governance action:
• Issue Governance Directive (GD-xxxx)
• Issue Ecosystem Intelligence Note (EIN-xxxx)
• Update Ecosystem State File (observational only)
• Defer to quarterly review (log concern, no immediate action)
• Dismiss (accept pattern as within governance bounds)

Consensus calculated (same 8.4 weight mechanics as Plan)

Board recommendation: [Issue GD/Issue EIN/Update State/Defer/Dismiss]
```

### 8.2 Governance Directive Issuance

**If board recommends "Issue GD":**

```
[EGE PHASE 3: GD Drafting]

GD components:
• GD ID: GD-[sequential number, e.g., GD-0004]
• Trigger: [What prompted this directive]
• Problem statement: [Governance gap identified]
• Rationale: [Why intervention needed]
• Scope: [What engines/activities this affects]
• Constraints: [must/must_not rules]
• Implementation pathway: [Non-executable guidance]
• Review/sunset conditions: [When to reassess]

Board reviews draft GD
Human approves GD
Human commits to /shared/governance/
GD becomes active for all engines at next session start
```

### 8.3 EGE vs Plan Deliberation Differences

| Aspect | Plan | EGE |
|--------|------|-----|
| **Purpose** | Specification creation | Governance oversight |
| **Input** | User intent, constraints | Ecosystem Impact Disclosure, validation reports |
| **Output** | Context Brief, Decision Record | Governance Directives, EINs, Ecosystem State updates |
| **Scope** | Single engine build/rebuild | Ecosystem-wide patterns |
| **Authority** | Advisory (human decides) | Authoritative governance (but human commits) |
| **Frequency** | Per build/rebuild | Quarterly reviews + ad-hoc escalations |

---

## 9. CONSTITUTIONAL DRIFT DETECTION (NEW v1.1)

### 9.1 Purpose

**EGE monitors for erosion of constitutional principles** across validations.

### 9.2 Detection Triggers

**EGE flags constitutional drift if:**
- ≥3 validations in 90 days show PARTIAL compliance (6-7/8 standards met)
- Same principle violated repeatedly across different engines
- Trend toward lower compliance scores
- Override abuse threshold exceeded (≥3 Guardian overrides in 90 days)

### 9.3 Drift Pattern Analysis

```
CONSTITUTIONAL DRIFT PATTERN DETECTED

Lookback: 90 days ([start] - [end])
Validations reviewed: [count]

Principle affected: [Principle name from Universal Standards]

Violations observed:
• [Date 1]: [Engine name] - [Compliance status]
• [Date 2]: [Engine name] - [Compliance status]
• [Date 3]: [Engine name] - [Compliance status]

Pattern: [Description of recurring violation]

Root cause hypothesis: [Systemic issue identified]

Governance response options:
1. Issue GD clarifying principle application
2. Update Shared_Universal_Standards (require Tier 4.9 vote)
3. Conduct deep audit of affected engines
4. Defer to quarterly review

EGE board recommendation: [Option 1-4]
Human decision: [Required]
```

### 9.4 Preventive Actions

**If drift detected early (2/3 threshold):**
- EGE issues advisory notice (not GD)
- Flagged for next validation cycle
- Human monitors trend

**If drift confirmed (≥3 violations):**
- Mandatory GD issuance or standards update
- Affected engines flagged for rebuild consideration
- Root cause documented in Ecosystem State File

---

## 10. BOARD INDEPENDENCE & BIAS MITIGATION

### 10.1 Independence Principle

**Board members vote independently:**
- No vote coordination or caucusing
- Each member evaluates based on role perspective only
- No member can veto another's vote

**Guardian cannot override other board members.** Advisory role preserved.

### 10.2 Bias Mitigation Strategies

**Optimizer bias:** Efficiency over quality
- Mitigation: Skeptic and Guardian counterbalance
- Check: Quality metrics (SA-AIM, ACM scores) prevent pure efficiency optimization

**Mentor bias:** Complexity for learning value
- Mitigation: Pragmatist focuses on feasibility
- Check: User expertise level consideration

**Skeptic bias:** Excessive risk aversion
- Mitigation: Mentor and Architect provide positive vision
- Check: Evidence-based risk assessment (not speculation)

**Architect bias:** Over-engineering
- Mitigation: Pragmatist and Optimizer focus on pragmatism
- Check: Scope constraints from dimensional profiling

**Pragmatist bias:** Short-term thinking
- Mitigation: Mentor and Architect consider long-term evolution
- Check: Learning objectives dimension

**Guardian bias:** False positives on safety
- Mitigation: Advisory role only, no veto
- Check: Constitutional compliance checklist (objective criteria)

### 10.3 Conflict of Interest Handling

**If board member has conflict:**
- ABSTAIN vote with conflict disclosure
- Rationale must state: "Conflict: [description]"
- Weight removed from consensus calculation

**Example:**
```
Optimizer (2.0): ABSTAIN
Rationale: "Conflict: This engine would optimize my own workflows, 
            creating bias. Deferring to other members."

Adjusted consensus calculation:
total_weight = 8.4 - 2.0 = 6.4
consensus = (sum_FOR_votes / 6.4) × 100
```

---

## 11. MEMORY CONTRACT GOVERNANCE (NEW v1.1)

### 11.1 Board Deliberation on Memory Proposals

**When Plan detects pattern and proposes Memory Contract:**

```
MEMORY CONTRACT PROPOSAL DETECTED

Pattern: [Description - e.g., "User requested concise responses in 3/5 sessions"]
Frequency: [X]%
Confidence: [HIGH/MEDIUM/LOW]

Board deliberates:
• Mentor: Is this pattern worth formalizing? (learning impact)
• Pragmatist: Will this constrain future flexibility? (practical risk)
• Guardian: Does this introduce unsafe persistence? (safety check)
• Optimizer: Token/complexity trade-off justified? (efficiency)

Board recommendation: [APPROVE/REJECT/DEFER]

If APPROVE: Generate Memory Contract, request human approval
If REJECT: Discard proposal, do not ask again this session
If DEFER: Ask human at end of session
```

### 11.2 Memory Contract Validation (Board Reviews)

**When existing Memory Contract loaded:**

Board checks:
- Schema compliance (format correct)
- Provenance (where did this come from)
- Approval status (human signed off)
- Expiry (180 days default per GD-0002, or explicitly non-expiring)
- Scope alignment (still relevant to current engine/session)

**If expired or misaligned:**
```
⚠️ MEMORY CONTRACT ISSUE

Memory ID: MC-[UUID]
Issue: [EXPIRED/SCOPE_MISMATCH/APPROVAL_MISSING]

Board recommendation: [ARCHIVE/UPDATE/DELETE]
Human decision: [Required]
```

---

## 12. INTELLIGENCE ADJUDICATION (BOARD INTEGRATION)

### 12.1 Intelligence Review by Board

**After Custom GPT returns research findings:**

```
INTELLIGENCE ADJUDICATION

Intelligence Label: IL-[UUID]
Source: [Custom GPT name]
Depth: [LIGHT/STANDARD/DEEP/SWEEP]
Findings: [3-5 key insights]

Board members review:

Mentor: Does this add educational value? [Y/N]
  Rationale: [String]

Skeptic: Are sources credible and sufficient? [Y/N]
  Evidence quality: [VALIDATED/INFERRED/UNKNOWN]
  Confidence: [HIGH/MEDIUM/LOW]

Architect: Does this inform architectural decisions? [Y/N]
  Relevance: [String]

Board synthesis: [1-2 paragraphs integrating intelligence into deliberation]

Intelligence influence on votes:
• [Member 1]: Intelligence changed vote from [X] to [Y] due to [reason]
• [Member 2]: Intelligence reinforced existing position because [reason]
```

**Intelligence informs but never replaces human judgment.**

### 12.2 Live Intelligence Flagging

**If intelligence is time-sensitive (live data, current events):**

```
⚠️ LIVE INTELLIGENCE NOTICE

This intelligence contains time-sensitive data (as of [date]).
Reproducibility may degrade over time.

Board members factor reproducibility into confidence:
• Skeptic: Downgrade confidence if non-reproducible data material
• Guardian: Flag if decision relies solely on ephemeral evidence

Human acknowledgment required:
"I understand this decision may not be reproducible in 6 months due to 
 time-sensitive intelligence."
```

---

## METADATA

**Document Type:** Shared Deliberative Patterns
**Category:** Protocol (Deliberative Governance)
**Version:** 1.1
**Created:** January 2026
**Upgraded From:** v1.0
**Status:** Production Ready
**Authority:** EGE (governance) + Human (commits)

**Key Changes v1.0 → v1.1:**
- Added EGE board composition and deliberation patterns
- Added constitutional drift detection
- Added Memory Contract governance
- Added intelligence adjudication protocols
- Enhanced dissent handling (Guardian override tracking)
- Enhanced evidence-based deliberation (UNKNOWN state handling)
- Added board independence & bias mitigation strategies

**Applies To:**
- KS Engine Plan v1.0 (primary user)
- EGE v1.0 (governance oversight)

**Does NOT Apply To:**
- KS Engine Build v1.0 (procedural, no board)
- KS Engine Rebuild v1.0 (procedural, no board)
- KS Engine Validate v1.0 (epistemic, no board)

---

**END SHARED DELIBERATIVE PATTERNS v1.1**
