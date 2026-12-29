# PigeonRacers club server: the racing system

**What this is:** the design for running club races on the club server, from setting a race up, to members entering and paying, officials approving, basketing, clocking, results, lost birds, and past results. It is separate from the app's own race records, which stay on one computer. This replaces section 5 ("Setting up a race") of `PigeonRacers_ToDo_App_and_Server.md`.

**Written 17 November 2026** from your description, with the gaps filled and up-to-date research. **Agreed the same day** (your answers are in section 19), and fitted to what the club server already does (section 21). It is built in phases (section 23); the server's first version with it is **1.0.3**.

**Decided by the owner on 17 November 2026:**
- **Members do everything in the app:** upcoming races, registering, how to pay, proof of payment, their entries, Home late. Members may read their clubs on the server's web portal (owner's decision, 19 Nov 2026; the server design's **A member's own pages on the portal**), but entering, paying and proof of payment stay in the app; officials and server admins use the portal and the app.
- **A late entry is opened in the app,** not sent as a link (8.1).
- **Fanciers without the software are the club's racer profiles** the server already keeps, extended (section 9).
- **Q1 to Q11:** the defaults below stand.
- **The app's own racing is separate.** The loft's own race records in the app stay standalone: nothing from the server's races goes into them. Members reach the server's races only through the club's pages in the app.
- **The club's bank details** take effect 48 hours after a change, and any official can stop it in that time (3.2).
- **Proof of payment is a picture only** (6.2).
- **The payment reference is always the Profile ID and the race code** (3.2).
- **Q12: an official may mark paid or approve their own entry** (it's their club); each such payment or approval is marked **Self** wherever money is shown, and payment lines are never edited or deleted (7.3).
- **Q13: entrants from linked servers pay like everyone** (7.5): the same fee, EFT details, reference and approval; no one races free.
- **Q14: clock times come from the PigeonRacers arrival file at the clock-opening, or are typed by an official, or come from offline race day** (11.1). Reading clocks live through the app waits until a clock can actually be read (a maker's protocol, or a club's sample files and a real clock).
- **Q15: no chip numbers on the server.** Basketing is a tick per bird (10.1).
- **Nothing is live yet:** the software is only on the owner's computer and private website, so the server and the app change together, with no layers for older copies. The app stays **1.0.0**, and nothing is uploaded until the racing phases are done.

**How to read it:**
- **Default:** what a new club or race starts with; officials can change it.
- **Q1** to **Q15** mark the questions the owner answered; each answer is in section 19.
- **Added** marks something your description didn't mention that the design needs.
- Facts from outside are in section 20 (Sources).

---

## Contents

1. [The short version](#1-the-short-version)
2. [Who sees what](#2-who-sees-what)
3. [Club settings for races](#3-club-settings-for-races)
4. [Creating a race](#4-creating-a-race)
5. [A race's life](#5-a-races-life)
6. [Entering a race (members)](#6-entering-a-race-members)
7. [Payments and approval (officials)](#7-payments-and-approval-officials)
8. [After entries close: late entries](#8-after-entries-close-late-entries)
9. [Fanciers without the software](#9-fanciers-without-the-software)
10. [Basketing and liberation](#10-basketing-and-liberation)
11. [Clocking, velocity and results](#11-clocking-velocity-and-results)
12. [Race close and lost birds](#12-race-close-and-lost-birds)
13. [Past results and a member's race history](#13-past-results-and-a-members-race-history)
14. [Notifications](#14-notifications)
15. [Keeping the app in step](#15-keeping-the-app-in-step)
16. [The data: tables and fields](#16-the-data-tables-and-fields)
17. [Security, privacy and the audit log](#17-security-privacy-and-the-audit-log)
18. [Tests](#18-tests)
19. [Questions for you](#19-questions-for-you)
20. [Sources](#20-sources)
21. [How it fits the server that's already built](#21-how-it-fits-the-server-thats-already-built)
22. [Gaps and issues found, and how they're settled](#22-gaps-and-issues-found-and-how-theyre-settled)
23. [Build plan](#23-build-plan)
24. [Change log](#24-change-log)

---

## 1. The short version

**A member:**
1. opens **Upcoming races**;
2. presses **Register**;
3. picks verified birds, as single birds or in named teams;
4. sees the fee and the club's EFT details, with the exact reference to use;
5. pays, and can upload proof of payment.

**An official:**
1. sees one line per person: club, name, member number, birds, teams, amount due, paid or not;
2. marks payments received;
3. approves each entry. **Only approved entries race.**

Unpaid members are reminded 3 days before the race, with the club officials' contact details.

**After the race,** results list:
- each bird's position, owner, club, ring and details;
- the clock time to the millisecond;
- the clock variation (Var) and velocity.

When the race closes, birds not clocked are marked **Lost**. Each owner gets one message listing all their birds, and the app picks the change up by itself.

**Defaults:**

| Setting | Default | Where it's set |
|---|---|---|
| Entry fee basis | **Per team** (other choices: per bird, per person) | Club setting, per race |
| Entry fee | **20.00** in the club's currency (R20 for a rand club) Q1 | Club setting, per race |
| Limit on birds in the race | **Off** (unlimited); turn on and set a number | Per race |
| Limit on birds per member | **Off** (Added) | Per race |
| Who can enter | **This club's members only**; or any club on this server; or chosen clubs | Per race |
| Entries close | **24 hours before basketing starts**; other choices: at basketing, 48 hours before, or a date and time (see 4.3) | Club setting, per race |
| Payment due | **When entries close** | Per race |
| Unpaid reminder | **3 days before the race** (or 24 hours before payment is due, if that's earlier) | Club setting |
| Approval | **Every entry, by an official** | Fixed |
| Clock time shown | **Milliseconds** (or tenths, hundredths, whole seconds) | Server setting; a club can change it |
| Race closes | **18:00 on the day after liberation**, club time (Added) | Club setting, per race |
| A bird counts as lost | **When the race closes** (wait: 0 hours after close) | Club setting, per race |
| Results can be seen by | **Signed-in members of this server**; or **Anyone (public)** | Per race |
| Name on the public web page's results | **Initial and surname** (Added) | Club setting |
| A late entry lasts | **Until basketing starts**, used once | Per late entry |
| Distance | Worked out on the WGS84 earth shape, to the metre; or a distance the federation issued | Club setting |

---

## 2. Who sees what

Every page and every action checks the user's role on the server. A hidden menu is never the only protection.

| Role | Sees and does |
|---|---|
| **Member** | Upcoming races, their own entries and payments, results the race lets them see, their own race history, their club's officials' contact details. **Never:** other members' payments, settings or anything an official does. |
| **Club official** | Everything a member sees, plus, for races their club runs: entries, payments, approval, late entries, basketing, clocking, results, and their club's race settings. |
| **Official of a club taking part** (Added) | In another club's race their members entered: their own members' entries and payment state. They can't approve or change them; only the organising club does that, as it receives the money. |
| **Club treasurer** (Added, Q2) | An official who can change the club's EFT details (3.2). |
| **Server admin** | Everything, on every club, plus the server settings. |
| **Fancier without an account** (section 9) | Doesn't sign in. An official enters for them. |

**Under Public** (the server design's **Public**), every active member of an active club, official and server admin also reads, and can change nothing: the races to come that a club shares (21.4), and every published result on the server (13.1).

---

## 3. Club settings for races

**Where:** Club → Settings → **Races** (officials).

### 3.1 Defaults for new races
- Fee basis and amount (section 1 table), and a fee for **other clubs' members** (Added; empty means the same fee).
- When entries close, and when the unpaid reminder goes out.
- When the race closes, and when a bird counts as lost (12).
- How clock times are shown (11.4).
- Who can see results (**Results can be seen by**, with the race form's choices and help, 4.2), and how names show on public results.
- The distance method (11.2).

### 3.2 Payment details (EFT)
Shown on every race this club runs, under **How to pay**.

| Field | Notes |
|---|---|
| Account holder | The club's name as the bank has it. |
| Bank | |
| Account number | |
| Branch code | |
| Account type | Cheque, savings, business… |
| **Reference to use** | Built by the server for each entry: the person's **Profile ID and the race code**, such as `P10234-R07` (owner's decision, 17 Nov 2026: member numbers repeat between clubs and can be too long for a bank). Letters, numbers and a hyphen only, **20 characters at most** (Q3). |
| Extra instructions | Free text, such as "Send proof of payment to the treasurer". |

**Safety (Added):** a changed bank account is the classic payment fraud.
- Only the **treasurer** (or the server admin) can change these details, after typing the password again and a two-step code.
- **A change waits 48 hours** before members see it (owner's decision, 17 Nov 2026). Every official of the club is emailed at once, and **any of them can stop it** in that time; members keep seeing the old details meanwhile. The club's first details wait too: setting them is no safer than changing them.
- When it takes effect, members see **"The club's bank details changed on *date*"** above them for 14 days.
- The old details stay in the audit log.

EFT details are shown to **signed-in members only**, never on public pages.

### 3.3 Contacts shown to members
- The officials who agree to be contacted about races, with the phone number and email **each official chooses to show**.
- These show beside every payment message: "Not sure? Contact the club."

---

## 4. Creating a race

**Who:** a club official or the server admin. **Where:** Club → Races → **New race**.

### 4.1 The race

| Field | Required | Default | Notes |
|---|---|---|---|
| Name | yes | | |
| Race code | yes | made by the server: `R` + a number, unique in the club and season | Goes in the payment reference. |
| Season | yes | the current one | |
| Race day | yes | | The planned liberation day. |
| Earliest liberation | no | | |
| Station (release point) | yes | | From the club's stations; its position works out each loft's distance. |
| Age group | yes | | Young birds, yearlings, old birds, or open. Young birds take only rings of the season's year (6.3). |
| Distance category | no | worked out from the distance | Sprint, middle, long, marathon. |
| Description | no | | Shown to members. |
| Organising club | yes | the official's club | |

### 4.2 Who can enter

| Field | Default | Notes |
|---|---|---|
| **Who can enter** | **This club's members only** | Or: any club on this server; or chosen clubs. Its help ends: "A race open to every club on this server also shows under Public." |
| Chosen clubs | | When "chosen clubs" is picked. |
| Results can be seen by | **Signed-in members of this server** | Or: **Anyone (public)**. Its help: "Signed-in members: everyone signed in to this server, under Past results and Public. Anyone: also on the club's public web page, for anyone on the web." |

### 4.3 Entries and fees

| Field | Default | Notes |
|---|---|---|
| Entries open | when the race is published | |
| **Basketing** | | Start time, and a place (free text). Required: entries close from it. |
| **Entries close** | **24 hours before basketing starts** | Choices: at basketing; 24 hours before; 48 hours before; a date and time. Never after basketing starts. The page always shows the actual date and time. With basketing the evening before the race, these are your "on the day / 1 day / 2 days before flying". |
| **Limit on birds in the race** | **Off** | When on, the number of birds. Entries that would go over it are refused (6.4). |
| Limit on birds per member | **Off** | When on, the number. |
| Birds per team | **No limit** | Optional smallest and largest team. Q1 |
| **Fee basis** | **Per team** | Per bird, per team, or per person. |
| **Fee** | **20.00** | In the club's currency. |
| Fee for other clubs' members | the same | |
| Payment due | **when entries close** | |
| Unpaid reminder | **3 days before the race day** | Sent once (14). If payment is due earlier than that, it goes 24 hours before payment is due instead. |

**How the fee is worked out:**
- **Per bird:** fee × birds entered.
- **Per team:** fee × teams entered. **A single bird counts as one team** (Q4).
- **Per person:** the fee once, however many birds.

The amount due is worked out by the server and shown to the member before they submit.

### 4.4 Closing, results and lost birds

| Field | Default | Notes |
|---|---|---|
| Race closes | **18:00 on the day after liberation** | Or: a number of hours after liberation; a date and time. |
| Declare lost | **at race close** | Or: a number of hours after close. |
| Clock time shown | the club's setting (milliseconds) | |

### 4.5 Saving
- **Save as draft:** only officials see it.
- **Publish:** it appears under Upcoming races for everyone who may enter, and entries open at the time set.

---

## 5. A race's life

Each step is logged with who did it and when. Only the steps shown move forward; going back needs a reason.

| State | What happens | Who moves it on |
|---|---|---|
| **Draft** | Being set up. | An official publishes it. |
| **Open** | Members register and pay. | The server, at the closing time. |
| **Entries closed** | Officials finish approving. Unpaid entries are **Not approved – unpaid** (7.4). Late entries only as an official allows them (8). | An official, at basketing. |
| **Basketing** | Birds checked into baskets. | An official, when basketing is done. |
| **Basketed** | Birds that weren't basketed are **Withdrawn**. | An official enters the liberation. |
| **Liberated** | Liberation time and weather entered. Clocking is open. | The server, at race close. |
| **Closed** | Clocking closed. Birds not clocked are **Lost** (12). Provisional results. | An official publishes. |
| **Official** | Results final. Changes need a reason, and make a new version (11.6). | |
| **Postponed** (Added) | Weather. The race day itself moves (the old one stays in the audit log); every bird is checked again against other races that day, the times worked out from the race day move with it, and entries and payments carry over. Members are told. | An official, any time from Open to Basketed. |
| **Cancelled** (Added) | Entries end. Each payment is marked for **refund** or **credit to the next race**, as the club decides. Members are told. | An official, before Official. |

---

## 6. Entering a race (members)

**Where:** in the app, on the club's **Races** page (owner's decision, 17 Nov 2026). The app shows what the server sends; the server checks and works out everything (eligibility, limits, the amount due, the reference).

### 6.1 Upcoming races
A list, nearest first, of races the member may enter. Each row shows:
- the race, its club, the day, the station and the member's distance;
- **Entries close**: the date and time, and how long is left;
- the **fee** and its basis ("R20 per team");
- the places left, when there's a limit;
- the member's state: **Register**, **Entered – awaiting payment**, **Entered – awaiting approval**, **Approved**, or **Not approved**.

### 6.2 Registering
1. **Register:** one press creates the member's entry. Pressing twice still makes one entry.
2. **Choose birds:** only the member's **verified birds** that may race (6.3), shown with ring, name, colour and sex. Each is added either:
   - **as a single bird**, or
   - **to a team:** the member names the team ("Team A"), and a team can be reused.
3. **Check:** the birds, the teams, and **the amount due**, worked out by the server.
4. **Submit.** The entry is **Submitted**. The member sees **How to pay**:
   - the club's EFT details;
   - **the reference to use**, large, with a copy button;
   - the payment deadline;
   - the club's contacts: "Not sure? Contact the club directly."
5. **Proof of payment (Added):** the member can upload one **picture** (a photo or screenshot of the payment, owner's decision, 17 Nov 2026). The server makes a new, smaller JPEG of it, with nothing kept from the file sent (location data gone). The officials see it beside the entry. The entry says **Proof sent**.
6. **Until entries close:** the member can add, remove or move birds, or withdraw. The amount due changes with it. A paid amount that becomes too much is shown as **Credit** for the official to settle.

### 6.3 Which birds may race (Added)
A bird may be entered only if it:
- is **verified** and **owned by the member entering** it;
- is **not** archived, retired, dead, lost or sold;
- isn't **already in this race**, or in **another race on the same day** (any club on this server);
- **fits the age group:** young birds have a ring of the season's year; old birds and yearlings follow the club's rule.

A bird that fails any of these isn't offered, and the reason shows if the member searches for it.

### 6.4 The limits
- With a **limit on birds in the race**: an entry that would go over it is refused, with "Only *N* places left".
  - Two members taking the last places at the same moment can't both get them: the count and the save are one database step.
  - Birds in Submitted and Approved entries count. Not approved and Withdrawn don't.
- With a **limit per member**: the same, for one member's birds.
- When full, the race shows **Full**. A waiting list is left out of the first version (Q5).

---

## 7. Payments and approval (officials)

**Where:** Race → **Entries**.

### 7.1 One line per person (not crowded)

| Club | Name | Member no. | Profile ID | Birds | Teams | Singles | Due | Paid | Payment | Approval |
|---|---|---|---|---|---|---|---|---|---|---|
| Rand Flyers | Jan de Wet | GPU1234 | P-10234 | 12 | 2 (Team A, Team B) | 1 | R60.00 | R60.00 | **Paid** | **Approved** |
| Rand Flyers | Piet Nel | GPU0007 | P-10002 | 4 | 0 | 4 | R80.00 | R80.00 | **Paid · Self** | **Approved · Self** |

- **Self** (Q12): a payment an official recorded, or an approval they gave, for **their own** entry. It's allowed, as it's their club, and marked so it can always be checked.

- **Profile ID** (Added): a short number the server gives each person (`P-10234`), easy to read out on the phone. Never the internal id.
- **Filters:** club; unpaid; proof sent; awaiting approval; approved; not approved; self-recorded.
- **Search:** name, member number, ring.
- **Totals at the top:** members, birds, **due, recorded, outstanding**, and the **self-recorded** part of what's recorded (Q12).

### 7.2 The detail of one person
Opens from the line. It shows:
- each team with its birds (ring, name, colour, sex, strain), and the single birds;
- the proof of payment, if sent;
- the entry's history (submitted, changed, paid, approved);
- notes between the officials.

### 7.3 Marking paid and approving
- **Mark paid:** the amount received, the date, and how it was paid (EFT, cash, other), with an optional bank reference.
  - A partial payment shows **Part paid** and what's still owed.
  - **Each payment is a line of its own** (Q12). Every line keeps **who recorded it, when, the amount, the method and the bank reference**.
  - **A line is never edited or deleted.** A mistake is put right with a **reversing line** and a reason, so the log always shows what happened. What was paid is the sum of the lines.
  - **Self:** a line an official records for their own entry, or an approval they give it, is marked **Self** in the entries list (7.1), the race's **payment log**, and the treasurer's CSV (7.6). If money is ever short, the log shows who recorded what.
- **Approve:** the whole entry, once it's **Paid** or **Waived**. The official can first **remove a bird** with a reason (for example "ring not readable"), and the amount due is worked out again.
- **Reject:** with a reason the member sees.
- **Waive:** the fee, with a reason, then approve.
- **Approve several:** tick lines and **Approve**. Only lines that are paid or waived are approved; the rest are listed with why.
- An entry is **in the race** only when it's **Approved**, whatever its payment says.

### 7.4 Unpaid entries
- **3 days before the race day** (or 24 hours before payment is due, if that's earlier): each member whose entry isn't paid gets one message (14). It holds:
  - the amount and the reference;
  - the club's EFT details;
  - the deadline;
  - "If you think you have paid, or aren't sure, contact the club", with the officials' contact details.
  - It's sent once per member per race.
- **When entries close**, every entry still unpaid and not waived becomes **Not approved – unpaid**, and the member is told.
- An official can still mark it paid and approve it **until basketing starts**, for example when the money arrives late.

### 7.5 Other clubs' members, and linked servers
- The organising club's officials see every entrant, with their club, and do all the approving.
- The money goes to the organising club's account, with the same reference.
- The entrant's own club's officials see their own members' lines (2), read-only, so they can help a member who's unsure.

**Members of linked servers pay like everyone (Q13).** A link only means two servers share information, so their members can enter our races and ours theirs; it changes nothing about money.
- **The same for everyone:** every entrant pays the organising club the race's fee (the other-clubs fee, if one is set), sees the same EFT details and how to build the reference, and needs the same approval. No one races free.
- **A reference unique on the organising server:** the first time a linked server's member enters, the organising server gives them **a Profile ID of its own**, tied to their home server and their id there, and they keep it for every later race there. A Profile ID is never given twice, to anyone, local or linked, so their reference never matches a local member's.
- **Messages reach them** (the unpaid reminder, approval, lost birds, results) through what the link already carries: the home server pulls their entries' state and shows it in their app, and emails them as it emails its own members. **The 3-day unpaid reminder** reaches them like everyone's (owner's decision, 18 Nov 2026): the organising server marks it due, and the home server emails it once, with the amount still owed, the reference, the organising club's bank details and the deadline. **If neither reaches them** (no app sign-in, no email the home server can use), the organising officials see them listed as **can't be reached**. No new channel is built.
- **Their own club's officials** on their home server see their members' entries and payment state, read-only: the link already shares each entry's state and result with the home server (`LinkedRaceEntries`), and carries the payment and approval state too.
- **Refunds and credits** are between the entrant and the organising club, as for anyone. A credit can only be used in that club's races.
- **Shared across the link, and nothing else:** name, club, Profile ID, entries, payment state and approval state. **Never shared:** members' contact details, or any bank details other than the organising club's own EFT details.
- **The entrant agrees** to this when they enter, and the entry page says what is shared.

### 7.6 For the treasurer (Added)
- **Download payments** as CSV: name, club, member number, reference, due, paid, date, method, **who recorded it, and Self** (Q12). Reversing lines are in it too. Ready to tick off against the bank statement.
- **The race's payment log:** every line in order, with who recorded it and when, Self where it applies, and reversals beside what they reverse.

---

## 8. After entries close: late entries

Members can't register once entries close. They contact a club official, who can then do either of these:

### 8.1 Open a late entry (in the app)
Owner's decisions, 17 and 18 Nov 2026: the organising club's officials open one for **anyone allowed to enter the race**, not only their own members.
- **A member of this server:** the official picks one of the club's members, or types the person's **Profile ID** (shown on their app's account page) for someone from another club allowed to enter, and presses **Allow a late entry**. It is a permission kept on the server, not a link, so there is nothing to forward or steal. **They are told** by email and under the bell, and their app's race page shows **Enter late**, with when it stops.
- **A linked server's member:** a late entry only (their birds are on their own server, so they can't be entered for). The official chooses their server and makes a **late-entry code**, shown once, to give them; they type it in their app when they enter through their own server. It works only from that server.
- **The late entry:**
  - works **once**, for **that member and that race**, **until basketing starts** (the default);
  - uses the same page and rules as registering (6.2, 6.3);
  - can be **withdrawn** by the official before it's used.
- The entry still needs payment and **approval**, like any other.
- Every late entry opened, used or withdrawn is in the audit log.

### 8.2 Enter the birds for the member
- The official opens the race, picks the member (or types the **Profile ID** of anyone on this server allowed to enter the race; owner's decision, 18 Nov 2026), and ticks their verified birds, with the same rules as 6.3.
- The entry shows **Entered by *official***, and it is the member's entry in their own club, which their club's officials see.

---

## 9. Fanciers without the software

Some fanciers don't use PigeonRacers. Officials enter them so they can still race. **They are the club's racer profiles the server already keeps** (server design, **Inviting a racer**; owner's decision, 17 Nov 2026): an unclaimed account the club made, with an active membership, lofts and registered birds, that officials enter in races. This section adds what racing needs; nothing is a second kind of record.

### 9.1 Adding one
**Where:** the club's racers (**Members**, **Kept by the club** in the app, **Club members** on the portal) → **Add a racer**. As little as needed:

| Field | Required | Notes |
|---|---|---|
| Name and surname | yes | |
| Club | yes | the official's club |
| Member number | no | |
| Phone or email | no | For messages. Without them, the officials are told instead, so they can phone the fancier. |
| Loft position, or the federation's distance for each station | yes, for a distance | Without one, there's no distance, and no velocity. Q6 |
| Birds: ring numbers | yes | Typed in a list. Rings are tidied the same way as everywhere (trimmed, capitals, one separator). Colour, sex and strain are optional. |

- Birds an official adds are **verified by that official**, and the record says so.
- **Remembered for next time:** the fancier and their birds stay on the server, so the next race needs only ticks.
- **Added to what exists:** typing a list of rings at once; a fancier with only a phone number (their messages go to the club's officials, to phone them); federation-issued distances (16, `LoftStationDistances`).

### 9.2 When they start using PigeonRacers
- **No duplicates:** a ring is unique within the club once tidied, as registrations already are, and within a race. A bird with a ring already held by a fancier without an account is never made twice.
- **Claiming, as today** (owner's decision, 17 Nov 2026): an official adds the fancier's email address and sends the invitation. The fancier creates an account in the app with that address, and the emailed code proves it is theirs; the profile, birds, entries and results then become theirs. Nothing is matched on a name, member number or phone, and nothing is merged by an official's guess.
- **The app:** at its first sync, it finds the birds by ring, as it already does, and links them. Nothing is added twice.

---

## 10. Basketing and liberation

### 10.1 Basketing (Added)
- **The basket list:** the approved entries, by member, then team, then bird. Each bird gets a basket number, and **a tick when checked** (Q15: no chip numbers go to the server, for basketing or with arrivals; the bird's details are already there).
- A bird not ticked by the end of basketing is **Withdrawn**, and its fee isn't refunded unless the club says so (Q7).
- **Print:** the basket list, with spaces for signatures.

### 10.2 Liberation
- An official enters:
  - the **liberation time**;
  - the liberator;
  - the weather at the station (wind, cloud, rain);
  - for a two-day race, the **night hours** that don't count.
- The race becomes **Liberated**, and members are told (14).

---

## 11. Clocking, velocity and results

### 11.1 Where times come from
Owner's decision (Q14, 17 Nov 2026): **the file and typing, for now.**
- **The PigeonRacers arrival file** (CSV), imported by an official at the **clock-opening**:
  - **Columns,** one arrival a row, with a heading row: `ring`, `clock_serial`, `record_number` (may be empty), `arrived_at` (date and time with milliseconds and the offset, `2026-05-16T10:42:17.358+02:00`).
  - **Every row is checked:** the ring is a bird **approved and basketed** in this race; the clock's serial is a clock **registered to that bird's owner for this race**, as clock variations already are; the time is **after liberation**. A row that fails is listed with why, and nothing of it is used; every refusal is logged.
  - **The same arrival twice counts once:** matched by the clock's serial and record number, or else by serial, ring and time. Importing the same file again changes nothing.
  - **Race close goes by the clock's time:** an arrival whose clock time is before the close counts, however late the file is imported.
  - The server keeps its own time of import beside each clock time.
  - **No clock maker's own format for now.** One is added only when a club sends sample files and the clock is approved by its federation.
- **Typed in by an official:** for manual clocks, marked **Manual**, as today.
- **Offline race day** stays as it is, as the fallback.
- **Live reading through the app comes later.** The app recognises a plugged-in clock from what Windows reports, but reads none (L-40: it never opens a clock's port). Reading needs each maker's protocol, which they don't publish. The models the app recognises are all **to test on a real clock** before any counts as supported: Benzing M1, M2, M3, Express G2, Express G2+, ATIS TOP; TauRIS World Clock, Compakt XL, Compakt+, TauRIS 2000; Bricon Speedy; Unikon Champ, Champ+, Solo; Mega Live, Mega Black, Mega 3000 CE, Mega 3000 CE+, Mega Star; Tipes MC2100; and the club systems (Benzing, TauRIS, Bricon Club-Master, Mega base station).
- Federations accept arrival times only from approved systems. A time typed into an app counts only if the club's rules allow it.

### 11.2 Distance
- From the member's verified loft position to the station's, **in metres**:
  - **worked out on the WGS84 earth shape** (the Vincenty or Karney method, accurate to millimetres), or
  - **as the federation issued it** for that loft and station, when the club sets that. That distance then wins.
- **Q8 (decided):** WGS-84 by Vincenty's method, as the server already does, and the federation's issued distance where one is entered. A simpler spherical sum ("haversine") can be off by up to about half a per cent: more than a kilometre on a 300 km race.

### 11.3 Velocity
For each clocked bird:
1. **Clock variation (Var)** (Q11):
   - **What it is:** the clock's error, spread evenly between when it was set and when it was struck (opened), worked out from the seconds it was ahead or behind at each.
   - **How it's used:** the arrival is corrected by that amount.
   - **In results:** shown in seconds (+ or −).
2. **Flight time:** the corrected arrival, minus the liberation, minus the night hours that fall between them.
3. **Velocity:** distance ÷ flight time, in **metres per minute**, worked out from the full time and kept to a **thousandth of a metre per minute** (`decimal(9,3)`): finer than the two decimals of yards per minute the RPRA asks for (Research R-10).
- **The place is decided by that velocity,** never by the rounded number shown. Two birds with the same velocity to the thousandth share the place.
- **Shown to three decimals:** a club result's speed reads to the thousandth, in the club's unit, on every page fed by a server and in its files (`Units.VelocityForFile`, rounded in decimal, a half away from zero), so two birds a thousandth apart never read as a tie; the fancier's own races in the app keep two decimals.
- **Average velocity** (standings, a bird's or a member's history) is the total distance over the total flying time of the races it covers, never the mean of the velocities (RPRA Rule 185; Research R-40).

### 11.4 How times are shown
- **Server setting:** milliseconds (**default**), hundredths, tenths, or whole seconds, rounded to the nearest. A club can choose its own.
- Only the display changes. The time is kept as the clock recorded it, and the velocity always uses the full time.
- A time from a clock that records whole seconds shows `07:15:42`, never `07:15:42.000`, so it doesn't look more exact than it is (Added).

### 11.5 The results list

| Column | Example | Notes |
|---|---|---|
| Position | 1 | |
| Owner | Jan de Wet | On public results, as the club sets (J. de Wet). |
| Club | Rand Flyers | |
| Ring | GPU ZA25 13309 | (Added) Needed to know which bird. |
| Bird | Blue Boy | Its name, if it has one. |
| Colour, sex, strain | Blue Bar, cock, Janssen | Q9: these three. |
| Distance | 312 456 m | (Added) Needed to read the velocity. In the club's unit, rounded once, in decimal, a half away from zero, by the one function a page and its file both use (`Units.DistanceForFile`): 256 004.50 m is 256.005 km on both. |
| Clock time | 10:42:17.358 | As set in 11.4. |
| Var | +2.4 s | The clock's correction. |
| Velocity | 1 402.317 m/min | Three decimals (11.3). |
| Status | Clocked | Or Lost, Disqualified (12). |

- Filters by club, and by member. The member's own birds are highlighted.
- **Provisional** until an official publishes; then **Official**.
- **Download:** CSV and PDF.

### 11.6 Corrections
- After publishing, a change (a wrong time, a disqualification, or an arrival file imported at a late clock-opening; owner's decision, 18 Nov 2026) needs a reason the official types, makes **a new version** of the results, still **Provisional** until an official makes them official, and the old version stays visible to officials.
- Members whose place changed are told (14).

---

## 12. Race close and lost birds

**Club setting:** when the race closes (default **18:00 on the day after liberation**), and how long after that a bird counts as lost (default **0 hours**: at close).

- **At race close:** clocking ends.
  - **An arrival counts if the clock's time is before the close,** even when it reaches the server later, for example from an app that was offline, or at the clock-opening.
  - A time after the close is kept, but doesn't count for a place.
- **When the lost time comes:** every approved, basketed bird that wasn't clocked becomes **Lost**:
  - it shows in the results under the clocked birds, as **Lost**;
  - it shows in the app at its next sync (15);
  - **its owner gets one message per race, not one per bird:** "When the race closed, *3* of your birds hadn't been clocked, so we've put them down as lost: *rings and names*. Please check your loft: a bird may be home without having been clocked."
- **A bird that comes home later:**
  - the owner marks it **Home late** in the app (an official can, on the portal);
  - it stays without a place in this race, but is no longer lost;
  - officials see who changed it and when.
- **A Lost bird that turns out to have been clocked in time** (its arrival reached the server late) becomes **Clocked**. The results are worked out again as a new version (11.6), and the owner is told.

---

## 13. Past results and a member's race history

### 13.1 Past results
- **Clubs:** the clubs on the server. A club in the server's Bin is left out, its published results with it, until it is restored.
- **A club:** its seasons, then its races, newest first.
- **A race:** its result (11.5).
- **Search:** a ring, a name, or a race.
- **Who sees it:** each race as its "results can be seen by" setting says: every signed-in member of this server sees every club's results, and the public board only those set to public (21.4).
- **In pages:** 50 races to a page, and **Show older races** for the next. The server pages over the races in SQL and reads only that page's results. A search under 2 characters counts as none.
- **Under Public:** the same list, with the same rows, is the **Results** tab of **Public** (the server design's **Public**), for everyone on the server who may read it.
- **Exporting a result:** under Public, an opened result has **Export** (CSV or JSON): one row for each bird, every line of its current published version and not only the page on screen. The app has **Download PDF** there too.
- **A result of more than 1,000 birds** comes 1,000 lines at a time (**Show more birds**), on a club's race page, Past results, Public and a linked server's results alike; a file or PDF of it holds every line, or isn't made.

### 13.2 A member's race history
- **My races:** every race they entered, in any club, and on the servers this one links with: the race, club, birds sent, best place, and each bird's place and velocity. A race on a linked server shows as any other to the member; their club's officials and the server's admins see it tagged **From another server** (owner's decision, 18 Nov 2026).
- **A bird's races:** its own race record on this server, found by its ring, so it stays with the bird when it changes owner.
- **Seen by:** only that member and their club's officials. The member's rows in a public result are public anyway.
- **Download:** CSV and PDF.

---

## 14. Notifications

Shown on the server (a bell with a count), in the app at its next sync, and by email. Grouped wherever several are about the same thing.

| When | To | Says |
|---|---|---|
| A race is published | Everyone who may enter | The race, the closing time, the fee. |
| An entry is submitted | The member | What they entered, the amount, how to pay, the reference. |
| Proof of payment is uploaded | The organising club's officials | Who, which race. |
| 3 days before the race, unpaid | The member | The amount, the reference, the EFT details, the deadline, the club's contacts. |
| An entry is approved or not | The member | Which, and why if not. |
| A late entry is opened | The member | The race, and when it stops (until basketing starts). |
| Postponed or cancelled | Everyone entered | The new date, or what happens to their money. |
| Liberated | Everyone entered | The time and the weather. |
| Lost birds | Each owner, once per race | All their lost birds in one message (12). |
| Results published, or changed | Everyone entered | The race, and their best place. |
| The club's bank details changed | Every official of the club, at once | Who changed them, and that they take effect in 48 hours unless an official stops them. |

Every member can turn off email for each kind of message, except payment and bank-detail messages.

**Members of linked servers** get these through their home server (7.5): it pulls their entries' state over the link, shows it in their app, and emails them. The organising officials see who can't be reached.

---

## 15. Keeping the app in step

The app is where members do the server's racing (owner's decision, 17 Nov 2026), on the club's pages, which are shown live from the server as they are today.

- **The app's own racing stays separate** (owner's decision, 17 Nov 2026). The loft's race records in the app (Races: all races, your birds' results, season reports) are standalone: nothing from the server's races is copied into them, and nothing of theirs is sent.
- **On the club's pages, the app shows:** upcoming races, the member's registrations and their states, payment details and the reference, results, and Lost and Home late.
- **The app sends:** registrations and their changes, a proof of payment picture, a late entry, and a **Home late**.
- **Arrival times** reach the server as they do today: offline race day, or typed by an official (11.1). The member's own clock isn't read for the server.
- **Status codes:** a bird home after the close stays **Lost** on the server, with when it came home (`CameHomeAtUtc`), so no new code is needed.

---

## 16. The data: tables and fields

**How this list is used:** it says what the system needs to know. Section 21 says where each part goes in the server's existing tables, which is what is built: several of the tables below already exist under other names (races, entries, results, clock variations, racer profiles), and are extended rather than made twice.

Every table has an `id` (a GUID), `createdAt` and `updatedAt`. Money is kept as a whole number of the currency's smallest unit, plus the currency. Times are kept in UTC, and shown in the club's time zone.

**Club race settings** (in the club's `SettingsJson`, copied into each race's `RulesJson`: the server design's rule 6, section 21.2)
- `clubId`
- `defaultFeeBasis` (`PerBird` / `PerTeam` / `PerPerson`), `defaultFeeMinor` (2000), `defaultOtherClubFeeMinor`
- `entriesCloseRule` (`AtBasketing` / `BeforeBasketing24h` / `BeforeBasketing48h` / `Fixed`)
- `unpaidReminderDays` (3)
- `raceCloseRule` (`DayAfterAt`, 18:00), `lostAfterHours` (0)
- `timePrecision` (`Milliseconds`)
- `resultsVisibility` (`SignedIn`), `publicNameStyle` (`InitialAndSurname`)
- `distanceMethod` (`Wgs84` / `FederationIssued`)

**Club payment details** (`ClubPaymentDetails`)
- `clubId`, `accountHolder`, `bank`, `accountNumber`, `branchCode`, `accountType`, `instructions`
- `changedBy`, `changedAt`; each change is also kept in the audit log

**Club race contacts** (`ClubRaceContact`)
- `clubId`, `officialId`, `showPhone`, `showEmail`

**Race** (`Race`)
- `clubId`, `code`, `name`, `season`, `raceDay`, `earliestLiberation`, `stationId`, `ageGroup`, `distanceCategory`, `description`
- `entryScope` (`ClubOnly` / `AllClubs` / `ChosenClubs`)
- `entriesOpenAt`, `basketingStartsAt`, `basketingPlace`, `entriesCloseAt`
- `birdLimitOn`, `birdLimit`, `memberBirdLimitOn`, `memberBirdLimit`, `teamMinBirds`, `teamMaxBirds`
- `feeBasis`, `feeMinor`, `otherClubFeeMinor`, `currency`, `paymentDueAt`, `unpaidReminderAt`
- `raceClosesAt`, `lostAt`, `timePrecision`, `resultsVisibility`
- `state` (section 5), `liberatedAt`, `liberator`, `weather`, `nightStarts`, `nightEnds`, `timeZone`
- `resultsVersion`

**Clubs that may enter** (`RaceClub`): `raceId`, `clubId`

**Entry** (`Entry`, one per person per race)
- `raceId`
- the entrant: a member's `memberId`, or `fancierId` for a fancier without an account
- `clubId` (the entrant's club)
- `state` (`Submitted` / `Approved` / `NotApproved` / `Withdrawn`), `notApprovedReason`
- `paymentState` (`Unpaid` / `ProofSent` / `PartPaid` / `Paid` / `Waived` / `Credit` / `RefundDue` / `Refunded`)
- `amountDueMinor`, `amountPaidMinor`, `paymentReference`
- `enteredBy` (the member, an official, or a late entry), `lateEntryId`, `approvedBy`, `approvedAt`

**Team** (`EntryTeam`): `entryId`, `name`

**A bird in an entry** (`EntryBird`)
- `entryId`, `teamId` (empty for a single bird), `birdId`
- `basketNumber`, `basketed`, `removedReason`

**Payment** (`Payment`, one line per amount received)
- `entryId`, `amountMinor`, `currency`, `receivedOn`, `method` (`Eft` / `Cash` / `Other`), `bankReference`, `recordedBy`
- A refund or a correction is a line of its own (a negative amount, with its kind and reason), never an edit; what was paid is always the sum of the lines.

**Proof of payment** (`PaymentProof`)
- `entryId`, the picture (a JPEG the server made), `uploadedAt`, `deleteAfter`

**Late entry** (`LateEntry`)
- `raceId`, `memberId`
- `expiresAt`, `usedAt`, `withdrawnAt`, `madeBy`

**Fancier without an account** (`Fancier`)
- `clubId`, `name`, `surname`, `memberNumber`, `phone`, `email`, `latitude`, `longitude`
- `profileNumber` (as members have, for the payment reference)
- `claimedByMemberId`, `claimedAt`

**Federation distance** (`LoftStationDistance`, Added)
- `loftId` or `fancierId`, `stationId`, `meters`, `source`

**Arrival** (`Arrival`)
- `raceId`, `entryBirdId`, `clockTime` (as the clock recorded it), `clockPrecision`
- `clockSerial`, `recordNumber` (from the arrival file)
- `receivedAt` (the server's time), `source` (`ClockFile` / `Manual` / offline race day), `enteredBy`

**Clock variation** (`ClockVariation`)
- `raceId`, the member or fancier, `clockId`, `setAt`, `secondsAheadWhenSet`, `struckAt`, `secondsAheadWhenStruck`

**Result** (`Result`, one per bird per results version)
- `raceId`, `version`, `entryBirdId`, `position`
- `status`: the app's result codes (15): Clocked, Lost, Home with no time and `cameHome` (a bird home after close), Withdrawn, Disqualified
- `distanceMeters`, `correctedTime`, `varSeconds`, `velocityMpm`, `reason`

**Member (existing), add** `profileNumber`: the short Profile ID (7.1), unique on the server.

**Notification** (`Notification`)
- `toMemberId`, `kind`, `raceId`, `body`, `sentAt`, `readAt`, `emailedAt`

**Audit log:** each change of state, money, approval, late entry, time or bank detail, with who, when, before and after.

---

## 17. Security, privacy and the audit log

- **Roles are checked on the server** for every page and action (2).
- **Money and approvals:**
  - never edited in place: each payment is its own line;
  - every approval, rejection, waiver and refund is logged with who made it.
- **Bank details:** the treasurer only, after a fresh password and two-step code, with every official told at once and 48 hours to stop it (3.2).
- **Late entries:** for one member and one race, used once, until basketing starts, and only from that member's own signed-in app: there is no link to forward or steal.
- **Proof of payment holds bank details:**
  - only the organising club's officials see it;
  - it's deleted automatically 90 days after the race is official (Q10).
- **Privacy (POPIA):**
  - Members agree, when they join a club, that race entries and results with their name are shown as the race's settings say.
  - On the club's public web page, which needs no sign-in, results show names as the club sets: initial and surname by default, for a name that is still the member's own first name and surname; a name written for results (a partnership, a loft's name) shows as written. Signed-in pages and files show the display name.
  - Contact details show only where each official chose to show them.
- **Files:** a proof of payment is a picture only, up to 5 MB, made into a new JPEG before it is kept, so nothing of the uploaded file (location data, anything hidden) remains.

---

## 18. Tests

- **Limits:** the race has 1 place left and two members submit at the same moment. Exactly one gets it.
- **Fees:**
  - per team with 2 teams and 3 singles, at R20: R100;
  - per bird with 12 birds: R240;
  - per person: R20.
- **Unpaid:**
  - an unpaid entry gets one reminder 3 days before;
  - at closing it becomes Not approved – unpaid;
  - an official can still approve it after payment, up to basketing.
- **Late entry:**
  - works once;
  - fails after basketing starts, or once withdrawn;
  - can't enter another member's birds.
- **Eligibility:** a bird already in another race that day isn't offered, and neither is a bird of the wrong age.
- **Fancier without an account:**
  - typing an existing ring with different spacing finds the same bird;
  - after a claim, the app's first sync adds no bird twice.
- **Velocity:**
  - the place follows velocity, not time;
  - Var is spread evenly between set and struck;
  - night hours are taken out;
  - two birds 0.0004 m/min apart are placed correctly even though the display shows the same number.
- **Display:** milliseconds by default; whole seconds when set. A time from a seconds-only clock never shows `.000`.
- **Lost:** at close, 3 unclocked birds of one owner give one message listing all three, and the app shows them as Lost at its next sync.
- **Bank details:** changing them without the password and a two-step code is refused. With them, every official gets an email at once, members still see the old details for 48 hours, and an official who stops the change keeps the old ones.
- **Roles:** a member who types an official's page address is refused, and the attempt is logged.
- **Self (Q12):** an official's payment or approval for their own entry is marked Self in the list, the log and the CSV, and counted in the self-recorded total; a mistaken line is put right only by a reversing line with a reason.
- **Linked servers (Q13):** a linked server's member who hasn't paid is **Not approved – unpaid** at close, like anyone; their reference never matches a local member's.
- **The arrival file (Q14):**
  - the same file imported twice counts each arrival once;
  - a row from a clock not registered to the bird's owner for the race, or before liberation, or for a bird not approved and basketed, is refused, listed with why, and logged;
  - an arrival whose clock time is before close counts even when the file is imported after close.

---

## 19. Questions for you

**Answered 17 November 2026:** the owner chose the defaults in the right-hand column for all eleven. Q8 and Q11 are what the server already does (Vincenty's method on WGS-84, and Var spread evenly between setting and striking).

| # | Question | Decided |
|---|---|---|
| Q1 | "Per team … amount default 20": is 20 the fee (R20), or the number of birds in a team? | Fee 20.00; no team size. |
| Q2 | Who may change the club's bank details: a treasurer role, or any official? | A treasurer role. |
| Q3 | Payment reference: does `<member number>-<race code>` fit your clubs, and your bank's reference field? | The Profile ID and the race code instead (`P10234-R07`), 20 characters at most (owner, 17 Nov 2026). |
| Q4 | With a per-team fee, does a single bird pay as one team? | Yes. |
| Q5 | A waiting list when a race is full? | No. |
| Q6 | A fancier without an account: loft position, or the federation's distances? | Either. |
| Q7 | A bird entered but not basketed: refund its fee? | No refund. |
| Q8 | Distance: the WGS84 method, or your federation's issued distances? | WGS84, with issued distances where entered. |
| Q9 | "Some of the bird's details": which ones in results? | Colour, sex, strain. |
| Q10 | How long to keep proofs of payment? | 90 days after the race is official. |
| Q11 | "Var": the clock variation, as in 11.3? | Yes. |

**Answered 17 November 2026 (the owner's words, shortened):**

| # | Question | Decided |
|---|---|---|
| Q12 | May an official mark paid, waive or approve **their own** entry? | **Yes:** it's their club. Payment lines keep who, when, amount, method and bank reference, and are never edited or deleted (a reversing line with a reason puts a mistake right); a self-recorded payment or approval is marked **Self** in the entries list, the payment log and the treasurer's CSV; the payment page totals due, recorded, outstanding and the self-recorded part, with a filter for unpaid (7.1, 7.3, 7.6). |
| Q13 | Do entrants from **linked servers** pay? | **Yes, like everyone:** the same fee, EFT details, reference and approval. The organising server gives them a Profile ID of its own, never given twice; messages reach them through the link or their home server's email, and officials see who can't be reached; their home club's officials see their entries and payment state, read-only; refunds and credits are with the organising club; only name, club, Profile ID, entries, payment and approval state are shared (7.5). |
| Q14 | Clock times: which file, and live reading? | **The file and typing, for now:** the PigeonRacers arrival file at the clock-opening, typed times (Manual), and offline race day. Live reading through the app waits until a clock can be read (11.1). |
| Q15 | Chip numbers for basketing? | **No:** basketing is a tick per bird, and no chip numbers go to the server (10.1). |

---

## 20. Sources

- **Entry closing (the basis for the default):**
  - The National Flying Club (UK) closes online entries at Sunday midnight before marking (basketing): [NFC Handbook 2025](https://nationalflyingclub.co.uk/wp-content/uploads/NFC_Handbook_2025.pdf). A 2023 notice gave 5 pm the Sunday before: [NFC press release 23.10.2023](https://nationalflyingclub.co.uk/images/Press_release_23.10.2023.pdf). It changes over time.
  - The Yearling National closed entries on marking night: [Banbridge Leader](https://www.banbridgeleader.co.uk/sport/pigeon-notes-by-homer-2420343).
  - A one-loft race asked for proof of payment 72 hours before basketing: [Victoria Falls WCPR](https://www.victoriafallswcpr.com/terms.php).
- **Race close (the basis for the default):** examples close at sunset on day two ([British Masters](https://herbots.be/en/article/british-masters-international-one-loft-race)), and at 12 noon on the second day or 18:30 the day after the first arrival (one-loft race rules: [Victoria Falls WCPR terms](https://www.victoriafallswcpr.com/terms.php), [news](https://www.victoriafallswcpr.com/news.php?id=376)). Two-day races stay open into the second day: [Farmers Weekly](https://www.farmersweekly.co.za/animals/pigeons/two-day-races-when-night-falls/).
- **Fees per bird and per team:** a South African one-day loft charges per pigeon ([Farmers Weekly](https://www.farmersweekly.co.za/animals/pigeons/one-day-loft-racing/)); AfrikaPro charges per team of 15 ([Farmers Weekly](https://www.farmersweekly.co.za/animals/pigeons/the-2025-afrikapro-ends-with-a-thrilling-finale/)).
- **Distance:**
  - Vincenty's method on the ellipsoid is accurate to millimetres: [Vincenty's formulae](https://en.wikipedia.org/wiki/Vincenty%27s_formulae).
  - Some guides use the simpler spherical haversine: [PedigrePro guide](https://pedigrepro.duckdns.org/en/guides/how-to-calculate-pigeon-flight-distance).
- **EFT references:** no bank's official reference-field limit was found. 20 characters is a safe guess (Absa limits a beneficiary's name to 20: [Absa help](https://onlinebanking.help.absa.co.za/en/help/beneficiaries/add-payment-beneficiaries/what-do-i-need-to-enter-to-add-a-new-payment-beneficiary/)). Test it in your own bank before relying on it.

---

## 21. How it fits the server that's already built

The club server already runs races (server design, tables 8 to 17, 42 and the **Server links** tables). This system **extends** them; nothing is built twice. Schema changes are additive (expand); nothing is live yet, so the server and the app change together (owner, 17 Nov 2026).

### 21.1 What already exists, and stays

| This document | Already on the server | What changes |
|---|---|---|
| Race (16) | `Races`: organiser, station, name, day, season, age group, status, liberation, `ClockingClosesAtUtc` (not used yet), night hours and the club's rules copied into `RulesJson`, currency | New columns for the times the server acts on (21.2); age groups gain Yearlings and Open. |
| A bird in an entry, an arrival, a result | `RaceEntries`: one row per bird per race, with distance, arrival, clock correction, velocity, review | New columns (21.2). |
| Result | `ResultSheets` (one per race, organisation and kind) and `ResultLines`, which is temporal: every change to a line is kept | A version on each sheet, and a list of versions with when and why (11.6, 21.6). |
| Clock variation | `ClockVariations` (table 42), already used for velocity | Nothing. |
| Distance on WGS-84 (Q8) | `RaceMaths.DistanceMeters`: Vincenty's method, the same as the app | A federation-issued distance wins where entered (`LoftStationDistances`). |
| Velocity, night hours, Var (Q11), ranking to a thousandth of a metre per minute | `RaceMaths`, `NightHours`, `RANK() OVER (ORDER BY VelocityMpm DESC)` | Ranking counts approved birds only (21.5). |
| Fancier without an account (9) | Unclaimed racer profiles, claimed by invitation and code | Phone-only fanciers, typed ring lists. |
| Verified birds and lofts | `RegisteredPigeons` (a ring unique within a club), `MemberLofts` (verified by the club) | Nothing. |
| Offline race day | `OfflineCheckouts`, its download and sync | Only approved, basketed birds are downloaded or accepted at sync (21.5). |
| Arrival times | `RaceEntries` keeps the official time, its source and the raw device time; officials type times (Manual) | The PigeonRacers arrival file (11.1): `ArrivalSource` `ClockFile`, with the clock's serial and record number and the server's time of import. |
| Outside entries from linked servers | `LinkedEntryRequests`, approved by the hosting club; pending ones expire when entries close. The home server keeps each entry's state and result (`LinkedRaceEntries`), pulled over the link | They register and pay like everyone (Q13, 7.5): each linked entrant gets a registration on the organising server, and the link also carries the payment and approval state, which the home server keeps beside the entry. Requests expire however entries close (21.3). |
| Standings, ace pigeon | `Standings`, `StandingRaces`, `StandingLines` | Count a cancelled race's sheets no more, and follow each race's results visibility (21.4). |
| The public board | The club's board shows its races and results | Shows a race's results only when the race says public, with names as the club sets (21.4). |
| Audit log | `AuditLog` (insert-only) | New actions (17). |
| Notifications | Emails through the outbox, the portal's bell, the app's bell through the connection check | Race notices (14), and each member's **Race notices** email choice. |

### 21.2 What is new

**The club's defaults (3.1)** go in the club's `SettingsJson`, and are copied into each race's `RulesJson` when it is made, as the server design's rule 6 says ("organisation-specific rules go in `SettingsJson`"). So a change to the club's defaults never changes a race already made, and no settings table is added.

**A race's own values:**
- **Rules,** in the race's `RulesJson`: fee basis and fees, the other clubs' fee, the limits, team sizes, who may enter, time precision, who may see results, the name style on public results, the distance method. The fee and its basis are **frozen** once the first registration is made.
- **Times the server acts on,** as columns, so the server's job finds them: `Code`, `EntriesOpenAtUtc`, `BasketingStartsAtUtc`, `BasketingPlace`, `EntriesCloseAtUtc`, `PaymentDueAtUtc`, `UnpaidReminderAtUtc`, `LostAtUtc`, and `ClockingClosesAtUtc` (already there) as the race close. Liberation's details as columns: `LiberatorName`, `Weather`.

**Tables:**
- `ClubPaymentDetails`: one per club, the EFT details in 3.2, with a waiting change (`PendingJson`, `TakesEffectAtUtc`, `StoppedByUserId`). Every change, stop and take-effect is also in the audit log, before and after.
- `RaceRegistrations`: one per person per race (the document's "Entry"): its state, payment state, amount due, reference, who entered it, approval, and a copy of the entrant's name, club and member number as they were, so the organiser's officials can read them without seeing other clubs' member records (21.4).
- `RaceTeams`: a registration's named teams.
- `RacePayments`: one line per amount received, refunded or reversed, never edited or deleted: who recorded it, when, the amount, the method, the bank reference, the reason for a reversal (and which line it reverses), and **Self** when the official recorded it for their own entry (Q12). What was paid is always the sum of the lines.
- `MemberCredits`: money a club holds for a person (a cancelled race's fee they chose to keep as credit, or an overpayment), used on a later race; each use is a line.
- `RacePaymentProofs`: the proof of payment picture, deleted 90 days after the race is final (Q10).
- `RaceLateEntries`: an official's permission for one member to enter one race late (8.1).
- `RaceClubs`: the chosen clubs that may enter a race.
- `RaceResultVersions`: each version of a race's results after publishing: number, when, who and why (11.6).
- `LoftStationDistances`: a federation-issued distance for one loft and one station.
- `LinkedEntrants`: a linked server's member on the organising server: the link, their id on their home server, their name and club as sent, and their Profile ID here (Q13).

**Columns elsewhere:**
- `RaceEntries`: `RegistrationId` (every entry has one, linked servers' included; empty only for test data made before this system), `TeamId`, `BasketNumber`, `BasketCheckedAtUtc`, `RemovedReason`, `CameHomeAtUtc`, `ArrivalPrecision`, `ClockSerial`, `ClockRecordNumber`, `ArrivalReceivedAtUtc`.
- `ResultSheets`: `Version`.
- `Memberships`: `IsTreasurer` (an official a server admin names, Q2), `IsRaceContact` (an official who agrees to be contacted about races, 3.3).
- `Users`: `ProfileNumber`, the short Profile ID (7.1), for members and racer profiles alike. Linked entrants take theirs from the same database sequence, so **no number is ever given twice** on the server.
- `RaceRegistrations`: the approval's `ApprovedBySelf` (Q12); for a linked entrant, `LinkedEntrantId` in place of a membership.
- `LinkedRaceEntries` (on the home server): the registration's payment state, amount due, reference and approval state, as pulled over the link.

**Erasure, a member's own export, and deleting an organisation** cover every new table. Money records stay as the law requires; a person erased leaves their registrations' copied name replaced, as the server already does elsewhere.

### 21.3 A race's states, by code

| Section 5 says | Code | |
|---|---|---|
| Draft | `Planned` | Existing; **hidden from members and the public board** from now on (today they see it). |
| Open | `EntriesOpen` | Existing. |
| Entries closed | `EntriesClosed` | New. |
| Basketing | `Basketing` | New. |
| Basketed | `Basketed` | Existing. |
| Liberated | `Liberated` | Existing. The race becomes `Clocking` by itself at its first arrival, as today. |
| Closed | `Provisional` | Existing. Reaching it now also closes clocking and, at `LostAtUtc`, marks Lost (12); today it does neither. |
| Official | `Final` | Existing: the results lock. |
| Postponed | `Postponed` | New. The race day itself moves (5). |
| Cancelled | `Cancelled` | Existing. Its sheets stop counting in standings. Restoring it from the Bin is refused once any money has been recorded or refunded. |

**Every place that reads a race's status** learns the new ones in phase 63: the race service's transitions, entering and withdrawing, basketing, offline race day, linked servers (both sides), the Bin's check before a club is moved there (a club holding members' money in an open race isn't), the portal's race pages, System info's races-under-way warning, the board, and the app's race page.

**Moved on by the server** (`RaceScheduleJob`, beside the server's other timed jobs, each run safe to repeat and audited): entries close at `EntriesCloseAtUtc` (unpaid entries become **Not approved – unpaid**; linked servers' pending requests expire), the unpaid reminder goes once, clocking closes at `ClockingClosesAtUtc`, and birds become Lost at `LostAtUtc`. "18:00 the day after liberation" is worked out in the organising club's time zone, so summer time doesn't shift it.

**A liberation time sent from offline race day** still moves a race to Liberated; its liberator and weather can be added afterwards, and the notice (14) goes whichever way it was liberated.

### 21.4 Who sees a race across clubs

Today a race is seen only by its organiser's members and its federation's (the database's race filter). Racing across clubs (4.2: any club on this server, or chosen clubs; 7.5; 13) needs more, without opening members' records:
- **The race filter widens:** the organiser, its federation, the chosen clubs (`RaceClubs`), or every club on the server, as the race says.
- **Registrations are read per row:** the entrant, the organiser's officials, and the entrant's own club's officials (read-only). The database's row-level security says so, not only the pages.
- **Names come from the registration's copy** (21.2), never from another club's member records, which stay hidden as today.
- **Payments and proofs:** the organiser's officials and the entrant only.
- **Clock variations:** the organiser records any member's, and one of its member clubs (a federation's or union's) a member it entered; a club racing in another's race records none and is told to ask the organiser's officials. The database shows them to those alone.
- **Results** follow the race's **results can be seen by**: "Signed-in members of this server" (every signed-in member; owner's decision, 18 Nov 2026), or "Anyone (public)". The public board, standings and the linked servers' board show only the races set to public, and a linked server reads a result only through the club that organised the race. **Public**'s Results tab is Past results for the whole server, so it shows every published result, whichever is chosen (13.1).
- **Under Public** (the server design's **Public**), a race that isn't a draft or cancelled is also listed, read-only, to everyone on the server who may read Public, when its organiser's board is public or the race is open to every club on this server, until its result is published. A race for chosen clubs shows only when its organiser's board is public. The list holds no entrants, counts or fees.

### 21.5 Approval before racing

- **A bird races only when its registration is Approved,** a linked server's entrant's included (Q13). An entry with no registration (test data from before this system) counts as approved.
- **Every gate checks it:** basketing, the offline download **and** the sync, ranking, and Lost at the close.
- **A rejected or not-approved registration withdraws its birds,** so a bird is free for another race that day. Approving one late checks the same-day clash and the limits again.
- **One lock for every way in:** registering, a late entry, an official entering for a member, a linked server's approval, a late approval and a restore all first lock the race's row (`UPDLOCK, HOLDLOCK`, without changing it, so officials get no false "someone changed this"), then count and save in one transaction. The limits count per person, not per membership.
- **A late entry is used up** by a single `UPDATE … WHERE UsedAtUtc IS NULL`, so it can't be used twice.

### 21.6 Results versions

A race keeps one sheet per organisation and kind, as today. A correction after publishing raises the sheet's `Version` and adds a `RaceResultVersions` line (when, who, why). Because `ResultLines` keeps every change, an earlier version is read as it stood at that version's time (`FOR SYSTEM_TIME AS OF`). Standings always count the current version.

### 21.7 Who does what, where

| Who | In the app | On the portal |
|---|---|---|
| Members | Everything in sections 6, 8.1, 12 (Home late), 13 and 14, on the club's pages | Reading their races, entries and results (19 Nov 2026); no entering or paying |
| Officials | Their club's race pages as today, plus allowing a late entry and entering birds for a member | Club → Settings → **Races** (3.1) and **Payment details** (3.2, treasurer only); creating and editing races (4); **Entries**, with payments and approval (7); the basket list (10.1) |
| Server admins | As officials, in any club | As officials, in any club; they name the treasurer |

The portal's entries table (7.1) suits a big screen and a keyboard, which is how treasurers work; the app keeps what officials already do there.

**Public** (the server design's **Public**) is in the app's Club group and in the portal's side menu, for members, officials and server admins alike. Its **Races** tab lists the races to come that clubs share (21.4), and its **Results** tab every published result (13.1). It only reads: there is no second way to enter a race.

---

## 22. Gaps and issues found, and how they're settled

Found by a review of the design against the server's code (17 Nov 2026, in place of the advisor, which wasn't available).

1. **Tables twice.** Section 16 named tables the server already has. Settled: extended in place (21).
2. **Racing across clubs couldn't be seen** under today's race filter and row-level security. Settled: 21.4, built first (phase 63).
3. **Statuses the code reads in many places.** Settled: codes kept, three added, every reader updated together (21.3).
4. **Approval needs gates everywhere a bird can race.** Settled: 21.5, with the gates built with registering (phase 64).
5. **Postponing as a separate day** would break every same-day check. Settled: the race day itself moves (5).
6. **Money that can drift or vanish:** a stored "amount paid", no refund line, no credit for "the next race", a fee changed after entries. Settled: payments are lines summed, refunds are lines, credits are a ledger, the fee freezes at the first registration (21.2).
7. **Payment references that clash** between clubs. Settled: the Profile ID always (owner, 3.2).
8. **The bank account swap.** Settled: password and code typed again, 48 hours' wait, any official can stop it (owner, 3.2).
9. **Proof files that can't be cleaned.** Settled: pictures only, re-made (owner, 6.2).
10. **Results versions** as new sheets would break a unique rule and count twice in standings. Settled: 21.6.
11. **The public board** showed every race's results with full names. Settled: it follows each race's setting (21.4).
12. **Draft races were visible** to members and the public. Settled: hidden (21.3).
13. **Concurrency** on the last places and late entries. Settled: 21.5.
14. **Linked servers' requests** expired only when an official closed entries by hand. Settled: however entries close (21.3).
15. **The app's own racing.** Settled: separate, never filled from the server (owner, 15).
16. **Own entries, linked servers' fees, clock files, chip checks:** decided by the owner (Q12 to Q15, section 19).
17. **Times and time zones.** Kept in UTC, worked out and shown in the organising club's time zone (21.3).

---

## 23. Build plan

Each phase is built, tested and committed. The owner asked (17 Nov 2026) for phases 63 to 70 to follow one another, with questions asked as they come up, and a stop before 71. The server stays at 1.0.2 until the last phase, which releases **1.0.3** (owner's request). The app stays **1.0.0**, and nothing is uploaded until then (owner, 17 Nov 2026).

| Phase | What | Where |
|---|---|---|
| 63 | **Foundations:** the columns and tables the foundations use (each later phase adds its own tables, so each is made with the code that uses it); the three new states, taught to every place that reads a status; Draft hidden; racing across clubs (21.4) with its row-level security; race codes and Profile IDs; the club's defaults (3.1) and creating and editing a race with them; race notices' plumbing (the email kinds, the bell, the member's **Race notices** choice) | Server, portal, tests |
| 64 | **Registering, and the approval gates:** upcoming races, registering with singles and teams, the amount due, the limits under one lock, which birds may race, How to pay with the reference, changing or withdrawing until entries close; the gates of 21.5 | API, app, server |
| 65 | **Payments and approval:** the entries table, payment lines (never edited; reversing lines with a reason; Self), the payment log, approve, reject, waive, approve several, totals (due, recorded, outstanding, self-recorded) and filters, the treasurer's CSV; entries closing by the server's job, Not approved – unpaid, the unpaid reminder | Portal, app (the member's view), server job |
| 66 | **The club's money settings:** the payment details with the treasurer, the password and code, the 48 hours and stopping it; race contacts; proof of payment pictures | Portal, app |
| 67 | **Other clubs, linked servers and late entries:** other clubs' officials' read-only view; linked servers' entrants registering and paying (their Profile IDs, the link carrying payment and approval state, their home officials' read-only view, who can't be reached); allowing a late entry; officials entering for members | Portal, app, API, `/links/v1` |
| 68 | **Racer profiles, basketing and liberation:** phone-only fanciers, typed ring lists, federation distances; the basket list with numbers and ticks (no chips, Q15), printing, Withdrawn at the end; liberation with liberator and weather, and its notice | Portal, app |
| 69 | **Clocking and results:** the PigeonRacers arrival file at the clock-opening (Q14), typed times; time precision, the results list's columns, who may see results (board, standings, linked board), versions, CSV and PDF | Portal, app |
| 70 | **Race close and lost birds:** the race-close job, one message per owner (linked entrants through their home server), Home late; postponing; cancelling with refund or credit (a credit only in that club's races) | Server job, portal, app |
| 71a | **History:** past results and search, a member's and a bird's races (13) | Server, app |
| 71b | **Checked by hand:** a test as the server's real database login showing payment lines can't be changed or deleted; Docker and the production settings confirmed to use that login; the Docker images rebuilt; a checklist to run one whole race by hand (owner's request, 18 Nov 2026) | Server, Docker |
| 71c | **Release:** server **1.0.3** built and signed into the feed, and app 1.0.0 rebuilt and signed, only after the owner says 71b passed; the release notes name the public board's change | All |

---

## 24. Change log

Newest first.

### 2026-12-22 — Who records a clock in another club's race (decided for William while he was away, for him to confirm; batch S9b)
- **Clock variations** (21.4): only the organiser, or one of its member clubs for a member it entered, records or takes off a member's clock variation; any other club is refused in plain words, and the portal doesn't offer it the form (S-21).

### 2026-12-22 — Names on the public web page, one figure on both sides (21 Dec 2026, decided for William while he was away; batch S8)
- **Names** (1, 17): the club setting is "Name on the public web page's results", applied on the club's public web page only; signed-in pages and files keep the display name.
- **Figures** (11.3, 11.5): a club result's speed shows three decimals, and its distance is rounded once, in decimal, on its pages and in its files alike.

### 2026-12-20 — Public, Past results in pages, and the settings' words (owner's request)
- **Past results** (13.1) come 50 races to a page, paged by the server in SQL. The same list is the **Results** tab of **Public**, where an opened result can be exported (CSV or JSON; a PDF too in the app).
- **Public's Races tab** (2, 21.4, 21.7) lists a race to everyone on the server who may read Public when its organiser's board is public or the race is open to every club on this server. Entering stays on the club's own page.
- **Words** (1, 3.1, 4.2, 21.4): "Results can be seen by" offers "Signed-in members of this server" and "Anyone (public)", and its help says what each means; the portal's help still said "members of the clubs that may enter", which the decision of 18 November 2026 replaced. **Who can enter** says a race open to every club also shows under Public.
- **After the reviews (21 Dec 2026):** a club in the server's Bin shows no results under Past results or Public until it is restored (13.1); a result of more than 1,000 birds is read 1,000 lines at a time everywhere it is shown, and a file of it is whole or isn't made; a linked server reads a result only through the club that organised the race, not through another club that sees it.
- Decided by the product and architecture deciders at the owner's request; the details are in the server design's **Public**.

### 2026-12-08 — The research checked against the code, and a fancier's words (decided by the advisor at William's request)
- **Velocity** (11.3, 21.1): said what is kept: a thousandth of a metre per minute, as the columns always were, not "full precision".
- **Average velocity** (11.3): the total distance over the total flying time; standings scored by average velocity now work it out so (Research R-40).
- **Words** (Rene's feedback on the app): the portal's pages and messages say **liberation point** where they said station or release point, as the app now does. Table, column and address names are unchanged.

### 2026-11-19 — Members read their races on the portal (owner's decision)
- Members may sign in to the portal and read their clubs' races, their own entries and results there (1, 21.7); entering, paying and proof of payment stay in the app.

### 2026-11-19 — Kept by the club (owner's request)
- The app's **The club's racers** is now **Kept by the club**, a tab of **Members** just before The club, with a **?** explaining it; adding a racer is unchanged (9.1). Other servers' races is a tab of **Races**.

### 2026-11-18 — Past results for every member, and linked races in My races (owner's decisions, after phase 71a)
- **Results set to signed-in members** are seen by every signed-in member of this server, not only those of the clubs that may enter (13.1, 21.4), as the settings' own words say (3, 4.1).
- **My races** lists the member's races on linked servers too, as any other for the member, and tagged **From another server** for their club's officials and the server's admins (13.2).

### 2026-11-18 — Late entries for anyone allowed to enter, the linked reminder, and the arrival file's reason (owner's decisions)
- **Late entries and entering for someone** (8.1, 8.2): the organising club's officials may do either for anyone allowed to enter the race, found by their Profile ID; for a linked server's member, a late entry only, as a one-time code for their server.
- **The 3-day unpaid reminder** reaches linked servers' members too, sent by their home server's email (7.5).
- **An arrival file after publishing** needs the official's reason, makes a new version that stays provisional until an official makes it official, and members whose place changed are told (11.6).
- **The other gaps settled while building phases 64 to 70** (below) stand as written. The public board's change (results only of races set to anyone) goes in the 1.0.3 release notes.

### 2026-11-17 — Gaps settled while building phases 64 to 70 (confirmed by the owner, 18 Nov 2026, but for the three changed above)
- **The first bank details wait 48 hours too** (3.2), like any change: setting them is no safer than changing them.
- **The officials' notes on an entry** (7.2) are the organising club's officials' only, never the member's or another club's.
- **A member's own export** holds their race entries, payment lines and race notices (21.2).
- **The member is told** when their entry is submitted (with the club's bank details and race contacts), approved, not approved, or has a bird taken out (14).
- **Late entries** (8.1): once entries close, only the organising club's officials open a late entry or enter birds for a member (8.2), so another club can't reopen a race it doesn't run (for whom: see 18 Nov above).
- **A linked server's entrant** (7.5, Q13) hears from their home server when the host accepts the bird (how to pay, with the reference and the organising club's bank details) and when the entry is approved or not (the unpaid reminder: see 18 Nov above). The host shares the organising club's bank details over the link, never its race contacts.
- **The end of basketing** (10.1) is the liberation: officials can still tick birds while the race is Basketed, and a bird not basketed when the birds are liberated, by an official or from offline race day, is Withdrawn ("Not basketed."). Basket numbers are given as birds are ticked in, by member, then team (singles last), then ring; a bird taken out frees its number for the next one ticked.
- **A racer with no email address** (9.1): every race message for them also goes to their club's officials, with their phone number, to tell them.
- **An arrival file after the results are published** (11.1, 11.6) is still imported, with the official's reason (see 18 Nov above). A version's time is the database's, as the results' history is kept by it.
- **Results' columns** (11.5): the server holds no bird names or strains, so results show the colour and sex; birds not placed (lost, disqualified, not home, waiting for review) are listed after the placed ones.
- **A results PDF** (11.5) is the portal's results page printed (Print or save as PDF); the app shows the results and exports them as CSV or JSON. The arrival file is imported on the portal (and the API); the app reads no clock and no file for now.
- **Who may see results** (11.5, 21.4): a club with a public board shows a race's results there only when the race says anyone may see them; the club's defaults (3.1) decide it for new races.
- **The race close** (5, 12) is the server's: at the close it publishes the provisional results (version 1, members told); at the lost time every approved bird still basketed and not clocked is Lost, and each owner (a linked entrant through their home server's email) gets one message. A time after the close, typed or from a file, is kept and takes no place.
- **Home late** (12) counts as a bird that flew, for the coefficient's number of birds, and takes no place.
- **A cancelled race's money** (5, 21.2): each paid entry waits as Refund due; an official records the refund (how, and the bank reference) or keeps it as credit with the club; the member is told. A credit is used by an official on a later entry of the same club (the member sees it under How to pay); a linked entrant's credit is held against their Profile ID there.

### 2026-11-17 — Q12 to Q15 answered (owner's decisions)
- **Q12:** an official may pay and approve their own entry, marked **Self** everywhere money is shown; payment lines are never edited or deleted, a reversing line with a reason puts a mistake right; totals include the self-recorded part.
- **Q13:** linked servers' entrants pay like everyone, with a Profile ID of the organising server's own; the link carries payment and approval state; only name, club, Profile ID, entries, payment and approval state are shared.
- **Q14:** clock times by the PigeonRacers arrival file at the clock-opening, typed, or offline race day; live reading waits until a clock can be read.
- **Q15:** no chip numbers; basketing is a tick per bird.
- **Plan:** linked servers' payments join phase 67, the racer profiles move to 68 with basketing, the arrival file goes into 69.

### 2026-11-17 — Agreed, reviewed, and fitted to the server (owner's decisions)
- **Owner's decisions:** members do everything in the app; a late entry is opened in the app; fanciers without the software are the server's racer profiles, claimed by invitation and code; the defaults of Q1 to Q11 stand; the app's own racing stays separate; bank details wait 48 hours; proof of payment is a picture; references use the Profile ID; nothing is live, so no layers for older copies. Q12 to Q15 stay open.
- **Sections 21 to 23:** how it fits what the server already does, the gaps a review against the code found and how each is settled, and the build plan (phases 63 to 71).
