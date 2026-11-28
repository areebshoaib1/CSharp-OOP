# 03 – Properties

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