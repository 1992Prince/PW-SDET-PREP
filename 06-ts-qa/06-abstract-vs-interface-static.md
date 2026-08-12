
# TypeScript: Abstract vs Interface & Static Keyword

## 1. Abstract vs Interface

### Abstract Class

- Used for **partial abstraction**
- Can contain abstract methods + normal methods + constructors
- Child class must **extend** and provide implementation for abstract methods

```typescript
abstract class Animal {
  constructor(name: string) {
    this.name = name;
  }
  
  name: string;
  
  abstract sound(): void; // Abstract method - must be implemented
  
  move() {
    console.log(`${this.name} is moving`); // Normal method
  }
}

class Dog extends Animal {
  sound() {
    console.log('Woof!');
  }
}
```

### Interface

- Used for **complete abstraction**
- Only property and method **declaration** (no implementation, no initialization)
- A class can **implement multiple interfaces**
- No constructor allowed

```typescript
interface Vehicle {
  speed: number;
  drive(): void;
}

interface Refuelable {
  refuel(): void;
}

class Car implements Vehicle, Refuelable {
  speed: number = 100;
  
  drive() {
    console.log('Driving car');
  }
  
  refuel() {
    console.log('Refueling');
  }
}
```

### Key Difference

| Feature              | Abstract Class | Interface         |
| -------------------- | -------------- | ----------------- |
| Abstraction          | Partial        | Complete          |
| Constructor          | ✅ Yes         | ❌ No             |
| Normal Methods       | ✅ Yes         | ❌ No             |
| Keyword              | `extends`    | `implements`    |
| Multiple Inheritance | ❌ No          | ✅ Yes (multiple) |

---

## 2. Static Keyword in TypeScript

### Static Method

- Belongs to **class**, not to objects
- Common to all objects
- Changes reflect to all instances

```typescript
class Counter {
  static count: number = 0;
  
  static increment() {
    Counter.count++;
  }
  
  static getCount() {
    return Counter.count;
  }
}

Counter.increment();
Counter.increment();
console.log(Counter.getCount()); // 2

// Can't access static via object
const obj = new Counter();
// obj.increment(); // ❌ Error
Counter.increment(); // ✅ Correct
```

### Static Property

- Belongs to **class**, not objects
- Accessed via **ClassName**, not object
- Shared across all instances

```typescript
class User {
  static totalUsers: number = 0;
  name: string;
  
  constructor(name: string) {
    this.name = name;
    User.totalUsers++; // Access static property
  }
}

new User('Alice');
new User('Bob');

console.log(User.totalUsers); // 2
```

### Instance Method Can Access Static (✅ Allowed)

```typescript
class Logger {
  static version: string = '1.0';
  
  log(message: string) {
    console.log(`[${Logger.version}] ${message}`); // ✅ Allowed
  }
}

const logger = new Logger();
logger.log('Hello'); // [1.0] Hello
```

### Static Method Cannot Access Instance Property (❌ Not Allowed)

```typescript
class Example {
  name: string = 'test';
  
  static display() {
    console.log(this.name); // ❌ Error: can't access instance property
  }
}
```

### Key Points

| Type              | Access Via             | Shared Across | Can Access Static           |
| ----------------- | ---------------------- | ------------- | --------------------------- |
| Static Method     | `ClassName.method()` | All instances | ✅ Yes                      |
| Static Property   | `ClassName.property` | All instances | ✅ Yes                      |
| Instance Method   | `object.method()`    | Single object | ✅ Yes (but not vice versa) |
| Instance Property | `object.property`    | Single object | ❌ No                       |
