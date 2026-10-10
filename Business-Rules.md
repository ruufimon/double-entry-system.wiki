# Business Rules

## Validation

| Rule | Detail |
| --- | --- |
| Account ID | 1–64 characters: letters, numbers, underscores, or hyphens. |
| Biller code | 1–64 characters: letters, numbers, underscores, or hyphens. |
| Reference codes | Reference code 1 and 2 are each required, 1–128 characters. |
| Amount | Must be positive, with no more than two decimal places. |
| Currency | All balances and amounts are in THB. |

## Ledger invariants

1. **Balanced transactions.** Every ledger transaction has equal debit and
   credit totals. Unbalanced transactions are rejected.
2. **Immutability.** Completed transactions are never edited or deleted.
3. **Corrections by reversal.** A mistake or failed settlement is corrected by
   appending an inverse transaction. A transaction can be reversed only once.
4. **Derived balance.** An account's balance is always calculated from its
   ledger entries; it is never stored or set directly.
5. **No overdraft.** A withdrawal, transfer, or bill payment is applied only
   when the available balance covers the full amount, including under
   concurrent requests.
6. **Atomic transfer.** A transfer contains the source debit and destination
   credit in one transaction. Both accounts must exist and must be different.

## How business operations map to ledger entries

| Operation | Debit | Credit | Customer effect |
| --- | --- | --- | --- |
| Deposit | Cash | Customer | Increase |
| Withdrawal | Customer | Cash | Decrease |
| Transfer | Source customer | Destination customer | Decrease for source; increase for destination |
| Bill payment | Customer | Biller clearing | Decrease |
| Bill payment reversal | Biller clearing | Customer | Increase |

Customers see business operations (Deposit, Withdrawal, Transfer sent,
Transfer received, Bill payment, Bill payment reversal) rather than debit and
credit directions.

## Demo data

The in-memory biller has one bill:

| Biller code | Reference 1 | Reference 2 | Debt |
| --- | --- | --- | --- |
| `demo-biller` | `customer-001` | `invoice-001` | THB 100.00 |

It can be paid only once per backend run.
