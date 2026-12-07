## Q-1. What is a function in JavaScript? Where are functions stored in memory?

A function in JavaScript is a reusable block of code that performs a specific task. Instead of writing the same logic multiple times, we write it once and call it whenever needed.

Functions are **first-class objects** in JavaScript. This means they can be:

- Assigned to variables
- Passed as arguments to other functions
- Returned from other functions

**Memory:**

- Function objects are created in the **Heap Memory**.
- Their reference is stored in the execution context (stack memory).
- During the memory creation phase, **function declarations** are stored completely in memory, so they can be called before their declaration (hoisting).
- **Function expressions** and **arrow functions** behave like variables, so they are available only after the assignment is executed.

### Example

```javascript
function greet(name) {
  return `Hello ${name}`;
}

console.log(greet("Prince"));
```

**Output**

```
Hello Prince
```

---

## Q-2. What are the different ways to create a function in JavaScript? (Types of Functions)

JavaScript provides multiple ways to create functions. The most common ones are:

1. Named Function (Function Declaration)
2. Function Expression
3. Arrow Function
4. Anonymous Function
5. IIFE (Immediately Invoked Function Expression)
6. Callback Function

### Easy Trick to Remember

**N F A A I C**

👉 **"New Friends Always Ask Interesting Questions"**

- **N** → Named Function
- **F** → Function Expression
- **A** → Arrow Function
- **A** → Anonymous Function
- **I** → IIFE
- **C** → Callback Function

---

### 1. Named Function (Function Declaration)

- Declared using the `function` keyword.
- Has its own name.
- Fully hoisted, so it can be called before its declaration.

```javascript
sayHello();

function sayHello() {
    console.log("Hello");
}
```

---

### 2. Function Expression

- A function is assigned to a variable.
- The function usually doesn't have its own name.
- Cannot be called before assignment because only the variable is hoisted, not its value.

```javascript
const sayHello = function () {
    console.log("Hello");
};

sayHello();
```

Example of hoisting:

```javascript
sayHello(); // Error

const sayHello = function () {
    console.log("Hello");
};
```

It is commonly used while assigning functions to variables or object properties.

---

### 3. Arrow Function

- Introduced in ES6.
- Shorter syntax for writing functions.
- Does not have its own `this`.
- Cannot be called before its declaration.

```javascript
const add = (a, b) => a + b;

console.log(add(10, 20));
```

---

### 4. Anonymous Function

- A function without a name.
- Mostly used as a callback.

```javascript
setTimeout(function () {
    console.log("Executed");
}, 1000);
```

Here, the function passed to `setTimeout()` is an **anonymous function**.

---

### 5. IIFE (Immediately Invoked Function Expression)

- Executes immediately after it is created.
- Used to create a private scope.

```javascript
(function () {
    console.log("Runs immediately");
})();
```

---

### 6. Callback Function

- A function passed as an argument to another function.
- It is executed later when required.

```javascript
function greet(name, callback) {
    console.log("Hello " + name);
    callback();
}

function welcome(){
    console.log("Welcome to India");
}

// calling greet function
greet("Prince", welcome);

// or

greet("Prince", function () {
    console.log("Welcome!");
});
```

---

## Q-3. What is a Higher-Order Function?

A **Higher-Order Function (HOF)** is a function that either:

- Accepts another function as an argument, or
- Returns another function.

Higher-order functions make code more reusable and readable.

Common examples are:

- `map()`
- `filter()`
- `reduce()`
- `forEach()`
- `sort()`

These are higher-order functions because they accept a callback function.

### Example

```javascript
const numbers = [1, 2, 3];

const doubled = numbers.map(num => num * 2);

console.log(doubled);
```

**Output**

```
[2, 4, 6]
```

Here:

- `map()` is the Higher-Order Function.
- `num => num * 2` is the callback function.

---

## Q-4. Why can normal functions be called before their declaration, but not function expressions or arrow functions?

This happens because of **hoisting**.

A **function declaration** is completely hoisted during the memory creation phase, so JavaScript already knows about the function before executing the code.

- A function declaration (named function using function keyword) is fully hoisted — meaning both the function's name AND its entire body/definition are moved to the top of the scope during compilation.
- So JS already knows the complete function before execution starts, and it can be called anywhere, even above where it's written.

```javascript
sayHello();

function sayHello() {
    console.log("Hello");
}
```

This works because the complete function is available in memory.

On the other hand, **function expressions** and **arrow functions** are assigned to variables.

Only the variable is hoisted, not its value. Until the assignment is executed, the variable is in the **Temporal Dead Zone (TDZ)** if declared with `let` or `const`.

- A function expression or arrow function is assigned to a variable (const/let/var).
- Only the variable declaration is hoisted, not the function assigned to it.
- The variable exists in memory but holds undefined (for var) or is in the "temporal dead zone" (for let/const) until the actual line of code runs and assigns the function to it.

```javascript
sayHello(); // Error

const sayHello = () => {
    console.log("Hello");
};
```

---

## Q-5. What are arrow functions and how are they different from normal functions?

Arrow functions were introduced in **ES6** and provide a shorter syntax for writing functions.

- Normal functions have their own this binding and their own arguments object,
- while arrow functions don't have their own this — they inherit this from the surrounding (lexical) scope, and they don't have an arguments object either.

The biggest difference is that **arrow functions do not have their own `this`**, whereas normal functions do.

| Normal Function            | Arrow Function                     |
| -------------------------- | ---------------------------------- |
| Uses`function` keyword   | Uses`=>` syntax                  |
| Has its own`this`        | Inherits`this` from parent scope |
| Can be used as constructor | Cannot be used as constructor      |
| Has`arguments` object    | Does not have`arguments` object  |

### Example


```javascript
// lets show how arrow funs and normal function examples
// then show examples how named function have their own this but arrow fun not and it takes from surrounding lexical scope

```

---


## Q-6. What are default parameters and rest parameters?

### Default Parameters

Default parameters allow us to assign a default value if no argument is passed.

```javascript
function greet(name = "Guest") {
    console.log("Hello " + name);
}

greet();
```

Output

```
Hello Guest
```

---

### Rest Parameters

Rest parameters allow us to collect multiple arguments into a single array.
Allows a function to accept an indefinite number of arguments as an array, using ...
Useful when we don't know in advance how many arguments will be passed.
Key point to mention in interview: Rest parameter must always be the last parameter in the function signature, since it collects "the rest" of the arguments.

```javascript
function sum(...numbers) {
    return numbers.reduce((a, b) => a + b);
}

console.log(sum(10, 20, 30));
```

Output

```
60
```

```javascript
function example(first, ...rest) {
  console.log(first); // first argument
  console.log(rest);  // array of remaining arguments
}
example(1, 2, 3, 4); // first = 1, rest = [2, 3, 4]
```

---

## Q-8. What is an Async Function?

An async function is a function declared with the async keyword that always returns a Promise, and allows us to use the await keyword inside it to pause execution until a Promise resolves — making asynchronous code look and behave like synchronous code (easier to read than .then() chains).

```javascript
async function fetchData() {
    const data = await fetch("https://api.example.com/users");
    console.log(await data.json());
}
```

Async/await makes asynchronous code easier to read and write compared to Promise chaining.

---

## Q-9. What is a Generator Function?

A **generator function** is a special function that can pause and resume its execution.

It is declared using `function*` and uses the `yield` keyword.

```javascript
function* numbers() {
    yield 1;
    yield 2;
    yield 3;
}

const gen = numbers();

console.log(gen.next());
console.log(gen.next());
```

Output

```
{ value: 1, done: false }
{ value: 2, done: false }
```

Generators are useful when we want to generate values one at a time instead of all at once.

---

## Q-10. What is Closure? Give a real-time example.

### **What is a Closure in JavaScript?**

\- A closure is created when an inner function remembers and accesses variables from its outer function, even after the outer function has finished execution.

### **Example**

```
function counter() {
    let count = 0;

    return function () {
        count++;
        console.log(count);
    };
}

const increment = counter();

increment();
increment();
increment();
```

**Output:**

```
1
2
3
```

### **Let's understand the execution step by step:**

1. We have an outer function `counter()` with a variable `count` initialized to `0`.
2. The outer function returns another function (inner function).
3. The inner function accesses the outer function's variable `count`, increments it by 1 and prints its value.
4. We call `counter()` and assign the returned inner function to the `increment` variable.
5. **First call –&#x20;**`increment()`
   - The inner function executes.
   - It increments `count` from 0 to 1 and prints `1`.
6. **Second call –&#x20;**`increment()`
   - Even though the outer function `counter()` has finished execution, the inner function still remembers the outer function's variable `count`.
   - It remembers the previous value `1`, increments it to `2` and prints `2`.
7. **Third call –&#x20;**`increment()`
   - Similarly, the inner function remembers the previous value `2`.
   - It increments it to `3` and prints `3`.

**Important point:**

- Normally, we might expect the outer function's variables to become unavailable after its execution finishes.
- But because the inner function maintains a reference to the outer function's lexical environment, the `count` variable remains accessible.
- This behaviour is called a **Closure**.

## Q-11. What is the `this` keyword in JavaScript?

- this keyword refers to the context in which a function is used.

- Its purpose is to allow functions to access and manipulate data within their execution context.

- In different contexts, this keyword behaves differently.

- In interview, the easiest way to explain: this refers to the object that is calling the function.

1. this inside an object
- When a regular function is called as an object method, this refers to that object.
- In the below example:
  - fullName is a function expression.
  - We are calling it as an object method using person.fullName().
  - Therefore, this refers to the person object.
  
let person = {
    firstName: 'John',
    lastName: 'Doe',

    fullName: function() {
        return this.firstName + " " + this.lastName;
    }
};

console.log(person.fullName()); // John Doe


2. this inside a class
- Inside a class, this refers to the current object (instance) of the class.
- It allows us to access the object's properties and methods.

class Person {
    constructor(firstName) {
        this.firstName = firstName;
    }

    greet() {
        console.log("Hello " + this.firstName);
    }
}

const person1 = new Person("John");

person1.greet(); // Hello John

- Here, this refers to the current object person1.
- this.firstName accesses the property of that object.
3. this inside an arrow function
- Arrow functions don't have their own this.
- They inherit this from their surrounding scope.
- This is called lexical this.


 ## What is function currying? Explain with an example.

 - Suppose we have below function with two parameters that returns sum of two nums and we are passing numbers are arguments
function add(x,y){
	return x+y;
}

console.log(add(10,10)); // 20


// in above function we are passing both the parameters as once
// but with help of currying, we can pass these parameters one by one

function add(x){
  return function(y){
    return x + y;
  }
}

const addTwo = add(2); // here we are passing outer fun add parameter x val
console.log(addTwo(2));//4 // here we are passing another fun parameter

console.log();

// we can also pass the both the parameters togethoer
console.log(add(20)(20)) // 40

 ## What are `call()`, `apply()` and `bind()` methods? What is the difference between them?

 
These are built-in JS functions and are used to control the value of this within the functions
and to pass the arguments to functions in diff way.

const obj = {
  name: "John"
}

function greet(message){
  console.log(`${message} - ${this.name}`)
}

// we are going to control value of this with help of call method
// we will call greet with first param obj that will be context for greet
// this and second parameter will be assignemnt for message

greet.call(obj, "Hello") // Hello - John

console.log();

// apply method is similar to call method but it accepts the args as an array

greet.apply(obj, ["Hello"]) // Hello - John

console.log();

// bind function returns the new function wch allows us to set the value
/// of this and optionally some initial args

const bindFunction = greet.bind(obj);
bindFunction("Hi"); // Hi - John

