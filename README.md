# [WIP] Bank Transfer Saga

A project exploring the Saga pattern through distributed bank transfers, focusing on transaction consistency, compensation, and failure recovery.

## Purpose

Experiment with the design and implementation of the Saga pattern through a bank transfer scenario.

The goal is to explore how distributed transactions can be managed, how failures are handled, and how consistency can be maintained across independent transactions.

## Scope

- Bank-to-bank transfers
- Saga orchestration
- Transaction management
- Compensation
- Asynchronous processing
- Failure recovery

## Domain Model

This project models bank-to-bank transfers within a single bank.

The domain focuses on account balances, transfer operations, and the consistency of funds across accounts.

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

    Account "1" <-- "0..*" Transfer : source
    Account "1" <-- "0..*" Transfer : destination
```

## Status

Work in Progress.

Domain modeling, architecture, and implementation are yet to be defined.

The scope and design will evolve through experimentation.