# Playwright Locators - Revision Notes

---

## 🎯 Core Concepts

### Elements vs Locators

- **Elements**: GUI components on webpage (buttons, links, textboxes, checkboxes, radio buttons, etc.)
- **Locators**: Strategies/paths created by automation tool to find and interact with elements
  - Locators can resolve to **one or multiple elements**
  - For multiple elements: use `.nth()`, `.first()`, `.last()`

---

## 🌳 Accessibility Tree vs DOM Tree

| Aspect               | DOM Tree                        | Accessibility Tree                                   |
| -------------------- | ------------------------------- | ---------------------------------------------------- |
| **Definition** | Complete HTML structure of page | Semantic representation of elements visible to users |
| **Stability**  | ❌ Changes frequently           | ✅ Rarely changes                                    |
| **Use Case**   | Direct HTML access              | User-facing interactions                             |
| **Purpose**    | Document structure              | Accessibility tools (screen readers, etc.)           |

### Why Accessibility Tree?

- **Better stability**: Rarely changes even when DOM updates
- **User-centric**: Reflects what users actually see
- **Accessibility-first**: Supports partial blind users, accessibility tools
- **Semantic meaning**: Captures role, state, and visibility

---

## 📍 Types of Locators

### 1️⃣ DOM-Based Locators (Avoid - Low Priority)

```javascript
// These are DOM tree based - less stable
page.locator('xpath=//button[@type="submit"]')
page.locator('css=.submit-btn')
```

**Why avoid**: Depend on DOM structure changes

---

### 2️⃣ Accessibility/Semantic-Based Locators (Preferred - High Priority)

#### **TRAP TTL Framework**

The 4 primary accessibility locators (TRAP TTL):

1. **getByRole()** - Role + visible name
2. **getByLabel()** - Label tag association
3. **getByText()** - Visible text
4. **getByTestId()** - data-testid attribute
5. **getByTitle()** - Title attribute
6. **getByAltText()** - Alt attribute (images)
7. **getByPlaceholder()** - Placeholder attribute

---

## 🔧 Detailed Locator Methods

### ✅ **page.getByRole()** - Best Practice

**Purpose**: Locate by ARIA role + visible name

```javascript
// Button with visible name "Submit"
page.getByRole('button', { name: 'Submit' }).click()

// Link with visible name "Forgotten password"
page.getByRole('link', { name: 'Forgotten password' }).click()

// Heading (specify level)
page.getByRole('heading', { name: 'Returning customer', level: 1 })
page.getByRole('heading', { name: 'Section title', level: 2 })

// Textbox
page.getByRole('textbox', { name: 'username' })

// Radio button
page.getByRole('radio', { name: 'option_1' }).click()

// Checkbox
page.getByRole('checkbox', { name: 'agree_terms' })
```

**Handling Exact Matches**:

```javascript
// ❌ Problem: Two textboxes - "password" and "confirm password"
page.getByRole('textbox', { name: 'password' })
// → Throws STRICT VIOLATION (matches 2 elements)

// ✅ Solution: Use exact flag
page.getByRole('textbox', { name: 'password', exact: true })
// → Matches only element with exact text "password"
```

---

### ✅ **page.getByLabel()** - Form Fields

**Purpose**: Locate form inputs by associated `<label>` tag

```javascript
// HTML
{/* <label>Email <input /></label> */}

// Locator
page.getByLabel('Email').fill('test@example.com')

// For textboxes/inputs in forms
page.getByLabel('First Name').fill('John')
page.getByLabel('Password').fill('secure123')
```

**When to use**: Most form inputs have label tags

---

### ✅ **page.getByText()** - Visible Text

**Purpose**: Locate element by visible text content

```javascript
// Exact match
page.getByText('Welcome to Dashboard')

// Partial match (substring)
page.getByText('Welcome')

// Case-insensitive
page.getByText('welcome', { exact: false })
```

**Tip**: Best for buttons, links, headings with clear text labels

---

### ✅ **page.getByAltText()** - Images

**Purpose**: Locate images by `alt` attribute

```javascript
// HTML
{/* <img alt="User avatar" src="..." /> */}

// Locator
page.getByAltText('User avatar')
```

---

### ✅ **page.getByPlaceholder()** - Input Hints

**Purpose**: Locate input by `placeholder` attribute

```javascript
// HTML
{/* <input placeholder="Enter email..." /> */}

// Locator
page.getByPlaceholder('Enter email...').fill('test@example.com')
```

---

### ✅ **page.getByTitle()** - Title Attribute

**Purpose**: Locate by `title` attribute (tooltip text)

```javascript
// HTML
{/* <button title="Save document">💾</button> */}

// Locator
page.getByTitle('Save document').click()
```

**Limitation**: Only works if `title` attribute exists

---

### ✅ **page.getByTestId()** - Test IDs (Developer-Friendly)

**Purpose**: Locate by `data-testid` attribute (added by developers for testing)

```javascript
// HTML
{/* <form data-testid="form-email"> */}

// Locator
page.getByTestId('form-email')
```

---

## 🛠️ Configuring Test IDs

### Global Configuration (pw.config.ts)

```typescript
// In playwright.config.ts
use: {
  testIdAttribute: "testing-data-id"  // Custom attribute name
}
```

---

### Test-Level Configuration

```javascript
test("custom test id test", async ({ page }) => {
  // Reconfigure for this test only
  page.selectors.setTestIdAttribute("id")
  
  await page.goto('https://example.com')
  page.getByTestId('my-element') // Uses "id" attribute
})
```

---

### Spec-Level Configuration (test.use())

```javascript
test.describe("Custom Attributes Suite", () => {
  test.use({
    testIdAttribute: "custom-id"
  })
  
  test("spec level config", async ({ page }) => {
    // All tests in describe block use custom-id
    page.getByTestId('element')
  })
})
```

---

## 📌 Locator Methods & Operations

### Get Element Text

### 📋 textContent()

 **Returns** : ALL text content (visible + hidden + child elements)

* Includes hidden text (display: none, visibility: hidden)
* Includes text from child elements
* Includes whitespace and line breaks
* Ignores CSS visibility

### 📋 innerText()

 **Returns** : ONLY visible text from that specific element

* Excludes hidden text (display: none, visibility: hidden)
* Excludes text from child elements (only parent element's text)
* Respects CSS visibility rules
* Cleaner output for visible content only

```javascript
// Get text content (includes hidden text)
const text = await page.locator('button').textContent()

// Get inner text (visible text only)
const visibleText = await page.locator('button').innerText()

// Difference:
// textContent() → "Hello World" (even if hidden)
// innerText() → "Hello World" (only visible parts)
```

---

### Highlight Element (Debug Only)

```javascript
// Highlight for debugging/demo purposes
await page.getByRole('button', { name: 'Submit' }).highlight()

// ⚠️ Never use in production - only for:
// - Debugging
// - Demo purposes
// - Exploratory testing
```

---

## 🎯 Locator Priority/Strategy Order

### **Recommended Priority** (Most → Least Stable)

1. **getByRole()** ← Use this first
2. **getByLabel()** ← For form fields
3. **getByText()** ← For visible text
4. **getByTestId()** ← If explicitly added
5. **getByTitle()** ← If title exists
6. **getByAltText()** ← For images
7. **getByPlaceholder()** ← For input hints
8. ❌ `locator(xpath/css)` ← Last resort only

---

---

## 📋 Handling Multiple Locators

When a locator resolves to **multiple elements**:

```javascript
// Get all matching elements
const elements = page.getByRole('button', { name: 'Click' })

// Access specific ones
await elements.first().click()
await elements.last().click()
await elements.nth(0).click()   // First element
await elements.nth(1).click()   // Second element

// Count
const count = await elements.count()

// Iterate
for (let i = 0; i < count; i++) {
  await elements.nth(i).click()
}
```

---

## 🔍 Real-World Examples

### Login Form

```javascript
await page.getByLabel('Email').fill('test@example.com')
await page.getByLabel('Password').fill('password123')
await page.getByRole('button', { name: 'Login' }).click()
```

### Navigation Menu

```javascript
// By role + visible name
await page.getByRole('link', { name: 'Dashboard' }).click()
await page.getByRole('link', { name: 'Settings' }).click()

// Heading navigation
const heading = page.getByRole('heading', { name: 'Welcome', level: 1 })
await heading.isVisible()
```

### Modal/Dialog

```javascript
// Locate dialog by role
const dialog = page.getByRole('dialog')

// Interact with elements inside
await dialog.getByRole('button', { name: 'Confirm' }).click()
await dialog.getByRole('button', { name: 'Cancel' }).click()
```

### Checkbox Selection

```javascript
// Single checkbox
await page.getByRole('checkbox', { name: 'I agree' }).check()

// Multiple checkboxes
const checkboxes = page.getByRole('checkbox')
for (let i = 0; i < await checkboxes.count(); i++) {
  await checkboxes.nth(i).check()
}
```

---

## 🎓 Interview Talking Points

1. **Stability**: Accessibility tree rarely changes; prefer semantic locators
2. **User-Centric**: Locators reflect what users see, not DOM structure
3. **Role-Based**: `getByRole()` is the most reliable for UI elements
4. **Exact Matching**: Use `exact: true` to avoid strict violations with similar text
5. **Test IDs**: Developer-provided data-testid is intentional and stable
6. **Accessibility**: All locators respect ARIA roles and accessibility attributes
7. **Debugging**: Use `.highlight()` only for dev/debug, never in production
8. **Fallback Strategy**: If getByRole fails, try getByLabel → getByText → getByTestId

---

## 🚀 Summary

**Priority Order for Locators:**

1. `getByRole()` + visible name
2. `getByLabel()` for forms
3. `getByText()` for text content
4. `getByTestId()` if available
5. `getByTitle()` / `getByAltText()` / `getByPlaceholder()` as needed
6. **AVOID**: XPath, CSS selectors (DOM-based, unstable)

**Key Insight**: Accessibility-first locators are stable, user-centric, and maintainable. They match how real users interact with the web.

---

# XPath - DOM-Based Locators (Fallback Strategy)

## 📍 What is XPath?

**XPath** = **Address of an element in the DOM tree**

- Powerful navigation through DOM
- Can traverse upward/downward/sideway
- Works when semantic locators aren't available
- **Not recommended as first choice** (less stable)

---

## 🔀 Absolute vs Relative XPath

### **Absolute XPath**

```
Starts with single forward slash: /
Full path from root element to target element
/html/body/div[2]/div/div/form/input[@type='submit']
```

**Pros**: Very specific
**Cons**: Brittle - breaks easily if DOM structure changes

### **Relative XPath**

```
Starts with double forward slashes: //
Can start from any element in DOM
//form/input[@type='submit']
//div[@class='login-container']//button
```

**Pros**: More flexible, less brittle
**Cons**: Can match multiple elements if not specific enough

---

## 🎯 XPath Syntax & Techniques

### Basic Syntax

```xpath
//htmltag[@attribute='value']
//button[@type='submit']
//input[@name='email']
//div[@class='error-message']
```

---

### Multiple Attributes (AND Operator)

```xpath
// Locate element with TWO attributes matching
//input[@type='text' and @name='email']
//button[@class='btn' and @id='submit-btn']

// All attributes must match
//div[@class='container' and @data-testid='form']
```

---

### OR Operator (Either Attribute)

```xpath
// Locate element matching EITHER attribute
//button[@type='submit' or @name='submitBtn']

// OR with multiple conditions
//input[@type='email' or @type='text']
```

---

### Text-Based Locators

#### **Exact Text Match**

```xpath
// Exact text (case-sensitive)
//button[text()='Submit']
//h1[text()='Welcome to Dashboard']
//a[text()='Forgotten password']
```

#### **Partial Text Match (contains)**

```xpath
// Contains in text
//button[contains(text(), 'Submit')]
//h2[contains(text(), 'Welcome')]

// Contains in attribute - partial attribute value
//input[contains(@placeholder, 'email')]
//div[contains(@class, 'error')]
```

#### **Starts With**

```xpath
// Text starts with
//button[starts-with(text(), 'Click')]
//input[starts-with(@name, 'user')]

// Note: No ends-with function in XPath 1.0
// For ends-with, use substring-after or contains
```

---

### Position-Based (Indexing)

```xpath
// First element
//button[1]

// Second element
//input[2]

// Last element
//button[last()]

// Second last
//button[last()-1]

// All buttons except first
//button[position() > 1]
```

---

## 🔗 XPath Axes (Navigation)

XPath axes allow you to traverse DOM in different directions:

### **Common Axes**

```xpath
ancestor::          → Parent, grandparent, etc.
ancestor-or-self::  → Self + ancestors
child::             → Direct children
descendant::        → All descendants (child, grandchild, etc.)
descendant-or-self::→ Self + descendants
following::         → All nodes after current node
following-sibling:: → Siblings after current node
parent::            → Direct parent
preceding::         → All nodes before current node
preceding-sibling:: → Siblings before current node
self::              → Current node
```

---

### **Practical Examples**

#### Find Checkbox Next to "Joe Root"

```xpath
// Locate "Joe Root" cell, then find preceding sibling checkbox
//td[text()='Joe.Root']/preceding-sibling::td/input[@type='checkbox']
Practice URL - https://naveenautomationlabs.com/opencart/ui/webtable.html

// Structure:
// <tr>
//   <td><input type="checkbox" /></td>  ← preceding-sibling
//   <td>Joe.Root</td>                    ← current node
// </tr>
```

```


### XPath vs CSS - 5 Key Differences
- Direction of Navigation
    XPath: Can go UP (parent/ancestor), DOWN (child/descendant), and SIDEWAYS (siblings)
    CSS: Only goes DOWN (parent → child), can't go UP to parent

- Text Matching
    XPath: Has text() function → Can find elements by text directly
    xpath
     //button[text()='Submit']
    CSS: No text matching → Can't find by text, need extra JS code

- Performance
    XPath: Slower (more complex processing)
    CSS: Faster (simpler, optimized)
```

---

# CSS Selectors - DOM-Based Locators (Fallback Strategy)

## 📍 What is CSS Selector?

**CSS Selector** = Style sheet selector to target elements in DOM

- Simpler than XPath
- Faster performance
- Limited to parent → child navigation
- Can't traverse upward

---

## 🎯 CSS Selector Syntax

### Class Selector

```css
/* Target by class */
.submit-button
.error-message
.form-container
```

### ID Selector

```css
/* Target by ID */
#email-input
#login-form
#error-modal
```

### Attribute Selector

```css
/* Basic attribute */
[type='submit']
[name='email']
[class='active']

/* Attribute contains */
[class*='btn']  /* Contains 'btn' */

/* Attribute starts with */
[class^='form-']  /* Starts with 'form-' */

/* Attribute ends with */
[class$='-active']  /* Ends with '-active' */

/* Exact match */
[class='container']
```

### Pseudo-Classes

```css
/* First child */
li:first-child

/* Last child */
li:last-child

/* Nth child */
li:nth-child(2)
li:nth-of-type(3)

/* Only child */
span:only-child

/* Not selector */
button:not(.disabled)
```

### Descendant & Child Selectors

```css
/* Descendant (any level) */
.container span  /* span anywhere inside container */

/* Direct child */
.container > span  /* span direct child of container */

/* Adjacent sibling */
h1 + p  /* p immediately after h1 */

/* General sibling */
h1 ~ p  /* p sibling after h1 */
```

---

## 🚀 CSS Selector Examples

```css
/* Simple */
button
input[type='email']

/* Combined */
form.login-form input[name='email']
#modal button.submit-btn

/* Complex */
.container > div.row > .col-md-6 input[type='text']

/* Pseudo-classes */
ul li:first-child
ul li:last-child
ul li:nth-child(2)

/* Attribute matching */
[data-testid='submit-button']
[class*='active']
[href^='http']
[href$='.pdf']
```

---

# 📝 Advanced Locator Operations - Revision Notes

---

## 📝 Input Field Methods

### **inputValue()** vs **getAttribute('value')**

**Scenario**: Input boxes can have default pre-filled values OR blank, and user may fill new values

#### **inputValue()** - Get LATEST Value

- Fetches the **current/latest value** that is filled in the input box
- Use when: User has typed/filled new value and you need latest value
- Works for both pre-filled and newly filled values

#### **getAttribute('value')** - Get DEFAULT Value

- Fetches the **default value** from HTML attribute
- Never updates with latest user input
- Use when: You only want the initial/default value

**Key Point**: `getAttribute('value')` will NEVER fetch the latest pre-filled value if user changes it

---

## 📋 getAttribute()

**Purpose**: Fetch ANY property/attribute value of an element

- Element has many properties (placeholder, type, class, data-*, etc.)
- Use `getAttribute('propertyName')` to get any attribute value

**Examples**:

- Get placeholder: `await page.getByLabel("name").getAttribute("placeholder")`
- Get input type: `await page.locator("input").getAttribute("type")`
- Get image alt: `await page.locator("img").getAttribute("alt")`

---

## 🔍 Multiple Elements - Key Concept

**Problem**: Same locator can match multiple elements on webpage

### **page.locator()** - Returns Locator Type

- Can fetch single element OR multiple elements
- Always returns **Locator** return type (in both cases)
- Has **auto-wait** - waits for element to load
- Use methods to work with multiple elements:
  - `.first()` - Get first element
  - `.last()` - Get last element
  - `.nth(index)` - Get specific element by index
  - `.count()` - Get total count of elements

### **page.locator().all()** - Returns Array of Locators

- Returns **Array<Locator></locator>** type
- **NO auto-wait** - resolves immediately
- ⚠️ Problem: If elements not fully loaded, they won't be resolved
- Less reliable for dynamic content

### **Recommendation**: Use `page.locator()` only (has auto-wait, more reliable)

### **Return Types Comparison**

- `page.locator()` → Locator (lazy, with wait)
- `await page.locator().all()` → Array<Locator></locator> (no wait)
- `await page.locator().count()` → Number

---

## 🔗 Get All Links - Strategies

### **Strategy 1**: XPath

- `page.locator("//a")` - Locate ALL links on page

### **Strategy 2**: Semantic Locator

- `page.getByRole('link')` - Get all links by role

### **Strategy 3**: Links with href attribute

- `page.locator("//a[@href]")` - Only links that have href attribute
- Then use: `.getAttribute("href")` to get link URL
- Or: `.innerText()` to get visible link text

---

## 🖼️ Get All Images - Strategies

### **Similar to Links**:

- `page.locator("//img")` - Locate all images on webpage
- Use `.getAttribute("src")` to get image URL
- Use `.getAttribute("alt")` to get alt text

---

## 📋 Text Content Methods

### **innerText()** - Visible Text ONLY (of that element)

- Returns **visible text** of that specific element
- **Excludes**: hidden text, child element text
- Respects CSS visibility rules
- Cleaner output

### **textContent()** - ALL Text (visible + hidden + children)

- Returns **everything**: visible + hidden text + child elements text
- **Includes**: hidden text (display:none), child element content
- Ignores CSS visibility
- Complete data capture

### **allInnerText()** - Multiple Elements Visible Text

- Get visible text from ALL matching elements
- Excludes hidden text and child elements
- Perfect for: Getting visible headings, button texts

### **allTextContent()** - Multiple Elements ALL Text

- Get ALL text (visible + hidden) from ALL matching elements
- Includes hidden and child element text
- Perfect for: Complete data extraction

**Key Difference**: `textContent()` gets child element text, `innerText()` doesn't

both `allInnerText()` and `allTextContent()` return  **ARRAY**  i.e. Array<String<Stri

**Key Point** : `all` methods return  **arrays** , single element methods return **strings**

---

## 📋 Get All Headers/Headings

**Method**: `page.getByRole("heading", {level:2}).allInnerText()`

- Gets all visible h2 headings text
- Returns array of heading texts
- Can get count: `await page.getByRole("heading", {level:2}).count()`

---

## 📋 Scoped Locators - Get Elements from Specific Area

**Concept**: Find all elements within a specific section only (not entire page)

**Approach**:

- First locate parent/scope element
- Then chain locator methods to get children within that scope

**Example**:

- `const footer = page.locator('footer')`
- `const footerLinks = footer.getByRole('link')` - Gets links ONLY from footer

This prevents getting duplicate elements from other parts of page

---

# 📌 Assignments (No Code)

## Assignment 1: Find Links from Scope

**URL**: https://naveenautomationlabs.com/opencart/index.php?route=account/login

**Tasks**:

1. Find all links from a specific scope/area (NOT entire page)
2. Get count of links in that scope
3. Highlight each link (for debugging only)
4. Find link with specific text
5. Click on that link
6. Don't proceed forward after clicking

**What to verify**: Only links from given scope are fetched, not from whole page

---

## Assignment 2: Navigate Footer Links & Capture Titles

**URL**: https://naveenautomationlabs.com/opencart/index.php?route=account/login

**Tasks**:

1. Move to footer section
2. Get all footer links and their count
3. For EACH footer link:
   - Capture link text and href
   - Click on the link
   - Get the page title of that link's page
   - Go back to previous page
4. Repeat for ALL footer links

**What to verify**: Each link opens correctly, titles are captured, navigation works

---

## Assignment 3: Get All Page Headings

**Tasks**:

1. Get all level 2 (h2) headings from page
2. Get total count of h2 headings
3. Fetch all heading texts
4. Store and display them

**What to verify**: Correct count and all heading texts are captured

---

## Assignment 4: Extract Links & Images from Page

**Tasks**:

1. Get all links from page
2. For each link: capture text and href
3. Get all images from page
4. For each image: capture src and alt text
5. Store/display all data

**What to verify**: All links and images are properly extracted with attributes

---

## Assignment 5: Multiple Scopes

**Tasks**:

1. Get all links from header section
2. Get all links from content/main area
3. Get all links from footer
4. Compare counts from each scope
5. Verify no duplicate links across scopes

**What to verify**: Scoped locators work correctly for different page sections

---

# 🎯 Summary - When to Use What

| Need                      | Method                                   |
| ------------------------- | ---------------------------------------- |
| Get latest input value    | `inputValue()`                         |
| Get default input value   | `getAttribute('value')`                |
| Get any element attribute | `getAttribute('attrName')`             |
| Single/multiple elements  | `page.locator()` (has auto-wait)       |
| Visible text only         | `innerText()` / `allInnerText()`     |
| All text (visible+hidden) | `textContent()` / `allTextContent()` |
| Links from page           | `page.getByRole('link')` or `//a`    |
| Images from page          | `page.locator("//img")`                |
| Links with href           | `page.locator("//a[@href]")`           |
| All headings              | `page.getByRole('heading', {level:2})` |
| Scoped elements           | Chain parent locator + child locator     |

---

**Key Takeaway**: Always use `page.locator()` for multiple elements (has auto-wait), avoid `.all()` for dynamic content
