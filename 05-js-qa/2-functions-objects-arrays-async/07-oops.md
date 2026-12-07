
# **OOPs Concepts in JavaScript**

### **Q1. What is a Class and Object in JavaScript?**

**Class:** A class is a blueprint or template used to create objects. It defines the properties and methods that objects created from that class will have.

**Object:** An object is an instance of a class. It contains actual values for the properties defined in the class and can use its methods.

**Example:**

```
class Employee {
    name = "Lovesh";
    age = 30;

    displayDetails() {
        console.log(this.name, this.age);
    }
}

const emp1 = new Employee();

emp1.displayDetails();

// Output: Lovesh 30
```

Here:

- `Employee` is a class.
- `emp1` is an object (instance) of the Employee class.
- `name` and `age` are properties.
- `displayDetails()` is an instance method.

### **Q2. Create a Class Employee with Properties and Instance Methods. Initialize Properties Using Constructor and Create Two Objects.**


```
class Employee {

    constructor(name, age, salary) {
        this.name = name;
        this.age = age;
        this.salary = salary;
    }

    displayDetails() {
        console.log(`Name: ${this.name}`);
        console.log(`Age: ${this.age}`);
        console.log(`Salary: ${this.salary}`);
    }
}

// Creating two objects
const emp1 = new Employee("Lovesh", 30, 50000);
const emp2 = new Employee("Rahul", 28, 60000);

emp1.displayDetails();
emp2.displayDetails();
```

**Output:**

```
Name: Lovesh
Age: 30
Salary: 50000

Name: Rahul
Age: 28
Salary: 60000
```

**Remember:**

- `constructor()` initializes the object properties.
- `this` refers to the current object.
- Each object gets its own property values.
- `displayDetails()` is an instance method that can be called using the object.

### **Q3. What is a Constructor in JavaScript? Can We Have Multiple Constructors?**


A constructor is a special method of a class that gets automatically called when we create an object using the `new` keyword.

Its main purpose is to initialize object properties.

**Example:**

```
class Employee {

    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
}

const emp1 = new Employee("Lovesh", 30);

console.log(emp1.name); // Lovesh
console.log(emp1.age);  // 30
```

**Can we have multiple constructors in JavaScript?**

No, JavaScript does not support multiple constructors in a class.

A class can have only one `constructor()` method. If we define multiple constructors, JavaScript throws a SyntaxError.

### **Q4. What is the Difference Between Default Constructor and Parameterized Constructor?**


**1. Default Constructor:**

A constructor that does not accept any parameters is called a default constructor.

```
class Employee {

    constructor() {
        this.name = "Lovesh";
        this.age = 30;
    }
}

const emp1 = new Employee();

console.log(emp1.name); // Lovesh
```

**2. Parameterized Constructor:**

A constructor that accepts parameters to initialize object properties with different values is called a parameterized constructor.

```
class Employee {

    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
}

const emp1 = new Employee("Lovesh", 30);
const emp2 = new Employee("Rahul", 28);

console.log(emp1.name); // Lovesh
console.log(emp2.name); // Rahul
```

**Remember:**

- Default constructor does not accept parameters.
- Parameterized constructor accepts parameters.
- JavaScript allows only one constructor per class.

### **Q5. What is Encapsulation in JavaScript? Explain with Example.**


Encapsulation means wrapping data (properties) and methods together inside a class and controlling direct access to the data.

In JavaScript, we can achieve encapsulation using **private properties and methods**, represented by the `#` symbol.

**Example:**

```
class Employee {

    #salary;

    constructor(name, salary) {
        this.name = name;
        this.#salary = salary;
    }

    getSalary() {
        return this.#salary;
    }

    setSalary(salary) {
        if (salary > 0) {
            this.#salary = salary;
        }
    }
}

const emp1 = new Employee("Lovesh", 50000);

console.log(emp1.name);       // Lovesh
console.log(emp1.getSalary()); // 50000

emp1.setSalary(60000);

console.log(emp1.getSalary()); // 60000

// console.log(emp1.#salary); 
// SyntaxError: Private field '#salary' must be declared in an enclosing class
```

Here:

- `#salary` is a private property.
- It cannot be accessed directly from outside the class.
- We use `getSalary()` and `setSalary()` to access and modify it.
- This provides controlled access to the data.

**Remember:** Encapsulation helps protect data by restricting direct access and providing controlled access through methods.

### **Q6. What is Inheritance in JavaScript? Explain with Example.**


Inheritance means one class can acquire the properties and methods of another/parent class.

In JavaScript, we use the `extends` keyword to achieve inheritance.

- **Parent Class:** The class whose properties and methods are inherited.
- **Child Class:** The class that inherits properties and methods from the parent class.

**Example:**

```
class Employee {

    constructor(name, salary) {
        this.name = name;
        this.salary = salary;
    }

    displayDetails() {
        console.log(`Name: ${this.name}`);
        console.log(`Salary: ${this.salary}`);
    }
}

class Manager extends Employee {

    constructor(name, salary, department) {
        super(name, salary);
        this.department = department;
    }

    displayDepartment() {
        console.log(`Department: ${this.department}`);
    }
}

const manager1 = new Manager("Lovesh", 80000, "QA");

manager1.displayDetails();
manager1.displayDepartment();
```

**Output:**

```
Name: Lovesh
Salary: 80000
Department: QA
```

Here:

- `Employee` is the parent class.
- `Manager` is the child class.
- `extends` is used to inherit the Employee class.
- `super()` calls the parent class constructor to initialize parent properties.
- The child class can use both its own methods and inherited methods.

**Remember:** Inheritance promotes code reusability by allowing child classes to reuse properties and methods of parent classes.

### **Q7. What is Method Overriding in JavaScript? Explain with Example.**


Method overriding means when a child class provides its own implementation of a method that is already defined in the parent class.

In JavaScript, we can achieve method overriding using inheritance.

**Example:**

```
class Employee {

    displayRole() {
        console.log("I am an Employee");
    }
}

class Manager extends Employee {

    displayRole() {
        console.log("I am a Manager");
    }
}

const emp1 = new Employee();
const manager1 = new Manager();

emp1.displayRole();      // I am an Employee
manager1.displayRole();  // I am a Manager
```

Here:

- `displayRole()` is defined in the parent class.
- The child class `Manager` overrides the same method with its own implementation.
- When we call `displayRole()` using the child object, the child class implementation gets executed.

**Remember:** Method overriding allows a child class to provide its own implementation of an inherited method.

### **Q8. What is Method Overloading? Can We Achieve It in JavaScript?**


Method overloading means having multiple methods with the same name but different parameters (different number or types of arguments) within the same class.

JavaScript does **not support traditional method overloading**.

If we define multiple methods with the same name in a class, the last method definition overrides the previous ones.


**Remember:** JavaScript does not support traditional method overloading, but we can achieve similar functionality using optional parameters, default parameters, rest parameters, or conditional logic.

### **Q9. What is the Static Keyword in JavaScript? What Are Static Properties and Static Methods? Can We Use Instance Methods and Properties Inside Static Methods?**


The `static` keyword is used to define properties and methods that belong to the class itself rather than individual objects (instances).

These static properties and methods are common to all the objects and can be accessible directly with class name.
We don't need to create object of the class for access static properties or methods.

We can access static properties and methods directly using the class name without creating an object.

**1. Static Method:**

A method declared using the `static` keyword is called a static method.

**2. Static Property:**

A property declared using the `static` keyword is called a static property.

**Example:**

```
class Employee {

    static companyName = "Accenture";

    constructor(name, salary) {
        this.name = name;
        this.salary = salary;
    }

    displayDetails() {
        console.log(this.name, this.salary);
    }

    static displayCompany() {
        console.log(Employee.companyName);
    }
}

// Accessing static property
console.log(Employee.companyName);

// Calling static method
Employee.displayCompany();

// Creating object
const emp1 = new Employee("Lovesh", 50000);

emp1.displayDetails();
```

**Output:**

```
Accenture
Accenture
Lovesh 50000
```

**Can we access instance properties and methods inside static methods?**

No, we cannot directly access instance properties or instance methods inside a static method because static methods belong to the class, not to individual objects.

**Example:**

```
class Employee {

    constructor(name) {
        this.name = name;
    }

    displayDetails() {
        console.log(this.name);
    }

    static showDetails() {
        console.log(this.name); // undefined
        // this.displayDetails(); // TypeError
    }
}

const emp1 = new Employee("Lovesh");

Employee.showDetails();
```

If we want to access instance properties or methods from a static method, we need to pass an object as an argument.

```
class Employee {

    constructor(name) {
        this.name = name;
    }

    displayDetails() {
        console.log(this.name);
    }

    static showDetails(employee) {
        employee.displayDetails();
    }
}

const emp1 = new Employee("Lovesh");

Employee.showDetails(emp1);

// Output: Lovesh
```

**Remember:**

- Static properties and methods belong to the class.
- Instance properties and methods belong to individual objects.
- Static methods can be accessed using the class name.
- Instance methods are accessed using objects.
- We cannot directly access instance properties or methods inside static methods without an object reference.


### **Q10. What are Access Modifiers in JavaScript? How Do You Declare Properties as Public and Private?**

Access modifiers define the visibility and accessibility of class properties and methods.

In JavaScript, we mainly use:

**1. Public:**

- By default, all class properties and methods are public.
- They can be accessed from inside and outside the class.
- No special keyword is required to declare public properties.

**2. Private:**

- Private properties and methods can only be accessed inside the class.
- We use the `#` symbol before the property or method name to declare it as private.
- They cannot be accessed directly from outside the class.

**Example:**

```
class Employee {

    name;       // Public property
    #salary;    // Private property

    constructor(name, salary) {
        this.name = name;
        this.#salary = salary;
    }

    displayDetails() {
        console.log(this.name);
        console.log(this.#salary);
    }
}

const emp1 = new Employee("Lovesh", 50000);

console.log(emp1.name);    // Lovesh
// console.log(emp1.#salary); // SyntaxError

emp1.displayDetails();
```

**Remember:**

- Public is the default access level in JavaScript classes.
- Private properties and methods are declared using `#`.
- JavaScript does not have `public`, `private`, and `protected` access modifier keywords like Java.
- JavaScript does not have a native `protected` access modifier.

### **Q11. What is `this` Keyword in JavaScript Classes?**

The `this` keyword refers to the current object (instance) of the class.

We use `this` to access the current object's properties and methods inside the class.

**Example:**

```
class Employee {

    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    displayDetails() {
        console.log(this.name);
        console.log(this.age);
    }
}

const emp1 = new Employee("Lovesh", 30);
const emp2 = new Employee("Rahul", 28);

emp1.displayDetails();
emp2.displayDetails();
```

**Output:**

```
Lovesh
30
Rahul
28
```

Here:

- `this.name` refers to the `name` property of the current object.
- When we call `emp1.displayDetails()`, `this` refers to `emp1`.
- When we call `emp2.displayDetails()`, `this` refers to `emp2`.

**Remember:** In JavaScript classes, `this` refers to the current instance when an instance method is called through an object.

### **Q12. What is the Difference Between&#x20;**`super`**&#x20;and&#x20;**`this`**&#x20;Keywords in JavaScript?**

**Answer:**

Both `this` and `super` are keywords used inside JavaScript classes, but they serve different purposes.

**1.&#x20;**`this`**&#x20;Keyword:**

- Refers to the current object (instance).
- Used to access current class properties and methods.
- Used to initialize instance properties inside the constructor.

**2.&#x20;**`super`**&#x20;Keyword:**

- Used to access the parent class constructor and methods.
- Used inside a child class to call the parent class constructor or methods.
- When a child class has a constructor, `super()` must be called before using `this`.

**Example:**

```
class Employee {

    constructor(name, salary) {
        this.name = name;
        this.salary = salary;
    }

    displayDetails() {
        console.log(this.name, this.salary);
    }
}

class Manager extends Employee {

    constructor(name, salary, department) {

        super(name, salary); // Calling parent constructor

        this.department = department;
    }

    displayManagerDetails() {
        super.displayDetails(); // Calling parent method

        console.log(this.department);
    }
}

const manager1 = new Manager("Lovesh", 80000, "QA");

manager1.displayManagerDetails();
```

**Output:**

```
Lovesh 80000
QA
```

**Difference between&#x20;**`this`**&#x20;and&#x20;**`super`**:**

| `this`                                                    | `super`                                                       |
| --------------------------------------------------------- | ------------------------------------------------------------- |
| Refers to the current object.                             | Refers to the parent class functionality.                     |
| Used to access current class properties and methods.      | Used to access parent class constructor and methods.          |
| Used to initialize current object properties.             | Used to initialize parent class properties through `super()`. |
| Cannot be used before `super()` in a derived constructor. | Used to call the parent constructor or methods.               |

**Remember:**

- `this` refers to the current object.
- `super()` calls the parent class constructor.
- `super.methodName()` calls a parent class method.
- In a child class constructor, `super()` must be called before accessing `this`.