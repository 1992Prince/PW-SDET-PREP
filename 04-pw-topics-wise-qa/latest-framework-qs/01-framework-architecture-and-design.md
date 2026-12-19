# Framework Architecture, Folder Structure & Design Principles

## Explain your current automation framework architecture.
    Why did you choose a layered architecture, and what are the responsibilities of each layer?

    My current automation framework is built using a layered architecture with Playwright, TypeScript and Page Object Model.

  I have separated the framework into three major layers:
   - 1. Page Object Layer
       - Contains BasePage and individual page classes.
       - BasePage maintains common reusable browser actions and methods.
       - Individual page classes represent application pages such as LoginPage, HomePage, etc.
       - Each page class extends BasePage to reuse common functionality.
   - 2. Test Layer
       - Contains all the test specifications and business scenarios.
       - Tests focus on executing business workflows and validating expected outcomes.
       - We keep page-specific locators and reusable UI methods out of the test files.
       - This keeps tests clean and easy to understand.
   - 3. Supporting Layer
       - Contains external test data, fixtures, utilities and configuration.
       - Test data is maintained separately in JSON files.
       - Fixtures manage reusable dependencies such as page objects and API clients.
       - Utilities provide common functionality such as JSON, CSV, Excel, database and API operations.
       - Configuration manages environment-specific settings and Playwright execution options.

       The main objective is to maintain a clear separation between test logic, page interactions and supporting components.





## Explain your framework folder structure and how different modules interact.


## Q1. Explain your framework structure and how different modules interact.

**Answer:**

My framework follows a layered architecture using Playwright and TypeScript. We have separated test logic, page interactions, test data and supporting utilities.


### Root-level folders and files

I remember the root structure using **G-R-T-S-C**:

- **G – GitHub:** `.github` contains CI/CD workflow files for automated execution.
- **R – Reports:** `playwright-report`, `blob-report` and `test-results` contain execution reports and artifacts.
- **T – Tests:** Contains business scenarios and validations.
- **S – Source:** `src` contains reusable framework components.
- **C – Configuration:** `playwright.config.ts`, `package.json` and `tsconfig.json` manage framework and execution settings.


### Inside the src folder

- **Pages:** Page Object Model classes such as LoginPage and HomePage.
- **Fixtures:** Reusable page objects and API dependencies.
- **Utils:** Common reusable functionality such as API clients, JSON, CSV, Excel and database helpers.
- **Config:** Environment-specific and framework configurations.
- **TestsData:** External test data, mainly JSON files.
- **Schemas:** Schemas for validating structured data and API responses.


### Playwright configuration

`playwright.config.ts` manages:

- Test directory.
- Browser projects.
- Workers and parallel execution.
- Retries and timeouts.
- Screenshots, traces and videos.
- Reporters.

**How modules interact:**

Test files consume fixtures. Fixtures provide page objects or API dependencies. Page objects use BasePage for common UI actions. Utilities and test data are consumed wherever required.

---


## Q2. What design patterns and SOLID principles are you using in your framework?

**Answer:**

I designed the framework around software engineering principles to make it maintainable, scalable and easy for new engineers to adopt.


### Core principles

**1. SOLID – Single Responsibility Principle**

- Every module has a clear responsibility.
- Test files handle business workflows and validations.
- Page classes handle locators and UI interactions.
- API clients handle API communication.
- Utilities handle reusable supporting operations.

**2. DRY – Don't Repeat Yourself**

- We use inheritance to avoid duplicate code.
- Common UI actions and genuinely shared elements are maintained in BasePage.
- Individual page classes extend BasePage.
- This avoids duplicating common functionality across multiple page objects.

**3. YAGNI – You Aren't Gonna Need It**

- We build according to actual requirements.
- We avoid unnecessary complexity and over-engineering.
- For example, we don't introduce a complex custom reporting mechanism unless there is a real requirement.


### Design patterns

**1. Page Object Model (POM) – Structural pattern**

- Each application page has a separate class.
- Locators and page interactions are encapsulated inside page classes.
- Test files interact through page methods.

**2. Template Method Pattern – Behavioral pattern**

- BasePage provides common reusable browser action methods.
- Child page classes reuse these methods without rewriting the underlying implementation.
- I use this approach for common action wrappers such as click, fill and other browser operations.

**3. Builder / Fluent Interface – Creational pattern**

- Used in my APIClient utility.
- Allows us to configure requests through chained methods.
- Example:

```
apiClient
    .setHeaders(headers)
    .setBody(requestBody)
    .post(endpoint)
    .validateStatus(200);
```

**4. Singleton**

- Node.js caches loaded modules, so repeated imports generally reuse the same module instance.
- We haven't implemented a separate Singleton class because we don't have a specific requirement for it.
- Module caching is not exactly the same as guaranteeing that every exported object is a Singleton.


### Dependency Injection through Playwright fixtures

- We use custom fixtures to provide page objects and API dependencies to tests.
- Tests receive the required objects through fixture parameters.
- This avoids repeatedly creating dependencies inside individual test cases.


### Factory Pattern

- We used the Factory pattern for browser invocation in our earlier Java Selenium framework.
- In Playwright, browser and context creation are already managed through built-in fixtures.
- We can extend or customize fixtures when additional setup or dependency management is required.
- Therefore, we haven't needed to implement a separate browser Factory pattern.

**Closing statement:**

I use design patterns where they solve an actual problem. My focus is to keep the framework modular, reusable and easy to maintain rather than introducing patterns unnecessarily.

---


## Q3. How would you design a scalable, enterprise-grade Playwright automation framework from scratch for UI, API and mobile testing? What factors do you consider before starting, and what process do you follow?

**Answer:**

Before designing the framework, I first understand the application architecture, business workflows, testing requirements and CI/CD expectations.

I follow these steps:


### Step 1: Understand the application and requirements

First, I identify:

- **Application architecture:** Is it monolithic or microservices-based?
- **Available interfaces:** Web UI, APIs and mobile applications.
- **API accessibility:** If APIs are available, I can leverage them for service-level and integration testing.
- **Authentication:** Understand whether the application uses SSO, OAuth, service credentials or other authentication mechanisms.
- **Business workflows:** Identify critical end-to-end journeys and integration points.
- **Test environments:** Understand how many environments are available and their dependencies.
- **Test data:** Identify test data requirements, availability and data setup/cleanup mechanisms.
- **Execution frequency:** Understand whether we need smoke, sanity, regression or scheduled execution.


### Step 2: Define the automation strategy

I use the test pyramid to decide what should be automated at each level.

- **API testing:** Service-level validation, business rules and integration checks.
- **UI testing:** Critical user journeys and UI-specific validations.
- **End-to-end testing:** Validate complete business workflows across applications.
- **Mobile testing:** Validate supported mobile workflows.

I would also identify scenarios that should remain manual, such as exploratory testing and usability evaluation.

**Mobile consideration:**

- Playwright supports mobile browser emulation.
- For native Android and iOS application automation, I would consider Appium or native tools such as XCUITest.


### Step 3: Finalize framework architecture

I would design a modular, layered architecture with separate responsibilities:

- Test layer for business scenarios.
- Page layer for UI interactions.
- API layer for service communication.
- Fixtures for dependency management.
- Test data layer for externalized data.
- Utilities for reusable functionality.
- Config layer for environment and execution settings.


### Step 4: Develop and integrate with CI/CD from the beginning

I prefer CI/CD integration from the initial framework development stage rather than treating it as the final activity.

I would implement:

- Automated smoke and regression execution.
- Cross-browser execution.
- Parallel execution.
- Environment-specific execution.
- Reporting and failure artifacts.
- Debugging capabilities using traces, screenshots and videos.


### Step 5: Demonstrate the framework to stakeholders

Once the initial framework is ready, I would demonstrate its capabilities through a POC.

The demo would cover:

- Framework architecture.
- A sample UI and API test.
- Cross-browser execution.
- CI/CD integration.
- Reporting and debugging.
- Reusability and scalability.

**Closing statement:**

My approach is to first understand the application and testing requirements, then define the automation strategy, finalize the architecture and develop the framework with CI/CD integration from day one. Finally, I demonstrate its capabilities to stakeholders before scaling automation across the application.

---


## Q4. How would you design an automation framework for a distributed microservices architecture where the UI depends on multiple backend services?

**Answer:**

In a microservices architecture, a single UI workflow may depend on multiple backend services.

For example, a customer onboarding workflow might interact with Customer, Order, Billing and Provisioning services.

I would divide testing into the following areas:


### 1. Service-level API testing

- Test individual microservices independently using API automation.
- Validate CRUD operations wherever applicable.
- Validate status codes, response body, headers and response time.
- Cover positive and negative scenarios.
- Validate business rules at the service level.


### 2. Contract and schema validation

- Different services communicate through defined API contracts.
- Validate response schemas to ensure that services follow the expected contract.
- Validate mandatory fields, data types and response structures.
- This helps identify contract-breaking changes between services.


### 3. Integration testing

- Validate communication and data flow between dependent services.
- For example, after creating a customer, verify that the Order service can consume the correct customer information.
- Validate that downstream services process the expected data.


### 4. Mocking third-party dependencies

- Sometimes we don't have access to third-party systems, such as an external payment or billing provider.
- In such cases, we can use mocks or stubs to simulate the external dependency.
- Playwright supports API mocking through `page.route()` and `route.fulfill()`.
- Other tools or libraries can also be used depending on the application architecture.


### 5. Negative and non-functional scenarios

I would also validate failure scenarios and service behaviour.

Examples:

- **Invalid authentication:** Send an invalid or expired token and verify that the service returns `401 Unauthorized`.
- **Rate limiting:** Send requests beyond the configured threshold and verify `429 Too Many Requests`, if rate limiting is implemented.
- **Invalid input:** Send missing or invalid mandatory fields and validate the expected error response.
- **Service unavailable:** Simulate or test an unavailable dependency and verify the application's error handling.
- **Timeout:** Validate how the application handles delayed responses from dependent services.


### 6. End-to-end UI validation

Finally, I would automate critical business journeys through the UI.

For example:

- Create a customer.
- Place an order.
- Verify order details.
- Validate the expected billing or provisioning outcome.

I would use API automation for backend validation and UI automation for critical user journeys rather than validating every backend operation through the UI.
