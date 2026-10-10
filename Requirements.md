# Requirements

Each requirement has an ID and acceptance criteria. The **Verified by** column
points at the Playwright end-to-end tests in `ui/e2e/`.

## Accounts

| ID | Requirement | Acceptance criteria | Verified by |
| --- | --- | --- | --- |
| ACC-1 | A customer can open an account by entering an account ID. | A new account is active, holds THB, and starts with a balance of ฿0.00 and no activity. | `open-account.spec.ts`: opens a new account |
| ACC-2 | Opening an account is idempotent. | Re-entering an existing account ID opens the same account with its balance unchanged. The API returns `201` on creation and `200` when the account already exists. | `open-account.spec.ts`: reopening an existing account |
| ACC-3 | Account IDs are validated. | IDs must be 1–64 letters, numbers, underscores, or hyphens. Invalid IDs show an error and the submit button is disabled. | `open-account.spec.ts`: rejects an invalid account ID |
| ACC-4 | An account that does not exist is handled clearly. | The dashboard shows a "Start with your first deposit" prompt instead of an error. | `open-account.spec.ts`: first-deposit prompt |
| ACC-5 | The dashboard shows the current balance and activity. | The balance is derived from the ledger. Each activity shows its operation, time, status, signed amount, and the balance after it. | `money-operations.spec.ts` |

## Deposits and withdrawals

| ID | Requirement | Acceptance criteria | Verified by |
| --- | --- | --- | --- |
| MON-1 | A customer can deposit funds. | The balance increases by the amount and a **Deposit** activity (`+`) is recorded. | `money-operations.spec.ts`: deposits funds |
| MON-2 | A customer can withdraw funds. | The balance decreases by the amount, the new balance is shown, and a **Withdrawal** activity (`−`) is recorded. | `money-operations.spec.ts`: withdraws funds |
| MON-3 | A withdrawal cannot overdraw the account. | A withdrawal larger than the balance is rejected with `insufficient_funds`. No ledger entry is written and the balance is unchanged. | `money-operations.spec.ts`: rejects a withdrawal larger than the balance |
| MON-4 | Amounts are validated before submission. | Zero, negative, non-numeric, or more-than-two-decimal amounts are rejected in the form and never sent to the API. | `money-operations.spec.ts`: blocks invalid amounts |
| MON-5 | Concurrent withdrawals cannot overdraw an account. | Parallel withdrawals against the same account never produce a negative balance. | Backend: `InMemoryLedgerRepositorySpec` |

## Transfers

| ID | Requirement | Acceptance criteria | Verified by |
| --- | --- | --- | --- |
| TRN-1 | A customer can transfer funds to another existing account. | The source decreases and destination increases by the same amount in one ledger transaction. | `transfer.spec.ts`: transfers funds and records linked activity |
| TRN-2 | Transfer activity identifies direction and counterparty. | The source shows **Transfer sent**, the destination shows **Transfer received**, both share a transfer ID, and each names the other account. | `transfer.spec.ts` |
| TRN-3 | A transfer cannot overdraw the source. | Insufficient funds return `409`; neither account balance changes and no transfer activity is written. | Backend: `BankingServletSpec`, `TransferServiceSpec` |
| TRN-4 | Both transfer accounts must exist and differ. | Missing accounts return `404`; transferring to the same account returns `same_account_transfer`. | Backend: `BankingServletSpec` |
| TRN-5 | Concurrent transfers remain atomic. | Parallel transfers cannot overdraw the source or over-credit a destination. | Backend: `InMemoryLedgerRepositorySpec` |

## Bill payment

| ID | Requirement | Acceptance criteria | Verified by |
| --- | --- | --- | --- |
| BIL-1 | A customer can look up a bill before paying. | Entering a biller code and two reference codes returns the current amount due and a quote expiry time. Nothing is charged at this step. | `bill-payment.spec.ts`: pays the demo bill |
| BIL-2 | Unknown bills are reported. | References that do not match a bill show `bill_not_found` and the customer stays on the details step. | `bill-payment.spec.ts`: reports an unknown bill |
| BIL-3 | A customer confirms the quoted amount to pay. | Confirming returns `202 Accepted` with a payment ID and opens a status page that updates until the payment finishes. | `bill-payment.spec.ts`: pays the demo bill |
| BIL-4 | A successful payment produces a receipt. | The receipt shows the amount, biller, receipt code, paid-at time, and remaining balance. A **Bill payment** activity (`−`) is recorded. | `bill-payment.spec.ts`: pays the demo bill |
| BIL-5 | A payment without sufficient funds is rejected safely. | The status page shows "Your money is safe". No ledger entry is written and the balance is unchanged. | `bill-payment.spec.ts`: rejects when funds are insufficient |
| BIL-6 | A bill cannot be paid twice. | Looking up a bill that is already paid returns `bill_not_payable`. | `bill-payment.spec.ts`: refuses an already-paid bill |
| BIL-7 | Quotes expire. | A quote is valid for 5 minutes. Confirming an expired quote is rejected (`410`, `bill_payment_inquiry_expired`) and the UI disables confirmation. | Not yet covered by e2e |
| BIL-8 | A failed biller settlement is reversed. | If settlement fails after the account is charged, an inverse ledger transaction restores the balance and the payment ends as `failed`. If the reversal cannot be applied, the payment ends as `manual_review`. | Backend: `InMemoryLedgerRepositorySpec`, `BillPaymentRoutesSpec` |

See [[Bill Payment Flow]] for the full sequence and [[Business Rules]] for the
validation rules behind these requirements.
