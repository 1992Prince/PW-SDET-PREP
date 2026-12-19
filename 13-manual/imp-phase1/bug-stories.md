

### **Monthly Release Cycle – Project Process**

1. **Overall release duration:** One month.
2. **First 2 weeks – Embedded application team activities:**
   - Development of assigned features.
   - Component-level testing by individual application teams.
   - Fixing defects and completing validation.
   - Deployment of application builds to the common QA/SIT environment.
3. **Remaining 2 weeks – E2E team activities:**
   - Integration testing across applications.
   - End-to-end business journey validation.
   - Progression testing and defect validation.
   - Regression testing of existing functionality.
   - Release readiness assessment and reporting.
4. **Release closure:**
   - Code freeze and final defect review.
   - UAT and release sign-off.
   - Go/No-Go decision and production deployment.

**One correction:** You mentioned “remaining 3 weeks.” A one-month cycle with the first 2 weeks allocated to embedded teams leaves approximately **2 weeks**, not 3. If your actual project uses 2 weeks for embedded teams followed by 3 weeks for E2E, that is a 5-week release cycle.

I'll use the two-week plus two-week structure unless you confirm otherwise.

# **Three Bug Stories – Interview Preparation**

## **Bug 1: Recharge Amount Limit**

**Use for:** Bug rejection, conflict with developer, unclear requirements, Shift-Left, boundary and negative testing.

**1. Requirement**

\- Requirement stated: "Prepaid customer can recharge with an amount between ₹10 and ₹5000."

**2. Defect identification**

- During boundary testing, I found that exactly ₹5000 was rejected with "Invalid amount".
- Negative testing also showed that ₹0 and ₹0.50 were accepted, creating recharge transactions with zero validity.

**3. Developer rejection**

- Developer argued that "between ₹10 and ₹5000" meant ₹5000 was excluded.
- The ticket was closed as "Not a defect".

**4. How I handled it**

- I showed that a ₹5000 recharge pack already existed in the live catalog, contradicting the application's validation.
- I raised separate defects for accepting ₹0 and decimal amounts.
- I involved the BA and PO to clarify the expected business behaviour.
- The BA confirmed that both ₹10 and ₹5000 were inclusive, and only whole-number amounts were allowed.

**5. Resolution and prevention**

- Developer fixed the validation.
- BA updated the acceptance criteria with exact boundaries and invalid-input rules.
- QA started participating in refinement to identify boundary and negative scenarios before development.

**Spoken summary:** "A recharge limit requirement was ambiguous. The developer rejected my bug, so I used the live catalog as evidence, involved the BA to confirm the rule, and ensured boundary conditions were clarified during refinement."

## **Bug 2: Loyalty Discount Missing from Invoice**

**Use for:** "Works on my machine", late defect, cross-team ownership, E2E integration challenges, severity vs. priority.

**1. Context**

- Telecom billing platform for a postpaid mobile operator.
- Three teams deploy independently: Billing, Plan Catalog and CRM/Order Management.
- A new feature was introduced: an add-on data pack with a 10% loyalty discount.

**2. Defect identification**

- After all three teams deployed to the integrated staging environment, our E2E team executed the complete flow.
- Customer purchased the add-on pack, CRM created the order, Billing processed it and generated the invoice.
- The invoice showed the full price instead of applying the 10% discount.
- Individual component tests had passed, but the integration flow failed.

**3. Developer rejection**

- Billing developer said the discount flag was missing from the order payload.
- CRM developer said it was passing the data received from Plan Catalog.
- The defect was initially rejected as "Works as designed".

**4. Investigation and collaboration**

- I collected the Order ID, API request/response logs across services and invoice screenshot.
- Traced the payload across Catalog, CRM and Billing.
- Identified that the Catalog API had renamed `discountPercent` to `loyaltyDiscountPct` without updating the interface specification.
- CRM did not map the renamed field, so Billing never received the discount flag.
- I arranged a joint triage call with all three developers, PO and BA.
- BA confirmed the requirement: loyalty discount must appear on the first invoice.

**5. Resolution and prevention**

- Catalog reverted the field name through a hotfix.
- CRM added mapping validation to prevent silent failures.
- Defect was reclassified as an integration defect.
- QA added an E2E discount scenario and a consumer-driven contract test between Catalog and CRM.

**Spoken summary:** "A discount missing on invoices passed every team's tests but failed E2E. I traced the payload across services, identified an API contract change, involved the PO and BA, and ensured contract tests were added to prevent recurrence."

## **Bug 3: Double Charge During Auto-Renewal**

**Use for:** Production bug, escaped defect, hotfix, RCA, tight deadline trade-offs, Go/No-Go.

**1. Requirement and context**

- Requirement: "On plan expiry, auto-renew the plan if balance is sufficient. Charge once."
- Release was tied to a festival offer date, so the deployment deadline was fixed.

**2. What was missed before release**

- We tested normal renewal, low balance and insufficient balance scenarios.
- We did not test a payment gateway timeout followed by a retry.
- The sandbox could not simulate timeouts, and the requirement did not explicitly mention duplicate-charge protection.
- I flagged this as an open risk during Go/No-Go. Business decided to proceed due to the deadline, and the risk was documented.

**3. Production issue**

- Within hours of deployment, approximately 2,000 customers were charged twice.
- The issue was identified through an increase in customer care tickets.

**4. Hotfix process**

- Immediately switched off auto-renew retry using a feature flag to prevent further duplicate charges.
- Development implemented an idempotency key to ensure one renewal could only be charged once.
- QA validated timeout and retry scenarios using a gateway stub.
- We performed focused regression on renewal flows and recommended a limited Go after successful validation.
- Finance processed refunds, and customer care sent proactive SMS notifications.

**5. RCA and preventive actions**

- **Root cause:** Missing idempotency handling in renewal and retry logic.
- **Contributing factors:** Missing timeout scenario, sandbox limitation, unclear requirement and no duplicate-transaction alert.
- Added timeout and retry scenarios to regression.
- Added monitoring alerts for duplicate transactions.
- Updated the Go/No-Go checklist to require mitigation plans for known risks, such as feature flags.

**Spoken summary:** "A double charge escaped to production because retry-after-timeout was untested. I had flagged it, but the deadline won. We disabled retries, validated an idempotency hotfix, completed RCA and strengthened regression and monitoring."

## **Quick revision – Which story to use?**

| Interview question              | Story |
| ------------------------------- | ----- |
| Developer rejects my bug        | Bug 1 |
| Unclear requirement             | Bug 1 |
| Boundary and negative testing   | Bug 1 |
| Works on my machine             | Bug 2 |
| Defect found during integration | Bug 2 |
| Cross-team ownership            | Bug 2 |
| Severity vs. priority           | Bug 2 |
| Production escaped defect       | Bug 3 |
| Hotfix and RCA                  | Bug 3 |
| Tight deadline trade-off        | Bug 3 |
| Go/No-Go decision               | Bug 3 |

**Important:** These are three distinct stories with three different lessons: requirement clarity, integration quality and production risk management. Keep the technical details consistent if the interviewer asks follow-up questions. In particular, only describe the 2,000-customer impact and actual hotfix actions as your own experience if those are verified project facts.