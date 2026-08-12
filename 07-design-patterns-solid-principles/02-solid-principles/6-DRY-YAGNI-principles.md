
# YAGNI, DRY & SOLID Principles

## 1. YAGNI (You Aren't Gonna Need It)

**Full Form:** You Aren't Gonna Need It

**Core Idea:** Avoid over-engineering. Don't develop features that *might* be used in the future if they're not needed NOW.

### Key Points

- Build only what's required today
- Avoid unnecessary complexity
- Reduces technical debt
- Faster development and maintenance

### Automation Framework Example

❌ **Over-Engineering (YAGNI Violation):**

```typescript
// Framework supports AWS, GCP, AZURE but team only uses AWS
class CloudConnector {
  connectAWS() { }
  connectGCP() { }      // Not needed now
  connectAZURE() { }    // Not needed now
}

// Data-driven testing from CSV, JSON, Excel but team only uses CSV
class DataProvider {
  readFromCSV() { }
  readFromJSON() { }    // Not needed now
  readFromExcel() { }   // Not needed now
  readFromDatabase() { } // Not needed now
}

// Reporting to Allure, TestNG, Cucumber but team uses only Allure
class Reporter {
  allureReport() { }
  testngReport() { }    // Not needed now
  cucumberReport() { }  // Not needed now
}
```

✅ **YAGNI Principle (Minimal & Focused):**

```typescript
// Only AWS support - add GCP/AZURE when actually needed
class CloudConnector {
  connectAWS() { }
}

// Only CSV support - add JSON/Excel when actually needed
class DataProvider {
  readFromCSV() { }
}

// Only Allure reporting
class Reporter {
  allureReport() { }
}
```

---

## 2. DRY (Don't Repeat Yourself)

**Full Form:** Don't Repeat Yourself

**Core Idea:** Avoid writing duplicate code. Create reusable, common methods instead of each team member writing their own.

### Key Points

- One piece of logic in ONE place
- Easier to maintain and update
- Reduces bugs and inconsistencies
- Improves code quality

### Automation Testing Example

❌ **DRY Violation (Duplicate Checkout Validation):**

```typescript
// Team Member 1 - Cart Flow
class CartFlow {
  validateCheckout() {
    if (!email) throw new Error('Email required');
    if (!password) throw new Error('Password required');
    if (!address) throw new Error('Address required');
    if (!cardNumber) throw new Error('Card required');
    // Proceed with checkout
  }
}

// Team Member 2 - Payment Flow
class PaymentFlow {
  validateCheckout() {
    if (!email) throw new Error('Email required');
    if (!password) throw new Error('Password required');
    if (!address) throw new Error('Address required');
    if (!cardNumber) throw new Error('Card required');
    // Proceed with checkout
  }
}

// Team Member 3 - Subscription Flow
class SubscriptionFlow {
  validateCheckout() {
    if (!email) throw new Error('Email required');
    if (!password) throw new Error('Password required');
    if (!address) throw new Error('Address required');
    if (!cardNumber) throw new Error('Card required');
    // Proceed with checkout
  }
}

// Team Member 4 - Gift Card Flow
class GiftCardFlow {
  validateCheckout() {
    if (!email) throw new Error('Email required');
    if (!password) throw new Error('Password required');
    if (!address) throw new Error('Address required');
    if (!cardNumber) throw new Error('Card required');
    // Proceed with checkout
  }
}
```

✅ **DRY Principle (Centralized, Reusable):**

```typescript
// Shared validation utility
class CheckoutValidator {
  static validateCheckout(email: string, password: string, address: string, cardNumber: string) {
    if (!email) throw new Error('Email required');
    if (!password) throw new Error('Password required');
    if (!address) throw new Error('Address required');
    if (!cardNumber) throw new Error('Card required');
    return true;
  }
}

// All team members use the same method
class CartFlow {
  validateCheckout(data) {
    CheckoutValidator.validateCheckout(data.email, data.password, data.address, data.cardNumber);
    // Proceed with checkout
  }
}

class PaymentFlow {
  validateCheckout(data) {
    CheckoutValidator.validateCheckout(data.email, data.password, data.address, data.cardNumber);
    // Proceed with checkout
  }

class SubscriptionFlow {
  validateCheckout(data) {
    CheckoutValidator.validateCheckout(data.email, data.password, data.address, data.cardNumber);
    // Proceed with checkout
  }
}

class GiftCardFlow {
  validateCheckout(data) {
    CheckoutValidator.validateCheckout(data.email, data.password, data.address, data.cardNumber);
    // Proceed with checkout
  }
}
```

### Benefits of DRY

- Change validation logic once → applies everywhere
- Bug fixes in one place
- Consistent behavior across all flows
- Easier testing and maintenance

---

## 3. SOLID Principles

**5 Design Principles for Better Code Quality**

### S - Single Responsibility Principle (SRP)

- A class should have **only ONE reason to change**
- One class = One responsibility

```typescript
// ❌ Multiple responsibilities
class UserService {
  getUser() { }          // User logic
  sendEmail() { }        // Email logic
  logActivity() { }      // Logging logic
}

// ✅ Single responsibility
class UserService {
  getUser() { }
}
class EmailService {
  sendEmail() { }
}
class LoggerService {
  logActivity() { }
}
```

### O - Open/Closed Principle (OCP)

- Open for **extension**, closed for **modification**
- Add new features without modifying existing code

```typescript
// ❌ Violates OCP - modify existing class for new reporter
class Reporter {
  report(type: string) {
    if (type === 'allure') { /* allure logic */ }
    if (type === 'testng') { /* testng logic */ }
    if (type === 'cucumber') { /* cucumber logic */ } // Need to modify class
  }
}

// ✅ Open for extension
abstract class Reporter {
  abstract report(): void;
}
class AllureReporter extends Reporter {
  report() { /* allure */ }
}
class TestNGReporter extends Reporter {
  report() { /* testng */ }
}
```

### L - Liskov Substitution Principle (LSP)

- Child class should be **substitutable** for parent class
- Don't break parent contract in child class

```typescript
// ❌ Violates LSP
class Browser {
  launch() { }
}
class HeadlessBrowser extends Browser {
  launch() { throw new Error('Headless mode not supported'); } // Breaks contract
}

// ✅ LSP - child respects parent contract
class Browser {
  launch() { }
}
class HeadlessBrowser extends Browser {
  launch() { /* works fine */ }
}
```

### I - Interface Segregation Principle (ISP)

- Clients should not depend on interfaces they don't use
- Create **specific interfaces**, not general ones

```typescript
// ❌ Fat interface
interface TestRunner {
  runTests(): void;
  generateReport(): void;
  sendEmail(): void;
  uploadToCloud(): void;
}

// ✅ Segregated interfaces
interface TestExecutor {
  runTests(): void;
}
interface ReportGenerator {
  generateReport(): void;
}
interface Notifier {
  sendEmail(): void;
}
```

### D - Dependency Inversion Principle (DIP)

- Depend on **abstractions**, not concrete classes
- High-level modules should not depend on low-level modules

```typescript
// ❌ Tight coupling
class Test {
  browser = new ChromeBrowser(); // Direct dependency
}

// ✅ Depend on abstraction
interface IBrowser {
  launch(): void;
}
class Test {
  constructor(browser: IBrowser) {
    this.browser = browser; // Loosely coupled
  }
}
```

---

## Summary Table

| Principle       | Focus                          | Goal                   |
| --------------- | ------------------------------ | ---------------------- |
| **YAGNI** | Don't add unnecessary features | Keep code minimal      |
| **DRY**   | Don't repeat logic             | Keep code maintainable |
| **SRP**   | One responsibility per class   | Better organization    |
| **OCP**   | Extend, don't modify           | Easier to add features |
| **LSP**   | Child respects parent contract | Reliable inheritance   |
| **ISP**   | Specific interfaces            | Cleaner dependencies   |
| **DIP**   | Depend on abstractions         | Loose coupling         |
