**Q11 - How do you test when requirements are unclear or ambiguous?**

**Other questions this covers:**

* Tell me about a time you had to deal with ambiguous or incomplete requirements.
* How do you ensure test coverage when acceptance criteria are missing or vague?
* How do you test a feature when there is very little formal documentation?

**Answer:**

1. **Prevent It First Through Shift-Left:**
* When a team follows Shift-Left and QA joins feature refinement and requirement discussions early, most ambiguity gets caught before development starts.
* However, in real projects, urgent features or changes still get introduced mid-sprint with minimal documentation, vague acceptance criteria, and tight timelines.


2. **Connect With Senior SMEs First:**
* When time is limited and docs are thin, my first step is connecting with senior SMEs in the application teams who deeply understand the existing application behavior and end-to-end business flows.


3. **Check Confluence, AI Search, and Alternate Sources of Truth:**
* In large organizations, cross-application flows are usually documented across Confluence pages—I review those and use internal AI search to quickly pull relevant flow details.
* Alongside Confluence, I cross-check alternate sources of truth: existing live catalog/application behavior, API contracts or Swagger specs, UI designs, and past production defect history.


4. **Run Exploratory Testing and Align via Three Amigos (Never Assume Silently):**
* I perform structured exploratory testing on the feature to observe how the system actually behaves and uncover hidden edge cases.
* In parallel, I pull a quick **Three Amigos** sync with the Developer, BA, and PO to extract clear answers on happy paths, negative cases, and boundary rules instead of testing on silent assumptions.


5. **Document Agreed Rules and Be Transparent in Sign-Off:**
* Whatever behavior we agree on, I make sure the BA or PO updates the Jira acceptance criteria directly so Dev and QA validate against the same written rule.
* In my final QA sign-off report, I also clearly document what was covered versus any risk or limitation caused by limited time, fewer acceptance criteria, or incomplete documentation.


6. **Real Project Example (Bug 1 — Recharge Amount Limit):**
* We had an ambiguous requirement stating: *"Prepaid customer can recharge with an amount between ₹10 and ₹5000."* It did not clarify whether ₹10 and ₹5000 were inclusive or how zero and decimals should be handled.
* During boundary and negative testing, I found that **exactly ₹5000** was rejected with *"Invalid amount,"* while **₹0 and ₹0.50** were accepted with zero validity. When the developer closed it as *"Not a defect,"* I used the live catalog (which already had a ₹5000 pack) as evidence, logged separate bugs for ₹0 and decimal inputs, and brought in the BA and PO—who confirmed ₹10 and ₹5000 were inclusive and only whole numbers were allowed.



---

**Q12 - How do you apply Risk-Based and Priority-Based Testing, decide what to automate versus what NOT to automate, and balance manual and automated testing?**

**Other questions this covers:**

* Describe your approach to prioritizing test cases.
* How do you apply Risk-Based Testing in your projects?
* How do you decide automation scenarios for the current sprint?
* How do you decide what NOT to automate? Is it possible to automate 100% of testing?
* What is your approach to balancing manual and automated testing?

**Answer:**

1. **Why Prioritization Is Essential in Our Project:**
* Our telecom program spans multiple interconnected applications, so it is not possible to test every single flow in a ~3-week E2E window—especially when builds arrive late and shorten our execution time.


2. **Categorizing In-Progression and Regression Scenarios (P1 / P2 / P3):**
* **P1 (Critical / Must-Test):** Core happy paths of new in-progression features, critical end-to-end revenue flows (such as customer onboarding, Broadband/VoIP order placement, site survey completion, and billing/payment activation), and core negative checks that can block business.
* **P2 (High / Important):** Important negative and boundary scenarios for new features, secondary E2E flows, and integrated regression flows (such as loyalty discounts on invoices, plan upgrades, or PIN-code boundary checks).
* **P3 (Low / Nice-to-Have):** Rare edge cases, minor UI/alignment checks, and low-usage screens or internal reports.
* **Regression Selection:** All existing critical business flows, high-risk flows, and modules with a history of frequent defects in past releases are always included in our regression suite.


3. **Switching to Risk-Based Testing Under Tight Deadlines:**
* When late builds, unstable builds, or environment downtime leave us with very little time before release, we shift strictly to **Risk-Based Testing**.
* We prioritize all **P1 scenarios**, critical business flows, core new-feature scenarios, and high-risk regression flows around the changed modules—and rely heavily on our **focused regression automation** to validate unchanged critical journeys fast while clearly documenting any deferred P3 scope.


4. **Finalizing Sprint Automation Scenarios (P1 / P2 / P3 Backlog):**
* Working with the Architect and Portfolio Leads, we classified our regression backlog into P1 (critical happy paths), P2 (key regression and defect-prone flows), and P3 (lower-priority flows).
* In every release, the Architect reviews new features to decide whether they should join the regression suite. We then check existing coverage: if a similar script exists, we update it; if it is brand new, we add it to the backlog and pick **P1 and P2 scenarios first**, followed by P3 based on team capacity.


5. **Deciding What NOT to Automate (Why 100% Automation Is Not Practical):**
* Trying to automate everything creates heavy maintenance debt. Before automating any scenario, I weigh execution frequency and business value against build and maintenance cost.
* I intentionally keep these manual: one-time or rarely executed flows, unstable UI screens changing every week, exploratory testing that needs human judgment, and high-maintenance legacy desktop/mainframe or complex visual checks. For example, in our E2E suite, we automated **130 out of 136 scenarios** and deliberately kept **6 manual**.


6. **Balancing Manual and Automated Testing:**
* **Automation** handles repetitive smoke, BVT, and E2E regression runs in CI so the team does not spend days repeating the same checks every monthly release.
* **Manual testing** focuses on newly developed in-sprint features, exploratory edge cases, usability, and negative boundary checks (like testing ₹0/₹0.50 inputs or promo edge cases) before those flows stabilize and move into the automated regression suite.



---

**Q13 - How do you estimate effort for automation, calculate sprint capacity, allocate work across your team, and track deliverables?**

**Other questions this covers:**

* How do you or your team share estimates for automation?
* How do you calculate team capacity and allocate work for a sprint?
* How do you track your team's deliverables, daily progress, and blockers?

**Answer:**

1. **Activity-Based Effort Estimation:**
* Our estimates depend on scenario complexity, number of applications touched, and whether we are building a new flow or updating an existing script:
* **Completely new multi-app E2E flow** (10+ pages, no existing automation) — **~7 hours total:** 3 hours to understand the flow and identify locators across applications, 2 hours to build reusable methods/utilities and framework updates, and 2 hours for local execution, debugging, and stabilization in CI.
* **Updating an existing automated flow** (updating locators, reusable methods, or adding steps) — **~4 hours total.**
* **API automation:** Estimated based on request/response complexity, authentication and test-data dependencies, number of business rules, positive/negative/boundary scenarios, and CI debugging.


* **Peer Review and AI Assistance:** Every estimate includes peer code review. We use **GitHub Copilot** to speed up repetitive boilerplate coding, but the team validates all generated code against framework standards, and we never blindly slash estimates because debugging and stabilization time still matter.


2. **Calculating Team Capacity and Allocating Work:**
* Everyone updates planned leaves on our shared team calendar. We count **6 productive hours per person per day** (keeping 2 hours for daily calls, meetings, and follow-ups): `Available Hours = (Working Days × 6) − Leave Hours`.
* We compare estimated P1/P2/P3 effort against the available hours of our **6-member team** and assign tasks based on each engineer's application portfolio, technical strength, and availability.
* Work allocation always budgets for **ongoing team responsibilities**—not just new scripting—including regression execution, smoke/sanity testing, script and framework maintenance, test-data generation support for application teams, and reporting.


3. **Two-Level Deliverable Tracking:**
* **Release-Wise Shared Excel Tracker:** For every release, each engineer updates their assigned scenarios, estimated hours, planned ETA, percentage complete, daily progress comments, linked defect IDs, and active blockers (environment downtime, access, or test-data issues). We review planned vs. actual progress in daily status calls and redistribute work early if any task slips.
* **Master Automation Backlog:** Tracks the complete P1/P2/P3 regression suite portfolio-wise (automated, pending, and scripts needing maintenance) so we have accurate planned-vs-completed visibility at release closure.





---

**Q14 - Which automation KPIs and quality metrics do you track (and why), how do you evaluate ROI, and how do you report progress to non-technical stakeholders?**

**Other questions this covers:**

* What metrics do you track to measure QA success?
* What KPIs do you track from an automation perspective?
* How do you evaluate Automation ROI?
* What strategies do you use to keep stakeholders informed about QA progress?
* How do you report to non-technical stakeholders?

**Answer:**

1. **Automation KPIs Tracked Every Release:**
* **Planned vs. Completed Automation:** Scenarios committed for the release versus actually completed.
* **Automation Coverage:** Automated versus pending scenarios broken down by P1, P2, and P3 (currently 130 of 136 E2E scenarios).
* **First-Pass Percentage:** Percentage of automated scripts passing on their first run without retries—this gives an honest view of suite stability and exposes flakiness.
* **Defects Identified by Automation:** Bugs caught through automated runs categorized by P1, P2, and P3 severity.
* **Manual Effort Saved:** Total manual regression hours saved per release through CI execution.


2. **Overall Quality Metrics (Measuring Product Quality, Not Just Activity):**
* Alongside execution numbers, I track **Defect Leakage** (defects escaping to production vs. caught in QA), **Defect Reopen Rate** (signals incomplete fixes or weak unit testing), **Defect Trends by Module and Severity**, and **P1/P2 Resolution Time & Aging**.
* I use metrics strictly to improve testing quality and guide release decisions—never to judge or rank individual testers.


3. **Evaluating Automation ROI:**
* Our primary goal is eliminating repetitive manual regression in every monthly release while giving faster feedback and catching defects earlier.
* **Project Example:** Running our full 130-scenario E2E regression suite manually takes roughly **20–24 person-hours** (about 3 person-days) each release. When scheduled unattended in CI, the team spends only **1–2 hours** reviewing and consolidating execution results—saving roughly **90% of manual execution effort** every release, alongside faster feedback and higher release confidence.


4. **Reporting to Non-Technical Stakeholders (Four Reporting Touchpoints):**
* I avoid sharing technical jargon like locator errors or framework exceptions. Instead, I translate execution into business visibility: coverage, delivery progress, critical defects, downtime impact, blockers, and overall **Green / Amber / Red** status.
* **Release Kick-Off Report:** Planned automation scope, business flows, and P1/P2/P3 deliverables.
* **Daily Status Report:** Portfolio-wise progress (completed, pending, blocked), defects found with IDs and severity, daily activities/support, active blockers (access, env/DB downtime, CI issues), and RAG status.
* **Weekly Status Report (Friday EOD):** Weekly summary of completed work, pending tasks, defects found, and total downtime hours.
* **Monthly / Release Summary:** Planned vs. actual deliverables, overall coverage, manual effort saved, downtime impact, and improvement actions carried into the retrospective.





---

**Q15 - How do you make a Go/No-Go release recommendation and handle risks identified before the release date?**

**Other questions this covers:**

* What is your Go/No-Go release decision process?
* How do you handle risks identified before the release date?
* How do you handle a release deadline when a known testing gap or risk still exists?

**Answer:**

1. **Role Boundary and Evidence-Based Approach:**
* My Go/No-Go recommendation is based on **testing evidence, business impact, and release risk**—never just a raw pass percentage.
* As QA Lead, my responsibility is to give an honest, clear quality assessment; the final business Go/No-Go decision belongs to authorized stakeholders or release governance.


2. **Steps I Follow Before Giving a Recommendation:**
* **Review Execution Results:** Verify planned vs. actual execution across P1/P2/P3 scenarios and confirm all critical end-to-end business workflows are validated.
* **Analyze Open Defects:** Evaluate every open defect by severity, customer impact, and whether a workaround exists (for example, customers unable to complete payment or getting double-charged is a critical blocker, while a minor report alignment issue can be deferred with business agreement).
* **Check Release Exit Criteria:** Confirm critical flows are tested, planned P1/P2 scenarios are executed, coverage/pass-rate targets are met, high/critical defects are closed and verified, and major release flows are demoed.
* **Give Clear Recommendation:** If critical flows pass and high/critical defects are closed, I recommend **Go** with documented lower-priority risks; if critical flows are blocked or high-impact defects remain open, I recommend **No-Go / postpone** until resolved.


3. **Handling Risks Early (Never Wait Until Release Day):**
* We never wait until the final day to flag incomplete testing. The moment we spot early warning signs—builds delayed by several days, unstable builds failing smoke tests, critical defects blocking P1/P2 scenarios, or upstream deployment delays—we highlight them immediately in daily reports and release calls, changing status from **Green to Amber or Red** so leadership has time to act.


4. **Real Project Example (Bug 3 — Documented Risk Under a Fixed Deadline):**
* Ahead of a fixed festival-offer release for plan auto-renewal, we validated normal, low-balance, and insufficient-balance renewals, but the payment sandbox could not simulate a gateway timeout followed by a retry.
* I explicitly documented and flagged this untested retry scenario as an open risk during Go/No-Go. Business chose to proceed to hit the festival deadline with the risk accepted and recorded. After double charges hit production and we fixed it via hotfix, we strengthened our Go/No-Go checklist so any accepted release risk now requires a concrete safety mitigation—such as a kill-switch feature flag and duplicate-transaction alert.


