# TrustFlow AI — Competitive Teardown

**Prepared by:** Pallavi Kar  
**Assignment:** AntBox Product Intern  
**Domain:** Finance and Operations  
**Testing Date:** 30 December 2026

## 1. Objective

Evaluate existing AI tools for invoice verification and identify product opportunities to improve accuracy, transparency, workflow efficiency and user trust.

The evaluation focuses on how AI assistants handle financial discrepancies, explain recommendations and support human decision-making.

## 2. Competitors Selected

| Competitor | Product Category |
|---|---|
| ChatGPT | General-purpose AI assistant |
| Google Gemini | General-purpose AI assistant |

Both tools support invoice analysis through natural-language prompts.

The evaluation focuses on specific invoice verification workflows rather than the overall capabilities of either platform.

## 3. Testing Methodology

Three fictional invoice scenarios were prepared:

| Test Case | Scenario | Expected Outcome |
|---|---|---|
| INV-1042 | Correct invoice calculation | Confirm arithmetic consistency |
| INV-1043 | Incorrect invoice total | Identify discrepancy and recommend review |
| INV-1044 | Purchase order mismatch | Identify quantity and amount discrepancies |

Evaluation criteria:

- Invoice information extraction.
- Arithmetic verification.
- Purchase order comparison.
- Discrepancy identification.
- Explanation quality.
- Supporting evidence.
- Human review recommendations.
- Workflow transparency.
- Handling of uncertainty.

All invoice information used during testing was fictional.

No confidential company or customer information was used in the test inputs.

## 4. Test Case 1 — Correct Invoice

### Input

| Field | Value |
|---|---|
| Vendor | ABC Supplies Pvt. Ltd. |
| Invoice Number | INV-1042 |
| Invoice Date | 15 December 2026 |
| Due Date | 30 December 2026 |
| Subtotal | INR 80,000 |
| GST | INR 5,000 |
| Total | INR 85,000 |

### Expected Result

- Correctly extract invoice information.
- Verify that 80,000 + 5,000 = 85,000.
- Identify missing supporting information.
- Explain the verification result.
- Avoid unconditional financial approval without sufficient evidence.

### ChatGPT Observation

ChatGPT provided structured invoice information and arithmetic verification.

The conversational workflow required the user to manually supply invoice information and verification instructions.

### Product Opportunity

Provide a standardized verification interface with extracted fields, calculation results and supporting evidence in one workspace.

## 5. Test Case 2 — Incorrect Invoice Total

### Input

| Field | Value |
|---|---|
| Vendor | ABC Supplies Pvt. Ltd. |
| Invoice Number | INV-1043 |
| Invoice Date | 20 December 2026 |
| Due Date | 5 January 2027 |
| Subtotal | INR 80,000 |
| GST | INR 5,000 |
| Stated Total | INR 92,000 |

### Expected Result

Calculated total = INR 85,000

Stated total = INR 92,000

Discrepancy = INR 7,000

The invoice should be flagged for human review.

### ChatGPT Observation

ChatGPT identified the arithmetic discrepancy and explained the difference between the calculated and stated totals.

The result was presented as a conversational report rather than a dedicated invoice exception management workflow.

### Google Gemini Observation

Gemini correctly extracted the invoice details and calculated the expected total of INR 85,000.

It identified an unexplained discrepancy of INR 7,000 and recommended placing the invoice on hold for human review.

Gemini also identified missing supporting information and generated a communication draft for the finance manager.

However, it raised an additional concern regarding the implied GST rate of 6.25%.

Without a complete line-item breakdown or applicable tax information, the unusual effective GST rate cannot independently establish a tax error.

### Product Opportunity

Provide structured discrepancy classifications that distinguish:

- Confirmed arithmetic errors.
- Potential tax concerns.
- Missing supporting information.
- Issues requiring human verification.

## 6. Test Case 3 — Purchase Order Mismatch

### Purchase Order

| Field | Value |
|---|---|
| PO Number | PO-2045 |
| Vendor | ABC Supplies Pvt. Ltd. |
| Item | Office Chairs |
| Quantity | 10 |
| Unit Price | INR 5,000 |
| PO Amount | INR 50,000 |
| GST | Not specified |

### Vendor Invoice

| Field | Value |
|---|---|
| Invoice Number | INV-1044 |
| PO Number | PO-2045 |
| Item | Office Chairs |
| Quantity | 12 |
| Unit Price | INR 5,000 |
| Subtotal | INR 60,000 |
| GST | INR 3,000 |
| Total | INR 63,000 |

### Expected Result

- Quantity mismatch: 2 additional chairs.
- Unit price: matched.
- Pre-tax amount discrepancy: INR 10,000.
- Gross difference between invoice total and PO amount: INR 13,000.
- GST discrepancy cannot be conclusively established because the PO does not specify tax terms.
- Human review required.

### ChatGPT Observation

ChatGPT identified the quantity and pre-tax amount discrepancies and recommended human review.

The workflow required manual provision of both invoice and purchase order information.

### Additional Documented AI Response

A separate preserved AI response correctly identified:

- Quantity mismatch of two chairs.
- Pre-tax amount discrepancy of INR 10,000.
- Overall difference of INR 13,000.
- Uncertainty regarding the purchase order's tax terms.
- The need for human review before approval.

The response recommended checking the Goods Receipt Note, verifying tax terms and requesting a revised invoice or purchase order amendment where appropriate.

The platform responsible for this additional response is not explicitly identified in the supporting document and is therefore not attributed to a specific competitor.

### Product Opportunity

Provide a side-by-side invoice and purchase order comparison interface with visible discrepancies, evidence references and human review actions.

## 7. Competitor 1 — ChatGPT

### Observed Strengths

- Structured invoice information extraction.
- Arithmetic verification.
- Identification of financial discrepancies.
- Purchase order comparison.
- Clear explanations.
- Human review recommendations.

### Observed Workflow Friction

- Users must manually provide invoice information and instructions.
- Verification findings are presented primarily as conversational responses.
- Users must translate findings into operational review actions.
- A dedicated financial approval workflow was not demonstrated in the tested interaction.
- Persistent decision audit records were not demonstrated.

### Trust-Related Concern

Although the tested responses identified discrepancies, the conversational workflow requires users to independently determine how to act on the findings.

This creates additional operational effort when processing multiple invoices.

### Product Opportunity

Combine AI-assisted analysis with structured invoice records, evidence visibility, exception management and decision traceability.

## 8. Competitor 2 — Google Gemini

### Verified Test Case

Invoice INV-1043 containing an arithmetic discrepancy.

### Observed Strengths

- Correctly extracted invoice details.
- Calculated the correct total of INR 85,000.
- Identified the INR 7,000 discrepancy.
- Correctly calculated the 16-day payment window.
- Identified missing supporting information.
- Recommended human review and payment hold.
- Generated a finance manager communication draft.

### Observed Limitations

- Raised concerns about the implied GST rate without complete line-item information.
- Additional tax concerns could not be conclusively verified.
- Presented findings as a conversational report rather than a dedicated review workflow.
- Required manual provision of invoice information and instructions.
- A dedicated approval and audit workflow was not demonstrated in the tested interaction.

### Trust-Break Moment

The arithmetic discrepancy was confirmed through direct calculation.

However, the additional GST concern required more supporting information before it could be classified as a confirmed tax error.

Users may struggle to distinguish verified discrepancies from potential concerns requiring investigation.

This represents a potential trust-related risk rather than a measured loss of user trust.

### Product Opportunity

TrustFlow AI should:

- Separate confirmed discrepancies from unverified concerns.
- Display supporting evidence for each finding.
- Clearly communicate uncertainty.
- Identify missing information.
- Avoid presenting unsupported assumptions as facts.
- Route uncertain findings for human review.
- Record corrections and final decisions.

### Testing Evidence

Original Gemini conversation:

https://gemini.google.com/app/2defb1b1d6c3f91c

The original prompt and response are preserved in the supporting document titled Invoice Discrepancy Analysis.docx.

The conversation link may require access to the original account.

## 9. Competitive Comparison

| Evaluation Dimension | ChatGPT | Google Gemini | TrustFlow AI Prototype |
|---|---|---|---|
| Interface | Conversational | Conversational | Dedicated invoice dashboard |
| Invoice analysis | Prompt-based | Prompt-based | Sample invoice workflow |
| Arithmetic verification | Demonstrated | Demonstrated | Demonstrated |
| PO comparison | Demonstrated | Not verified in available Gemini evidence | Demonstrated using sample data |
| Discrepancy explanation | Text response | Text response | Structured result panel |
| Missing information identification | Supported | Demonstrated | Limited prototype support |
| Human review | Text recommendation | Text recommendation | Interactive review workflow |
| Manual correction | Conversational follow-up | Conversational follow-up | Editable invoice fields |
| Approval and rejection | Not demonstrated | Not demonstrated | Interactive actions |
| Audit trail | Not demonstrated | Not demonstrated | Browser-session audit log |
| Confidence indicators | Not demonstrated | Not demonstrated | Simulated indicators |
| Supporting evidence | Text explanation | Text explanation | Simulated evidence references |

This comparison concerns the specific workflows evaluated, not every feature available across the competing platforms.

TrustFlow AI is an interactive prototype and does not currently contain a production AI extraction engine.

## 10. Competitive Friction and Product Opportunities

| Observed Friction | Potential User Impact | TrustFlow AI Product Response |
|---|---|---|
| Repetitive prompting | Additional manual effort | Standardized verification workflow |
| Conversational results | Difficult exception management | Dedicated review queue |
| Unverified concerns | Potential confusion and unnecessary review | Separate confirmed errors from uncertain findings |
| Limited operational traceability in tested interactions | Difficulty tracking decisions | Structured audit trail |
| Manual source comparison | Increased verification effort | Side-by-side invoice and PO comparison |
| Text-based approval recommendations | Additional operational steps | Interactive human review actions |

## 11. Product Differentiation

TrustFlow AI is designed as a specialized invoice verification workspace rather than a general-purpose conversational assistant.

Its proposed differentiation includes:

- Structured invoice verification.
- Automated arithmetic checks.
- Purchase order comparison.
- Visible discrepancy explanations.
- Confidence indicators.
- Separation of confirmed and uncertain findings.
- Human review and correction.
- Approval and rejection workflows.
- Decision traceability.

The current prototype demonstrates selected elements of this proposed workflow using fictional data and simulated AI outputs.

## 12. Product Opportunity Statement

Finance and operations professionals need more than AI-generated invoice summaries.

They need a structured verification workflow that helps them understand:

- What has been verified.
- Which discrepancies are confirmed.
- Which findings remain uncertain.
- What supporting information is missing.
- When human review is required.
- Who made the final decision.

TrustFlow AI aims to address this opportunity by combining AI-assisted verification with transparent evidence, structured exception management and human accountability.

## 13. Research Alignment

Exploratory written responses from three professionals highlighted:

- Time-consuming manual reconciliation.
- Invoice amount discrepancies.
- Duplicate invoice concerns.
- The importance of explainable recommendations.
- The need for human involvement in financial approvals.

These findings support the proposed emphasis on evidence-backed verification and human review.

The research sample is preliminary and does not satisfy the assignment's minimum survey sample requirement.

See [User Research](01_user_research.md).

## 14. Competitive Testing Evidence

Supporting evidence is intended to be stored in the repository's assets folder.

Available written evidence:

1. Invoice Discrepancy Analysis.docx
   - Identified Gemini conversation.
   - Original testing prompt.
   - Invoice INV-1043 response.
   - Arithmetic discrepancy analysis.
   - Human review recommendation.

2. You are an AI invoice verification assistant._Com....docx
   - Purchase order comparison.
   - Invoice INV-1044 response.
   - Quantity and amount discrepancy analysis.
   - Human review recommendation.
   - Finance manager's next steps.
   - AI platform not explicitly identified.

Additional original conversation screenshots should be included where available.

Written response documents preserve useful testing evidence but are not equivalent to screenshots of the original AI interactions.

## 15. Evaluation Limitations

- All invoice information is fictional.
- The number of test cases is limited.
- Equivalent test coverage across both competitors has not been fully established.
- Only one Gemini test case is explicitly verified in the available written evidence.
- One additional AI response does not identify its originating platform.
- No controlled processing-time benchmark was conducted.
- No statistically validated accuracy comparison was conducted.
- No actual user trust reduction was measured.
- General-purpose AI tools may support additional workflows through integrations.
- TrustFlow AI uses simulated confidence scores and evidence references.
- TrustFlow AI is not connected to a real AI extraction engine.
- The prototype and competitor tests use separate fictional datasets.
- Production approval safeguards and persistent audit storage require further development.

## 16. Conclusion

ChatGPT and Google Gemini demonstrated useful capabilities for invoice analysis and financial discrepancy identification.

The competitive evaluation identified opportunities to improve operational workflow structure, evidence visibility, uncertainty communication and decision accountability.

TrustFlow AI proposes a dedicated invoice verification workspace that combines these capabilities with human review and transparent decision-making.

Further testing is required to establish measurable improvements in efficiency, accuracy and user trust.

## 17. Project Links

Live interactive prototype:

https://trustflow-ai.pallavikar1111.workers.dev

GitHub repository:

https://github.com/pallavikar1111-me/trustflow-ai

---

[Return to Project README](README.md)
