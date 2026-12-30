# TrustFlow AI — Success Metrics and Experiment Strategy

**Prepared by:** Pallavi Kar  
**Assignment:** AntBox Product Intern  
**Domain:** Finance and Operations

## 1. Measurement Objective

Evaluate whether TrustFlow AI improves invoice verification efficiency, decision accuracy, user trust and continued product adoption without introducing unacceptable financial risks.

The objective is not simply to increase AI usage but to increase reliable and accountable invoice resolution.

## 2. North Star Metric

### Trusted Invoice Resolution Rate

Definition:

Percentage of submitted invoices correctly resolved within two minutes, with supporting evidence and appropriate human authorization.

Formula:

Trusted Invoice Resolution Rate =

(Number of correctly resolved invoices meeting evidence, time and authorization requirements / Total submitted invoices) x 100

Proposed target: At least 80%.

Why this metric matters:

- Measures actual workflow value.
- Combines efficiency and accuracy.
- Encourages evidence-backed decisions.
- Discourages unsafe automation.
- Connects product usage with user trust.

Correctness must be independently validated against reference documents and authorized reviewer decisions.

## 3. Activation Metric

### First Useful Result Rate

Definition:

Percentage of new users who receive and inspect their first evidence-backed invoice verification result within two minutes of starting onboarding.

Formula:

(New users reaching their first useful result within two minutes / Total new users starting onboarding) x 100

Proposed target: At least 80%.

Measurement window: First user session.

Product objective:

Reduce onboarding friction and demonstrate immediate value.

## 4. Retention Metric

### Week-3 Workflow Retention

Definition:

Percentage of activated users who return during Week 3 and complete at least one invoice verification workflow.

Formula:

(Activated users completing a verification workflow during Week 3 / Total activated users in the original cohort) x 100

Proposed target: At least 60%.

Measurement window: Days 15–21 following activation.

This metric directly addresses the Week-3 AI Trust Cliff described in the assignment.

The target is a proposed hypothesis, not an observed retention result.

## 5. AI Guardrail Metrics

### Guardrail 1 — Incorrect Approval Rate

Definition:

Percentage of approved invoices subsequently found to contain unresolved material discrepancies.

Formula:

(Incorrectly approved invoices / Total approved invoices) x 100

Proposed threshold: At most 1%.

Action if breached:

- Pause expansion of assisted approval.
- Investigate the failure category.
- Route affected invoices for mandatory human review.
- Improve validation and approval safeguards.

### Guardrail 2 — Material Discrepancy Detection Recall

Definition:

Percentage of actual material discrepancies correctly identified by the verification system.

Formula:

(True positive discrepancies / Total actual material discrepancies) x 100

Proposed threshold: At least 95%.

Action if breached:

- Suspend expansion of AI-assisted verification.
- Analyze missed discrepancy categories.
- Improve extraction and validation rules.
- Repeat evaluation before rollout.

## 6. Supporting Product Metrics

| Metric | Proposed Target |
|---|---|
| Invoice field extraction accuracy | At least 95% |
| Median verification time reduction | At least 50% |
| Evidence coverage for flagged discrepancies | 100% |
| Audit trail completeness | 100% |
| User-reported trust rating | At least 4/5 |
| First useful result time | Under 2 minutes |

All targets are proposed evaluation thresholds and have not been independently achieved or measured.

## 7. Experiment Hypothesis

If finance and operations users receive structured invoice verification results with supporting evidence, uncertainty indicators and human review controls, then they will complete invoice verification more efficiently and demonstrate stronger continued usage without an increase in unsafe financial decisions.

## 8. Experimental Design

### Control Group

Participants complete invoice verification using their existing manual workflow or general-purpose AI-assisted process.

### Treatment Group

Participants complete equivalent invoice verification tasks using TrustFlow AI.

### Evaluation Tasks

- Verify an invoice with correct calculations.
- Identify an incorrect invoice total.
- Detect a purchase order quantity mismatch.
- Review incomplete supporting information.
- Correct an inaccurate extracted field.
- Record an approval or rejection decision.

### Measurements

- Task completion time.
- Verification correctness.
- Material discrepancies detected.
- Incorrect approvals.
- Human intervention frequency.
- User-reported trust.
- Week-3 retention.

Use equivalent task difficulty and counterbalance task order to reduce learning effects.

## 9. Staged Rollout Strategy — Stretch Goal

The rollout follows three stages to progressively introduce AI assistance while controlling financial risk.

### Stage 1 — Shadow Mode

Duration: 14 days.

The AI generates verification recommendations without influencing actual financial decisions.

Human reviewers continue their existing workflow.

Activities:

- Compare AI recommendations with independently verified human decisions.
- Identify missed discrepancies.
- Measure false alerts.
- Evaluate evidence quality.
- Record uncertain or conflicting cases.

Proposed evaluation sample:

At least 300 independently reviewed invoice cases, including at least 100 cases with material discrepancies.

The discrepancy-enriched sample is intended to evaluate detection performance, not estimate real-world discrepancy prevalence.

### Ship-or-Kill Criterion: Shadow to Assisted

Primary decision metric:

Material discrepancy detection recall.

Ship threshold:

At least 95% recall across the 14-day evaluation window, with at least 100 independently confirmed material discrepancy cases.

Additional safety requirement:

No critical unsafe recommendation may remain unresolved before rollout.

Kill or hold criterion:

If recall falls below 95%, or critical unsafe recommendations remain unresolved, do not progress to Assisted Mode.

Investigate failures, improve the system and repeat the evaluation.

### Stage 2 — Assisted Mode

Duration: Four weeks.

The AI presents verification recommendations directly to selected users.

Human reviewers retain final decision authority.

Activities:

- Display evidence-backed recommendations.
- Highlight discrepancies.
- Require human review for uncertain cases.
- Record corrections and overrides.
- Measure activation, retention and verification time.

Proposed pilot:

20 eligible finance and operations users, with approximately 10 users in each experimental group.

Target approximately 300 independently audited invoice decisions.

Progression criteria:

- Incorrect approval rate at most 1%.
- Material discrepancy detection recall at least 95%.
- Median verification time reduction at least 50%.
- Evidence coverage for flagged discrepancies of 100%.
- Week-3 workflow retention at least 60%.

If a guardrail is breached, pause rollout and investigate.

### Stage 3 — Selective Auto-Approve

Duration: Four-week controlled pilot after successful Assisted Mode evaluation.

Only narrowly defined, low-risk invoices may receive automatic verification clearance.

Eligibility requirements:

- Complete supporting information.
- No arithmetic discrepancy.
- No purchase order mismatch.
- No unresolved source conflict.
- Confidence threshold validated using real evaluation data.
- Invoice falls within organization-defined risk limits.
- Complete evidence and audit records.

Mandatory human review remains necessary for:

- High-value invoices.
- Missing supporting documents.
- Low-confidence results.
- Conflicting sources.
- Unusual financial discrepancies.
- Policy exceptions.

Automatic verification clearance does not authorize or execute payment.

Proposed pilot:

Begin with a restricted subset of eligible low-risk invoices and independently audit every automatic clearance during the initial evaluation.

Expand only after sufficient safety evidence is collected.

## 10. Sample Size Rationale

The proposed pilot sizes are exploratory and designed to identify major usability and verification failures.

The initial 20-user pilot can provide directional feedback but cannot establish statistically conclusive retention improvements.

At least 100 confirmed discrepancy cases provide a preliminary basis for estimating detection recall.

Approximately 300 independently audited approvals with zero observed incorrect approvals would produce an approximate one-sided 95% upper error bound of 1%, assuming independent and representative cases.

If incorrect approvals are observed, a larger sample may be necessary to establish the required safety threshold.

Production rollout decisions should use representative data, confidence intervals and organization-specific risk requirements.

## 11. Event Tracking Plan

| Event | Purpose |
|---|---|
| onboarding_started | Measure onboarding entry |
| invoice_selected | Measure workflow initiation |
| verification_completed | Measure result generation |
| evidence_viewed | Measure evidence engagement |
| discrepancy_detected | Measure exception identification |
| human_review_started | Measure review activity |
| field_corrected | Measure correction frequency |
| ai_recommendation_overridden | Measure disagreement |
| invoice_approved | Measure approval activity |
| invoice_rejected | Measure rejection activity |
| audit_record_created | Measure decision traceability |

Production analytics should avoid storing unnecessary sensitive financial information.

## 12. Prototype Functional Evaluation

The interactive prototype was manually exercised using fictional invoice scenarios.

| Test Scenario | Observed Result |
|---|---|
| Dashboard access | Dashboard displayed |
| Invoice details | Invoice information displayed |
| High-confidence case | Simulated confidence and evidence displayed |
| Arithmetic mismatch | Discrepancy displayed |
| Purchase order mismatch | Quantity discrepancy displayed |
| Manual correction | Invoice fields updated |
| Approval and rejection | Decision recorded in session audit trail |

These checks demonstrate prototype functionality only.

They do not establish real AI accuracy, user retention, production reliability or statistically validated improvements.

## 13. Current Limitations

- No real AI extraction engine is connected.
- Confidence indicators are simulated.
- Source evidence is simulated.
- Audit records are browser-session based.
- Approval safeguards require further development.
- No controlled user experiment has been completed.
- No actual Week-3 retention data is available.
- The exploratory user research sample is limited.
- The staged rollout is a proposed future experiment.

## 14. Final Recommendation

TrustFlow AI should prioritize evidence-backed verification and human accountability before introducing greater automation.

Progression from Shadow Mode to Assisted Mode and Selective Auto-Approve should depend on measurable accuracy, safety and user-value thresholds.

The product should earn user trust through reliable outcomes rather than encouraging users to accept AI recommendations without verification.

---

[Return to Project README](README.md)
