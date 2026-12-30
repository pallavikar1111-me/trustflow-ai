# TrustFlow AI — Competitive Teardown

**Prepared by:** Pallavi Kar  
**Assignment:** AntBox Product Intern  
**Domain:** Finance and Operations  
**Testing Date:** 30 December 2026

## 1. Objective

Evaluate existing AI tools for invoice verification and identify product opportunities to improve accuracy, transparency, workflow efficiency and user trust.

## 2. Competitors Selected

| Competitor | Product Category |
|---|---|
| ChatGPT | General-purpose AI assistant |
| Google Gemini | General-purpose AI assistant |

Both tools can analyze invoice information through natural-language prompts.

The evaluation focuses on invoice verification workflows rather than the overall capabilities of either platform.

## 3. Testing Methodology

Three fictional invoice scenarios were prepared to evaluate:

- Invoice information extraction.
- Arithmetic verification.
- Purchase order comparison.
- Discrepancy identification.
- Explanation quality.
- Human review recommendations.
- Workflow transparency.

All invoice data used during testing was fictional.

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
- Avoid unconditional approval without sufficient evidence.

### ChatGPT Observation

ChatGPT provided structured invoice information and arithmetic verification.

The conversational workflow required the user to supply invoice information and verification instructions manually.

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

### Product Opportunity

Provide automatic discrepancy highlighting, editable invoice fields and a structured review queue.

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
- GST cannot be compared directly because the PO does not specify tax.
- Human review required.

### ChatGPT Observation

ChatGPT identified the quantity and pre-tax amount discrepancies and recommended human review.

The workflow still required manual provision of the invoice and purchase order information.

### Product Opportunity

Provide a side-by-side invoice and purchase order comparison interface with visible discrepancies and review actions.

## 7. Google Gemini Evaluation

Google Gemini was selected as the second competitor for the invoice verification workflow.

The evaluation criteria include:

- Correct extraction of invoice information.
- Arithmetic mismatch detection.
- Purchase order comparison.
- Explanation of discrepancies.
- Supporting evidence visibility.
- Human review recommendations.

Exact Gemini observations should be interpreted alongside the original testing screenshots.

No unsupported accuracy scores or performance measurements are claimed.

## 8. Competitive Comparison

| Evaluation Dimension | ChatGPT | Google Gemini | TrustFlow AI Prototype |
|---|---|---|---|
| Interface | Conversational | Conversational | Dedicated invoice dashboard |
| Invoice analysis | Prompt-based | Prompt-based | Sample invoice workflow |
| Arithmetic validation | Demonstrated in testing | Refer to test evidence | Demonstrated |
| PO comparison | Demonstrated in testing | Refer to test evidence | Sample quantity comparison |
| Discrepancy explanations | Text response | Text response | Structured result panel |
| Human review | Text recommendation | Text recommendation | Interactive review workflow |
| Manual correction | Conversational follow-up | Conversational follow-up | Editable fields |
| Approval and rejection | Not demonstrated in tested workflow | Not demonstrated in tested workflow | Interactive actions |
| Audit trail | Not demonstrated in tested workflow | Not demonstrated in tested workflow | Browser-session audit log |
| Confidence indicators | Not demonstrated in tested workflow | Not demonstrated in tested workflow | Simulated indicators |

This comparison concerns the specific workflows evaluated, not every feature available across the competing platforms.

## 9. Trust and Workflow Friction

### Friction 1 — Repetitive prompting

Users may need to repeatedly provide invoice details and verification instructions.

Product response: A standardized invoice verification workflow.

### Friction 2 — Unstructured exception management

Conversational results require users to translate findings into operational actions.

Product response: A dedicated review queue with discrepancy details.

### Friction 3 — Decision accountability

The tested conversational workflow does not demonstrate a dedicated financial approval and audit process.

Product response: Human approval, correction, rejection and audit recording.

### Friction 4 — Evidence visibility

Users need to understand the relationship between the source information and the verification result.

Product response: Side-by-side document comparison and evidence references.

## 10. Product Differentiation

TrustFlow AI is designed as a specialized invoice verification workspace rather than a general-purpose conversational assistant.

Its proposed differentiation includes:

- Structured invoice verification.
- Automated arithmetic checks.
- Purchase order comparison.
- Visible discrepancy explanations.
- Confidence indicators.
- Human review and correction.
- Approval and rejection workflows.
- Decision traceability.

## 11. Competitive Testing Evidence

Supporting screenshots should be available in the repository's assets folder.

Evidence should include:

- Original invoice verification prompts.
- ChatGPT responses.
- Gemini responses.
- Arithmetic mismatch detection.
- Purchase order mismatch detection.
- Observable workflow friction.

## 12. Evaluation Limitations

- The evaluation uses fictional invoice information.
- The sample size is limited.
- No controlled processing-time benchmark was conducted.
- No statistically validated accuracy comparison was conducted.
- General-purpose AI tools may support additional workflows through integrations.
- TrustFlow AI uses simulated confidence scores and evidence references.
- TrustFlow AI is not currently connected to a real AI extraction engine.
- The prototype and competitor tests use separate fictional datasets.

## 13. Conclusion

General-purpose AI assistants can support invoice analysis and discrepancy identification.

The product opportunity for TrustFlow AI is to combine verification results with a structured financial workflow, transparent explanations, human review and decision traceability.

Further testing is required to establish measurable improvements in efficiency, accuracy and user trust.

---

[Return to Project README](README.md)
