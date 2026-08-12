
### 1. "How would you design a scalable framework for 10,000+ tests? / Explain your architecture."

**Interview Answer:**
"So, based on my experience, I've built frameworks that scale really well. The key is breaking it down into these core principles:

- First, modular design with a strict POM hierarchy—pages handle only locators and actions, tests handle only business logic and assertions. This separation is critical because when UI changes, you're fixing it in one place, not across hundreds of tests.

- Second, configuration-driven everything. Environment URLs, credentials, test data—none of it hardcoded. We load configs externally, so the same test suite runs on staging, production, different regions without touching code. Just swap the config file.

- Third, external test data management. We don't embed test data in the test file. It lives in databases or JSON files. This scales beautifully because you can add 1000 more test cases just by adding rows to your data source.

- Fourth, parallel execution from day one. We structure tests to run via CLI, GitHub Actions, whatever—built for horizontal scaling. Distribute 100 tests or 10,000 tests across workers without any bottlenecks.

- Fifth, no hardcoding, no hard waits. We use Playwright's built-in waits, parameterization, dynamic selectors. No sleep(5) statements. This keeps tests stable and fast.

- And finally, comprehensive logging and reporting with artifacts. Screenshots, API payloads, network logs, stack traces—everything captured. Strong debugging means when a test fails, the team knows exactly why. We use tools like Allure for visualization.

- And also Tagging based execution.

The beauty of this approach? It scales from 100 to 1000+ tests with minimal maintenance overhead because everything's decoupled."

---

### 2. "How do you design a framework for an app that has UI + API + DB?"

**Interview Answer:**
- I follow modular design with clear separation of concerns. We have separate api and ui test folders—each focused on their layer.

- In the utils folder, we have reusable client classes—DbClient for database connectivity and ApiClient for API calls. Both have strong logging for request/response debugging.

- When we need to mix UI and API in the same test, we leverage Playwright's request fixture along with the page fixture. Both operate in the same session, so authentication and cookies are consistent.

- For database validations, tests simply call the DbClient to assert the data was persisted correctly.

That's it—modular, clean, and scalable."

---

### 3. "If you have 100 pages in the app, will you create 100 POM classes? How do you reduce maintenance?"

**Interview Answer:**
- No, not at all. Creating 100 POM classes is maintenance hell.

- Instead, I group related pages together. If a workflow like 'Create Policy' spans 5 screens but shares the same context, they go into one PolicyWizard class.

- I also extract common elements—navigation bars, search inputs, data grids—into reusable components or a base ApplicationBasePage class. So shared elements live in one place.

- For maintenance, I use two strategies:

- First, accessibility-first locators. Instead of brittle XPath or CSS selectors, I use getByRole, getByLabel. Even if a developer rewrites a component, the accessibility tree rarely changes, so tests don't break.

- Second, centralized changes. If a global search icon's locator changes, I update it in one file. All 10,000 tests automatically inherit the fix.

That's how I keep it maintainable."

---

### 4. "How would you reduce an 8-hour execution time to 1 hour without losing coverage?"

**Interview Answer:**
"Cutting execution time by 80%+ without dropping coverage requires attacking the problem from both an infrastructure and an architectural level. Here is the four-step strategy I implement:

1. **Shift-Left & The Test Pyramid:** UI tests are inherently slow and flaky. I audit the 8-hour suite and push validation down the pyramid. We replace redundant UI validations with API-level microservice tests, which run in milliseconds. We reserve UI tests strictly for critical E2E user journeys.
2. **API + UI State Injection (Hybrid Testing):** Instead of using the UI to perform prerequisites (e.g., logging in, navigating catalogs, adding to cart), we hit the backend API to generate the state, inject the authentication tokens/cookies into Playwright's browser context, and navigate *directly* to the checkout page. This saves minutes per test.
3. **Sharding & Fully Parallel Execution:** I configure Playwright to run `fullyParallel: true` to utilize all local cores, but for CI, I implement **Suite Sharding**. We split the 10,000 tests across 10 distinct CI/CD runner machines operating simultaneously, aggregating the reports at the end.
4. **Pre-Staged Test Data (TDM):** Tests often waste time generating complex data. We implement a strategy to pre-stage data (like injecting 1,000 test user accounts or auto-policy IDs into the DB before the suite starts) so tests can pull from a pool instantly rather than generating data on the fly. Finally, utilizing **worker-scoped fixtures** ensures heavy setups (like generating an Auth token) happen only once per worker, not once per test."

---

### 5. "What coding best practices and standards do you enforce with your team?"

**Interview Answer:**
"To ensure framework integrity across a team, I enforce strict governance:

* **Data Isolation:** Absolute zero hardcoding. All test data must live in external `testData` files.
* **Smart Waiting:** Hard waits (`waitForTimeout`) are banned. We rely entirely on Playwright's auto-waiting, web-first assertions, and conditional polling strategies.
* **Framework Wrappers:** Tests should never call raw Playwright API methods directly; they must use the framework's wrapper methods (inside `BasePage`) which have built-in explicit logging, error handling, and retry mechanisms for stronger debugging.
* **Code Reusability & DRY:** Before creating a new helper method, engineers must verify it doesn't already exist. We leverage GitHub Copilot to assist in identifying reusable patterns.
* **Strict Naming Conventions:** Standardized nomenclature for classes (PascalCase), variables/methods (camelCase), and constants (UPPER_SNAKE_CASE).
* **Continuous Integration Hygiene:** Daily commits to feature branches are mandatory. Code must pass static linting (`ESLint`/`Prettier`), a Copilot/AI review, and a mandatory peer review before a PR can be merged into the main branch."

### 6. "How does your BasePage look? Why do you use wrapper methods instead of Playwright API methods directly? What problems do they solve?"

**Interview Answer:**
"In my framework, the `BasePage` acts as an **abstract parent class** for all Page Objects. It is the core abstraction layer between the Playwright API and our team's test automation logic.

Our engineers never call native Playwright methods like `page.click()` directly. Instead, they use the `BasePage` wrapper methods. This solves several critical problems:

1. **Defensive Coding:** My `click(locator)` wrapper doesn't just click; it has a built-in `waitFor({ state: 'visible' })` check. This prevents flaky tests caused by elements being in the DOM but not yet clickable.
2. **Centralized Logging & Reporting:** Every wrapper logs the action (e.g., `consoleLogger.info('Clicked element')`). If a test fails in a CI pipeline, we get a readable, step-by-step trail of what happened.
3. **Custom Exception Handling:** If an action fails, the `catch` block in the wrapper automatically captures a screenshot or DOM snapshot and attaches it to the report before throwing the error.
4. **Strict Access Modifiers:** I use TypeScript's `protected` keyword for wrappers so they can only be used by child page classes, and `readonly` for the Playwright `Page` instance so it cannot be accidentally reassigned.

Lastly, I enforce an `abstract isAt()` method. Every child page *must* implement this to validate that the page has actually loaded correctly before any tests proceed."

---

### 7. "What should and should not go inside BasePage? If your BasePage is becoming bloated, how do you handle it?" (Combined with: "How do you handle reusable components like headers and footers?")

**Interview Answer:**
"A common anti-pattern is dumping every shared locator and method into the `BasePage`, which creates a massive, bloated 'God Object.'

**What goes in BasePage:**
Strictly framework-level interactions. It should only contain core Playwright wrapper methods (`click`, `fill`, `selectDropdown`, `hover`), logging logic, and the `Page` context.

**What should NOT go in BasePage:**
Business logic, application-specific workflows, and application locators.

**How to avoid bloat (The Hierarchy):**
To manage shared application components like Navbars, Footers, and Modals, I implement an intermediate layer. The hierarchy goes: **BasePage → ApplicationPage → Feature Page**.

1. **BasePage:** Handles the raw framework wrappers.
2. **ApplicationPage (extends BasePage):** This class holds the shared locators for the specific app (e.g., `homeLink`, `logoutButton`, `profileIcon`) and methods for shared components like the Global Header or Side Menu.
3. **Feature Pages (extends ApplicationPage):** These are the specific pages (e.g., `CheckoutPage`). They inherit the app-wide components from `ApplicationPage` and the core wrappers from `BasePage`.

For highly complex, repeatable widgets (like a DatePicker or a complex Search Modal), I extract them completely using the **Component Object Model (COM)**. I'll create a `SearchModalComponent` that can be instantiated inside any page that needs it, keeping classes small and single-responsibility."

---

### 8. "Developers completely redesigned the UI framework (e.g., moved from React to Angular). How much of your framework needs modification?"

**Interview Answer:**
"Because of the strict **BasePage → ApplicationPage → Feature Page** hierarchy, the impact of a massive UI overhaul is highly isolated and manageable.

Here is exactly what happens:

1. **Test/Business Layer (Zero Impact):** Our `tests/` folder contains only business logic (e.g., `login as user`, `assert dashboard loaded`). Since it doesn't contain a single locator, we don't have to touch our test files at all.
2. **BasePage Layer (Zero Impact):** The `BasePage` only interacts with the Playwright API. Playwright doesn't care if the app is React or Angular. So, our wrapper methods remain exactly the same.
3. **ApplicationPage & Feature Pages (Impacted):** This is the *only* layer we need to update. We will have to update the locators and potentially the workflow methods inside the POM classes.

However, because we prioritize **Accessibility-first locators** (`getByRole`, `getByPlaceholder`), even a major framework migration often leaves the accessibility tree intact. If a `<div class="btn">` becomes an `<button>`, `getByRole('button')` will still find it.

Ultimately, if a global element like the navigation menu changes, I update it *once* in the `ApplicationPage`, and the fix instantly propagates across the 10,000+ test cases that inherit from it."

Here is the next refined set of answers. I have grouped the questions logically into two major themes: **Architecture (Principles & Patterns)** and **Configuration Management (Environments & Execution)**. This structuring ensures your answers flow naturally and demonstrate a high-level architectural understanding.

---

### 9. "What design principles and patterns have you implemented in your framework?"

*(Combines: Design Principles + Design Patterns)*

**Interview Answer:**
"I architected the framework around core software engineering principles to ensure it is maintainable, scalable, and easy for new engineers to adopt.

**Core Principles:**

* **SOLID & Single Responsibility:** Every module has one job. Test files handle business logic, Page classes handle locators, and utility files (like `DBClient`) handle integrations.
* **DRY (Don't Repeat Yourself):** I heavily utilize Object-Oriented Programming (OOP) inheritance. We extract common UI elements (like the navbar or global search) into an `ApplicationPage` that extends `BasePage`. This ensures we write the locator once, avoiding duplicate code across 100+ POM classes.
* **YAGNI (You Aren't Gonna Need It):** We build strictly for current requirements. I don't over-engineer custom reporters or complex utilities until a specific test case actually demands them.

**Design Patterns:**

* **Page Object Model (POM):** The foundational pattern for UI segregation.
* **Template Method Pattern (Behavioral):** Used in the `BasePage`. The parent class defines the skeleton of an operation (like my `click` wrapper with built-in logging and waiting), and child page classes use it without altering the underlying framework logic.
* **Builder & Fluent Interface (Creational):** I implemented this in the `APIClient` utility. It allows us to chain methods for API tests cleanly (e.g., `.setHeaders().setBody().post().validateStatus(200)`).
* **Singleton Pattern:** Because Node.js caches imported modules, our central `config.ts` acts as a Singleton. The configuration object is instantiated once and shared across the entire test suite.
* **Lazy Initialization / Dependency Injection:** Instead of instantiating 50 page objects at the start of a test, we use a `PageManager` combined with Playwright's custom fixtures. Page objects are only initialized lazily exactly when a test requests them, saving memory."

---

### 10. "How do you manage configurations for multiple environments? How do you handle secrets, switch URLs, and execute across different browsers?"

*(Combines: Environments + Secrets + URL Switching + Cross-browser/Device execution)*

**Interview Answer:**
"Configuration management must be entirely decoupled from the test code. A test should never know if it's running in QA, Staging, or Prod, nor should it care if it's running on Chrome or WebKit.Everything is read directly from a single config object.

Here is my strategy for managing this:

**1. The Central Configuration Object (Singleton)**
I maintain a central `config.ts` file that exports a configuration object. This file determines the environment context dynamically at runtime. It follows a strict priority fallback hierarchy:

1. **CI/CD Pipeline Variables** (Highest Priority)
2. **Local `.env` file** via `dotenv` (For local debugging)
3. **Hardcoded Defaults** (Lowest Priority)

**2. Handling Secrets & URL Switching (Zero Code Changes)**
I have a configuration file that holds default values—usually for our 'Staging' environment. When the framework runs, it checks the ENV variable. If I pass ENV=qa, a simple if condition in the config overrides those default URLs and credentials with the QA values. So, switching environments is as simple as passing a single variable.

Handling Secrets in CI/CD:
Locally, I use a .env file to pass this ENV variable and my passwords. But in CI/CD, like GitHub Actions, we never push the .env file. Instead, we define the environment variables under the env block in the pipeline YAML, and pull sensitive passwords securely directly from GitHub Secrets.

**3. Cross-Browser and Cross-Device Execution**
To scale execution across multiple browsers and viewports, I leverage the `projects` array inside `playwright.config.ts`.
Instead of hardcoding browser contexts, I define projects for 'Desktop Chrome', 'Desktop Firefox', and 'Mobile Safari'. When the suite triggers in CI, Playwright naturally provisions these contexts in parallel. We can easily command the pipeline to run the `@smoke` suite purely against the 'Mobile Safari' project just by passing a project flag in the CLI."

```
import dotenv from 'dotenv';
dotenv.config();

export const config = {
  // Base off 'staging' defaults unless overridden
  env: process.env.ENV ?? 'staging',

  appUrl: 'https://eventhub.rahulshettyacademy.com/login',
  apiUrl: 'https://api.staging.myapp.com',
  
  serviceUser: 'eventhubtestuser1@gmail.com',
  servicePassword: 'Eventhub@2026',
  
  buildNo: process.env.BUILD_NO ?? 'local'
};

// Override based on environment injection
if (config.env === 'qa') {
  config.appUrl = 'https://qa.myapp.com/login';
  config.apiUrl = 'https://api.qa.myapp.com';
  config.serviceUser = 'qaUser';
  config.servicePassword = 'qaPassword';
}

if (config.env === 'e2e') {
  config.appUrl = 'https://e2e.myapp.com/login';
  config.apiUrl = 'https://api.e2e.myapp.com';
  config.serviceUser = 'e2eUser';
  config.servicePassword = 'e2ePassword';
}

if (config.env === 'prod') {
  // Strict secret enforcement for Production
  if (!process.env.PROD_USERNAME || !process.env.PROD_PASSWORD) {
    throw new Error('Missing PROD_USERNAME or PROD_PASSWORD secrets in CI pipeline');
  }

  config.appUrl = 'https://myapp.com/login';
  config.apiUrl = 'https://api.myapp.com';
  config.serviceUser = process.env.PROD_USERNAME;
  config.servicePassword = process.env.PROD_PASSWORD;
}
```

How this works in practice (Examples):

- Local Execution: If I set ENV=qa in my local .env file, dotenv loads it, the config evaluates if (config.env === 'qa'), and instantly re-routes all my tests to the QA URLs and users.
- CI/CD Pipeline (GitHub Actions): We add .env to .gitignore so secrets are never pushed to the repo. Instead, GitHub Actions injects secrets dynamically. If the pipeline runs a production sanity test, it sets ENV=prod. The framework then strictly demands PROD_USERNAME and PROD_PASSWORD from the GitHub Secrets. If they are missing, it fails fast by throwing an error, protecting us from running unauthenticated prod tests.
- Cross-Browser Execution: Finally, to run these configs across Chrome, Firefox, or WebKit, we simply pass these environment variables into the Playwright projects configuration, allowing us to execute any environment against any device seamlessly."
