
### **Q1. What are Objects in JavaScript? Explain with an example.**

**Answer:**

- Objects are **non-primitive** data types used to store data in **key-value pairs**.
- A single object can store different types of values such as strings, numbers, arrays, functions, and even other objects.
- Objects are stored in Heap Memory, and variables hold their references.

**Example:**

```
let user = {
    name: "Vinay",
    age: 30,
    city: "Pune"
};

console.log(user.name); // Vinay
```

### **Q2. What will be the&#x20;**`typeof`**&#x20;of an Object and an Array?**

**Answer:**

```
let obj = {};
let arr = [];

console.log(typeof obj); // object
console.log(typeof arr); // object
```

**Points:**

- `typeof` an object is `"object"`.
- `typeof` an array is also `"object"`.
- To check whether a variable is an array, use `Array.isArray()`.

```
console.log(Array.isArray(arr)); // true
```

### **Q3. Are Objects Primitive or Non-Primitive? Where are they stored?**

**Answer:**

- Objects are **non-primitive** data types.
- Objects are stored in Heap Memory (as a common memory model).
- Variables store the **reference** of the object, not the actual object value.

### **Q4. What are the different ways to create objects in JavaScript?**

**Answer:**

There are three commonly used ways to create objects:

**1. Using Object Literal**

We can create an object directly using curly braces `{}` and define its properties and methods inside it.

```
let user = {
    name: "Lovesh",
    age: 24,
    greet: function() {
        console.log("Hello!");
    }
};

console.log(user.name); // Lovesh
user.greet(); // Hello!
```

**2. Using Object Constructor (**`new Object()`**)**

We can create an empty object using the built-in `Object` constructor and then add properties and methods to it.

```
let user = new Object();

user.name = "Lovesh";
user.age = 24;

user.greet = function() {
    console.log("Hello!");
};

console.log(user.name); // Lovesh
user.greet(); // Hello!
```

**3. Using&#x20;**`Object.create()`**&#x20;Method**

We can create a new object using an existing object as its prototype. The newly created object inherits properties and methods from the prototype object. We can also add its own properties.

```
const user = {
    greet: function() {
        console.log("Hello!");
    }
};

const newUser = Object.create(user);

newUser.name = "Lovesh";

console.log(newUser.name); // Lovesh
newUser.greet(); // Hello!
```

### **Q5. Create a complex object and access different types of values. How can you add, update, and delete properties from an object?**

**Answer:**

We can store different types of values inside an object, such as strings, numbers, booleans, arrays, nested objects and functions.

```
let user = {
    name: "Vinay",
    age: 30,
    isEmployee: true,
    skills: ["JavaScript", "Playwright"],
    address: {
        city: "Pune",
        pin: 411001
    },
    greet() {
        return "Hello";
    }
};

// Access properties
console.log(user.name);
console.log(user.skills[0]);
console.log(user.address.city);
console.log(user.greet());
```

**Add a property:**

```
user.country = "India";
```

**Update a property:**

```
user.age = 31;
```

**Delete a property:**

```
delete user.city;
```

### **Q6. What is the difference between Dot Notation and Bracket Notation?**

**Answer:**

Both are used to access object properties.

**1. Dot Notation**

```
console.log(user.name);
```

**2. Bracket Notation**

```
console.log(user["name"]);
```

Use **Bracket Notation** when:

- Property name is stored in a variable.
- Property contains spaces or special characters.

**Example:**

```
let key = "name";

console.log(user[key]); // Vinay
```

### **Q7. How do you iterate over an object?**

**Answer:**

We can use the `for...in` loop to iterate over the properties of an object.

```
let user = {
    name: "Vinay",
    age: 30,
    city: "Pune"
};

for (let key in user) {
    console.log(key);
    console.log(user[key]);
}
```

Here, `key` represents the property name, and `user[key]` gives its corresponding value.

### **Q8. What is the difference between&#x20;**`Object.keys()`**,&#x20;**`Object.values()`**&#x20;and&#x20;**`Object.entries()`**?**

**Answer:**

All three methods return arrays, but the contents are different.

```
let user = {
    name: "Vinay",
    age: 30,
    city: "Pune"
};

console.log(Object.keys(user));
// ["name", "age", "city"]

console.log(Object.values(user));
// ["Vinay", 30, "Pune"]

console.log(Object.entries(user));
// [["name", "Vinay"], ["age", 30], ["city", "Pune"]]
```

- `Object.keys()` – Returns an array of all keys.
- `Object.values()` – Returns an array of all values.
- `Object.entries()` – Returns an array containing key-value pairs.

### **Q9. How do you get the length of an object?**

**Answer:**

Objects do not have a `.length` property.

We can use `Object.keys()` to get all the keys and then use `.length`.

**Example:**

```
let user = {
    name: "Vinay",
    age: 30,
    city: "Pune"
};

console.log(Object.keys(user).length); // 3
```

### **Q10. How do you create an empty object, add properties and methods, and then modify or delete them?**

**Answer:**

We can create an empty object using `{}` and add properties and methods later.

```
// Create an empty object
let user = {};

// Add properties
user.name = "Lovesh";
user.age = 24;

// Add an array
user.skills = ["JavaScript", "Playwright"];

// Add a normal function
user.greet = function() {
    console.log("Hello", this.name);
};

// Add an arrow function
user.showAge = () => {
    console.log(user.age);
};

// Access properties using dot notation
console.log(user.name);

// Access properties using bracket notation
console.log(user["age"]);

// Call functions
user.greet();   // Hello Lovesh
user.showAge(); // 24

// Modify a property
user.age = 25;

// Delete a property
delete user.skills;

console.log(user);
```

**Important points:**

- `this` inside a normal function refers to the object when called as `user.greet()`.
- Arrow functions do not have their own `this`; they inherit it from the surrounding scope.
- We can add, modify and delete object properties even after creating the object.

