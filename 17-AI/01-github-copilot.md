# GitHub Copilot for SDETs — Interview Guide (Revision Mode)

---

## Part 1: Core Concepts

### What is GitHub Copilot?

GitHub Copilot is an AI-powered pair programmer that understands your code context and helps you write, review, debug, and refactor code faster.

**Key Capabilities:**

- Write code faster
- Review code for bugs
- Debug failing tests
- Refactor to follow standards
- Understand existing code

**Interview Answer:**

> "GitHub Copilot is an AI-powered pair programmer. Unlike generic ChatGPT, Copilot understands your specific project—your framework, your standards, your naming conventions. This is because we provide it context through instructions and files. For example, when I ask it to create a Playwright test, it doesn't just generate any test—it generates a test following our Page Object Model pattern, using our specific locator strategies like getByRole(), and following all our project standards."

---

## Part 2: Context for Copilot

### What is Context?

Context is the information Copilot needs to understand your project and generate relevant, project-specific answers instead of generic suggestions.

**Context tells Copilot:**

- What your codebase looks like
- What coding standards you follow
- What patterns your team uses
- How you write tests and page objects
- What tools and frameworks you use

**Real Impact:**

❌ **Without Context:**

- Copilot: "Create a test using any locator strategy"
- Result: Generic suggestion, might not match your framework

✅ **With Context:**

- Copilot: "Create a test using getByRole() locators, Page Object Model, with proper synchronization and assertions"
- Result: Test perfectly matches your project standards

---

### How Do We Provide Context to Copilot?

We provide context in **3 ways:**

#### 1. Manual Context — Attach Files for Current Task

**What:** Attach specific files directly in the chat

**Example Scenario:**

```
You: "Create a page object for this login page"
Attach: 
  - login.html (the page structure)
  - LoginPage.page.ts (existing page object example)
  - playwright.config.ts (config file)
```

Copilot reads these files and creates a new page object matching your existing patterns.

**Best For:**

- One-time tasks
- Debugging specific issues
- Learning how your code works

**How It Works:** You explicitly tell Copilot which files to look at for this specific task.

---

#### 2. Repository Instructions — Framework-Wide Rules

**What:** Create `.github/copilot-instructions.md` with your entire framework's standards

**Example Content:**

```markdown
# Copilot Instructions for Test Automation

- Use Playwright with TypeScript
- Follow Page Object Model pattern for all page objects
- Use camelCase for method and variable names
- Prefer getByRole() and getByTestId() over CSS selectors
- Never use page.waitForTimeout() — always use Playwright auto-waiting
- Every test must have at least one assertion
```

**Best For:**

- Framework-wide standards
- Rules that apply everywhere in your project

**How It Works:** Copilot automatically reads this file for EVERY request, no manual attachment needed. These rules apply to your entire project.

---

#### 3. Path-Specific Instructions — File-Type Specific Rules

**What:** Create `.github/instructions/*.md` files with specific rules for particular file types using `applyTo` pattern

**Example Scenario — You have different rules for different file types:**

**File:** `.github/instructions/page-objects.instructions.md`

```markdown
---
applyTo: "**/*.page.ts"
---

# Page Object Instructions

- Extend BasePage class
- Define locators as readonly fields in constructor
- Use getByRole() for locators (most stable)
- One page per file
- Use meaningful method names like login(), addToCart()
- Methods should return 'this' for chaining
```

**File:** `.github/instructions/spec.instructions.md`

```markdown
---
applyTo: "**/*.spec.ts"
---

# Test Specifications Instructions

- Use test() from @playwright/test
- Use describe() for grouping related tests
- NEVER use page.waitForTimeout() — it causes flakiness
- Every test must have at least one assertion
- Use expect() from Playwright
- Prefer semantic assertions like toBeVisible(), toHaveText()
```

**File:** `.github/instructions/api.instructions.md`

```markdown
---
applyTo: "**/*.api.spec.ts"
---

# API Test Instructions

- Extend BaseAPI class
- Check HTTP status code first in assertions
- Use data models for request and response bodies
- Test error scenarios (400, 401, 403, 500)
- Verify error messages are meaningful
```

**Best For:**

- Different rules for different file types
- Detailed, specific patterns for each file type
- Avoiding repetition — one file per file type

**How It Works:**

- `applyTo: "**/*.page.ts"` means: "Apply these rules only to files ending with .page.ts"
- `applyTo: "**/*.spec.ts"` means: "Apply these rules only to files ending with .spec.ts"
- Copilot automatically detects which rules apply based on file type
- No manual attachment needed — automatic

**Real Example Workflow:**

```
You: "Create a LoginPage.page.ts from this HTML"

Copilot does:
1. Reads .github/copilot-instructions.md (framework rules)
   → "Use Playwright, follow POM, camelCase naming"
2. Recognizes file is LoginPage.page.ts
3. Reads .github/instructions/page-objects.instructions.md automatically
   → "Extend BasePage, readonly fields, use getByRole()"
4. Combines both instructions
5. Generates code following ALL rules
```

---

### What is Context Window?

**Simple Definition:** Context window is the maximum amount of information Copilot can look at and understand all at once.

**What is a Token?**

A token is a small unit of text that Copilot uses to measure information. Think of it like word counting, but more precise:

- 1 token ≈ 4 characters
- 1 line of code ≈ 20 tokens
- 1 large file ≈ 1000 tokens
- 1 instruction file ≈ 500 tokens

**Example of Context Window Size:**

If Copilot has a **100K token context window**, it can hold:

```
10 large test files            = 10,000 tokens
5 page object files            = 5,000 tokens
Instructions files             = 2,000 tokens
Conversation history            = 3,000 tokens
Your current code to review     = 80,000 tokens
─────────────────────────────────────────────
Total used                      = 100,000 tokens (FULL)
```

**Why Context Window Matters:**

🔹 **Larger window = Copilot sees more of your project**

- With 100K tokens, Copilot can see 10 test files at once
- It understands your patterns across all files
- Better pattern understanding = Better suggestions

🔹 **Smaller window = Copilot sees less**

- Only sees 2-3 files at a time
- Might not understand your overall patterns
- Suggestions might be less consistent

**Real Analogy:**
A developer who reads 10 of your test files will understand your patterns much better than a developer who only reads 1 file. Copilot works the same way—larger context window = better understanding.

**In Practice with GitHub Copilot:**

- GitHub Copilot has 100K+ token context window
- Large enough to see your entire framework structure
- Can hold all instructions + multiple files + conversation history
- Sufficient to understand your project patterns clearly

**Interview Answer:**

> "Context window is the maximum amount of information Copilot can process at one time, measured in tokens. A token is roughly 4 characters. So if Copilot has a 100K token window, it can hold about 10 large test files plus instructions. This is important because the more of your project Copilot can see at once, the better it understands your patterns. For example, if Copilot sees 10 of your tests, it learns that you always use getByRole() for locators and structure tests with describe() blocks. This pattern understanding makes all its suggestions better and more consistent with your framework."

---

## Part 2: Instructions (Rules)

### Repository Instructions — Framework-Wide Standards

**What is it?**
Repository Instructions are the general rules for your entire project. They tell Copilot the overall standards and patterns your team follows everywhere. You create this file once and it applies to everything.

**Location:** `.github/copilot-instructions.md`

**Scope:** Entire project (applies to every request)

**Real Example Content:**

```markdown
# Copilot Instructions for Test Automation

- Use Playwright with TypeScript
- Follow Page Object Model pattern
- Use camelCase for method names (login, addToCart)
- Use PascalCase for class names (LoginPage, CheckoutPage)
- Prefer getByRole() and getByTestId() over CSS selectors
- Never use page.waitForTimeout() — always trust Playwright auto-waiting
- Use expect() from Playwright for assertions
- Every test must have at least one assertion
```

**How Copilot Uses It:**
When you ask Copilot to create a test, generate a page object, or fix code, Copilot automatically reads this file and knows "Oh, this team uses Playwright, follows POM, uses camelCase naming, prefers getByRole()". So every suggestion it makes will align with these standards.

**Interview Answer:**

> "Repository Instructions are the foundation of our Copilot setup. We create one `.github/copilot-instructions.md` file with all our framework standards—'use Playwright, follow Page Object Model, use camelCase naming, prefer getByRole() locators, never use hard waits'. This file applies to our entire project. Every time any developer asks Copilot to create code or review code, Copilot reads this file automatically and knows our standards. We don't need to mention these standards in every chat—they're baked in."

---

### Path-Specific Instructions — File-Type Specific Rules

**What is it?**
Path-Specific Instructions are detailed rules for PARTICULAR FILE TYPES. Instead of putting all rules in one big file, we split them by file type. Rules for page objects go in one file, rules for tests go in another, rules for API tests go in another. This keeps things organized and lets Copilot apply the right rules to the right files automatically.

**Location:** `.github/instructions/*.md` (multiple files, one per file type)

**Scope:** Only files matching the `applyTo` pattern

**How It Works — Real Example:**

Let's say we want different rules for different file types:

**File 1:** `.github/instructions/page-objects.instructions.md`

```markdown
---
applyTo: "**/*.page.ts"
---

# Page Object Instructions

These rules apply ONLY to files ending with .page.ts

## Class Structure
- Every page object must extend BasePage class
- One page object per page (one file = one page)
- Class name should be PascalCase (LoginPage, CheckoutPage)

## Locators Definition
- Define all locators as readonly fields in the class
- Initialize locators in the constructor
- Never create locators inside methods—this makes them recreated every time
- Use getByRole() when possible (most stable)
  Example: readonly emailInput = this.page.getByRole('textbox', { name: /email/i })
- Use getByTestId() for dynamic elements
- Avoid CSS selectors starting with nth-child()

## Methods
- Each method should do one thing (single responsibility)
- Method names should be clear verbs: login(), addToCart(), checkout()
- Methods should return 'this' to allow method chaining
- Use private methods (_helperMethod) for internal logic
```

**File 2:** `.github/instructions/spec.instructions.md`

```markdown
---
applyTo: "**/*.spec.ts"
---

# Test Specification Instructions

These rules apply ONLY to files ending with .spec.ts

## Test Structure
- Use test() from @playwright/test for creating tests
- Use describe() to group related tests
- Write meaningful test names, not "test 1", "test 2"
  Good: "should login successfully with valid credentials"
  Bad: "test login"

## Synchronization & Waits
- NEVER use page.waitForTimeout() — this is the #1 cause of flaky tests
- NEVER use hardcoded sleep times
- Trust Playwright's auto-waiting instead
- Use waitForURL() when you need to verify navigation
  Example: await page.waitForURL('/dashboard')
- Use waitForLoadState() only when necessary
  Example: await page.waitForLoadState('networkidle')

## Assertions
- Every test must have at least one assertion
- Use expect() from Playwright
- Prefer semantic assertions: toBeVisible(), toHaveText(), toHaveValue()
- Avoid checking generic properties like 'exists' or 'present'
  Good: expect(welcomeMsg).toBeVisible()
  Bad: expect(welcomeMsg).toBeTruthy()

## Page Objects
- Always import page objects at the top
- Use one page object per page
- Reuse methods from page objects instead of duplicating selectors
```

**File 3:** `.github/instructions/api.instructions.md`

```markdown
---
applyTo: "**/*.api.spec.ts"
---

# API Test Instructions

These rules apply ONLY to files ending with .api.spec.ts

## Base Setup
- All API tests must extend BaseAPI class
- Define endpoints in a separate APIClient class
- Use configuration file for base URL (never hardcode URLs)
- Handle authentication tokens centrally

## Building Requests
- Use request.get(), request.post(), request.put() from Playwright
- Include proper headers (Content-Type, Authorization)
- Use data models for request bodies (don't use plain objects)
- Use environment variables for sensitive data

## Validating Responses
- Always check HTTP status code FIRST
- Then validate response body structure
- Check response headers if needed
- Use expect() for all assertions

## Error Scenario Testing
- Test error responses (400, 401, 403, 500)
- Verify error messages are meaningful
- Check error response format is consistent
- Test edge cases like empty payloads, missing fields
```

**How Copilot Uses Path-Specific Instructions — Real Workflow:**

```
Scenario: You ask Copilot to create a LoginPage.page.ts file and
          in prompt you give htmlpage of Login page.

Step 1: Copilot reads .github/copilot-instructions.md
        → Learns: "use Playwright, POM, camelCase naming, getByRole()"

Step 2: Copilot recognizes the file is LoginPage.page.ts
        → File pattern matches "**/*.page.ts"

Step 3: Copilot reads .github/instructions/page-objects.instructions.md automatically
        → Learns: "extend BasePage, readonly fields, use getByRole(), one page per file"

Step 4: Copilot combines BOTH instruction sets
        → Knows all rules from both files

Step 5: Copilot generates LoginPage.page.ts
        → Code follows Repository Instructions + Path-Specific Instructions
```

**Key Benefit:** No manual attachment needed. Copilot figures out which instructions apply based on the file type.

**Interview Answer:**

> "Path-Specific Instructions are for detailed rules specific to file types. We create separate files for different file types—page-objects.instructions.md for page objects, spec.instructions.md for tests, api.instructions.md for API tests. Each file has an `applyTo` pattern like `applyTo: '**/*.page.ts'` which tells Copilot 'apply these rules only to files ending with .page.ts'.
>
> Here's why this is powerful: When I ask Copilot to create a LoginPage.page.ts, it doesn't just read the generic Repository Instructions. It also automatically reads page-objects.instructions.md because the file pattern matches. So it knows that page objects must extend BasePage, that locators should be readonly fields, and that we prefer getByRole(). All this happens automatically without me manually attaching the instructions file.
>
> This is much better than putting all rules in one massive file. It keeps things organized and ensures every file type gets the right, specific guidance."

---

### Repository vs Path-Specific Instructions

| Aspect                   | Repository Instructions                     | Path-Specific Instructions                                                            |
| ------------------------ | ------------------------------------------- | ------------------------------------------------------------------------------------- |
| **File**           | `.github/copilot-instructions.md`         | `.github/instructions/page-objects.instructions.md`, `spec.instructions.md`, etc. |
| **Scope**          | Entire project                              | Only matching file types (via`applyTo`)                                             |
| **Applies To**     | Every request, always                       | When file pattern matches                                                             |
| **Content Type**   | Broad framework standards                   | Detailed patterns for specific file type                                              |
| **Example**        | "Use Playwright, follow POM, use camelCase" | "Extend BasePage, readonly fields, use getByRole()"                                   |
| **How Many Files** | One file                                    | Multiple files (one per file type)                                                    |

---

## Part 3: Working Modes

### Overview of All Modes

| Mode                   | Purpose                            | How It Works                                            | When to Use                                      |
| ---------------------- | ---------------------------------- | ------------------------------------------------------- | ------------------------------------------------ |
| **Ask**          | Get quick answers/explanations     | You ask question, Copilot answers                       | Quick questions about code                       |
| **Plan**         | Get detailed plan before execution | You describe task, Copilot creates plan, you approve    | Big tasks needing approval                       |
| **Agent**        | Autonomous end-to-end execution    | You give task, Agent creates internal plan and executes | Repetitive work, code review                     |
| **Custom Agent** | Specialized agent for common tasks | Pre-configured, team uses repeatedly                    | Very frequent tasks (every PR, every flaky test) |

---

### ASK Mode — Quick Questions & Explanations

**What is it?**
Ask Mode is for quick, one-time questions where you need Copilot to explain something or give you suggestions. You attach a file, ask a question, and Copilot gives you an answer. It's simple and direct.

**When to Use:**

- You have a quick question about code
- You want to understand why something is failing
- You need suggestions for improvement
- You're stuck on an error and need hints
- You just add a specific file in copilot chat and ask question related to that like log file or report etc.

**How It Works:**

```
Step 1: Attach relevant files (your test, page object, error log)
Step 2: Ask your question
Step 3: Copilot reads files and context (instructions)
Step 4: Copilot gives you an answer/explanation/suggestion
Step 5: You decide what to do with the answer
```

**Real Examples:**

**Example 1 — Explain Code:**

```
You: "Explain this test and what it does"
Attach: login.spec.ts

Copilot Response:
"This test does the following:
1. Navigates to the login page
2. Fills email input with test@test.com
3. Fills password input
4. Clicks the login button
5. Waits for navigation to dashboard
6. Asserts that welcome message is visible
7. Asserts that user name appears in header"
```

**Example 2 — Debug Failure:**

```
You: "Why is this test failing? Error: Element not found"
Attach: payment.spec.ts + error-log.txt

Copilot Response:
"The error shows that the selector '[id=creditCard]' doesn't exist.

Looking at your code, you're using an ID selector which is fragile.

Options to fix:
1. Check if the selector changed in the new version of the app
2. Replace ID selector with getByRole() or getByTestId()
3. Add a wait before clicking to ensure element is rendered

Recommended fix: Use getByTestId('credit-card-input') instead
because I see you use data-testid attributes throughout your tests."
```

**Example 3 — Optimize Code:**

```
You: "How can I optimize this page object for performance?"
Attach: checkout.page.ts

Copilot Response:
"I see an issue: You're creating locators inside methods every time they're called.

Current code:
async selectShippingOption() {
  const option = this.page.getByRole('radio', { name: 'Express' });
  await option.click();
}

Problem: Every time selectShippingOption() is called, the locator is recreated.

Better approach: Define locators as readonly fields once in constructor:

readonly expressShipping = this.page.getByRole('radio', { name: 'Express' });

async selectShippingOption() {
  await this.expressShipping.click();
}

Benefit: Locators are created only once, not recreated every time. Faster execution, less memory usage."
```

**Advantages of Ask Mode:**
✅ Very fast — Get answer in seconds
✅ Easy to use — No setup needed
✅ Contextual — Copilot reads your actual code
✅ Flexible — Any question about code

**Disadvantages of Ask Mode:**
❌ Not autonomous — You still need to decide and implement the fix
❌ Not for large tasks — Only for small questions
❌ You do the work — Copilot doesn't generate or fix code automatically

**Interview Answer:**

> "Ask Mode is for quick questions. If I ask 'Why is this test failing?' or 'How do I optimize this page object?', I attach the relevant files, ask the question, and Copilot gives me an explanation. It's fast and contextual, but I'm still doing the thinking and fixing. It's like asking a colleague for help—they give you advice, but you implement it."

---

### PLAN Mode — Analyze & Get Approval Before Execution

**What is it?**
Plan Mode is for big tasks where you want Copilot to analyze everything, create a detailed plan with phases and timelines, and wait for your approval before doing anything. It's about getting a roadmap before you start.

**When to Use:**

- Large migrations (Selenium → Playwright)
- Restructuring the entire test framework
- Adding new testing paradigms
- Planning complex refactoring
- Migrating from one tool to another

**How It Works:**

```
Step 1: Describe your big task in detail
Step 2: Attach all relevant files (existing tests, configs, docs)
Step 3: Ask Copilot to plan (not execute yet)
Step 4: Copilot analyzes everything
Step 5: Copilot creates detailed plan with phases, effort, risks
Step 6: You review the plan
Step 7: You ask questions or suggest changes
Step 8: Once approved, execution starts (manually or via Agent)
```

**Real Example — Migrate 500 Selenium Tests to Playwright:**

**You Ask:**

```
"I have 500 Selenium tests written in Java using TestNG.
They use Page Objects, Selenium WebDriver, and WebDriverWait.
I want to migrate to Playwright TypeScript.

Plan the migration before we start.
Estimate effort and identify risks."

Attach:
- selenium-tests/ folder (all test files)
- page-objects/ (existing page objects)
- selenium.conf.js (current config)
- pom.xml
```

**Copilot's Detailed Plan:**

```markdown
# Selenium → Playwright Migration Plan

## Current State Analysis
- 500 tests in Java
- Page Objects pattern used
- Tests use WebDriverWait for synchronization
- TestNG framework
- Configuration in pom.xml and selenium.conf.js

## Phase 1: Preparation (Days 1-2, ~16 hours)
- Analyze all 500 tests
- Identify patterns and groupings
- Create Playwright TypeScript project setup
- Set up configuration files

## Phase 2: Create Migration Templates (Days 3-4, ~24 hours)
- Convert 20 sample tests (pilot)
- Create reusable page object templates
- Create test templates
- Create utility helper templates
- Document migration patterns

## Phase 3: Bulk Conversion (Days 5-12, ~80 hours)
- Convert all page objects (Java → TypeScript)
  * Old: driver.findElement(By.id("email"))
  * New: page.getByRole('textbox', { name: /email/i })
  
- Convert all tests
  * Old: @Test methods with TestNG
  * New: test() blocks with Playwright
  
  * Old: WebDriverWait for synchronization
  * New: Playwright auto-waiting with expect()
  
  * Old: setUp/tearDown methods
  * New: beforeEach/afterEach hooks

- Convert utilities and helpers

## Phase 4: Testing & Validation (Days 13-18, ~40 hours)
- Run all 500 tests in Playwright
- Identify flaky tests
- Fix synchronization issues
- Performance comparison

## Phase 5: Cleanup (Days 19-20, ~16 hours)
- Remove old Selenium code
- Update CI/CD pipelines
- Update documentation
- Archive old tests

## Effort Estimate
- Manual approach: 500 tests × 15 min/test = 125 hours (~6 weeks with team)
- With templates & automation: ~176 hours total (~2-3 weeks with 2-3 developers)
- Time saved by using templates: ~50%

## Critical Risks
1. **Flaky tests post-migration** — Tests might fail differently in Playwright
   Mitigation: Run tests in CI before removing Selenium code
   
2. **Performance regression** — Playwright might be slower/faster
   Mitigation: Compare performance metrics before and after
   
3. **Unforeseen Selenium logic** — Some tests might have complex Selenium-specific code
   Mitigation: Review complex tests before migration

4. **Team learning curve** — Team needs to learn Playwright
   Mitigation: Training session, pair programming during pilot

## Recommendations
1. Start with pilot of 20 tests (different types)
2. Create templates from pilot learnings
3. Batch convert remaining tests using templates
4. Run full test suite in parallel (Selenium + Playwright) for validation
5. Deploy Playwright tests to CI gradually
6. Keep Selenium tests as fallback for 1 week

## Success Criteria
- All 500 tests converted
- All tests passing in Playwright
- No increase in execution time
- No regression in test coverage
- Team comfortable with new framework
```

**Advantages of Plan Mode:**
✅ Avoid going down wrong path
✅ Get realistic effort estimates
✅ Identify risks upfront
✅ Better team coordination
✅ Smoother execution

**Disadvantages of Plan Mode:**
❌ Takes time to create plan
❌ Plan might change during execution
❌ Requires approval before execution

**Interview Answer:**

> "Plan Mode is for big tasks. Instead of jumping in, I ask Copilot to analyze everything and create a plan first. For example, if we're migrating 500 Selenium tests to Playwright, I attach all the tests and ask Copilot to plan it. Copilot breaks it down into phases, gives effort estimates, identifies risks, and recommends an approach. Then I review the plan, discuss it with the team, and only then we execute. It prevents wasted effort and ensures we're heading the right direction."

---

### AGENT Mode — Autonomous End-to-End Execution

**What is it?**
Agent Mode is fully autonomous. You give Copilot a task, and it creates an internal plan, executes the task using available tools, and delivers results. You don't need to see the plan—the agent handles everything autonomously.

**When to Use:**

- Code review (against standards)
- Test generation from requirements
- Bug fixes and refactoring
- Flaky test fixes
- General automation tasks

**How It Works:**

```
Step 1: You give Copilot a task
        "Review all tests for flaky patterns and suggest fixes"
      
Step 2: Agent reads your code + instructions automatically
        (Repository instructions, path-specific instructions)
      
Step 3: Agent creates an internal plan
        (You don't see this—it's internal)
      
Step 4: Agent executes the plan using available tools
        (Reads files, analyzes patterns, generates suggestions)
      
Step 5: Agent delivers results
        "Found 15 flaky patterns in 8 tests. Here are the fixes..."
      
Step 6: You review results and approve/modify changes
```

**Real Example — Agent Reviews All Tests:**

**You Give Task:**

```
Task: "Review all our tests in tests/ folder for best practices.
      Check for flaky patterns, hard waits, missing assertions.
      Provide fixes for violations."
```

**Agent Does (Internally, You Don't See):**

1. Reads Repository Instructions (framework rules)
2. Reads Path-Specific Instructions for .spec.ts files
3. Creates internal plan (scan all files, check patterns, identify violations)
4. Executes plan:
   - Analyzes 50 test files
   - Identifies hard waits (page.waitForTimeout)
   - Finds missing assertions
   - Detects flaky patterns
   - Groups issues by severity

**Agent Delivers Results:**

```markdown
# Test Review Results

## Critical Issues (15 files)
- Hard waits found in:
  - payment.spec.ts (line 45)
  - checkout.spec.ts (line 67)
  - order.spec.ts (line 89)
  
Fix: Replace page.waitForTimeout(1000) with explicit waits
  await page.waitForURL('/confirmation')

## High Priority (8 files)
- Missing assertions:
  - login.spec.ts (line 23) — No assertion for logged-in state
  - profile.spec.ts (line 56) — No assertion for saved profile

Fix: Add expect() assertions

## Medium Priority (3 files)
- Race conditions detected
- Selector stability issues

## Recommendations
- Fix all critical issues before next deployment
- Schedule medium priority fixes for next sprint
```

**What Agent Needs to Work:**

1. **Your code files** (tests, page objects, utilities)
2. **Instructions** (Repository + Path-Specific)
3. **Available tools** (file readers, analyzers, formatters)

**Key Point:** Agent creates its own plan internally and doesn't need your approval for each step. It just executes.

**Advantages of Agent Mode:**
✅ Fully autonomous end-to-end execution
✅ Handles large tasks automatically
✅ Consistent results across codebase
✅ Very fast for repetitive work
✅ No need to see internal plan

**Disadvantages of Agent Mode:**
❌ User must still review important changes
❌ Might miss edge cases
❌ Less control over execution path

**Interview Answer:**

> "Agent Mode is fully autonomous. You give it a task like 'review all tests for best practices and fix violations', and it handles everything. The agent reads your code, understands your standards through instructions, creates an internal plan automatically, and executes it using available tools. Unlike Plan Mode where you see and approve the plan, Agent creates the plan internally and just executes. You only see the final results. It's perfect for large tasks like code reviews across 50 tests or fixing flaky patterns across your whole suite. You give the task, the agent delivers results, and you review them."

---

### CUSTOM AGENT — Pre-Configured Agents for Frequent Tasks

**What is it?**
Custom Agents are pre-configured, specialized agents for tasks your team does VERY FREQUENTLY. Instead of using generic Agent Mode every time and describing the task, you create the agent once and the whole team uses it repeatedly. It's like having a dedicated specialist for that task.

**When to Use:**
Tasks your team does constantly:

- Code Review (every PR)
- RCA — Root Cause Analysis (every flaky test)
- Test Generation (new feature development)
- Framework Migration (framework upgrades)

**Location:** `.github/agents/*.agent.md`

**How It Differs from Standard Agent Mode:**

**Standard Agent Mode:**

- You use it ad-hoc
- You describe the task each time
- General-purpose
- Configured per request

**Custom Agent:**

- Permanent, team-wide
- Pre-configured once, team uses repeatedly
- Task-specific and specialized
- Same workflow every time

**Example Custom Agents in an SDET Team:**

**1. Code Review Agent**

```
Purpose: Review Playwright tests against framework standards
Pre-configured with:
- Code Review Instructions
- Code Review Skill (7-step process)
- Available tools (file readers, formatters)
- Model: Opus (for deep analysis)

When team uses it:
- Every PR gets reviewed by Code Review Agent
- Consistent quality checks every time
- Catches violations automatically
```

**2. RCA Agent (Root Cause Analysis)**

```
Purpose: Analyze why a test failed and suggest fixes
Pre-configured with:
- RCA Instructions
- RCA Skill (5-step debugging workflow)
- Available tools (log parsers, test analyzers)
- Model: Opus

When team uses it:
- Test fails → Select RCA Agent
- Agent analyzes logs and code
- Agent suggests root cause and fix
```

**3. Migration Agent**

```
Purpose: Convert Selenium tests to Playwright
Pre-configured with:
- Migration Instructions
- Migration Skill (4-phase migration process)
- Available tools (code converters, file generators)
- Model: Opus

When team uses it:
- Need to migrate old tests → Select Migration Agent
- Agent handles conversion automatically
```

**How Team Uses Custom Agent:**

```
Scenario: Code Review on Every PR

Step 1: Developer creates PR with new tests
Step 2: Team opens Copilot
Step 3: Team selects "Code Review Agent" (not generic Agent)
Step 4: Team gives it the PR files (new tests)
Step 5: Agent executes its pre-configured Code Review workflow
Step 6: Agent reports findings and suggests fixes
Step 7: Team reviews and approves/modifies
```

**What's Inside a Custom Agent?**

```markdown
# Code Review Agent Configuration

## Name
Playwright Code Review Agent

## Description
Specialized agent for reviewing Playwright test code against our framework standards.

## Model to Use
Claude Opus (most capable for deep analysis)

## Instructions to Follow
- Follow code-review.instructions.md
- Follow Repository instructions
- Follow Path-Specific instructions for .spec.ts

## Skill to Use
- Code Review Skill (7-step review process)

## Available Tools
- File reader (read test code)
- Code formatter (format suggestions)
- Diff viewer (show before/after)

## Behavior
- Review systematically through all 7 steps
- Categorize findings by severity
- Provide code examples for fixes
- Explain why each fix is recommended
```

**Key Benefit:**
Team doesn't need to reconfigure the agent every time. The agent is already optimized for code review. Everyone uses the same agent for consistent results.

**Interview Answer:**

> "Custom Agents are for tasks we do VERY frequently. Instead of using generic Agent Mode every time, we create specialized agents that our team uses repeatedly. For example, we created a Code Review Agent that's pre-configured with our code review standards, tools, and workflow. Now, instead of manually describing 'review this test for violations, check for hard waits, etc.', any team member just selects 'Code Review Agent' and gives it a test file. The agent knows exactly what to do because we configured it once. It's the difference between hiring a general freelancer every time versus having a dedicated specialist on your team."

---

## Part 4: Skills — Specialized Workflows

### What is a Skill?

**Simple Definition:**
A Skill is a detailed, step-by-step workflow for performing a complex task. It's like a recipe or a standard operating procedure that tells Copilot exactly HOW to do something.

**Real World Analogy:**

- Instructions = "Make sure food is fresh"
- Skill = "Here are the 10 steps to make lasagna: get noodles, make sauce, layer sauce-noodles-cheese, bake at 350°F..."

Instructions are rules; Skills are processes.

**Purpose of Skills:**
Skills enable agents and Copilot to perform complex tasks consistently and thoroughly, following a standardized workflow every time.

**Examples of Skills:**

1. **Code Review Skill** — Step-by-step process for reviewing tests
2. **RCA Skill** — Step-by-step process for diagnosing failed tests
3. **Migration Skill** — Step-by-step process for migrating tests

---

### Instructions vs Skills — The Key Difference

This is CRITICAL to understand for interviews.

**Instructions = RULES ("What standards to follow")**

Instructions tell Copilot what standards and rules to follow. They're about enforcement and consistency.

Examples:

- "Never use page.waitForTimeout()"
- "Use Page Object Model"
- "Prefer getByRole() over CSS selectors"
- "Every test must have at least one assertion"

Instructions are enforced everywhere in the code.

**Skills = WORKFLOWS ("How to perform a task")**

Skills tell Copilot the step-by-step process for completing a complex task. They're about capability and execution.

Examples:

- Code Review Skill: "Here are 7 steps to review a test"
- RCA Skill: "Here are 5 steps to diagnose a failed test"
- Migration Skill: "Here are 4 phases to migrate tests from Selenium to Playwright"

Skills are used when a task is relevant.

**Real Comparison:**

```
INSTRUCTION:
"Never use page.waitForTimeout() — it causes flaky tests"

This is a rule. Every test should follow it.

SKILL:
"Code Review Skill — 7 Steps to Review a Test"
1. Analyze locators for stability
2. Check for hard waits (including page.waitForTimeout)
3. Verify assertions exist
4. Check Page Object Model compliance
5. Identify flaky patterns
6. Assign severity levels
7. Suggest fixes with code examples

This is a process. Use it when you need to review a test.
```

**Interview Answer:**

> "Instructions and Skills are different things. Instructions are rules that apply everywhere—'never use hard waits, follow POM, prefer getByRole()'. These are standards every test should follow. Skills are workflows for complex tasks—like 'Code Review Skill' which is a 7-step process: analyze locators, check synchronization, check assertions, check POM, identify flaky patterns, give severity, and suggest fixes. You use a Skill when you need to perform that specific task, but Instructions apply all the time. Think of it this way: Instructions say 'what we expect', Skills say 'how to accomplish a task'."

---

### Skill Location & File Structure

Skills are stored in `.github/skills/` directory.

**Folder Structure:**

```
.github/
└── skills/
    ├── playwright-code-review/
    │   ├── SKILL.md           # Main skill definition
    │   ├── examples.md        # Example outputs
    │   └── checklist.md       # Review checklist
    │
    ├── test-rca/
    │   ├── SKILL.md
    │   ├── examples.md
    │   └── diagnostic-tools.md
    │
    └── selenium-to-playwright/
        ├── SKILL.md
        ├── templates.md       # Code templates
        └── patterns.md        # Common patterns
```

Each Skill is a folder containing:

- **SKILL.md** — The step-by-step process
- **examples.md** — Example issues and fixes
- **Supporting files** — Checklists, templates, tools

---

### Real Example: Code Review Skill

**File:** `.github/skills/playwright-code-review/SKILL.md`

```markdown
# Playwright Code Review Skill

## Purpose
Comprehensive code review of Playwright tests against framework standards.

## When to Use
When reviewing test code for quality and compliance with standards.

## Step 1: Analyze Locators
Check if locators are stable and follow best practices.

What to check:
- Is getByRole() used? (most stable)
- Is getByTestId() used for dynamic elements?
- Are CSS selectors using nth-child()? (bad)
- Are hardcoded IDs used? (bad, should use data-testid)
- Are selectors likely to break with UI changes?

Example findings:
✗ BAD: page.locator('#submitBtn') — hardcoded ID
✓ GOOD: page.getByRole('button', { name: /submit/i })

## Step 2: Check Synchronization & Waits
Verify no hard waits and proper Playwright auto-waiting.

What to check:
- Is page.waitForTimeout() used? (VIOLATION — #1 cause of flakiness)
- Are arbitrary sleeps used? (sleep(1000))
- Is waitForURL() used for navigation?
- Are explicit waits used when necessary?
- Does the test trust Playwright auto-waiting?

Example findings:
✗ BAD: await page.click('#login');
       await page.waitForTimeout(2000);
     
✓ GOOD: await page.click('#login');
        await page.waitForURL('/dashboard');

## Step 3: Check Assertions
Verify tests have meaningful assertions.

What to check:
- Does test have at least one assertion?
- Are assertions semantic (toBeVisible, toHaveText)?
- Are assertions specific and meaningful?
- Are generic checks like toBeTruthy() avoided?

Example findings:
✗ BAD: expect(element).toBeTruthy()
✓ GOOD: expect(welcomeMsg).toHaveText('Welcome, John')

## Step 4: Check Page Object Model
Verify proper Page Object Model usage.

What to check:
- Does test import page objects?
- Are page objects reused properly?
- Is logic duplicated in multiple tests?
- Are page objects properly structured?
- Do page objects have clear method names?

Example findings:
✗ BAD: Every test creates its own locators
✓ GOOD: Test imports LoginPage, calls loginPage.login()

## Step 5: Identify Flaky Patterns
Look for patterns that cause intermittent failures.

What to check:
- Race conditions (clicking before element is ready)
- Network timing issues (API not completed)
- Missing waits for dynamic content
- Timing-dependent selectors
- Order-dependent test steps

Common patterns:
- page.click() without waiting for element
- Checking elements that haven't loaded yet
- Tests that depend on other tests running first

## Step 6: Assign Severity
Categorize findings by impact.

Severity levels:
- **Critical** — Breaks tests, must fix before merge
  Example: test.only() left in code, hard wait causing flakiness
  
- **High** — Maintenance nightmare, fix soon
  Example: hardcoded IDs, duplicate page objects
  
- **Medium** — Code quality, fix in next sprint
  Example: Generic assertions, unclear test names
  
- **Low** — Nice-to-have improvements
  Example: Comment documentation, minor refactoring

## Step 7: Suggest Fixes
Provide corrected code with explanations.

For each finding:
1. Show the problematic code
2. Explain why it's a problem
3. Show the corrected code
4. Explain why the fix is better
5. Link to relevant standards/examples

Example:
Problem: page.waitForTimeout(1000) — flaky

Why: Hard wait is timing-dependent. On slow servers, 1000ms isn't enough. On fast servers, waiting wastes time.

Fix: Use explicit wait
await page.waitForURL('/dashboard', { timeout: 5000 });

Why better: Waits for actual event (navigation) instead of arbitrary time. Timeout is explicit and adjustable.

## Review Checklist
- [ ] All locators analyzed
- [ ] All waits checked
- [ ] All assertions verified
- [ ] POM compliance checked
- [ ] Flaky patterns identified
- [ ] Severity assigned to all findings
- [ ] Fixes provided with explanations
```

---

### How Custom Agents Leverage Skills

**Relationship:**

```
Custom Agent (e.g., Code Review Agent)
    ↓
    Loads & Uses
    ↓
Skill (e.g., Code Review Skill with 7 steps)
    ↓
    Executes
    ↓
Complete task systematically following the Skill workflow
```

**Real Workflow:**

```
Scenario: Team selects Code Review Agent to review 5 tests

Step 1: Team selects "Code Review Agent"
Step 2: Team provides test files
Step 3: Agent loads Code Review Skill
Step 4: Agent executes Step 1: Analyze Locators
        → Checks all 5 tests' locators
Step 5: Agent executes Step 2: Check Synchronization
        → Checks all hard waits in all 5 tests
Step 6: Agent executes Step 3: Check Assertions
        → Verifies all tests have assertions
Step 7: Agent executes Step 4: Check POM
        → Verifies page objects are used properly
Step 8: Agent executes Step 5: Identify Flaky Patterns
        → Identifies timing issues
Step 9: Agent executes Step 6: Assign Severity
        → Categorizes all findings
Step 10: Agent executes Step 7: Suggest Fixes
         → Provides corrected code
Step 11: Agent delivers complete review report
```

**Why This is Powerful:**

- ✅ Systematic — Same 7 steps every time, nothing missed
- ✅ Consistent — Every test reviewed the same way
- ✅ Detailed — All findings are categorized and fixed
- ✅ Reusable — Same Skill used by Code Review Agent repeatedly
- ✅ Shareable — Other agents can use the same Skill

**Interview Answer:**

> "Skills are step-by-step workflows for complex tasks. The Code Review Skill has 7 steps: analyze locators, check synchronization, check assertions, check POM, identify flaky patterns, assign severity, and suggest fixes. When the Code Review Agent reviews tests, it uses this Skill and executes all 7 steps systematically. This ensures every test is reviewed the same way, nothing is missed, and findings are always categorized consistently. The Skill defines the process; the Agent executes it."

---

## Part 5: How Copilot Reads Instructions Automatically

### The Magic of Automatic Instruction Reading

Here's one of the most powerful features of Copilot: **You don't need to manually attach instructions files**. Copilot figures out which instructions apply based on your project structure and automatically reads them.

**Real Scenario with Full Explanation:**

You ask Copilot:

```
"Create a LoginPage.page.ts from this HTML structure.
Use our framework patterns."

Attach: login.html (the page HTML)
```

**What Copilot Does Automatically (Behind the Scenes):**

**Step 1: Discovers Project Structure**
Copilot looks in your `.github/` folder and finds:

- `.github/copilot-instructions.md` ← Repository Instructions exist
- `.github/instructions/` ← Path-Specific Instructions folder exists

**Step 2: Reads Repository Instructions**
Copilot reads `.github/copilot-instructions.md` automatically:

```
- Use Playwright with TypeScript
- Follow Page Object Model pattern
- Use camelCase for method names
- Use PascalCase for class names
- Prefer getByRole() and getByTestId()
```

Now Copilot knows: "This team uses Playwright, POM, camelCase/PascalCase naming, and prefers getByRole()."

**Step 3: Recognizes File Type**
Copilot notices you're creating a `.page.ts` file.

It checks: "Does this file type match any path-specific instructions?"

Answer: YES! There's a `page-objects.instructions.md` with `applyTo: "**/*.page.ts"`

**Step 4: Reads Path-Specific Instructions**
Copilot automatically reads `.github/instructions/page-objects.instructions.md`:

```
- Extend BasePage class
- Define locators as readonly fields
- Use getByRole() for locators
- One page per file
- Use meaningful method names
```

Now Copilot knows: "This team has specific patterns for page objects."

**Step 5: Combines Instructions**
Copilot now has BOTH sets of instructions:

- Repository Instructions (framework-wide)
- Path-Specific Instructions (for .page.ts files)

**Step 6: Generates Code Following ALL Rules**
Copilot creates LoginPage.page.ts:

```typescript
import { Page } from '@playwright/test';
import BasePage from './BasePage';  // ← Extends BasePage (Path-Specific rule)

export default class LoginPage extends BasePage {  // ← PascalCase (Repository rule)
  readonly emailInput = this.page.getByRole('textbox', { name: /email/i });  // ← readonly + getByRole() (Path-Specific)
  readonly submitButton = this.page.getByRole('button', { name: /login/i });  // ← getByRole() (Repository)

  async login(email: string, password: string) {  // ← camelCase method name (Repository)
    await this.emailInput.fill(email);
    await this.submitButton.click();
    await this.page.waitForURL('/dashboard');  // ← Proper sync (Instructions rule)
    return this;  // ← Method chaining (Path-Specific)
  }

  async isLoggedIn() {
    return this.page.url().includes('/dashboard');
  }
}
```

**Key Point:**

- ✅ You didn't manually attach `.github/copilot-instructions.md`
- ✅ You didn't manually attach `.github/instructions/page-objects.instructions.md`
- ✅ Copilot found and read both automatically
- ✅ Generated code following ALL rules from both files

---

### Another Real Example: When Creating a Test File

**You ask:**

```
"Create a login.spec.ts test for our LoginPage"
```

**What Copilot Does Automatically:**

**Step 1:** Finds and reads `.github/copilot-instructions.md` (Repository)

- "Use Playwright, POM pattern, camelCase naming"

**Step 2:** Recognizes it's a `.spec.ts` file

**Step 3:** Finds and reads `.github/instructions/spec.instructions.md` (Path-Specific)

- "Never use hard waits, every test must have assertions, use describe() for grouping"

**Step 4:** Combines both and generates test:

```typescript
import { test, expect } from '@playwright/test';  // ← Playwright (Repository)
import LoginPage from '../pages/LoginPage.page';  // ← POM pattern (Repository)

test.describe('Login Tests', () => {  // ← describe() grouping (Path-Specific)
  let loginPage: LoginPage;

  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page);
  });

  test('should login successfully with valid credentials', async () => {  // ← Meaningful name (Path-Specific)
    await loginPage.navigate('/login');
    await loginPage.login('test@test.com', 'password123');
  
    await expect(loginPage.page.url()).toContain('/dashboard');  // ← expect() (Path-Specific)
    // No hard waits - trusts auto-waiting (Path-Specific)
  });

  test('should show error with invalid password', async () => {
    await loginPage.navigate('/login');
    await loginPage.login('test@test.com', 'wrongpass');
  
    const errorMsg = loginPage.page.getByText(/invalid password/i);
    await expect(errorMsg).toBeVisible();  // ← Semantic assertion (Path-Specific)
  });
});
```

---

### Why This Auto-Reading Is Powerful

**Without Automatic Instruction Reading:**

```
Every time you ask Copilot something, you'd need to:
1. Find the instructions files
2. Open them
3. Copy/paste them into the chat
4. Ask your question
→ Repetitive, error-prone, tedious
```

**With Automatic Instruction Reading:**

```
You just ask a question
Copilot reads instructions automatically based on file structure
Copilot generates code following all rules
→ Consistent, automatic, effortless
```

---

### Interview Answer

> "One of the best things about our Copilot setup is that we don't need to manually attach instructions files every time. Here's how it works: We create `.github/copilot-instructions.md` with framework-wide standards like 'use Playwright, follow POM, use camelCase naming'. We also create path-specific instructions in `.github/instructions/` like `page-objects.instructions.md` with `applyTo: '**/*.page.ts'` containing rules specific to page objects.
>
> When I ask Copilot to create a LoginPage.page.ts, Copilot automatically:
>
> 1. Reads the Repository Instructions (framework rules)
> 2. Recognizes it's a .page.ts file
> 3. Reads the path-specific instructions for .page.ts automatically
> 4. Combines both sets of rules
> 5. Generates code following ALL of them
>
> I don't need to attach either file—Copilot discovers them automatically based on my project structure. This ensures every developer on the team gets consistent guidance without manual work."

---

## Part 6: Interview Q&A

### Q1: How do we provide context to Copilot?

**Answer:**

> "We provide context to Copilot in three ways:
>
> **First, Manual Context:** For quick one-off tasks, we attach specific files directly in the chat. For example, if I want to create a page object for our login page, I'll attach the login.html file showing the page structure, maybe an existing page object like LoginPage.ts to show our pattern, and our playwright.config.ts to show our configuration. Copilot reads these files and generates a new page object that matches our existing code style and standards.
>
> **Second, Repository Instructions:** We create a `.github/copilot-instructions.md` file with framework-wide rules. This file says things like 'use Playwright with TypeScript, follow Page Object Model pattern, use camelCase naming, prefer getByRole() over CSS selectors, never use page.waitForTimeout()'. Copilot reads this file automatically for every request across the entire project. We don't need to manually attach it each time.
>
> **Third, Path-Specific Instructions:** We create separate instruction files for different file types. For example, `.github/instructions/page-objects.instructions.md` with `applyTo: "**/*.page.ts"` contains rules specific to page objects—'extend BasePage class, define locators as readonly fields, use getByRole()'. Similarly, `.github/instructions/spec.instructions.md` with `applyTo: "**/*.spec.ts"` contains rules for test files—'never use hard waits, every test must have assertions, use describe() for grouping'. Copilot automatically reads the right instruction file based on the file type, so when creating a page object file, it reads page-objects.instructions.md automatically.
>
> The key benefit is that Repository and Path-Specific instructions are automatic—Copilot reads them without manual attachment—ensuring consistency across the entire team."

---

### Q2: What is context window and why does it matter?

**Answer:**

> "Context window is the maximum amount of information Copilot can process and understand all at one time. It's measured in tokens, where one token is roughly 4 characters of text. So a single line of code might be 20 tokens, and a large test file might be 1000 tokens.
>
> For example, if Copilot has a 100K token context window—which is typical for GitHub Copilot—it can hold about 10 large test files plus instruction files plus our conversation history, all at the same time.
>
> Why does this matter? The more of your project Copilot can see at once, the better it understands your patterns. If Copilot can see 10 of your test files, it learns that you always use getByRole() for locators, that you structure tests with describe() blocks, that you prefer meaningful test names, and that you check for assertions. Once it understands these patterns, every suggestion it gives will be consistent with your framework.
>
> Think of it like a developer learning your codebase. A developer who reads 10 test files will understand your patterns much better than a developer who reads only 1 file. Copilot works the same way. A larger context window means Copilot sees more of your project and generates better, more consistent suggestions."

---

### Q3: What's the difference between Repository Instructions and Path-Specific Instructions?

**Answer:**

> "In our framework, we use two levels of instructions to avoid repetition and keep things organized.
>
> **Repository Instructions** are framework-wide rules that apply to everything. We store them in `.github/copilot-instructions.md`. These are broad rules like 'use Playwright with TypeScript, follow Page Object Model pattern, use camelCase naming, prefer getByRole() and getByTestId() over CSS selectors, never use page.waitForTimeout()'. These rules apply to your entire project—all tests, all page objects, all utilities.
>
> **Path-Specific Instructions** are detailed rules for particular file types. We store them in `.github/instructions/` with files like `page-objects.instructions.md`, `spec.instructions.md`, and `api.instructions.md`. Each file has an `applyTo` pattern. For example, `page-objects.instructions.md` has `applyTo: "**/*.page.ts"`, which means these rules apply only to files ending with .page.ts. Inside, we have specific rules like 'extend BasePage class, define locators as readonly fields in the constructor, use meaningful method names'.
>
> Here's the real benefit: When I ask Copilot to create a LoginPage.page.ts file, Copilot:
>
> 1. Reads Repository Instructions (framework rules)
> 2. Recognizes it's a .page.ts file
> 3. Automatically reads page-objects.instructions.md (because the applyTo pattern matches)
> 4. Combines both sets of rules
> 5. Generates code following ALL of them
>
> I don't need to manually attach either file—Copilot figures out which instructions apply based on the file type. This keeps things DRY (Don't Repeat Yourself) and ensures consistency across the team."

---

### Q4: What's the difference between Instructions and Skills?

**Answer:**

> "Instructions and Skills serve different purposes. Instructions are rules; Skills are workflows.
>
> **Instructions** tell Copilot 'what standards to follow'. For example, 'never use hard waits', 'use Page Object Model', 'prefer getByRole() over CSS selectors'. Instructions say 'this is how we do things in our project'. You follow these rules when writing code.
>
> **Skills** tell Copilot 'how to perform a complex task step-by-step'. For example, a Code Review Skill would have 7 steps: (1) Analyze locators, (2) Check synchronization, (3) Check assertions, (4) Check Page Object Model, (5) Identify flaky patterns, (6) Give severity levels, (7) Suggest fixes. A Skill is like a detailed procedure or checklist.
>
> Here's a concrete example: When I ask Copilot to 'review all our tests', it doesn't just check if they follow instructions. Instead, it uses the Code Review Skill, which makes Copilot systematically go through each test following all 7 steps, identifying specific issues, categorizing them by severity, and suggesting fixes. The Skill defines the complete workflow.
>
> Skills are reusable across agents. The Code Review Skill is used by the Code Review Agent, but it could also be used by other agents or manually invoked. Instructions are rules that are always applied. Skills are capabilities that are used when relevant."

---

### Q5: When do you use Ask vs Plan vs Agent vs Custom Agent?

**Answer:**

> "Each mode serves a different purpose depending on what you need.
>
> **Ask Mode** is for quick questions where you need fast answers. For example, 'Why is this test failing?', 'How can I optimize this page object?', 'What's wrong with this selector?'. You attach the relevant file, ask the question, and Copilot gives you an explanation or suggestion immediately. It's fast and easy, but not autonomous. You still decide what to do with the answer.
>
> **Plan Mode** is for big tasks where you want Copilot's analysis and plan before execution. For example, 'Plan the migration of our 500 Selenium tests to Playwright'. Copilot analyzes all your tests, understands your current structure, and creates a detailed plan with phases, timelines, effort estimates, and risks. You review the plan, ask questions, and only then approve execution. It gives you a roadmap before you start.
>
> **Agent Mode** is for autonomous end-to-end execution. You give it a task like 'Review all our tests and fix violations' or 'Fix all flaky tests in our API suite'. Copilot creates an internal plan automatically, executes it using available tools, and delivers results. You don't need to see the plan—the agent handles everything. You just review the final results. This is much faster for repetitive work.
>
> **Custom Agent Mode** is for tasks your team does VERY frequently. Instead of using generic Agent mode each time, we create specialized agents like Code Review Agent, RCA Agent (for debugging), and Migration Agent. These are pre-configured with specific instructions and workflows. So instead of asking 'Review this test' each time with generic Agent mode, we select 'Code Review Agent' which is already optimized for our team's code review process. The entire team uses the same agent repeatedly."

---

### Q6: How is Custom Agent different from standard Agent mode?

**Answer:**

> "Standard Agent mode is general-purpose. Each time you need something reviewed or migrated, you use Agent mode and describe the task. Copilot creates a plan and executes it. It works, but you're essentially configuring the agent each time.
>
> Custom Agents are different. These are for tasks your team does VERY frequently—like code reviews on every PR, RCA on every flaky test, or migrations when we upgrade frameworks. Instead of configuring the agent each time, we create it once with pre-configured instructions, pre-assigned tools, and a reusable workflow based on a Skill.
>
> For example, we created a Code Review Agent. Inside this agent, we configured:
>
> - Which instructions it should follow (our code review standards)
> - Which tools it has available (file readers, formatters)
> - Which Skill to use (Code Review Skill with 7 steps)
> - What model to use (Opus for deep analysis)
>
> Now, when anyone on the team needs a code review, they select 'Code Review Agent' from the agent list, give it their test file, and it automatically runs the Code Review Skill with all 7 steps. It's consistent, it's fast, and everyone on the team uses the same agent.
>
> It's the difference between 'use a tool for this job' versus 'we have a dedicated tool that everyone uses for this type of job'."

---

### Q7: How does a Custom Agent use Skills?

**Answer:**

> "A Custom Agent leverages a Skill to execute tasks systematically. The Skill defines the step-by-step process; the Agent provides the configuration and execution environment.
>
> Let me give you a concrete example: The Code Review Agent uses the Code Review Skill. The Skill contains 7 detailed steps for code review: (1) Analyze locators for stability, (2) Check for hard waits and synchronization issues, (3) Verify assertions, (4) Check Page Object Model compliance, (5) Identify flaky patterns, (6) Assign severity levels, (7) Suggest fixes with explanations.
>
> When a team member selects Code Review Agent and gives it a test file:
>
> 1. The agent loads the Code Review Skill
> 2. Reads all instructions (Repository + Path-Specific)
> 3. Executes all 7 steps from the Skill systematically
> 4. Generates findings organized by severity
> 5. Provides corrected code examples
> 6. Delivers the complete review report
>
> The Skill is like the recipe; the Agent is like the chef who has that recipe memorized and knows exactly how to execute it. The Skill says 'do this in this order'; the Agent says 'I have access to these tools and instructions, so I'll execute this Skill'."

---

## Part 7: Quick Setup Structure

```
.github/
├── copilot-instructions.md           # Framework rules (project-wide)
├── instructions/
│   ├── page-objects.instructions.md  # For **/*.page.ts
│   ├── spec.instructions.md          # For **/*.spec.ts
│   └── api.instructions.md           # For **/*.api.spec.ts
├── agents/
│   ├── code-review.agent.md          # Custom: Code Review
│   ├── test-rca.agent.md             # Custom: RCA
│   └── migration.agent.md            # Custom: Selenium→Playwright
└── skills/
    ├── playwright-code-review/
    │   └── SKILL.md
    ├── test-rca/
    │   └── SKILL.md
    └── selenium-to-playwright/
        └── SKILL.md
```

---

## Key Takeaways

✅ **Instructions** = Rules (what to do)
✅ **Skills** = Workflows (how to do it)
✅ **Custom Agents** = Pre-configured, task-specific
✅ **Copilot reads everything automatically** (no manual attachment)
✅ **Path-Specific Instructions** apply based on file pattern
✅ **Agent creates plan internally** then executes
✅ **User always reviews important changes**

---

**Version:** 2.0 (Revision Mode)
**For:** SDET Interview Preparation
