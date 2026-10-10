# Double-Entry Banking System

A small full-stack banking application (Scala/Scalatra backend, Angular UI) that
demonstrates deposits, withdrawals, atomic account transfers, and event-driven
bill payments backed by an immutable double-entry ledger.

> This is an educational implementation. All data is held in memory and is reset
> when the backend restarts.

## Pages

- [[New Engineer Onboarding]]: system overview, architecture, flows, code map,
  and development guide
- [[Requirements]]: functional requirements with acceptance criteria
- [[Business Rules]]: validation rules and ledger invariants
- [[Bill Payment Flow]]: asynchronous payment, settlement, and reversal
- [[API]]: HTTP endpoints, status codes, and error codes

## Source

- Repository: <https://github.com/ruufimon/double-entry-system>
- Ledger flow diagram: [`spec/LedgerFlow.md`](https://github.com/ruufimon/double-entry-system/blob/main/spec/LedgerFlow.md)
