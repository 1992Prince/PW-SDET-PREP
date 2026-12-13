Let's create beginner-friendly notes with one consistent example: **Amazon E-Commerce Platform**. The idea is to understand the hierarchy first, then the components of Test Strategy, and finally how individual teams use it to create their Test Plans.

# Test Policy, Test Strategy & Test Plan – Beginner Notes

## 1. Test Policy – Organisation Level

A Test Policy is a high-level document defined by an organisation that establishes its overall quality objectives, principles and expectations.

It answers:

**"What quality standards and expectations must all our engineering teams follow?"**

### Example: Amazon Organisation

Amazon has multiple products, such as:

- Amazon Marketplace
- Amazon Prime Video
- Amazon AWS

The organisation defines common quality expectations that apply across its engineering teams.

| Test Policy       | What it means                                                                    |
| ----------------- | -------------------------------------------------------------------------------- |
| Quality Ownership | Developers and testers are both responsible for product quality.                 |
| Automation        | Critical and repetitive test scenarios should be automated wherever feasible.    |
| Defect Management | Defects must be logged, prioritised and tracked until closure.                   |
| Code Quality      | Automation code must follow coding standards and review practices.               |
| Security          | Applications must undergo appropriate security testing.                          |
| Release Quality   | Releases must satisfy defined quality expectations before production deployment. |

**Purpose:** Establish common quality expectations across the organisation. Every product and its engineering teams must work towards achieving these expectations.

---

## 2. Test Strategy – Product Level

A Test Strategy is a high-level document defined at the product level that establishes the overall testing approach, standards and practices that teams working on that product should follow.

It answers:

**"How will we achieve the required quality for this product?"**

### Example: Amazon E-Commerce Platform

Imagine Amazon Marketplace has multiple engineering teams working on different components:

1. Search Team
2. Shopping Cart Team
3. Payment Team
4. Order Management Team

All these teams contribute to the same product.

To maintain consistent quality across the product, a common product-level Test Strategy is established.

It defines the testing standards, approaches, tools, practices, responsibilities and quality expectations that all these teams should follow.

**Purpose of Test Strategy:**

- Establish a common testing approach across all teams.
- Maintain consistency in testing standards and practices.
- Define expectations around testing levels and types.
- Establish common automation and defect management practices.
- Ensure product quality is achieved consistently across its components.

---

## 3. Components of a Test Strategy

A product-level Test Strategy generally covers the following areas:

### 1. Testing Objectives and Scope

**What it defines:**

- Overall quality objectives of the product.
- Major product functionalities and components that need quality assurance.
- Important business journeys that must receive adequate testing coverage.
- General testing boundaries and responsibilities.

**Amazon Example:**

For Amazon Marketplace, the overall quality objectives include ensuring that customers can:

- Search and discover products.
- Add products to their shopping cart.
- Complete checkout and payment.
- Place and track orders.

All these components are covered by the product's overall testing approach.

Note: Detailed in-scope and out-of-scope test scenarios for a particular release are defined in the Test Plan.

### 2. Testing Levels and Testing Types

**What it defines:**

Which testing levels and types are applicable to the product, their purpose and the overall approach teams should follow.

**Amazon Example:**

| Testing Level / Type  | Overall approach                                                  |
| --------------------- | ----------------------------------------------------------------- |
| Unit Testing          | Developers validate individual functions and methods.             |
| Component Testing     | Teams validate their individual components.                       |
| Integration Testing   | Teams validate communication between integrated services.         |
| System Testing        | Validate the behaviour of the integrated product.                 |
| E2E Testing           | Validate complete customer journeys.                              |
| Smoke Testing         | Validate critical functionality after deployment.                 |
| Sanity Testing        | Validate specific changes and affected areas.                     |
| Functional Testing    | Validate business requirements and expected behaviour.            |
| Regression Testing    | Ensure existing functionality is not broken by new changes.       |
| Performance Testing   | Evaluate application behaviour under expected and peak loads.     |
| Security Testing      | Identify security vulnerabilities and validate security controls. |
| Compatibility Testing | Validate supported browsers, devices and platforms.               |

The strategy establishes the applicable testing approach. Individual teams decide the detailed test scenarios and execution activities in their Test Plans.

### 3. Test Automation Approach

**What it defines:**

Common automation standards and practices that engineering teams should follow.

It may include:

- Approved automation frameworks and tools.
- Automation coding standards.
- Page Object Model or other framework design practices, where applicable.
- Code review guidelines.
- What should be automated and what can remain manual.
- CI/CD integration expectations.
- Test reporting and execution standards.
- Automation maintenance and ownership.

**Amazon Example:**

The product establishes common automation standards using Playwright for UI automation and approved API automation tools for service-level testing.

All relevant teams follow the agreed coding, framework and reporting practices.

### 4. Test Environment and Test Data Management

**What it defines:**

Common practices for managing testing environments and test data.

It may include:

- Environment management standards.
- Environment stability and availability expectations.
- Test data creation and maintenance.
- Data masking and protection.
- Test data reset and cleanup practices.
- Use of sandbox services for external integrations.

**Amazon Example:**

Teams use designated development, QA and staging environments.

They follow common test data practices and use sandbox payment services instead of real financial transactions during testing.

### 5. Defect Management

**What it defines:**

A common approach for identifying, reporting, prioritising and tracking defects.

It may include:

- Defect lifecycle.
- Severity and priority definitions.
- Defect reporting standards.
- Ownership and assignment.
- Defect triage and escalation.
- Retesting and closure practices.

**Amazon Example:**

All teams follow a common defect management process.

A payment failure affecting checkout receives higher severity and priority than a minor visual alignment issue on a non-critical page.

### 6. Entry and Exit Criteria / Quality Gates

**What it defines:**

Common conditions that should be satisfied before starting particular testing activities and before considering testing or a release complete.

It may include:

- Build stability.
- Required test coverage.
- Critical defect status.
- Regression execution results.
- Performance and security requirements.
- Release readiness approvals.

**Amazon Example:**

Before production release, critical customer journeys should have adequate test coverage, mandatory regression should be completed, and unresolved critical defects should be addressed according to the product's release criteria.

Specific release thresholds are established in the relevant Test Plan or release criteria.

### 7. Risk Management

**What it defines:**

How teams identify, assess, prioritise and mitigate testing risks.

It may include:

- Risk identification.
- Business impact assessment.
- Risk-based testing prioritisation.
- Dependency management.
- Mitigation and contingency planning.

**Amazon Example:**

Payment processing is a business-critical functionality.

A failure in payment processing can prevent customers from completing purchases and directly impact revenue.

Therefore, payment-related functionality receives higher testing priority and appropriate integration, security, performance and regression coverage.

---

## 4. How Teams Use Test Strategy to Create Test Plans

Now imagine Amazon Marketplace has established its product-level Test Strategy.

All four engineering teams follow the common strategy, but each team is responsible for its own component.

Each team prepares a Test Plan for its upcoming release or sprint based on:

- Product-level Test Strategy.
- Changes introduced in its component.
- Business requirements.
- Dependencies on other components.
- Identified risks.
- Release timelines.

### Example: Individual Team Test Plans

| Team                  | What its Test Plan covers                                                                        |
| --------------------- | ------------------------------------------------------------------------------------------------ |
| Search Team           | Search functionality, filters, sorting, search API integration and related regression scenarios. |
| Shopping Cart Team    | Add/remove products, quantity updates, cart calculations and cart-related regression scenarios.  |
| Payment Team          | Payment processing, payment failures, retries, refunds and payment integration scenarios.        |
| Order Management Team | Order creation, order status, cancellation, tracking and integration scenarios.                  |

Each team follows the common product-level testing standards but defines its own detailed test scope, scenarios, resources, timelines, execution approach and release-specific entry and exit criteria.

---

