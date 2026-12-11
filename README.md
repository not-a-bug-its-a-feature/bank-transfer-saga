# [WIP] Bank Transfer Saga

A project to explore the design and implementation of the Saga pattern through bank transfers in a distributed environment, focusing on transaction consistency, compensation, and failure recovery.

## Purpose

Design and implement the Saga pattern using bank transfers as a practical scenario.

Explore how to manage distributed transactions, handle failures, and maintain consistency across independent transactions.

Rather than focusing on the complexity of the account domain itself, this project uses bank transfers as a scenario for experimenting with distributed transactions and the Saga pattern.

## Scope

- Account-to-account transfers within a single bank
- Saga orchestration
- Transaction management
- Compensation
- Asynchronous processing
- Failure recovery

## Initial Conceptual Model

The initial scope is limited to account-to-account transfers within a single bank.

The following model identifies the key concepts involved in bank transfers and their relationships.

```mermaid
classDiagram
    class Account {
        +id
        +accountNumber
        +balance
        +status
    }

    class Transfer {
        +id
        +sourceAccountId
        +destinationAccountId
        +amount
        +status
    }

    Account "1" <-- "0..*" Transfer : source account
    Account "1" <-- "0..*" Transfer : destination account
```

## Progress

### 1. Conceptual Model

- `Account`: Represents a bank account.
- `Transfer`: Represents an account-to-account transfer.
- Defined the relationships between accounts and transfers.

### 2. Use Cases and Scenarios (Draft)

**Account-to-Account Transfer**

- A customer submits a transfer request specifying the source account, destination account, and transfer amount.
- The system accepts the transfer request.
- The transfer amount is debited from the source account.
- The transfer amount is credited to the destination account.
- The transfer is marked as successful when all steps complete successfully.
- If the credit operation fails, the debit is compensated.

**Key Failure Scenarios**

- The source account does not exist.
- The destination account does not exist.
- The source or destination account is inactive.
- The source account has insufficient funds.
- The source and destination accounts are the same.
- A duplicate transfer request is submitted.
- The credit operation fails after the debit succeeds.

### 3. Domain Rules (Draft)

**Account**

- Each account has a unique identifier and an account number.
- Each account has a balance.
- An account has one of two statuses: `Active` or `Frozen`.
- Deposits and withdrawals are allowed only when the account is `Active`.
- Deposits and withdrawals are not allowed when the account is `Frozen`.
- The existing balance is retained when an account is `Frozen`.
- The balance must never be negative.
- A withdrawal amount must not exceed the available balance.
- Deposit and withdrawal amounts must be greater than zero.

## Next Steps

- Refine use cases and scenarios
- Finalize domain rules
- Design the logical data model
- Design the Saga workflow
- Design the architecture
- Implementation and testing

## Status

Work in Progress.

The project scope and models may evolve throughout the design and experimentation process.