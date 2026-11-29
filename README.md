# Classes and Objects

This section contains C# exercises focused on the fundamentals of classes and objects.

## Problems

### 01. Student Grade Calculator

Create a `Student` class with a name, roll number and marks, and a method that calculates the grade.

**Concepts:** Classes, Objects, Fields, Constructors, Methods, Encapsulation

---

### 02. Bank Account System

Create a `BankAccount` class with methods to deposit, withdraw and check the balance.

**Concepts:** Classes, Objects, Fields, Constructors, Methods, Encapsulation

---

### 03. Rectangle Area & Perimeter

Create a `Rectangle` class that calculates its area and perimeter.

**Concepts:** Classes, Objects, Fields, Constructors, Methods

---

### 04. Car Start & Stop

Create a `Car` class with methods to start the car, stop the car and display the car's information.

**Concepts:** Classes, Objects, Fields, Constructors, Methods

---

### 05. Book Issue & Return

Create a `Book` class with methods to issue a book, return a book and track whether the book is available.

**Concepts:** Classes, Objects, Fields, Constructors, Methods, Encapsulation


# Constructors and Destructors

This section contains C# exercises focused on constructors, constructor overloading, object initialization, static members, and destructor behavior.

## Problems

### 01. Default and Parameterized Constructor

Create a `Product` class with private `name` and `price` fields, a default constructor that sets them to `"Unknown"` and `0.0`, and a parameterized constructor that accepts both values, then create and display one object using each.

**Concepts:** Default Constructor, Parameterized Constructor, Private Fields, Object Initialization

---

### 02. Array Constructor

Create a `NumberArray` class whose constructor takes a `size`, allocates a private integer array of that size and fills it with the numbers `1` through `size`, plus a `Display()` method, then create an instance with size `10` and display it.

**Concepts:** Constructor Parameters, Array Initialization, Loops, Object State

---

### 03. Constructor Object Counter

Create a `Student` class with a static `objectCount` that increases in every constructor and a static `GetCount()` method, then create three objects and print `Object Count: 3`.

**Concepts:** Static Fields, Static Methods, Constructors, Shared Class-Level State

---

### 04. Constructor Overloading

Create an `Employee` class with `id`, `name` and `salary`, and three constructors (parameterless with default values, `id` only, and all three values), then create one object with each and display their details.

**Concepts:** Constructor Overloading, Default Values, Parameterized Constructors

---

### 05. Constructor and Destructor Order

Create a `Parent` class and a derived `Child` class that print a message in their constructors and destructors, then create a `Child` object, call `GC.Collect()` and observe that constructors run from base to derived (`Parent`, then `Child`) and destructors from derived to base.

**Concepts:** Inheritance, Constructor Execution Order, Destructor, Garbage Collection, `GC.Collect()`



# C# Properties

1. **Student (auto properties):** Create a `Student` class with auto properties `Name`, `RollNo` and `Marks`. Create an object, set the values and display them.

2. **Product (auto properties):** Create a `Product` class with auto properties `Name`, `Price` and `Quantity`, and a `DisplayDetails()` method that prints them.

3. **BankAccount (private set):** Create a `BankAccount` class with `AccountHolder` and a `Balance` that can be read from outside but changed only inside the class. Add `Deposit()`, `WithDraw()` (reject amounts larger than the balance) and `ShowBalance()`.

4. **Rectangle (computed properties):** Create a `Rectangle` class with `Length` and `Width`, and computed read-only properties `Area` and `Perimeter`.

5. **Person (computed property):** Create a `Person` class with `FirstName` and `LastName`, and a computed `FullName` property.

6. **Employee (controlled property):** Create an `Employee` class with `Name` and a `Salary` property that uses a backing field. Reject negative values and print an error message.

7. **Student marks validation:** Create a `Student` class with `Name` and a nullable `Marks` property. Accept only values from 0 to 100. In `Main`, print "Not assigned yet" when `Marks` is null.

8. **Product with all property types:** Create a `Product` class with `Name`, a validated `Price` and `Quantity` (no negative values), and a computed `TotalPrice` (`Price * Quantity`).

9. **BankAccount 2:** Create a `BankAccount2` class with a `required` `AccountHolder`, an `AccountBalance` with `private set`, and a computed `AccountStatus` ("Active" if the balance is above 0, otherwise "Empty"). Add `Deposit()`, `WithDraw()` and `DisplayAccount()`.

10. **Employee salary system:** Create an `Employee` class with a `required` `Name`, a validated `MonthlySalary` (must be greater than 0) and a computed `AnnualSalary` (`MonthlySalary * 12`). Test it with a negative salary and then a valid one.