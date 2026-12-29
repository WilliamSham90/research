# Payment automations

What the customer portal should do by itself. Your model is **prepaid time that doesn't renew automatically**, so card-retry ("dunning") automations for failed renewals don't apply. The jobs that matter are confirming, applying once, reconciling, reminding, receipts and refunds.

**IDs** are PY-60 – PY-67. **Sources** are listed in [../../SOURCES.md](../../SOURCES.md). Accessed 30 November 2026.

| ID | Automation | Why (source) | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|---|
| PY-60 | **Payment confirmed → time added, once** | Webhooks can repeat, so apply each order only once (PY-22, PY-24) | S131, S136 | Verified | `add-time` keyed by `orderId`; "Paid, being applied" until the licence server answers, retried by the hourly job (Portal §6–7) | Match |
| PY-61 | **Reconcile pending orders** | Paystack sends webhooks "for just successful transactions". An abandoned or failed payment sends nothing, so it must be fetched with the verify API | S132 | Verified | The hourly job retries paid orders not yet applied (Portal §8) | **Gap (small):** the same job verifies `Pending` orders older than, say, 30 minutes, and marks them `Paid`, `Failed` or `Cancelled` (abandoned) |
| PY-62 | **A watch on webhooks** | Senders retry for 3 to 30 days; signature failures or a stuck endpoint go unseen otherwise | S136, S105 | Verified | Errors go to PHP's log (Portal §8) | Gap (small): count refused signatures and unapplied events, and show them on the licence server's **Needs attention**, or email staff |
| PY-63 | **Expiry reminders** | CPA s14 may need notice **40–80 business days** before a fixed-term consumer agreement ends (check with a lawyer, PY-32) | S150 | Verified (the Act) | Server admins are emailed 14 and 3 days before the paid period ends; the portal's dashboard flags licences ending within 14 days (`ClubServer_DB_Design.md:751`; Portal §4) | **Check:** for 6- and 12-month purchases, add a reminder about 60 business days before, with the options ("buy more time" / "let it end") |
| PY-64 | **Receipts and tax invoices** | Once VAT-registered, a full tax invoice is needed above R5 000 (PY-27) | S148 | Secondary | A numbered, printable receipt per paid order, emailed (Portal §3, §6) | Match now. Later: VAT number, VAT amount and the buyer's details |
| PY-65 | **Refunds** | ECTA s44(3): a refund "within 30 days of the date of cancellation" | S149 | Verified | No refund flow; `Cancelled` is an order state; the licence server can only **add** time (Portal §6–7) | **Gap:** a staff refund action that calls the provider's refund and takes the months back off the licence server (a `remove-time` call, also once per order) |
| PY-66 | **Emails at each step** | GOV.UK Pay: tell the user a receipt email is coming (PY-44) | S154 | Verified | "a payment received (with its receipt)" (Portal §3) | Match. Consider "payment failed, your order is still open" with a link back to it |
| PY-67 | **Trial-to-paid nudges** | Not researched. Your own schedule is already set | — | Not found | Trial emails at the start and 2 days before the end (`PROJECT_BRIEF.md:223-224`) | Match |
