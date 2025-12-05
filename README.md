# Console Banking App

## Project summary
Console Banking App is a compact Java-based console application that models essential retail banking operations. The application demonstrates typical account lifecycle workflows including opening accounts, depositing and withdrawing funds, transferring funds between accounts, listing all accounts, and searching accounts by customer name. Designed for educational use and small demos, the project emphasizes clean domain modeling, simple repository patterns, and custom exception handling to show how core banking operations can be implemented and validated in plain Java without external frameworks.

## Features
The application supports the following features:
- Open a new account for a customer.
- Deposit money into an account with balance validation.
- Withdraw money with insufficient funds handling.
- Transfer funds between accounts with atomic checks and exceptions.
- List all accounts sorted by account number.
- Search accounts by customer name (case-insensitive).
- Basic validations with custom `ValidationException`, `AccountNotFoundException`, and `InsufficientFundsException`.

## Project structure
The project follows a straightforward package layout:

`app` contains the console entry point; `domain` contains model classes (Account, Customer, Transaction, Type); `repository` contains in-memory repository implementations; `service` contains business logic; `exceptions` contains custom exception types; `util` contains validation utilities.

## How to run
### Run from Eclipse
1. Import this project into Eclipse (File > Import > Existing Projects into Workspace).
2. Right-click `app.Main` and choose `Run As > Java Application`.


