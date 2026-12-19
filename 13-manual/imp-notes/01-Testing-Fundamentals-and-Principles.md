# Testing Fundamentals and Principles

## 1. What is Risk Mitigation?

Risk Mitigation simply means spotting what could go wrong before it happens and taking steps to prevent it—or reduce the damage if it does.

> We can never eliminate 100% of bugs, so risk mitigation is about reducing the chance and impact of major failures.

## 2. What do you understand by Testing?

- For me, testing isn't just about finding bugs at the end of a sprint.
- It is a continuous risk-mitigation process across the entire SDLC.
- Its real job is to prevent defects early, validate that the product actually delivers business value, and give leadership clear data to make confident release decisions.

## 3. What are Testing Objectives?

1. **Prevent defects early:** Review requirements and designs during grooming to catch gaps before a single line of code is written.
2. **Find defects before customers do:** Uncover functional, security, and performance issues in lower environments.
3. **Reduce production risk:** Protect revenue-critical flows (like payments or a ₹199 telecom recharge) from failing live.
4. **Enable Go/No-Go decisions:** Give Product and stakeholders objective data (test coverage, open risks, bug severity) to decide if we are ready to ship.
5. **Build confidence:** Ensure the product is actually usable and meets the customer's real-world needs.

## 4. What are the 7 Testing Principles?

1. **Testing shows the presence of defects, not their absence:** We can never certify a product as 100% bug-free—our goal is to reduce risk to an acceptable level.
2. **Exhaustive testing is impossible:** We can't test every input or path, so I use Risk-Based Testing and test design techniques (like Equivalence Partitioning) to test smart.
3. **Early testing saves time and money (Shift-Left):** Fixing a requirement gap during grooming is 10x cheaper than fixing a production hotfix.
4. **Defects cluster together (80/20 rule):** Most bugs hide in a few complex modules—like Payment or Offer-calculation—so I allocate heavier testing effort there.
5. **Pesticide paradox:** Running the exact same test suite repeatedly stops finding new bugs, so we regularly review, refresh, and add new scenarios.
6. **Testing is context-dependent:** How we test a telecom recharge app is very different from a medical device—our depth and rigor always match the domain's risk.
7. **Absence-of-errors fallacy:** Shipping a bug-free app is still a failure if it doesn't solve the user's actual business problem.

## 5. Verification vs. Validation

- **Verification (Static):** Answers, “Are we building the product right?” It involves no code execution—just reviewing requirement documents, designs, and walkthroughs.
- **Validation (Dynamic):** Answers, “Did we build the right product?” It involves actually executing test cases on the live system to confirm it meets user needs and business requirements.

**Telecom example:**
- **Verification:** Reviewing the recharge SRS document to confirm the ₹199 offer amount is specified correctly.
- **Validation:** Actually performing a ₹199 recharge in the app and checking that the balance updates accurately.

## 6. Functional vs. Non-Functional Testing

- **Functional Testing:** Checks what the system does—validating that every feature works as per business requirements (UI, API, DB, user flows).
- **Non-Functional Testing:** Checks how well the system behaves under real-world conditions—speed, load, security, usability, compatibility, and localization.

**Telecom example:**
- **Functional:** Confirms that a ₹199 recharge adds the correct validity and balance.
- **Non-Functional:** Confirms that the recharge page still loads within 2 seconds during an IPL-time traffic surge.
