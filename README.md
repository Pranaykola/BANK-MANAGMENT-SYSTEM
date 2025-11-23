                                                                 Bank Management System — Java OOP Project
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

This project is a console-based Bank Management System developed using Core Java and Object-Oriented Programming (OOP) principles. It simulates real-world banking operations like account creation, deposits, withdrawals, interest calculation, overdraft handling, and transaction history tracking through a clean, menu-driven interface.


---

Object-Oriented Programming (OOP) Concepts Used

1. Abstraction

Abstraction is used to hide complex internal logic and expose only essential behavior.

A base BankAccount (abstract class) is created to represent common properties of all accounts:

Fields like accountNumber, accountHolderName, balance, transactions.

Abstract methods like:

deposit(double amount)

withdraw(double amount)

displayAccountDetails()



The internal logic for how each account type handles interest, overdrafts, or validations is hidden behind these methods.

Users of the system interact only with the high-level operations (deposit, withdraw, view info) without knowing the internal implementation.



--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

2. Encapsulation

Encapsulation protects data by restricting direct access to class fields.

Sensitive fields like balance, accountNumber, and transactions are marked private.

Access is provided through:

Getters (e.g., getBalance(), getAccountNumber()).

Controlled methods like deposit() and withdraw() to modify data safely.


Validation is done inside these methods:

Prevents direct modification of balance.

Ensures business rules like no negative deposit or no invalid withdrawal.


Some fields may be protected in the base class to allow subclasses to use them while still restricting access from external classes.



--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

3. Inheritance

Inheritance is used to reuse common code and specialize behavior.

SavingsAccount and CurrentAccount extend BankAccount.

Both subclasses inherit:

Basic fields: accountNumber, accountHolderName, balance.

Common methods: displayAccountDetails(), transaction logging, etc.


Each subclass adds its own specific properties:

SavingsAccount

Additional field: interestRate.


CurrentAccount

Additional field: overdraftLimit.




This avoids code duplication and makes the design more maintainable and scalable.


--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

4. Polymorphism

Polymorphism allows the same method call to behave differently depending on the object type.

deposit() and withdraw() methods are overridden in:

SavingsAccount

CurrentAccount


Example:

SavingsAccount.withdraw():

Ensures that balance does not drop below zero.

Can include minimum balance rules (if implemented).


CurrentAccount.withdraw():

Allows balance to go negative up to overdraftLimit.

Displays a warning when the balance becomes negative.



At runtime, if you have:

BankAccount account = new SavingsAccount(...);
account.withdraw(1000);

The SavingsAccount version of withdraw() is executed (runtime polymorphism).


Polymorphism is also used when storing multiple account types in a common list like List<BankAccount> and performing operations generically.


--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Project Description: Bank Management System

A console-based Java application that simulates basic banking operations and demonstrates practical use of OOP concepts.

Overall Flow

On start, the user is greeted with a menu-driven interface.

User can:

Create a Savings or Current account (if implemented).

Select an existing account (by account number).

Perform operations like deposit, withdraw, and view details.


The system continues to run in a loop until the user chooses the Exit option.



--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Core Features

1. Savings Account

Class: SavingsAccount extends BankAccount

Features:

Deposit with automatic interest calculation

When the user deposits an amount:

Validates that the amount is positive.

Updates balance.

Optionally calculates interest based on interestRate and adds it to the balance (either instantly or on demand, depending on implementation).



Withdraw with balance validation

Prevents withdrawals more than the available balance.

Displays an error message if:

amount <= 0

amount > balance



Transaction history

Stores each transaction in a list (e.g., ArrayList<String> or a Transaction class).

Records type (Deposit/Withdraw), amount, date/time (if implemented), and resulting balance.


Display account details

Prints:

Account number

Account holder name

Current balance

Interest rate (if applicable)

Recent transactions





--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

2. Current Account

Class: CurrentAccount extends BankAccount

Features:

Deposit & withdraw funds

Similar validation as SavingsAccount for deposits.


Overdraft limit support

Has an additional field like overdraftLimit.

withdraw() allows:

Balance to become negative up to -overdraftLimit.

Example: If overdraft limit is ₹10,000 and current balance is ₹2,000, maximum withdrawable amount is ₹12,000.


If the requested amount exceeds this range, an error message is shown.


Warning on negative balance

When balance goes below zero:

Displays a clear warning message to the user.



Transaction history

Logs each deposit/withdrawal with updated balance and overdraft usage.


Display account information

Shows:

Account number

Holder name

Current balance

Overdraft limit

Transaction history





--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

3. Menu-Driven Banking Console

Typically handled by a BankApp / Main class.

Uses a Scanner to read user input.

Shows a numbered menu, for example:

1. Create Savings Account


2. Create Current Account


3. Deposit


4. Withdraw


5. View Account Details


6. View Transaction History


7. Exit



Uses a loop (while / do-while) to keep the application running until user chooses Exit.

Uses switch-case or if-else to handle user choices.

Validates user-issued account numbers and amounts before performing operations.



--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

4. Input Validation & Error Handling

To make the system robust and user-friendly:

Prevents negative deposits/withdrawals

If amount < 0, prints:
"Amount must be positive" or a similar message.


Handles insufficient balance / limit exceeded

For SavingsAccount: rejects withdrawals > balance.

For CurrentAccount: rejects withdrawals exceeding overdraft limit.


Checks invalid menu options

If user selects a non-existing option, shows:
"Invalid choice, please try again."


Exception safety

If implemented, uses try-catch to handle invalid numeric inputs.




--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Technologies & Tools Used

Programming Language:

Java (Core Java)


Concepts Applied:

Abstraction via abstract class BankAccount

Encapsulation using private fields and getters/setters

Inheritance with SavingsAccount and CurrentAccount

Polymorphism through method overriding and base-class references (BankAccount ref = new SavingsAccount())


Development Environment:

Eclipse

IntelliJ IDEA

VS Code with Java support

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Possible Enhancements or possible future features:

Support for multiple customers and mapping each customer to multiple accounts.

Login system using username/password or PIN.

File or database storage (JDBC) to persist account data.
