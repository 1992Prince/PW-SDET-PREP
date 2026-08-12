# TypeScript Revision Guide - Complete Q&A

A comprehensive revision guide for TypeScript fundamentals with practical examples for interview prep.

---

## 1. What is TypeScript? Difference between TS and JS?

### TypeScript

- **Superset of JavaScript** that adds type-checking on top of JS
- Gets **compiled down to plain JavaScript** (browsers & Node.js only understand JS)
- Catches errors at **compile time**, not runtime
- Optional types — you don't have to use them everywhere

### Key Differences

| Feature         | JavaScript      | TypeScript             |
| --------------- | --------------- | ---------------------- |
| Typing          | Dynamic typing  | Static typing          |
| Compilation     | No compile step | Requires compilation   |
| Error Detection | Runtime errors  | Compile-time errors    |
| IDE Support     | Basic           | Excellent autocomplete |
| Learning Curve  | Easier          | Steeper                |

---

## 2. `npm` vs `npx` — Difference

### `npm` (Node Package Manager)

- Used to **install** packages globally or locally
- Stores packages in `node_modules/`
- Manages dependencies and versions

```bash
npm install typescript
npm install -g typescript  # global install
```

### `npx` (Node Package Execute)

- Used to **execute** CLI tools of a package without installing globally
- Downloads and runs package temporarily
- Useful for one-off commands
- Saves disk space

```bash
npx create-react-app my-app
npx typescript@latest --version
```

**When to Use:**

- `npm install` → Adding permanent dependency
- `npx command` → Running a tool one time

---

## 3. If We Already Have `package.json`, What Is `package-lock.json` For?

- **Records exact versions** of all packages installed (including nested dependencies)
- Ensures every developer/environment gets **same exact versions**
- Without it, `npm install` might install different patch/minor versions
- Improves **reproducibility** and prevents "works on my machine" issues
- Automatically generated and updated by npm
- **Should be committed** to version control
- Lock file has **priority over package.json** during install

### Example

```json
// package.json
"dependencies": {
  "react": "^18.0.0"  // accepts 18.x.x
}

// package-lock.json
"react": {
  "version": "18.2.5"  // exact version locked
}
```

---

## 4. What is `tsconfig.json`? Why generate it? What happens without it?

### Overview

- Configuration file that **tells TypeScript compiler how to behave**
- Specifies strictness rules, source/output paths, target JS version
- Essential for any TypeScript project
- It is kept at root level of project and have below components.

### Key Components

| Option              | Purpose                              | Example                      |
| ------------------- | ------------------------------------ | ---------------------------- |
| `target`          | Which JS version to compile to       | `"ES2020"`, `"ES2015"`   |
| `module`          | Module system to use                 | `"commonjs"`, `"esnext"` |
| `rootDir`         | Where source`.ts` files live       | `"./src"`                  |
| `outDir`          | Where compiled`.js` files go       | `"./dist"`                 |
| `strict`          | Enable all strict type-checking      | `true`                     |
| `skipLibCheck`    | Skip type-checking of`.d.ts` files | `true`                     |
| `esModuleInterop` | CommonJS/ES6 modules compatibility   | `true`                     |

### Example `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "skipLibCheck": true,
    "esModuleInterop": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Why Generate It?

- Without it, TypeScript doesn't know how to compile your code
- Compiler assumes defaults (might not match your needs)
- Required for project consistency

### What Happens Without It?

- TypeScript uses default settings
- May compile to wrong JS version
- No control over strictness
- IDE may not provide proper support

---

## 5. What are Types in TypeScript? List the different types?

### Primitive Types

- **`string`** — text values
- **`number`** — integers and decimals
- **`boolean`** — true/false
- **`void`** — function returns nothing
- **`null`** — explicit nothing
- **`undefined`** — variable declared but not assigned

### Complex Types

- **`array`** — collection of same/mixed types
- **`tuple`** — fixed-size, fixed-type collection
- **`object`** — key-value pairs
- **`union`** — multiple possible types
- **`enum`** — named set of constants

### Special Types

- **`any`** — turns off type-checking (risky)
- **`unknown`** — any value, but type-safe
- **`never`** — function never returns normally

### Examples

```typescript
let name: string = "Prince";
let age: number = 28;
let active: boolean = true;
let arr: string[] = ["a", "b"];
let tuple: [string, number] = ["test", 1];
let id: string | number = 123;
```

---

## 6. Difference between `any` and `unknown`

### `any` ❌ (Risky)

- Completely turns off type-checking for that variable
- Can assign and use it any way you want
- **Defeats purpose of TypeScript**
- Easy but dangerous

### `unknown` ✅ (Safe)

- Safer version of `any`
- You can store any value in it
- **Must narrow/check type before using it**
- TypeScript forces type safety

### Comparison with Examples

```typescript
// any — NO safety checks
let a: any = "hello";
a = 100;
a.toUpperCase(); // ✅ allowed, but WRONG & risky!

// unknown — ENFORCES type safety
let b: unknown = "hello";
b = 100;
b.toUpperCase(); // ❌ Error: must check type first

// Type narrowing with unknown
if (typeof b === "string") {
  b.toUpperCase(); // ✅ Now safe
}
```

### Key Difference

| Feature              | `any`  | `unknown`              |
| -------------------- | -------- | ------------------------ |
| Type-checking        | ❌ Off   | ✅ On                    |
| Use without checking | ✅ Yes   | ❌ No                    |
| Safety               | ❌ Low   | ✅ High                  |
| Best Practice        | ❌ Avoid | ✅ Use instead of`any` |

---

## 7. Difference between `void` and `never`

### `void`

- Function **doesn't return anything meaningful**
- Just **completes/exits normally**
- Used for functions that perform actions, not return values
- Return value is `undefined`

### `never`

- Function **never completes normally**
- Either **throws an error always**, or loops forever
- Dead code path
- Used for error handlers or infinite loops

### Comparison with Examples

```typescript
// void — returns nothing but exits normally
function logMessage(msg: string): void {
  console.log(msg);
  // implicitly returns undefined
}

// never — throws error (never returns)
function throwError(msg: string): never {
  throw new Error(msg);
}

// never — infinite loop (never returns)
function infiniteLoop(): never {
  while (true) {
    console.log("looping...");
  }
}

// Practical example
function handleError(code: number): never {
  console.error(`Error code: ${code}`);
  process.exit(1); // never returns to caller
}
```

### Key Difference

| Aspect          | `void`          | `never`             |
| --------------- | ----------------- | --------------------- |
| Function exits? | ✅ Yes            | ❌ No                 |
| Returns value?  | No (undefined)    | Never                 |
| Use case        | Regular functions | Error handlers, loops |

---

## 8. How is a Tuple Different from an Array?

### Array

- **Variable length** — can add/remove elements
- **Homogeneous** — typically same type elements
- Type is flexible
- Syntax: `string[]` or `(string \| number)[]`

### Tuple

- **Fixed length** — size is defined upfront
- **Heterogeneous** — can have different types at each position
- **Cannot add elements** beyond defined length
- Strict type per position

### Detailed Comparison

| Feature       | Array      | Tuple                 |
| ------------- | ---------- | --------------------- |
| Length        | Variable   | Fixed                 |
| Element Types | Same/Mixed | Specific per position |
| Add Elements  | ✅ Yes     | ❌ No                 |
| Type Safety   | Loose      | Strict                |

### Examples

```typescript
// Array — any number of strings
let colors: string[] = ["red", "blue"];
colors.push("green"); // ✅ allowed, length grows

// Tuple — exactly 2 elements: string & number
let user: [string, number] = ["Prince", 28];
user.push("extra"); // ❌ Error: tuple length is fixed
user[0] = "John";   // ✅ allowed (reassign)
user[1] = 30;       // ✅ allowed (reassign)

// Tuple with optional element
let response: [string, number?] = ["success"];
// ✅ allowed (second element is optional)

// Tuple with named elements (readability)
let employee: [name: string, id: number] = ["Prince", 1001];

// Array with mixed types
let mixed: (string | number)[] = ["hello", 42, "world"];
```

---

## 9. What is a Union Type?

### Definition

- Variable can hold **multiple different types**
- Allows flexibility while maintaining type safety
- Defined using **pipe `|` symbol**
- Works for variables, arrays, function parameters, etc.

### Syntax

```typescript
let variable: Type1 | Type2 | Type3;
```

### Examples

#### Variable with Union

```typescript
let id: string | number;
id = "ABC123"; // ✅
id = 123;      // ✅
id = true;     // ❌ Error
```

#### Array of Union

```typescript
let mixed: (string | number)[] = ["hello", 42, "world"];
```

#### Function Parameter

```typescript
function printId(id: string | number) {
  if (typeof id === "string") {
    console.log(id.toUpperCase());
  } else {
    console.log(id + 1);
  }
}

printId("ABC");   // ✅
printId(123);     // ✅
```

#### Literal Union (Specific Values)

```typescript
let status: "active" | "inactive" | "pending" = "active";
status = "active";    // ✅
status = "unknown";   // ❌ Error
```

#### Multiple Types

```typescript
let result: string | number | boolean = "success";
```

---

## 10. Variable Examples of Particular Types

### Primitive Variables

```typescript
let name: string = "Prince";
let age: number = 28;
let isActive: boolean = true;
let nothing: void = undefined;
```

### Array of String

```typescript
let colors: string[] = ["red", "blue", "green"];
let frameworks: Array<string> = ["React", "Vue", "Angular"];
```

### Array of Number

```typescript
let scores: number[] = [10, 20, 30];
let prices: Array<number> = [99.99, 199.99];
```

### Array of Boolean

```typescript
let flags: boolean[] = [true, false, true];
```

### Union Type

```typescript
let id: string | number = 123;
let status: "active" | "inactive" | "pending" = "active";
```

### Tuple

```typescript
let user: [string, number] = ["Prince", 28];
let response: [string, number, boolean] = ["success", 200, true];
```

### Tuple with Optional

```typescript
let data: [string, number?] = ["test"];
let config: [string, number, boolean?] = ["test", 42];
```

### Mixed Union in Array

```typescript
let mixed: (string | number | boolean)[] = ["hello", 42, true];
```

---

## 11. What is an Object Type in TypeScript? How can you create an object in different ways?

### Definition

- Structure that **defines key-value pairs with specific types**
- Can be created via **inline types**, **`type` keyword**, or **`interface` keyword**

### Method 1: Inline Type

```typescript
let user: { name: string; age: number } = {
  name: "Prince",
  age: 28
};
```

### Method 2: Type Alias

```typescript
type User = {
  name: string;
  age: number;
  email?: string; // optional
};

let user: User = {
  name: "Prince",
  age: 28
};
```

### Method 3: Interface

```typescript
interface User {
  name: string;
  age: number;
  email?: string;
}

let user: User = {
  name: "Prince",
  age: 28
};
```

---

## 12. What is the difference between `type` and `interface` in TypeScript?

- Both type alias and interface can define the structure/shape of an object.
- Declaration merging — major difference:
  With interface, we can declare multiple interfaces with the same name, and TypeScript merges them.
  With type, we cannot declare multiple type aliases with the same name
- type is more flexible — it can represent not only objects but also unions, intersections, primitives, tuples, etc.
- interface is mainly designed for object/class contracts and is commonly used when defining the structure that a class or object should follow


### Examples



#### interface — Object

```typescript
interface User {
    name: string;
}

interface User {
    age: number;
}

// Merged automatically
const user: User = {
    name: "John",
    age: 30
};
```
#### But with type

```typescript
type User = {
    name: string;
};

// ❌ Error: Duplicate identifier 'User'
type User = {
    age: number;
};
```


---

## 13. What is Record in TypeScript

- Record is a TypeScript utility type used to create an object type where:

All keys are of type K
All values are of type V

```
let user: Record<string, number> = {
    "maths": 100,
    "english": 200,
    "bed": 300,
    "cat": 500 
}
```

- It is somewhat similar to a Map-like key-value structure, but Record is a TypeScript type utility, 
and map is a runtime data structure.
- Record usually used with objects {} and map is created using new Map()
- Record don't have any runtime methods but Map data structure provide like set(), get(), has() etc.
---

## 14. What is a `readonly` Property?

- readonly is used to make a property assignable only during initialization. Once assigned, we cannot reassign it later.
- A readonly property can be initialized:

At the time of declaration, or
Inside the constructor.

- After initialization, attempting to change it gives a TypeScript compile-time error.

```
class User {
    readonly name: string;

    constructor(name: string) {
        this.name = name;
    }

    updateName() {
        this.name = "John"; // ❌ Error
    }
}
```

- In our Page Object Model framework, we declare locator properties as readonly because the locator reference should not be reassigned after the page object is initialized.

```
class LoginPage {
    readonly username = this.page.locator("#username");
    readonly password = this.page.locator("#password");
}
```