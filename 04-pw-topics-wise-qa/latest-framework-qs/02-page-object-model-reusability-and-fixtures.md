# Page Object Model, Reusability & Fixtures

Page Object Model, Reusability & Fixtures


# **Q6. What is Page Object Model (POM), how is it implemented in Playwright, and what benefits does it bring?**

**Answer:**

- POM is a design pattern where we maintain a separate class for each application page.
- Each page class contains its own locators and methods for interacting with that page.
- Test files call page methods instead of directly interacting with locators.
- In Playwright, we implement POM using TypeScript classes and Playwright's `Page` and `Locator` objects.

**Benefits:**

1. **Maintainability:** If a locator changes, we update it in one page class instead of multiple test files.
2. **Reusability:** The same page methods can be reused across multiple test cases.
3. **Scalability:** We can add new page classes without disturbing existing tests.
4. **Readability:** Test files focus on business workflows and validations rather than UI implementation.


# **Q7. Why do you have a&#x20;**`BasePage`**, and what purpose does it serve?**

**Answer:**

- `BasePage` acts as a parent class for all application page classes.
- It contains common reusable browser actions such as click, fill, get text, wait and visibility checks.
- It can also maintain genuinely common application elements, such as navigation bars or global search, if shared across pages.
- Every page class extends `BasePage` and reuses these methods.
- This avoids duplicating common functionality across multiple page classes.
- If we need to improve a common action, we can update it centrally in `BasePage`.

**Example:**

```
export class LoginPage extends BasePage {
    // Login-specific locators and methods
}

export class HomePage extends BasePage {
    // Homepage-specific locators and methods
}
```


# **Q8. Do you use customized fixtures? Explain their purpose and how they improve test design.**

**Answer:**

Yes, we use customized Playwright fixtures to manage reusable dependencies.

We have two main fixture files:

**1.&#x20;**`pagefixtures.ts`

- Manages page objects such as LoginPage and HomePage.
- Creates and provides page objects to test cases.
- Avoids creating page object instances repeatedly inside individual tests.

**2.&#x20;**`apifixtures.ts`

- Manages reusable API-related dependencies.
- Provides API clients or request-related objects to tests.

**How fixtures improve test design:**

- **Reusability:** Common setup and dependencies are maintained centrally.
- **Dependency injection:** Tests receive required objects directly through fixture parameters.
- **Less duplication:** No need to repeat object initialization in every test.
- **Test isolation:** Playwright manages fixture setup and teardown according to their scope.
- **Readability:** Tests focus on business scenarios rather than initialization logic.

**Example:**

```
test('Verify homepage', async ({ loginPage, homePage }) => {
    await loginPage.doLogin(username, password);

    await expect(homePage.isLogoVisible()).toBeTruthy();
});
```


## Suppose an application has 100+ pages. Will you create 100 Page Objects?

- Not necessarily. First, I will analyse the application and identify reusable components and common workflows.
- Common reusable components such as headers, navigation bars, side menus, search panels and footers can be maintained as separate reusable component classes or in BasePage, depending on their functionality.
- After that, I will identify the pages with which our test cases actually interact.
- I will create Page Objects for those pages and gradually extend them as automation coverage increases.
- If the application has 100 pages but our current test scope covers only 20, I will initially create Page Objects for those 20 pages and add others as required.
Closing statement:

"My approach is to build Page Objects based on actual testing requirements rather than creating objects for every application page upfront. This avoids unnecessary development and keeps the framework maintainable and scalable."
