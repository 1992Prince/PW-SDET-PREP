# Playwright Locators — Complete Revision Notes

---

## **SECTION 1: CORE CONCEPTS**

### **1.1 Selector vs Locator**

**Selector**

- Just a **string** identifying an element
- Examples: `"#username"`, `".login-btn"`, `"//button[text()='Login']"`, `"text=Submit"`
- No auto-waits, no actionability checks
- Immediately represents the selector

**Locator**

- A **Playwright object** wrapping a selector
- Created via `page.locator()`
- Auto-waits, performs actionability checks
- Lazy evaluation—resolves only when an action is performed
- Supports chaining

| Feature              | Selector | Locator |
| -------------------- | -------- | ------- |
| Type                 | String   | Object  |
| Auto Waits           | ❌       | ✅      |
| Actionability Checks | ❌       | ✅      |
| Chaining             | ❌       | ✅      |
| Lazy Evaluation      | ❌       | ✅      |

**Interview Talking Point:** "A selector is just the string; a locator is Playwright's intelligent wrapper that adds auto-waits and actionability checks."

---

### **1.2 Selector Strategies Accepted by `page.locator()`**

```ts
// CSS ID
page.locator("#username")

// CSS Class
page.locator(".btn-primary")

// CSS Attribute
page.locator("[type='email']")

// CSS Complex
page.locator("div.login > button")

// XPath
page.locator("//button[text()='Login']")

// Full Visible Text
page.locator("text=Submit")

// Partial Visible Text
page.locator("text=Sub")
```

**Key:** All these strategies create a single Locator object.

---

### **1.3 Locators Are Lazy**

**Definition:** Creating a locator does **not** search the DOM immediately.

```ts
const loginBtn = page.locator("#login");
```

At this point:

- ❌ No DOM lookup
- ❌ No wait
- ❌ No interaction
- ✅ Only a Locator object created

The element is resolved **only when an action is performed**:

```ts
await loginBtn.click();
```

Now Playwright:

1. Finds the element
2. Waits if required
3. Performs actionability checks
4. Executes the click

**Interview Talking Point:** "Locators are lazy—they defer DOM lookup until an action is performed, ensuring they always resolve to the latest DOM state."

---

### **1.4 Auto Waiting**

**Definition:** Every locator action automatically waits until the element is ready.

```ts
await page.locator("#login").click();
```

Before clicking, Playwright waits for:

- ✅ Element attached to DOM
- ✅ Visible
- ✅ Stable (not animating)
- ✅ Enabled
- ✅ Able to receive events

**No explicit waits required**—no `waitForTimeout()`, `waitForNavigation()`, etc.

---

### **1.5 Actionability Checks**

Before executing any action, Playwright verifies the element is ready.

```ts
await page.locator("#username").fill("Prince");
```

Checks performed:

- Visible
- Stable
- Enabled
- Editable (for `fill()`)
- Receives pointer events (for `click()`)

If a check fails, Playwright **waits automatically** until the condition becomes true or timeout expires.

---

### **1.6 Locator Chaining**

Locators can be chained to narrow the search scope.

```ts
// Example 1: Chain selectors
page
  .locator(".card")
  .locator("button")
  .click();

// Example 2: Chain and fill
page
  .locator("#login-form")
  .locator("input")
  .fill("Prince");

// Example 3: Multiple chains
page
  .locator(".modal")
  .locator(".form-group")
  .locator("input")
  .fill("data");
```

Each `.locator()` searches **inside the previous locator**, making tests more readable and maintainable.

---

## **SECTION 2: SINGLE vs MULTIPLE ELEMENTS**

### **2.1 Strict Mode Violation**

A locator can match **1 element, 10 elements, or 100 elements**.

```ts
const buttons = page.locator("button");
```

When performing action on multiple matches:

```ts
await page.locator("button").click();
```

**Result:** Strict mode violation

```
Locator resolved to multiple elements.
Expected one element, but found N.
```

**Why:** Action methods like `click()`, `fill()`, `check()` must operate on **exactly one element**.

**Interview Talking Point:** "Playwright enforces strict mode—action methods require exactly one element. If a selector matches multiple elements, you must narrow it down using `first()`, `last()`, `nth()`, or a more specific selector."

---

### **2.2 Methods for Working with Multiple Elements**

#### **`first()`**

Returns the first matching element.

```ts
await page.locator("button").first().click();
```

#### **`last()`**

Returns the last matching element.

```ts
await page.locator("button").last().click();
```

#### **`nth(index)` — 0-based indexing**

Returns the element at a specific index.

```ts
// First element
await page.locator("button").nth(0).click();

// Second element
await page.locator("button").nth(1).click();

// Third element
await page.locator("button").nth(2).click();
```

**Key:** `nth()` is **0-based**, not 1-based.

#### **`count()`**

Returns the total number of matching elements.

```ts
const buttons = page.locator("button");
const total = await buttons.count();
console.log(total);
```

#### **Iterate Through All Elements**

```ts
const inputs = page.locator("input");

for (let i = 0; i < await inputs.count(); i++) {
  await inputs.nth(i).fill("Playwright");
}
```

Reading values:

```ts
const items = page.locator(".product");

for (let i = 0; i < await items.count(); i++) {
  console.log(await items.nth(i).textContent());
}
```

**Summary Table**

| Method      | Returns                  | Purpose                      |
| ----------- | ------------------------ | ---------------------------- |
| `first()` | Locator                  | First matching element       |
| `last()`  | Locator                  | Last matching element        |
| `nth(i)`  | Locator                  | Element at index i (0-based) |
| `count()` | Promise<number></number> | Total matching elements      |

---

## **SECTION 3: LOCATOR OPERATORS**

### **3.1 `or()` — Match Either Locator**

Matches **either** locator—useful when the UI can display one of multiple possible elements.

```ts
const loginBtn = page.getByRole("button", { name: "Login" });
const signInBtn = page.getByRole("button", { name: "Sign In" });

await loginBtn.or(signInBtn).first().click();
```

**Use Case:** A popup may or may not appear before login.

```ts
const popup = page.getByRole("button", { name: "Close" });
const login = page.getByRole("button", { name: "Login" });

await popup.or(login).first().click();
```

**Talking Point:** "Use `or()` when the UI may display one of several alternative elements."

---

### **3.2 `and()` — Match Both Locators**

Matches an element satisfying **both** locators—useful when one locator alone is not unique.

```ts
await page
    .getByRole("button")
    .and(page.getByTitle("Save"))
    .click();
```

Finds a button whose title is "Save".

Another example:

```ts
await page
    .locator("input")
    .and(page.getByPlaceholder("Email"))
    .fill("abc@gmail.com");
```

**Talking Point:** "Use `and()` to combine two locator conditions for more precise element identification."

---

## **SECTION 4: LOCATOR RETRIEVAL METHODS**

### **4.1 `locator()` vs `locator.all()`**

#### **`locator()`**

Returns **one Locator object**.

```ts
const buttons = page.locator("button");
```

- Lazy evaluation
- Can perform actions directly
- Recommended for most cases

```ts
await buttons.first().click();
```

#### **`locator.all()`**

Returns an **array of Locator objects** (`Locator[]`).

```ts
const buttons = await page.locator("button").all();
```

Now every item is an individual Locator.

```ts
for (const button of buttons) {
    console.log(await button.textContent());
}
```

**Difference Table**

| Method            | Returns       | Evaluation | Best For                |
| ----------------- | ------------- | ---------- | ----------------------- |
| `locator()`     | `Locator`   | Lazy       | Actions (recommended)   |
| `locator.all()` | `Locator[]` | Eager      | Iteration with locators |

**Interview Note:** "Most of the time you don't need `.all()`. Using `count()` + `nth()` is generally preferred because locators stay lazy and automatically re-resolve."

---

### **4.2 `page.locator()` vs `page.$()` vs `page.$$()` vs `querySelector()`**

#### **`page.locator()`**

```ts
const btn = page.locator("#login");
```

- Returns: **Locator**
- Lazy ✅ | Auto waits ✅ | Actionability checks ✅ | Retries ✅
- **Recommended**

#### **`page.$()`**

```ts
const btn = await page.$("#login");
```

- Returns: **ElementHandle**
- Searches immediately—no lazy evaluation
- No auto-waits, no retries
- ❌ Not recommended

Example issue:

```ts
const button = await page.$("#login");
await button?.click();

// Page re-renders
await button?.click();  // ElementHandle may be stale
```

#### **`page.$$()`**

```ts
const buttons = await page.$$("button");
```

- Returns: **ElementHandle[]**
- No locator intelligence
- ❌ Not recommended

#### **`querySelector()`**

```js
document.querySelector("#login");
document.querySelectorAll(".card");
```

- Returns: **DOM Element(s)**
- Native JavaScript DOM API
- Runs inside browser
- No Playwright features (waits, retries, actionability)

**Comprehensive Comparison**

| Feature               | `locator()` | `page.$()` | `page.$$()` | `querySelector()` |             |
| --------------------- | ------------- | ---------------------------- | ------------------- | ----------- |
| Returns               | Locator       | ElementHandle                | ElementHandle[]     | DOM Element |
| Lazy                  | ✅            | ❌                           | ❌                  | ❌          |
| Auto Wait             | ✅            | ❌                           | ❌                  | ❌          |
| Actionability Checks  | ✅            | ❌                           | ❌                  | ❌          |
| Auto Retry            | ✅            | ❌                           | ❌                  | ❌          |
| **Recommended** | ✅            | ❌                           | ❌                  | ❌          |

**Why Playwright Recommends `locator()`:**

In modern SPAs (React, Angular, Vue), the DOM re-renders frequently.

With `page.$()`:

```ts
const button = await page.$("#login");
await button?.click();

// React re-renders page
await button?.click();  // ❌ Stale element reference
```

With Locator:

```ts
const button = page.locator("#login");
await button.click();

// React re-renders page
await button.click();   // ✅ Fresh lookup every time
```

Every action performs a fresh DOM lookup, preventing stale element issues.

**Interview Answer:** "Locators are lazy, reusable, auto-waiting, perform actionability checks, and re-resolve the element before every action. This makes tests more reliable and avoids stale element issues."

---

### **4.3 `page.click()` vs `locator.click()`**

#### **`page.click()`**

```ts
await page.click("#login");
await page.click(".submit-btn");
await page.click(".submit-btn");
```

- Selector string repeated each time
- Less reusable
- Older style

#### **`locator.click()`**

```ts
const loginButton = page.locator("#login");
await loginButton.click();
await loginButton.click();
```

- Locator is reusable
- Cleaner code
- Follows Page Object Model pattern

**Reusability Comparison**

```ts
// ❌ Not recommended
await page.click("#save");
await page.click("#save");
await page.click("#save");

// ✅ Recommended
const saveBtn = page.locator("#save");
await saveBtn.click();
await saveBtn.click();
await saveBtn.click();
```

**Comparison Table**

| Feature            | `page.click()` | `locator.click()` |
| ------------------ | ---------------- | ------------------- |
| Selector String    | Repeated         | Created once        |
| Reusability        | Low              | High                |
| POM Pattern        | ❌               | ✅                  |
| Chaining Support   | ❌               | ✅                  |
| Auto Re-resolution | ✅               | ✅                  |
| Recommended        | ❌               | ✅                  |

**Recommendation:** Always prefer **`locator.click()`** (and other locator methods like `fill()`, `hover()`, `check()`, etc.)

---

## **SECTION 5: FILTERING LOCATORS**

### **5.1 `.filter()` Method**

The `.filter()` method narrows down locators when multiple parent elements look identical but have different children or text.

**Key Point:** The child element can be **nested at any level**, not just a direct child.

#### **`has` — Parent Contains Child**

Returns parent elements that **contain** a specific child locator.

```ts
const row = page
  .getByRole("row")
  .filter({
    has: page.getByRole("button", { name: "Delete" })
  });

await row.click();
```

Finds the **row** that contains a **Delete** button.

Another example:

```ts
await page
  .locator(".card")
  .filter({
    has: page.getByText("Playwright")
  })
  .click();
```

#### **`hasNot` — Parent Does Not Contain Child**

Returns parent elements that **do not contain** a specific child locator.

```ts
const cards = page
  .locator(".card")
  .filter({
    hasNot: page.getByRole("button", { name: "Delete" })
  });
```

Selects cards without a Delete button.

#### **`hasText` — Parent Contains Text**

Filters elements based on visible text.

```ts
await page
  .locator(".card")
  .filter({
    hasText: "Playwright"
  })
  .click();
```

Another example:

```ts
await page
  .getByRole("row")
  .filter({
    hasText: "John"
  })
  .click();
```

#### **`hasNotText` — Parent Does Not Contain Text**

Returns elements that **do not contain** specific text.

```ts
const rows = page
  .locator("tr")
  .filter({
    hasNotText: "Disabled"
  });
```

#### **Complete Real-World Example**

HTML:

```html
<div class="card">
    <h2>Playwright</h2>
    <button>Buy</button>
</div>

<div class="card">
    <h2>Cypress</h2>
    <button>Buy</button>
</div>
```

Click only the Playwright card's Buy button:

```ts
await page
  .locator(".card")
  .filter({
    hasText: "Playwright"
  })
  .getByRole("button", { name: "Buy" })
  .click();
```

**Filter Summary Table**

| Filter         | Purpose                               |
| -------------- | ------------------------------------- |
| `has`        | Parent contains child locator         |
| `hasNot`     | Parent does not contain child locator |
| `hasText`    | Parent contains text                  |
| `hasNotText` | Parent does not contain text          |

**Interview Tip:** "Use `.filter()` when multiple elements match your initial selector, and you need to narrow down based on child presence, text content, or other conditions."

---

## **SECTION 6: ACCESSIBILITY LOCATORS (SEMANTIC LOCATORS)**

### **6.1 DOM Tree vs Accessibility Tree**

#### **DOM Tree**

- Represents HTML structure
- Changes when developers modify CSS classes, IDs, HTML structure, nested elements
- CSS and XPath locators **break frequently**

Example:

```html
<button class="btn btn-primary">Login</button>
```

DOM Tree:

```
Document
 └── button
      └── Login
```

#### **Accessibility Tree**

- Browser creates this tree for screen readers, keyboard navigation, assistive technologies
- Focuses on **semantic role** (meaning) of elements, not HTML implementation
- Remains stable even when DOM changes

Example (same HTML as above):

```
Button
 Name = Login
```

Even if developers change:

```html
<button class="abc xyz new-btn">
```

Accessibility Tree remains:

```
Button
 Name = Login
```

**Key Insight:** Accessibility locators usually remain stable even when the DOM changes.

---

### **6.2 Why Playwright Prefers Accessibility Locators**

**Advantages**

- ✅ More stable than CSS/XPath
- ✅ Independent of class name changes
- ✅ Independent of DOM restructuring
- ✅ Closer to how real users interact
- ✅ Encourages building accessible applications
- ✅ Recommended by Playwright team

**Interview Talking Point:** "Accessibility locators work with the browser's Accessibility Tree, which represents element meaning rather than HTML structure. This makes them much more stable than CSS or XPath selectors when the DOM changes."

---

### **6.3 TRAP-TTL — Accessibility Locators Mnemonic**

Easy way to remember Playwright's seven accessibility locators:

- **T** → `getByText()`
- **R** → `getByRole()`
- **A** → `getByAltText()`
- **P** → `getByPlaceholder()`
- **T** → `getByTitle()`
- **T** → `getByTestId()`
- **L** → `getByLabel()`

---

### **6.4 `getByRole()` — Find by ARIA Role**

Finds elements using their ARIA role.

**Common Roles**
button, textbox, checkbox, link, heading, radio, combobox, list, table

#### **Examples**

Button:

```ts
await page
  .getByRole("button", { name: "Login" })
  .click();
```

Textbox:

```ts
await page
  .getByRole("textbox", { name: "Username" })
  .fill("Prince");
```

Checkbox:

```ts
await page
  .getByRole("checkbox", { name: "Remember Me" })
  .check();
```

Link:

```ts
await page
  .getByRole("link", { name: "Home" })
  .click();
```

#### **Role States**

Filter by element state using the second parameter:

**Checked**

```ts
page.getByRole("checkbox", {
  name: "Subscribe",
  checked: true
});
```

**Disabled**

```ts
page.getByRole("button", {
  name: "Save",
  disabled: true
});
```

**Expanded**

```ts
page.getByRole("button", {
  name: "More",
  expanded: true
});
```

**Selected**

```ts
page.getByRole("tab", {
  name: "Profile",
  selected: true
});
```

---

### **6.5 `getByText()` — Find by Visible Text**

Finds elements by visible text.

```ts
await page.getByText("Login").click();
```

Partial text matching:

```ts
await page.getByText("Log").click();
```

**Use Case:** Great for buttons, links, and labels.

---

### **6.6 `getByAltText()` — Find Images by Alt Text**

Used mainly for images.

HTML:

```html
<img src="logo.png" alt="Company Logo">
```

Code:

```ts
await page
  .getByAltText("Company Logo")
  .click();
```

---

### **6.7 `getByPlaceholder()` — Find by Placeholder Text**

Finds input elements using placeholder text.

HTML:

```html
<input placeholder="Enter Email">
```

Code:

```ts
await page
  .getByPlaceholder("Enter Email")
  .fill("abc@gmail.com");
```

---

### **6.8 `getByTitle()` — Find by Title Attribute**

Finds elements using the HTML `title` attribute.

HTML:

```html
<button title="Refresh">
```

Code:

```ts
await page
  .getByTitle("Refresh")
  .click();
```

---

### **6.9 `getByTestId()` — Find by data-testid**

Uses the `data-testid` attribute, dedicated for testing.

HTML:

```html
<button data-testid="login-btn">
```

Code:

```ts
await page
  .getByTestId("login-btn")
  .click();
```

**Why Teams Use It:**

- Dedicated for testing
- Rarely changes
- Explicit intent
- Works even if role/text/attributes change

---

### **6.10 `getByLabel()` — Find Form Controls by Label**

Finds form controls associated with labels.

HTML:

```html
<label>Email</label>
<input>
```

Code:

```ts
await page
  .getByLabel("Email")
  .fill("abc@gmail.com");
```

Another example:

HTML:

```html
<label>Password</label>
<input type="password">
```

Code:

```ts
await page
  .getByLabel("Password")
  .fill("Admin@123");
```

---

### **6.11 Accessibility Locators Comparison**

| Locator                | Uses             | Best For                             |
| ---------------------- | ---------------- | ------------------------------------ |
| `getByRole()`        | ARIA Role        | Buttons, checkboxes, links, headings |
| `getByText()`        | Visible Text     | Buttons, links, labels               |
| `getByAltText()`     | Image Alt Text   | Images                               |
| `getByPlaceholder()` | Placeholder      | Input fields                         |
| `getByTitle()`       | Title Attribute  | Icons, buttons with titles           |
| `getByTestId()`      | `data-testid`  | Any element (most explicit)          |
| `getByLabel()`       | Associated Label | Form controls                        |

**Interview Recommendation:** "Prefer accessibility locators in this order: `getByRole()` > `getByLabel()` > `getByPlaceholder()` > `getByTestId()`. Only use CSS/XPath as a last resort."

---

## **SECTION 7: STALE ELEMENT HANDLING**

### **7.1 Playwright's StaleElementReferenceException Immunity**

One of Playwright's biggest advantages: you **almost never face stale element exceptions**.

---

### **7.2 Selenium vs Playwright**

#### **Selenium (The Problem)**

```java
WebElement loginButton = driver.findElement(By.id("login"));

loginButton.click();

// Page re-renders

loginButton.click();
```

After the page re-renders, the stored `WebElement` points to an old DOM node.

**Result:** `StaleElementReferenceException`

**Why:** Selenium stores the element reference.

#### **Playwright (The Solution)**

```ts
const loginButton = page.locator("#login");

await loginButton.click();

// Page re-renders

await loginButton.click();
```

Locator is **lazy**—every action performs a fresh lookup.

**Flow for each action:**

```
1. click()
2. Find latest matching element in DOM
3. Auto Wait
4. Actionability Checks
5. Perform Click
```

Second click repeats the entire process, ensuring a fresh element reference.

---

### **7.3 Why Playwright Avoids Stale Elements**

**Key Mechanism:**

- Locators store the **selector**, not the element reference
- Each action performs a fresh DOM lookup
- Works seamlessly with modern SPAs (React, Angular, Vue) that re-render frequently

**Interview Talking Point:** "Playwright avoids stale element exceptions because it's lazy—every action performs a fresh DOM lookup instead of storing element references. This is perfect for modern web applications where the DOM changes constantly."

---

## **QUICK REFERENCE: BEST PRACTICES**

### **DO ✅**

```ts
// ✅ Use locators, not selectors
const btn = page.locator("#login");
await btn.click();

// ✅ Prefer accessibility locators
await page.getByRole("button", { name: "Login" }).click();

// ✅ Use chaining for clarity
await page
  .locator(".modal")
  .getByRole("button", { name: "Save" })
  .click();

// ✅ Reuse locators
const saveBtn = page.getByTestId("save-btn");
await saveBtn.click();
await saveBtn.hover();

// ✅ Filter when needed
await page
  .locator(".card")
  .filter({ hasText: "Playwright" })
  .click();

// ✅ Use first(), last(), nth() for multiple matches
await page.locator("button").first().click();
```

### **DON'T ❌**

```ts
// ❌ Don't use page.$()
const btn = await page.$("#login");
await btn?.click();

// ❌ Don't use page.click() repeatedly
await page.click("#save");
await page.click("#save");

// ❌ Don't use querySelector()
const btn = document.querySelector("#login");

// ❌ Don't use page.$$()
const buttons = await page.$$("button");

// ❌ Don't ignore strict mode violations
await page.locator("button").click();  // If multiple buttons exist
```

---

## **INTERVIEW SUMMARY POINTS**

**Q: Why use Playwright Locators over selectors?**

> "Locators are intelligent wrappers that provide auto-waits, actionability checks, lazy evaluation, chaining support, and automatic re-resolution before each action—making tests more reliable."

**Q: What happens when a locator matches multiple elements?**

> "Playwright enforces strict mode and throws an error. You must narrow it down using `first()`, `last()`, `nth()`, or a more specific selector."

**Q: Why does Playwright almost never have stale element exceptions?**

> "Locators store the selector, not the element reference. Each action performs a fresh DOM lookup, ensuring they always resolve to the latest DOM state—perfect for modern SPAs."

**Q: Should I use `page.$()` or `page.locator()`?**

> "Always use `page.locator()`. It provides lazy evaluation, auto-waits, actionability checks, and retries. `page.$()` returns a stale ElementHandle with no Playwright features."

**Q: What are accessibility locators?**

> "Locators like `getByRole()`, `getByLabel()`, `getByPlaceholder()` that work with the browser's Accessibility Tree instead of HTML structure. They're more stable and recommended by Playwright."

**Q: When would you use `.filter()`?**

> "When multiple elements match your initial selector, use `.filter()` with `has`, `hasNot`, `hasText`, or `hasNotText` to narrow down based on child presence or text content."

---

## **KEY KEYWORDS TO REMEMBER**

- Lazy evaluation
- Auto-waits
- Actionability checks
- Strict mode
- Chaining
- Accessibility Tree
- Semantic locators
- TRAP-TTL
- Re-resolution
- Stale element immunity
