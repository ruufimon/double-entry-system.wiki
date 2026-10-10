# API

The backend listens on `http://localhost:8080` (override with `PORT`). The
Angular dev server proxies `/api/*` to it.

## Endpoints

| Method | Endpoint | Success | Description |
| --- | --- | --- | --- |
| `GET` | `/ping` | `200` | Health check |
| `PUT` | `/accounts/:accountId` | `201` created, `200` existing | Open an account (idempotent) |
| `GET` | `/accounts/:accountId/balance` | `200` | Ledger-derived balance |
| `GET` | `/accounts/:accountId/activities` | `200` | Customer-facing activity |
| `GET` | `/accounts/:accountId/overview` | `200` | Consistent balance and activity snapshot |
| `POST` | `/accounts/:accountId/deposits` | `200` | Deposit `{"amount": 25.50}` |
| `POST` | `/accounts/:accountId/withdrawals` | `200` | Withdraw `{"amount": 25.50}` |
| `POST` | `/accounts/:accountId/transfers` | `200` | Transfer `{"destinationAccountId":"recipient-123","amount":25.50}` |
| `POST` | `/accounts/:accountId/bill-payments/inquiries` | `200` | Look up a bill and get a quote |
| `POST` | `/accounts/:accountId/bill-payments/:inquiryId/confirm` | `202` | Start payment processing |
| `GET` | `/accounts/:accountId/bill-payments/:paymentId` | `200` | Payment status |
| `GET` | `/admin/accounts` | `200` | Operational summaries for all accounts |
| `GET` | `/admin/accounts/:accountId` | `200` | Complete operational account detail |

Transfer activity uses `transfer_out` on the source and `transfer_in` on the
destination. Both records share a transfer ID and expose the other account in
`counterpartyAccountId`.

## Errors

Errors return JSON in the form:

```json
{ "error": "insufficient_funds", "message": "Available balance is 50.00; requested amount is 80" }
```

| HTTP | Error codes |
| --- | --- |
| `400` | `invalid_account_id`, `invalid_deposit_amount`, `invalid_withdrawal_amount`, `invalid_transfer_amount`, `same_account_transfer`, `invalid_request`, `invalid_biller_code`, `invalid_biller_reference`, `invalid_bill_payment_inquiry_id`, `invalid_bill_payment_id`, `invalid_bill_payment_amount` |
| `404` | `account_not_found`, `biller_not_found`, `bill_not_found`, `bill_payment_inquiry_not_found`, `bill_payment_not_found` |
| `409` | `insufficient_funds`, `bill_not_payable`, `bill_payment_already_completed`, `bill_payment_in_progress` |
| `410` | `bill_payment_inquiry_expired` |
| `500` | Compensation failure |
| `502` | `biller_settlement_failed` |
