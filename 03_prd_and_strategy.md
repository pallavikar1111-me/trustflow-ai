# TrustFlow AI — Product Requirements Document and Strategy

**Prepared by:** Pallavi Kar  
**Assignment:** AntBox Product Intern  
**Domain:** Finance and Operations  
**Product Stage:** Interactive MVP Prototype

## 1. Product Overview

TrustFlow AI is an AI-assisted invoice verification and trust management product designed to help finance and operations professionals review vendor invoices efficiently and transparently.

The product aims to reduce repetitive verification, identify financial discrepancies and provide evidence-backed recommendations while maintaining human accountability.

## 2. Problem Statement

Finance and operations teams manually compare vendor invoices with purchase orders, commercial agreements and supporting records.

Fragmented information, calculation errors and inconsistent invoice details increase verification effort and delay financial processing.

General-purpose AI assistants can support document analysis, but users may still struggle to determine when recommendations are reliable and when human intervention is necessary.

## 3. The Week-3 AI Trust Cliff

The AntBox assignment scenario describes a situation where 68% of beta customers stop using an AI workflow copilot by Week 3.

This is an assignment scenario, not actual AntBox company data.

TrustFlow AI addresses three underlying challenges:

| Trust Problem | Proposed Product Response |
|---|---|
| Confident AI mistakes | Evidence-backed discrepancy explanations |
| Users do not know when to trust AI | Confidence indicators and human review |
| Value comes too slowly | Immediate sample invoice verification |

## 4. Target Segment

Primary target:

SMB finance and operations managers responsible for reviewing recurring vendor invoices and coordinating financial approvals.

Secondary users:

- Revenue operations executives.
- Partnership operations executives.
- Sales and finance coordination professionals.
- Accounts payable associates.

The primary target remains a proposed segment requiring further direct validation with finance managers.

## 5. Jobs To Be Done

When I receive a vendor invoice, I want to quickly compare it against supporting documents and understand any discrepancies so that I can make informed financial decisions without repeatedly checking every detail manually.

## 6. Research Evidence

Exploratory research was conducted using written responses from three professionals.

Key findings:

- 3/3 reported time-consuming manual document comparison.
- 3/3 identified invoice amount discrepancies.
- 3/3 identified duplicate invoice concerns.
- 3/3 supported explainable AI recommendations.
- 3/3 supported human involvement in financial approvals.
- 2/3 preferred risk-based verification.

The research is preliminary and does not meet the assignment's minimum survey sample threshold.

See [User Research](01_user_research.md).

## 7. Product Goals

- Reduce repetitive invoice verification effort.
- Identify financial discrepancies earlier.
- Make AI recommendations understandable.
- Preserve human control over financial approvals.
- Provide traceability for verification decisions.
- Deliver a useful first result within two minutes.

These are product goals, not measured outcomes.

## 8. Four-Week MVP Sprint Scope

### Engineering Constraints

- One AI Engineer.
- One Full-Stack Engineer.
- Four-week development sprint.
- Three core features only.

### Feature 1 — Evidence-Backed Invoice Verification

Priority: P0

Capabilities:

- Extract essential invoice fields.
- Validate subtotal, tax amount and total.
- Compare invoice quantity and amount with purchase orders.
- Highlight discrepancies.
- Show supporting source references.

User value:

Reduce repetitive document comparison and make verification results understandable.

Acceptance criteria:

- Essential invoice fields are displayed.
- Arithmetic discrepancies are correctly identified in defined test cases.
- Purchase order mismatches are clearly highlighted.
- Every flagged discrepancy includes an explanation.
- Missing information is not silently invented.

### Feature 2 — Confidence-Based Human Review

Priority: P0

Capabilities:

- Display verification confidence.
- Flag uncertain or conflicting information.
- Allow manual correction.
- Support human approval, rejection and override.
- Prevent unresolved discrepancies from receiving routine approval.

User value:

Help users understand when additional verification is necessary.

Acceptance criteria:

- Low-confidence cases enter the review queue.
- Users can inspect the supporting information.
- Users can correct inaccurate fields.
- Overrides require an explicit reason.
- Final payment authorization remains outside the AI system.

### Feature 3 — Guided Onboarding and Decision Audit

Priority: P0

Capabilities:

- Provide a sample invoice for immediate onboarding.
- Display invoice status in a simple dashboard.
- Record corrections and approval decisions.
- Show a timestamped decision history.

User value:

Deliver early product value and maintain accountability.

Acceptance criteria:

- A new user can reach a useful sample result within two minutes.
- Review actions update invoice status.
- Corrections and decisions generate audit records.
- Users can inspect previous decisions.

The three features above represent the proposed engineering scope. The existing prototype demonstrates portions of these features using fictional data and simulated AI outputs.

## 9. Anti-Roadmap — Four Features Deliberately Cut

| Feature Cut | Reason | Trade-off |
|---|---|---|
| Autonomous payment execution | High financial risk and authorization complexity | Preserve human accountability |
| ERP and accounting integrations | Integration effort exceeds the four-week sprint | Use sample data and manual document inputs |
| Advanced fraud and duplicate detection | Requires broader historical datasets and validation | Prioritize basic invoice discrepancies first |
| Complex contract reconciliation | Requires sophisticated extraction and business-rule interpretation | Focus on structured purchase order comparison |

Duplicate detection received support from all three participants but is deliberately deferred because the sprint has limited engineering capacity.

## 10. Core User Journey

1. Open TrustFlow AI.
2. Select a sample invoice.
3. View extracted invoice information.
4. Inspect the verification result.
5. Review confidence and supporting evidence.
6. Correct discrepancies when necessary.
7. Approve or reject the verification result.
8. Inspect the audit trail.

## 11. AI Failure Matrix

### Case 1 — Low Confidence or Unclear Input

Example: An invoice scan is partially unreadable.

UX pattern:
Highlight uncertain fields and display a review-required status.

Exact microcopy:

"Some invoice fields could not be verified confidently. Please review the highlighted information before continuing."

Fallback:
Allow manual entry or request a clearer document. Do not guess missing values.

Feedback signal:
Uncertain field, correction value and review outcome.

### Case 2 — Conflicting Sources

Example: Invoice quantity is 12 while the purchase order quantity is 10.

UX pattern:
Display invoice and purchase order values side by side.

Exact microcopy:

"Quantity mismatch detected: the invoice lists 12 units, but the purchase order lists 10. Review the supporting documents before approval."

Fallback:
Hold the invoice for clarification and human review.

Feedback signal:
Conflict category, selected source and resolution reason.

### Case 3 — User Overrides AI

Example: A finance manager rejects an AI verification recommendation.

UX pattern:
Provide an override action with a mandatory explanation.

Exact microcopy:

"You are overriding the verification recommendation. Please provide a reason. This decision will be recorded in the audit trail."

Fallback:
Retain the original recommendation and record the human decision separately.

Feedback signal:
Override reason, original recommendation and final outcome.

### Case 4 — High-Stakes Irreversible Action

Example: Authorizing payment of an invoice above USD 1,000.

UX pattern:
Block autonomous payment and require authorized human approval.

Exact microcopy:

"This payment requires authorized human approval. TrustFlow AI cannot execute the payment automatically."

Fallback:
Route the invoice to the designated financial approver.

Feedback signal:
Escalation reason, authorization outcome and policy compliance.

The example threshold comes from the assignment scenario. A production threshold would be configured according to company policy.

## 12. Additional Failure Cases — Stretch

### Case 5 — AI Response Slower Than 8 Seconds

UX pattern:
Display a progress indicator and an option to continue manually.

Exact microcopy:

"Verification is taking longer than expected. You can continue waiting or review the invoice manually."

Fallback:
Allow manual review without losing entered information. Prevent duplicate processing requests.

Feedback signal:
Response latency, timeout frequency, abandonment and manual fallback usage.

### Case 6 — Missing Supporting Data

Example: The invoice references a purchase order that is unavailable.

UX pattern:
Display an incomplete-verification status and identify the missing document.

Exact microcopy:

"The referenced purchase order is unavailable. We cannot complete the comparison until the supporting document is provided."

Fallback:
Request the missing purchase order or route the invoice for manual review.

Feedback signal:
Missing document type, upload completion and final verification outcome.

## 13. Four-Week Engineering Plan

| Week | AI Engineer | Full-Stack Engineer |
|---|---|---|
| Week 1 | Define extraction fields and validation rules | Build dashboard and guided onboarding |
| Week 2 | Implement arithmetic and PO comparison | Build invoice details and evidence interface |
| Week 3 | Implement uncertainty and conflict handling | Build review, correction and override workflows |
| Week 4 | Evaluate failure cases and guardrails | Implement persistent audit records and conduct testing |

The schedule is a proposed development plan, not a record of completed engineering work.

## 14. Product Requirements

### Functional Requirements

- Display essential invoice information.
- Verify invoice calculations.
- Compare invoices with purchase orders.
- Highlight discrepancies.
- Present supporting evidence.
- Flag uncertain cases.
- Allow manual corrections.
- Record human decisions.
- Display an audit history.

### Non-Functional Requirements

- Clear and consistent interface.
- Responsive desktop and mobile layouts.
- Transparent error handling.
- Appropriate financial data protection.
- Accessible verification information.
- Reliable audit storage in production.

## 15. Product Success Metrics

| Metric | Proposed Target |
|---|---|
| Time to first useful result | Under 2 minutes |
| Invoice field extraction accuracy | At least 95% |
| Discrepancy detection recall | At least 95% |
| Manual verification time reduction | At least 50% |
| Evidence coverage for flagged discrepancies | 100% |
| Audit completeness | 100% |
| Incorrect approval rate | At most 1% |
| User trust rating | At least 4/5 |

These targets are proposed hypotheses and have not been achieved or independently measured.

See [Metrics and Experiment](05_metrics_and_experiment.md).

## 16. Prototype Implementation

The current interactive prototype demonstrates:

- Centralized invoice dashboard.
- Sample invoice records.
- Arithmetic mismatch detection.
- Purchase order quantity mismatch detection.
- Simulated confidence indicators.
- Simulated evidence references.
- Manual invoice correction.
- Approval and rejection actions.
- Browser-session audit trail.

Live prototype:

https://trustflow-ai.pallavikar1111.workers.dev

## 17. Prototype Limitations

- Fictional invoice and purchase order data.
- No real AI document extraction.
- Simulated confidence scores.
- Simulated source evidence.
- No live financial system integration.
- Audit history is not stored in a persistent production database.
- Unresolved discrepancies can currently be approved without sufficiently strong override safeguards.
- Mandatory override reasons and production authorization controls require further development.
- Proposed failure-handling patterns are not all implemented.

The prototype demonstrates the intended user experience rather than a production-ready financial verification system.

## 18. Product Strategy Conclusion

TrustFlow AI prioritizes three capabilities: evidence-backed verification, confidence-based human review, and guided onboarding with decision traceability.

The product deliberately avoids autonomous financial execution and complex integrations during the initial sprint.

The proposed approach aims to rebuild AI trust by helping users understand recommendations, recognize uncertainty and retain control over important financial decisions.

---

[Return to Project README](README.md)
