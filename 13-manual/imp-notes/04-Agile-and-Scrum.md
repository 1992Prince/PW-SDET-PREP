# Agile and Scrum

## 1. What is Agile, the Agile Manifesto, and Why Is It Preferred Over Waterfall?

### Agile

An iterative software development methodology where working software is delivered in small, regular increments (Sprints) rather than waiting months for one big release. We implement it using **Scrum**, which defines our sprints, roles, and ceremonies.

### The 4 Agile Manifesto Values

1. **Individuals and interactions** over processes and tools.
2. **Working software** over comprehensive documentation.
3. **Customer collaboration** over contract negotiation.
4. **Responding to change** over following a fixed plan.

### Why Agile over Waterfall?

In Waterfall, testing happens at the very end, bugs are found late, and changes are expensive. Agile welcomes changing requirements, gives continuous customer feedback, and catches bugs early through frequent testing—delivering business value much faster.

## 2. Explain Scrum

> Scrum is the most commonly used framework for implementing Agile. It divides work into fixed-length sprints, where the team collaboratively develops, tests, and delivers working software. Scrum also defines roles, ceremonies, and artifacts to manage the entire development lifecycle.

## 3. Agile Ceremonies in Our Sprint (and QA's Role)

### 1. Backlog Grooming (Refinement)

Happens before sprint planning; the PO explains upcoming stories.

**QA Role:** Validate acceptance criteria, flag missing requirements, and identify edge cases and test data needs early.
             make sure stores are testable, and understand the 3rd party dependencies or upstream and downstream dependecies and flows and test data understanding.

**Example:** For a “Reset Password” story, QA asks:
- What if the email doesn't exist?
- What if the link expires or is reused?
- What happens after multiple invalid attempts?

### 2. Sprint Planning

Start of the sprint; the team selects stories based on capacity and sets the sprint goal.

**QA Role:** Estimate manual and automation effort, flag testing risks, and ensure stories are test-ready.

### 3. Daily Scrum (Stand-up)

Short daily sync on progress.

**QA Role:** Share test execution status, highlight critical bugs, and call out blockers (like environment or test data issues).

### 4. Sprint Review (Demo)

End of the sprint; the team demos working software to stakeholders.

**QA Role:** Ensure all demoed scenarios are already validated and truly meet acceptance criteria.

### 5. Sprint Retrospective

Team reflects on the completed sprint.

**QA Role:** Share what went well, call out testing bottlenecks or escaped defects, and agree on process improvements for the next sprint.

## 4. Definition of Ready (DoR) vs. Definition of Done (DoD)

### Definition of Ready (DoR)

The checklist confirming a story is clear enough to be pulled into a sprint—acceptance criteria are defined, dependencies and UI/API details are available, and the story is estimated.

**Example:** A story like “Add search filter” doesn't meet DoR until we know which fields are filterable, whether it's single- or multi-select, and what happens on zero results.

### Definition of Done (DoD)

The team's shared agreement that a story is truly complete—eliminating “done for Dev, not for QA.”

**Example:** Code merged, unit tests passed, deployed to QA, functional testing completed, zero open P1/P2 bugs, and automation scripts added to the suite.

## 5. What Is Velocity and How Is It Useful?

- **Velocity:** The average amount of work (measured in story points) a team completes per sprint, based on historical sprints.
- **Why it's useful:** It enables realistic forecasting and stops the team from over-committing.
- **Example:** If our team's average velocity is **30 points per sprint**, and a new feature is estimated at **90 points**, we can tell stakeholders it will take roughly **3 sprints**—instead of guessing and missing the release date.

## 6. Product Backlog vs. Sprint Backlog

- **Product Backlog:** The master list of all product requirements, features, and fixes for long-term planning. It is owned by the **Product Owner** and continuously updated.
- **Sprint Backlog:** The specific subset of stories selected from the Product Backlog for the current sprint. It is owned by the **Scrum Team** and stays fixed during the sprint unless an urgent exception occurs.

## 7. How STLC Is Followed in Agile

> In Agile, we don't run STLC as one long Waterfall cycle at the end of a project. Instead, we run a lightweight mini-STLC inside every sprint, where each Agile ceremony maps directly to a QA activity.

- **Sprint Grooming / Refinement → Requirement Analysis:** QA reviews upcoming stories, checks acceptance criteria, and flags edge cases or test data needs early.
- **Sprint Planning → Test Planning:** QA estimates testing effort, commits to sprint scope, and aligns on who tests what (manual vs. automation).
- **In-Sprint Execution → Test Design, Environment Setup & Execution:** As devs build, QA writes test cases, sets up test data, executes tests, logs bugs, and automates stable flows continuously.
- **Daily Scrum → Tracking & Risk Mitigation:** QA shares execution progress, highlights critical defects, and flags blockers (like broken environments) immediately.
- **Sprint Demo / Review → Final Validation:** QA verifies that all demoed scenarios actually pass and meet the Definition of Done.
- **Sprint Retrospective → Test Closure:** QA reviews what went well, analyzes escaped defects or bottlenecks, and defines process improvements for the next sprint.

## 8. QA Testing Concepts – Lead Perspective (E-commerce Example)

**Example project:** Amazon-style e-commerce application.

The answers are framed from a QA Lead perspective, focusing on how I manage testing activities within an Agile sprint, coordinate with developers, and ensure release quality.

### Testing Levels

- **Unit Testing:** Developers test individual functions or components. Example: Validating the discount calculation function.
- **Integration Testing:** Validates communication between different modules. Example: Order service communicating with payment and inventory services.
- **System Testing:** Validates the complete application end-to-end. Example: Login → Search Product → Add to Cart → Payment → Order Confirmation.
- **UAT:** Business users validate whether the application meets actual business expectations. Example: Business verifies that customers can successfully place orders and receive correct invoices.

### Testing Types

- **Functional Testing:** Validates business functionality, such as login, search, cart, checkout and payment.
- **Regression Testing:** Ensures existing functionality is not broken by new changes.
- **Performance Testing:** Validates application speed, stability and scalability under load.
- **Security Testing:** Identifies vulnerabilities, unauthorized access and data exposure.
- **Compatibility Testing:** Checks application behaviour across browsers, devices and operating systems.
- **UI/UX Testing:** Validates layout, usability, responsiveness and user experience.
