# New Engineer Onboarding

Welcome to the Double-Entry Banking System. This page is the recommended
starting point for engineers joining the project. It explains what the system
does, how its pieces fit together, where important code lives, and how to make
changes without breaking ledger guarantees.

## 1. System overview

This repository is an educational banking application with three deployable
processes:

- A Scala 3 / Scalatra HTTP API backed by an immutable double-entry ledger.
- An Angular customer application for accounts, deposits, withdrawals,
  transfers, and bill payments.
- A separate read-only Angular admin application for operational account views.

The backend supports two processing styles:

- **Synchronous ledger operations:** deposits, withdrawals, and transfers finish
  within one HTTP request.
- **Asynchronous workflows:** bill-payment confirmation returns immediately,
  then an internal message bus coordinates charging, biller settlement, and
  compensation.

All repositories, the message bus, the demo biller, and audit records are
in-memory. Restarting the API resets the entire system.

## 2. Architecture

```mermaid
flowchart LR
    Customer[Customer] --> CustomerUI[Angular customer UI]
    Operator[Operator] --> AdminUI[Angular admin UI]

    CustomerUI -->|/api/accounts/*| API[Scalatra API]
    AdminUI -->|/api/admin/*| API

    subgraph Backend[Scala backend]
        API --> Services[Application services]
        Services --> Operations[AccountOperations port]
        Operations --> Ledger[Ledger-backed account operations]
        Ledger --> Journal[(In-memory ledger journal)]
        Ledger --> Accounts[(In-memory account registry)]

        Services --> Bus[Local message bus]
        Bus --> AccountHandler[Account message handler]
        AccountHandler --> Operations
        Bus --> PaymentManager[Bill-payment process manager]
        PaymentManager --> Bus
        PaymentManager --> Biller[In-memory biller gateway]
        Bus --> Audit[(In-memory audit log)]
        PaymentManager --> PaymentState[(Inquiry and payment repositories)]
    end
```

### Architectural boundaries

| Layer | Responsibility | Examples |
| --- | --- | --- |
| Domain | Validated values, operations, events, and business errors | `AccountId`, `Money`, `BankingOperation`, `TransferCompleted` |
| Application | Coordinates a use case and publishes domain events | `DepositService`, `TransferService`, `BillPaymentProcessManager` |
| Ports | Interfaces between application/domain code and infrastructure | `AccountOperations`, `MessageBus`, `BillerGateway` |
| Infrastructure | In-memory implementations and external adapters | `InMemoryLedgerRepository`, `LocalMessageBus`, `InMemoryBillerGateway` |
| HTTP | JSON contracts, status mapping, and route handling | `BankingServlet`, `AdminServlet`, `BillPaymentRoutes` |
| UI | Customer and operator workflows | `ui/`, `admin-ui/` |

Dependencies should point inward: HTTP and infrastructure depend on application
and domain contracts, not the reverse.

## 3. Ledger model

The ledger journal is the source of truth. Account balances are calculated by
folding customer entries; there is no mutable balance column.

```mermaid
flowchart TD
    Intent[Business intent] --> Validate[Validate IDs and amount]
    Validate --> Build[Build ledger transaction]
    Build --> Check{Debits equal credits?}
    Check -- No --> Reject[Reject without writing]
    Check -- Yes --> Funds{Debit account funded?}
    Funds -- No --> Reject
    Funds -- Yes --> Append[Append immutable transaction]
    Append --> Derive[Derive balances and activities]
    Derive --> Event[Publish completion event]
```

Operation mappings:

| Operation | Debit | Credit |
| --- | --- | --- |
| Deposit | Cash | Customer |
| Withdrawal | Customer | Cash |
| Transfer | Source customer | Destination customer |
| Bill payment | Customer | Biller clearing |
| Bill-payment reversal | Biller clearing | Customer |

A transfer is one transaction containing both customer entries. Never implement
it as a withdrawal followed by a deposit: that would allow partial completion.

## 4. Request sequences

### Synchronous account transfer

```mermaid
sequenceDiagram
    actor Customer
    participant UI as Customer UI
    participant HTTP as BankingServlet
    participant Service as TransferService
    participant Accounts as AccountOperations
    participant Ledger as Ledger repository
    participant Bus as Message bus

    Customer->>UI: Enter destination and amount
    UI->>HTTP: POST /accounts/:source/transfers
    HTTP->>Service: transfer(source, destination, amount)
    Service->>Accounts: validate both accounts and transfer
    Accounts->>Ledger: append source debit + destination credit atomically
    alt invalid, missing, or insufficient funds
        Ledger-->>HTTP: Domain error
        HTTP-->>UI: 400 / 404 / 409
    else success
        Ledger-->>Accounts: Both resulting balances
        Service->>Bus: TransferCompleted
        Service-->>HTTP: Completed transfer
        HTTP-->>UI: 200 with transfer ID and source balance
    end
```

### Asynchronous bill payment

```mermaid
sequenceDiagram
    actor Customer
    participant UI as Customer UI
    participant API as Bill-payment API
    participant Bus as Message bus
    participant Bank as Banking / ledger
    participant Manager as Payment process manager
    participant Biller

    Customer->>UI: Confirm quoted bill
    UI->>API: POST confirm
    API-->>UI: 202 Accepted + paymentId
    API->>Bus: BillPaymentChargeRequested
    Bus->>Bank: Charge account
    alt charge rejected
        Bank->>Bus: BillPaymentChargeRejected
        Bus->>Manager: Handle rejection and mark failed
    else charge completed
        Bank->>Bus: BillPaymentChargeCompleted
        Bus->>Manager: Handle completed charge
        Manager->>Biller: Settle bill
        alt settlement succeeds
            Biller-->>Manager: Receipt
            Manager->>Bus: BillPaymentCompleted and mark completed
        else settlement fails
            Manager->>Bus: BillPaymentChargeReversalRequested
            Bus->>Bank: Append inverse transaction
            Bank->>Bus: Reversed or reversal rejected
            Bus->>Manager: Mark failed or manual_review
        end
    end
    UI->>API: Poll payment status
    API-->>UI: Current or final state
```

See [[Bill Payment Flow]] for the full compensation details.

## 5. Bill-payment state chart

```mermaid
stateDiagram-v2
    [*] --> awaiting_account_charge: confirmation accepted
    awaiting_account_charge --> settling: account charge completed
    awaiting_account_charge --> failed: account charge rejected
    settling --> completed: biller settlement succeeded
    settling --> reversing: biller settlement failed
    reversing --> failed: charge reversed
    reversing --> manual_review: reversal rejected
    completed --> [*]
    failed --> [*]
    manual_review --> [*]
```

Only the expected state may consume an event. Late, duplicated, or out-of-order
messages must not move a process backward.

## 6. Repository map

```text
src/main/scala/com/example/
  banking/domain/          Core account, money, activity, and event types
  banking/application/     Deposit, withdrawal, transfer, audit, message handlers
  banking/ledger/          Ledger model and account-operations implementation
  banking/infrastructure/  Accounts, audit log, and local message bus
  banking/http/            Customer and admin HTTP routes
  billpayment/             Bill-payment domain, workflow, ports, adapters, routes
  Server.scala             Production composition root and Jetty lifecycle

src/test/scala/            Backend unit, HTTP, concurrency, and real-server tests
ui/src/app/                Customer Angular application
ui/e2e/                    Customer Playwright scenarios
admin-ui/src/app/          Read-only admin Angular application
admin-ui/e2e/              Admin Playwright scenarios
spec/                      Source-controlled flow diagrams
.github/workflows/         CI and staging E2E workflows
```

## 7. Local development

Prerequisites: JDK 17+, sbt, Node.js 22+, and Bun.

Start the API from the application repository:

```bash
sbt run
```

Start the customer UI in another terminal:

```bash
cd ui
bun install
bun run start
```

Start the admin UI in a third terminal:

```bash
cd admin-ui
bun install
bun run start --host localhost --port 4300
```

Local URLs:

| Service | URL |
| --- | --- |
| API | <http://localhost:8080> |
| Customer UI | <http://localhost:4200> |
| Admin UI | <http://localhost:4300> |

Both UIs proxy `/api` to the Scala backend. If port 8080 is already occupied,
stop the stale API before running Playwright; otherwise Playwright may reuse old
application code.

## 8. Testing and CI

Run the same checks used by CI:

```bash
# Backend unit, route, concurrency, and real-server integration tests
sbt test

# Customer UI
cd ui
bun run test
bun run build
bun run e2e

# Admin UI
cd ../admin-ui
bun run test
bun run build
bun run e2e
```

Use `bun run test`, not `bun test`; the latter bypasses the Angular Vitest
configuration. Customer Playwright starts the API and UI automatically. Backend
real-server tests bind ephemeral ports and exercise the production composition
over loopback HTTP.

GitHub Actions runs backend tests, both UI unit suites, and both E2E suites for
pushes and pull requests targeting `main`. The separate staging workflow runs
against deployed URLs; its single-use bill-payment scenario should only be
enabled after a fresh API deployment.

## 9. Safe change checklist

Before opening a pull request:

1. Put validation and business rules in domain/application code, not only in the UI.
2. Preserve balanced, immutable, ledger-derived accounting.
3. Keep multi-account changes atomic under concurrent requests.
4. Map new operations in customer activity, admin activity, and TypeScript unions.
5. Add JSON reachability metadata for new request/response types used by the native image.
6. Cover success, validation, missing data, insufficient funds, and concurrency where relevant.
7. Add or update a real-server integration scenario for new HTTP behavior.
8. Update [[API]], [[Business Rules]], [[Requirements]], and this page when contracts change.

## 10. Known constraints

- State is process-local and disappears on restart.
- The API is intended to run as one instance; there is no shared database or broker.
- There is no authentication, authorization, transfer limit, fee, scheduling, or FX support.
- Repeated deposit, withdrawal, or transfer POSTs are separate operations; there is
  no client idempotency-key protocol.
- The demo biller contains one single-use bill per backend run.
- The admin application is read-only and must not be exposed to untrusted users.

## 11. First-day reading order

1. Read [[Business Rules]] and [[Requirements]].
2. Follow one synchronous path from `BankingServlet` to `TransferService`, then
   into `LedgerBackedAccountOperations` and `InMemoryLedgerRepository`.
3. Follow the asynchronous path in `BillPaymentService` and
   `BillPaymentProcessManager` alongside [[Bill Payment Flow]].
4. Run `sbt test`, then one customer Playwright spec.
5. Review `Server.scala` to understand dependency construction and subscriptions.

For wire contracts and errors, use [[API]] as the reference.
