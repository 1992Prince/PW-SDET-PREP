# Test Strategy and Test Plan

# Part A – Test Strategy

## 1. What Is Test Strategy?

A test strategy is a high-level document that outlines the testing approach for a software project.

- A test strategy is your team's rulebook for testing.
- It answers one question: **How do we decide what gets tested and how?**
- A test plan is temporary. It covers one release, the dates, the owners, and the exact scope for that version.
- A test strategy covers every release. It is created at program level or organisational level and is consistent for a long time. It stays the same while the plans keep changing.

A good strategy is built around five broad areas:
- **Risk:** What actually matters most if it breaks?
- **Test levels:** Unit, integration, system and acceptance—and how far each one goes.
- **Automation and tools:** What runs in CI on every commit and what stays manual.
- **Environments and data:** Where the tests run and how you get realistic data.
- **Entry and Exit criteria:** The clear line that says the team can start testing and testing is done and the release can ship.

### Interview-ready opening

> A Test Strategy is a high-level, product-wide document that defines our overall approach to software testing. It answers the question: “How do we ensure quality across our product?” by setting the rules for testing types, tools, environments, automation, and risk management. Unlike a Test Plan, it rarely changes from release to release.
>
> It is designed at the product level so all teams follow one common standard. For example, in Amazon Marketplace, there are multiple smaller teams—like Search, Cart, Checkout, and Payment. All of them follow the same product-level Test Strategy. Then, for every sprint or release, each team creates its own Test Plan based on this strategy to define who will test what and when.

## 2. Mnemonic: S.T.A.R.T.E.D. – 7 Components

Think: **“Before a project gets STARTED, we define the Test Strategy.”**

- **S** – Scope & Objectives
- **T** – Testing Levels & Types
- **A** – Automation Approach
- **R** – Risk & Mitigation
- **T** – Test Environments & Data
- **E** – Entry & Exit Criteria
- **D** – Defect Management

## 3. Explaining Each Component (Amazon Marketplace Example)

### S – Scope & Objectives

Defines which product functionalities are in-scope and out-of-scope so teams know their boundaries.

- **In-Scope:** The team must test all core Amazon Marketplace features—product search, cart, checkout, payment processing, Prime benefits, and order tracking.
- **Out-of-Scope:** Third-party seller internal ERP systems and external bank servers are out-of-scope (these are handled using mocks or stubs).

### T – Testing Levels & Types

Defines what types of testing every team must perform and when they must run them.

- **Functional:** Unit, integration, and end-to-end tests for search, cart, and 1-Click ordering.
- **BVT (Build Verification Testing) / Smoke Testing:** The team must run automated smoke/BVT tests on every new build to verify that critical paths (like login, search, and add-to-cart) work before accepting the build for deeper testing.
- **Sanity Testing:** After a minor bug fix or code change, the team must perform sanity testing to quickly verify that the specific fix works without running the entire suite.
- **Regression Testing:** Before every release, the team must run regression tests to ensure new features have not broken existing Marketplace functionality.
- **Performance/Load:** The team must simulate millions of concurrent users to prepare for peak events like Prime Day and Black Friday.
- **Security:** The team must validate PCI-DSS compliance, payment encryption, and protection against SQL injection or account takeovers.
- **Compatibility:** The team must verify the platform across major browsers (Chrome, Safari, Edge) and devices (iOS, Android, Kindle, desktop).
- **Localization:** The team must validate multi-currency pricing, regional taxes (GST, VAT, Sales Tax), and local languages.

### A – Automation Approach

Sets the rule for how much and what to automate.

Follow the Test Pyramid:
- **70% Automated Unit Tests** running on every code commit.
- **20% API/Service Integration Tests** validating inventory, pricing, and shipping microservices.
- **10% UI End-to-End Tests** focused strictly on critical revenue paths (Login → Add to Cart → Checkout → Pay).

### R – Risk & Mitigation

Identifies what could go wrong at scale and how teams must prepare for it.

- **Risk:** A massive traffic spike during a flash sale could crash the payment microservice.
- **Mitigation:** The team must run auto-scaling load tests and chaos engineering tests (intentionally shutting down servers in staging) before major sale events.

### T – Test Environments & Data

Defines where testing happens and how sensitive data is protected.

- The team must use dedicated Dev, QA, Staging, and Production-mirror environments.
- The team must use synthetic or masked customer data and sandbox payment gateways (test credit cards) so real customer financial data is never exposed.

### E – Entry & Exit Criteria

Defines the strict quality gates for starting and finishing testing.

- **Entry Criteria:** Testing only begins when the code builds cleanly, unit tests pass at 100%, and the staging environment is stable.
- **Exit Criteria:** A release is only approved for production when there are zero open P0/P1 defects, a 95%+ automated regression pass rate, and checkout response times stay under 2 seconds under peak load.

### D – Defect Management

Standardizes how bugs are logged, prioritized, and resolved across all teams.

The team must classify every bug by severity and priority. A P0 (Blocker)—like a checkout crash—halts deployment immediately, while a P3 (Minor)—like a slight UI alignment issue on a help page—is logged for a future sprint.

## 4. What If a Team Doesn't Follow the Test Strategy Document?

- If a team doesn't follow the Test Strategy, quality becomes inconsistent across the product, which leads to missed defects, production outages, security risks, and slower releases.
- Because it’s a product-wide standard, even one team ignoring it—like the Payment team skipping load tests—can break the entire customer experience.
- If I see this happening, I wouldn't just police the team. First, I’d do a quick root cause analysis by talking to them and reviewing their current testing process to understand why they aren't following it—whether it's tight deadlines, missing tools, or a lack of awareness.
- I’d also check if the strategy itself is outdated or too rigid, and update it with their feedback if needed.
- Finally, instead of relying on manual tracking, I’d align with them during Test Plan reviews and automate key rules—like unit test coverage and security scans—directly into the CI/CD pipeline so quality gates are enforced automatically.

## 5. How Would You Create a New Test Strategy for a New Project?

**Example: Test Strategy for Amazon (E-commerce Platform)**

For a massive, high-traffic platform like Amazon, downtime or a broken checkout flow directly costs millions.

To build a Test Strategy for a new project from scratch, I follow these steps:

1. **Understand the Product, Architecture & Business Goals**
   - **Why:** You need to know what drives revenue and how the system is built before deciding how to test it.
   - **Example:** For Amazon Marketplace, knowing that Search → Cart → Checkout is the core revenue path immediately tells me where to focus maximum testing effort.

2. **Identify Key Risks & Compliance Needs**
   - **Why:** Testing is about risk mitigation—this ensures we prioritize areas where a failure would cause the biggest damage. We can't test everything equally, so we prioritize high-impact areas where a failure could cause the biggest financial, legal, or customer damage.
   - **Example:** On Amazon, Checkout bugs, payment data leaks (PCI-DSS), and Prime Day crashes get top priority, while low-risk pages like “About Us” get minimal testing.

3. **Define Scope & Mandatory Testing Types**
   - **Why:** It sets clear boundaries so teams don't waste time on out-of-scope areas or skip critical test levels.
   - **Example:** Marking Cart and Payment as in-scope (requiring BVT, Functional, Regression, and Localization), while marking external bank servers as out-of-scope (handled via mocks).

4. **Establish the Automation & Tooling Approach**
   - **Why:** To get fast feedback in CI/CD without building a slow, flaky test suite that slows down releases.
   - **Example:** Adopting the Test Pyramid—70% unit tests, 20% API tests for microservices, and 10% UI tests for critical user flows.

5. **Plan Environments & Test Data**
   - **Why:** To prevent environment bottlenecks and ensure real customer data is never exposed during testing.
   - **Example:** Setting up dedicated Dev, QA, and Staging environments using masked customer data and sandbox payment gateways.

6. **Set Entry/Exit Criteria & Defect Management Rules**
   - **Why:** It removes guesswork and gives every team objective Go/No-Go standards for releases.
   - **Example:** Defining that no release goes live with an open P0 blocker, or if checkout response time exceeds 2 seconds under load.

7. **Review with Stakeholders & Keep It Living**
   - **Why:** A strategy only works if Dev, Product, and QA agree to it—and it must evolve as the project grows.

# Part B – Test Plan

## 6. What Is a Test Plan?

### Interview-ready opening

> A Test Plan is a detailed, release-specific or sprint-specific document derived from the product-level Test Strategy. While the Test Strategy defines the overarching rules for the whole product, the Test Plan answers the practical questions for a specific release: “Who will test what, when, and how?”
>
> Unlike a Test Strategy, a Test Plan is a living document—it changes for every new feature, sprint, or release, and is usually created by a QA Lead or Test Manager.
>
> For example, if Amazon Marketplace has one common Test Strategy, the Checkout Team will create a specific Test Plan for Release 2.4—say, launching a new “Buy Now, Pay Later” payment option.

## 7. Mnemonic: S.T.E.R.E.O. – Test Plan Components

Think: **“A Test Plan plays out the release in STEREO.”**

- **S** – Scope (Features to test & not to test in this release)
- **T** – Timeline & Schedule (Dates and milestones)
- **E** – Environment & Data (Specific setup needed for this release)
- **R** – Resources & Roles (Who tests what)
- **E** – Entry & Exit Criteria (Release-specific Go/No-Go rules)
- **O** – Outputs (Deliverables) & Risks

## 8. Example: Amazon Checkout Team – Test Plan (New BNPL Feature)

| Component | Application to This Specific Release |
|---|---|
| **S – Scope** | **In-Scope:** New BNPL option on Checkout, EMI calculation, order confirmation email, refund flow. **Out-of-Scope:** Product search, Prime Video, and existing credit card flows (covered only by automated regression). |
| **T – Timeline & Schedule** | **Test Design:** Days 1–2. **Execution:** Days 3–6. **Regression & Bug Retesting:** Days 7–8. **Sign-off:** Day 9. |
| **E – Environment & Data** | QA Staging Environment v2.4, sandbox BNPL partner API, and 10 test accounts with different credit limits. |
| **R – Resources & Roles** | **QA Engineer 1:** Functional & UI testing (Web/iOS/Android). **QA Engineer 2:** API integration & automated regression. **QA Lead:** Daily status reporting and final release sign-off. |
| **E – Entry & Exit Criteria** | **Entry:** BNPL code deployed to Staging, BVT passes 100%, sandbox API is live. **Exit:** 100% of BNPL test cases executed, zero open P0/P1 bugs, and automated checkout regression passes at 98%+. |
| **O – Outputs & Risks** | **Deliverables:** Test cases, defect log, traceability matrix (RTM), and final Test Summary Report. **Risk:** BNPL partner sandbox goes down during testing → **Mitigation:** Use mocked API responses to continue UI testing. |

## 9. How Would You Create a Test Plan for an Upcoming BNPL Feature?

**Interview question:** Suppose we have an upcoming release adding a “Buy Now, Pay Later” (BNPL) option to the Amazon checkout page. How will you create the Test Plan for it?

### My Approach

My rule for any release Test Plan is simple: **focus deep testing only on the new feature and the areas it touches—not the entire existing app.** Untouched features are safely handled by our existing automated regression suite.

1. **Define In-Scope & Out-of-Scope**
   - **In-Scope (New + Touched Areas):** The new BNPL option on Checkout, EMI calculation, partner approval flow, order confirmation, and refunds/cancellations.
   - **Out-of-Scope (Untouched Areas):** Product Search, Prime benefits, and existing Credit Card/UPI flows—these will be covered by our automated regression suite.

2. **Focus on High-Risk Scenarios**
   - Since money and a third-party partner are involved, I’ll prioritize API integration and real-world edge cases—like declined credit limits, network timeouts mid-payment, and partial order cancellations.

3. **Arrange Test Data & Environment on Day 1**
   - Third-party sandboxes often cause delays. I’ll immediately request BNPL sandbox credentials and test accounts (approved, declined, low-limit). If the sandbox goes down, we’ll use mocked API responses so testing isn't blocked.

4. **Assign Roles & Timeline**
   - I’ll divide the work clearly—for example, QA 1 handles UI/functional testing across Web and Mobile, while QA 2 handles API testing and adds BNPL to the automation suite—while keeping buffer time for bug fixes.

5. **Set Clear Exit Criteria & Get Sign-Off**
   - Before starting, I’ll align with Dev and Product on the Go/No-Go rules: 100% of BNPL tests executed, zero open P0/P1 bugs, and the automated checkout regression passes.

So by following this flow, I cover the full scope, timeline, environments, roles, exit criteria, and risks—keeping the plan focused, realistic, and aligned with our product-level Test Strategy.

## 10. Test Strategy vs. Test Plan

- **Level & Scope:** A Test Strategy is a high-level, product-wide document followed by all teams (e.g., one common strategy for all of Amazon Marketplace). A Test Plan is a detailed, release-specific document for a single feature or sprint (e.g., the Checkout team's plan for the Buy Now, Pay Later release).
- **Core Question:** A Test Strategy answers “How do we ensure quality across our product?” A Test Plan answers “Who will test what, when, and how for this specific release?”
- **Ownership:** A Test Strategy is typically created by a QA Manager or Test Architect. A Test Plan is created by a QA Lead or Senior QA for their specific team.
- **Frequency of Change:** A Test Strategy is mostly static and rarely changes from release to release. A Test Plan is a living document that changes for every new feature, sprint, or release.
- **Relationship:** The Test Strategy comes first and sets the standard rules (like following the Test Pyramid or PCI-DSS security). The Test Plan is derived from the Test Strategy and applies those rules to the current release's scope, schedule, and team members.

## 11. How Do We Do Test Planning in Agile Testing?

In Agile, we don't write a heavy 50-page Test Plan upfront. Instead, test planning is **lightweight, continuous, and collaborative**—usually a 1-page Confluence doc linked to Jira that evolves as the sprint progresses.

1. **Start Early in Refinement:** Before the sprint begins, I review user stories with Product and Dev to clarify acceptance criteria and spot blockers early—like needing a third-party sandbox or specific test data—so QA isn't stuck later.
2. **Define Lightweight Scope in Sprint Planning:** Once stories are picked, I outline a short plan covering what’s in-scope (new stories + touched areas), who tests what on Jira, and what untouched areas we’ll leave to automated regression.
3. **Decide Manual vs. Automation per Story:** For every story, I decide what needs quick exploratory testing versus what should be automated (API/UI) and added to CI/CD.
4. **Use DoD as Exit Criteria:** Instead of rewriting entry/exit rules every time, we rely on the team's Definition of Done—all acceptance criteria met, zero open P0/P1 bugs, and automated regression green.
5. **Keep It Living in Daily Standups:** If a dev build is delayed or a requirement shifts mid-sprint, I adjust the test priorities and risks on the fly instead of waiting until the end.

**Why this works in interviews:** It shows you still cover scope, roles, risks, environments, and exit criteria, but in a fast, realistic Agile way—not a rigid Waterfall way.
