# PigeonRacers — the customer portal (portal.pigeonracers.org)

_The design of the customer portal: where the people who run club servers make an account, buy licence time, get and copy their servers' activation codes, see their billing history and ask for help. It describes only the current design; changes are in the **Change log** at the end._

_"The portal" elsewhere in these documents means a club server's own web pages. This site is always **the customer portal**._

## 1. What it is

- **Who uses it:** whoever pays for a club server: a club, a federation or a person running one for them. Racers never need it: the app is free, and connecting to a club is free.
- **What they do there:**
  - make an account, confirm their email address, sign in, and look after their sign-in (password, optional two-step, remembered computers, sessions);
  - get a **free trial key** for a new server (one per account), or **buy** 1, 3, 6 or 12 months for a new server or one they already have;
  - see each server's licence (trial, paid until, overdue, read-only), **copy** its activation code while it is unused, and ask for a **new code** (after restoring a server from a backup, for example);
  - see their **billing history**, with a receipt for each payment;
  - **ask for help** with a form that emails us, and find our contact details.
- **What it is not:** it signs no licences, holds no signing key and never sees a club server's clubs, members, birds or results. The licence server does the licensing; the customer portal asks it to, over a private API (section 7).

## 2. Where it lives

- **Folder and repository:** `portal.pigeonracers.org\` (its own git repository), beside the other sites. `public\` is the subdomain's document root and holds only `index.php`, `.htaccess`, `.user.ini` and the static files (styles, scripts, fonts, pictures); the code, settings and data are in `private\`, outside it.
- **Hosting:** the same cPanel hosting, PHP 8.5 (as the licence server: PHP's own `openssl`, `pdo_mysql`, `curl`, `mbstring`, no Composer packages), its own MySQL database (`ACCOUNT_portal`) and its own login (`ACCOUNT_portalapp`), which can't reach the licence server's databases.
- **Separate from the licence server, honestly:** the two are separate programs with separate databases and logins, meeting only through the private API (owner's decision, 15 Nov 2026). A mistake in the customer portal (a wrong query, a missed check) can't read or change the licence tables or reach the signing key through the database. On the **same cPanel account** both run as the same system user, so someone who could run their own code through either could read the other's files: the separation is at the database and API level only. A separate cPanel account for `licence.` remains the stronger step (Domain Plan, **Still open**).
- **The front lock** (owner's decision, 15 Nov 2026): while it is being tested, the whole customer portal sits behind **cPanel's Directory Privacy**, a username and password asked by the web server before any page of ours runs. cPanel keeps it in `public\.htaccess`, so uploading a new `.htaccess` removes it without a word. So the portal checks for it too: with `require_front_lock` on (the default), every page is refused unless the web server says someone passed the lock, and **test payments work only while that is so** (section 6).

## 3. Accounts and signing in

### Signing up

- **Name, email address and password**, and a tick to agree to the customer portal's privacy notice (**Privacy notice**, section 4). (Terms of sale for club server licences are needed before it opens: **Still open**.)
- **The email address is confirmed** with a link (valid 24 hours, single use, stored only as a hash). Opening the link changes nothing, since a mail scanner may open it: its page has one button that confirms (the same for a new address's link). Until it is, the account can sign in but can't get keys or buy. The link can be sent again (rate-limited). An account whose address isn't confirmed within **7 days** is cleared by the hourly job, with its sign-ins and Activity: by then it is almost surely a mistyped or someone else's address, and its name and address have no use.
- **Sign-up is limited** per internet address (10 an hour) and for everyone together (50 sign-up emails an hour, counting every one that really went, of either kind: a confirmation, or "someone tried" to an address that has an account, so the count says nothing about which), since each one emails whatever address was typed; one address gets at most 3 sign-up emails a day, a resent confirmation included, whatever happens to its account in between; both give the same calm answer. When the overall limit turns someone away, the next hourly job says so once. Every per-address limit counts an IPv6 `/64` as one address.
- **Nobody learns whether an address has an account.** Signing up with an address that already has one shows the same "check your email" page, and that email says someone tried to sign up with it, with a link to reset the password. The same work is done either way (the password hashed), and the emails that could tell (sign-up, a reset, a lock) are sent after the answer has gone, where PHP can (LiteSpeed, PHP-FPM), so the time taken doesn't tell either.

### Passwords

- **At least 15 characters, at most 128** (NIST SP 800-63B-4: 15 for a password that may be the only factor, as it is while two-step is optional). No rules about symbols or capitals, and no forced changes. This differs from the club server's 12 (S-09): the customer portal's accounts hold licences and payments, and two-step is optional here.
- **Refused if common or guessable:** a short built-in list of the most common passwords, and anything containing the person's email address, name or "pigeonracers". **Checking against known leaked passwords** (the "Have I Been Pwned" range lookup, which sends only the first 5 characters of the password's hash) is an outside service: it is not used until the owner says (**Still open**).
- **Stored with Argon2id** (`password_hash`, at least 19 MiB of memory, 2 passes, the OWASP minimum), or bcrypt where this PHP has no Argon2. An older hash is upgraded at the next sign-in.
- **Changing it** needs the current password (and a code if two-step is on); it ends every other session and forgets every remembered computer, and an email says it changed.

### Signing in

1. **Email and password,** and **Remember me** (owner's request, 15 Nov 2026): kept for **30 days from signing in, never extended**. Without it, the sign-in ends when the browser closes, and after at most 12 hours.
2. **Two-step,** if it is on and this computer isn't remembered: a 6-digit code from an authenticator app, or one of the 10 recovery codes. **Don't ask again on this computer for 30 days** (owner's request, 15 Nov 2026) remembers this browser: a random token in its own cookie, stored only as a hash, for 30 days, never extended.
- **Wrong passwords:** 5 in a row lock the account's password sign-in for 15 minutes, and an email says so. Tries are also limited per internet address (20 an hour), so one address can't lock out many accounts. Wrong codes count the same way.
- **What a refusal says:** "That email address and password don't match", never which was wrong.
- **Each code works once** (the last code's time step is kept), and a recovery code is used up.

### Two-step (optional)

- **Turned on** from Account, Sign-in and security (owner's request, 15 Nov 2026: optional), only with the password and a confirmed address (a borrowed session, or someone who signed up with another person's address, can't put their own authenticator on it): the portal draws a QR code itself (no outside service), shows the key to type instead, and asks for a code to prove it worked. Then it shows **10 recovery codes**, once, to save or print; each is kept like a password (salted Argon2id), never as a plain hash.
- **Turned off,** or the recovery codes made again, only with the password and a current code. Turning it off forgets every remembered computer. Each change is emailed.
- **The authenticator's secret** is encrypted (AES-256-GCM, the key in the settings file), never stored readable.

### Remembered computers and sessions

- **Account, Sign-in and security** lists this account's sessions (when, which browser, the newest internet address's first part) and remembered computers, with **Sign it out** on each other session, **Sign out everywhere else** and **Forget all remembered computers**.
- **Sessions** are kept in the database by a hash of a random token in a `__Host-` cookie (HTTPS only, this host only, not readable by scripts, `SameSite=Lax`). A new sign-in always gets a new token; signing out ends it on the server too.

### Forgot password

- **Email address in, the same answer always** ("If there's an account for that address, we've emailed a link"). The link is valid 1 hour, single use, stored as a hash. Setting a new password ends every session and forgets every remembered computer; two-step stays as it was.
- Rate-limited per address and per account.

### Your data, billing details and closing an account

- **Download my data** (Your account, Profile): one JSON file of the account (never the password, the authenticator's key or recovery codes), its servers as **Servers** shows them (never an unused key: a secret for the club server), its orders, sign-ins, remembered computers and Activity. Asked for the password (and a code), limited as the other re-asked changes are, and noted in Activity.
- **Billing details** (Your account, Profile): a billing name and address, each field with its `?` note. Each order copies them when it is made and its page prints them (else the account's name), so an order keeps the details it was made with. No tax number or VAT lines: those wait for the VAT decision (section 11).
- **Close my account** (the coordinator's decision of 22 Dec 2026, without writing in): a red button on Your account leads to a page saying exactly what happens, confirmed with the password (and a code). At once the account is signed out everywhere, its remembered computers forgotten, and it gets one email saying so; after it, only the emails about the account's safety (a reset link, a change to how it signs in, a lock, and one if it is kept), so its owner can still get back in. An account whose address was never confirmed is simply removed at once. For **14 days** it is only marked: signing in shows "Your account is set to close on <date>" with **Keep my account**, and nothing else opens. Then the hourly job erases what names the person (name, email address, password, authenticator, recovery codes, sign-ins, Activity, billing details, each order's copy too) and keeps the row, without them, for the orders: sales records, kept **7 years** from each order (South Africa's Tax Administration Act asks for five years from the tax return, the UK six from the year's end) and then deleted. A server's licence is not touched: time paid for runs to its end; its unused key goes. An order waiting for payment is paid or cancelled first, and one whose paid time hasn't reached the licence server is waited for, whatever held it up (Help puts a refused one right). What the licence server holds about the person (each portal-made installation's contact email) is its own and stays.

### Emails it sends

Confirm your email address; someone tried to sign up with your address; reset your password; your password changed; two-step turned on or off; recovery codes made again; your account was locked for 15 minutes; your email address is changing (to the old address) and confirm the new one; a payment received (with its receipt); your account is set to close, and your account was kept (while an account is closing it gets only these and the others about its safety: the reset link, a change to how it signs in, a lock; never refused by address alone, only when written to the closing account); a server's licence ending, 30 days and 7 days before and once when it has ended, a free trial's 2 days before its end and once when it has ended, an "N days before" one skipped when time was added to the server here (or it was made) less than N days ago (each once per server and end date, sent by the hourly job: noted before it goes and finished once it went, or when the mail server refused that address, a dead mailbox, which leaves a line in the account's Activity and fails no step, unless 3 or more of one run are refused and they are at least half of its reminders, which fails the step with words pointing at the mail set-up; one never finished, the mail system down or a run that died, is tried again by a later run once its last try is 6 hours old, three tries in all, after which it is finished as not delivered with a line in Activity; one held back because its account was set to close meanwhile is noted no more, so it goes if the account is kept; and one handed over with no answer counts as sent; with the link to that server's **Buy** page; on unless the account turns them off on **Your account**, since they are about its own purchase, not advertising); and copies of nothing else. Each is plain text, from the customer portal's own mailbox, over SMTP with the website's rules (SSL/TLS or STARTTLS only; `site-private/smtp.php`, copied).

## 4. The pages

The same look as the club server's portal (section 9): a dark sidebar with the logo, **PigeonRacers** and **Customer portal**; the page's title row; cards and lists from the shared styles.

| Page | What it holds |
|---|---|
| **Sign in**, **Make an account**, **Forgot password**, **Two-step**, **Confirm your email** | A white card over a photo that fills the window, as the club server's sign-in (`auth.css`): the photo holds from form to form and changes on a reload or a new visit. |
| **Dashboard** | Each server with its licence and days left; what needs doing (confirm your email, a key not yet used, a licence ending within 14 days, overdue); the newest payments; two-step's state with a nudge to turn it on; a link to Help. |
| **Servers** | Every server on the account: name, licence, paid until, last seen, program version, and its key while unused (**Copy**). **Get a free trial key**, **Buy a new server's key**. **List** or **Cards** (two links in the shared `segmented` look, List first and the default; the choice in the address, `?view=cards`; cards are the Dashboard's server cards with the version, the key and **Buy time**, and print as the list). No servers yet: what to do next, as on the Dashboard. |
| **A server** | Its licence in full; **Buy time**; **Copy key** while unused; **New code** (with a warning: the server's current login stops, it must be activated again with the new code); **Rename**. |
| **Buy** | 1, 3, 6 or 12 months for a new server or a chosen one, with the price, then **Checkout**. |
| **Checkout** | The order and its total; while payments are emulated, a clear **Test payment** box: **Pay (test)** and **Fail (test)**. No card details are ever asked for. |
| **Billing** | Every order: number, date, what for, amount, state; each paid one has a **Receipt** to print or save as PDF. |
| **Help** | A form (what it's about, which server, the message) that emails us, our email address, and links to the docs and FAQ. |
| **Close your account** | What happens, in the code's numbers; the password (and a code) and a red **Close my account**; or the order to pay, cancel or wait for first. |
| **Privacy notice** | `/privacy`, open signed out (a wider sign-in card) and signed in (in the frame): what the portal keeps, why, for how long (the code's own numbers), its cookies, who sees it, the emails and how to stop them, Download my data and Close my account, and whom to write to (the website's contact address, as `security.txt` gives it); the website's notice for the rest. Linked from sign-up's tick and the foot of every page. It describes what the code does, not legal advice: the owner has it read. |
| **Account** | Tabs: **Profile** (name; email address, changed by confirming the new one; emails before a licence ends, on or off; billing details; **Download my data**; **Close my account**, a red button to its own page), **Sign-in and security** (password, two-step, recovery codes, sessions, remembered computers), **Activity** (this account's sign-ins and changes, the last 12 months). |

## 5. Servers and keys

- **A key is a server's activation code** (licence server, **Activation**): it starts with `PR-`, is used once, and expires 7 days after it was made. The club server's **Settings**, **Licence** takes it.
- **Free trial key:** one per account (added to the owner's one-trial-per-address rule below, so the portal doesn't hand out keys the licence server will refuse), once its email is confirmed. Activating it starts the usual 7-day trial. The licence server's database keeps the rule itself (a unique column), so however many requests arrive at once, one makes the key and the rest are told the account has had it.
- **One free trial per server address** (owner's request, 15 Nov 2026): the licence server notes the **internet address** a portal key's server activates from (a keyed hash; for IPv6, its /64 network, since a server's IPv6 address can change within it) when it gets a trial, and that address never gets another trial. A trial-only key activating from an address that had one is **refused**, with a message saying to buy time for it in the customer portal: the key stays unused, so time bought for it then activates it. A paid key from such an address activates straight into its paid time. **What it doesn't stop:** a server that moves to a new internet address, or many servers behind one shared address (only the first gets a trial). It is the server's internet address, not its web address: the club server doesn't send its web address yet, which needs a club server release. **Servers our staff make** (our own hosted servers share one address) aren't held to it.
- **Paid time** (owner's decision, 15 Nov 2026): for a new server, the months bought follow the 7-day trial (or start at activation, where no trial is due), so nothing is lost while a key waits to be used. For a server already running, they're added to the end of its paid time (or from today, if it has run out). A server overdue or read-only becomes active again at once.
- **Copying a key later:** the licence server keeps only a hash of a code, so the customer portal keeps the unused code itself, **encrypted** (AES-256-GCM), and deletes it once it's used or expired. This is the one place a code is kept after it was first shown.
- **New code:** makes a new 7-day code and **stops the server's current login**: the server keeps working on its stored licence until it is activated with the new code. Asked for only with a confirmation saying so, and the password again.
- **Prices** (owner's decision, 15 Nov 2026): in **South African rand** for now, from the settings file, per period: 1, 3, 6 and 12 months. The figures shipped are **test prices**, marked so. Prices are held per currency, so more currencies can be added later for selling worldwide (**Still open**). Amounts are whole cents, shown as `R 1 200.00`.
- **Servers per account:** any number, each bought separately.

## 6. Payments

- **Emulated for now** (owner's decision, 15 Nov 2026): **Pay (test)** marks the order paid and adds its time on the real licence server; **Fail (test)** marks it failed. **No card number or bank detail is ever asked for or stored.**
- **Only behind the front lock:** test payments work only while `payments` is `emulated` **and** the front lock is on and was passed (section 2). Otherwise checkout says payments aren't open yet.
- **Orders:** a number (`PR-000123`), the account, what for (a new server or which one), months, amount and currency, its state (`Pending`, `Paid`, `Failed`, `Cancelled`), when paid and how (`Emulated`). An order is applied to the licence server once, by its own ID (the API is idempotent); if the licence server can't be reached, it stays **Paid, being applied** and the hourly job tries again. If the licence server **refuses** the time for a reason the portal knows (100 years already waiting: activate it first; the order number already applied with other contents, `409`), the order and its server's page say so in the portal's own words, that the payment is safe, and what to do next. Only the `409` is for good: never tried again by itself, staff must look, and `private/bin/retry-order.php <order number>` puts it back in line once put right and tries it at once (any other paid order not yet applied it simply tries at once, its tries kept; while the hourly job is trying that order it says so and exits with its own code, 3). Any other refusal stays in line: tried every hour for a day, then once a day, its tries counted afresh when an order turns from unreachable to refused or back; the customer gets one general line for one the portal doesn't know (the payment is safe, we keep trying), and the licence server's own words are kept for staff only. Only the hourly job parks an order: a customer's page view notes only an order's first answer and never makes its state worse. A paid order still not applied after **24 tries of the hourly job** (a day; the customer's own tries don't count), or parked for staff, is told to the owner once in the hourly job's output, and again whenever the licence server's refusal changes its words, never on every run. After a licence server restore, `private/bin/resend-orders.php --since <the copy's time>` sends every order applied since then again (the guide, 6i).
- **Unpaid orders:** one still **Waiting for payment** after 30 days is cancelled by the hourly job (it stays in Billing as cancelled).
- **Receipts:** one per paid order, printable, to the billing name and address the order was made with (section 3), else the account's name, and its email address; while payments are emulated each says **Test payment, no money was taken**. **No tax lines yet:** VAT is an open decision (club server design, **Payments**).
- **Later, a real provider:** its own hosted checkout page, so card details never touch this server; its webhooks checked by signature and applied once (`ExternalEventId`). Which provider is **Still open**.

## 7. The licence server's private API

New on the licence server: `POST /portal/v1/<action>`, JSON in and out, as `/licence/v1`.

- **Who may call it:** only the customer portal, with a 256-bit API key in the request's JSON (`portalKey`, as `/licence/v1/renew` carries a server's login), compared with its hash in the licence server's settings. Anything else: `401`; 30 wrong keys from an address in an hour, then `429`. The portal's own calls are never counted, so no customer's busy hour can hold up another's. HTTPS only.
- **Every call names the customer** (`accountId`, the customer portal's account ID), and the licence server refuses (`404`) any server that isn't that account's: the customer portal checks it too.

| Action | What it does |
|---|---|
| `servers/create` | A new installation (`HostedBy = Customer`, made by the portal, for that account and contact email) with its 7-day code; returns its ID and code. `trial` says whether it is a free trial key. Made for an order (`orderId`), it is made once: the same order again gets that server back, with a fresh code while unactivated. A second free trial key for the account is answered `409`, also when two requests arrive at once. |
| `servers/list` | That account's servers: name, whether activated, licence state and dates, last renewal, program version, whether a code is waiting and until when. |
| `servers/new-code` | A new code for one of them (the licence server's **new code**, its login cleared). |
| `servers/rename` | A new name. |
| `servers/add-time` | `orderId`, `months`, `amountMinor`, `currency`: adds the months as section 5 says. The order ID is the licence event's `ExternalEventId`, so the same order is applied once however often it is sent. |

- **The licence server's own records:** every call is a `LicenceEvents` row (`Source = Portal`), with the order's amount and months, never card data. Staff see portal-made installations and payments in the staff pages as before, marked **From the customer portal**.
- **New columns** (expand only): on `installations`, `portal_account_id`, `trial_key` (a free trial key), `prepaid_months` (months bought before activation, added after the trial) `trial_address_hash` (unique when set: the second activation from one address can't win a race for a trial) and `trial_account_id` (the account again, only on its free trial key's row, unique: the second request for an account's trial key can't win a race either; the licence server's `005-trial-account.sql`). `licence_events.source` takes `Portal`.

## 8. Security

- **Every page:** HTTPS (HSTS), a strict Content-Security-Policy (scripts, styles, fonts and pictures only from the site; no inline script or style; forms post only to the site; no framing), `nosniff`, `Referrer-Policy: same-origin`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy`, a tight `Permissions-Policy`; pages after sign-in are `no-store`.
- **Forms:** every POST carries a token tied to the session (or to the signed-out visitor's short-lived cookie on the sign-in forms) and must come from the site itself (`Origin`); a refused one says so and changes nothing.
- **Re-asking:** changing the email address, password or two-step, getting a new code, and turning on two-step ask for the password again (and a code when two-step is on).
- **Everything one account sees is its own:** every query is by the signed-in account; another account's server, order or receipt is `404`. Checked by a test.
- **Input:** checked, not repaired: lengths, formats (email addresses as the website's form checks them), allowed values; plain text only, encoded when shown; SQL only with parameters.
- **Logs:** errors to PHP's log without passwords, codes, keys or tokens; the account's **Activity** keeps its sign-ins and changes for 12 months (internet addresses shortened to their first part).
- **Rate limits:** sign-in, sign-up, forgot password, resending confirmation, two-step codes, the help form and the API, per internet address and per account; sign-up also for everyone together.
- **The hourly job** (`private/bin/cron.php`): clears expired sessions, links and codes and accounts never confirmed in 7 days, erases accounts 14 days after they asked to close (and their orders after 7 years), retries paid orders not yet applied, cancels orders unpaid after 30 days, and trims Activity to 12 months; paid time first. Each step runs on its own: one that fails is one line and the next still runs. It prints nothing when all is well, so cPanel's cron email means something: one plain line per problem ("PigeonRacers customer portal: <what>: <words>"), each held-up order once. The run is noted with what failed.
- **`/.well-known/security.txt`** (RFC 9116): the licence server's, with this site's address as `Canonical` and the same `Expires`, so one yearly reminder renews them all. A static file, behind the front lock while it is on, as every file is.
- **The health address** (`GET /health`, for an outside uptime checker, as the licence server's): `200 {"status":"fine"}` only when the hourly job ran in the last two hours and found nothing wrong (every step done, the database and the licence server answering): it asks one database question and never the licence server itself; otherwise `503 {"status":"failing"}`, never which part. `no-store`, 120 an hour per address. While the front lock is on it sits behind it like every page: the checker sends the lock's username and password (Basic authentication); it is never let through the lock.

## 9. The look

- **One style** (`CLAUDE.md`): the club server portal's shared files, copied byte for byte (`main.css`, `forms.css`, `popup.css`, `auth.css`, `parts.css`), its fonts (Saira, Barlow), icons (Bootstrap Icons, the same sprite), logo and sign-in photos (13, each in three crops); a check compares the copies with the club server's. The customer portal's own frame and pages are in `portal.css`.
- **Sign-in look** (owner's request, 15 Nov 2026): as the club server's: a white card over a photo that fills the window, held from form to form, changed on a reload or a new visit. No pigeon photos.
- **Links** (owner's request, 9 Dec 2026, as on pigeonracers.org): a line draws in from the left on hover and leaves to the right; a link in a sentence or a table keeps a thin line at rest, a back link has none until hovered. Only in `portal.css`: the shared files are unchanged, and buttons, tabs, the side menu, the person's menu and cards keep their own looks.
- **No script needed:** every page works without JavaScript; `portal.js` adds Copy buttons, showing a password, and the phone menu.

## 10. Testing

- **On this computer, never against William's data:** throwaway Docker stacks: PHP 8.5.12 with the licence server beside the portal on MySQL 8.4 and MariaDB 11.4, emails written to a folder (`tests/run.php`); and Apache with PHP 8.5.12, the portal's `.htaccess` and a Directory Privacy block as cPanel writes it (`tests/front-lock.sh`).
- **The checks:** the API's rules on the licence server (its own suite, both databases); the customer portal's suite (sign-up, confirmation, sign-in, lockout, two-step and recovery codes, remembered computers, Remember me's 30 days, reset, sessions, the front lock and test payments, keys, orders applied once, one account never seeing another's); and a run in Edge through the whole stack.
- **On the hosting:** the guide's steps end with William signing up, getting a trial key, buying time with a test payment and activating a test club server with it.

## 11. Still open

- **The payment provider** and when real payments start; **VAT** (club server design, **Open decisions**).
- **More currencies** for selling worldwide (owner, 15 Nov 2026: later).
- **Checking passwords against known leaks** (Have I Been Pwned's range lookup): an outside service, the owner's call.
- **The club server sending its web address** at activation, so one free trial is tied to the server's address rather than its internet address: needs a club server release.
- **Before it opens:** terms of sale for club server licences; the privacy notice read by someone who knows the law (it describes what the code does); the website's privacy notice pointing to it.

## Change log

Newest first.

### 2026-12-26 — A server removed on the licence server (follows the owner's request there)
- Staff can now remove an installation (`PigeonRacers_Domain_Plan.md`, section 6). **Buy time** offers the servers the licence server still has, and an order or a payment for one removed is refused before any money moves. When the licence server can't be asked, it goes on as before.

### 2026-12-22 (batch P5) — the reviewer's five last findings in P4 (decided for William while he was away)
- **Send it again** shows what was done: a new link sent, or that none was (the limits). **Orders:** an order's tries start again when it turns from unreachable to refused or back, so a refusal after an outage gets its day of hourly tries before the owner is told; `retry-order.php` puts back in line only a parked order, simply tries any other (its history kept), and says so with exit code 3 while the hourly job holds the order. **Emails before a licence ends:** 3 or more refused (5xx) in one run, at least half of it, fail the step pointing at the mail set-up; a mail fault is tried again only 6 hours on, three tries in all, then finished as not delivered with a line in Activity; one held back because the account was set to close meanwhile is noted no more, so a later run sends it if the account is kept. **The privacy notice** and the hint on Your account name a free trial's email 2 days before its end. No migration.

### 2026-12-22 (batch P4) — what the reviewer found in P3's fixes, and the end round's screenshots (decided for William while he was away)
- **Orders:** only a `409` parks a paid order for staff; any other refusal stays in line (every hour for a day, then once a day; the owner told again when its words change; migration `010-order-retries.sql`); a customer's page view never makes an order's state worse; `retry-order.php` puts a parked order back in line. Closing shows an order's own words (activate the server, not write in).
- **Emails before a licence ends:** a dead mailbox (a 5xx to the address or the message) finishes the reminder as not delivered, with a line in Activity, and no longer keeps `/health` failing; only a fault of the mail system fails the step; a reminder noted but never finished is tried again, three tries in all, and one handed over with no answer counts as sent (`011-reminder-tries.sql`).
- **Sign-up limits:** the overall limit counts every sign-up email sent, of either kind; one address gets at most 3 a day whatever happens to its account (signing up, closing at once and signing up again sends no more). The overall limit can still be used up by someone with many addresses: kept, as without it the mailbox's hourly allowance, reset links included, could be spent instead.

### 2026-12-22 (batch P3) — what the two reviewers found in P1 and P2 (decided for William while he was away)
- **The hourly job** runs each step on its own, paid time first, and notes what failed; `/health` reads only that (migration `008-job-failures.sql`). **Emails:** a reminder is noted only once sent; no "N days before" email just after buying; a free trial gets one email 2 days before its end in place of the 30- and 7-day ones (`009-trial-reminder.sql`); a closing account still gets its safety emails, and a new "your account was kept". **Orders:** only the hourly job's tries count; a refusal the portal doesn't know is for good, told in one general line; `resend-orders.php` after a licence server restore. **Closing:** an account never confirmed is removed at once; closing waits for every paid order not yet applied. **Limits:** an IPv6 `/64` counts as one address; the overall sign-up limit counts only confirmation emails sent, and its reaching is told once.

### 2026-12-22 (batch P2) — Download my data, Close my account, the privacy notice, billing details, security.txt (decided for William while he was away)
- **A person's own data** (the research's ranked list): **Download my data** and **Close my account** without writing in (14 days marked, then erased; orders kept 7 years without the person; migration `006-close-account.sql`), the portal's own **Privacy notice** at `/privacy`, **billing details** printed on each order made after them (`007-billing-details.sql`; no tax lines), and `/.well-known/security.txt`. Closing an account is no longer Still open.

### 2026-12-22 — Servers as a list or as cards; sign-up's overall limit; held-up orders; the health address (decided for William while he was away)
- **Held-up orders** (F4, S4): a refusal from the licence server is shown on the order and the server's page in plain words; a `409` (the order number already applied with other contents) is never retried; an order still not applied after 24 tries is told to the owner once. **The hourly job** is silent when all is well; **`/health`** answers fine or failing for an outside checker, behind the front lock while it is on. Orders unpaid after 30 days are cancelled.
- **Emails before a licence ends** (S11, the coordinator's decision): 30 and 7 days before and once when it has ended, a trial's end included (not when paid time already follows it); kept once per server and end date (`licence_reminders`, `005-licence-reminders.sql`); off on Your account (`accounts.licence_emails`, on by default).
- **The research's short list** (22 Dec 2026): an emailed link confirms only by its page's button; recovery codes kept like passwords (codes made before stop working: nothing is live yet); one other sign-in can be signed out on its own; an empty Servers or Billing says what to do next.
- **Sign-up for everyone together** (S7): at most 50 an hour beside 10 per internet address (five addresses' worth, the ratio of the website's contact form), the same answer for both. **Accounts never confirmed** are cleared by the hourly job after 7 days, with their sign-ins and Activity (the link lasts 24 hours and can be sent again; a week covers someone away for a few days, and nothing is kept for an address nobody owned up to).
- **Servers** gets the one **List | Cards** switch (the run's decisions I/1 to I/5): List first and the default, the choice in the address; a card is the Dashboard's server card, now the shared club tile with its name as the one link (never the whole card); Cards print as the list. Nothing else in the customer portal gets the switch.

### 2026-12-20 — One free trial key per account, kept by the database (owner's request)
- **`trial_account_id`** on the licence server's `installations` (migration `005-trial-account.sql`, expand only): the account on its trial key's row, unique. Twenty requests at once for one account's trial key made one key but answered three with a server error (deadlocks); now one makes the key and the rest get `409`. Months bought for a server not yet activated are refused in words past 100 years of waiting time.

### 2026-12-09 — Links draw their line on hover (owner's request)
- **The look:** links take the website's hover line, in `portal.css` only (section 9). The month calendar's `month-*` styles also arrived in the copied `parts.css` (the app's List or Calendar); nothing here uses them.

### 2026-11-15 — The customer portal designed (owner's requests and decisions)
- **New:** portal.pigeonracers.org, the customer portal: accounts with optional two-step, Remember me and remembered computers for 30 days; free trial keys and paid months (1, 3, 6, 12) in rand; keys to copy and new codes; billing history and receipts; a help form. Its own program and database, asking the licence server over a private API (owner's decision); one free trial per server address; paid time after the trial (owner's decision); emulated payments only behind cPanel's Directory Privacy (owner's decision).
