# COBOL Account Management System

This directory documents the COBOL programs in `src/cobol/`. Together, they
provide a console-based student account balance manager with options to view,
credit, or debit the account.

## Program files

### `main.cob` — `MainProgram`

Provides the interactive menu and controls the program loop. It accepts a
choice to view the balance, credit the account, debit the account, or exit.
Choices 1–3 call `Operations` with the corresponding operation code. Any other
choice displays an error and prompts again.

### `operations.cob` — `Operations`

Handles account operations dispatched by `MainProgram`:

- `TOTAL ` reads and displays the current balance.
- `CREDIT` prompts for an amount, reads the current balance, adds the amount,
  saves the updated balance, and displays it.
- `DEBIT ` prompts for an amount and reads the current balance. If the balance
  covers the debit, it subtracts and saves the amount; otherwise, it displays
  an insufficient-funds message and leaves the balance unchanged.

The program passes `READ` or `WRITE` requests to `DataProgram` to retrieve or
save the balance.

### `data.cob` — `DataProgram`

Stores the account balance and provides the shared read/write interface used
by `Operations`. The balance starts at `1000.00`. A `READ` request copies the
stored balance to the caller; a `WRITE` request replaces the stored balance.

## Student account rules

- The starting balance is `1000.00`.
- Credits increase the balance by the entered amount.
- A debit is allowed only when the current balance is at least the requested
  amount.
- An attempted debit larger than the available balance is rejected without
  changing the balance.
- The programs do not define additional validation rules for entered amounts.

## Application sequence

```mermaid
sequenceDiagram
    actor User
    participant Main as MainProgram
    participant Ops as Operations
    participant Data as DataProgram

    Note over Data: Balance starts at 1000.00
    loop Until the user selects 4
        Main->>User: Display menu
        User->>Main: Enter choice
        alt Choice 1: view balance
            Main->>Ops: TOTAL
            Ops->>Data: READ
            Data-->>Ops: Current balance
            Ops-->>User: Display current balance
        else Choice 2: credit account
            Main->>Ops: CREDIT
            Ops->>User: Prompt for credit amount
            User->>Ops: Enter amount
            Ops->>Data: READ
            Data-->>Ops: Current balance
            Ops->>Ops: Add amount to balance
            Ops->>Data: WRITE updated balance
            Data-->>Ops: Balance saved
            Ops-->>User: Display new balance
        else Choice 3: debit account
            Main->>Ops: DEBIT
            Ops->>User: Prompt for debit amount
            User->>Ops: Enter amount
            Ops->>Data: READ
            Data-->>Ops: Current balance
            alt Balance covers debit
                Ops->>Ops: Subtract amount from balance
                Ops->>Data: WRITE updated balance
                Data-->>Ops: Balance saved
                Ops-->>User: Display new balance
            else Insufficient funds
                Ops-->>User: Display insufficient-funds message
            end
        else Invalid choice
            Main-->>User: Display invalid-choice message
        else Choice 4: exit
            Main-->>User: Display goodbye message
        end
    end
```
