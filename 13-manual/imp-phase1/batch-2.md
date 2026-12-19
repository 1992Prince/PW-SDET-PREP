**Q6 - Which Test Design Techniques do you apply in your project, and can you give real examples from your work?**

**Other questions this covers:**

* Explain Equivalence Partitioning, Boundary Value Analysis, Decision Table Testing, and State Transition Testing with project examples.
* How do you design effective test cases so you achieve strong coverage without writing hundreds of redundant tests?

**Answer:**

1. **Equivalence Partitioning (EP):**
* Instead of testing every possible input value, I divide inputs into valid and invalid groups (partitions) where the application should behave the same way, and pick one representative value from each group.
* **Telecom Example (Recharge Amount Limit — ₹10 to ₹5000):** I split inputs into four partitions—invalid below minimum (e.g., ₹5), valid range (e.g., ₹250), invalid above maximum (e.g., ₹6000), and invalid format (decimals like ₹0.50 or non-numeric input).


2. **Boundary Value Analysis (BVA):**
* Most coding mistakes happen at the exact edges (`<` instead of `<=`), so I always test `min - 1`, `min`, `min + 1`, `max - 1`, `max`, and `max + 1`.
* **Real Example (Bug 1 — Recharge Limit):** For the ₹10–₹5000 recharge requirement, testing exact boundaries (`₹9, ₹10, ₹11` and `₹4999, ₹5000, ₹5001`) caught that **exactly ₹5000** was wrongly rejected with "Invalid amount", while negative testing caught **₹0 and ₹0.50** being accepted with zero validity.


3. **Decision Table Testing:**
* I use Decision Tables whenever multiple business conditions combine to produce different outcomes, so no rule combination gets missed.
* **Telecom Example:** Validating eligibility for a postpaid add-on data pack with a 10% loyalty discount—combining conditions like *Active Postpaid Customer (Y/N)*, *Eligible Base Plan (Y/N)*, and *Loyalty Tier Active (Y/N)* to verify whether the invoice applies the 10% discount or charges full price.


4. **State Transition Testing:**
* I use State Transition Testing when a business entity moves through defined lifecycle states, verifying both valid state progressions and that invalid jumps are blocked.
* **Telecom Example:** Validating our order lifecycle—**Order Created → Site Survey Scheduled → Survey Passed / Failed → Provisioned → Billing Activated** (or Cancelled)—ensuring an order cannot jump to Billing Activation if Site Survey failed, or verifying plan auto-renewal transitions from Active → Expired → Renewed / Suspended.


5. **Error Guessing (Experience-Based):**
* Alongside formal techniques, I apply domain experience to test realistic failure points—like payment gateway timeouts followed by retries, expired promo codes, or unsupported PIN codes.



---

**Q7 - Explain the Defect Lifecycle, Severity vs. Priority with real project examples, and how you handle a situation where a developer says "the feature is working on my machine."**

**Other questions this covers:**

* Explain the complete Defect Lifecycle and who owns or moves each state.
* When do you reopen a defect versus log a new defect?
* What is the difference between Severity and Priority? Give real examples of all four combinations.
* How do you handle the situation when a developer says "it is working on my machine" or rejects a valid bug?

**Answer:**

1. **Defect Lifecycle and State Ownership:**
* **New:** Logged by QA with clear reproduction steps, expected vs. actual results, build version, test data, screenshots, and logs.
* **Assigned:** The QA Lead, Dev Lead, or Triage Lead assigns the defect to the owning application team and developer.
* **Open / In Progress:** The developer investigates, reproduces the issue, and starts working on the fix.
* **Fixed:** The developer resolves the issue and deploys the updated build to the QA environment.
* **Retest:** QA re-executes the exact failed scenario in the QA environment to verify the fix.
* **Verified / Closed:** Only QA closes the defect once retesting passes cleanly.
* **Other Key States:**
* **Reopened vs. New Defect:** I **reopen** the same defect if the exact reported issue still fails after the fix. If the original issue is fixed but a *different* bug appears elsewhere, I log a **new defect** and link it to the original ticket.
* **Rejected / Not a Defect:** Marked by Dev if it is a duplicate or believed to work as designed—I never accept a rejection blindly without validating against requirements and the BA/PO.
* **Deferred:** Decided jointly by the Product Owner and business stakeholders (not unilaterally by Dev or QA) when a lower-priority bug is postponed to a future release.




2. **Severity vs. Priority (With Telecom Examples):**
* **Severity (Defined by QA):** Measures the technical or business impact of the defect on the system.
* **Priority (Defined by PO / Business / Triage):** Measures how urgently the defect needs to be fixed for the release.
* **High Severity, High Priority:** Customers being charged twice during auto-renewal (Bug 3), or being unable to place an order or complete payment.
* **High Severity, Low Priority:** An application crash in a rarely used internal audit report that runs only once a year and has a simple workaround.
* **Low Severity, High Priority:** A spelling mistake in the brand name or wrong offer price text on the main festival promotion banner right before launch.
* **Low Severity, Low Priority:** Minor alignment or spacing mismatch on a secondary column of an internal summary page.


3. **How I Handle When a Developer Says "It Is Working on My Machine":**
* I never argue over Jira comments—I treat it as a gap in environment configuration, build version, test data, or integration payload.
* **Step 1 — Verify on My Side First:** Confirm I am testing on the latest deployed QA build, clear browser cache/storage, and ensure the bug is cleanly reproducible.
* **Step 2 — Gather Complete Evidence:** Capture the exact Order ID, test data used, browser/Playwright trace, API request/response payloads, and backend Kibana error logs.
* **Step 3 — Quick Screen Share to Compare Environments:** Jump on a 10-minute call with the developer to compare their local setup against QA—checking build versions, environment configs, and real integrated payloads versus local mocks.
* **Real Example (Bug 2 — Loyalty Discount Missing from Invoice):** Individual component tests passed on every developer’s machine, and both Billing and CRM rejected the bug saying their service worked as designed. By collecting the Order ID and tracing API payloads across Plan Catalog, CRM, and Billing, I proved Catalog had renamed `discountPercent` to `loyaltyDiscountPct` without updating the spec—so CRM never passed the discount to Billing. That evidence resolved ownership immediately in a joint triage call.



---

**Q8 - What is the difference between a Test Strategy and a Test Plan, what should each contain, and how would you create both for a brand-new project?**

**Other questions this covers:**

* Does your current project have a Test Strategy? What should it contain, and how does it relate to a Test Plan?
* If you join a brand-new project as a QA or Automation Lead, what will be your approach to creating the Test Strategy and Test Plan?

**Answer:**

1. **Difference Between Test Strategy and Test Plan:**
* **Test Strategy** is a high-level, program-level document that stays mostly stable across releases. It defines the overall testing philosophy—**what** we test and **why**—and is usually owned by a Test Architect, QA Manager, or Senior Lead.
* **Test Plan** is a release- or sprint-specific execution document updated every release. It defines the exact delivery roadmap—**who** tests, **when**, and **how**—and is owned by the QA Lead.


2. **What Goes Into Each Document:**
* **Test Strategy Contains:** Testing levels and Test Pyramid (Unit, API/Integration, UI E2E, Non-Functional), automation tool stack (e.g., Playwright with TypeScript), environment and test-data approach, CI/CD quality gates, defect severity/SLA rules (like 24-hour P1 TAT), and standard entry/exit criteria.
* **Test Plan Contains:** Exact in-scope and out-of-scope features for that release, P1/P2/P3 priorities, OpenText ALM Octane test cycles, team capacity and task allocation, build-drop and code-freeze dates, dependencies, and release-specific risks.




3. **My Approach for a Brand-New Project (4 Steps):**
* **Step 1 — Understand Business, Architecture, and Risks:** Connect with the PO, Architect, and Dev Lead first to understand core customer journeys, system architecture (microservices, APIs, third-party dependencies), compliance needs, and release cadence.
* **Step 2 — Draft the Test Strategy:** Define the Test Pyramid so business logic is tested heavily at Unit/API layers and UI stays lean for critical flows; run a short POC on a client-approved open-source tool matching team skills; define CI/CD integration, environment/test-data setup, Jira-to-Octane traceability, and defect/sign-off governance.
* **Step 3 — Build the Release 1 Test Plan:** Break down Release 1 in-scope and out-of-scope items, prioritize P1/P2/P3 flows using Risk-Based Testing, calculate realistic capacity (`Working Days × 6 hrs − Leave Hours`), assign owners, and map build drops, code freeze, and known risks.
* **Step 4 — Review, Sign-Off, and Refine:** Walk Dev, PO, and leadership through both documents for formal sign-off, and refine the plan after the first one or two releases based on actual velocity and defect trends.





---

**Q9 - What are your Entry Criteria, Exit Criteria, Requirement Traceability Matrix (RTM), and the key components of a Sprint or Release Sign-Off email?**

**Other questions this covers:**

* What are the components of a Sign-Off email that a QA Lead sends before sprint or release end?
* How do you ensure complete requirement coverage using RTM?
* What criteria must be met before QA starts testing and before QA signs off a release?

**Answer:**

1. **Entry Criteria (Before E2E Testing Begins):**
* Release requirements and acceptance criteria are reviewed, clear, and signed off in Jira.
* Individual application teams have completed unit/component testing and deployed stable builds into the QA environment.
* Test environments, user accesses, third-party integrations, and required test data (such as valid/invalid PIN codes or test accounts) are ready.
* E2E test scenarios are reviewed with stakeholders, uploaded into OpenText ALM Octane, and the initial build **smoke test has passed**.




2. **Exit Criteria (Before Release Closure):**
* All critical business workflows have been tested end-to-end.
* Planned P1 and P2 scenarios are executed, and required coverage and pass-rate expectations are met.
* All Critical and High defects are fixed, retested, and closed (or have a formally approved business disposition).
* Major release flows have been demonstrated to stakeholders, and any open lower-priority defects or deferred risks are documented and reviewed.




3. **Requirement Traceability Matrix (RTM):**
* RTM is a direct mapping linking every **Jira Epic and User Story → Test Scenarios in OpenText ALM Octane → Execution Status → Linked Defect IDs**.
* It gives us instant proof that every business requirement has test coverage, ensures no story is missed before release, and makes impact analysis fast whenever a requirement changes.




4. **Key Components of My Sprint / Release Sign-Off Email:**
* **Header and Clear QA Recommendation:** Release/sprint name, build version and environment tested, overall health (**Green / Amber / Red**), and an evidence-based **Go / Conditional Go / No-Go recommendation** (clearly stating that final business sign-off lies with release governance).
* **Scope Summary:** Clear list of in-scope Epics/features tested and anything explicitly out-of-scope or deferred.
* **Test Execution and Automation Summary:** Octane execution numbers broken down by P1/P2/P3 (Planned, Executed, Passed, Failed, Blocked, Pass %) plus automated smoke, BVT, and E2E regression results.
* **Defect Summary and Disposition:** Confirmation that all Critical/High defects are closed and verified, plus a clean table of any open Medium/Low defects with Defect ID, business impact, workaround, and target release.
* **Demo Confirmation and Known Risks:** Confirmation that major feature walkthroughs/demos were completed, any deferred testing or residual risks being accepted, and direct links to the Octane cycle and CI execution reports.





---

**Q10 - How do Agile ceremonies and the Jira hierarchy (Epic → Feature → User Story) work in your project, and how do you practice Shift-Left and Three Amigos?**

**Other questions this covers:**

* What is the hierarchy of Epic, Feature, and User Story in Jira?
* Explain how Agile works in your multi-team project.
* Does your testing team practice Shift-Left? How do you apply it in your sprints?

**Answer:**

1. **Jira Hierarchy in Our Program:**
* **Epic:** A large business capability spanning multiple sprints or teams (for example, *End-to-End Customer Onboarding & Order Flow*).
* **Feature:** A shippable functional piece within an Epic, owned by an individual application team (for example, *PIN-Code Eligibility Validation* or *Loyalty Discount Calculation*).
* **User Story:** A single sprint-level requirement with clear acceptance criteria that developers implement and QA validates.
* **Sub-tasks & Traceability:** Stories break into Dev and QA sub-tasks, while our E2E test scenarios and defects in OpenText ALM Octane link back to these Epics and Stories.




2. **Agile Ceremonies in Our Multi-Team Monthly Release Setup:**
* Individual application teams follow Agile sprints inside our monthly release calendar.
* Our E2E team participates actively in **Feature Refinement** (clarifying requirements and cross-app impact), **Release/Sprint Planning** (prioritizing P1/P2/P3 scope against team capacity), **Daily Stand-ups / Status Calls** (tracking execution and escalating blockers early), **Release Demos** (walking stakeholders through major flows), and **Retrospectives** (fixing recurring bottlenecks for the next release).




3. **How We Practice Shift-Left and Three Amigos:**
* **Core Mindset:** For us, Shift-Left does not mean testing faster at the end—it means preventing defects early by embedding quality into requirement refinement, development, and CI pipelines.
* **Three Amigos With the Full QA Team:** Individual QA engineers—not just leads—join refinement calls alongside Developers and Product Owners to clarify acceptance criteria, negative flows, boundary conditions, and data dependencies before development finishes.
* **Real Project Examples:**
* On our telecom **PIN-code availability feature**, we clarified supported vs. unsupported PIN codes and negative edge cases during refinement so test data and coverage were ready before the build reached QA.
* After our **₹10–₹5000 recharge limit bug (Bug 1)**—where ambiguous wording caused ₹5000 to fail and ₹0/₹0.50 to pass—we made explicit boundary and invalid-input rules a standard checklist item in every refinement session.


* **Test Pyramid and Early Automation Prep:** We encourage Dev teams to strengthen unit and API tests at lower levels, start identifying and drafting automation scenarios during refinement, explore mocking for external dependencies where feasible, and integrate automated checks early in CI pipelines.

