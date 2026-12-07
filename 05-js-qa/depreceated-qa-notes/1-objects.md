# JavaScript Objects - Important Interview Questions & Answers

## 1. What are Objects in JavaScript? Explain with an example.

**Answer:**

- Objects are **non-primitive** data types used to store data in **key-value pairs**.
- A single object can store different types of values such as strings, numbers, arrays, functions, and even other objects.
- Objects are stored in **Heap Memory**.

```javascript
let user = {
  name: "Vinay",
  age: 30,
  city: "Pune"
};

console.log(user.name); // Vinay
```

---

## 2. What will be the `typeof` of an Object and an Array?

**Answer:**

```javascript
let obj = {};
let arr = [];

console.log(typeof obj); // object
console.log(typeof arr); // object
```

**Points:**

- `typeof` an object is **"object"**.
- `typeof` an array is also **"object"**.
- To check whether a variable is an array, use:

```javascript
Array.isArray(arr); // true
```

---

## 3. Are Objects Primitive or Non-Primitive? Where are they stored?

**Answer:**

- Objects are **non-primitive** data types.
- Objects are stored in **Heap Memory**.
- Variables store the **reference (address)** of the object, not the actual object.

---

## 4. Create a complex object and access different types of values. How can you add, update, and delete properties from an object?

**Answer:**

```javascript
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

console.log(user.name);
console.log(user.skills[0]);
console.log(user.address.city);
console.log(user.greet());
```

---

**Answer:**

### Add

```javascript
user.country = "India";
```

### Update

```javascript
user.age = 31;
```

### Delete

```javascript
delete user.city;
```

---

## 6. Dot Notation vs Bracket Notation

**Answer:**

### Dot Notation

```javascript
console.log(user.name);
```

### Bracket Notation

```javascript
console.log(user["name"]);
```

Use **Bracket Notation** when:

- Property name is stored in a variable.
- Property contains spaces or special characters.

Example:

```javascript
let key = "name";

console.log(user[key]); // Vinay
```

---

## 7. How do you iterate over an object?

**Answer:**

Using `for...in` loop:

```javascript
for (let key in user) {
  console.log(key);
  console.log(user[key]);
}
```


## Q. What are the different ways to create objects in JavaScript?
There are several ways to create objects in JavaScript. The most commonly used methods are:
1. Using Object Literal
We can create an object directly using curly braces {} and define its properties and methods inside it.
let user = {
    name: "Lovesh",
    age: 24,
    greet: function() {
        console.log("Hello!");
    }
};

console.log(user.name); // Lovesh
user.greet(); // Hello!


2. Using Object Constructor (new Object())
We can create an empty object using the built-in Object constructor and then add properties and methods to it.
let user = new Object();

user.name = "Lovesh";
user.age = 24;

user.greet = function() {
    console.log("Hello!");
};

console.log(user.name); // Lovesh
user.greet(); // Hello!


3. Using Object.create() Method
We can create a new object using an existing object as its prototype. The newly created object inherits properties and methods from the prototype object. We can also add its own properties.

## Q - What is diff between object.keys vs object.values vs Object.enteries() 

## 8. How do you get all keys, values, and entries of an object?

## 9. How do you get the length of an object?

**Answer:**

Objects do not have a `.length` property.

Use:

```javascript
Object.keys(user).length
```

Example:

```javascript
console.log(Object.keys(user).length);
```



## Q - how to create empty object. Create an object, add property to it, then modify it, then add normal function to it, thn add array to it, then add arrow function to it,
  then use this reference inside normal function, -
  now access the variables using dot and []
  print both methods
  then modify one property and then delete one property
  

## Q - how will you merge two objects. Explain with example.


------------------------------------------------

## Q - What is Object.create() method in JS?

Object.create() is a JavaScript method used to create a new object with a specified prototype object.
It allows one object to inherit properties and methods from another object through the prototype chain

1. What does prototype mean?
A prototype is an object from which another object can inherit properties and methods.

When we use Object.create(user), JavaScript creates a new object and sets user as its prototype.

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

How does it work?
- user is the prototype of newUser.
- newUser inherits the greet() method from user.
- name is a property directly created on newUser.
- We can access inherited methods through the prototype chain.

## Q Explain **Destructuring in JavaScript**

**Destructuring** is the process of extracting values from objects or arrays and assigning them to variables.

### **1. Object Destructuring**

In object destructuring, we extract property values and store them in variables with the **same property names** by default.

We can also assign a different variable name using an alias.

**Example:**

```
const user = { name: "Lovesh", age: 24 };

// Extracting properties into variables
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

### **2. Array Destructuring**

In array destructuring, we extract elements from an array and assign them to variables based on their **position (index)**.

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
- The remaining elements are ignored because we haven't extracted them.

**Key Difference:**

| Object Destructuring                                  | Array Destructuring                            |
| ----------------------------------------------------- | ---------------------------------------------- |
| Uses `{ }` curly braces                               | Uses `[ ]` square brackets                     |
| Values are extracted using property names             | Values are extracted using positions (indexes) |
| Variable names should match property names by default | Variable names can be anything                 |


## 14. What is Object Destructuring?

**Answer:**

Object destructuring extracts properties into variables.

```javascript
let user = {
  name: "Vinay",
  age: 30
};

const { name, age } = user;

console.log(name);
console.log(age);
```

----------------------------------------------------

## Q. What is the difference between Spread Operator and Rest Parameters in JavaScript?
1. Spread Operator (...): It expands elements of an array or properties of an object into individual values. It is commonly used for copying, merging, and passing values.

Example:
const numbers = [10, 20, 30];

console.log(...numbers); // 10 20 30


2. Rest Parameters (...): It collects multiple individual function arguments into a single array. It is commonly used when we don't know how many arguments a function will receive.

Example:
function add(...numbers) {
    return numbers.reduce((sum, num) => sum + num, 0);
}

console.log(add(10, 20, 30)); // 60


Remember: Spread expands (one array into individual values), whereas Rest collects (multiple values into one array).

---------------------------------------------------

## **What is the Spread Operator in JavaScript?**

The **Spread Operator (**`...`**)** in JavaScript is used to expand elements of an array, characters of a string, or properties of an object into individual elements or properties.

It is commonly used for:

- Expanding arrays and objects.
- Creating shallow copies of arrays and objects.
- Merging arrays and objects.
- Passing array elements as individual arguments to functions.

### **1. Spread Operator with Arrays**

**A. Expanding an Array**

The spread operator expands an array into individual elements.

```
let colors = ["red", "brown"];

console.log(...colors); // red brown
```

Here, `...colors` expands the array into individual values.

**B. Copying an Array (Shallow Copy)**

We can use the spread operator to create a copy of an existing array.

```
let colors = ["red", "brown", "blue"];

let copiedColors = [...colors];

console.log(copiedColors); // ["red", "brown", "blue"]
```

Here, `copiedColors` is a new array. Changes to the original array's top-level elements do not affect the copied array.

**C. Merging Arrays**

We can merge two or more arrays into a new array using the spread operator.

```
let colors1 = ["red", "brown"];
let colors2 = ["blue", "green"];

let allColors = [...colors1, ...colors2];

console.log(allColors);
// ["red", "brown", "blue", "green"]
```

### **2. Spread Operator with Objects**

**A. Expanding Object Properties**

The spread operator expands an object's properties into another object.

```
const user = { name: "Lovesh", age: 24 };

const updatedUser = { ...user, city: "Delhi" };

console.log(updatedUser);
// { name: "Lovesh", age: 24, city: "Delhi" }
```

**B. Copying an Object (Shallow Copy)**

We can create a copy of an existing object using the spread operator.

```
const user = { name: "Lovesh", age: 24 };

const copiedUser = { ...user };

console.log(copiedUser);
// { name: "Lovesh", age: 24 }
```

Here, `copiedUser` is a new object. Updating its top-level properties will not change the original object's properties.

**C. Merging Objects**

We can merge two or more objects into a new object.

```
const userDetails = { name: "Lovesh", age: 24 };
const address = { city: "Delhi", country: "India" };

const user = { ...userDetails, ...address };

console.log(user);
// { name: "Lovesh", age: 24, city: "Delhi", country: "India" }
```

**Important:** If two objects have the same property name, the value from the object appearing later will overwrite the earlier value.

```
const user1 = { name: "Lovesh", age: 24 };
const user2 = { age: 30, city: "Delhi" };

const user = { ...user1, ...user2 };

console.log(user);
// { name: "Lovesh", age: 30, city: "Delhi" }
```

### **3. Spread Operator in Function Calls**

We can use the spread operator to pass array elements as individual function arguments.

```
function add(a, b, c) {
    return a + b + c;
}

const numbers = [10, 20, 30];

console.log(add(...numbers)); // 60
```

Here, `...numbers` expands the array into three individual arguments: `10`, `20`, and `30`.

### **4. Spread Operator with Strings**

The spread operator can also expand a string into individual characters.

```
const name = "JavaScript";

console.log(...name);
// J a v a S c r i p t
```




## 11. What is Serialization and Deserialization?

JSON is a string

whenever u transfer any json object via network, api calls or you wnat to store it somewhere, in that case JS obj is converted to JSON  string

// below is js obj
let jsObj = {
	name: "Prince"
}

// below is json string
const jsonStr = '{name: "Prince"}'

typeof jsonStr => string
tyoeof jsObj => object


Serialization:
Converting JS obj to JSON string format.
Here we are storing JS obj in json foormat , so that it camn be transfeered over network via apis.

this process is called Serialization and we use JSON.stringify(pass JS obj) method for this

const jsonStr = JSON.stringify(jsObj);
here jsonStr is now in string format


-> But now suppose you are getting some response over the network in JSON string format then we can't access preoperties of it directly.
   Betterway is to convert this JSON string data into JS object and then access the pproperties of it.
   We can do it via JSON.parser() method
   
   let jsObj = JSON.parser(jsonString);
   jere jsObj is js obj and u can access its properties now use dot notation
   
   this process is the De-serialization

## 10. `JSON.stringify()` vs `JSON.parse()`

**Answer:**

| `JSON.stringify()`                      | `JSON.parse()`                          |
| ----------------------------------------- | ----------------------------------------- |
| Converts JavaScript Object → JSON String | Converts JSON String → JavaScript Object |
| Used before sending data to APIs          | Used after receiving data from APIs       |
| Returns a string                          | Returns an object                         |

Example:

```javascript
let json = JSON.stringify(user);
let obj = JSON.parse(json);
```

## 12. How do you create a clone (copy) of an object?

**Answer:**

Using the Spread Operator:

```javascript
let copy = { ...user };
```

This creates a **shallow copy**.

For a **deep copy**:

```javascript
let deepCopy = structuredClone(user);
```

---

## 13. What is difference between Shallow Clone vs Deep Clone

**Answer:**

| Shallow Clone                           | Deep Clone                          |
| --------------------------------------- | ----------------------------------- |
| Copies only the first level             | Copies all nested levels            |
| Nested objects share the same reference | Every nested object gets a new copy |
| Created using Spread Operator (`...`) | Created using`structuredClone()`  |

#### Shallow Copy

> A **shallow copy** creates a new object only at the first level. If the object contains nested objects, those nested objects are still shared between the original and copied object.

#### Example

```javascript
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

#### Why?

> `user2` is a new object, but `address` still points to the same object in memory.

```javascript
console.log(user.address === user2.address);
```

Output

```
true
```

---

#### Deep Copy

> A **deep copy** creates completely new copies of the object, including all nested objects. Changes made to the copied object do not affect the original object.

#### Example

```javascript
let user3 = structuredClone(user);

user3.address.houseNo = 1450;

console.log(user3.address.houseNo); // 1450
console.log(user.address.houseNo);  // 1105
```

#### Why?

> `structuredClone()` creates a completely independent copy of every nested object.

```javascript
console.log(user3.address === user.address);
```

Output

```
false
```

---



---

## 15. How do you merge two objects?

**Answer:**

Using the Spread Operator:

```javascript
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
```

If both objects contain the same key, the **last object's value overwrites the previous one**.

```javascript
let obj1 = { age: 25 };
let obj2 = { age: 30 };

let merged = {
  ...obj1,
  ...obj2
};

console.log(merged.age); // 30
```

---

## 16. What is the difference between a JavaScript Object and JSON?

**Answer:**

A JavaScript object is a **non-primitive data type** that is stored in **heap memory**. It consists of **key-value pairs**, where the **key is a string (quotes are optional)** and the **value can be of any JavaScript data type**, such as string, number, boolean, object, array, function, etc.

JSON (JavaScript Object Notation) is a **text-based data interchange format** used to store and exchange data between systems. JSON files have the **`.json`** extension. Like JavaScript objects, JSON contains **key-value pairs**, but **keys must always be enclosed in double quotes**, and values can only be valid JSON data types (string, number, boolean, object, array, or `null`).

| JavaScript Object                      | JSON                                     |
| -------------------------------------- | ---------------------------------------- |
| JavaScript data structure              | Text format for data exchange            |
| Keys may or may not be in quotes       | Keys must always be in double quotes     |
| Can contain functions and`undefined` | Cannot contain functions or`undefined` |
| Used inside JavaScript                 | Used for API communication               |

Example:

```javascript
// JavaScript Object
let user = {
  name: "Vinay"
};
```

```json
{
  "name": "Vinay"
}
```

---


## 17. How do you check whether a property exists in an object?

**Answer:**

Using the `in` operator:

```javascript
console.log("name" in user); // true
console.log("salary" in user); // false
```

Or using `hasOwnProperty()`:

```javascript
console.log(user.hasOwnProperty("name")); // true
```

---

## 18. What is the difference between `==` and `===` when comparing objects?

**Answer:**

Objects are compared by **reference**, not by their values.

```javascript
let p1 = { name: "Vinay" };
let p2 = { name: "Vinay" };

console.log(p1 === p2); // false
```

```javascript
let p3 = p1;

console.log(p1 === p3); // true
```

- `p1` and `p2` are different objects in memory.
- `p1` and `p3` point to the same object.

---



## Objects.freeze() vs Objects.seal() method in JS
-----------------------------------------------

Object.freeze()` makes an object completely immutable.

- Cannot add new properties.
- Cannot update existing properties.
- Cannot delete properties.

suppose we have below object
let user = {
  name: "Vinay"
};

user.name = "Pikachu";

console.log(user); // {name:"Pikachu"} ,here we are able to modify the object properties

lets use Object.freeze() now

Object.freeze(user);

user.name = "Rahul";
user.city = "Pune";

console.log(user); {name:"Pikachu"}

// no name modification or addition of new property bcoz of Object.freeze() method.



Object.seal()` allows updating existing properties but prevents adding or deleting properties.


```javascript
let user = {
  name: "Vinay"
};

Object.seal(user);

user.name = "Rahul";     // ✅ Allowed
user.city = "Pune";      // ❌ Not Allowed
delete user.name;        // ❌ Not Allowed

console.log(user)
```



## 21. Why don't we use let, const, or var for object properties, and why don't we use the function keyword for methods?`?

**Answer:**

- An object is a collection of key-value pairs.
- let, const, and var are used only to declare variables, not object properties.
- Inside an object, we directly write the property name followed by :.
- For methods, JavaScript provides a method shorthand, so the function keyword is optional.

```javascript
const user = {
  name: "Prince",      // Property
  age: 25,             // Property

  greet() {            // Method (shorthand)
    console.log("Hello");
  }
};

you can also write

const user = {
  greet: function () {
    console.log("Hello");
  }
};

or

const user = {
  greet: () => {
    console.log("Hello");
  }
};

or 

let user = {
    
    greet(){
        console.log("Welcome sir");
    },
    age: (age) => {
        console.log("Age is ",age);
    },
    name : function(name){
        console.log("Name is ", name);
    }
}

user.greet();
user.age(34);
user.name("Pankaj")
```

