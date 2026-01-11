# EGE OPERATIONAL GUIDANCE
# How to Use Ecosystem Governance Engine in Practice

KIND SIGNAL 10™
Designed by Martin Lungley
© 2025 Martin Lungley
martinlungley@gmail.com

---

## IMPORTANT: EGE IS NOT A STANDARD ENGINE

**EGE does not receive a Context Brief like other engines.**

EGE is a **constitutional artefact producer** that operates outside normal engine cycles. It produces files (Governance Directives, constitutional documents, EIN evaluations) that other engines load.

**This document provides operational guidance for using EGE, not a build specification.**

---

## WHEN TO INVOKE EGE

### Quarterly Review (Every 90 Days)

**What you do:**
1. Gather inputs:
   - Governance Telemetry Log (last 90 days)
   - Validation reports from KS Engine Validate
   - Your observations (issues, patterns, concerns)

2. Initiate EGE session (ChatGPT or Claude, your choice)

3. Provide context: "I'm conducting quarterly EGE review for KS ecosystem v1.0"

4. Upload telemetry log, validation reports

5. EGE (AI) analyzes governance health:
   - Override frequency trends
   - Decision quality drift
   - GD compliance rates
   - Memory contract health

6. EGE produces recommendations:
   - 0-3 new/updated Governance Directives
   - 0-1 constitutional updates (rare)
   - Corrective actions

7. You review, approve/reject

8. Approved artefacts committed to GitHub

**Time:** 30-45 minutes
**Frequency:** Every 90 days

---

### Post-Incident Review (As Needed)

**Incident types requiring EGE:**
- Override abuse (≥3 in 90 days without justification)
- Decision quality collapse (multiple GO decisions fail)
- Constitutional violation (engine bypasses principle)
- Memory contract violation
- Hash chain break
- Confidence calibration drift (sustained overconfidence)

**What you do:**
1. Detect incident (from Validator scorecard or manual observation)

2. Decide: Handle directly or trigger EGE review?

3. If EGE review:
   - Gather incident details
   - Initiate EGE session
   - Provide context: "Post-incident EGE review: [incident type]"
   - Upload relevant logs, reports

4. EGE analyzes root cause

5. EGE proposes corrective Governance Directive

6. You approve/reject/modify

7. Approved GD committed to GitHub

**Time:** 20-30 minutes
**Frequency:** As needed (target: <6 per year)

---

### Innovation Arbitration (As Needed)

**When engines submit EINs (Ecosystem Intelligence Notes):**

**What you do:**
1. Engine submits EIN for proposed innovation

2. You review EIN for merit

3. If promising: Initiate EGE session for evaluation

4. Provide context: "Innovation arbitration for EIN-[xxxx]"

5. Upload EIN file + supporting evidence

6. EGE evaluates against constitutional criteria:
   - Constitutional compliance?
   - Tier ceiling respected?
   - Cross-engine compatible?
   - Governance burden acceptable?
   - Reversible?

7. EGE produces adoption recommendation

8. You decide: adopt / reject / defer

9. If adopt: EGE generates implementation GD

10. GD committed to GitHub

**Time:** 15-25 minutes per EIN
**Frequency:** 4-8 EINs per year estimated

---

### Validator-Triggered Alert (Real-Time)

**When Validator flags governance erosion:**

**What you see:**
Validator scorecard includes:
```
⚠️ EGE REVIEW RECOMMENDED

Reason: Override threshold exceeded (3 overrides in 87 days)
Pattern: All Guardian veto overrides, similar justifications
Risk: Potential Guardian calibration drift or systematic bypass

Your options:
A) Initiate EGE review (20-30 min)
B) Handle directly with justification (5 min, logged)
C) Defer to next quarterly review
```

**What you do:**
1. Read alert, assess severity

2. Decide path (A/B/C)

3. If A (EGE review): Follow post-incident process

4. If B (handle directly):
   - Provide justification
   - Log decision in Governance Telemetry
   - Validator records override of alert

5. If C (defer):
   - Flag for quarterly review
   - Continue with current validation

**Time:** 5-10 minutes (decision), 20-30 if EGE review
**Frequency:** <10 alerts per quarter (if higher, governance issue)

---

## HOW TO RUN EGE SESSION

### Step-by-Step Workflow

**Step 1: Preparation**
- Gather inputs (logs, reports, incident details, EINs)
- Define scope (quarterly / incident / innovation / alert)
- Allocate time (15-45 min depending on trigger)

**Step 2: Initiate Session**
- Platform: ChatGPT or Claude (your choice, recommend ChatGPT)
- Start new chat (don't mix with other work)
- Context: "I'm running EGE session for [trigger type]"

**Step 3: Load EGE Framework**
- Upload: EGE_Constitutional_Framework_v1_0.md
- Upload: Governance_Directive_Template_GD_xxxx.yaml (if issuing GD)
- Upload: Ecosystem_Intelligence_Note_EIN_xxxx.yaml (if evaluating EIN)
- Upload: Input documents (telemetry, reports, etc.)

**Step 4: Collaborative Analysis**
- AI reads documents
- AI asks clarifying questions
- You answer
- AI analyzes governance health/incident/innovation
- AI proposes recommendations

**Step 5: Artefact Drafting**
- AI drafts GDs / constitutional updates / EIN evaluations
- You review drafts
- You request modifications if needed
- AI revises

**Step 6: Approval**
- You approve final artefacts
- AI generates versioned files (GD-xxxx-v1.0.yaml, etc.)

**Step 7: Snapshot Update**
- Download artefacts
- Commit to GitHub repository
- Update snapshot (e.g., add GD-0001-v1.0.yaml)
- Next engine sessions load updated snapshot

**Step 8: Communication**
- Document EGE session outcome
- If significant changes: notify yourself (calendar reminder, task list)
- Update Governance Telemetry Log

---

## EGE OUTPUTS YOU'LL GENERATE

### Governance Directives (GD-xxxx)

**Format:** YAML file
**Example:** GD-0001-v1.0.yaml (Override Abuse Threshold)
**Contents:**
- Binding rule
- Rationale
- Constraints (must / must_not)
- Enforcement mechanism
- Effective date / expiry

**Where stored:** GitHub repository, loaded by engines at session start

---

### Constitutional Updates

**Format:** Markdown file
**Example:** Constitutional_Principles_v1.1.md
**Contents:**
- 8 principles (if any change)
- Tier definitions (if any change)
- Anti-autonomy invariants (if any change)

**Frequency:** Rare (<1 per year)
**Where stored:** GitHub repository

---

### EIN Evaluations

**Format:** YAML file (updated EIN-xxxx)
**Example:** EIN-0001-v1.1.yaml (with adoption_status updated)
**Contents:**
- EGE evaluation
- Constitutional criteria assessment
- Adoption/rejection decision
- If adopted: reference to implementation GD

**Where stored:** GitHub repository

---

### Ecosystem Health Reports

**Format:** Markdown report
**Example:** Ecosystem_Health_Report_Q1_2026.md
**Contents:**
- Override trends
- Decision quality metrics
- GD compliance rates
- Memory contract health
- Validator confidence calibration
- Recommendations

**Frequency:** Quarterly
**Where stored:** GitHub repository (archive)

---

## ESTIMATED ANNUAL EFFORT

**Assuming stable ecosystem:**

- 4 quarterly reviews: ~3 hours/year
- 2-4 post-incident reviews: ~1-2 hours/year
- 4-8 innovation arbitrations: ~1-2 hours/year
- Validator alerts (decisions, not full reviews): ~1 hour/year

**Total: 6-8 hours/year**

**This is manageable for solo practitioner.**

---

## ANTI-PATTERNS (DON'T DO THESE)

❌ **Don't run EGE automatically** - Always human-initiated

❌ **Don't skip human approval** - All GDs require your sign-off

❌ **Don't batch critical incidents** - Address immediately, don't defer to quarterly

❌ **Don't over-engineer EGE** - Keep simple, file-based, manual

❌ **Don't let engines trigger EGE** - Engines flag alerts, you decide

---

## SUCCESS INDICATORS

**EGE is working if:**

✅ Governance erosion detected early (via Validator alerts)

✅ Incidents result in corrective GDs (not just "noted")

✅ Innovations evaluated rigorously (20-40% adoption rate)

✅ Constitutional stability maintained (<1 update per year)

✅ Human burden manageable (<10 hours/year)

---

## METADATA

**Document Type:** Operational Guidance
**Version:** 1.0
**Created:** January 2026
**For:** Martin Lungley (solo practitioner context)
**Ecosystem:** KS v1.0

---

**END EGE OPERATIONAL GUIDANCE**

**Note:** EGE is not built like other engines. This guidance explains how to USE EGE in practice. The EGE Constitutional Framework, GD templates, and EIN templates provide the STRUCTURE for EGE outputs.
