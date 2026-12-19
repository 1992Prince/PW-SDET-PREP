All three were only touched briefly inside **Q10** and **Q12**—they weren't expanded as full standalone answers yet. Here are all three written in the exact same speakable format so you can add them straight into his notes:

---

**Q - What do you understand by Test Strategy and Test Plan, and what is the difference between them?**
**Other ways this can be asked:**

* Does your current project have a Test Strategy? What should it contain?
* How does a Test Strategy relate to a Test Plan?

**Answer:**

1. **Simple Definition:**
* **Test Strategy** is a high-level, program- or organization-wide document that defines the overall testing approach (**what** we test and **why**). It stays mostly stable across releases.
* **Test Plan** is a release- or sprint-specific execution document that defines the exact delivery roadmap (**who, when, and how**) for an upcoming release. It is updated every sprint or monthly release.


2. **Key Differences:**
* **Scope:** Test Strategy covers the entire project or product; Test Plan covers one specific release, Epic, or sprint.
* **Owner:** Test Strategy is usually defined by the Test Architect, QA Manager, or Senior Lead; Test Plan is created and maintained by the QA Lead for each release.
* **Change Frequency:** Test Strategy changes rarely (only when architecture, tools, or governance change); Test Plan changes every release as scope, timelines, and risks shift.
* **What Goes Into Test Strategy:** Testing levels and Test Pyramid (Unit, API, UI E2E), automation tool stack (e.g., Playwright with TypeScript), environment and test-data approach, CI/CD quality gates, defect triage/SLA rules, and overall entry/exit criteria.
* **What Goes Into Test Plan:** Exact in-scope and out-of-scope features for the release, P1/P2/P3 test priorities, team capacity and schedule, test cycles created in OpenText ALM Octane, assigned owners, dependencies, and release-specific risks.




3. **Closing statement:** In short, the Test Strategy sets the permanent engineering playbook for the program, and each release Test Plan executes against that playbook.

---

**Q - For a brand-new project, what will be your approach to creating the Test Strategy and Test Plan?**
**Other ways this can be asked:**

* If you join a new project from scratch as QA/Automation Lead, how do you start planning testing?
* How would you approach testing a brand-new software product?

**Answer:**

1. **Step 1 — Understand Business, Architecture & Risks First:**
* Before writing any document, I connect with the Product Owner, Architect, and Dev Lead to understand core business journeys, application architecture (microservices, third-party integrations, UI/API layers), compliance/performance needs, and release cadence.


2. **Step 2 — Draft the Test Strategy (The Long-Term Playbook):**
* **Testing Pyramid & Types:** Define what gets covered at Unit, API/Integration, UI E2E, and Non-Functional levels (performance/security) so we don't overload slow UI tests.
* **Tool Stack & POC:** Run a short timeboxed POC aligned to app needs and Dev/QA skills (e.g., Playwright + TypeScript) and define framework standards and CI/CD integration (fast PR smoke vs. nightly regression).
* **Environment, Test Data & Governance:** Define lower-environment needs, synthetic/API test-data strategy, Jira-to-Octane traceability, defect severity/SLA rules (like 24-hr P1 TAT), and standard release entry/exit criteria.


3. **Step 3 — Build the First Release Test Plan (The Execution Roadmap):**
* Break down Release 1 scope vs. out-of-scope features and classify scenarios into **P1/P2/P3** using Risk-Based Testing (Likelihood × Business Impact).
* Calculate realistic team capacity (`Working days × 6 hrs − leaves`), estimate effort, assign owners, and map build-drop dates, code freeze, and sign-off milestones.
* Document known dependencies and early risks (e.g., third-party delays or unstable environments) with mitigation owners.


4. **Step 4 — Review, Sign-Off & Iterate:**
* Conduct a walkthrough of both documents with Dev, PO, and leadership to get formal alignment—and refine the plan after the first 1–2 releases based on actual defect trends and team velocity.



---

**Q - How do you test when requirements are unclear or ambiguous?**
**Other ways this can be asked:**

* Tell me about a time you had to deal with ambiguous requirements.
* How do you ensure test coverage when acceptance criteria are missing or incomplete?

**Answer:**

1. **Clarify Early via Three Amigos (Never Guess Silently):**
* The moment I spot vague acceptance criteria, I pull a quick **Three Amigos** sync with the Product Owner, BA, and Lead Developer before coding finishes.
* I ask concrete questions covering happy paths, negative flows, boundary values, empty states, and cross-application impact—for example, in our telecom feature restricting products to specific PIN codes, we clarified valid vs. unsupported PIN codes and negative behavior upfront.




2. **Use Alternate Sources of Truth:**
* When formal docs are thin, I cross-check UI wireframes/Figma, API contracts/Swagger specs, existing legacy application behavior, and past production defects to uncover expected behavior.


3. **Document Assumptions & Get Written Sign-Off:**
* Whatever we agree on during discussions, I document explicitly in the Jira user story or test plan and ask the PO/BA to update the acceptance criteria—so QA and Dev are testing against the exact same expectation.


4. **How I Execute Testing If Requirements Are Still Evolving:**
* Apply **risk-based exploratory testing** around the core customer journey and business impact rather than waiting passively for perfect documentation.
* Log genuine ambiguities clearly as clarification items or defects tied to customer risk so stakeholders make the call—not personal assumptions.
* **Automation rule:** Avoid writing heavy, brittle UI automation on unstable/changing flows; focus early automation on stable core APIs and happy paths, and expand UI regression once requirements lock down.



---

*(Notice your message ended with a trailing **"Q - "** — if you had a 4th question in mind that got cut off, paste it here and I'll write it in the same format.)*