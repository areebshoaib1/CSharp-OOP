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

