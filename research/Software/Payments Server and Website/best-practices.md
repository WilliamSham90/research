# Payments best practices: security, tax and law

**IDs** are PY-20 – PY-34. **Sources** are listed in [../../SOURCES.md](../../SOURCES.md). Accessed 30 November 2026.

> **Not legal or tax advice.** The rows quote the law, SARS and the card industry. Whether a rule applies depends on how PigeonRacers is registered and who buys (a person, a club, a company). Confirm with an accountant and a lawyer.

## 1. Card security

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| PY-20 | **PCI DSS, SAQ A (from January 2025):**<br>• The PCI SSC **removed requirements 6.4.3 and 11.6.1** (payment-page script controls) and 12.3.1 from SAQ A.<br>• It **added an eligibility criterion:** merchants must "confirm their site is not susceptible to attacks from scripts that could affect the merchant's e-commerce system(s)".<br>• Effective **31 March 2025**. "They do not remove or diminish the underlying requirements within PCI DSS." | S144 | Verified | Hosted checkout. Every page has a strict CSP: scripts only from the site, no inline script, forms post only to the site, no framing; pages work without JavaScript (Portal §8–9) | Match: your CSP and no-third-party-script rule are what makes the new eligibility statement easy to sign |
| PY-21 | **3-D Secure is mandatory in South Africa:** "mandated [by] the Payment Association of South Africa (PASA) and all ecommerce merchants need to implement 3D Secure for all card transactions where a card is not present". | S145, S138 | Verified (Standard Bank); Secondary (PayFast) | Hosted checkout | Match: the provider's page runs 3-D Secure. Nothing to build |
| PY-22 | **Checking a webhook (Paystack's current rules):**<br>• "Read the raw request body as bytes, **before any JSON parsing**."<br>• Check the signature header.<br>• "Reject the event if `t` is more than **300 seconds** before or after your server's time."<br>• "Return a 200 OK response **immediately**. Long-running tasks lead to a request timeout."<br>• Resending "isn't idempotent… your handler must **ignore events it has already processed**." | S131 | Verified | "Webhooks checked by signature and applied once (`ExternalEventId`)" (Portal §6); checklist S-38 | Match (signature and once). **Check:** the raw body, a timestamp window, and answering `200` before the slow work (adding time on the licence server) |
| PY-23 | **Confirm before giving value:** verify the transaction through the provider's API, and check the **amount** (and currency and reference) match the order. | S132, S137 | Verified (Paystack); Secondary (PayFast) | Not stated | **Gap:** before marking an order `Paid`, re-read the transaction from the provider and compare amount, currency and `PR-` reference |
| PY-24 | **Retries are long and can arrive out of order:** Peach retries for 30 days (S136); Keygen-style senders 15 times over about 3 days (S105). | S136, S105 | Verified | `ExternalEventId`; "Status changes are applied in order of the provider's event time, not arrival time" (`ClubServer_DB_Design.md:2183`) | Match |

## 2. Tax (South Africa)

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| PY-25 | **VAT registration is compulsory** above taxable supplies of **R2 300 000** in 12 months, **on or after 1 April 2026** (R1 000 000 before). | S146 | Verified (SARS) | "VAT is an open decision"; receipts have no tax lines yet (Portal §6, §11) | n/a until sales near the threshold. Watch the 12-month total |
| PY-26 | **Services to non-residents** may be **zero-rated** (VAT Act s11(2)(ℓ)), with documentary proof: **a tax invoice and written confirmation from the recipient that it isn't a resident**. Exclusions apply. | S147 | Secondary (snippet of a SARS note) | — | If VAT-registered: a "We are based outside South Africa" confirmation at checkout for foreign buyers, kept with the order |
| PY-27 | **Tax invoices:** a **full tax invoice** is needed where the price **exceeds R5 000**. | S148 | Secondary (a SARS draft) | Numbered receipts per paid order (Portal §6) | Once VAT-registered: receipts become tax invoices with the VAT number, and the buyer's details above R5 000 |

## 3. Consumer law (South Africa)

**Who ECTA protects:** ECTA s1 defines a "consumer" as "any natural person who enters or intends entering into an electronic transaction with a supplier as the end user of the goods or services" (S149, Verified).
- The cooling-off right (s44) and the 14-day cancellation (s43(3)) protect **individuals buying for themselves**, not a club or company buying as a juristic person.
- The s43(1) list is still worth following for every buyer, since the same pages serve both.

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| PY-28 | **ECTA s43(1): what the selling website must show**, including:<br>• **The seller:** full name and legal status; physical address and phone; web and email address; registration number and office bearers (a company); an address for legal service.<br>• **The sale:** a description; the **full price including taxes and fees**; the manner of payment; the terms and how to save them; when the service is delivered.<br>• **Afterwards:** how to keep "a full record of the transaction"; the **return, exchange and refund policy**; the **security procedures and privacy policy** for payment and personal information; the **s44 rights**. | S149 | Verified (the Act) | **Still open:** "terms of sale for club server licences, and the website's privacy notice" (Portal §11) | **Gap:** use s43(1) as the checklist for the terms and the Buy/Checkout pages. Billing history already covers "a full record" |
| PY-29 | **ECTA s43(2):** the buyer must have "an opportunity (a) to review the entire electronic transaction; (b) to correct any mistakes; and (c) to withdraw from the transaction, before finally placing any order". If not, they may cancel within 14 days (s43(3)). | S149 | Verified | Checkout shows "The order and its total" (Portal §4) | Match (partly). Add **Change** and **Cancel** on Checkout (see PY-43) |
| PY-30 | **ECTA s43(5):** the supplier "must utilise a payment system that is sufficiently secure"; it is liable for damage if not (s43(6)). | S149 | Verified | Hosted checkout, 3-D Secure | Match |
| PY-31 | **ECTA s44 cooling-off:**<br>• A consumer may cancel a **service** "within seven days after the date of the conclusion of the agreement", without reason or penalty.<br>• Payment is refunded "within 30 days of the date of cancellation".<br>• **Not** for "services which began with the consumer's consent before the end of the seven-day period" (s42(2)(d)). | S149 | Verified | Paid time is added at once (or after the trial) (Portal §5) | **Check:** either ask for consent at checkout ("Start my time now. I understand I can't cancel once it has started"), or allow refunds within 7 days. This applies to individuals only (see "Who ECTA protects" above) |
| PY-32 | **Consumer Protection Act s14 (fixed-term agreements):**<br>• Doesn't apply "to transactions between juristic persons".<br>• The consumer may cancel at any time on **20 business days' notice**; the supplier may charge a "reasonable cancellation penalty".<br>• **40 to 80 business days before expiry**, the supplier must notify the consumer in writing of the expiry and their options.<br>• At expiry the agreement "will be automatically continued on a **month-to-month** basis" unless the consumer ends it or renews for a fixed term. | S150 | Verified (the Act) | Reminders 14 and 3 days before the paid period ends (`ClubServer_DB_Design.md:751`); prepaid time simply ends | **Check with a lawyer:** whether a 1–12 month prepaid licence sold to a person (not a company) is a "fixed-term consumer agreement". If so, the 40–80 business-day notice and the month-to-month rule matter |

## 4. Selling to UK customers

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| PY-33 | **UK subscription rules:** the Consumer Subscription Contracts (Cancellation and Information) Regulations 2026 are in draft, set to "come into force on **1st January 2027**". They cover **subscription contracts** (ones that renew or continue), under the DMCC Act 2024. | S151 | Secondary (snippet of the draft) | Prepaid; no auto-renew | n/a now. They would matter if auto-renew is added for UK consumers (PY-80) |
| PY-34 | **No card data stored.** | S144 | Verified | checklist S-38 | Match |
