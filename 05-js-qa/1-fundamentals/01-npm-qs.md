# NPM – Interview Questions and Answers

### Q1. How do you install a package as a dependency or devDependency in a Node.js project?

- To install a package as a **dependency**:
  ```bash
  npm install package-name
  ```
- To install a package as a **devDependency**:
  ```bash
  npm install package-name --save-dev
  ```
- Example:
  ```bash
  npm install express
  npm install @playwright/test --save-dev
  ```

### Q2. What is the difference between dependencies and devDependencies? What packages do you typically keep in each section of a Playwright TypeScript project?

- **dependencies:**
  - Packages required when the application runs in production.
  - Example: `express`, `axios` (if used by the application at runtime).

- **devDependencies:**
  - Packages required during development, testing, building, or automation.
  - Example: `@playwright/test`, `typescript`, `eslint`.

- In a typical Playwright TypeScript automation project, we keep Playwright and TypeScript in `devDependencies` because they are used for test development and execution.

### Q3. What is the difference between `npm init` and `npm init -y`?

- Both commands initalizes a project as Node.js project. Create a new folder. Go inside it and run command - npm init or npm init -y
- Both commands create a `package.json` file.
- `npm init`:
  - Asks questions such as project name, version, description, and entry point.
  - Creates `package.json` based on our answers.
- `npm init -y`:
  - Automatically accepts the default values.
  - Creates `package.json` without asking questions.
- Example:
  ```bash
  npm init
  npm init -y
  ```

### Q4. What is `package.json`? How is it different from `package-lock.json`? Explain the purpose of each with an example.

- **package.json:**
  - Contains project information, dependencies, devDependencies, scripts, and version requirements.
  - Defines which packages our project needs.
  - Example:
    ```json
    {
      "name": "playwright-project",
      "scripts": {
        "test": "playwright test"
      },
      "devDependencies": {
        "@playwright/test": "^1.55.0"
      }
    }
    ```

- **package-lock.json:**
  - Records the exact versions of installed packages and their dependency tree.
  - Helps ensure consistent package installation across different machines.
  - For example, `package.json` may specify `^1.55.0`, while `package-lock.json` records the exact resolved version, such as `1.55.2`.

- **In simple words:**
  - `package.json` tells NPM what packages the project needs.
  - `package-lock.json` tells NPM the exact package versions resolved during installation.

### Q5. What is the purpose of the `scripts` section in `package.json`? How do you define and execute custom NPM scripts?

- The `scripts` section is used to define reusable commands for our project.
- It avoids typing long commands repeatedly.
- Example:
  ```json
  {
    "scripts": {
      "test": "playwright test",
      "test:headed": "playwright test --headed",
      "test:debug": "playwright test --debug"
    }
  }
  ```
- To execute these scripts:
  ```bash
  npm test
  npm run test:headed
  npm run test:debug
  ```

### Q6. What does `npm install` do? How does it install dependencies listed in `package.json`?

- `npm install` installs all project dependencies listed in `package.json`, including `dependencies` and `devDependencies` by default.
- It reads `package-lock.json` if available to determine the resolved package versions.
- Downloads the required packages and their dependencies into the `node_modules` folder.
- If a lockfile does not exist, NPM generates one.
- Example:
  ```bash
  npm install
  ```

### Q7. What is the difference between `npm install` and `npm ci`? Which command do you use in GitHub Actions workflows, and why?

- `npm install` is used to install project dependencies in a Node.js project.
- It reads the `package.json` file and installs the required packages listed under:
  - `dependencies`
  - `devDependencies`
- It downloads the packages and their dependencies into the `node_modules` folder.
- It uses `package-lock.json` if available to resolve package versions.
- It is commonly used during local development when setting up or working on a project.

**But `npm ci` is preferred for CI environments.**

- In Playwright workflows, we use `npm ci` instead of `npm install`.
- `npm ci` stands for Clean Install and is designed for CI environments.
- It provides a clean and reproducible installation of project dependencies.
- It first removes the existing `node_modules` folder, if present.
- It installs dependencies using the exact versions recorded in `package-lock.json`.
- It does not modify `package.json` or `package-lock.json`.
- It ensures consistent dependency versions across CI executions.
- It is generally faster and more reliable for automated builds.

### Q8. What happens when you clone an existing Playwright TypeScript project and execute `npm install`? What gets installed?

- First, clone the repository:
  ```bash
  git clone <repository-url>
  ```
- Navigate to the project folder:
  ```bash
  cd project-name
  ```
- Run:
  ```bash
  npm install
  ```
- NPM reads `package.json` and `package-lock.json`.
- Installs the required dependencies and devDependencies into `node_modules`.
- The Playwright NPM package gets installed if it is listed in the project dependencies.
- Browser binaries may still need to be installed separately.

### Q9. Does `npm install` download Playwright browser binaries such as Chromium, Firefox, and WebKit? If not, how do you install them?

- No. Installing the Playwright NPM package and installing browser binaries are separate steps.
- After installing project dependencies, execute:
  ```bash
  npx playwright install
  ```
- This downloads the supported browser binaries: Chromium, Firefox, and WebKit.
- To install only Chromium:
  ```bash
  npx playwright install chromium
  ```
- On supported Linux environments, we can install browsers along with their system dependencies:
  ```bash
  npx playwright install --with-deps
  ```

### Q10. What is `node_modules`? Why is it generally not committed to Git?

- `node_modules` is the folder where NPM stores all installed packages and their dependencies.
- It can contain a large number of files and folders.
- We generally do not commit it to Git because:
  - It increases repository size.
  - It can be regenerated using `npm install` or `npm ci`.
  - `package.json` and `package-lock.json` are sufficient to restore the dependencies.
- We usually add `node_modules/` to `.gitignore`.

### Q11. How do you check the installed version of an NPM package? How do you check whether a newer version is available?

- To check the installed version:
  ```bash
  npm list package-name
  ```
- To check the latest available version:
  ```bash
  npm view package-name version
  ```
- To check outdated packages in the project:
  ```bash
  npm outdated
  ```

### Q12. How do you remove a dependency or devDependency from a project?

- Use the following command:
  ```bash
  npm uninstall package-name
  ```
- It removes the package from `node_modules` and updates `package.json` and `package-lock.json`.
- Example:
  ```bash
  npm uninstall axios
  ```

### Q13. How do you update an installed NPM package?

- To update packages within the version ranges specified in `package.json`:
  ```bash
  npm update
  ```
- To update a particular package to the latest version:
  ```bash
  npm install package-name@latest
  ```
- Example:
  ```bash
  npm install @playwright/test@latest
  ```

### Q14. What happens if you delete the `node_modules` folder? How can you restore the project dependencies?

- Deleting `node_modules` removes the locally installed packages.
- It does not delete `package.json` or `package-lock.json`.
- We can restore all project dependencies by executing:
  ```bash
  npm install
  ```
- In CI/CD workflows, we generally use:
  ```bash
  npm ci
  ```

### Q15. How do you install a specific version of a package?

- Use `@` followed by the required version.
- Example:
  ```bash
  npm install @playwright/test@1.55.2 --save-dev
  ```
- This installs the specified version and updates the project dependency information.

### Q16. What is the difference between `npm`, `npx`, and `node`?

- **Node.js (`node`):**
  - JavaScript runtime used to execute JavaScript code outside the browser.
  - Example:
    ```bash
    node app.js
    ```

- **NPM (`npm`):**
  - Package manager used to install, update, and manage project dependencies.
  - Example:
    ```bash
    npm install
    ```

- **NPX (`npx`):**
  - Used to execute package commands, including locally installed package executables.
  - Example:
    ```bash
    npx playwright test
    ```

- **In simple words:**
  - `node` executes JavaScript.
  - `npm` manages packages.
  - `npx` executes package commands.
