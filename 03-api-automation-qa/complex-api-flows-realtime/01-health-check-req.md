# Health Check in API Automation

## 1. What is a Health Check and Why is it Important?

- A **Health Check** is a basic validation performed to ensure that the application server and its dependent components, such as the database, are up and running successfully.
- It helps us confirm that the application environment is ready before executing actual business test cases.
- It is important because:
  - Identifies server or database availability issues early.
  - Prevents unnecessary execution of smoke and regression tests when the environment is down.
  - Saves debugging and investigation time.
  - Helps distinguish infrastructure/environment issues from actual application defects.
  - Improves the reliability of test execution and CI/CD pipelines.

## 2. How We Follow This Approach in Our Biller Application

**Project Scenario:**

- We have a Biller application that exposes multiple APIs to support business functionalities such as biller listing, bill retrieval and bill payment.
- We have multiple API test cases covering different business scenarios, including smoke, sanity and regression tests.
- We don't directly trigger all our test cases after every new deployment. We follow a proper environment validation approach.

**Our Execution Approach:**

1. **New Build Deployment**
   - Once the development team deploys a new build into the lower environments (QA/SIT), we initiate our testing process.

2. **API Server Health Check**
   - Before triggering smoke tests, we call the health-check endpoint provided by the development team: `GET /health`.
   - We validate the response to ensure that the Biller API server is up and reporting a healthy status.

3. **Database Health Check**
   - Next, we call the database health-check endpoint: `GET /health/db`.
   - We validate the response to ensure that the database is running and the application can establish a successful database connection.

4. **Health Check Failure Handling**
   - If either health check fails, we do not trigger the subsequent smoke or regression test suites.
   - We consider this an environment/infrastructure readiness issue rather than immediately treating it as an application functional defect.
   - We don't raise a functional defect for this situation.
   - Instead, we update the development team through our sprint team communication channel.
   - Our CI/CD pipeline also sends automated email notifications to the development team and team leads.

5. **Proceed with Smoke Testing**
   - Once both health checks pass, we trigger our smoke test suite.
   - Smoke tests validate critical business functionalities of the Biller application.

6. **Proceed with Regression Testing**
   - After successful smoke execution, we proceed with the planned regression suite.
   - We validate existing business functionalities to ensure that the new build has not introduced any regressions.

## 3. Execution Flow

**Our overall CI/CD execution sequence:**

Deployment → API Server Health Check → Database Health Check → Smoke Testing → Regression Testing → Test Reporting

If either health check fails:

- Stop subsequent test execution.
- Notify the development team and team leads.
- Wait for the environment issue to be resolved.
- Revalidate server and database health.
- Resume testing once both checks pass.

## 4. Business Benefits and Time Savings

- **Reduced execution time:** Avoids running hundreds of test cases against an unavailable environment.
- **Reduced debugging effort:** Prevents the team from investigating multiple failures caused by a common infrastructure issue.
- **Faster issue identification:** Helps identify whether the problem is with the API server or database before functional testing begins.
- **Better team communication:** Automatically notifies developers and team leads about environment readiness issues.
- **Reliable regression results:** Ensures that test results represent application functionality rather than environment instability.

**Example of time saved (illustrative calculation):**

Assume:
- Regression suite contains 100 test cases.
- Average execution time per test is 2 minutes.
- Environment is unavailable.

Without health checks:

100 × 2 = 200 minutes of unnecessary test execution.

With health checks:

We detect the environment issue before triggering the regression suite.

**Potential execution time saved = 200 minutes (approximately 3 hours 20 minutes) per occurrence.**

This excludes additional debugging and investigation time saved.

## 5. What Does the QA Team Do When a Health Check Fails?

Suppose the API server health check or database health check fails after a new build deployment.

The QA team follows these steps:

1. **Stop Test Execution**
   - Do not trigger smoke, sanity or regression tests that depend on the unhealthy environment.
   - This prevents unnecessary test failures and debugging.

2. **Analyse the Health Check Response**
   - Check the HTTP status code and response body.
   - Identify whether the API server is down or database connectivity has failed by running api health test in postman or anyother tool.
   - Capture relevant information such as endpoint, timestamp, response message, request ID and pipeline execution details.

3. **Inform the Development Team**
   - Share the issue in the sprint team's communication channel (Teams/Slack).
   - Mention which health check failed, the actual response, environment name and pipeline run details.
   - Tag the responsible developers or DevOps team for investigation.

4. **Notify Stakeholders**
   - CI/CD pipeline sends automated email notifications to the development team and QA leads.
   - Mark the pipeline execution as blocked or failed due to environment readiness issues.

5. **Should QA Raise a Defect?**
   - Generally, we do not raise a functional application defect for a simple environment or infrastructure availability issue.
   - We first inform the development/DevOps team and track the issue through the team's agreed incident or environment-issue process.
   - If the issue is caused by an application code defect, such as incorrect database connection configuration introduced in the new build, a defect should be raised against the application.
   - If it is an infrastructure issue, the DevOps team may track it through an incident, service request or infrastructure ticket.
   - Follow the project's defect and incident management process.

6. **Revalidate After Resolution**
   - Once the development/DevOps team confirms that the issue is resolved, QA reruns both health checks.
   - If both pass, proceed with smoke testing.
   - After successful smoke execution, proceed with regression testing.

**Example of information shared with the development team:**

- Environment: QA
- Build: Latest deployed build
- API Health: PASS
- Database Health: FAIL
- Endpoint: `/health/db`
- Expected: HTTP 200, database connected
- Actual: HTTP 503, database unavailable
- Impact: Smoke and regression execution blocked
- Action required: Please investigate database connectivity and confirm once resolved.

## 6. How We Implement Health Checks in Playwright Framework

We maintain health-check automation separately from our business test cases.

**Framework structure:**

```text
PlaywrightProject/
│
├── tests/
│   ├── health/
│   │   └── health.spec.ts
│   │
│   ├── smoke/
│   │   └── smoke.spec.ts
│   │
│   └── regression/
│       └── regression.spec.ts
│
└── playwright.config.ts
```

**Using Projects in Playwright Configuration:**

- We create a separate project in the `projects` array of `playwright.config.ts` for health-check tests.
- Other projects, such as Smoke and Regression, are configured to depend on the Health Check project.
- Playwright's `dependencies` feature ensures that the health-check project executes first.
- If the health-check project fails, dependent projects are skipped.

**Example:**

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({

    projects: [

        {
            name: 'Health-Check',
            testMatch: '**/health/*.spec.ts'
        },

        {
            name: 'Smoke',
            testMatch: '**/smoke/*.spec.ts',
            dependencies: ['Health-Check']
        },

        {
            name: 'Regression',
            testMatch: '**/regression/*.spec.ts',
            dependencies: ['Health-Check']
        }

    ]

});
```

**Execution flow:**

```text
              Health Check
                    |
             Both Checks Pass?
                    |
              +-----+-----+
              |           |
             YES          NO
              |           |
        Smoke /         Stop Further
        Regression      Execution
              |           |
        Business Tests   Notify Teams
```

**Important Points:**

- Health checks are maintained independently from business test suites.
- The `dependencies` property controls execution order between Playwright projects.
- If health checks fail, dependent projects are skipped.
- Both Smoke and Regression depend on the same Health Check project, so health validation is not unnecessarily duplicated.
- In our CI/CD pipeline, we use this as an environment readiness gate before business test execution.