# Automation Strategy

## 1. How to Open in an Interview

> An Automation Strategy is a blueprint that defines **what** we automate, **how** we automate it, **which tools** we use, and **how** those tests run in our CI/CD pipeline. Its goal is to give fast, reliable feedback—not to blindly chase 100% automation.
>
> In the process, it comes right at the beginning, as part of (or alongside) the product-level Test Strategy—before development and sprint execution even start.

## 2. Where It Fits in the Process

Think of it as a 3-layer hierarchy:

1. **Test Strategy (Product Level):** Defines the overall quality approach (Functional, Performance, Security, Automation).
2. **Automation Strategy (Part of Test Strategy):** Zooms in on the automation rules—Test Pyramid, tools, CI/CD triggers, and maintenance.
3. **Test Plan (Sprint/Release Level):** Applies those rules to the current release—deciding which specific stories (like the new BNPL flow) get automated this sprint.

## 3. Key Components (Amazon Example)

### What to Automate (and What Not To)

Follow the **Test Pyramid**—automate stable, repetitive, high-risk flows (70% Unit, 20% API, 10% critical UI paths like Login → Cart → Checkout).

Do **not** automate rapidly changing UIs, one-time tests, or exploratory usability checks.

### Tool & Framework Selection

Choose tools that match the tech stack and team skills:
- Playwright/Selenium for Web UI.
- RestAssured for Payment/Cart APIs.
- Appium for iOS/Android.

### CI/CD Integration (When Tests Run)

Define clear triggers:
- Run Unit and Smoke/BVT tests on every code commit.
- Run API tests on every PR merge.
- Run full UI Regression nightly or before release.

### Test Data & Environment Handling

Use automated test data creation (like API seeding) and mocked third-party services (like the BNPL sandbox) so tests don't fail due to bad data or external downtime.

### Maintenance & Flakiness Control

Set rules for handling flaky tests (e.g., quarantine and fix flaky tests immediately) so the team actually trusts the automation results.

## 4. How Do You Come Up with an Automation Strategy?

Ideally, this is already defined inside the product-level **Test Strategy** under the Automation Approach component. If it isn't covered, I build it from scratch using these steps:

1. **Set the Test Pyramid**
   - Define a clear split—**70% Unit, 20% API, 10% UI**.
   - **Why:** UI tests are slow and flaky; pushing tests down to API and Unit gives faster, cheaper feedback.
   - **Example:** On Amazon, we heavily automate Cart and Payment APIs, and keep UI automation strictly for critical flows like Login → Add to Cart → Pay.

2. **Define What to Automate vs. Skip**
   - Automate stable, repetitive, high-risk flows; skip rapidly changing UIs or one-time features.
   - **Why:** Prevents wasting time maintaining brittle scripts.

3. **Select Tools & Framework**
   - Pick tools matching the app's tech stack and the team's coding skills.
   - **Why:** Ensures devs and QAs can both contribute and maintain it.

4. **Define CI/CD Triggers**
   - Decide when tests run—Unit & Smoke/BVT on every PR, API tests on merge, and full Regression nightly.
   - **Why:** Automation has no value if it sits on a local machine instead of catching bugs automatically.

5. **Plan Test Data & Maintenance**
   - Use API seeding for test data, mock unstable third-party services (like the BNPL sandbox), and quarantine flaky tests immediately.
   - **Why:** Keeps the pipeline fast and trustworthy.

## 5. How Do You Measure If Your Automation Strategy Is Working (ROI)?

I never measure ROI by “how many test cases we automated.” Instead, I measure real time saved and quality impact:

- **Manual Regression Time Saved:** Cutting a 2-day manual regression cycle down to 30 minutes in CI/CD before every release.
- **Test Data Creation Hours Saved:** Using automation scripts/APIs to generate complex test data (like test accounts, orders, or refunds), saving hours of tedious setup for the manual QA team.
- **Defects Caught Early:** Tracking how many regression bugs automation catches in Dev/Staging before they leak to production.
- **Faster Feedback to Dev Teams:** Developers know within 10–15 minutes of raising a PR if their code broke an existing flow, instead of waiting days for QA sign-off.

## 6. If Zero Defects Are Identified by Automation in the Last 3 Releases, How Will You Defend It?

> I would explain that the primary job of regression automation isn't to find new bugs—it's to act as a **safety net** that gives us the confidence to ship fast.
>
> First, zero defects is actually a good sign—it proves our core flows like Checkout and Payment are stable and developers aren't breaking existing features. Second, it still delivers massive ROI by saving days of manual regression every release, freeing up manual QAs to do deep exploratory testing on new features (like BNPL) where new bugs actually hide.
>
> However, I wouldn't just assume everything is perfect—I would also **audit the suite** to make sure our assertions aren't too weak, that we aren't running outdated tests, and that newly added high-risk features are properly covered.

## 7. In Sprint Planning, How Do You Decide Which Stories Go Into Automation vs. Manual Only?

During sprint planning, I filter every user story through two simple buckets:

### Automate (Add to Regression Suite)

- **High-risk / Revenue-critical flows:** Anything touching Checkout, Payment, or Order Creation.
- **Repetitive & Data-driven logic:** Stories with multiple input combinations, like BNPL EMI calculations, tax rules, or discount codes.
- **Stable APIs & Core Integrations:** Backend services that will be called in every future release.

### Keep Manual Only

- **One-time or temporary features:** Like a 3-day festival sale banner that will be deleted next week.
- **Rapidly changing UIs:** Features still undergoing heavy design tweaks.
- **Human-judgment areas:** Visual look-and-feel, usability/UX, and complex ad-hoc exploratory scenarios.

## 8. How Do You Choose the Right Automation Tool for a New Project?

I don't pick a tool just because it's popular—I evaluate four practical factors and run a quick **Proof of Concept (POC)**:

1. **Application Tech Stack:** Does it cleanly support our platform (Web, iOS/Android, APIs, iframes, shadow DOM)?
2. **Team's Coding Skills:** If the team already knows JavaScript/TypeScript, **Playwright** or **Cypress** is a natural fit; if they are a Java shop, **Selenium + RestAssured** makes more sense.
3. **CI/CD & Parallel Execution:** Can it run headless in parallel inside our CI/CD pipeline (GitHub Actions, Jenkins) with clean reporting?
4. **Cost & Community Support:** Open-source vs. licensing budget, plus active community support so we aren't stuck on dead-end issues.

Before committing, I run a **1-week POC** automating 2–3 of our hardest real-world flows (like a third-party payment redirect) to prove the tool actually works for our app.
