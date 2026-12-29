# PigeonRacers: to-do list for the app and the club server

**What this is:** your to-do list, rewritten so each item can be built and tested. Each item says where it lives (**App**, **Server**, or **Both**), the smallest first version that does the job, what it depends on, and any question only you can answer.

**Written 17 November 2026** from your list. Questions for you are marked **❓**. The website item is in its own file, `PigeonRacers_Website_Pigeon_Recovery.md`.

**Where it stands (8 December 2026).** Much of this list was built through the racing system (`PigeonRacers_Server_Racing_System.md`, phases 63 to 71) and members on the portal (phases 72 to 74); that design, not this list, now decides those parts. Checked against the progress files, not item by item:

| Section | Status |
|---|---|
| 2.1 Views per role | **Built:** members, officials and admins each see their own pages, checked on every request (phases 72 to 74, S-93). |
| 2.2 Upcoming races | **Built:** in the app's Club group and on the portal (racing design 6.1). |
| 2.3 Results | **Built:** a race's results, versions, Past results and My races (racing design 11.5, 11.6, 13). |
| 3 Printing and PDFs | **Partly:** the basket list prints with a witness line; result sheets download (racing design 11.5). The rest of the list is open. |
| 4 Bulletin board | **Built earlier** (formatting, pictures, downloads); **❓ Q4** still open. |
| 5 Setting up a race | **Built** (racing design 4 to 9; phases 63 to 67). |
| 6 Verified birds | **Built** for races: only a member's verified birds can be entered (racing design 6.3). |
| 7 Clocking and the Live tab | **Partly:** the arrival file and typed times (racing design 11.1). Live reading from a clock and the Live tab are open. |
| 8 Offline racing | **Built** as the offline race day (racing design 11.1). |
| 9, 10, 11 | **Open.** |
| 13 From the research | **Open:** added 8 December 2026. |

**Where things are:**
- **App:** the Windows app (PigeonRacers).
- **Server:** the club server and its portal (the web pages members and officials use).

---

## Contents

1. [Suggested order](#1-suggested-order)
2. [Shared first: views, results, upcoming races](#2-shared-first-views-results-upcoming-races)
3. [Printing and PDFs](#3-printing-and-pdfs)
4. [Bulletin board](#4-bulletin-board)
5. [Setting up a race: fees, clubs, entries, baskets](#5-setting-up-a-race-fees-clubs-entries-baskets)
6. [Verified birds](#6-verified-birds)
7. [Clocking, the server as backup, and the Live race tab](#7-clocking-the-server-as-backup-and-the-live-race-tab)
8. [Offline racing](#8-offline-racing)
9. [Backing up a member's records on the server](#9-backing-up-a-members-records-on-the-server)
10. [Server speed and maintenance: images, cache, System info](#10-server-speed-and-maintenance-images-cache-system-info)
11. [Languages (last)](#11-languages-last)
12. [Questions for you](#12-questions-for-you)
13. [From the research](#13-from-the-research)

---

## 1. Suggested order

Each phase is useful on its own. Later phases need the earlier ones.

| Phase | Items | Why this order |
|---|---|---|
| 1 | Views per role (2.1), upcoming races and results (2.2, 2.3), bulletin board (4), images and cache (10) | Small, visible wins. Every later page needs the views per role. |
| 2 | Race setup (5), verified birds (6), PDFs (3) | Entries and basketing need verified birds; the PDFs most wanted are entry lists, basket lists and results. |
| 3 | Clocking on the server and the Live race tab (7) | Needs races and entries from phase 2. |
| 4 | Offline racing (8) | The hardest item. Needs phases 2 and 3: an offline race is a race with entries and clocking, without a connection. |
| 5 | Server backup of a member's records (9) | Stands alone. Security-heavy, so give it its own release. |
| 6 | Languages (11) | Last, as you said. New code from phase 1 on keeps its words out of the code, so this stays cheap. |

---

## 2. Shared first: views, results, upcoming races

### 2.1 A view for each kind of user — Server (and the app's club pages)

**Your words:** "different view ports for each user: club members will only get the club member view, no settings or anything, just like it is on the app."

- [ ] **Three views:**
  - **Member:** races, results, entries, bulletin, their own birds. No settings, no other members' details.
  - **Official:** the member view, plus running races, entries, results and members of their club.
  - **Server admin:** everything, including System info (10.3).
- [ ] **Each page and each server action checks the user's role itself.** Hiding a menu is not security: someone who knows the address of a settings page must still be refused.
- [ ] Use the roles the server already has (member, official, admin); don't add new ones.
- [ ] **Test:** a member who types an official's page address directly gets "not allowed", and the attempt is logged.

### 2.2 Upcoming races — Both

**Your words:** "upcoming races in the tab bar", in the app and on the server's main menu.

- [ ] A tab, **Upcoming races**: the races of the user's clubs from today on, nearest first. Each row shows the date, race, station, entry deadline, and whether the user has entered.
- [ ] **App:** from the club servers it's signed in to, plus your own races. It still shows the last list it fetched when offline, marked "as of *date*".
- [ ] **Server:** for a member, their clubs' races; for an official, also the races other clubs have opened to their club (5.5).
- [ ] Tapping a race opens it, so the user can enter birds while entries are open.

### 2.3 Results — Both

**Your words:** "View Results page", "Results Place page", and "View Results main" on the server.

Suggested reading of these (**❓ Q1**):
- [ ] **Results:** a list of finished races, newest first, filtered by season, club and age group. Each row shows the date, race, station, birds, the winning bird and velocity, and your best place.
- [ ] **A race's result (the "place" page):** every bird's place in one race (position, ring, owner, loft, distance, arrival, velocity, points), with your own birds highlighted. Provisional results say **Provisional** until an official publishes them.
- [ ] Both on the server's main menu and in the app's Club tab. The app uses the same data the server publishes, so the two never disagree.
- [ ] **Export and print:** CSV, plus PDF (3).

---

## 3. Printing and PDFs — Both

**Your words:** "add print function to the server and app to download different kinds of PDF formats to add to physical paper. Also able to download certs."

**The smallest version that works:** one set of page templates (HTML with print styles), turned into a PDF the same way everywhere. The app already prints pedigree certificates this way through its own web view. Reuse it rather than adding a PDF library.
- **App:** the web view's own "print to PDF".
- **Server:** the same templates through a headless browser. Pick whatever fits the server's stack.
- Avoid `wkhtmltopdf`: it is no longer maintained.

- [ ] **Paper sizes:** A4 by default (South Africa), and Letter for users in the USA and Canada. A choice on the print screen, remembered per user.
- [ ] **Documents** (**❓ Q2**: confirm the list and the order):
  1. **Race result sheet:** a race's full result, with the club's name and the date published.
  2. **Entry list / basket list:** the birds entered, with basket numbers and a space for signatures at basketing.
  3. **Clock sheet:** each member's clocked birds and times, for the clock-opening.
  4. **Pedigree certificate:** already in the app. On the server, "download certs" means members can download certificates the app uploaded (**❓ Q3**: or did you mean prize certificates for winners?).
  5. **Bird card:** one bird's details and its race record.
  6. **Season report:** a member's or the club's season.
- [ ] Every PDF has a footer with the club, the page number ("page 2 of 5"), and when it was made. Results also say **Provisional** or **Official**.
- [ ] **Test:** each document prints on one A4 and one Letter page set without cut-off columns. A 500-bird result splits across pages with the column headings repeated.

---

## 4. Bulletin board — Both

**Your words:** "update the bulletin board". **❓ Q4:** what should change? Until you say, the usual asks are:

- [ ] **Pinned posts** stay at the top.
- [ ] **Unread** count on the tab, and read/unread per member.
- [ ] **Attachments:** a PDF or a picture (for example a race programme), with a size limit.
- [ ] **Who can post:** officials only, or members too, per club.
- [ ] The app shows the bulletin offline from its last fetch.
- [ ] Removed posts go to the server's recycle bin, as now.

---

## 5. Setting up a race: fees, clubs, entries, baskets — Server (entries also in the App)

**Your words:** "create new system of how races are set up: racing fee, club participation auto registered and even basket entries", and "race entries for other clubs able to join".

### 5.1 Creating a race (official)
- [ ] A step-by-step form:
  1. the race (name, date, station, age group, distance category);
  2. the timings (entry deadline, basketing time and place, earliest liberation);
  3. the fees (5.3);
  4. which clubs take part (5.5).
- [ ] A race moves through clear states, and each change is logged:
  1. **Draft**;
  2. **Open for entries**;
  3. **Entries closed** (automatically at the deadline);
  4. **Basketed**;
  5. **Liberated**;
  6. **Clocking**;
  7. **Provisional results**;
  8. **Official results**.

### 5.2 Entries (member)
- [ ] A member enters birds **only from their verified birds** (6.2), while entries are open.
- [ ] They can change or withdraw an entry until the deadline. After that, only an official can.
- [ ] **Auto-registered:** when a race opens, every member of a taking-part club is registered for it, with no birds yet. Each member then sees it under Upcoming races (2.2) with **Enter birds**. **❓ Q5:** is that what "club participation auto registered" means, or should whole clubs be entered automatically?

### 5.3 Fees
- [ ] A fee per bird, per member, or both, set per race, with the currency of the club.
- [ ] The race shows each member's total and whether it is **Paid**, **Owed** or **Waived**. An official marks it paid.
- [ ] **Not in the first version: taking payment online.** It needs a payment provider, its fees and its rules. Record payments first, and add online payment later if clubs ask (**❓ Q6**).

### 5.4 Basketing
- [ ] At basketing, an official opens the race's **basket list**. For each bird: the basket number, a tick when checked, and the ETS chip when the club uses ETS.
- [ ] A bird that wasn't basketed becomes **Withdrawn**, never deleted (the app already does this for tosses).
- [ ] Print the basket list (3), for signatures.

### 5.5 Races other clubs can join
- [ ] A race can be opened to other clubs on the **same server** (a combine or federation race). Their officials accept it for their club, and their members enter as in 5.2.
- [ ] Each member's distance is worked out from their own loft's position.
- [ ] Results are shown for the whole race, and per club.
- [ ] **❓ Q7:** clubs on **another** club server too? That needs servers to trust each other, which is a much bigger job. Suggest: same server first.

---

## 6. Verified birds — Both

**Your words:** "syncing of verified birds and as a backup on the server", and "when choosing a bird you can just select one from the verified birds and the user's verified team of pigeons".

- [ ] **6.1 Sync:** the app downloads the member's verified birds from each club server, and the server keeps its own list as the master copy. A bird verified, retired or changed on the server shows in the app at the next sync. The app never changes a verified bird on its own: changes go to the club as a request.
- [ ] **6.2 Choosing a bird:** every bird picker for club races (entries, basketing, clocking) offers only the member's verified birds. "Team" means the member's verified birds grouped by team (**❓ Q8**: or the app's own Teams?).
- [ ] **6.3 Backup:** because the server holds the verified list, a member who loses their computer gets it back by signing in. That's the backup.
- [ ] **Matching:** a verified bird and the app's own record of it are linked by the ring number, tidied the same way on both sides. The app already tidies rings this way.

---

## 7. Clocking, the server as backup, and the Live race tab — Both

**Your words:** "Live race tab: will be able to clock the time via the app or server and will have a live feed on the results automatically", and "add the clock feature also on the server as a backup".

**Read this first:**
- **Official clocking:** federations accept arrival times only from approved clocks. The UK lets members time birds with "an approved system", and Belgium's federation sets a standard every electronic system must meet before it is approved for its market.
- **Phone-only clocking:** no source found approves a phone-only clocking app. Products that show live arrivals on a phone take the time from an approved clock and send it on (for example, BENZING Live works only through its Smart Hub).
- **So:**
  - **The Live tab shows times; the approved clock makes them.** The Live tab shows arrivals that come from the member's approved clock (read by the app, which already talks to clocks), and marks them **Provisional**.
  - **Typing a time in the app** is for training and club fun. It is marked **Manual**, and never counts for an official result unless your federation's rules allow it.
  - **Check your federation's rules** (SANPO or your union) before promising more (**❓ Q9**).

- [ ] **7.1 The server as backup:**
  - When the app is online during a race, each arrival the clock records is sent to the server at once. The server records **its own time of receipt** beside the clock's time.
  - If the computer fails, the club still has the arrivals, and the receipt time helps show a clock time wasn't changed afterwards.
- [ ] **7.2 Live race tab:**
  - **Contents:** during a race, every arrival in the race as it comes in: place so far, ring, owner, loft, velocity, all marked Provisional.
  - **Updates:** pushed by the server, not by reloading every few seconds (WebSockets, or server-sent events).
  - **Who sees it:** members of the clubs in the race only.
- [ ] **7.3 From live to official:** after the clock-opening, an official checks the clock read-outs against the live times, fixes what's wrong (with a reason, logged), and publishes the official result (2.3).
- [ ] **Test:** arrivals from two lofts with different distances come in the right order by velocity, not by time. An arrival sent twice counts once.

---

## 8. Offline racing — Both

**Your words, as a spec:**
- It is a new item in the **Club** tab, always at the **bottom** of the list, and you don't need to be signed in to see it.
- It has **its own tables, its own logs and its own page**, and doesn't touch your other records.
- A race gets onto a computer by **importing a file**, or by **downloading it from the server** (online only).
- It can be **exported**, and it **syncs with the server by itself** when the computer is online again, with a time and a progress bar.
- **A race can be on one device only**, so it can't be on two devices and rigged.
- Clubs: an offline race the club downloads is **official** for the club.

This is the hardest item on the list. The design below keeps it as small as possible while still stopping rigging.

### 8.1 What it is
- [ ] **Offline racing** in the Club tab, last in the list, always shown, signed in or not.
- [ ] **Separate storage:** its own tables and its own log, separate from your loft's records. It reads your birds to show names, but never changes them.
- [ ] Its own page: the races on this computer, each with its state, its entries, its arrivals, and the time since its last sync.

### 8.2 Getting a race onto a computer
- [ ] **Download (online):** an official makes the race available offline. The member downloads it while signed in, and the server records **which device has it**.
- [ ] **Import a file:** the same race package as a file, for a computer that's never online. The file is **signed by the server and names the one device it may open on**. A file copied to another computer is refused.
- [ ] A **device** is identified by a key the app makes once and keeps in Windows' protected store, not by the computer's name, which anyone can change.

### 8.3 One race, one device
- [ ] The server hands a race to one device at a time and refuses a second ("This race is already on *Loft PC* since *date*").
- [ ] **A broken or lost computer:** an official can **release** the race. The old device's copy is then marked void, and anything it sends later is refused and logged.
- [ ] **❓ Q10:** may a member move a race to another computer themselves (with the old copy voided), or only an official?

### 8.4 Stopping rigging
The weak spot of any offline clock is the computer's own clock, which anyone can change. The race package and the record of arrivals have to show tampering:
- [ ] **The race package is signed** by the server: liberation time, entries and distances can't be edited in the file.
- [ ] **Every arrival is recorded twice:**
  - the time of day;
  - the time elapsed since the package was opened, which changing Windows' clock doesn't affect.
  On sync, the server checks the two agree. Arrivals where they don't are flagged for an official.
- [ ] **The arrivals log is append-only and chained:** each entry carries a fingerprint of the one before, so a deleted or edited entry shows.
- [ ] **When the clock is an approved one,** its own times are the official ones, and the app's record is the backup (7).
- [ ] **Until it syncs, an offline race's arrivals are Provisional,** and only an official can make them official.

### 8.5 Syncing back
- [ ] When the computer is online again, the race syncs by itself:
  - a progress bar, "Sending 34 of 120 arrivals";
  - the time of the last sync;
  - a retry if the connection drops part way, resuming where it stopped.
- [ ] **Export:** a signed file of the race and its arrivals, for a club with no internet at the clock-opening. The server checks the signature and the chain when it's imported.
- [ ] **Test:** sync, cut the connection at 50%, reconnect: no arrival twice, none lost. Change Windows' clock during a race: the arrival is flagged.

---

## 9. Backing up a member's records on the server — Both

**Your words:** "support backup of clients' local data on the server, but only hold 1 day of backup at most to save space; to restore, add security when downloading the backup, like 2FA, re-entering the password or email verification."

- [ ] **One backup per member:** the app sends its daily backup to the server, and the server keeps **only the newest one**, replacing the last.
- [ ] **Size limit per member** (photos make backups big), set by the server admin. A backup over it is refused, with why.
- [ ] **Don't replace a good backup with a bad one:** if the new one fails its check, or is far smaller than the last (records lost?), keep the old one and tell the member.
  - **The risk of keeping only one:** a problem noticed after a day is already in the server's copy. The app's own daily backups on the computer stay the first line; the server copy is for a lost or dead computer.
- [ ] **Downloading it** takes a fresh check, every time:
  - the password again, **and**
  - a code: two-step (2FA) if the member has it on, else a code sent by email.
  - Each download is written to the audit log, and the member gets an email: "Your backup was downloaded on *date* from *place*".
- [ ] **Stored encrypted.** It holds the member's whole loft, including notes, names, addresses and money. **❓ Q11:** encrypt it so even the server admin can't read it? That's safer, but a forgotten password then means the backup can't be opened.
- [ ] **Privacy (POPIA):**
  - It's off until the member turns it on, and the screen says what's stored, where, and for how long.
  - The member can delete it at any time.
  - Leaving the club deletes it.
- [ ] **Test:** a download with the right password but no code is refused. A backup with a broken check never replaces the good one.

---

## 10. Server speed and maintenance: images, cache, System info — Server (cache tools also in the App)

### 10.1 Images
**Your words:** "a caching system for images and also fix images being called each page if they are the same."

- [ ] **Each image is downloaded once:** give image files names that include a fingerprint of their content, and serve them with a long cache time (`Cache-Control: public, max-age=31536000, immutable`). A changed image gets a new name, so nothing stale is ever shown.
- [ ] Images that can't be renamed get an `ETag`, so the browser asks "has it changed?" and gets a small "no" (304) instead of the whole image.
- [ ] **Make small versions** (thumbnails) once, when a picture is uploaded, and show those in lists. The full picture loads only when opened.
- [ ] Pictures lower on the page load only when scrolled to (`loading="lazy"`).
- [ ] **The app:** keep downloaded club images in a cache on disk, and fetch each one only if the server says it changed.
- [ ] **Test:** open the same page twice. The second time, the browser's network tab shows no image downloaded again.

### 10.2 Clear-cache tools
- [ ] **App, Settings:** "Clear downloaded club data", with what it holds and its size. It never touches your own records.
- [ ] **Server, System info (admin):** clear the image and page caches, with sizes before and after.

### 10.3 System info: the server's toolbox (admin only)
**Your words:** "add tools in System info; that is where the cache and any other diagnostic tools will live to fix the server."

- [ ] **Health at a glance:**
  - database, free disk, last backup and whether it restored in its last test;
  - the email check;
  - the server's clock against internet time (it matters for clocking);
  - the certificate's expiry date.
- [ ] **Tools:**
  - clear caches (10.2);
  - remake thumbnails;
  - run the database's own integrity check;
  - send a test email;
  - download the logs;
  - turn read-only maintenance mode on and off.
- [ ] Every tool says what it will do before it runs, and is written to the audit log.

### 10.4 Automation
**Your words:** "do life automation improvements and changes". **❓ Q12:** what did you mean? If it means things the server should do by itself, the obvious ones are:
- [ ] close entries at the deadline;
- [ ] remind members before a deadline;
- [ ] publish provisional results when the clock-opening ends;
- [ ] the daily clean-ups the server already runs;
- [ ] a weekly test-restore of the server's own backup.

---

## 11. Languages (last) — Both

- [ ] **From now on, new code keeps its words out of the code:** each screen's text goes in resource files, so translating needs no code change. Format 2 exports already write codes, not words, so files don't change with the language.
- [ ] Dates, numbers and currency follow the chosen language's way of writing them.
- [ ] **❓ Q13:** which languages first? For South Africa, Afrikaans is the likely second.
- [ ] **Test:** switch language; no screen shows an English word that came from code.

---

## 12. Questions for you

| # | Question |
|---|---|
| Q1 | "Results" and "Results Place": is the second a single race's placings page, as in 2.3? |
| Q2 | Which PDFs first, from the list in 3? |
| Q3 | "Download certs": pedigree certificates, or prize certificates for race winners? |
| Q4 | What should change on the bulletin board? |
| Q5 | "Club participation auto registered": every member of the club registered for the race, or something else? |
| Q6 | Fees: record payments only for now, or take payment online? |
| Q7 | Races other clubs can join: same server only first? |
| Q8 | "Verified team of pigeons": the club's verified birds grouped by team, or the app's own Teams? |
| Q9 | Which federation rules apply to your clubs' clocking? |
| Q10 | Moving an offline race to another computer: the member, or only an official? |
| Q11 | Encrypt server backups so even the admin can't read them? |
| Q12 | What does "life automation" mean? |
| Q13 | Which languages, in which order? |
| Q14 | Which federation's rules do your clubs race under (SANPO or a union)? The research read the RPRA, FCI, KBDB, Canadian and Australian rules, not a South African one, so section 13's settings wait for this. |

---

## 13. From the research

**Added 8 December 2026**, from `Scope & other\Research` (30 Nov 2026) and its review, `Scope & other\Feedback and reviews\PROJECT_REVIEW.md`. Each was checked against the code first. **Already done:** average velocity as total distance over total time (R-40), the per-1,000 coefficient no longer said to be the RPRA's (R-42), the RPRA worked example as a test (R-11, R-21), the Vincenty loop's limit (R-07, already there), and a breeding-stock status (B-44). Everything below is **open**. Until each is built, what the app and server do today stays the default; a federation's own rule, when it comes, is a setting a club turns on (the server design's "rules as data", `RulesJson`).

**Most important (Server, and the app's own races where it says Both):**
- [ ] **Per-federation race rules** (**❓ Q14**), as settings:
  - **Rounding:** the server ranks on velocity to a thousandth of a metre per minute; the RPRA allows no rounding, and the KBDB ranks on speed to 4 decimals with times to a tenth of a second and distances to the whole metre (R-04, R-10, R-12).
  - **Ties:** the FCI gives one fancier's same-second birds their own places in the order the clock printed them; Canada gives them the same place, as the server does today (R-13, R-14).
  - **Night hours** from sunrise and sunset (KBDB, AU, Canada), a list that changes each night (the NFC), and the AU and Canadian rule that a bird clocked before midnight is timed at the start of dead time (R-27 to R-29). Today one window repeats every night and a night-clocked bird always gets the night's end.
  - **Race close** at a minimum speed (RPRA Rule 191; the NFC's 220 yd/min), and the KBDB's 4 or 6 flying days (R-31). Today it closes by time.
- [ ] **FCI coefficient:** birds basketed, capped at 5,000 (R-41) — Both.
- [ ] **A clock running too fast or slow:** past 4 to 5 s an hour, a fast clock counts as right and a slow one gets double the lost time added (RPRA Rule 204, Canada, AU; R-22). Today the app only warns.
- [ ] **Officials basketing their own birds:** the RPRA, FCI and Canada forbid it; extend the **Self** mark to basketing ticks, or ask for a second official (F-10).
- [ ] **UK positions:** RPRA-converted Ordnance Survey positions used as WGS-84 can be about 100 m out; for RPRA clubs, prefer the issued distance (R-08, S-12).
- [ ] **Ring matching:** `BELG` and `BE` are the same country (B-08), and leading zeroes an ETS adds are the same ring (B-14) — Both.

**Worth doing:**
- [ ] **Vaccination at entry** where the law asks (England, Northern Ireland): a PMV-1 record before a bird races, and the certificate's two witnesses (M-01 to M-04) — Both.
- [ ] **A race stopped for disease control,** a reason beside weather (M-22).
- [ ] **Objections:** "under objection" on a result, the federations' time limits, and pool money held during an appeal (F-22, F-23, R-46).
- [ ] **The RPRA's official record is the signed strike report:** an imported arrival file is a copy that must agree with it (R-24, S-30).
- [ ] **The master clock's sync** (GPS or radio, and when) recorded per race, as the RPRA asks for printed evidence (R-23).
- [ ] **Capacity:** test one race of 20,000 birds (Barcelona 2026 had 16,278; S-50).

**Smaller, when convenient:**
- [ ] Wright's inbreeding coefficient on the pedigree and when pairing (B-20 to B-23) — App.
- [ ] A weaning date (B-32) and a quarantine date for new birds (M-20) — App.
- [ ] A chip ring's "paired on" date for the RPRA's 7-day rule (B-12); a 14-day check after a transfer (B-05).
- [ ] Rings: a warning for `SR` show-only rings (B-02), and a reminder to re-register 10-year-old rings (B-04).
- [ ] Clocks: a calibration date and reminder, every 2 years for the FCI (R-54).
- [ ] Baskets and liberation points: basket capacity (F-14), approved liberation-site codes and RPRA loft numbers (F-30, F-31), and UNIVES 1.7 named among the clock requirements (R-50).
- [ ] Pools and nominations: entries and payouts by each club's own rules (R-46, R-47), and the KBDB's 1st and 2nd nominated birds (R-49).

---

## Sources

- Federations accept times only from approved systems: RPRA rules and KBDB's standard for homologation, via [Pigeonbasics](https://greenlanelofts.pigeonbasics.com/news/news342.html). The RPRA quote may date from 2007, so check the current rules.
- Live arrivals on a phone come from approved clocks through a hub: [BENZING / MyPigeons](https://mypigeons.live).
- National results platform example: [RPRA results software](https://www.rpra.org/wp-content/uploads/2023/05/RPRA-Results-Software-240124.pdf).
