# EGE INVOCATION PROTOCOL v1.0
# How and When Ecosystem Governance Engine is Triggered

KIND SIGNAL 10™
Designed by Martin Lungley
© 2025 Martin Lungley
martinlungley@gmail.com

Personal use and sharing permitted.
Commercial resale or redistribution prohibited without permission.

---

## 1. FOUNDATIONAL PRINCIPLE

**EGE is NEVER self-triggering.**

All EGE invocations require explicit human initiation. EGE operates outside normal engine cycles, producing constitutional artefacts that engines load at session start.

---

## 2. INVOCATION TRIGGERS (4 CATEGORIES)

### TRIGGER 1: Scheduled Review (Quarterly)

**Frequency:** Every 90 days (recommended)

**Purpose:** Longitudinal ecosystem health assessment

**Initiation:**
1. Human (Chair) initiates EGE review at quarter end
2. Validator provides Ecosystem Health Report as input
3. EGE (via human-AI collaboration) reviews:
   - Governance Telemetry Log (90-day lookback)
   - Override frequency trends
   - Decision quality drift
   - GD compliance rates
   - Memory contract health
4. EGE produces recommendations:
   - New/updated Governance Directives
   - Constitutional updates (if needed)
   - Corrective actions
5. Human approves/rejects recommendations
6. Approved artefacts committed to GitHub

**Inputs Required:**
- Governance Telemetry Log (last 90 days)
- Ecosystem Health Report (from Validator)
- Assurance Pack reviews (if any)
- Human observations

**Outputs:**
- Ecosystem Health Assessment (quarterly report)
- 0-3 new/updated Governance Directives
- 0-1 constitutional updates (rare)

**Time Estimate:** 30-45 minutes human time

**Status Update:** Post-review, snapshot updated with new GDs/constitutional docs

---

### TRIGGER 2: Post-Incident Review

**Frequency:** As needed (when governance failure detected)

**Purpose:** Address specific governance breakdown

**Incident Types Requiring EGE Review:**
- Override abuse (threshold exceeded without justification)
- Decision quality collapse (multiple GO decisions fail stress replay)
- Constitutional violation (engine bypasses fundamental principle)
- Memory contract violation (unauthorized memory writes)
- Hash chain break (tamper-evident trail compromised)
- Validator confidence calibration drift (sustained overconfidence)

**Initiation:**
1. Incident detected (by Validator, human, or telemetry analysis)
2. Human decides: requires EGE review or handle directly
3. If EGE review: Human compiles incident details
4. EGE analyzes incident, identifies root cause
5. EGE proposes corrective Governance Directive
6. Human approves/rejects/modifies GD
7. Approved GD committed to GitHub

**Inputs Required:**
- Incident description
- Relevant Governance Telemetry Log entries
- Validation reports (if applicable)
- Decision Records involved
- Root cause analysis (if available)

**Outputs:**
- Incident Analysis Report
- 1-2 corrective Governance Directives
- Recommended engine updates (if architectural issue)

**Time Estimate:** 20-30 minutes human time

**Status Update:** Post-incident, snapshot updated with corrective GDs

---

### TRIGGER 3: Innovation Arbitration (As Needed)

**Frequency:** When Ecosystem Intelligence Notes (EINs) submitted for adoption

**Purpose:** Evaluate proposed innovations for ecosystem-wide implementation

**Initiation:**
1. Engine submits EIN (innovation proposal)
2. Human reviews EIN for merit
3. If promising: Human forwards to EGE for evaluation
4. EGE evaluates against constitutional criteria:
   - Constitutional compliance (8 principles)
   - Tier ceiling respect (no Tier-5 creep)
   - Cross-engine compatibility
   - Governance burden (acceptable increase?)
   - Reversibility (can it be rolled back?)
5. EGE produces adoption recommendation
6. Human decides: adopt / reject / defer
7. If adopt: EGE generates implementation GD
8. GD committed to GitHub

**Inputs Required:**
- Ecosystem Intelligence Note (EIN-xxxx)
- Supporting evidence (research, production examples)
- Affected engine specifications
- Impact assessment

**Outputs:**
- EIN Evaluation Report
- Adoption/Rejection Decision
- If adopted: Implementation Governance Directive (GD-xxxx)

**Time Estimate:** 15-25 minutes human time per EIN

**Status Update:** EIN marked adopted/rejected, GD added if adopted

---

### TRIGGER 4: Validator-Triggered Alert

**Frequency:** When Validator detects governance erosion during validation runs

**Purpose:** Flag potential governance issues for human attention

**Alert Conditions:**
- Override threshold exceeded (per GD-0001 or similar)
- Confidence calibration drift detected
- GD compliance failure pattern
- Memory contract expiry accumulation
- Decision quality degradation trend

**Initiation:**
1. Validator runs validation, detects erosion pattern
2. Validator includes in scorecard: "⚠️ EGE review recommended: [reason]"
3. Human reviews scorecard, sees alert
4. Human decides:
   - **Option A:** Initiate EGE review (follows TRIGGER 2 process)
   - **Option B:** Handle directly (override with justification, logged)
   - **Option C:** Defer (acknowledge, schedule for quarterly review)
5. Decision logged in Governance Telemetry

**Inputs Required:**
- Validation Report with alert
- Governance Telemetry Log (relevant period)
- Context for alert (why threshold exceeded, etc.)

**Outputs:**
- If EGE review initiated: Follow TRIGGER 2 outputs
- If handled directly: Decision logged, no GD issued
- If deferred: Flagged for next quarterly review

**Time Estimate:** 5-10 minutes human time (decision), 20-30 if EGE review initiated

**Status Update:** Depends on human decision path

---

## 3. EGE SESSION WORKFLOW

### Standard EGE Session Flow

**Step 1: Preparation (Human)**
- Gather inputs (telemetry logs, reports, incident details, EINs)
- Define review scope (what needs EGE attention?)
- Allocate time (15-45 min depending on trigger type)

**Step 2: Context Loading (Human-AI Collaboration)**
- Human initiates EGE session (outside normal engine cycles)
- Human provides context documents
- EGE (AI) reviews documents, asks clarifying questions
- Human answers questions

**Step 3: Analysis (Human-AI Collaboration)**
- EGE analyzes governance health/incident/innovation
- EGE identifies patterns, root causes, risks
- EGE proposes recommendations
- Human validates analysis

**Step 4: Artefact Drafting (AI-Assisted)**
- EGE drafts artefacts:
  - Governance Directives (if needed)
  - Constitutional updates (rare)
  - EIN evaluations (if innovation arbitration)
  - Ecosystem Health Reports (if quarterly)
- Human reviews drafts

**Step 5: Approval (Human)**
- Human approves/rejects/modifies artefacts
- Human provides final sign-off
- Artefacts versioned and finalized

**Step 6: Snapshot Update (Human)**
- Human commits artefacts to GitHub
- Snapshot updated (e.g., new GD-xxxx files added)
- Next engine sessions load updated snapshot

**Step 7: Communication (Human)**
- Human documents EGE session outcome
- If significant: human announces changes to affected engines
- Governance Telemetry updated

---

## 4. PLATFORM & TOOLING

### Where EGE Sessions Occur

**Platform:** ChatGPT or Claude (human choice)

**Rationale:**
- EGE is discursive (benefits from conversational AI)
- EGE requires contextual analysis (not deterministic)
- Human-AI collaboration essential
- No runtime component (just artefact generation)

**Recommendation:** Use ChatGPT for EGE sessions (token economy, conversational strength)

### Tools Required

**Inputs:**
- Access to GitHub repository (read telemetry logs, reports)
- Governance Telemetry Log (append-only file)
- Validation Reports (from Validator)
- EINs (from engines)

**Outputs:**
- Governance Directive files (GD-xxxx.yaml)
- Constitutional documents (.md)
- Ecosystem Health Reports (.md)
- EIN evaluation decisions (updated EIN-xxxx.yaml)

**Version Control:**
- All EGE outputs committed to GitHub
- Versioned (GD-0001-v1.0.yaml, GD-0001-v1.1.yaml)
- Previous versions archived (not deleted)

---

## 5. FREQUENCY GUIDELINES

### Recommended Cadence

**Quarterly Review (TRIGGER 1):** Every 90 days
- Consistent oversight
- Catches slow erosion
- Not too frequent (avoids noise)

**Post-Incident (TRIGGER 2):** As needed
- Critical incidents: immediate (within 24 hours)
- Major incidents: within 1 week
- Minor incidents: defer to quarterly

**Innovation Arbitration (TRIGGER 3):** As needed
- EINs reviewed within 2 weeks of submission
- Urgent innovations: expedited (1 week)
- Low-priority: defer to quarterly batch

**Validator Alerts (TRIGGER 4):** Real-time
- Human sees alert in scorecard
- Decision within 1 session
- EGE review (if needed) within 1 week

### Estimated Annual EGE Load

**Assuming stable ecosystem:**
- 4 quarterly reviews: ~3 hours human time
- 2-4 post-incident reviews: ~1-2 hours human time
- 4-8 innovation arbitrations: ~1-2 hours human time
- Validator alerts: ~1 hour human time (decisions, not full reviews)

**Total annual:** ~6-8 hours human time

**This is manageable for solo practitioner (Martin's context).**

---

## 6. ANTI-PATTERNS (DO NOT DO)

### ❌ Silent EGE Invocation
**Bad:** Engine auto-triggers EGE review
**Why bad:** Violates human sovereignty, autonomy creep
**Correct:** Engine flags alert, human decides

### ❌ EGE as Runtime Component
**Bad:** EGE runs inside engine sessions
**Why bad:** Constitutional layer should not execute
**Correct:** EGE produces files, engines load files

### ❌ Automatic GD Application
**Bad:** EGE issues GD, automatically applied without human review
**Why bad:** Bypasses human approval
**Correct:** EGE drafts GD, human approves before commit

### ❌ Batching Too Aggressively
**Bad:** Defer all incidents/innovations to quarterly review
**Why bad:** Critical issues unaddressed for months
**Correct:** Triage - critical immediate, others batched reasonably

### ❌ Over-Engineering EGE
**Bad:** Build complex EGE automation, dashboards, ML analysis
**Why bad:** Premature optimization, governance theater
**Correct:** Simple files, human-AI collaboration, manual process

---

## 7. SUCCESS METRICS

### EGE Effectiveness Indicators

**Governance Erosion Prevention:**
- Override abuse incidents: ≤2 per year (target)
- Decision quality drift: <5% regression rate (target)
- GD compliance rate: >95% (target)

**Constitutional Stability:**
- Constitutional updates: ≤1 per year (low churn = stability)
- Tier-5 exclusions: 0 violations (absolute)

**Innovation Throughput:**
- EINs submitted: 4-12 per year (healthy ecosystem)
- EINs adopted: 20-40% (selective, not rubber-stamp)
- EINs rejected: 40-60% (rigorous evaluation)
- EINs deferred: 10-20% (timing considerations)

**Human Burden:**
- EGE time: <10 hours/year (manageable)
- Validator alerts: <10 per quarter (not noisy)
- Incident reviews: <6 per year (stable)

---

## 8. METADATA

**Protocol Version:** 1.0
**Created:** January 2026
**Applies To:** EGE v1.0
**Ecosystem Version:** KS v1.0
**Status:** Production Ready

---

## 9. USAGE SUMMARY

**For Human (Chair):**
- Initiate EGE quarterly (90 days)
- Initiate EGE post-incident (as needed)
- Review EINs, forward promising ones to EGE
- Decide on Validator alerts (EGE review or handle directly)
- Approve all EGE outputs before GitHub commit

**For Engines:**
- Submit EINs for innovations
- Flag governance erosion in scorecards (Validator)
- Load EGE files at session start (GDs, constitutional docs)
- Never trigger EGE directly

**For Validator:**
- Detect governance erosion patterns
- Flag alerts in scorecards
- Provide Ecosystem Health Report inputs
- Enforce GD compliance

---

**END EGE INVOCATION PROTOCOL v1.0**
