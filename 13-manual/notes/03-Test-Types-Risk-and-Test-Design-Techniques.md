# Test Types, Risk-Based Testing and Test Design Techniques

## 1. What is Risk-Based Testing?

### The Concept

In a normal sprint, we run full planned coverage—progression, impact, and regression testing. When constraints don't allow that, we switch to **Risk-Based Testing**: prioritizing the highest-risk, highest-business-impact flows first instead of trying to test everything.

### When I trigger it as a Lead

- The build arrives late in the sprint or the release timeline gets shortened.
- There is an urgent production hotfix or a last-minute business feature addition.
- Environment instability or a high volume of defects eats into our testing window.
- QA bandwidth is suddenly limited.

### Lead Takeaway

Whenever I switch to risk-based testing, I explicitly align with Product and Dev on **what we are covering** (e.g., core Payment and Recharge flows) and **what residual risk we are accepting** by skipping low-priority areas.

## 2. Exploratory Testing vs. Ad-hoc Testing

### What they share

Both are unscripted—no formal test cases are written beforehand.

### Exploratory Testing – Structured & Charter-Based

Simultaneous learning, test design, and execution guided by a clear objective (charter).

**Telecom example:** “Explore the recharge flow specifically for edge cases around expired offers.”

### Ad-hoc Testing – Unstructured & Intuition-Based

Random, informal testing with no charter or plan—just using a hunch to try and break the app quickly.

### When I use which

- **Large, complex system → Exploratory Testing:** A full system is too big to test randomly; a charter keeps the team focused and gives direction.
- **Small, familiar module → Ad-hoc Testing:** Works well when you already know the module deeply and have strong intuition for where bugs hide.

## 3. Test Design Techniques (Telecom Project Examples)

Because exhaustive testing is impossible across features like Plan Upgrade, Bill Payment, and Onboarding, I use these four techniques to get **maximum coverage with the fewest test cases**.

### 1. Equivalence Partitioning (EP)

Split inputs into valid and invalid groups and test one representative value from each.

**Example:** A telecom plan requires customer age between **18 and 60**. We test one valid value (e.g., 30) and two invalid partitions (below 18, above 60).

### 2. Boundary Value Analysis (BVA)

Focus right on the edges of a range, since defects cluster at boundaries.

**Example:** Plan upgrade requires a monthly spend between **₹500 and ₹5,000**. We test **499, 500, 501** and **4,999, 5,000, 5,001**.

### 3. Decision Table Testing

Used when an outcome depends on multiple business conditions combined together.

**Example:** A customer can upgrade their plan only if **Account is Active + No Outstanding Bill + Eligibility Check Passed**. A decision table maps every combination of these three conditions to its exact expected result.

### 4. Error Guessing

Relies on tester experience rather than written requirements to catch real-world user mistakes.

**Example:** Double-clicking the Upgrade button, refreshing the page mid-payment, or hitting the browser Back button during a transaction.
