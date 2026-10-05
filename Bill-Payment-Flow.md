# Bill Payment Flow

Bill payment has two customer steps, **inquiry** and **confirmation**, followed
by asynchronous processing over an internal message bus.

## Customer steps

1. **Inquiry.** The customer submits a biller code and two reference codes. The
   biller returns the current debt and the system issues a quote that expires
   after 5 minutes. No money moves.
2. **Confirmation.** The customer confirms the quote. The API returns
   `202 Accepted` with a `paymentId` and processing continues in the background.
3. **Status.** The UI polls the payment status until it reaches a final state.

## Payment statuses

| Status | Meaning | Final? |
| --- | --- | --- |
| `awaiting_account_charge` | Waiting for the banking domain to charge the account. | No |
| `settling` | The account was charged; settling with the biller. | No |
| `reversing` | Settlement failed; restoring the customer's balance. | No |
| `completed` | The biller confirmed payment and issued a receipt. | Yes |
| `failed` | The charge was rejected, or it was reversed after a failed settlement. The customer's money is safe. | Yes |
| `manual_review` | The reversal could not be applied and needs an operator. | Yes |

## Processing sequence

```mermaid
sequenceDiagram
    participant UI
    participant BP as Bill payment
    participant Bus as Message bus
    participant Bank as Banking / ledger
    participant Biller

    UI->>BP: confirm inquiry
    BP-->>UI: 202 Accepted (paymentId)
    BP->>Bus: BillPaymentChargeRequested
    Bus->>Bank: charge account
    alt account missing or insufficient funds
        Bank->>Bus: BillPaymentChargeRejected
        Bus->>BP: status = failed
    else charged
        Bank->>Bus: BillPaymentChargeCompleted
        Bus->>BP: status = settling
        BP->>Biller: settle
        alt settlement succeeds
            BP->>Bus: BillPaymentCompleted (status = completed)
        else settlement fails
            BP->>Bus: BillPaymentChargeReversalRequested (status = reversing)
            Bus->>Bank: append inverse transaction
            alt reversal appended
                Bank->>Bus: BillPaymentChargeReversed (status = failed)
            else reversal rejected
                Bank->>Bus: BillPaymentChargeReversalRejected (status = manual_review)
            end
        end
    end
```

## Responsibilities

- **Banking domain** is the only component that writes to the ledger.
- **Bill-payment process manager** coordinates settlement and compensation.
- **Audit log** records the operational events from the bus.

The source diagram is in
[`spec/LedgerFlow.md`](https://github.com/ruufimon/double-entry-system/blob/main/spec/LedgerFlow.md).
