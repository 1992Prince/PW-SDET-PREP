# SDLC, STLC and Testing Process

## 1. What are SDLC and STLC?

### SDLC – Software Development Life Cycle

The end-to-end process of building and maintaining software.

**Phases:** Requirement Gathering → Design → Development → Testing → Deployment → Maintenance.

### STLC – Software Testing Life Cycle

The structured testing process QA follows inside the SDLC to ensure quality before release.

### The 6 STLC Phases

1. **Requirement Analysis:** Review requirements/stories, clarify gaps with Product and Dev, and identify testable scenarios and testing types.  
   **Output:** RTM, feasibility/clarifications.
2. **Test Planning:** Define release scope, effort estimates, roles, tools, timelines, and Entry/Exit criteria.  
   **Output:** Test Plan.
3. **Test Case Design & Development:** Write functional, negative, and edge-case tests, prepare test data, and build automation scripts.  
   **Output:** Test Cases, Automation Scripts.
4. **Test Environment Setup:** Set up QA/Staging environments, test accounts, and third-party sandboxes, then run a quick Smoke/BVT check.  
   **Output:** Ready Environment + Smoke Pass.
5. **Test Execution & Defect Tracking:** Run manual/automated tests, log bugs in Jira, retest fixes, and run regression.  
   **Output:** Execution Report, Defect Log.
6. **Test Closure:** Verify exit criteria are met, hold a closure/retro review, document lessons learned, and give final release sign-off.  
   **Output:** Test Summary Report, Go/No-Go Sign-Off.

## 2. Testing Levels

Testing levels define **at which stage of the application** we perform testing.

1. **Unit Testing:** Developers test individual functions or components.  
   Example: Validating the discount calculation function.
2. **Integration Testing:** Validates communication between different modules/components.  
   Example: Order service communicating with payment and inventory services.
3. **System Testing:** Validates the complete application end-to-end against requirements.  
   Example: Login → Search Product → Add to Cart → Payment → Order Confirmation.
4. **UAT (User Acceptance Testing):** Business users validate whether the application meets actual business expectations.  
   Example: Business verifies that customers can successfully place orders and receive correct invoices.

## 3. Testing Types

Testing types define **what aspect of the application** we want to validate.

- **Functional Testing:** Validates business functionality, such as login, search, cart, checkout and payment. It can validate UI, APIs, databases, and business user flows.
- **Regression Testing:** Ensures existing functionality is not broken by new changes.
- **Performance Testing:** Validates application speed, stability and scalability under load.
- **Security Testing:** Identifies vulnerabilities, unauthorized access and data exposure.
- **Compatibility Testing:** Checks application behaviour across browsers, devices and operating systems.
- **UI/UX Testing:** Validates layout, usability, responsiveness and user experience.
- **Non-Functional Testing:** Includes performance (load/stress), security, UI/UX, compatibility, and localization.

## 4. Smoke vs. Sanity vs. Regression Testing

### Smoke Testing – Broad & Shallow

Checks if a new build is stable enough for detailed testing (Build Verification).

**Telecom example:** Checking that Login, Recharge page, Plan list, and Payment gateway open without crashing.

### Sanity Testing – Narrow & Deep

Run after a minor bug fix or code change to verify that specific area and its immediate surrounding logic.
Executes E2E tests related to that area only[narroow and deep].

**Telecom example:** After fixing an “auto-renew recharge” bug, testing the full auto-renew flow and wallet balance, while skipping unrelated areas like Profile.

### Regression Testing – Broad & Deep

Ensures new code changes or fixes haven't broken existing, unchanged functionality.

### How we use them in our Sprint

- Every time a new build is deployed to QA, we run **Smoke testing** first.
- Once Smoke passes, **Regression** kicks off the same day on critical flows.
- When Devs deliver a bug-fix build, we run **Sanity** on the impacted flow.
- **Optimization (Test Impact Analysis):** Instead of running thousands of slow UI tests on every commit, we run automated Smoke on every PR, targeted Sanity/Regression on staging merges, and full Regression nightly.

## 5. Retesting vs. Regression Testing

- **Retesting:** Very narrow—its only purpose is to re-run the exact failed test case to confirm a specific reported bug is now fixed.
- **Regression Testing:** Much broader—validates that the bug fix or new feature hasn't broken any other existing functionality.

**Telecom example:**
- **Retesting:** Re-checking that the ₹199 recharge failure bug is fixed.
- **Regression:** Running the major critical flows across the app (especially historically bug-prone modules) to ensure nothing else broke.

## 6. Entry Criteria vs. Exit Criteria

**Purpose:** Entry Criteria (Definition of Ready for testing) ensure prerequisites are met so QA doesn't waste effort. Exit Criteria (Definition of Done for testing) confirm testing is complete and the build is safe to release.

### Entry Criteria – Before testing starts

- User stories groomed with clear, testable Acceptance Criteria.
- All doubts and dependencies clarified with Dev/BA during grooming.
- Test data ready from Dev/Ops (SIMs, mobile numbers, test accounts).
- Build deployed to a stable QA environment and Smoke test passed.

### Exit Criteria – Before story/sprint closes

- All planned functional and regression test cases executed.
- Acceptance Criteria validated and automation scripts added (“automate as you go”).
- Zero open Critical/High defects (or formally deferred with team agreement).
- Code reviewed/merged, test evidence attached (screenshots/videos), demo-ready for Sprint Review, and daily status/metrics shared with stakeholders.
- Sigg off email sent to stakeholders

## 7. RTM & Test Coverage

- **RTM (Requirement Traceability Matrix):** Maps every requirement or user story to at least one test case so nothing goes untested.
- **Test Coverage:** Measures what percentage of requirements (or code) is actually covered by our tests.

### How we do it in Sprint (JIRA)

We don't maintain a separate manual Excel sheet. Inside **JIRA** (using test management tools like Zephyr/TestRail), we directly link every test case—and any defects found—to its corresponding User Story. Before sprint closure, we check the JIRA traceability report to ensure we hit approximately **100% requirement coverage** for all in-sprint stories.
