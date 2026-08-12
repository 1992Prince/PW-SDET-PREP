

# Automation QA Lead — Interview Q&A Guide

## 1. You are asked to automate a functionality that is not yet fully developed. How do you handle this?

**Strategy:**

- **Confirm Timelines** — Check with development team on release schedule; APIs are typically developed before UI
- **Shift-Left with API Automation** — If APIs are ready, focus on API layer while UI is under development; develop automation scripts covering CRUD operations for that service
- **Virtualize Dependencies** — Use tools like Mountebank to create stubs and mock responses for downstream systems or third-party integrations; write and validate tests against expected contract without being blocked
- **Collaborate on Locators** — Work with developers ahead of time to agree on stable, unique locators (e.g., data-testid attributes)
- **Iterative UI Automation** — Build automation scripts as individual UI parts are completed; keep scripts ready up to that specific point
- **Final Execution** — Once complete feature is deployed, plug in final UI elements and run full test suite

---

## 2. If a Test fails, what will be your next step?

**Strategy:**

Immediate action is **triage to determine root cause**: genuine application bug, environment/data issue, infrastructure issue, or flaky script.

**Categorization:**

- **Infrastructure Issue** — CI down, network timeout, dependency failure

  - Action: Escalate to infra team; work with them to fix; consolidate failure frequencies
- **Build Issue** — App not loading, slow performance

  - Action: Report to dev team to provide stable build
- **Script Issue** — Hard waits, outdated locators, application page updated without QA communication

  - Action: Fix automation code
- **Actual Defect** — Application bug (e.g., missing dropdown value, missing validation)

  - Action: Report as defect to dev team
- **Flaky Test** — Intermittent failure

  - Action: Re-execute (keep retries = 1); tag as flaky; fix flaky behavior

**Next Steps:**

- Find root cause by reading logs, reports, screenshots, tracefile to understand application state at failure point
- If flaky, implement retry logic or improve wait strategies
- If defect, create bug report with reproduction steps
- Update test case if assumptions changed
- Consolidate failure reason and RCA for reporting

---

## 3. If the application has minor changes, what would be your approach to modifying the Automation scripts?

**Strategy:**

**Assessment First:**

- Understand scope of changes (UI, flow logic, validations)
- Identify which automated tests are impacted
- Determine if changes are minor UI tweaks vs. flow changes

**Our framework follows Page Object Model:**

- **For minor locator changes** — Update respective classes with new locators only; re-run affected tests to verify
- **For flow changes** — Update test steps to match new flow (add/remove/reorder steps); add or remove assertions; re-run flows

---

## 4. How would you automate login functionality for a website?

**Step 1: Identify Login Elements**

- Username/email field locator
- Password field locator
- Login button locator
- Error message locators (for validation)

**Step 2: Write Test Steps**

1. Navigate to login page
2. Enter valid username
3. Enter valid password
4. Click login button
5. Verify successful login (check dashboard/home page)

**Step 3: Test Cases to Cover**

- Valid credentials → successful login
- Invalid credentials → error message
- Empty fields → validation error
- Forgot password flow
- Remember me functionality (if applicable)

**Step 4: Implementation Tips**

- Use Page Object Model for login page elements
- Store test credentials in config file (not hardcoded)
- Add explicit waits for page load after login

---

## 5. How would you automate a Test scenario where you need to check if an email is sent after a user registration?

**Challenge:**

- Email sending is asynchronous & external
- Can't directly verify email from UI automation

**My Approach:**

**Option 1: API-Level Verification (Preferred)**

- Use API to query email service or database
- Check if email record exists for registered user
- Verify email content, recipient, subject line
- Faster & more reliable than UI checks

**Option 2: Email Testing Service**

- Use Mailinator, Mailtrap, or similar service
- Generate temporary email during test
- Verify email received via API
- Retrieve email content & validate

**Best Practice:**

- Use API for email verification (faster, more reliable)
- Avoid UI-only email checks (they're flaky)
- Use test email addresses (test+timestamp@example.com)
- Verify email content & metadata, not just delivery

---

## 6. If there is a scenario that takes a long time to execute, would you prefer Manual Testing or Automation Testing? Why?

**Automate If:**

- Scenario executes regularly (every release/sprint)
- Long duration is due to multiple steps, not waiting for external processes
- Test is repeatable & stable
- ROI justifies automation effort
- Example: 10-step order-to-delivery flow

**Manual Test If:**

- Scenario is one-time or rarely executed
- Includes subjective checks (UX, visual validation)
- Involves external dependencies (payment gateway, third-party APIs)
- Example: Manual exploratory testing, user experience validation

**ROI Consideration:**

- Long execution = lots of manual time saved per release
- If executing 10+ times/year, automation ROI is strong
- Measure: Manual effort hours saved vs. automation development cost

**Example:**

- Manual full order flow: 30 mins per execution × 10 releases = 5 hours/year saved
- Automation development: 8 hours (one-time)
- Break-even: 2–3 releases
- **Decision: Automate**

---

## 7. How would you automate a scenario where you need to validate the contents of a downloaded file after clicking a button on a webpage?

**Strategy:**

Modern automation tools handle this natively.

**Playwright Approach:**

- Wait for `download` event concurrently with clicking the download button
- Use `download.saveAs()` method to store file in proper location
- Read file with appropriate parser:
  - `fs` module for text-based files
  - `papa parser` for CSV files
  - Other parsers as needed
- Perform validation on file content

---

## 8. How would you automate a scenario where you need to verify a specific colour, font, and position of an element on a webpage?

**Strategy:**

Playwright is primarily for functionality verification, but we can extend it for visual validation.

**Approaches:**

- **Get Computed CSS Properties** — Fetch computed styles from element and validate

  - In Playwright TypeScript: Use `locator.evaluate()` to access computed styles
- **Visual Regression Testing** — Use Playwright visual comparison approach

  - Capture baseline screenshots
  - Compare against current execution
  - Flag visual differences

---

## 9. How would you handle pop-up windows or alert boxes in your Automation script?

**For JavaScript Pop-ups (Alerts, Confirms, Prompts):**

- Use `page.waitForEvent('dialog')` to detect and handle alerts/confirms/prompts

**For Pop-up Windows:**

- Use `context.waitForEvent('page')` to handle new window/tab opens
- Switch context to new page as needed

---

## 10. How would you automate a scenario where you need to verify if a user is able to scroll down a webpage until the footer section is visible?

**Scroll Verification Strategy:**

**Step 1: Scroll to Element**

- Locate footer element
- Scroll page until footer is visible
- Verify footer is in viewport

**Method 1: Direct Scroll to Element**

```javascript
await page.locator('footer').scrollIntoViewIfNeeded();
```

**Method 2: Programmatic Scroll**

- Use `page.mouse.scroll(0, 500)` to scroll incrementally
- Continue scrolling until element is visible on webpage

---

## 11. You've been asked to automate a legacy application. What is your approach?

**Challenge:**

- Outdated tech stack, unstable UI, limited automation support
- No modern frameworks or APIs
- Fragile UI elements (weak locators)
- Difficult to maintain
- Mostly desktop-based applications

**My Approach:**

**Step 1: Assessment**

- Understand application tech stack & limitations
- Identify automatable vs. non-automatable flows
- Check if legacy app has UI automation tool support (UIA, Appium, etc.)
- Identify stable elements for locators
- If desktop: select appropriate tools (UIA for Windows, Appium for desktop, etc.)

**Step 2: Tool Selection**

- Use tools that support legacy tech (avoid tools requiring modern web standards)
- UIA for Windows desktop applications
- Appium for desktop/mobile applications
- Test tool compatibility before commitment

---

## 12. A script you wrote was working fine yesterday but is failing today. How do you troubleshoot?

**Step 1: Reproduce Failure**

- Run script again to confirm failure (not one-time flaky failure)
- Check if failure is consistent or intermittent
- Review error message & logs

**Step 2: Categorize Root Cause**

**Infrastructure Issue:**

- CI/build pipeline down
- Network connectivity problem
- Browser/driver compatibility issue
- Environment configuration changed
- Action: Escalate to infra team; run on local machine

**Build/Application Issue:**

- Application didn't deploy correctly
- New deployment introduced breaking changes
- API endpoint down
- Action: Check deployment logs; verify app is accessible

**Script Issue:**

- Locator changed (DOM updated)
- Timing issue (page takes longer to load)
- Hard wait expired
- Data dependency missing
- Action: Debug script; update locators; add explicit waits

**Test Data Issue:**

- Test data changed or expired
- User/account locked
- Action: Verify test data exists; reset if needed

**Step 3: Debug & Fix**

- Add logging to identify exact failure point
- Check browser console/network logs
- Verify page elements exist via browser dev tools
- Update locators or waits as needed

**Step 4: Validation**

- Fix & run test multiple times (ensure not flaky)
- Run on multiple environments if applicable
- Update script & commit changes
- Share findings with team

**Best Practices:**

- Keep test logs for historical debugging
- Monitor tests across environments
- Implement retry logic for transient issues
- Document changes & version control scripts
- Communicate changes to team immediately

---

## 13. Your Automation scripts are running slowly. How can you improve the speed?

**Identify Bottlenecks:**

- Open traceView for execution
- Find which steps in flow are taking more time
- Check API responses and logs with timing data

**Optimization Strategies:**

**1. Optimize Waits**

- Replace hard waits (sleep/fixed time) with explicit waits
- Use conditional waits: `waitForUrl()`, `waitForResponse()`, etc.
- Wait for actionable state, not just visibility

**2. Parallel Execution**

- Run tests in parallel on multiple CI agents
- Use test sharding (split tests across runners)

**3. Reduce Test Data Setup**

- Pre-create data via API instead of UI

**4. Optimize Locators**

- Use Playwright role-based locators instead of ID/CSS

**5. Browser Optimization**

- Disable images/CSS loading for speed
- Use headless mode for CI
- Close unused browser tabs/windows
- Minimize browser extensions in CI

**6. Code Optimization**

- Reuse page objects instead of recreating

---

## 14. Your Automation script is failing due to a change in the application. How do you handle this?

**Strategy:**

**Assessment First:**

- Understand scope of changes (UI, flow logic, validations)
- Identify which automated tests are impacted
- Determine if changes are minor UI tweaks vs. flow changes

**Next Steps:**

Our framework follows Page Object Model:

- **For minor locator changes** — Update respective classes with new locators only; re-run affected tests to verify
- **For flow changes** — Update test steps to match new flow (add/remove/reorder steps); add or remove assertions; re-run flows

---
