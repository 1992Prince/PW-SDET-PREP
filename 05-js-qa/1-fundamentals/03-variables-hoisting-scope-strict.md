# JavaScript – Variables, Hoisting, Scope and Strict Mode

## Q1. What is the difference between `var`, `let` and `const`?

In JavaScript, we use 3 keywords for variable declaration: `var`, `let` and `const`.

### 1. Scope

- `var` is **function-scoped**.
- `let` and `const` are **block-scoped**.
- Block means code written inside `{ }`, such as `if`, `for`, etc.

**Example:**

```javascript
function test() {
    if (true) {
        var a = 10;
        let b = 20;
        const c = 30;
    }

    console.log(a); // 10
    console.log(b); // ReferenceError
    console.log(c); // ReferenceError
}
```

- `var` is accessible outside the `if` block but within the function.
- `let` and `const` are accessible only inside the block where they are declared.

### 2. Redeclaration and Reassignment

- **Redeclaration:** Declaring the same variable again.
- **Reassignment:** Changing the value of an already declared variable.

**var: Allows both redeclaration and reassignment.**

```javascript
var a = 10;
var a = 20; // Redeclaration allowed

a = 100;    // Reassignment allowed
```

**let: Does not allow redeclaration but allows reassignment.**

```javascript
let a = 10;
// let a = 20; // SyntaxError: Already declared

a = 30; // Reassignment allowed
```

**const: Does not allow redeclaration or reassignment.**

```javascript
const a = 10;
// a = 20; // TypeError: Assignment to constant variable
```

- `const` variables must be initialized during declaration.
- Objects and arrays declared using `const` can still be modified, but cannot be reassigned.

### 3. Hoisting

- `var` is hoisted and initialized with `undefined`.
- `let` and `const` are also hoisted but remain in the Temporal Dead Zone (TDZ) until their declaration is executed.

**Example:**

```javascript
console.log(a); // undefined
var a = 10;
```

```javascript
console.log(b); // ReferenceError
let b = 20;
```

```javascript
console.log(c); // ReferenceError
const c = 30;
```

---

## Q2. What is Hoisting?

- Hoisting is JavaScript behaviour of moving variable and function declarations to the top of their scope before execution.

### 1. var

- `var` declarations are hoisted and initialized with `undefined`.
- Accessing them before declaration does not throw an error.

```javascript
console.log(a); // undefined
var a = 10;
```

### 2. let and const

- `let` and `const` declarations are also hoisted but remain in the Temporal Dead Zone (TDZ).
- Accessing them before initialization throws a ReferenceError.

```javascript
console.log(a); // ReferenceError
let a = 10;
```

### 3. Function declarations

- Named function declarations are fully hoisted, including their function body.
- Therefore, we can call them before their declaration.

```javascript
sayHello(); // say-hello

function sayHello() {
    console.log("say-hello");
}
```

### 4. Function expressions and arrow functions

- They follow the hoisting rules of the variable keyword (`var`, `let` or `const`) used to declare them.
- The function value is assigned only when execution reaches the assignment.

**var example:**

```javascript
console.log(greet); // undefined

var greet = function() {
    console.log("Hello");
};

greet(); // Hello
```

**let/const example:**

```javascript
// greet(); // ReferenceError

const greet = () => {
    console.log("Hello");
};
```

---

## Q3. Can normal functions be hoisted?

- Yes, normal function declarations are fully hoisted.
- Both the function name and function body are available before the declaration.
- Therefore, we can call a function before its declaration.

**Example:**

```javascript
greet(); // Hello

function greet() {
    console.log("Hello");
}
```

- This is called **Function Declaration Hoisting**.

---

## Q4. What is TDZ (Temporal Dead Zone)?

- TDZ is a period during which `let` and `const` variables cannot be accessed before their initialization.
- It was introduced in ES6 to prevent accessing variables before they are initialized.

**Example:**

```javascript
console.log(a); // ReferenceError

let a = 10;
```

---

## Q5. What is Scope in JavaScript?

- Scope defines where variables can be accessed in JavaScript.
- JavaScript has three commonly discussed types of scope:

### 1. Global Scope

- Variables declared outside functions and blocks are accessible throughout their applicable global/module scope.

```javascript
let a = 10;

function test() {
    console.log(a); // 10
}
```

### 2. Function Scope

- Variables declared inside a function are accessible only within that function.

```javascript
function test() {
    let a = 10;
    console.log(a); // 10
}

test();

console.log(a); // ReferenceError
```

### 3. Block Scope

- Variables declared using `let` and `const` inside a block `{}` are accessible only within that block.

```javascript
if (true) {
    let a = 10;
    const b = 20;
}

console.log(a); // ReferenceError
console.log(b); // ReferenceError
```

- Note: `var` does not follow block scope; it follows function scope.

---

## Q6. What are global variables?

- Global variables are variables declared in the global scope.
- They can be accessed from different functions and blocks within their applicable scope.
- We can declare global variables using `var`, `let` or `const` outside functions and blocks.

**Example:**

```javascript
let browser = "Chromium";

function launchBrowser() {
    console.log(browser);
}

function closeBrowser() {
    console.log(browser);
}

launchBrowser(); // Chromium
closeBrowser();  // Chromium
```

- Both functions can access the global variable `browser`.

## Q7. What happens when we declare a variable without using `var`, `let` or `const`?

- In non-strict mode, assigning a value to an undeclared variable creates a property on the global object.
- This can lead to unexpected global variables and naming conflicts.
- In strict mode, assigning to an undeclared variable throws a ReferenceError.

**Example – Non-strict mode:**

```javascript
function test() {
    name = "John";
}

test();

console.log(name); // John (in a non-strict script)
```

**Example – Strict mode:**

```javascript
"use strict";

function test() {
    name = "John"; // ReferenceError
}

test();
```

- Always use `var`, `let` or `const` when declaring variables.

## Q8. What is strict mode (`'use strict'`)?

- Strict Mode was introduced in ES5 (ECMAScript 5).
- It defines that JavaScript code should be executed in strict mode.
- It helps identify common coding mistakes and prevents certain bad practices.
- Strict Mode is enabled by adding "use strict"; at the beginning of a script or a function.
- With Strict Mode, we cannot assign values to undeclared variables.

**Example:**

```javascript
"use strict";

x = 3.14; // ReferenceError: x is not defined
// Here, x is not declared using var, let or const, so JavaScript throws a ReferenceError.
```

- What happens without Strict Mode?

```javascript
x = 3.14;

console.log(x); // 3.14
```

- In non-strict mode, assigning a value to an undeclared variable creates a property on the global object.
- This can result in unexpected global variables and naming conflicts.