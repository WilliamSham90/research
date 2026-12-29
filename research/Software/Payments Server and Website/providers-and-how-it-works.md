# Payment providers and how payments work

**IDs** are PY-01 – PY-14. **Sources** are listed in [../../SOURCES.md](../../SOURCES.md). Accessed 30 November 2026.

## 1. How a hosted checkout works

```
Customer           Customer portal (yours)             Provider                 Licence server
   │  Buy 6 months     │                                   │                          │
   ├──────────────────►│ order PR-000123, Pending          │                          │
   │                   ├── create payment (amount, ZAR, ───►│                          │
   │                   │    reference PR-000123)            │                          │
   │◄──── redirect to the provider's own payment page ──────┤ card + 3-D Secure        │
   │                   │                                   │                          │
   │◄──── redirect back ("return URL": never proof of payment)                        │
   │                   │◄── webhook / ITN (signed) ────────┤                          │
   │                   ├── verify: signature, then ask ───►│                          │
   │                   │    the provider's API for status,  │                          │
   │                   │    amount, currency, reference     │                          │
   │                   │ order Paid ─── add-time (orderId, once) ────────────────────►│
   │  receipt email ◄──┤                                   │                          │
```

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| PY-01 | **With a hosted payment page, card data never touches your server.** That's what puts a merchant on the shortest PCI questionnaire, SAQ A (see PY-20). | S144 | Verified | "its own hosted checkout page, so card details never touch this server" (Portal §6); "No card number or bank detail is ever asked for or stored" | Match |
| PY-02 | **The return redirect isn't proof of payment.** "Webhooks are the preferred option for confirming a transaction status, but we currently send webhook events **for just successful transactions**." Statuses include `abandoned`, `failed`, `ongoing`, `success` and others. Confirm with `GET /transaction/verify/:reference`. | S132 | Verified | Webhooks checked by signature, applied once by `ExternalEventId` (Portal §6) | Match (webhooks). **Gap:** confirming through the API, and handling orders that never get a webhook (see PY-23, PY-61) |
| PY-03 | **PayFast's ITN** (its webhook) has **four checks:** the signature matches; the request comes from PayFast; the **amount equals what you expected**; PayFast confirms the data when it is posted back. | S137 | Secondary (PayFast's own docs need JavaScript and couldn't be read) | — | n/a: the amount check is the one to copy for any provider |
| PY-04 | **Peach Payments** expects `200` and retries other answers "for 30 days" with growing gaps. Webhooks can arrive **out of order**: "The webhook payload contains a `timestamp` that you can use to identify the correct order of webhooks." | S136 | Verified | `ExternalEventId`; "Status changes are applied in order of the provider's event time, not arrival time" (`ClubServer_DB_Design.md:2183`) | Match |

## 2. Providers that could serve a South African seller

| ID | Provider | What the sources say | Sources | Confidence | Fit |
|---|---|---|---|---|---|
| PY-10 | **Paystack** (owned by Stripe) | **Currencies and costs:**<br>• Serves businesses registered in Nigeria, Ghana, **South Africa** and others.<br>• South African businesses can take international Visa, Mastercard and **American Express**.<br>• **They're settled in ZAR only**; only Kenya- and Nigeria-based businesses can take USD.<br>• International cards cost **2.9% + R1.00 (VAT excl.)**.<br>**Technical:**<br>• Signed webhooks with a timestamp.<br>• A verify API.<br>• Recurring card charges. | S130, S131, S132, S133, S134 | Verified (S130–S133); Secondary (S134) | **Good** for rand prices. UK clubs would pay in rand, converted by their bank |
| PY-11 | **Stripe, signing up directly** | "Stripe's extended network of African countries, **including South Africa, is powered by Paystack**." | S135 | Secondary | Same as PY-10 |
| PY-12 | **PayFast, Peach Payments** (South African gateways) | PayFast uses ITN with four checks (PY-03), and its blog covers the PASA 3-D Secure mandate. Peach has documented webhooks with 30-day retries, plus **payment links**. | S137, S138, S136 | Secondary (PayFast); Verified (Peach) | Possible alternatives to Paystack. Currencies and fees weren't checked |
| PY-13 | **Merchant of record** (the provider is the legal seller and handles foreign VAT) | • **Stripe Managed Payments:** "Your business must be based in one of the supported business locations", listed under **North America, Europe and Asia Pacific**. No African country, inferred from the region headings: the country lists themselves didn't load in the extract.<br>• **Lemon Squeezy:** "stops accepting new users and new store sign-ups" on **16 November 2026** and "stops processing transactions" on **31 March 2027**. | S139, S140 | Verified | **Neither is available** to a South African seller |
| PY-14 | **Paddle, FastSpring** (merchant of record) | • **Paddle:** lists payout currencies, but whether a **South African** seller is accepted wasn't found.<br>• **FastSpring:** pays out to all countries except nine (Cuba, Iran, Iraq, Myanmar, North Korea, Russia, Somalia, Sudan, Syria), as quoted from FastSpring's docs. | S143, S142 | Not found (Paddle seller rule); Secondary (FastSpring) | **Ask them directly** if you want GBP/EUR prices and foreign VAT handled for you |

**Not researched:** Yoco, Ozow and PayPal. They're known South African or global options, but their terms weren't checked here.

**Without an SDK:** every provider above works over plain HTTPS with JSON or form posts, which suits the portal's rule of PHP's own `curl` and no Composer packages (Portal §2). Check each provider's exact signature algorithm in its docs when building.
