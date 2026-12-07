
### **Q11. How will you merge two objects? Explain with an example.**

**Answer:**

We can merge two or more objects using the **Spread Operator (**`...`**)**.

```
let obj1 = {
    name: "Vinay"
};

let obj2 = {
    age: 30
};

let merged = {
    ...obj1,
    ...obj2
};

console.log(merged);
// { name: "Vinay", age: 30 }
```

**What if both objects contain the same key?**

The value from the last object overwrites the previous value.

```
let obj1 = { age: 25 };
let obj2 = { age: 30 };

let merged = {
    ...obj1,
    ...obj2
};

console.log(merged.age); // 30
```

### **Q12. What is&#x20;**`Object.create()`**&#x20;method in JavaScript?**

**Answer:**

`Object.create()` is a JavaScript method used to create a new object with a specified prototype object.

It allows one object to inherit properties and methods from another object through the prototype chain.

**What does prototype mean?**

A prototype is an object from which another object can inherit properties and methods.

When we use `Object.create(user)`, JavaScript creates a new object and sets `user` as its prototype.

**Example:**

```
const user = {
    greet: function() {
        console.log("Hello!");
    }
};

// Creating a new object using user as its prototype
const newUser = Object.create(user);

newUser.name = "Lovesh";

console.log(newUser.name); // Lovesh

newUser.greet(); // Hello!
```

**How does it work?**

- `user` is the prototype of `newUser`.
- `newUser` inherits the `greet()` method from `user`.
- `name` is a property directly created on `newUser`.
- We can access inherited methods through the prototype chain.

### **Q13. Explain Destructuring in JavaScript.**

**Answer:**

Destructuring is the process of extracting values from objects or arrays and assigning them to variables.

**1. Object Destructuring**

In object destructuring, we extract property values and store them in variables with the same property names by default.

We can also assign a different variable name.

**Example:**

```
const user = { name: "Lovesh", age: 24 };

const { name, age } = user;

console.log(name, age); // Lovesh 24
```

**Using a different variable name (alias):**

```
const user = { name: "Lovesh", age: 24 };

const { name: userName, age: userAge } = user;

console.log(userName, userAge); // Lovesh 24
```

Here, `name` is assigned to `userName`, and `age` is assigned to `userAge`.

**2. Array Destructuring**

In array destructuring, we extract elements from an array and assign them to variables based on their position (index).

**Example:**

```
let colors = ["red", "green", "blue"];

const [first, second] = colors;

console.log(first);  // red
console.log(second); // green
```

Here:

- `first` gets the element at index `0`.
- `second` gets the element at index `1`.
- Remaining elements are ignored because we haven't extracted them.

**Key Difference:**

| Object Destructuring                                  | Array Destructuring                            |
| ----------------------------------------------------- | ---------------------------------------------- |
| Uses `{ }` curly braces                               | Uses `[ ]` square brackets                     |
| Values are extracted using property names             | Values are extracted using positions (indexes) |
| Variable names should match property names by default | Variable names can be anything                 |

### **Q14. What is the difference between Spread Operator and Rest Parameters in JavaScript?**

**Answer:**

**1. Spread Operator (**`...`**):** It expands elements of an array or properties of an object into individual values. It is commonly used for copying, merging and passing values.

**Example:**

```
const numbers = [10, 20, 30];

console.log(...numbers); // 10 20 30
```

**2. Rest Parameters (**`...`**):** It collects multiple individual function arguments into a single array. It is commonly used when we don't know how many arguments a function will receive.

**Example:**

```
function add(...numbers) {
    return numbers.reduce((sum, num) => sum + num, 0);
}

console.log(add(10, 20, 30)); // 60
```

**Remember:** Spread expands; Rest collects.

### **Q15. What is the Spread Operator in JavaScript?**

**Answer:**

The Spread Operator (`...`) in JavaScript is used to expand elements of an array, characters of a string, or properties of an object into individual elements or properties.

It is commonly used for:

- Expanding arrays and objects.
- Creating shallow copies.
- Merging arrays and objects.
- Passing array elements as individual function arguments.

**1. Spread Operator with Arrays**

**A. Expanding an Array**

```
let colors = ["red", "brown"];

console.log(...colors); // red brown
```

Here, `...colors` expands the array into individual values.

**B. Copying an Array (Shallow Copy)**

```
let colors = ["red", "brown", "blue"];

let copiedColors = [...colors];

console.log(copiedColors);
// ["red", "brown", "blue"]
```

Here, `copiedColors` is a new array.

**C. Merging Arrays**

```
let colors1 = ["red", "brown"];
let colors2 = ["blue", "green"];

let allColors = [...colors1, ...colors2];

console.log(allColors);
// ["red", "brown", "blue", "green"]
```

**2. Spread Operator with Objects**

**A. Expanding Object Properties**

```
const user = { name: "Lovesh", age: 24 };

const updatedUser = { ...user, city: "Delhi" };

console.log(updatedUser);
// { name: "Lovesh", age: 24, city: "Delhi" }
```

**B. Copying an Object (Shallow Copy)**

```
const user = { name: "Lovesh", age: 24 };

const copiedUser = { ...user };

console.log(copiedUser);
// { name: "Lovesh", age: 24 }
```

**C. Merging Objects**

```
const userDetails = { name: "Lovesh", age: 24 };
const address = { city: "Delhi", country: "India" };

const user = { ...userDetails, ...address };

console.log(user);
// { name: "Lovesh", age: 24, city: "Delhi", country: "India" }
```

**Important:** If two objects have the same property name, the value from the object appearing later will overwrite the earlier value.

**3. Spread Operator in Function Calls**

We can use the spread operator to pass array elements as individual function arguments.

```
function add(a, b, c) {
    return a + b + c;
}

const numbers = [10, 20, 30];

console.log(add(...numbers)); // 60
```

**4. Spread Operator with Strings**

The spread operator can also expand a string into individual characters.

```
const name = "JavaScript";

console.log(...name);
// J a v a S c r i p t
```

### **Q16. What is the difference between Shallow Clone and Deep Clone?**

**Answer:**

| Shallow Clone                           | Deep Clone                                                  |
| --------------------------------------- | ----------------------------------------------------------- |
| Copies only the first level             | Copies nested levels as well                                |
| Nested objects share the same reference | Nested objects get independent copies                       |
| Created using Spread Operator (`...`)   | Can be created using `structuredClone()` for supported data |

**1. Shallow Copy**

A shallow copy creates a new object only at the first level. If the object contains nested objects, those nested objects are still shared between the original and copied object.

**Example:**

```
let user = {
    name: "Prince",
    age: 34,
    address: {
        houseNo: 1105,
        city: "Noida"
    }
};

let user2 = { ...user };

user2.address.houseNo = 1106;

console.log(user.address.houseNo); // 1106
```

**Why?**

`user2` is a new object, but `address` still points to the same object.

```
console.log(user.address === user2.address);

// Output: true
```

**2. Deep Copy**

A deep copy creates independent copies of the object, including its nested objects. Changes made to the copied object do not affect the original object.

**Example:**

```
let user3 = structuredClone(user);

user3.address.houseNo = 1450;

console.log(user3.address.houseNo); // 1450
console.log(user.address.houseNo);  // 1106
```

**Why?**

`structuredClone()` creates an independent copy of the nested objects as well.

```
console.log(user3.address === user.address);

// Output: false
```

### **Q17. What is the difference between&#x20;**`JSON.stringify()`**&#x20;and&#x20;**`JSON.parse()`**?**

**Answer:**

| `JSON.stringify()`                          | `JSON.parse()`                                       |
| ------------------------------------------- | ---------------------------------------------------- |
| Converts JavaScript Object into JSON String | Converts JSON String into JavaScript value           |
| Used before sending data to APIs            | Used after receiving JSON data                       |
| Returns a string                            | Returns an object, array or corresponding JSON value |

**Example:**

```
let user = {
    name: "Prince",
    age: 30
};

// JavaScript Object to JSON String
let json = JSON.stringify(user);

console.log(typeof json); // string

// JSON String to JavaScript Object
let obj = JSON.parse(json);

console.log(typeof obj); // object
console.log(obj.name);   // Prince
```

### **Q18. What is Serialization and Deserialization?**

**Answer:**

Whenever we transfer data over a network through API calls or store it somewhere, we often convert a JavaScript object into a JSON string.

**1. Serialization**

Converting a JavaScript object into a JSON string is called Serialization.

We use `JSON.stringify()` for this.

```
// JavaScript object
let jsObj = {
    name: "Prince"
};

// Convert JS object into JSON string
const jsonStr = JSON.stringify(jsObj);

console.log(typeof jsonStr); // string
```

**2. Deserialization**

Suppose we receive JSON string data over a network. We convert that JSON string into a JavaScript object so that we can access its properties.

We use `JSON.parse()` for this.

```
// JSON string
const jsonString = '{"name": "Prince"}';

// Convert JSON string into JS object
let jsObj = JSON.parse(jsonString);

console.log(typeof jsObj); // object
console.log(jsObj.name);  // Prince
```

### **Q19. What is the difference between a JavaScript Object and JSON?**

**Answer:**

A JavaScript object is a **non-primitive data type** used to store data in key-value pairs.

JSON (JavaScript Object Notation) is a **text-based data interchange format** used to store and exchange data between systems.

| JavaScript Object                     | JSON                                      |
| ------------------------------------- | ----------------------------------------- |
| JavaScript data structure             | Text format for data exchange             |
| Keys may or may not be in quotes      | Keys must always be in double quotes      |
| Can contain functions and `undefined` | Cannot represent functions or `undefined` |
| Used inside JavaScript                | Commonly used for API communication       |

**Example:**

JavaScript Object:

```
let user = {
    name: "Vinay"
};
```

JSON:

```
{
    "name": "Vinay"
}
```

### **Q20. How do you check whether a property exists in an object?**

**Answer:**

We can use the `in` operator or `hasOwnProperty()` method.

**1. Using&#x20;**`in`**&#x20;operator:**

```
let user = {
    name: "Vinay"
};

console.log("name" in user);   // true
console.log("salary" in user); // false
```

**2. Using&#x20;**`hasOwnProperty()`**:**

```
console.log(user.hasOwnProperty("name")); // true
```

`in` checks both own and inherited properties, whereas `hasOwnProperty()` checks only properties directly present in the object.

### **Q21. What is the difference between&#x20;**`==`**&#x20;and&#x20;**`===`**&#x20;when comparing objects?**

**Answer:**

Objects are compared by **reference**, not by their values.

**Example:**

```
let p1 = { name: "Vinay" };
let p2 = { name: "Vinay" };

console.log(p1 === p2); // false
```

Although both objects have the same properties and values, they are different objects in memory.

```
let p3 = p1;

console.log(p1 === p3); // true
```

- `p1` and `p2` are different objects.
- `p1` and `p3` point to the same object.

Both `==` and `===` compare object references here.

### **Q22. What is the difference between&#x20;**`Object.freeze()`**&#x20;and&#x20;**`Object.seal()`**?**

**Answer:**

**1. Object.freeze()**

`Object.freeze()` prevents adding, updating or deleting existing properties of an object.

```
let user = {
    name: "Vinay"
};

user.name = "Pikachu";

console.log(user); // { name: "Pikachu" }

Object.freeze(user);

user.name = "Rahul";
user.city = "Pune";

console.log(user);
// { name: "Pikachu" }
```

After using `Object.freeze()`:

- Cannot add new properties.
- Cannot update existing properties.
- Cannot delete properties.

**2. Object.seal()**

`Object.seal()` allows updating existing properties but prevents adding or deleting properties.

```
let user = {
    name: "Vinay"
};

Object.seal(user);

user.name = "Rahul";     // Allowed
user.city = "Pune";      // Not allowed
delete user.name;        // Not allowed

console.log(user);
// { name: "Rahul" }
```

**Difference:**

| `Object.freeze()`                 | `Object.seal()`                |
| --------------------------------- | ------------------------------ |
| Cannot add properties             | Cannot add properties          |
| Cannot update existing properties | Can update existing properties |
| Cannot delete properties          | Cannot delete properties       |

**Note:** Both methods are shallow. Nested objects can still be modified.

### **Q23. Why don't we use&#x20;**`let`**,&#x20;**`const`**, or&#x20;**`var`**&#x20;for object properties, and why don't we use the&#x20;**`function`**&#x20;keyword for methods?**

**Answer:**

- An object is a collection of key-value pairs.
- `let`, `const`, and `var` are used to declare variables, not object properties.
- Inside an object, we directly write the property name followed by `:`.
- For methods, JavaScript provides method shorthand, so the `function` keyword is optional.

**Example:**

```
const user = {
    name: "Prince",  // Property
    age: 25,         // Property

    greet() {        // Method shorthand
        console.log("Hello");
    }
};

user.greet();
```

We can also write the method using a regular function expression:

```
const user = {
    greet: function() {
        console.log("Hello");
    }
};
```

Or using an arrow function:

```
const user = {
    greet: () => {
        console.log("Hello");
    }
};
```