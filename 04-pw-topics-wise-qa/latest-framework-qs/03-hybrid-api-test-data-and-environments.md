# Hybrid Testing, API Integration, Test Data & Environments

Hybrid Testing (UI & API) UI + API Integration:



## Can we perform API testing and UI testing together in the same framework or within the same test? What are the advantages and limitations?
Yes. Playwright supports both API and UI testing in the same framework. We can also combine them within a single test using APIRequestContext and browser page fixtures.

A. API and UI testing in the same framework
  We can maintain separate API and UI test files within the same Playwright project.

B. API and UI testing within the same test
We can use API calls to prepare or validate data and UI interactions to verify the user journey.

Example: User management workflow
1. Use API POST to create a user.
2. Open the application through the browser.
3. Verify that the newly created user is displayed in the UI.
4. Perform an update through the UI.
5. Use API GET to verify that the updated information is saved correctly.
6. Use API DELETE to clean up the test data, if appropriate.

I prefer keeping API and UI tests separate wherever possible, but I combine them when there is a clear business benefit, such as API-based test data setup followed by UI validation.




## How do you integrate API testing into a Playwright framework using APIRequestContext and reusable API clients?

"In my Playwright TypeScript framework, I use Playwright's APIRequestContext to perform API operations.

Instead of writing GET, POST, PUT and DELETE requests repeatedly in individual spec files, I created a reusable APIHelper class.

The implementation has three main parts:

1. APIHelper class: Contains generic methods for GET, POST, PUT and DELETE operations.

2. Environment configuration: The base URL is maintained separately in environment-specific configuration files.
                               This allows us to switch environments without changing endpoint paths.

3. API fixtures: I initialize the APIHelper through custom fixtures and make it available to all spec files through dependency injection.


This improves reusability, maintainability and consistency across API tests."






## How do you manage test data in a large automation framework? Explain your strategy (static vs. dynamic data, isolation, and cleanup).


"In my Playwright framework, I keep test data separate from test scripts using external JSON files. Generally, I maintain one JSON file for each spec file, containing data for different test scenarios.

For example, my login test data contains separate datasets for successful login and invalid login scenarios. Each dataset includes fields such as username, password, description and expected result.

I have also created a reusable JsonHelper utility with a static load() method to read JSON files. This avoids duplicating file-reading logic across spec files.

For a larger framework, I follow these practices:
1. Static data: Maintain fixed test inputs and expected results in JSON files, such as valid and invalid login credentials.
2. Dynamic data: We use faker library to generate random customer datas like name, lname, phone no, address etc.
3. Test isolation: Each test should have independent data so that parallel execution does not cause data conflicts.



## How do you manage environment-specific configurations such as Dev, QA, Staging and Production?


In my framework, I manage environment-specific configurations using separate .env files under the config folder.

For example:
- .env.dev
- .env.qa
- .env.stage
- .env.example
Each environment file maintains its own configuration, such as application base URL and other environment-specific properties.

I use the dotenv package to load the appropriate environment file based on the ENV variable. In my Playwright configuration, I read the base URL using process.env.APP_BASE_URL.

This allows me to execute the same test suite against different environments without modifying the test scripts."

Advantages
1. No hardcoding of environment URLs in test scripts.
2. Easy switching between environments.
3. Same test suite can run across Dev, QA and Staging.
4. Environment-specific settings are maintained centrally.
5. Easier CI/CD integration through environment variables.



## How do you manage different execution configurations, including cross-browser and mobile device testing using projects?

n Playwright, I use the projects configuration to define different execution environments.

A project represents a particular browser, device or execution configuration.

For example, I can define separate projects for Chromium, Firefox and WebKit to execute the same test suite across multiple browsers.

Similarly, Playwright provides predefined device descriptors that we can use for mobile browser emulation. We can configure devices such as iPhone or Android to validate responsive layouts and mobile browser behaviour.

This allows us to execute the same tests across different browsers and device configurations without maintaining separate test scripts."
