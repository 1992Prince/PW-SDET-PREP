# SDLC Process & QA Shift-Left — Interview Revision Notes

## 🔄 Overall Enterprise SDLC Flow

Most enterprise organizations follow an **Agile/Scrum-based development model** for their product releases.

### 1. Requirement / Idea → Jira Product Backlog

- **Product Owner / Product Manager** comes up with requirements or ideas based on:
  - Customer feedback
  - Business requirements
  - Market needs
  - Product roadmap
- **BA / Product Owner / relevant stakeholders** convert these requirements into:
  - Features
  - Epics
  - User Stories
  - Acceptance Criteria (AC)
- These items are maintained in the **Jira Product Backlog**.

### 2. Release Planning / Release Calendar

- In larger enterprise projects, there is usually a **Release Calendar**.
- It defines important milestones such as:
  - Sprint dates
  - Development completion
  - Testing windows
  - Code freeze
  - UAT
  - Deployment
  - Production validation
- Multiple teams involved in the E2E flow align their activities with this calendar.

### 3. Backlog Refinement / Grooming / Solutioning

- **PO/BA, Developers, QA/SDET, Architects and other relevant teams** participate in refinement/solutioning discussions.
- Objective:
  - Requirements are clearly understood.
  - User Stories and ACs are complete and testable.
  - Technical solution is understood.
  - Dependencies and integration points are identified.
  - Risks and edge cases are discussed.
- Once sufficiently refined and meeting the team's **Definition of Ready**, the story can be moved to a Ready state.
- During **Sprint Planning**, the Scrum Team selects prioritized Ready stories from the Product Backlog and moves them into the **Sprint Backlog**.

### 4. Sprint → Development + QA in Parallel

- Sprint starts and **Development and QA activities happen in parallel**.
- Developers work on implementation.
- QA works on:
  - Test scenarios/cases
  - Test data
  - API/UI testing
  - Automation
  - Regression coverage
  - Dependency validation
- Build is deployed to required lower environment(s) as per the project process.
- Developers are expected to perform **unit and appropriate integration/component testing**.

### 5. QA Testing / Quality Validation

Once the build is available:

**Smoke → Functional → API/Integration → Regression → Exploratory Testing**

- QA validates implemented functionality against requirements and AC.
- Defects are logged and tracked in Jira.
- QA performs defect retesting and regression testing.
- Automation tests are executed as part of the testing cycle.
- QA tracks:
  - Test execution
  - Defects
  - Automation results
  - Coverage
  - Risks
  - Blockers
  - Testing progress
- QA provides **daily/regular testing status and metrics** during the sprint/release cycle.

### Parallel Testing

- Specialized teams may perform **Performance, Security, Compatibility or other non-functional testing** where required.
- Performance testing may be handled by a dedicated Performance/QA team depending on the organization.

### 6. Code Freeze → Testing Completion → QA Sign-off

- Toward the end of the sprint/release cycle, the project follows the defined **code-freeze/testing completion milestone**.
- QA ensures planned testing is completed within the agreed timeline.
- QA evaluates:
  - Test execution
  - Defects
  - Regression status
  - Automation results
  - Coverage
  - Risks
  - Non-functional testing results
- QA provides the **overall testing status and QA sign-off/recommendation** according to the organization's release criteria.

### 7. UAT → Business Acceptance

- Release candidate is deployed to the **UAT environment**.
- Business/Product/Customer teams perform **User Acceptance Testing**.
- QA supports UAT by:
  - Providing test data
  - Clarifying functionality
  - Supporting issue investigation
  - Validating fixes
  - Supporting retesting
- Final **business acceptance** comes from the appropriate Business/Product stakeholders.

### 8. Go / No-Go → Production Release

- A **Go/No-Go or Release Readiness meeting** is conducted with relevant teams.
- Teams review:
  - Testing status
  - Open defects
  - Risks
  - UAT status
  - Release readiness
  - Deployment readiness
- Based on the organization's release criteria, the decision is made whether to proceed with production deployment.

### 9. Production Deployment → Production Validation

- Application is deployed to **Production**, generally by DevOps/SRE/Engineering teams depending on the operating model.
- QA performs **production smoke/critical business-flow validation** where required.
- Production is monitored through:
  - Logs
  - Metrics
  - Alerts
  - Monitoring tools
- If a critical issue occurs, the team may initiate rollback, hotfix, or other mitigation based on the deployment strategy.

---

# 🚀 QA Shift-Left Approach

QA does **not start testing only after development is completed**.

QA participates throughout the SDLC:

**Requirement → Refinement → Solutioning → Sprint Planning → Development → Testing → Release → Production Validation**

### QA involvement from the beginning

1. **Requirement Understanding**
   - Understand business requirements and feature flows.
   - Review Features, Epics, Stories and AC.

2. **Solutioning / Grooming**
   - Participate in solutioning and grooming calls.
   - Understand **which applications/systems are involved**.
   - Identify E2E flows and integration points.
   - Identify what needs to be tested and where.

3. **Early Risk & Dependency Identification**
   - Identify edge cases.
   - Identify test-data dependencies.
   - Identify API dependencies.
   - Identify third-party/system dependencies.
   - Identify environment dependencies.
   - Identify automation feasibility and testability concerns.

4. **Development Phase**
   - QA prepares testing activities while development is in progress.
   - QA coordinates with developers on testability and dependencies.
   - QA teams also verify that appropriate **unit/integration/component testing** is being performed by development teams and that important coverage gaps are addressed.

5. **Testing Phase**
   - Execute functional, API, integration, regression, exploratory and automation testing.
   - Track defects, coverage, risks and progress.

6. **Release Phase**
   - Provide overall testing status.
   - Highlight open defects and risks.
   - Provide QA sign-off/recommendation.
   - Support UAT and release-readiness activities.

---

# 🏗️ My Team's E2E / Multi-Team Setup

In my project, the application has an **E2E flow involving multiple application teams**.

### Jira Hierarchy

**Feature → Multiple Epics → Multiple User Stories**

```text
Feature
   │
   ├── Epic → Application Team A
   │      ├── User Story
   │      └── User Story
   │
   ├── Epic → Application Team B
   │      ├── User Story
   │      └── User Story
   │
   └── Epic → Application Team C
          ├── User Story
          └── User Story
```

- The **Feature** represents the overall business capability.
- Different **Epics** may belong to different application teams.
- Each team implements its own User Stories.
- The complete functionality is validated through **E2E testing across these applications**.

---

# 👨‍💻 My QA Role in the E2E Team

- Participate in **solutioning/grooming discussions** from the beginning.
- Understand the complete E2E feature flow.
- Identify:
  - Applications involved
  - Integration points
  - APIs
  - Data dependencies
  - Environment dependencies
  - Edge cases
  - Testing scope
- Review Features, Epics, User Stories and **Acceptance Criteria** to ensure the required applications and flows are testable.
- Coordinate with different application QA teams.
- Provide **E2E testing estimates**.
- Plan E2E test scenarios and automation.
- Develop/maintain E2E automation scripts.
- Prepare or coordinate required test data across multiple teams.
- Track dependencies between application teams.
- Follow up with teams to ensure development and environment/build timelines remain aligned with the release calendar.
- Monitor overall E2E testing progress.
- Consolidate:
  - Testing status
  - Defects
  - Coverage
  - Risks
  - Blockers
- Provide the **overall E2E QA status/sign-off**.
- Support UAT and production validation.

---

# 🎯 Short Interview Answer

> **"Our organization follows an Agile/Scrum-based SDLC. Typically, the Product Owner or Product Manager identifies requirements based on customer and business feedback. These requirements are converted into Features, Epics and User Stories with Acceptance Criteria and maintained in the Jira Product Backlog.**
>
> **During grooming and solutioning, PO, BA, Architects, Developers and QA participate to understand the requirements, clarify ACs, identify dependencies, risks and integration points. Once stories are ready, they are selected during Sprint Planning and moved into the Sprint Backlog.**
>
> **During the sprint, development and QA activities happen in parallel. Developers perform unit and integration/component testing, while QA prepares and executes functional, API, integration, regression and automation testing. Performance and other non-functional testing may also happen in parallel through specialized teams.**
>
> **At the end of the testing cycle, QA provides the overall testing status, defects, coverage and risks and gives QA sign-off or release recommendation based on the release criteria. The build then goes to UAT for business acceptance, followed by the Go/No-Go meeting and production deployment. After deployment, production validation and monitoring are performed.**
>
> **From a Shift-Left perspective, QA is involved from the requirement and solutioning stage itself rather than waiting for the build. In my project specifically, multiple application teams are involved in the E2E flow, so my role is to understand the complete feature flow, identify the applications, APIs, dependencies and test scenarios, coordinate with different teams, plan E2E testing and automation, track overall risks and provide the consolidated E2E QA status/sign-off."**

---

# 🧠 Quick Revision Flow

**PO/PM Requirement**  
↓  
**BA/PO → Feature/Epic/Story + AC**  
↓  
**Backlog Refinement / Solutioning**  
↓  
**Sprint Planning → Sprint Backlog**  
↓  
**Dev + QA in Parallel**  
↓  
**Build → QA Testing + Performance/NFR**  
↓  
**Code Freeze → QA Status/Sign-off**  
↓  
**UAT → Business Acceptance**  
↓  
**Go/No-Go**  
↓  
**Production Deployment → Production Validation**

### ⭐ One-Line QA Shift-Left Summary

> **"QA doesn't wait for the build. QA participates from requirement and solutioning itself, identifies gaps, dependencies, risks and testability early, and continues through testing, release and production validation."**
