# Failure Handling, Debugging, Reporting & Logging

## How do you handle flaky tests? How do you identify whether flakiness is caused by the application, test script, test data, or infrastructure?

First, I identify flaky tests using Playwright's retry mechanism. If a test fails on the first attempt but passes on retry, Playwright marks it as flaky.

I don't immediately assume that it is an application defect. I investigate the failure using the HTML report, screenshots, Trace Viewer, execution logs and test data.

Once a test is flagged, I don’t jump to conclusions. I open the HTML report, Trace Viewer, screenshots, and network logs to see what actually happened at the moment of failure. From there, I classify the root cause into four buckets—A-S-D-I:


### Interview-Ready Answer

"First, I use Playwright’s retry mechanism to **spot** flaky tests—not to hide them. If a test fails on the first attempt and passes on retry, Playwright flags it as flaky.

Once a test is flagged, I don’t jump to conclusions. I open the **HTML report, Trace Viewer, screenshots, and network logs** to see what actually happened at the moment of failure. From there, I classify the root cause into four buckets—**A-S-D-I**:

| Category | How I Identify It | Common Example |
| :--- | :--- | :--- |
| **Application** | The test steps are fine, but the app behaves inconsistently or throws backend errors in the trace. | Intermittent 500 API error, or a button is clickable before the data finishes loading. |
| **Script** | The app works fine, but the test fails on timeouts, bad locators, or timing issues. | Using a brittle locator, hard sleeps, or asserting before an API call completes. |
| **Data** | The test passes when run alone, but fails in parallel or on repeated runs. | Two parallel tests editing the same user record, or leftover data from a previous run. |
| **Infrastructure** | Failures happen randomly only in CI, often with browser crashes or slow page loads. | CI runner running out of CPU/memory, network timeout, or an unstable staging environment. |

**How I handle each one:**
1. **Application:** Attach the trace, screenshot, and network logs to a bug ticket and work with developers to fix it.
2. **Script:** Fix the locator, use Playwright’s auto-waiting assertions, and wait for the right UI or API state.
3. **Data:** Create unique test data per test (usually via API), isolate parallel workers, and clean up after the run.
4. **Infrastructure:** Check CI runner resources, adjust worker concurrency, or verify environment health before the suite runs.

If a flaky test takes time to fix, I **quarantine** it out of the main PR pipeline so it doesn't block developers, log a ticket, and bring it back only after it passes consistently across multiple runs."

---


### Quick Memory Hook: **A-S-D-I**
* **A** – Application
* **S** – Script
* **D** – Data
* **I** – Infrastructure


## Suppose you joined a team where stakeholders have lost trust in automation due to flakiness. What steps do you take to win that trust back?



### Interview-Ready Answer

"When stakeholders lose trust in automation, the worst thing you can do is promise 'we'll fix all 500 tests.' People don't care about test count—they care about **whether a red build means a real bug**.

Here is the step-by-step plan I follow to win that trust back:

**1. Stop the noise immediately (Quarantine & Shrink the Gate)**
* First, I check the CI history, tag all the flaky tests (like @flaky), and move them to a separate job so they stop blocking developer PRs."
* Then, I keep only a small set of 100% reliable, critical tests in the main pipeline. People trust 20 tests that are always accurate much more than 500 tests that fail randomly."


**2. Make reliability visible with honest metrics**
* I set up a simple weekly view tracking **Pass Rate**, **Flake Rate** (tests that failed on run 1 and passed on retry), and **Real Bugs Caught**.
* I treat flaky tests as first-class defects with a clear **SLA** (e.g., fix within 1 sprint or delete), with an owner and ticket linked to each quarantined test.

**3. Fix the root causes using Playwright best practices**
* I turn on `trace: 'on-first-retry'` in CI so every failure gives us DOM snapshots, screenshots, and network logs automatically.
* I clean up the biggest flakiness culprits in Playwright:
  * Replace hardcoded `waitForTimeout()` with **web-first assertions** (`await expect(locator).toBeVisible()`) that auto-retry.
  * Switch brittle CSS/XPath selectors to **user-facing locators** (`getByRole`, `getByLabel`, or `getByTestId`).
  * **Isolate test data** per test via API setup, reuse login via `storageState`, and mock unstable third-party services with `page.route()`.

**4. Prove stability before bringing tests back**
* A fixed test doesn't go straight back into the main gate. I run it locally and in CI with `--repeat-each=10` (or `20`) in parallel to prove it is genuinely stable before removing the `@flaky` tag.

**5. Communicate real wins**
* In sprint demos or release check-ins, I don't just say 'flakiness is down.' I show the drop in false alarms alongside **specific production bugs the suite caught before release**. Once developers see the suite saving them from real bugs without wasting their time, trust comes back naturally."

---


### Quick Memory Hook: **Q-M-F-P-C**
* **Q** – **Quarantine** flaky tests & shrink the CI gate to a 100% stable smoke suite
* **M** – **Measure** & share honest metrics (Pass Rate, Flake Rate, SLA)
* **F** – **Fix** root causes (Playwright traces, web-first assertions, isolated data, `page.route`)
* **P** – **Prove** stability (`--repeat-each`) before re-enabling
* **C** – **Communicate** real bugs caught to rebuild confidence




## How do you debug execution failures that happen in CI?

Since CI runs headless and we can't watch the browser live, I rely on CI logs and Playwright artifacts to debug failures instead of guessing.

Here is the step-by-step approach I follow:

Check the CI logs & HTML report: First, I see which test failed, the exact error message, and the expected vs. actual assertion result.
Inspect the artifacts (Screenshot & Trace Viewer): I look at the failure screenshot for quick context, then open Playwright Trace Viewer. It lets me step through the timeline to inspect DOM snapshots, console errors, and network API calls at the exact moment of failure.
Check retries: I check whether the test failed on every attempt (a consistent bug or broken locator) or passed on retry (a flaky test).
Rule out CI environment differences: If it only fails in CI and passes locally, I check for common CI differences—like headless viewport size, slower CPU/memory, missing environment variables, or unstable staging data.
Reproduce locally & fix: If needed, I reproduce it locally against the same environment (or inside the same Docker image) using --repeat-each or matching worker counts, fix the root cause, and rerun the suite to confirm.

To make sure we always have the right debugging data without slowing down CI or bloating storage, I configure Playwright to capture screenshots only on failure and traces on the first retry."



## If tests are passed locally and failed in CI then what do you do?


When a test passes locally but fails in CI, it’s usually because of environment differences—like OS/browser versions, fonts, screen resolution, or headless rendering.

Instead of just debugging after a CI failure, we prevent this problem by using the exact same official Playwright Docker image locally that our CI runner uses.

Here is our workflow:

Mirror the CI environment locally: Once a team member finishes writing or updating a test on their machine, they run it inside our local Docker container (using the same Playwright Docker image as CI). This acts as an exact mirror of the CI runner.
Debug visually inside Docker if needed: If we need to watch what’s happening inside the container, we run the tests in headed mode using xvfb (virtual display) or Playwright UI mode and view the live execution on our local machine via port forwarding.
High confidence before pushing: Because the OS, browser binaries, and dependencies are identical to CI, if the test passes in the local Docker mirror, it eliminates almost all environment-related failures and gives us very high confidence it will pass in CI.
If it still fails in CI: Since we’ve already ruled out OS/browser drift with Docker, we immediately know the issue is CI-specific—so we check CI secrets/env variables, network/firewall access, test data collisions, or CI runner CPU/memory throttling using the Playwright Trace Viewer."



## What kind of reporting do you use in your framework locally vs. in CI, and why?

I use different reporters locally and in CI because the goal is different in each place—locally I want fast feedback, while in CI I want shareable artifacts, pipeline integration, and trend tracking.

Locally (Speed & Quick Debugging):

list reporter: Shows clean, real-time test progress directly in my terminal.
html reporter (open: 'on-failure'): Automatically opens the interactive Playwright HTML report in my browser only if a test fails, so I can immediately inspect screenshots, errors, and traces without extra commands.

In CI (Visibility, Integration & History):

html reporter (open: 'never'): Generates the full interactive report and uploads it as a CI artifact so anyone on the team can download and inspect failures. (If we run sharded tests across multiple machines, I use the blob reporter and merge them into one single HTML report.)
junit XML reporter: Lets our CI tool (like GitHub Actions, Jenkins, or Azure DevOps) natively display pass/fail summaries and inline failure annotations directly on the Pull Request.
Historical reporting (Allure / ReportPortal / JSON): For long-term visibility, we push results to a dashboard to track pass rate, flake rate, and execution time trends over sprints, which stakeholders and leads care about."



## What is the test.step() API, and how does it improve test reporting and debugging?


"test.step() is a Playwright API that lets us group low-level browser or API actions into clear, human-readable business steps.

Instead of seeing a long, flat list of 30 click() and fill() actions in the report, we group them under meaningful labels like 'Login as Admin', 'Add item to cart', and 'Verify checkout'.

It helps in two main ways:

Better Reporting: In the HTML report or Allure report, each step appears as a collapsible section with its own execution time. Even non-technical stakeholders or developers can read the report and immediately understand what the test was doing.
Faster Debugging: When a test fails in CI, you don't have to dig through dozens of actions. You see the exact business phase that failed right away in the HTML report and Trace Viewer, and you can also spot if a specific step is becoming slow.

Best practice: I usually put test.step() inside high-level test flows or Page Object methods—not around every single click—so the report stays clean and easy to scan."

test('user can complete checkout', async ({ page }) => {
  await test.step('Login as standard user', async () => {
    await page.goto('/login');
    await page.getByLabel('Email').fill('user@example.com');
    await page.getByLabel('Password').fill('Password123');
    await page.getByRole('button', { name: 'Sign in' }).click();
  });

  await test.step('Add product to cart', async () => {
    await page.getByRole('button', { name: 'Add to cart' }).first().click();
  });

  await test.step('Verify order confirmation', async () => {
    await page.getByRole('button', { name: 'Checkout' }).click();
    await expect(page.getByText('Order confirmed')).toBeVisible();
  });
});


What it does: Groups low-level actions into business-readable steps.
Why it helps: Readable reports (collapsible steps + duration) + Faster debugging (pinpoints which business flow failed in HTML report & Trace Viewer).



## How do you implement logging in your framework?

In my Playwright framework, I keep logging simple and lightweight using built-in console.log(), console.warn(), and console.error()—because Playwright automatically captures console output in the test execution logs and CI output.

Here is how I organize it so it stays useful and doesn't clutter the logs:

Structured, meaningful logs: Instead of printing everything, I log key execution milestones—like the test data IDs created, environment info, or important business steps—and use console.warn() for non-blocking warnings and console.error() for actual failures.
Centralized API logging: Inside my reusable APIHelper class, I log the API request method, endpoint, response status code, and response body on failure so I don't have to repeat logging code in every test.
Failure handling with try-catch: For critical blocks where I need extra debugging context, I use try-catch to log the error name, message, and stack trace using console.error(), and then always rethrow the error so Playwright properly marks the test as failed.
No sensitive data: I make sure we never print passwords, auth tokens, or sensitive user data to the console.
Paired with Playwright's built-in tools: Because Playwright already gives us test.step(), HTML reports, screenshots, and Trace Viewer (which captures network and browser console logs automatically), lightweight console logging covers our day-to-day debugging well. If the framework ever scales to need log-file rotation or external log aggregation, we can easily swap in a library like Winston or Pino later."
