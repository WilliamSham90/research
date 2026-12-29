# A user-friendly checkout

**IDs** are PY-40 – PY-47. **Sources** are listed in [../../SOURCES.md](../../SOURCES.md). Accessed 30 November 2026.

## What makes people give up (Baymard)

Baymard Institute's list, **last updated 22 September 2025**, puts the average abandonment rate at **70.22%** across 50 studies. Leaving out "just browsing", the reasons are:

| Reason | Share | What it means for the portal |
|---|---|---|
| Extra costs too high (shipping, tax, fees) | **40%** | Show the full price, including any VAT or fee, on **Buy**, not first at the provider |
| Delivery too slow | 20% | Say "Your server gets the time at once" (or "after its trial") |
| Didn't trust the site with card details | **19%** | Say card details are typed on the provider's page, never on ours |
| The site wanted me to create an account | 18% | An account is needed (keys belong to an account). Say so before Buy |
| Too long / complicated checkout | 17% | Keep it to Buy → Check → Pay → Done |
| Website had errors / crashed | 17% | Handle a provider that's down: say so and keep the order |

Source: S152 (Verified).

## Pages and patterns

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| PY-40 | **Show the whole price early** (40% leave over extra costs). ECTA also requires "the full price … including … taxes and any other fees" on the site (s43(1)(i)). | S152, S149 | Verified | **Buy**: months, server, price, then Checkout; amounts like `R 1 200.00` (Portal §4–5) | Match. When VAT or fees arrive, show them on **Buy** |
| PY-41 | **Build trust at the card step** (19% distrust). | S152 | Verified | A hosted checkout | **Gap (small):** one plain line on Checkout: "You'll pay on [provider]'s secure page. We never see your card." Add the provider's name and 3-D Secure |
| PY-42 | **Accounts put some people off** (18%). | S152 | Verified | An account with a confirmed email is required to buy (Portal §3) | n/a: it's needed. Say why on the Buy page ("Your keys and receipts are kept in your account") |
| PY-43 | **Check answers before paying.** GOV.UK: "Show a single check answers page immediately before the confirmation screen", with a **Change** link per answer. This is also ECTA s43(2) (review, correct, withdraw). | S153, S149 | Verified | **Checkout:** "The order and its total" | Add **Change** links (server, months) and a **Cancel** that leaves nothing behind |
| PY-44 | **The confirmation page** should:<br>• confirm the payment was received;<br>• give a **short reference number**;<br>• show a clear summary (amount and description);<br>• "clearly state **what is going to happen next**";<br>• say a receipt email is coming. | S154 | Verified (GOV.UK Pay) | Order number `PR-000123`, a receipt, the key to copy (Portal §4–6) | Add "what happens next": "Your server picks this up within a day, or press **Renew now** on its Settings, Licence" |

## Accessibility (WCAG 2.2)

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| PY-45 | **2.5.8 Target Size (Minimum), AA:** pointer targets "at least **24 by 24 CSS pixels**", unless spaced so a 24 px circle on each doesn't overlap another. | S155 | Verified | Icon buttons such as **Copy** (Portal §9) | **Check** the small icon buttons |
| PY-46 | **3.3.7 Redundant Entry, A:** information already given "in the same process" is "auto-populated, or available for the user to select". | S155 | Verified | The account holds the name and email | Pre-fill the buyer's name and email; don't ask again |
| PY-47 | **3.3.8 Accessible Authentication (Minimum), AA:** no "cognitive function test (such as remembering a password …)" at any sign-in step, unless there is an alternative or "a mechanism … to assist" (for example a password manager or pasting). | S155 | Verified | Passwords of 15+ characters; authenticator codes (Portal §3) | **Check:** allow paste and password managers on every sign-in, re-ask and code field (`autocomplete="current-password"`, `one-time-code`), so long passwords stay accessible |

**Already right in the design:** every page works without JavaScript; contrast meets WCAG AA; status is never shown by colour alone; the money format is consistent (`PROJECT_BRIEF.md`, design system).

**Paying in rand from abroad:** a Paystack South Africa account settles only in ZAR (S130). Say on Checkout: "Charged in South African rand (ZAR); your bank converts it."
