# SDET Lead Interview Storybook

This playbook uses **TelcoConnect**, a fictional prepaid telecom provider with familiar Indian telecom customer journeys. In an interview, call it *my current prepaid telecom project*—do not name a real client, internal system, customer volume, URL, or production incident.

## Section 1 — Project Overview, Team Setup, and SDET Lead Role

### 1. Tell me about your current project and your role

> -> I am an SDET Lead and part of the Test Centre of Excellence, or TCOE, in a telecom project.
> -> The TCOE supports multiple teams with quality-engineering capabilities such as UI automation, API automation, performance automation, and automation infrastructure support.
> -> The project is mainly customer-facing UI, where customers log in, register, request products, and complete the onboarding journey.
>
> -> My main responsibility is to enable UI and API automation across multiple product teams through our shared automation framework.
> -> I provide proof of concepts for a new application's critical happy path, onboard teams onto the framework, help them define a practical automation strategy, and resolve framework, pipeline, test-data, or infrastructure issues that block automation.
>
> -> I also own the E2E regression automation stream.
> -> My team automates new feature coverage, executes the regression suite through CI, analyzes failures, and shares results with the relevant teams. We support the E2E testing team by providing automation coverage and test-data utilities where needed.
> -> So my role is both hands-on technically and cross-team: making automation usable, reliable, and scalable for the wider organization.

### 2. Safe project overview for interviews

> "To give you an overview of my current engagement, I am an SDET Lead working on a large-scale **Telecom enterprise platform** focused heavily on the customer-facing digital experience.
>
> **Product & Architecture**
> From the end-user's perspective, they interact primarily with a single customer portal/CRM where they can register, discover plans, purchase new products, upgrade existing subscriptions, recharge, make payments, and manage their profile through to final activation.
>
> Behind the scenes, it’s a complex cross-application ecosystem:
>
> * When a customer triggers a request in the front-end CRM, it cascades through multiple internal downstream applications to complete provisioning and fulfillment.
> * **Modern systems:** Our newer applications are built with **React-based UIs** backed by **microservices**.
> * **Event-driven messaging:** We use **Kafka** to handle asynchronous events, updates across services, and real-time customer notifications.
> * **Legacy systems:** Some fulfillment and billing processes still reside on **legacy desktop-based enterprise applications**.
> * Because a single user journey touches both modern microservices and legacy desktop layers, end-to-end integration and automation reliability are critical.
>
> ---
>
> **Project Delivery Process & Team Structure**
> We operate on a **2-week Agile Scrum framework**, balancing a central TCoE enablement mandate alongside my direct ownership of the E2E regression automation team.
>
> * **TCoE Intake & Prioritization:**
> * Multiple product teams log JIRA tickets whenever they need automation support—ranging from framework issue resolution and test-data utilities to building new reusable libraries and onboarding demos.
> * Ahead of every 2-week sprint, I run a **prioritization call** to evaluate incoming demand from the feature teams, balance our team’s bandwidth, and commit to the support deliverables.
> * **E2E Automation Stream Ownership:**
> * I also manage the dedicated E2E regression automation engineers. For this stream, I run our own **sprint prioritization calls** to plan test coverage for upcoming releases based on resource availability.
> * We follow an **N-1 automation model**: we typically automate the features delivered in the previous release once they stabilize, while preparing test designs for upcoming changes.
> * **Cross-Team Alignment & E2E Delivery Flow:**
> * While each component team has their own embedded testers validating individual Epics and User Stories in-sprint, our E2E team aligns to the **common enterprise release calendar**.
> * **Solutioning & Grooming:** In cross-team grooming calls led by Product Owners, BAs, and Test Architects, we get the walkthrough of new features and map out exactly which downstream systems (modern or legacy) will be impacted. My automation team uses this to plan script changes early.
> * **Sprint Lifecycle:** Once sprint planning concludes, we start test case design and automation planning. When code is deployed to our integration environments, we execute in-sprint integration testing, kick off CI-based automated regression, and publish daily progress.
> * **Defect Triage & Release:** We lead defect triage calls to identify root causes across the different microservice and desktop teams. Testing wraps up prior to the code freeze date, after which we trigger automated regression in higher environments like Staging/UAT to give the final sign-off."

### 3. Major flows — explained simply

| Customer flow                | What the customer does                                         | Typical automation focus                                           |
| ---------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------ |
| Login, registration, and OTP | Signs in or registers with mobile number and one-time password | Registration, login success, invalid/expired OTP, session behavior |
| New-product request          | Selects and requests a new telecom product                     | Correct eligibility, form data, order/request creation             |
| Customer onboarding          | Completes verification and onboarding steps                    | Data passed correctly between internal applications                |
| Plan discovery               | Views plans, price, benefits, and validity                     | Correct plan data and eligibility shown in UI                      |
| Recharge                     | Selects a plan or add-on and starts purchase                   | Correct plan selection and order details                           |
| Payment                      | Pays through the payment page                                  | Success, failure, cancellation, and timeout behavior               |
| Activation                   | Sees the recharge benefit after payment                        | Plan, balance, validity, and transaction history update            |
| Confirmation                 | Receives a confirmation message                                | UI success message and notification details                        |
| Profile                      | Views or updates account preferences                           | Profile-data validation and authorization rules                    |

The highest-value UI journey is: **Registration/login → product request → onboarding across internal applications → payment where applicable → activation → confirmation.**

Other important UI journeys are: **plan discovery → recharge → payment → activation → balance/validity update → confirmation**, and **existing-product upgrade → eligibility → product change → confirmation**.

### 4. Simple project architecture from an SDET perspective

The customer sees one UI, but the platform consists of several internal applications. Most newer applications are microservices-based with React UI. Some older applications remain legacy or desktop-based. The frontend calls APIs, and those APIs communicate with services such as authentication, profile, product catalogue, request/order management, payment, activation/onboarding, and notifications. Notifications and other asynchronous updates are event-driven, using a messaging platform such as Kafka.

```text
Customer web portal / mobile app
        |
Frontend UI
        |
API gateway / backend-for-frontend
        |
Authentication + profile --- Product catalogue --- Request / order service
                                                    |             |
                                     Payment gateway |             | events
                                                    v             v
                                    Activation / onboarding --> Kafka --> notifications
```

Our shared framework handles both UI and API automation:

- UI tests validate what a customer sees and does in the application.
- API tests validate service responses and help diagnose a UI failure faster.
- CI runs smoke or regression suites and publishes results for the teams.

For an interview, mention only the architecture relevant to the question. For example, explain UI selection, payment response, activation response, and final UI status when discussing a failed recharge.

### 5. Team setup and my TCOE role

> I am part of a six-member TCOE team. My focus is the shared UI and API automation framework, its CI integration, and enabling product teams to use it effectively. Other TCOE members focus on complementary quality capabilities, such as performance testing automation and other specialized automation areas.

The wider delivery setup is:

- Product Owner and Business Analyst: own business priority, stories, and acceptance criteria.
- Scrum Master: facilitates ceremonies and delivery blockers.
- Developers: own implementation, unit testing, code review, and defect fixes.
- E2E QA team: validates full customer journeys across applications and services.
- Regression automation team: automates new features, executes regression, analyzes failures, and reports results.
- TCOE: supplies reusable automation capability, standards, CI integration, and specialized quality support to multiple teams.
- Platform/DevOps: supports environments, deployments, CI/CD, and monitoring access.
- Dependent application teams and vendors: own services such as payment, messaging, or upstream customer data.

### 6. My responsibilities as SDET Lead

> My responsibility is to make automation a shared engineering capability rather than something every product team builds differently. I ensure the framework supports real UI and API needs, teams can onboard quickly, CI execution is stable, and results are useful for the E2E and release process.

In practice, I:

1. Provide a UI/API automation proof of concept for a new product team’s critical happy path.
2. Onboard teams to the common framework and recommend what they should automate first.
3. Maintain and improve reusable framework features, standards, reporting, and CI integration.
4. Lead automation for new features and keep the regression suite relevant and reliable.
5. Execute scheduled or release-based regression suites through CI and coordinate failure triage.
6. Help teams resolve locator, API, environment, pipeline, framework, and test-data issues.
7. Create or support automated test-data utilities when repetitive data preparation blocks testing.
8. Work with the E2E team to ensure critical UI journeys have suitable automation coverage.
9. Share automation status, failures, coverage, and blockers with teams and stakeholders.

### 7. Project delivery process — high level

#### TCOE support process

> The TCOE follows an Agile Scrum model with two-week sprints. Teams raise Jira tickets when they need help: for example, a new-application automation proof of concept, framework onboarding, CI/pipeline setup, test-data automation, an automation failure, infrastructure support, or a reusable framework utility. We analyse the request, agree the priority and scope, deliver the support within the sprint or plan it for a future sprint, and share the outcome with the requesting team.

This is a support-and-enablement workflow, so requests range from a small error resolution to creating a new reusable framework feature.

#### E2E delivery process

> The E2E team also follows Agile Scrum with its own sprint commitments. However, all teams work to a common release calendar. Product teams represent their planned work as epics in Jira, with multiple user stories under each epic. An embedded tester validates the individual user-story implementation in the owning team. The E2E team then validates the complete customer journey across all required applications, from onboarding through the final downstream application for that product.

```text
Solutioning / grooming → Sprint planning → Current-sprint test planning, automation scope, and test-data preparation
→ Development and deployment → Feature testing + in-progress testing + UI/API automation
→ Automated smoke → E2E testing + automated regression → Defect triage, follow-ups, and daily status
→ Testing completed before sprint end or code-freeze date → Regression in UAT or other release environments
→ Release-readiness review → Production validation → Retrospective / framework improvement
```

My involvement begins early. I assess whether a story is automatable, identify UI/API dependencies and test data, and plan suitable coverage. When development is ready, the team adds automation for stable, high-value paths. CI executes smoke or regression suites. We then classify each failure as an application defect, a script issue, a data issue, or an environment/infrastructure problem. The E2E team uses this evidence alongside its broader customer-journey testing during release readiness.
