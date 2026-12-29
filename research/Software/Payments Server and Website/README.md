# Payments server and website: research

How taking payments for club server licences works, which providers can serve a South African seller, and current best practice for security, the law, a user-friendly checkout and automation, checked against the customer portal design.

- **Researched:** 30 November 2026, with Tavily (search and extract), using 2025–2026 sources for anything that changes quickly.
- **Sources:** every URL is in [../../SOURCES.md](../../SOURCES.md), section **Payments server and website** (S130–S156).
- **The design it's compared with:**
  - `docs/PigeonRacers_Customer_Portal_Design.md`, especially §4 The pages, §5 Servers and keys, §6 Payments, §8 Security and §11 Still open.
  - `docs/PigeonRacers_ClubServer_DB_Design.md`: notices and licence states.
  - `docs/PigeonRacers_Security_Checklist.md`: S-38.

> **Not legal or tax advice.** The tax and consumer-law rows quote the law and SARS, but whether they apply to PigeonRacers depends on how the business is registered and who buys. Ask an accountant and a lawyer before payments go live.

**What the design assumes:**
- The business is in **South Africa**: the EULA's law, prices in rand, a `.co.za` test address.
- Customers may be anywhere: UK clubs, and selling worldwide later.
- Time is **prepaid** for 1, 3, 6 or 12 months. **It doesn't renew automatically.**

The research follows those assumptions.

## Files

| File | What's in it | IDs |
|---|---|---|
| [providers-and-how-it-works.md](providers-and-how-it-works.md) | How a hosted checkout and webhooks fit together, and which providers serve a South African seller (Paystack/Stripe, PayFast, Peach, merchant-of-record services) | PY-01 – PY-14 |
| [best-practices.md](best-practices.md) | PCI (SAQ A after the 2025 change), 3-D Secure in South Africa, webhook handling, VAT (SARS), ECTA, the Consumer Protection Act, UK subscription rules | PY-20 – PY-34 |
| [user-friendly-ui.md](user-friendly-ui.md) | Why people abandon checkouts (Baymard), check-your-answers and confirmation pages (GOV.UK), WCAG 2.2 | PY-40 – PY-47 |
| [automations.md](automations.md) | What to automate for prepaid time: confirming, applying once, reconciling, reminders, receipts, refunds | PY-60 – PY-67 |
| [additional-features.md](additional-features.md) | Auto-renew (and what it brings legally), more currencies, merchant of record, local payment methods, paying by invoice/EFT, payment links, several servers at once | PY-80 – PY-87 |

## The main findings

1. **Few providers serve a South African seller:**
   - **Stripe** reaches South Africa through **Paystack**, which settles South African businesses in **ZAR only**. International cards work but are charged in rand (**PY-10, PY-11**).
   - **Stripe's own merchant-of-record service** isn't open to South African sellers (**PY-13**).
   - **Lemon Squeezy** stopped taking new sellers on 16 November 2026 and stops processing on 31 March 2027 (**PY-13**).
   - **Paddle's** position wasn't confirmed (**PY-14**).
   - Selling in GBP or EUR, or having someone else handle foreign VAT, needs a direct question to Paddle or FastSpring.
2. **Your planned hosted checkout and strict CSP fit the lightest PCI route,** SAQ A after the January 2025 change (**PY-20**). **3-D Secure is mandatory** for online card payments in South Africa, and a hosted page handles it (**PY-21**).
3. **Webhook handling:**
   - Verify the **raw body** and a **timestamp**, answer `200` at once, and ignore repeats.
   - **Confirm with the provider's API** before giving time: Paystack sends webhooks only for successful payments, so pending orders must be checked by polling (**PY-22, PY-23, PY-61**).
4. **The law, in South Africa:**
   - **ECTA s43** lists what the selling website must show, and requires that buyers can review, correct or withdraw before paying.
   - **ECTA s44** gives 7 days to cancel a service, unless it started with the buyer's consent.
   - ECTA's "consumer" is a **natural person** buying as the end user. So s44 protects individuals who buy, not clubs or companies.
   - **CPA s14** may require an expiry notice **40–80 business days** ahead for fixed-term consumer agreements. Your reminders go at 14 and 3 days, so ask a lawyer.
   - **VAT registration** becomes compulsory above **R2.3 million** a year (from 1 April 2026).

   See **PY-25 – PY-32**.
5. **The UI:**
   - Show the **full price, with any tax**, before checkout. Extra costs are the top reason people abandon (40%).
   - Say plainly that card details go to the provider's page, since 19% abandon for distrust.
   - Add a check-your-answers step with **Change** links, and a confirmation page that says **what happens next**.
   - Meet WCAG 2.2.

   See **PY-40 – PY-47**.
6. **Small automations to add:**
   - Reconcile pending orders hourly (**PY-61**).
   - A refund path that also takes the time back off the licence server (**PY-65**).
   - An earlier expiry reminder for long purchases (**PY-63**).
