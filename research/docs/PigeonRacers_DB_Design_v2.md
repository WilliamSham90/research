# PigeonRacers — Database Design (local app)

**Current design (version 2).** Local-first SQLite database for the free Windows app, accessed through EF Core. It covers every table, the business rules behind them, security, backups and how the schema may change. Every change is recorded in the **Change log** at the end.

Related documents:
- `PROJECT_BRIEF.md`: requirements, decisions and status.
- `PigeonRacers_Club_DB_Design_v2.md`: the app's club features.
- `PigeonRacers_ClubServer_DB_Design.md`: the club server.
- `PigeonRacers_Security_Checklist.md`: security checks to tick off.

---

## Glossary (plain language)

| Term | Meaning in this app |
|---|---|
| **Ring number** | The permanent, seamless leg ring fitted at 5–10 days old. The bird's real-world identity. Never reused. |
| **ETS** | Electronic timing system: a clock, an antenna pad at the loft entrance, and a chip ring on each bird. |
| **ETS chip** | The electronic ring read by the antenna. Reusable: moved between birds season to season. |
| **Clock** | The ETS unit in the loft that records each bird's arrival. Some makers call the club's unit a "club system" or "master". |
| **Loft** | The fancier's home pigeon house. Its coordinates are the finish line for distance and velocity. |
| **Station / liberation point** | Where birds are released for a race or training toss. |
| **Liberation** | The moment the birds are released. |
| **Basketing** | Putting entered birds into the race baskets at the club. |
| **Clocking** | Recording the moment a bird arrives home. |
| **Velocity** | Distance ÷ flying time, in metres per minute (shown as yards per minute if preferred). |
| **Average velocity** | The total distance over the total flying time of the flights it covers, never the mean of their velocities (RPRA Rule 185; Research R-40). |
| **Coefficient** | Placing ÷ number of birds in the race. Lower is better. Shown per 100 birds (as the KBDB does) or per 1,000 (as the FCI does), as you choose. |
| **Round / clutch** | One nesting cycle of a pair, normally two eggs. |
| **Candling** | Shining a light through an egg to see if it is fertile. |
| **Squab** | A young pigeon in the nest. |
| **OLR** | One Loft Race: birds from many owners raised and raced from one loft. |
| **Bin** | Where deleted records wait for 60 days and can be restored. |
| **Archive** | A bird you are finished with (sold, given away, lost, or kept only for its history), locked, and seen only under **Archived birds** and where your other birds' history needs it. |
| **Purge** | Permanent removal of Bin items older than 60 days. |

---

## Table map

| Area | Tables |
|---|---|
| Birds | `Pigeons`, `Lofts`, `BandRanges` |
| Breeding | `BreedingPairs`, `Clutches`, `Eggs`, `PedigreeCertificates`, `BreederEvaluations` |
| Health | `MedicationRecords` |
| Racing | `Races`, `RaceEntries`, `Stations`, `RacePrizeTiers`, `RaceWeather`, `Teams`, `TeamMembers` |
| Training | `LoftFlights`, `LoftFlightBirds`; tosses are `Races` with `IsTrainingToss` (see `PigeonRacers_Training_Design.md`) |
| Clocks | `ClockModels`, `Clocks` |
| Ownership and money | `Transfers`, `FinanceEntries` |
| System | `Notifications`, `AppSettings` |

---

## Conventions (apply to every table unless the table says otherwise)

### Base columns (`BaseEntity`)

| Column | Type (SQLite/EF Core) | Notes |
|---|---|---|
| `Id` | `TEXT` (GUID) | **Primary key.** UUIDv7 via `Guid.CreateVersion7()`: time-ordered, generated on the device. |
| `CreatedAtUtc` | `TEXT` (DateTime, UTC) | Set once on insert. |
| `UpdatedAtUtc` | `TEXT` (DateTime, UTC) | Set on every change by a `SaveChanges` interceptor. Bulk `ExecuteUpdate` calls skip interceptors, so they must set it themselves. |
| `OwnerUserId` | `TEXT` (GUID), nullable | Reserved for the future club-account upgrade path. Always `NULL` today. |

Sync tracking stays out until the sync mechanism is designed.

### Soft delete (`ISoftDeletable`)

| Column | Type | Notes |
|---|---|---|
| `IsDeleted` | `INTEGER` (bool) | `true` = in the Bin. |
| `DeletedAtUtc` | `TEXT` (DateTime, UTC), nullable | When it went to the Bin. Drives the 60-day countdown. |
| `DeleteBatchId` | `TEXT` (GUID), nullable | Every row binned in one action shares one batch ID, so a bird and the history binned with it come back together on restore and are purged together. |

Database check on every soft-deletable table: `CHECK ((IsDeleted = 0 AND DeletedAtUtc IS NULL AND DeleteBatchId IS NULL) OR (IsDeleted = 1 AND DeletedAtUtc IS NOT NULL AND DeleteBatchId IS NOT NULL))`.

Every table in this design implements `ISoftDeletable` **except** three:
- `Notifications`: short-lived and hard-deleted.
- `AppSettings`: configuration, not records.
- `ClockModels`: reference data.

The four club tables in the same database file aren't soft-deletable either. They follow their own rules in `PigeonRacers_Club_DB_Design_v2.md`.

### Naming

- **Tables and keys:** tables are PascalCase plurals (`Pigeons`). Foreign keys are `<SingularTable>Id` (`PigeonId`).
- **The name tells you the kind of value:**
  - A moment in time ends in `AtUtc`, and a calendar date ends in `Date`.
  - Money columns end in `Minor`.
  - Measurements carry their unit in the name (`DistanceMeters`, `TemperatureC`).

### Dates and times

| Kind of value | Stored as | Examples |
|---|---|---|
| A calendar day, no time | `DateOnly` → `TEXT 'YYYY-MM-DD'` | `DateOfBirth`, `PairedDate`, `LaidDate`, `RaceDate` |
| A moment in time | `DateTime` in **UTC** → ISO-8601 `TEXT`, name ends `AtUtc` | `LiberationAtUtc`, `ArrivalAtUtc`, `NotifyAtUtc` |

- The UI shows moments in the app's time zone and converts back to UTC on save: this computer's unless one is chosen under **Settings → General → Time zone** (owner's decision, 14 November 2026). `AppTime` is the one place that reads a zone, and a source-rule test keeps every other file from reading the computer's; a time that doesn't exist when the clocks go forward is taken an hour on. "Today" is today in that zone.
- EF Core's SQLite provider reads `DateTime` back with `Kind = Unspecified`. A value converter must mark every `...AtUtc` value as UTC on read, or local-time conversions will be wrong by the UTC offset.

### Money

- Amounts are `INTEGER` **minor units** (pence, cents): £12.50 is stored as `1250`. Use the currency's ISO 4217 decimal places (2 for most, 0 for JPY).
- **An amount box** shows and groups an amount as it is typed, the same on every computer (owner's request, 12 November 2026): `100 000.00`, a space between thousands and a point before the cents (a lone comma typed is taken as the point); the cents are filled in when the box is left, so typing is never fought. It reads its own text one way on any computer, so `1.500` is one and a half dinars even where a point groups thousands; anything else, such as a pasted `1,500.50`, is read by the rule below.
- **Every number is written one way on every computer** (owner's decision, 12 November 2026): `100 000.00`, a space between thousands and a point before the decimals, for amounts, speeds, distances, coefficients and percentages alike, in lists, boxes and reports, so a club's members read the same figures whatever their Windows is set to. The app takes the computer's culture at start-up and changes only its numbers (`AppCulture`), so dates and month names stay in the computer's own language. Files (CSV and JSON) keep their own plain form, `1234.50`, for other programs.
- Every amount has a 3-letter ISO 4217 `CurrencyCode` (`GBP`, `EUR`, `AUD`), directly or through its race. The default comes from `AppSettings`.
- Why not `REAL` or `decimal`:
  - `REAL` is binary floating point, so 0.10 + 0.20 is not exactly 0.30 and sums drift.
  - EF Core's SQLite provider stores `decimal` as `TEXT`, and its documentation lists comparing and ordering `decimal` values as a provider limitation.

  Whole integers avoid both problems.
- Totals in different currencies are shown side by side and never added together. There is no automatic exchange-rate conversion.

### Units

- Stored units: distance in **metres**, velocity in **metres per minute**, wind speed in **km/h**, temperature in **°C**.
- The user picks display units in `AppSettings` (km or miles; m/min or yards/min; °C or °F; km/h or mph).
- Conversions: 1 mile = 1,609.344 m, 1 yard = 0.9144 m, so yards/min = m/min ÷ 0.9144.

### Fixed lists and suggested lists

- **Fixed lists** (`Sex`, `Status`, `Outcome`, `Direction` and so on) are stored as stable PascalCase **codes**, such as `DiedInShell`, and shown as friendly labels, such as "Died in shell". They map to C# enums with `HasConversion<string>()`. Labels can be reworded or translated without touching data. Validation is in the app.
- **Suggested lists** (`Color`, `Strain`, `TreatmentType`, `MedicationName`, finance `Category`) are free text with suggestions. See **Appendix: suggested values**.

### Links, indexes and delete behaviour

Every foreign key must be configured as a real EF Core relationship (navigation property or `HasForeignKey`), so EF Core creates its index. There are four kinds of link:

| Link kind | Used for | EF Core setting | If the parent row is hard-deleted |
|---|---|---|---|
| **Owned** | History that belongs to its parent (`RaceEntries` → `Races`). Goes to the Bin with the parent. | `DeleteBehavior.NoAction` | Fails while children exist. |
| **Blocking reference** | A record that needs another to make sense (`Races` → `Stations`, `Pigeons.SireId` → `Pigeons`). Blocks binning the target. | `DeleteBehavior.NoAction` | Fails while children exist. |
| **Optional link** | "Related to" pointers that are nice to have (`FinanceEntries.PigeonId`, `RaceEntries.ClockId`) | `DeleteBehavior.SetNull` | The link is cleared and the child row is kept. |
| **Reminder link** | Every link from `Notifications` | `DeleteBehavior.Cascade` | The reminder is deleted too. |

Why `NoAction` and not `Restrict`: both block deleting a parent that still has children. SQLite checks `RESTRICT` row by row, though, so one statement that deletes a parent bird **and** its offspring together fails. `NO ACTION` is checked when the statement finishes, so it succeeds. Both behaviours were tested on SQLite 3.45.

Foreign keys must be switched on (`PRAGMA foreign_keys = ON`) for **every** connection. EF Core's SQLite provider does this for its own connections. Any connection opened directly, for example by backup or import code, must do it too.

### GUID storage and polymorphic links

- GUIDs are stored as `TEXT`. `BLOB` would only matter at a scale this app never reaches, and `Guid.CreateVersion7()` already keeps inserts in order.
- No `SourceType` + `SourceId` pairs: they can't be enforced by a foreign key. Use one nullable FK per possible source.

### Where each rule lives

Each table's **Rules** section uses three headings:

- **Database enforces**: `CHECK` constraints and unique indexes. These hold even if a bug or an import bypasses the app.
- **App blocks**: rules that need other rows or tables. The save is refused with a message saying how to fix it.
- **App warns**: unusual but possible data. The save goes ahead after the user confirms. Fanciers know their birds, so the app never blocks something that is merely odd.

---

## The Bin, Archive and Purge

### Three different ideas

| | Status | Archive | Bin |
|---|---|---|---|
| Means | A real-world fact (alive, sold, lost) | "This bird is finished with here. Put it away, locked." | "This was a mistake. Remove it." |
| Visible? | Yes | Under **Archived birds**, read-only, and where other birds' history needs it (see **Archived birds**) | Only on the Bin screen |
| Reversible? | Yes | Yes: **Restore** (asks for confirmation) | Yes, for 60 days |

### The one rule everything else protects

> **An active row never points at a binned row through an owned link or a blocking reference.**

Binning and restoring enforce this rule, and purging relies on it. Optional links (`SetNull`) may point at a binned row. The screen then shows the target as "(in the Bin)".

### What happens when you bin something

**It takes what it owns with it**, in the same batch:

| When you bin… | These go to the Bin with it |
|---|---|
| a `Pigeon` | its own `MedicationRecords`, `Transfers`, `RaceEntries`, `PedigreeCertificates`, `BreederEvaluations`, `TeamMembers` |
| a `Race` | its `RaceEntries`, `RacePrizeTiers`, `RaceWeather` |
| a `BreedingPair` | its `Clutches` and their `Eggs` |
| a `Clutch` | its `Eggs` |
| a `Team` | its `TeamMembers` |

**It is blocked while something else still needs it.** The dialog lists each blocker with a link to it:

| You can't bin… | while… | Message shown |
|---|---|---|
| a `Pigeon` | an active bird lists it as sire or dam | "Blue Boy is the sire of 3 birds. Change their parents first, or archive Blue Boy instead." |
| a `Pigeon` | it is in an active breeding pair | "Blue Boy is in pair 2026 / Box 4. Bin or edit the pair first." |
| a `Station` | an active race uses it | "4 races start from Thurso." |
| a `Loft` | active birds live in it | |
| any record | it, or anything in its batch, is **archived** | "Unarchive it first." Archive is a lock, so the Bin cannot get around it. |

**A bird's message** (owner's request, 13 November 2026) counts every pair it is in ("Blue Boy is in 2 pairs. Bin or edit them first."), links to each young bird and pair one by one when there are up to three, and always links to the bird's **Linked records** page; **Archive** sits beside **OK** (an archived bird's Delete shows the same, without Archive). A link closes the message as it goes. **Linked records** (`pigeons/{id}/linked`) is laid out as Bird Data: search, young or pairs, and year as filters, the count, **Export** (CSV or JSON, nothing private), each young bird with **Edit** to change its parents (an archived one opens on its own page, as it is locked), each pair with **Open** and **Delete**, and **Archive** and **Delete** for the bird; once nothing is linked it says so, with **Delete**. The message, its links and the page read one list (`BinService.LinksOf`). **A station's and a loft's message** link the same way (owner's request, 13 Nov 2026): a station to its races, up to three by name and **Races** filtered to it (`races?station=`), a loft to its birds, up to three and **Bird Data** filtered to it (`pigeons?loft=`; archived ones are said to be under Archived birds). One popup shows them all (`BinBlockedPopup`, from `BinService.PlacesOf`).

**Its reminders are deleted immediately.** They would only point at a hidden record.

**Money is never binned automatically.** `FinanceEntries` are optional links, so a binned bird's sale stays in the ledger. The link is cleared only at purge.

The confirmation dialog (built with the existing `DialogService.ConfirmAsync(..., isDangerous: true)`) lists everything going to the Bin and offers an export first.

### Restoring

- Restoring any item restores its **whole batch**.
- If the batch needs a record that is in a batch binned later (for example, a bird binned with its race entries, whose race was binned afterwards), the dialog offers to restore that too. Otherwise the restore is cancelled. This keeps the rule above true. The needed batch is always one binned later: when a batch was binned, everything it pointed at was still active.
- When a ring number is already taken by a binned bird, the add-bird screen says "Ring GB-2024-N12345 belongs to 'Blue Boy', which is in the Bin. Restore it?" and does not create a duplicate.

### Purging

Runs when the app starts and every 24 hours while it is open (a desktop app is not guaranteed to be running at a fixed time each day).

1. Find batches whose `DeletedAtUtc` is older than the retention period (`AppSettings` `Bin.RetentionDays`, default 60).
2. For each batch, in **one transaction**, hard-delete its rows with `ExecuteDeleteAsync`, children before parents: `FinanceEntries` → `TeamMembers` → `RaceWeather` → `RacePrizeTiers` → `RaceEntries` → `BreederEvaluations` → `PedigreeCertificates` → `Eggs` → `Clutches` → `BreedingPairs` → `MedicationRecords` → `Transfers` → `Races` → `Teams` → `Clocks` → `Pigeons` → `Stations` → `BandRanges` → `Lofts`.
3. The database clears optional links on surviving rows (`SetNull`) and deletes reminders (`Cascade`) by itself.
4. If a delete still fails, the rule above was broken somewhere. Roll back **that batch only**, log it, and show it on the Bin screen as "Couldn't be removed. Needs attention." Never crash.
5. Seven days before a batch is purged, the Bin shows "Removing on 14 Dec" and one reminder is created: "3 items will be permanently removed on 14 Dec."

Rows are really deleted, so personal data (loft location, buyer names) is really gone.

### Emptying the Bin by hand

The Bin screen (**Tools → Bin**) can also remove things for good before their 60 days are up.

- **Each Bin item is one batch.** It is shown as what was binned plus what went with it ("Blue Boy, with 12 race entries and 3 treatments"). Items are removed whole, just as they are restored whole. A single row inside an item can't be removed on its own.
- **Where it came from** (owner's request, 12 Nov 2026): each item names the page its main record belongs on, in the menu's own words (Bird Data, Breeding System, Health, Money, Races, Teams, Stations, and so on; a clock or a loft says Settings, Clocks or Settings, Lofts). The list can be filtered by it, and its search finds it.
- **Two actions:**
  - **Delete selected:** tick one or more items.
  - **Empty the Bin:** every item.
- **Items that need each other.** An item can still be needed by an item binned **before** it. For example, a bird binned first takes its race entries with it, and those entries still point at their race. If that race is binned later, deleting the race on its own would break the entries. The dialog then names the extra items and offers to delete them too: "'Thurso, 16 May' is still needed by 'Blue Boy', which is also in the Bin. Delete both?" Otherwise nothing is deleted. Emptying the whole Bin never needs this.
- **Confirmation:** a dangerous confirmation (`DialogService.ConfirmAsync(..., isDangerous: true)`). It says how many items go and names them (the first few, then "and 9 more"), says "This can't be undone", and starts on the safe button.
- **A backup first:** an automatic backup is taken just before, so a mistake can still be undone with **Settings → Restore**. If the backup fails, the reason is shown and the user can cancel or delete anyway. The backup keeps a copy of what was deleted until it rotates out (`Backup.KeepCount`).
- **How it runs:** like steps 2 to 4 of the automatic purge. The oldest item goes first, so an item is always removed before anything it points at. Each item has its own transaction, children before parents, and shows "Needs attention" instead of crashing if it can't be removed.
- **Reminders:** an unread "will be permanently removed" reminder that no longer matches anything in the Bin is deleted.

### Archived birds

What Archive means for a bird (owner's decision, 12 November 2026). Nothing is removed or rewritten: the bird and every record of it stay as they are, locked, so restoring it brings everything back exactly.

- **Out of the way:** an archived bird is left out of Bird Data, the bird search, Home's counts, every bird picker (pairs, race entries, teams, treatments, transfers, the pedigree and progeny pages' choice of bird), and its own records out of Health's list and what is due, Distribution's list and Your birds' results.
- **Where history needs it,** it stays, marked **Archived**: other birds' pedigrees, Progeny, a pair with it, a race's results and season reports (so placings and totals stay right), and money entries. It can still be chosen as a sire or dam, since a young bird may be bred from a bird you sold.
- **Its links** go to its own page under Archived birds while it is archived (the bird's page sends them there), and to Bird Data again once it is restored. A bird in the Bin is shown by name only, without a link.
- **Archived birds** (Birds, after Band Ranges) lists them as Bird Data does: search, sex, status and the year archived as filters, the count, **Export**, and on each **View**, **Restore** and **Delete**. Its own page has everything in one place, a tab each: Details, Pedigree, Breeding (its pairs and young), Health, Races, In and out, Money, Certificates, with **Restore** and **Delete**.
- **Archive** is the archive button (its icon, "Archive" as its hint, as the bin's) on each bird in Bird Data and on the bird's page, after a question saying what happens.
- **File for the new owner** on its page saves the file of **Handing a bird over** for a bird archived without one (not for a bird dead or lost).
- **Delete** moves it to the Bin with what it owns, still archived, so restoring it from the Bin brings it back to Archived birds (the Bin says so under **Where**). It is the one way an archived bird goes to the Bin. The guard: a bird that is the sire or dam of a bird you keep, or in a pair, can't be deleted, so it stays archived and their pedigrees never break.

### Handing a bird over

A bird sold, given, traded, lost or stolen is someone else's now (owner's decision, 12 November 2026). When such a transfer is saved in Distribution, a popup offers what follows, each as a tick the person sees. It is a step form (owner's request, 12 November 2026): a sale's first step is **Money**, then **What to do**; any other kind goes straight to What to do. Nothing is saved until **Done**, so **Back** keeps the price and **Not now** leaves it all.

- **Money: Sold for (optional),** for a sale only: the price and its currency (the default currency first), saved in Money as a **Pigeon Sale** linked to the transfer, dated the transfer's day, with the buyer as **Who**. Left empty, nothing is added; an amount that can't be read keeps the step open; asked only while the transfer has no money entry, so saving it again never adds a second.
- **What to do,** in short groups, each tick with a line saying what it does:
  - *The bird:* **Set the status** to what the table above offers (`Sold`, `Transferred` or `Lost`), and **Archive** it (ticked; see **Archived birds**).
  - *For the new owner* (not for a loss or theft): **Make a pedigree certificate** (ticked, while the transfer has none): 5 generations, for a sale with **Sale** as what it is for, linked to the transfer, made before the file so the file carries it, and opened from the bird's Certificates.
    **Save a file for the new owner** (ticked): the bird, its pedigree, treatments and certificates, and its races and pairings as history, for the new owner to import under **Import & Export**. The Archived bird's page has it too (**File for the new owner**).
  - *Your clubs:* **Tell my clubs it has gone** (ticked, shown only with a club on this computer): the bird is retired in each club as `Transferred`, or `Lost` for a loss or theft, now when signed in, otherwise when the app next reaches the club (see **Linking your birds to the club register** in the club design). Only an official can undo it. The new owner registers it in their own club.

**The file** is a JSON export of kind `handover`, with the header every export has (see **Import & Export**), holding lists Import already knows, for one bird or several (each ancestor once):

- `birds`: the bird given, as the new owner's (`Active`, not archived or a favourite; the file never names the old owner's loft, and on import it goes into the new owner's only loft, or the one they choose when they have several, or none), and its ancestors as far as the app keeps them, each marked pedigree-only, every one with its id and its parents' ids. An ancestor the new owner already keeps is matched by its id or ring number (a ringless one by its id only) and is protected whole: the file fills only the fields empty here (no value, or a sex not yet known), a parent only where none is known here, and nothing about it is asked, whatever the person chooses for the rest of the file (owner's decision, 17 Nov 2026). An archived one isn't touched at all. A parent the file doesn't know (past the cut-off, or in the Bin) is left out, so the new owner's stays. A bird bought back is found by its id, and stays archived.
- `transfers`: an **In** transfer for each bird, on the day it went, of the kind it went as (`Other` without one). Who it came from is the new owner's to add.
- `treatments` (only the bird's own, never the whole loft's), `certificates` (as issued, their frozen pedigree) and `history`: the history it came with, its races (not training tosses) with distance, position of how many, velocity and how it went, and each pairing with its mate, season and young (table 24).
- **Never** money, lofts, other birds' records, or anything of the giver's own; who bred it and private notes only when ticked in (L-06). Importing the same file twice adds nothing (L-16).

### Unique rules and the Bin

A plain `UNIQUE` also counts binned rows, so unique rules are partial indexes (`WHERE IsDeleted = 0`, supported since SQLite 3.8.0):

| Table | Unique on | Filter |
|---|---|---|
| `Eggs` | `PigeonId` | `IsDeleted = 0` |
| `Eggs` | `(ClutchId, EggNumber)` | `IsDeleted = 0` |
| `Clutches` | `(BreedingPairId, RoundNumber)` | `IsDeleted = 0` |
| `RaceEntries` | `(RaceId, PigeonId)` | `IsDeleted = 0` |
| `RaceWeather` | `RaceId` | `IsDeleted = 0` |
| `TeamMembers` | `(TeamId, PigeonId)` | `IsDeleted = 0 AND DateRemoved IS NULL` (one open membership; rejoining later is fine) |
| `Pigeons` | `ETSChipNumber` | `IsDeleted = 0 AND Status = 'Active' AND ETSChipNumber IS NOT NULL` (one chip on one live bird) |
| `Clocks` | `IsDefault` | `IsDeleted = 0 AND IsDefault = 1` (one default clock) |
| `Clocks` | `(ClockModelId, SerialNumber)` | `IsDeleted = 0 AND SerialNumber IS NOT NULL` |
| `Clocks` | `DeviceInstanceId` | `IsDeleted = 0 AND DeviceInstanceId IS NOT NULL` |

**Exception:** `Pigeons.RingNumber` is a full `UNIQUE` that includes binned rows, so the app offers **Restore** instead of letting a duplicate in. Once a bird is purged its row is gone and the number becomes free again. That is correct: the only bird that can carry a given ring is that same bird, so re-entering it later is legitimate.

### Implementation tip

Register the soft-delete query filter once, with a reflection loop over every `ISoftDeletable` type, as an EF Core 10 **named** filter. The Bin screen and the purge job switch off just that filter. See **Implementation notes** for the future owner filter.

---

## Tables

### 1. Pigeons (`Pigeons`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | From `BaseEntity`. |
| `RingNumber` | `TEXT` `COLLATE NOCASE` | **Unique** (full, includes the Bin) | Yes* | *Required unless `Status = PedigreeOnly` (database check). Normalised on save, so one ring typed different ways is stored the same way: trimmed, upper-case, split into groups of letters and digits (spaces, dashes and every change between letters and digits start a new group), joined with a single `-`, with series letters kept on the number that follows them. For example `au 2024 12345` becomes `AU-2024-12345`, and `GB26N12345` and `gb 26 n 12345` both become `GB-26-N12345`. A ring written number first, as South African rings are (`804 RADR ZA 20`: number, letters, country, year), is stored the same way (`804-RADR-ZA20`); its running number is read from the start and its year from the two or four digits after the country, and a ring batch's prefix is matched against that country. |
| `RingSerial` | `INTEGER` | | Yes | The running number from the ring (`12345`). Set when the ring comes from a `BandRanges` batch, so unused rings are a simple query. |
| `Name` | `TEXT` | | Yes | Nickname. The dice at the end of the Name box suggests one of 250 names at random (owner's request, 12 November 2026), dealt like a shuffled deck so none comes round again until every other has, and never one a bird here already has (archived and binned birds count). |
| `Sex` | `TEXT` | | No | `Cock` / `Hen` / `Unknown`. |
| `DateOfBirth` | `TEXT` (Date) | | Yes | Often only the year is known; use `RingYear` then. |
| `RingYear` | `INTEGER` | | Yes | Year on the ring. |
| `BandRangeId` | `TEXT` (GUID) | **FK → BandRanges.Id** (optional link) | Yes | Batch the ring came from. |
| `Color` | `TEXT` | | Yes | Suggested list. |
| `Strain` | `TEXT` | | Yes | Suggested list. |
| `BreederName` | `TEXT` | | Yes | Who bred the bird, as sale sheets give it. Another person's name: out of exports unless ticked in, and never on a certificate. |
| `EyeColor` | `TEXT` | | Yes | Free text, as `Color` and `Strain` are (owner's request, 11 Nov 2026): the box suggests Orange, Pearl, Bull and Yellow, a club's list and your own (club design table 2). Values stored before, such as `Other`, stay as they are. |
| `SireId` | `TEXT` (GUID) | **FK → Pigeons.Id** (blocking reference) | Yes | Father. |
| `DamId` | `TEXT` (GUID) | **FK → Pigeons.Id** (blocking reference) | Yes | Mother. |
| `Status` | `TEXT` | | No | `Active` / `BreedingStock` / `Deceased` / `Sold` / `Transferred` / `Lost` / `Retired` / `PedigreeOnly` / `StandIn`. **In the loft:** `Active` (racing), `BreedingStock` ("Breeding stock": kept to breed from, paired and treated as `Active` is, never entered in a race, a team or a toss) and `Retired`. `Transferred` = left the loft without a sale (gift, club distribution, borrowed bird returned). `PedigreeOnly` = never in your loft, kept so pedigrees are complete; it can't be paired, treated or entered. **Borrowed and On loan are not statuses:** they are worked out from Distribution's open loans (a loan with no "came back" date), shown beside the status in Bird Data and the bird's form and offered in Bird Data's Status filter, only while the bird is in the loft; a loan never changes the stored status. `StandIn` is never offered in the status list (only an import makes one), but a stand-in's own form still shows it. `StandIn` = added by an import for a ring that records named but the file didn't hold, so those records could come in (its note says so); edit it into the real bird, or delete it. An older version reads it as an unknown status. |
| `DateOfDeath` | `TEXT` (Date) | | Yes | Only with `Status = Deceased` (database check). |
| `IsArchived` | `INTEGER` (bool) | | No, default `false` | Lock. See **The Bin, Archive and Purge**. |
| `ArchivedAtUtc` | `TEXT` (DateTime) | | Yes | Set exactly when `IsArchived = true` (database check). |
| `ETSChipNumber` | `TEXT` | Partial unique (active birds) | Yes | The electronic ring read by the clock's antenna. Reusable over time, but only on one live bird at a time. |
| `PhotoPath` | `TEXT` | | Yes | Path **relative to the app's photo folder** (`photos/0193…a1.jpg`). The app copies the chosen image in under a generated name. See **Security and privacy**. |
| `LoftId` | `TEXT` (GUID) | **FK → Lofts.Id** (blocking reference) | Yes | Home loft. `NULL` for `PedigreeOnly` birds. |
| `IsFavorite` | `INTEGER` (bool) | | No, default `false` | |
| `Notes` | `TEXT` | | Yes | Private. Never exported unless the user ticks "include notes". |

**What it is for:** the single source of truth for every bird. Pedigree (up through `SireId`/`DamId`) and progeny (down through the same links) are queries, not tables.

**Rules**

- *Database enforces:*
  - `UNIQUE (RingNumber)` (full).
  - `CHECK (RingNumber IS NOT NULL OR Status = 'PedigreeOnly')`.
  - `CHECK (SireId IS NULL OR SireId <> Id)`, `CHECK (DamId IS NULL OR DamId <> Id)`, `CHECK (SireId IS NULL OR DamId IS NULL OR SireId <> DamId)`.
  - `CHECK (DateOfDeath IS NULL OR Status = 'Deceased')`.
  - `CHECK ((IsArchived = 0 AND ArchivedAtUtc IS NULL) OR (IsArchived = 1 AND ArchivedAtUtc IS NOT NULL))`.
  - Partial unique `ETSChipNumber` (see the Bin section).
- *App blocks:*
  - The sire must not be a `Hen` and the dam must not be a `Cock`.
  - No pedigree loops. Before saving parents, walk up the chosen parents' ancestors; if this bird appears, refuse with "That would make Blue Boy his own ancestor."
  - An archived bird and its own history rows can't be edited.
  - `RingSerial` must fall inside the chosen batch, and the batch's `Prefix`, `Year` (written `2026` or `26`) and `Series` must match the ring.
  - One batch number can't be on two birds, however the ring was written: `GB-26-N10457` and `GB-2026-N10457` are the same ring.
- *App warns:*
  - A parent is younger than its child.
  - `RingYear` differs from the year of `DateOfBirth`.
  - The sex of a bird that is already a parent or in a pair is being changed.
  - The ETS chip is on another active bird. Offer "Move chip to this bird", which clears it from the other bird.
- *Friendly touches:* the ring field formats as you type, and the duplicate-ring message offers **Restore**.

**Status and transfers:** recording a transfer **offers** to update `Status`. It never changes it silently. See the table under `Transfers`.

---

### 2. MedicationRecords (`MedicationRecords`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (owned) | Yes | `NULL` = whole-loft treatment (for example dosed in the drinking water). |
| `TreatmentType` | `TEXT` | | No | Suggested list. |
| `MedicationName` | `TEXT` | | No | Product name. |
| `Dosage` | `TEXT` | | Yes | Free text (`5ml/litre for 5 days`). |
| `AdministrationRoute` | `TEXT` | | Yes | `DrinkingWater` / `Feed` / `OralIndividual` / `Injection` / `Topical` / `EyeDrop` / `Other`. |
| `DateAdministered` | `TEXT` (Date) | | No | |
| `CourseDays` | `INTEGER` | | Yes | How many days in a row the course runs, 1 to 365 (app rule), such as 7 for a canker course in the drinking water. The latest record of a series reminds of each day of its course (days 2 to the last), each day's reminder made the day before, so a long course never makes a pile at once and a day gone by is never sent; a day's unread reminder goes once the day has passed, and logging the series' next dose ends the course's reminders. |
| `BatchNumber` | `TEXT` | | Yes | The product's batch (lot) number from its label. Vaccination certificates ask for it, and paramyxovirus vaccination is required for racing in some countries. |
| `NextDueDate` | `TEXT` (Date) | | Yes | Set = recurring. |
| `Reason` | `TEXT` | | Yes | |
| `IsSelfAdministered` | `INTEGER` (bool) | | No, default `true` | Most fanciers treat their own birds. |
| `VeterinarianName` | `TEXT` | | Yes | Only when a vet was involved (database check). Personal data. |
| `Notes` | `TEXT` | | Yes | |

**Rules**

- *Database enforces:* `CHECK (NextDueDate IS NULL OR NextDueDate >= DateAdministered)` and `CHECK (IsSelfAdministered = 0 OR VeterinarianName IS NULL)`.
- *App, "due soon" list:* a treatment series is the same `TreatmentType` + `MedicationName` + the same `PigeonId` (or loft-wide). Only the **latest** record in a series counts as due, when its `NextDueDate <= today`. Logging the next dose therefore closes the previous reminder automatically, with no extra column.
- *Logging the next dose* fills the form from the series' latest record, given today, with the next dose due after the same gap as last time.
- *Export* (Health page): CSV or JSON of the ticked rows or everything the filters show. Never the vet's name or the notes (L-06).
- *Friendly touch:* a bird's health page also lists loft-wide treatments given while that bird was in the loft, worked out from its birth date or "In" transfer up to its death or "Out" transfer.

Cost lives in `FinanceEntries`. A loft-wide `LoftId` waits for multi-loft support (see **Open decisions**).

---

### 3. BreedingPairs (`BreedingPairs`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `CockId` | `TEXT` (GUID) | **FK → Pigeons.Id** (blocking reference) | No | |
| `HenId` | `TEXT` (GUID) | **FK → Pigeons.Id** (blocking reference) | No | |
| `Season` | `INTEGER` | | No | Declared breeding year. Defaults to the year of `PairedDate`, and can be overridden (December pairings for next season). |
| `NestBoxNumber` | `TEXT` | | Yes | |
| `PairedDate` | `TEXT` (Date) | | No | |
| `UnpairedDate` | `TEXT` (Date) | | Yes | `NULL` = still paired. |
| `Notes` | `TEXT` | | Yes | |

**Rules**

- *Database enforces:* `CHECK (CockId <> HenId)` and `CHECK (UnpairedDate IS NULL OR UnpairedDate >= PairedDate)`.
- *App blocks:*
  - The cock must not be a `Hen` and the hen must not be a `Cock`.
  - A bird can't be in two open pairs at once.
  - `PedigreeOnly` birds can't be paired.
- *App warns:* the cock or hen is a bird of `Unknown` sex, or is not `Active`/`Retired`.
- Pair status is worked out from `UnpairedDate`, with no `Status` column, so the two can't disagree.

---

### 4. Clutches (`Clutches`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `BreedingPairId` | `TEXT` (GUID) | **FK → BreedingPairs.Id** (owned) | No | |
| `RoundNumber` | `INTEGER` | Partial unique with `BreedingPairId` | No | 1st, 2nd, 3rd round. The app suggests the next number. |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* `CHECK (RoundNumber >= 1)` and unique `(BreedingPairId, RoundNumber) WHERE IsDeleted = 0`.

### 5. Eggs (`Eggs`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `ClutchId` | `TEXT` (GUID) | **FK → Clutches.Id** (owned) | No | |
| `EggNumber` | `INTEGER` | Partial unique with `ClutchId` | No | Usually 1 or 2. 3 is allowed but rare, so the app warns. |
| `LaidDate` | `TEXT` (Date) | | Yes | |
| `CandlingDate` | `TEXT` (Date) | | Yes | |
| `CandlingResult` | `TEXT` | | Yes | `NotYetCandled` / `Fertile` / `Infertile` / `Uncertain`. |
| `ExpectedHatchDate` | `TEXT` (Date) | | Yes | Stored calculation: `LaidDate + 18 days`. **Recalculated whenever `LaidDate` changes.** |
| `ActualHatchDate` | `TEXT` (Date) | | Yes | |
| `Outcome` | `TEXT` | | No, default `Incubating` | `Incubating` / `Hatched` / `Infertile` / `DiedInShell` / `Abandoned` / `DamagedOrLost`. |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (optional link), partial unique | Yes | The bird this egg became. |
| `Notes` | `TEXT` | | Yes | |

**Rules**

- *Database enforces:*
  - `CHECK (EggNumber >= 1)`.
  - `CHECK (ActualHatchDate IS NULL OR Outcome = 'Hatched')` and `CHECK (PigeonId IS NULL OR Outcome = 'Hatched')`.
  - `CHECK (LaidDate IS NULL OR ActualHatchDate IS NULL OR ActualHatchDate >= LaidDate)` and `CHECK (LaidDate IS NULL OR CandlingDate IS NULL OR CandlingDate >= LaidDate)`.
- *App warns:* the egg was candled `Infertile` but its outcome is `Hatched`. `EggNumber` is greater than 2.
- *Friendly touch, "Ring this squab":* creates the `Pigeons` row pre-filled with sire = the pair's cock, dam = the pair's hen, date of birth = hatch date, the loft, and the next free ring from the active batch.
- Fostering is deliberately left out (see **Open decisions**).

---

### 6. Transfers (`Transfers`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (owned) | No | |
| `Direction` | `TEXT` | | No | `In` / `Out`. |
| `TransferType` | `TEXT` | | No | `Purchase` / `Gift` / `Trade` / `Loan` / `ClubDistribution` / `LossOrTheft` / `Other`. |
| `TransferDate` | `TEXT` (Date) | | No | |
| `CounterpartyName` | `TEXT` | | Yes | Personal data of another person. Excluded from exports by default. |
| `CounterpartyClub` | `TEXT` | | Yes | |
| `CounterpartyLoftNumber` | `TEXT` | | Yes | Their loft or membership number, which a union's ring transfer asks for. Goes with their name: out of exports unless ticked in. |
| `ExpectedReturnDate` | `TEXT` (Date) | | Yes | Loans only (database check). |
| `ActualReturnDate` | `TEXT` (Date) | | Yes | Loans only, on or after `TransferDate` (database check). |
| `Notes` | `TEXT` | | Yes | |

**Rules**

- *Database enforces:*
  - `CHECK (TransferType = 'Loan' OR (ExpectedReturnDate IS NULL AND ActualReturnDate IS NULL))`.
  - `CHECK (ActualReturnDate IS NULL OR ActualReturnDate >= TransferDate)`.
  - `CHECK (TransferType <> 'LossOrTheft' OR Direction = 'Out')`.
- *Status offered after saving a transfer:*

| Direction | Type | Offer to set `Status` to |
|---|---|---|
| Out | `Purchase`, `Trade` | `Sold` |
| Out | `Gift`, `ClubDistribution`, `Other` | `Transferred` |
| Out | `LossOrTheft` | `Lost` |
| Out | `Loan` | *No change.* Shown as "On loan to J. Smith until 1 Mar" while `ActualReturnDate` is empty. |
| In | any except `Loan` | `Active` |
| In | `Loan` (borrowed) | `Active`, shown as "Borrowed, return by 1 Mar". When `ActualReturnDate` is set, offer `Transferred`. |

- *A bird given to someone else:* an Out `Purchase`, `Gift`, `Trade` or `LossOrTheft` opens the handover popup instead of the question above, with the same status as one of its ticks (see **Handing a bird over**). A `Loan`, a `ClubDistribution` or `Other` keeps the bird yours, so it is only offered the status.

- *App warns:* an `Out` transfer for a bird that is not in the loft, or an `In` transfer for a bird that is already `Active`.
- *Friendly touch:* after recording a sale, offer "Add to money ledger" and "Create pedigree certificate".
- Sale value lives in `FinanceEntries`. There is one row per bird per event, so a two-way trade is two rows.

---

### 7. BandRanges (`BandRanges`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `Prefix` | `TEXT` | | No | `AU`, `GB`, `NL`. Stored upper-case. |
| `Year` | `INTEGER` | | No | |
| `Series` | `TEXT` | | Yes | Letters printed between the year and the number, when the rings have them: `N` on RPRA rings (`GB26N12345`), a club code such as `ABC` on AU and IF rings. Typed by the user, letters only, stored upper-case. Blank for rings without one (NL, BELG). |
| `RangeStart` | `INTEGER` | | No | |
| `RangeEnd` | `INTEGER` | | No | |
| `IssuingOrganization` | `TEXT` | | Yes | |
| `DateAcquired` | `TEXT` (Date) | | Yes | |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* `CHECK (RangeStart >= 0 AND RangeStart <= RangeEnd)`.
- *App blocks:* two batches with the same `Prefix` + `Year` + `Series` whose ranges overlap (`GB 2026 N` and `GB 2026 T` may share numbers). That check spans rows, so it can't be a `CHECK`.
- *Worked out, never stored:* quantity = `RangeEnd − RangeStart + 1`. Used = birds with this `BandRangeId`. **Free rings** = numbers from `RangeStart` to `RangeEnd` that no bird has as its `RingSerial`.
- *Friendly touch:* "Next free ring: GB-2026-N10457" when ringing squabs.

---

### 8. FinanceEntries (`FinanceEntries`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `EntryType` | `TEXT` | | No | `Income` / `Expense`. |
| `Category` | `TEXT` | | No | The suggested list for `EntryType`, plus every category used so far. The same letters in other capitals are the same category, kept as first written. |
| `AmountMinor` | `INTEGER` | | No | Always positive, in minor units. |
| `CurrencyCode` | `TEXT` | | No | ISO 4217, defaulting to `AppSettings` `Money.DefaultCurrency`. |
| `EntryDate` | `TEXT` (Date) | | No | |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (optional link) | Yes | |
| `RaceId` | `TEXT` (GUID) | **FK → Races.Id** (optional link) | Yes | |
| `MedicationRecordId` | `TEXT` (GUID) | **FK → MedicationRecords.Id** (optional link) | Yes | Source link. |
| `TransferId` | `TEXT` (GUID) | **FK → Transfers.Id** (optional link) | Yes | Source link. |
| `BandRangeId` | `TEXT` (GUID) | **FK → BandRanges.Id** (optional link) | Yes | Source link. |
| `Description` | `TEXT` | | Yes | Shown as **Note**. |
| `Purpose` | `TEXT` | | Yes | What the money was for: `Health` / `Racing` / `Breeding` / `Birds` / `Rings` / `Feed` / `Loft` / `Club` / `Travel` / `Other`. It picks the form's other fields. `NULL` on entries from before, which go by their category. |
| `Quantity` | `REAL` | | Yes | How much was bought, such as 25 for 25 kg of feed. More than 0 (app rule). |
| `Unit` | `TEXT` | | Yes | What the quantity counts, such as kg, bags or litres. |
| `OtherParty` | `TEXT` | | Yes | Who was paid, or who paid: the vet, the feed merchant, the buyer, the club. |

**Rules**

- *Database enforces:*
  - `CHECK (AmountMinor > 0)` and `CHECK (length(CurrencyCode) = 3)`.
  - **At most one source link**: `CHECK ((MedicationRecordId IS NOT NULL) + (TransferId IS NOT NULL) + (BandRangeId IS NOT NULL) <= 1)`. `PigeonId` and `RaceId` are context links and can be combined with a source.
- *App blocks:* a suggested `Category` that belongs to the other `EntryType`. Custom categories are allowed: a new one is asked about once (is it spelt right?), and remembers its `Purpose` from its last entry.
- *App keeps only what the purpose asks for* (owner's request, 5 Nov 2026): a bird for Health, Racing, Breeding and Birds; a race for Racing and Travel; a treatment for Health; a ring batch for Rings; a quantity for Feed; who for Health, Birds, Feed, Loft and Club. A source link set from a transfer, treatment or ring batch always stays.
- *App fills in:* when `TransferId` is set, `PigeonId` is copied from that transfer, so the two can't disagree.
- **The ledger is the only source of money totals.** `RaceEntries.PrizeAmountMinor` is what the result sheet says a bird won, a race fact. The cash actually received may be pooled or paid differently. Reports of money use this table only. A "Record winnings in ledger" button creates a pre-filled income entry, so winnings are never counted twice.
- Purge never deletes ledger rows because something they link to was purged. The link is cleared (`SetNull`) and the money stays.

---

### 9. Races (`Races`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `Name` | `TEXT` | | Yes | |
| `RaceDate` | `TEXT` (Date) | | No | The scheduled race day (local date). |
| `LiberationAtUtc` | `TEXT` (DateTime, UTC) | | Yes | The full moment of release. Correct for next-day liberations, races over midnight and different time zones. |
| `NightStartsAt` | `TEXT` (Time) | | Yes | A race over more than one day: when the night hours that don't count begin, in the race's own time zone, as the race rules say. |
| `NightEndsAt` | `TEXT` (Time) | | Yes | When they end. Both or neither. |
| `TimeZoneId` | `TEXT` | | Yes | The time zone the race was flown in: the app's when it was added (owner's decision, 14 November 2026), so choosing another zone later never changes its night hours or velocities. Empty for races added before: this computer's, as they were worked out. |
| `StationId` | `TEXT` (GUID) | **FK → Stations.Id** (blocking reference) | No | |
| `DistanceMeters` | `REAL` | | No | Suggested from loft and station coordinates, and editable. The official distance from the result sheet takes priority if the user has it. |
| `IsTrainingToss` | `INTEGER` (bool) | | No, default `false` | |
| `AgeGroup` | `TEXT` | | Yes | `OldBird` / `YoungBird`. |
| `DistanceCategory` | `TEXT` | | Yes | `Sprint` / `Middle` / `Long` / `Marathon`. |
| `OrganizingLevel` | `TEXT` | | Yes | `Club` / `Federation` / `National` / `International` / `OneLoftRace`. |
| `CurrencyCode` | `TEXT` | | Yes | Currency of this race's prize figures. `NULL` = the app's default currency. |
| `TotalPrizePoolMinor` | `INTEGER` | | Yes | |
| `TotalBirdsInRace` | `INTEGER` | | Yes | Needed for the coefficient. |
| `WinningVelocityMpm` | `REAL` | | Yes | The winner's velocity from the result sheet, in metres per minute, to see how far behind each bird was. |
| `Notes` | `TEXT` | | Yes | |
| `ClubConnectionId` | `TEXT` (GUID) | | Yes | A race added from a club result: the connection it came through. A value only, not a link, because leaving a club removes the connection and the race stays yours. |
| `ClubRaceId` | `TEXT` (GUID) | Partial unique | Yes | The club's own race id, so adding it again updates this race. For a toss added from a club training flight, the flight's id. |
| `TeamId` | `TEXT` (GUID) | A value, not a database link | Yes | A training toss's team (training design). The app checks it; purging a team clears it. Not on a race. |
| `ReleaseMethod` | `TEXT` | | Yes | A training toss's: `Flock` / `SmallGroups` / `SingleUp`. Not on a race. |

**Rules**

- *Database enforces:*
  - `CHECK (IsTrainingToss = 0 OR TotalPrizePoolMinor IS NULL)`.
  - `CHECK (DistanceMeters > 0)`, `CHECK (TotalBirdsInRace IS NULL OR TotalBirdsInRace >= 1)` and `CHECK (TotalPrizePoolMinor IS NULL OR TotalPrizePoolMinor >= 0)`.
  - Unique `ClubRaceId WHERE ClubRaceId IS NOT NULL`, in the Bin too, so a binned race is restored rather than added twice.
- *App blocks:* one night time without the other, or a night that starts and ends at the same time; a winning velocity of 0 or less. (Added columns take no database check: the local database only grows.)
- *App, when coordinates change:* if a loft or station is moved, ask "Recalculate the distance for 6 races?". Never change it silently, because published results use a fixed distance.
- *App warns:* the local date of `LiberationAtUtc` is more than 2 days away from `RaceDate`, which usually means a typo.

### 10. RaceEntries (`RaceEntries`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `RaceId` | `TEXT` (GUID) | **FK → Races.Id** (owned), partial unique with `PigeonId` | No | |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (owned), partial unique with `RaceId` | No | |
| `Status` | `TEXT` | | No, default `Sent` | `Sent` / `Clocked` / `Lost` / `Withdrawn` (entered but not basketed) / `Disqualified` / `Returned` (home, time not taken: no arrival, no position, no velocity; older versions show it as Other). |
| `ReleasedAtUtc` | `TEXT` (DateTime, UTC) | | Yes | On a training toss, this bird's own release (single-up or small groups); its velocity runs from it. Not before the toss's liberation. |
| `ReturnTiming` | `TEXT` | | Yes | `Late` / `NextDay` / `DaysLater`, for a bird `Returned` without a time. |
| `ConditionOnReturn` | `TEXT` | | Yes | `Fresh` / `Normal` / `Tired` / `Injured`, for a bird home. |
| `ArrivalAtUtc` | `TEXT` (DateTime, UTC) | | Yes | |
| `ClockId` | `TEXT` (GUID) | **FK → Clocks.Id** (optional link) | Yes | Which of your clocks recorded the arrival. |
| `VelocityMpm` | `REAL` | | Yes | Stored calculation, in metres per minute. |
| `RaceCoefficient` | `REAL` | | Yes | Stored calculation: `Position ÷ TotalBirdsInRace`. |
| `Position` | `INTEGER` | | Yes | |
| `PrizeAmountMinor` | `INTEGER` | | Yes | Result-sheet figure, in the race's currency. |
| `TeamId` | `TEXT` (GUID) | **FK → Teams.Id** (optional link) | Yes | |
| `NestCondition` | `TEXT` | | Yes | How the bird was sent, in the fancier's own words, such as "sitting 10-day eggs" or "widower". The box suggests the common ones. |
| `Points` | `REAL` | | Yes | Points the bird earned, for clubs that score a season by points. Added up in the season report. |
| `Notes` | `TEXT` | | Yes | |

**Rules**

- *Database enforces:*
  - Unique `(RaceId, PigeonId) WHERE IsDeleted = 0`.
  - `CHECK (Status <> 'Clocked' OR ArrivalAtUtc IS NOT NULL)` and `CHECK (ArrivalAtUtc IS NULL OR Status IN ('Clocked', 'Disqualified'))`.
  - `CHECK (Position IS NULL OR (Position >= 1 AND Status = 'Clocked'))`.
  - `CHECK (PrizeAmountMinor IS NULL OR PrizeAmountMinor >= 0)` and `CHECK (VelocityMpm IS NULL OR VelocityMpm > 0)`.
- *App blocks:*
  - `ArrivalAtUtc` must be after the race's `LiberationAtUtc`.
  - `Position` can't be more than `TotalBirdsInRace`.
  - `PedigreeOnly` birds can't be entered.
  - `Points` can't be negative.
  - No prize on a training toss.
- *App warns:* a velocity outside roughly 300–2,500 m/min, which is almost always a typo in the time or date (range configurable). The bird was not an open member of `TeamId` on the race date.
- *App fills in:* `ClockId` defaults to your default clock (`Clocks.IsDefault`).
- **Recalculation:** `VelocityMpm` is recalculated whenever `LiberationAtUtc`, `ArrivalAtUtc`, `DistanceMeters`, the race's night hours or its clock variations change. `RaceCoefficient` is recalculated whenever `Position` or `TotalBirdsInRace` changes. Both are done in **one** domain service, called before saving, so no screen can forget.

### 11. Stations (`Stations`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `Name` | `TEXT` | | No | |
| `FederationCode` | `TEXT` | | Yes | |
| `Country` | `TEXT` | | Yes | |
| `Latitude` | `REAL` | | No | |
| `Longitude` | `REAL` | | No | |
| `Description` | `TEXT` | | Yes | |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* `CHECK (Latitude BETWEEN -90 AND 90)` and `CHECK (Longitude BETWEEN -180 AND 180)`.
- Binning is blocked while active races use the station.

### 12. RacePrizeTiers (`RacePrizeTiers`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `RaceId` | `TEXT` (GUID) | **FK → Races.Id** (owned) | No | |
| `PositionFrom` | `INTEGER` | | No | |
| `PositionTo` | `INTEGER` | | No | |
| `PrizeType` | `TEXT` | | No, default `Cash` | `Cash` / `Diploma` / `Trophy` / `Other`. |
| `PrizeAmountMinor` | `INTEGER` | | Yes | Amount for **each** bird in the range. Required only when `PrizeType = Cash`. |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* `CHECK (PositionFrom >= 1 AND PositionFrom <= PositionTo)`, `CHECK (PrizeType <> 'Cash' OR PrizeAmountMinor IS NOT NULL)` and `CHECK (PrizeAmountMinor IS NULL OR PrizeAmountMinor >= 0)`.
- *App blocks:* overlapping tiers on the same race, and tiers on a training toss.
- The total actually paid out is `SUM(RaceEntries.PrizeAmountMinor)` and is never stored. `TotalPrizePoolMinor` and the tiers may legitimately disagree (advertised pot against the tier breakdown).

### 13. PedigreeCertificates (`PedigreeCertificates`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (owned) | No | |
| `GeneratedDate` | `TEXT` (Date) | | No | |
| `GenerationsIncluded` | `INTEGER` | | No, default `5` | |
| `Purpose` | `TEXT` | | Yes | `Sale` / `ClubRegistration` / `PersonalRecord` / `Other`. |
| `TransferId` | `TEXT` (GUID) | **FK → Transfers.Id** (optional link) | Yes | |
| `SnapshotJson` | `TEXT` | | Yes | Frozen at generation, never edited afterwards. Contains a `schemaVersion` number. |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* `CHECK (GenerationsIncluded BETWEEN 1 AND 7)`.
- *Export allow-list:* the snapshot holds only ring number, name, sex, colour, strain, eye colour, birth year and the race results the user ticks. It **never** holds notes, money, buyer or seller names, or loft address or coordinates.
- *App:* the pedigree query stops at `GenerationsIncluded` generations. Together with the loop check on `Pigeons`, a bad link can't make it run for ever.
- *App, as a PDF (owner's request, 11 Nov 2026):* a certificate is the same on screen, on paper and in a PDF. **Download** beside **Print** saves it as a PDF file: the Windows app's own web view prints the page into the file (WebView2 `PrintToPdfAsync`, no PDF library) with the page's print styles, which fit five generations on one A4 portrait page. The Pedigree page's list of certificates has filters (ring or name, what it was for, the year made), ticks, **Download** beside **Open**, **Download selected** (a zip of PDFs, made one after another on a page that says how far it is and can be stopped) and **Delete selected** (to the Bin). Each PDF is named `Pedigree {ring} {name} {yyyy-MM-dd}.pdf`, never twice the same in a zip.

### 14. BreederEvaluations (`BreederEvaluations`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (owned) | No | |
| `EvaluationDate` | `TEXT` (Date) | | No | |
| `OffspringCount` | `INTEGER` | | No | |
| `RacedOffspringCount` | `INTEGER` | | No | |
| `AverageRaceCoefficient` | `REAL` | | Yes | |
| `DistinctMatesCount` | `INTEGER` | | Yes | |
| `GrandchildrenCount` | `INTEGER` | | Yes | How many grandchildren are on record, pre-filled like the other counts. The app blocks a negative number. |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* `CHECK (OffspringCount >= 0 AND RacedOffspringCount >= 0 AND RacedOffspringCount <= OffspringCount)` and `CHECK (DistinctMatesCount IS NULL OR DistinctMatesCount >= 0)`.
- *Friendly touch:* the counts are pre-filled from live data when the evaluation is created, and the fancier adds the judgement in `Notes`.

### 15. Teams (`Teams`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `Name` | `TEXT` | | No | |
| `Season` | `INTEGER` | | Yes | |
| `TeamType` | `TEXT` | | Yes | `Active` / `Reserve` / `OneLoftRaceSquad` / `General` / `Other`. |
| `AgeGroup` | `TEXT` | | Yes | `OldBird` / `YoungBird`. |
| `RacingSystem` | `TEXT` | | Yes | How the team is raced: `Natural` / `Widowhood` / `DoubleWidowhood` (roundabout) / `Celibacy` / `Darkness` / `Light` (the two young-bird systems) / `Other`. |
| `Description` | `TEXT` | | Yes | |
| `Notes` | `TEXT` | | Yes | |

### 16. TeamMembers (`TeamMembers`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `TeamId` | `TEXT` (GUID) | **FK → Teams.Id** (owned) | No | |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (owned) | No | |
| `DateAdded` | `TEXT` (Date) | | Yes | |
| `DateRemoved` | `TEXT` (Date) | | Yes | `NULL` = still a member. |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* unique `(TeamId, PigeonId) WHERE IsDeleted = 0 AND DateRemoved IS NULL`, so a bird can leave and rejoin but is never an open member twice. Also `CHECK (DateRemoved IS NULL OR DateAdded IS NULL OR DateRemoved >= DateAdded)`.
- *App blocks:* adding `PedigreeOnly` birds.

### 17. RaceWeather (`RaceWeather`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `RaceId` | `TEXT` (GUID) | **FK → Races.Id** (owned), partial unique | No | |
| `WindDirection` | `TEXT` | | Yes | `N` / `NE` / `E` / `SE` / `S` / `SW` / `W` / `NW`. **The direction the wind blows from** (the weather-forecast convention). |
| `WindSpeedKph` | `REAL` | | Yes | |
| `WindCondition` | `TEXT` | | Yes | `Tailwind` / `Headwind` / `Crosswind` / `Calm` / `Variable`. Suggested, and the user can override it. |
| `TemperatureC` | `REAL` | | Yes | |
| `Visibility` | `TEXT` | | Yes | `Clear` / `Good` / `Poor` / `Fog` / `Other`. |
| `Precipitation` | `TEXT` | | Yes | `None` / `LightRain` / `HeavyRain` / `Snow` / `Storm` / `Other`. |
| `WasLiberationDelayed` | `INTEGER` (bool) | | No, default `false` | |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* `CHECK (WindSpeedKph IS NULL OR WindSpeedKph >= 0)` and `CHECK (TemperatureC IS NULL OR TemperatureC BETWEEN -60 AND 60)`.
- *Wind suggestion:* the birds fly from station to loft on bearing **B**. Wind blowing **from** direction **W** pushes towards **W + 180°**. The angle between B and W + 180° gives the condition:
  - 45° or less is `Tailwind`.
  - 135° or more is `Headwind`.
  - Anything between is `Crosswind`.
  - Under 5 km/h is `Calm`.

  Mixing up "from" and "to" swaps tailwind and headwind, which is why the convention is written here.

### 18. Lofts (`Lofts`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `Name` | `TEXT` | | No | |
| `Latitude` | `REAL` | | No | **Personal data.** Effectively the user's home location. |
| `Longitude` | `REAL` | | No | **Personal data.** |
| `Address` | `TEXT` | | Yes | **Personal data.** |
| `FederationLoftNumber` | `TEXT` | | Yes | |
| `EstablishedDate` | `TEXT` (Date) | | Yes | |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* `CHECK (Latitude BETWEEN -90 AND 90)` and `CHECK (Longitude BETWEEN -180 AND 180)`.
- Binning is blocked while active birds live in the loft. Loft location is never included in exports unless the user asks.

### 19. Notifications (`Notifications`)

**Not soft-deletable.** Clearing a reminder deletes it.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `Title` | `TEXT` | | No | |
| `Notes` | `TEXT` | | Yes | |
| `NotificationType` | `TEXT` | | No | `MedicationDue` / `RaceReminder` / `Breeding` / `HatchDue` / `BinPurge` / `General` / `Other` / `ClubMeeting` (see the club design, **Meetings in the app**) / `ClubBulletin` (see the club design, **The bulletin board in the app**). |
| `NotifyAtUtc` | `TEXT` (DateTime, UTC) | | No | |
| `IsRead` | `INTEGER` (bool) | | No, default `false` | |
| `RecurrencePattern` | `TEXT` | | Yes | `Daily` / `Weekly` / `Monthly` / `Yearly`. Your own reminders only. |
| `DedupKey` | `TEXT` | **Unique** | Yes | Set on every generated reminder, for example `MedicationDue:{MedicationRecordId}:2026-11-05`, or `MedicationCourse:{MedicationRecordId}:2026-11-06` for a day of a course (type `MedicationDue`). `NULL` on your own reminders. |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (reminder link) | Yes | |
| `MedicationRecordId` | `TEXT` (GUID) | **FK → MedicationRecords.Id** (reminder link) | Yes | |
| `BreedingPairId` | `TEXT` (GUID) | **FK → BreedingPairs.Id** (reminder link) | Yes | |
| `ClutchId` | `TEXT` (GUID) | **FK → Clutches.Id** (reminder link) | Yes | Hatch reminders point at the clutch. One reminder per clutch, dated on its earliest expected hatch. |
| `RaceId` | `TEXT` (GUID) | **FK → Races.Id** (reminder link) | Yes | |
| `EmailSentAtUtc` | `TEXT` (DateTime) | | Yes | Not used: the app no longer emails by itself (see **Reminders on the computer and by email**). Kept, because the local database only grows. |
| `EmailAttempts` | `INTEGER` | | No, default `0` | Not used, as above. |
| `EmailLastError` | `TEXT` | | Yes | Not used, as above. |

**Rules**

- *Database enforces:* unique `DedupKey`, `CHECK (RecurrencePattern IS NULL OR DedupKey IS NULL)` (generated reminders never repeat themselves) and `CHECK (EmailAttempts >= 0)`.
- *Generator:* insert with `ON CONFLICT (DedupKey) DO NOTHING`. Running it twice, or after the user has read the reminder, creates nothing new. If the source's due date changes, delete the **unread** reminders whose key no longer matches and generate the new one.
- *Reminder links cascade:* binning a source deletes its reminders straight away, and purging can never be blocked by a reminder.
- *Your own repeating reminders:* the next date is worked out in **local** time ("every Sunday at 08:00" stays 08:00 across daylight-saving changes), then stored as UTC. The row is updated in place.

### Logs

**Logs** sits between Bin and Import & Export (owner's requests, 9 and 11 November 2026) and looks like the club server's Logs page: a tab for each log with how many entries it holds, filters (search, level, from and to dates), ticks, **Export** (CSV or JSON, the ticked entries or every one the filters show), **Delete** (the ticked entries, or every one the filters show, after a question), and an entry's details in a popup with **Copy the details**. The list follows what happens while it's open.

| Log | What it holds |
|---|---|
| **Club sign-ins** | Signing in to, out of and again (from Remember me) to a club server, and refusals, with the server's address only. |
| **Error log** | Crashes, errors and warnings, with where in the app, a short reference and the details for a developer: the app's own, anything that would crash it unseen, and warnings and errors from the pages and the database (the database's warnings are left out). |

- **What the person changes isn't logged** (owner's decision, 12 November 2026: not needed). Start-up removes any `activity.jsonl` files an earlier version left.
- **Where:** JSON lines in the app-data folder's `logs` folder (`club.jsonl`, `errors.jsonl`), rotated at 1 MB, 6 files in all, and shown for 90 days. Not in the database, so a problem with the database is still recorded, and the logs never grow the records. Read once, then kept in memory and added to as lines are written. The earlier plain-text `pigeonracers.log` is still read into the Error log.
- **Deleting (owner's request, 10 November 2026):** the log files are written again without the deleted entries, and the earlier plain-text log is removed when the Error log is emptied. Deleted entries are gone for good, not in the Bin.
- **Privacy (L-37):** never people's names, places, notes, amounts, email addresses (an address in an error is replaced) or secrets; the Windows user's folder is written `%USERPROFILE%`. The logs hold no names: the Windows account that restored a backup is kept with the restored records (`Backup.LastRestore`), not in a log (owner's decisions, 11 and 12 Nov 2026). Nothing leaves the computer unless the person exports it (L-39).

### Settings, Variables

The lists the forms' choose-or-type boxes offer (owner's request, 12 November 2026), a sub-tab each: **Colours**, **Strains**, **Eye colours** and **Breeders** (birds), **Treatments** and **Medicines** (Health), **Income** and **Expenses** (Money's categories), and **Nest conditions** (race entries). They are kept in `PigeonAttributeOptions` (club design table 2), whose `AttributeType` is one of `Color`, `Strain`, `EyeColor`, `Breeder`, `Treatment`, `Medicine`, `IncomeCategory`, `ExpenseCategory`, `NestCondition`; no new table or column.

- **Yours and your clubs':** each sub-tab lists your own values, each with how many records have it. **Colours**, **Strains** and **Eye colours**, the only lists clubs send (club design table 2), then list those your clubs sent, under the club: the club's own and its whole server's (the server's Settings, Variables, owner's request, 14 November 2026). Your own can be added, changed and deleted; a club's are only shown, since the club keeps them up to date, and stay offered in the forms. The other lists have no club part.
- **What a list holds:** the suggestions in the **Appendix**, stored once as your own on the first start (`AppSettings` key `Lists.Seeded`, so a deleted one never comes back; a restored backup from before has them stored again), what you add here or as new in a form, and any value already on a record. Once each, whatever the capitals; up to 100 characters, as the forms allow (a club's up to 50). At most 500 a list. The forms show a list's suggestions first, in their own order, where they have one (colours, strains, eye colours, nest conditions), then the rest alphabetically; the other lists alphabetically.
- **Changing one** changes every record with it, binned ones too, at once, after a backup ("before changing a list"; one a sitting: none again within 15 minutes of the last, so a run of changes doesn't push the daily backups out). Changed to one already there, whatever its capitals, the two become one, after a question. A treatment's reminder not yet dealt with ("Canker due for Blue Boy") says the new name too. A money category can't take the name of one of the other side's suggested categories, since the money form would then refuse its entries.
- **Deleting one** leaves its records without a value where the field is optional (colour, strain, eye colour, bred by, nest condition), or **Unknown** where the record must have one (a treatment's type and medicine, a money entry's category), after a backup. *Unknown* is never offered to a new record, added, exported or taken from a club or a file. While records have it, it shows at the top of its list with how many, to be given a real value (**Give a …**, which changes those records), never deleted; a record's own form shows it, and a record left with it still saves as it is.
- **Archive is a lock:** a value an archived bird has, or one of its treatments or race entries, isn't changed or deleted until the bird is unarchived, as their own forms refuse; the refusal names the birds.
- **Backups and moving:** the lists are in the records file, so in every backup. **Export** on each sub-tab writes it as CSV or JSON (list, value, whose, how many records); **Export, Everything** holds all of them (`lists`), breeders (people's names) only when people are ticked in (L-06); the Breeders sub-tab's export says it holds names. **Import** takes either and only adds: each value it has that isn't here comes in as your own, tidied and within the limit, never twice; it never removes one, and it never brings back a value deleted or renamed here (this computer remembers them, as `Lists.Deleted`; a new computer has none).

### The welcome tour

A short look round the app's main parts (owner's request, 12 November 2026), the app only.

- **Its steps:** a welcome card, then Birds, Breeding, Health, Races, Club, the bird search and the **?**, in a line or two of plain words each. A step rings its part of the screen and puts its card beside it, the rest dimmed and held still; a part not on screen (a menu group under More on a phone) gets the card in the middle, so no step says "here".
- **Leaving:** Skip the tour, the card's close and Escape on every step; Not now on the welcome. Back and Next, and the arrow keys. A skip says where to find it again; the keyboard ends on the **?**.
- **When:** by itself once on a computer, once nothing else is open at start-up (a question about a meeting comes first), until it is finished or skipped (`AppSettings` key `Tour.Seen`, the moment; not one of the settings an export carries, so each computer offers it once). Again whenever the person chooses **?**, **Take a tour**.
- **How:** the app's own component (`TourOverlay`) and a small script (`js/tour.js`) that measures and places; no outside package, no box-shadow (the dimming is four panels round the part). Without the script the cards still come, in the middle.

### Import & Export

**Import & Export** sits between Logs and Settings (owner's request, 11 November 2026): one entry with two tabs, **Import** first, then **Export** (moved from Settings). Every list also keeps its own Export button.

- **Export** writes a list as CSV or JSON, and **Everything** writes every list in one JSON file (owner's requests, 10 and 11 November 2026; lossless for records since the owner's review, 16 November 2026): lofts, your own clock models, clocks (by model, serial number and loft; never the port or device they were on), birds with their sire, dam, ring batch and the day they were archived, ring batches, transfers, pedigree certificates as they were issued (their frozen pedigree, and the transfer they went with), breeder evaluations, birds' earlier history (table 24), pairs, rounds and eggs, treatments, stations, races (with their own time zone, night hours, currency and the club race they came from), each race's weather and clock variations, results (with the clock each was timed on), teams and their birds, loft flights and the birds noted on them, your own reminders, your settings, and when Money is ticked the ledger and each race's prize tiers. Notes, other people's names (a treatment's vet among them), money and where the loft is go only when ticked (L-06). Photos stay in backups, and the Export page says to move with a backup. A test reads every column of every table from the database: each is exported, or on a written list of columns left out, with why.
- **Settings in the file** are only the person's own choices under Settings, General and Notifications (`AppSettingsStore.Portable`: the units, the coefficient, the default currency, the notice before a reminder and the three training settings), never this computer's own (the backup folder, its device, the time zone, **days things stay in the Bin**, how far it has read a club's board, when a job last ran) and never a secret (L-02).
- **A JSON export (format 2, owner's review, 16 November 2026)** is written as `{ madeWith: "PigeonRacers", format: 2, kind, exported, appVersion, timeZone, sha256, records }`: `kind` says what the records are (`birds`, `races`, `everything`…); `sha256` is the SHA-256 of the records' compact JSON, **a damage check, not a seal**, since anyone can work it out again. Each record carries its **`id`** and **`updatedAt`**, and each link the linked record's id beside the words a person reads (`loftId` and `loft`). An empty field is `null`; a field a tick left out is absent. Times carry their offset, to the tick; distances are in metres, velocities in metres a minute and amounts in the currency's smallest unit, whatever is shown; a fixed choice is its stored code; field names are fixed. A CSV file is for people: in the units and words shown, the app's own time, and a plain number such as `-26.2041` stays a number.
- **Import** takes up to 20 JSON files at once, chosen or dropped (50 MB each), and refuses, with why: a file that isn't JSON, isn't from PigeonRacers or comes from a newer format; **format 1**, from the test versions before format 2, which named records only by their words ("export it again"); one whose records don't match their `sha256` (damaged, or changed after it was exported); a bare list exported before files carried this header; a report (Progeny, Season reports, a log); and a club's list, which belongs on the club's server (L-16). A list in a file that this version doesn't know is named in the summary.
- **Where each record goes:** lists are imported in the order they depend on each other (lofts, your clock models, clocks, stations, ring batches, birds, transfers, certificates, breeder evaluations, a bird's earlier history, treatments, pairs, rounds, eggs, teams, races, race weather, prize tiers, clock variations, results, loft flights, the birds noted on them, team birds, money, reminders, settings, lists). Clock variations come before results, so each result's speed is worked out with its clock's variation, and the race's own zone and night hours, as it is saved; one that comes out different from the file's is named. A bird's sire and dam are set once every bird is in, and a bird is archived last, on the day the file gives, so its history can come in first. **References are found by their id**, in the files or here, else by the words beside it: a bird by its ring (by its name only in a file without ids, as another computer's name may be another bird's here), a station, loft or clock by its name, a race by its day and title, a team by its name and season exactly, a round by its pair (its cock, hen and the day they were paired) and number. A link the record can do without (a result's team or clock, a money entry's bird, race, transfer, treatment or ring batch, a toss's team, a race's club) that isn't here leaves it empty, and the summary says so; a link it can't do without refuses the record, saying whether the linked record is in the Bin.
- **Lofts without their position** (left out unless ticked): before the lofts, the person is asked once for the position of each that isn't here; a loft given one comes in with its birds and clocks, one without is left out.
- **The birds a new owner is given** (owner's decision, 16 Nov 2026), when a file for a new owner brings birds that aren't here: into this computer's only loft; with several, the person is asked once which (or none); with none, or nobody to ask, without a loft. Each way is said in the summary. Ancestors and birds already here never move.
- **Rules:** every record is saved through its own service, so the rules are the forms' rules; a record that breaks one, or holds a value the app can't take, is left out and listed with the reason, and the import goes on. Unusual but possible things (the forms' warnings) are accepted, as they were when the record was first saved. A file's id never takes over another record (a built-in clock model, a club's reminder); imported clock models are always your own.
- **Never twice:** a record already here is found by its **id**, else by its natural key (a bird by its ring number, a race by its day and title, a result by its race and bird…), one to one; a ringless bird by its id only. A record in the Bin is never added again: the summary says to restore it. If the file holds it the same, it is counted as already here. If not, the person sees the fields that differ, and when each was last changed, and chooses **Keep**, **Use imported** or **Keep the newer**, with a tick to do the same for the rest of that list. Only the fields that differ are changed: an empty one in the file empties it here, and one the file doesn't hold (a tick left it out) is never touched. An archived bird is never asked about, changed or unarchived by a file. Two identical rows in one file are two records (two bags of feed bought the same day); the same record in two files is one. **Import adds and changes; it never deletes**, and a value deleted or renamed under Settings, Variables isn't brought back.
- **First:** a backup ("before import"), so Settings, Backups can take the records back. If the import stops on a real fault (a full disk), the backup is put back at once and the app restarts on it; if the app closed part way, Home offers that backup at the next start (owner's review, H4).
- **Quick:** each record is its own save, and a save waits for the disk (about 4 ms). Until an import ends, its saves don't wait (`PRAGMA synchronous = NORMAL` on the connections to that database: in WAL mode the file can't be damaged by it, and a power cut can lose only the last records, which importing the file again adds). The end writes everything to the disk and puts the connections back. A big loft's file comes in in about half the time; a record typed in waits for the disk as before.
- **Checked like the forms:** a certificate keeps the pedigree it was issued with, which must be one this app can read; a setting must be one of the person's own choices, with a value its page could save, so a file can't set anything else (L-16).
- **A file for a bird's new owner** (kind `handover`) is read as the lists it holds, as an export of everything is (see **Handing a bird over**).
- **Not in the files** (a backup has them): photos. Reminders other than your own are made again from the records.

### Reminders on the computer and by email

Reminders are always under the bell. Two more ways bring them to the user's attention:

- **A notification on the computer.** While the app is open, each reminder not done pops up as a Windows notification a set time before it is due: 10 minutes unless changed in **Settings → Notifications** (Off, or 5, 10, 15, 30 or 60 minutes). Each one shows once; one more than a minute late isn't shown, because the bell has it. Windows' own notifications are used through the Windows API the app's target already includes, so nothing is installed. The Mac, iOS and Android apps will use their own systems' notifications.
- **An email from the club server** (owner's decision, 5 November 2026). The app has no mail account of its own. A member signed in to a club can have that club's server email them before each reminder is due, so everyone in a club benefits, even with the app closed:
  - **Asked once.** After the first sign-in to a club, the app asks whether that server may email the member their reminders. Nothing goes to the server until they say yes. The answer can be changed at any time in **Settings → Notifications**, which also picks the server when they belong to clubs on more than one. Only one server emails them.
  - **What goes:** the reminders not done that are due in the next 30 days, from the records (treatments, hatching, races) and the member's own, at most 200, soonest first. Each one is only its words, its area (such as Health or Races), its time written in the computer's own time, and its time in UTC. The Bin's own notices stay on the computer. Never loft location, money, notes or other records.
  - **When it goes:** whenever the list changes (a reminder saved, done or cleared) and with the connection check every 5 minutes, while signed in to that server. Only a changed list is sent, and it replaces what this computer sent before. A random number the app makes once (`Reminders.DeviceId`) keeps each computer's list apart on the server.
  - **Saying no,** or picking another server, makes the old server forget what this computer sent, at once, or at the next sign-in there if the member is signed out.
  - **The server** emails each one shortly before it is due (20 minutes unless its admins change it), puts reminders due together into one email, and removes them 2 days after they were due (see the club server design, **Members' reminders**).
- **Upgrading from a version that emailed by itself:** at start-up the app removes the old `Email.*` settings and the mail password from Windows' protected storage.

### 20. AppSettings (`AppSettings`)

**Not soft-deletable.** Configuration, not records.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `Key` | `TEXT` | **Unique** | No | Dotted name. |
| `Value` | `TEXT` | | Yes | Read through a typed options class that validates it, with a safe default if a value is missing or invalid. |

**Known keys:**
- **Units:** `Units.Distance` (`Kilometers`/`Miles`), `Units.Velocity` (`MetersPerMinute`/`YardsPerMinute`), `Units.Temperature`, `Units.WindSpeed`, `Units.Coefficient` (`Per100`/`Per1000`; a club's own pages show the club's choice).
- **Money:** `Money.DefaultCurrency` (`GBP`).
- **Bin and backups:** `Bin.RetentionDays` (`60`), `Backup.Folder`, `Backup.KeepCount` (`10`), `Backup.LastSucceededAtUtc`, `Backup.LastFailed` (when and why the last backup failed, until one works), `Purge.LastRunAtUtc`.
- **Schema changes:** `Recalc.LastRunAtUtc` and `App.HighestVersionSeen` (see **Changing the schema safely**).
- **Clock catalogue:** `Catalog.ClockModelsVersion` (see **Clock catalogue**).
- **Updates** (`PigeonRacers_Domain_Plan.md`, **App updates**): `Updates.Automatic` (on unless `false`), `Updates.LastChecked`, `Updates.NewestFeed` (the newest feed time seen, so an older feed is refused), `Updates.LastRun` (the version that ran last), `Updates.History` (JSON: the last 20 changes of version on this computer, newest first, each with the notes of the version it went to), `Updates.Notes` (JSON: the notes of the version being installed, shown once it runs) and `Updates.BackupFor` (the version last backed up for before installing, and that backup's folder, so it is made once). None goes in an export.
- **Reminders:** `Reminders.NotifyMinutesBefore` (`10`; `0` is off), `Reminders.EmailServer` (the club server that emails them; none until the member says yes), `Reminders.EmailAsked`, `Reminders.DeviceId` and `Reminders.EmailForgetOn` (servers still to forget this computer's list) (see **Reminders on the computer and by email**).

- **List or Calendar** (owner's request, 8 Dec 2026): `View.Tossing`, `View.Planned`, `View.LoftFlying`, `View.Health`, `View.Money`, `View.Races`, `View.Distribution`: `Calendar` shows that list as a month calendar, anything else (or no row) as the list. This computer's own: not in `AppSettingsStore.Portable`, so no export or import carries them (a backup holds them). The month a calendar was left on is kept in memory only, never stored.
- **Cards or List** (22 Dec 2026, decided for William while he was away): `View.Birds`, `View.ArchivedBirds`, `View.PublicClubs`: `Cards` shows Bird Data, Archived birds or Public's Find a club as cards (the first 48, then **Show more**), anything else (or no row) as the list. This computer's own, as the calendar keys are.
- **A CSV's separator** (21 Dec 2026, decided for William while he was away; C/F10): `Export.CsvSeparator`, the last choice of **Separate values with**, one part (`CsvSeparator`) in the Export popup and on Tools, Export's race records (A6): `Semicolon` separates a CSV's values with ";" (a value holding one is quoted, and a part after a comma that starts as a formula gets the guard's `'`, S-68), anything else (or no row) with a comma, as before. This computer's own, as the calendar keys are.

Why key/value: a handful of rarely-changed values, and adding a setting should not need a schema migration. Secrets never go here (see **Security and privacy**).

### 21. ClockModels (`ClockModels`)

The catalogue of ETS clock makes and models. **Not soft-deletable**: it is reference data.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | Built-in rows use fixed IDs, the same on every install. |
| `Brand` | `TEXT` `COLLATE NOCASE` | Unique with `Model` | No | `Benzing`, `TauRIS`, `Bricon`, `Unikon`, `Mega`, `Tipes`, `Vizion`, or a brand the user adds. |
| `Model` | `TEXT` `COLLATE NOCASE` | Unique with `Brand` | No | For example `M3`, `World Clock`, `Speedy`. |
| `Maker` | `TEXT` | | Yes | The company behind the brand, for example Gantner (Benzing). |
| `DeviceKind` | `TEXT` | | No, default `LoftClock` | `LoftClock` (in the fancier's loft) / `ClubUnit` (the club's basketing and reading unit). |
| `Status` | `TEXT` | | No, default `Current` | `Current` / `Discontinued`. Discontinued models stay, because people still race with them. |
| `ConnectionType` | `TEXT` | | No, default `UsbSerial` | `UsbSerial` (a USB cable that appears as a COM port, the usual case) / `Usb` / `Bluetooth` / `Unknown`. |
| `UsbVendorId` | `TEXT` | | Yes | Four hex digits, for example `0403`. Filled in only when the maker's own USB ID is known (see **Clock detection**). |
| `UsbProductId` | `TEXT` | | Yes | Four hex digits. Always set together with `UsbVendorId`. |
| `DeviceNameHint` | `TEXT` | | Yes | Text Windows shows for the device, used to suggest a match. |
| `Origin` | `TEXT` | | No | `BuiltIn` (ships with the app), `Local` (added by the user) or `Club` (later, pulled from a connected club, like picker values). |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:*
  - Unique `(Brand, Model)`, case-insensitive.
  - `CHECK ((UsbVendorId IS NULL AND UsbProductId IS NULL) OR (UsbVendorId IS NOT NULL AND UsbProductId IS NOT NULL))`.
  - `CHECK (UsbVendorId IS NULL OR length(UsbVendorId) = 4)` and `CHECK (UsbProductId IS NULL OR length(UsbProductId) = 4)`.
- *App blocks:* editing or deleting `BuiltIn` rows. Deleting a `Local` model that one of your clocks uses ("Your 'Spare clock' is this model").

#### Clock catalogue

**Built-in catalogue plus your own additions, with the club's list later.** This answers "should the clock list be fixed, or can users add to it?":
- **Built-in:** the app ships the models below. New or corrected models arrive with app updates, so nobody types them in.
- **Your own additions:** any brand or model that's missing (a new release, a regional model, an old clock) can be added in **Settings → Clocks**. It is stored as `Origin = Local` and kept private to your computer.
- **Your club's list (later):** a club can publish the models its federation accepts, pulled like picker values.

**Updates:** at start-up the app compares its catalogue version with `AppSettings` `Catalog.ClockModelsVersion`. If it is newer, it adds new built-in rows and refreshes existing ones. Your own additions are never touched.

**Built-in catalogue (November 2026).** Compiled from makers' sites, dealers and the FCI's list of approved companies. Model details should be confirmed with each maker before launch.

| Brand (maker) | Loft clocks | Club units | Notes |
|---|---|---|---|
| **Benzing** (Gantner) | M3, M2, Express G2+, Express G2. Discontinued: M1 (2024), ATIS TOP (replaced 2004) | Benzing club system | Benzing Live Smart Hub is an add-on for live arrivals, not a clock. PideXX is its PC software. |
| **TauRIS** (Rüter) | World Clock, Compakt XL. Discontinued: Compakt+, TauRIS 2000 | TauRIS club system | TauRIS Derby is PC software, not a clock. |
| **Bricon** (Avance Technology / iPigeon) | Speedy | Club-Master | — |
| **Unikon** (Deister) | Champ+, Champ. Discontinued: Solo | — | Club Manager is PC software. |
| **Mega** (Deil Electronics) | Mega Live, Mega Black, Mega 3000 CE+, Mega 3000 CE, Mega Star | Mega base station | Mega Black has a mini-USB port. |
| **Tipes** (Motz) | MC2100 | — | The only model confirmed so far. |
| **Vizion** (Polmark) | — | — | On the FCI list. Model names still to be collected. |

- **In use by you now:** Benzing, TauRIS and Unikon. These are tested first (see `PROJECT_BRIEF.md`, **What's next**). The other brands are listed so that every FCI-approved system is covered.
- **Not in the list:** TOPigeon (its v6 and v7 timers were never submitted for FCI approval) and Interfly/Victory (no longer sold). Users can still add them as their own models.

### 22. Clocks (`Clocks`)

The clocks **you** own.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `ClockModelId` | `TEXT` (GUID) | **FK → ClockModels.Id** (blocking reference) | No | |
| `Name` | `TEXT` | | No | For example "Loft clock" or "Spare clock". |
| `SerialNumber` | `TEXT` | Partial unique with `ClockModelId` | Yes | Printed on the clock. Federations often record it. |
| `LoftId` | `TEXT` (GUID) | **FK → Lofts.Id** (optional link) | Yes | |
| `IsDefault` | `INTEGER` (bool) | Partial unique | No, default `false` | The clock new race entries use. One default at most. |
| `DeviceInstanceId` | `TEXT` | Partial unique | Yes | Windows' ID for the USB device, remembered the first time it connects, so the same clock is recognised next time. |
| `LastPortName` | `TEXT` | | Yes | For example `COM4`. For information only, because Windows can change it. |
| `LastConnectedAtUtc` | `TEXT` (DateTime) | | Yes | |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* unique `IsDefault WHERE IsDeleted = 0 AND IsDefault = 1`, unique `(ClockModelId, SerialNumber) WHERE IsDeleted = 0 AND SerialNumber IS NOT NULL`, and unique `DeviceInstanceId WHERE IsDeleted = 0 AND DeviceInstanceId IS NOT NULL`.
- *Bin:* a clock can be binned at any time. Race entries keep their arrival times, and their `ClockId` link is cleared at purge.

#### Clock detection (plug and play)

**What it does:** notices when a clock is plugged in and works out which of your clocks, or which model, it is. **It never reads from, writes to or sends anything to the clock.** It only looks at what Windows reports about connected devices, so it can't disturb or change official clock data.

**How it works:**
1. **Watch for devices.** The app listens for devices being connected and removed, with Windows device notifications through `System.Management`, a Microsoft package. It lists COM ports with `System.IO.Ports` (also Microsoft).
2. **Read what Windows knows** about each new device: USB vendor and product ID, product name, COM port and device instance ID.
3. **Match, most certain first:**
   - **A clock you've used before:** the device instance ID matches one of your `Clocks`. "Your Benzing M3 'Loft clock' is connected on COM4."
   - **A known model:** the USB ID or name matches the catalogue. "This looks like a TauRIS World Clock. Add it as one of your clocks?"
   - **A general USB-serial cable**, which most clocks use, so Windows can't tell the brand: "A device was connected on COM5. Is it one of your clocks?" The user picks from their clocks or the catalogue, and the answer is remembered through `DeviceInstanceId`, so the next connection is recognised straight away.
   - **Anything else** is ignored, unless the user picks it.
4. **Manual option, always available:** **Settings → Clocks → Add clock**. Pick the brand, then the model (or "Other…" to add a model), then enter a name and serial number. Choosing a COM port is optional.

**Honest limits:**
- **Recognising the brand automatically is often impossible at first.** Most clocks use general USB-to-serial cables (makers ship them with a driver CD), so Windows only sees "USB serial device". After the user identifies the clock once, it is recognised every time.
- **Makers don't publish their USB IDs.** The catalogue starts without them and they are added as real clocks are tested; nothing above depends on them.
- **Reading race times off the clock is a separate job:**
  - **It needs each maker's data format.** Official results also require a system approved by the FCI **and** the national federation, which is why the makers' own club software does the official reading today.
  - **For now:** race times come in by **importing the export file from the maker's software**, or by typing them in.
  - **Direct reading** is an open decision that needs each maker's cooperation.
- **Drivers:** the app doesn't install them; the maker's driver must be installed.
- **Later on other devices:** Android can see USB devices, but iPhones and iPads can't connect to these clocks over USB.

---

### 23. ClockVariations (`ClockVariations`)

One of your clocks in one race: when it was set against the club's master clock and when it was struck, for race rules that correct for clock variation. Optional: with no row, arrivals stand as clocked.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `RaceId` | `TEXT` (GUID) | **FK → Races.Id** (owned) | No | |
| `ClockId` | `TEXT` (GUID) | **FK → Clocks.Id** (optional link) | Yes | Cleared if the clock is purged; its arrivals are then no longer corrected. |
| `SetAtUtc` | `TEXT` (DateTime, UTC) | | No | When the clock was set, by the master clock. |
| `SetErrorSeconds` | `REAL` | | No | Seconds ahead of the master clock when set (minus when behind). Usually 0. |
| `StruckAtUtc` | `TEXT` (DateTime, UTC) | | No | When it was struck after the race, by the master clock. |
| `StruckErrorSeconds` | `REAL` | | No | Seconds ahead when struck (minus when behind). |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* `CHECK (StruckAtUtc > SetAtUtc)`, both errors within an hour either way, and unique `(RaceId, ClockId) WHERE IsDeleted = 0 AND ClockId IS NOT NULL`.
- *The correction:* the error is taken to grow evenly from setting to striking, so an arrival is put back by `SetErrorSeconds + (StruckErrorSeconds − SetErrorSeconds) × (arrival − SetAtUtc) ÷ (StruckAtUtc − SetAtUtc)`. `RaceEntries.ArrivalAtUtc` stays as the clock showed it.
- *App warns:* a clock that gained or lost more than 5 minutes, and arrivals outside the time from setting to striking.
- *What you see:* the race page's **Clocks** section lists every clock that recorded an arrival, with its count and variation, and shows the corrected arrival beside the time the clock showed.
- *Bin:* goes with its race. Binning or restoring a row corrects the race's speeds straight away.

### 24. PigeonHistory (`PigeonHistory`)

A bird's races and pairings from before it came to you, as its earlier owner's file gave them (owner's decision, 12 November 2026; see **Handing a bird over**). Read-only, and never counted in your own races, season reports or breeding.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (owned) | No | |
| `Kind` | `TEXT` | | No | `Race` / `Breeding` / `Other`. |
| `EventDate` | `TEXT` (Date) | | No | The race day, or the day it was paired. |
| `Title` | `TEXT` | | No | The race's name, or "Paired with" and the mate. 200 characters at most. |
| `DistanceMeters` | `REAL` | | Yes | Races only. |
| `Position` | `INTEGER` | | Yes | Races only, from 1. |
| `BirdsInRace` | `INTEGER` | | Yes | Races only. |
| `VelocityMpm` | `REAL` | | Yes | Races only, metres per minute. |
| `Details` | `TEXT` | | Yes | How the race went, or the pairing's season and young, as words. |

- *Database enforces:* `CHECK (Position IS NULL OR Position >= 1)` and no negative distance, birds in race or velocity. Index `(PigeonId, EventDate)`.
- *App:* a line only ever comes from a file, so it is checked as anything from outside is (its kind, lengths and numbers; its bird here and not archived) and shown as text only (L-16, L-17): on the bird's page, **Races before it came to you** and **Pairings before it came to you**, and on its Archived page under Races and Breeding.
- *Passed on:* in the next file for a new owner, with the bird's own races and pairings; and in Export, Everything, and back in with Import.
- *Bin:* goes with its bird.

---

### 25. LoftFlights (`LoftFlights`) and 26. LoftFlightBirds (`LoftFlightBirds`)

Flying round the loft, and only the birds worth a note on a flight. Their columns, rules, the Bin and the settings are in `PigeonRacers_Training_Design.md` (**Local database: new tables**), which decides them.

- *Database enforces:* `CHECK (DurationMinutes BETWEEN 1 AND 1440)`, `CHECK (BirdsOut IS NULL OR BirdsOut >= 1)`, unique `(LoftFlightId, PigeonId) WHERE IsDeleted = 0`.
- *Bin:* a loft flight takes its notes; a bird takes its notes. Purge order: `LoftFlightBirds` before `LoftFlights`, `LoftFlights` before `Races`, `Teams` and `Pigeons`.
- *Passed on:* in Export, Everything (`loftFlights`, `loftFlightBirds`), and back in with Import. Never to a club server (L-46).

---

## Calculated values

### Stored calculations, and what triggers a recalculation

| Column | Calculated from | Recalculate when |
|---|---|---|
| `Eggs.ExpectedHatchDate` | `LaidDate + 18 days` | `LaidDate` changes |
| `RaceEntries.VelocityMpm` | `DistanceMeters ÷ minutes(corrected arrival − LiberationAtUtc − night hours)`. The arrival is corrected only when its clock has a `ClockVariations` row; the night hours count only when the race has them. | any of these changes |
| `RaceEntries.RaceCoefficient` | `Position ÷ TotalBirdsInRace` | either changes |
| `Races.DistanceMeters` | Geodesic distance on the WGS-84 ellipsoid (Vincenty's formula) from station to loft. Not a great-circle formula: that assumes a sphere and can be off by up to about 0.5%. | Suggested when the race is created. If coordinates change later, the app **asks**. |
| `RaceWeather.WindCondition` | Flight bearing compared with wind direction | Suggested when wind is entered. The user's choice wins. |

### Worked out every time, never stored

- Whether a pair is still active (`UnpairedDate IS NULL`).
- Batch quantity and free rings.
- Total prizes paid (`SUM`).
- Pedigree and progeny.
- A bird's age, "On loan", and whether a bird is in the loft (from `Status`).
- The Bin countdown.

### Worked examples

- **Velocity:** a 300 km race (`DistanceMeters = 300000`), liberated 07:00:00 UTC, arrival 10:20:00 UTC. Flying time is 200 minutes, so velocity is **1,500 m/min**, shown as **1,640.42 yd/min** (1,500 ÷ 0.9144). Seconds count as fractions of a minute.
- **Coefficient:** 12th of 400 birds gives 12 ÷ 400 = **0.03**, shown as **3.00** per 100 birds.
- **Night hours:** a race liberated 06:00 and clocked 07:00 the next day is 25 hours; with the night 22:00 to 05:00 not counting, the bird flew **18 hours**. Each night between liberation and arrival counts, in the race's own time zone, so the night the clocks go forward is an hour shorter. A bird clocked during the night gets no flying time for it, the same as one clocked when the night ends.
- **Clock variation:** a clock set 10 hours before liberation and struck 10 hours after it, 20 seconds ahead, gained 20 seconds in 20 hours. A bird it clocked 200 minutes after liberation is 13 h 20 min into those 20 hours, so its arrival is put back **13.33 seconds**.

### Linking the race log to club races

**Add to my race records**, on a club race's page, copies the race and your own birds in it into your own races, so they show on each bird's record:

- Birds are matched by the app's own bird id, then by ring number. A bird that isn't in your records is left out, and you are told which.
- The station is found by name, or added with the club's coordinates. `TotalBirdsInRace` and each `Position` come from the club's own sheet.
- Doing it again updates the same race and entries (`Races.ClubRaceId`). The club's figures win for what came from the club; your own notes, prizes and weather stay.
- A race in the Bin is restored first, never added twice.

---

## Security and privacy

**What this protects against:** a shared or stolen computer, damaged or crafted import files, user-typed text being treated as code inside the app's web view, and losing years of records.

### What counts as personal data

| Data | Where | Treatment |
|---|---|---|
| Home location | `Lofts.Latitude/Longitude/Address` | Excluded from every export unless the user opts in. |
| Other people's names | `Transfers.CounterpartyName/Club`, `MedicationRecords.VeterinarianName` | Excluded from exports by default. |
| Money | `FinanceEntries` | Never in pedigree exports. |
| Photos | `photos/` folder | Copied in, so they go with backups. |
| Free-text notes | every `Notes` column | Private by default in exports. |

### Rules

1. **Data at rest.** The database and photos live in the user's own app-data folder, protected by the operating-system account. Full-disk encryption (BitLocker) is the recommended protection. Encrypting the SQLite file itself (SQLCipher) is an open decision.
2. **No SQL built from text.** All queries go through EF Core parameters. Raw SQL uses `FromSql`/`ExecuteSql` with interpolated parameters, and never `FromSqlRaw` with joined-together strings.
3. **Length limits.** SQLite doesn't enforce `[MaxLength]`, so the app validates lengths (for example names ≤ 100 and notes ≤ 4,000 characters). Imports go through the same validation.
4. **Showing user text.** Razor encodes text by default. Never wrap user or imported text in `MarkupString`. Pedigree print and HTML export encode every field.
5. **Photos.** Copy the picked file into `photos/` under a generated GUID name.
   - Check that it really is an image by decoding it; don't trust the extension.
   - Cap the size (for example 10 MB).
   - Store only the relative path.

   A stored path can then never point outside the app folder, and photos survive the original file being moved.
6. **Exports and imports.** Exports use the allow-list above. Imports are parsed as data (JSON), validated like user input, and never executed.
7. **Logs** contain record kinds, ring numbers, field names and error details, never people's names, coordinates, notes or amounts (see **Logs**).
8. **Purge** is permanent and is announced 7 days ahead (see the Bin section).
9. **Future accounts.** When `OwnerUserId` is used, the owner filter must be added **alongside** the soft-delete filter (see **Implementation notes**). The server must never trust an `OwnerUserId` sent by a device.
10. **Reminder emails.** The app keeps no mail account or password. Only with the member's yes, and only to the one club server they chose, does it send each upcoming reminder's words, area and time, never loft location, money or notes (see **Reminders on the computer and by email**).
11. **Clocks.** Detection only reads what Windows reports about connected devices. It never sends anything to a clock (see **Clock detection**).

A full, tickable list for the app and the server is in `PigeonRacers_Security_Checklist.md`.

---

## Reliability: backups and crash safety

- **Write-ahead logging:** set `PRAGMA journal_mode = WAL` once. It survives crashes and lets reads and writes overlap.
- **Automatic backup** once a day, when the app starts or while it stays open (it looks every hour and when Windows wakes, never twice in a day and never while another backup or a restore runs; one that fails, such as a USB drive not back yet after waking, is tried at the next hours, four tries in all, then the next day or on waking), and **always before a schema migration**: when that backup fails, the migration doesn't run. Windows' own box says what failed, that the records weren't changed and where backups go, and offers **Yes** (try again), **No** (choose another folder, then try again) or **Cancel** (close the app); there is no "carry on without it" (L-07; 22 Dec 2026, decided for William while he was away), unless only the records' own check failed (below): then the box says so plainly and offers **Yes** (go on with the records as they are: the update goes ahead), **No** (restore the newest backup that passes, by its date, saying that what was entered after it is lost; only when there is one) and **Cancel** (close), never a forced restore (A6, the coordinator, 22 Dec 2026).
  - **A backup that fails** is remembered in plain words (`AppSettings` key `Backup.LastFailed`, this computer's own) until one works: Home shows a warning and the bell a line with no Done, each pointing to Settings, Backups. Settings, Backups has **Backup folder** (**Change folder** checks the chosen folder, makes it if missing and writes to it, refuses one inside the app's own data folder, then makes a backup there at once; if that fails the folder stays as it was) and **How many to keep** (1 to 100). Both are also kept beside the records file (`backup-settings.txt`, as the import marker is), read when the records can't be, so a damaged file's repair at start-up looks where the backups are; a restore leaves both as this computer has them. A backup is made under a working name (`pigeonracers-making-…`) and named only when whole and checked: its copy of the records passes the check a restore runs (below) and every photo is there with its size as it is when its copy ends (one saved meanwhile is copied once more, then compared); one that fails is a failed backup, said as above (the "before restore" copy of damaged records, below, is kept whatever the check says). When the records themselves fail the check, their copy is kept as it is in one folder, `pigeonracers-unchecked`, replaced by the next such copy and removed when a backup passes, so the newest records always have a copy; one made before an update is kept apart in `pigeonracers-unchecked-before-update`, the update's only way back (L-07): a later day's such copy never replaces it and a backup passing never removes it, only a later update's such copy replaces it (A7). When an old copy can't be removed (a file of it open in another program, a synced folder holding it), the new one goes beside it, named with its date and time, and goes when the others do (A7). None is ever listed, counted, pruned, offered or restored from by itself, and the failed backup's words, and the start-up dialog, say which folder the copy is in and that Restore is in Settings, Backups (A6). A folder still under a working name is never listed or restored from, and goes when a backup starts once it is an hour old (the folder may be shared, and another copy of the app may be making one in it); a folder named like a backup with an impossible date or number is no backup, skipped and never touched (A6). With no backup yet, it warns only once one was tried and didn't work (22 Dec 2026, review).
  - Use SQLite's online backup (`SqliteConnection.BackupDatabase`) or `VACUUM INTO 'file'`. **Never copy the `.db` file directly**: in WAL mode recent changes may still be in the `-wal` file.
  - The one exception: just before a restore, if the current records are damaged and SQLite can't copy them, the file and its `-wal` are kept as they are in the "before restore" backup. A restore then goes ahead and nothing is thrown away (L-07, L-09).
  - Backups go to `Documents\PigeonRacers\Backups`, outside the app's folder, so uninstalling never removes them.
  - Keep the last `Backup.KeepCount` copies (10 unless changed), each with the photo folder, and of the older ones the newest of each of the 8 calendar weeks (Monday to Sunday, by the backup's own date) before this week; a week with no backup keeps none, and a restore's own backup stays. Run only after a new backup passed its check; when the number to keep can't be read, none is removed. Settings, Backups says "PigeonRacers keeps the newest 10 backups, and one a week for the 8 weeks before those." (with the number chosen), tags those **Weekly** and shows the backups' count and total size.
- **Restore** from Settings: close all connections, check the chosen file, take a backup of the current database, swap the files and restart. The check, in this order: the file holds plain tables and indexes only (the app's records have nothing else, so a trigger, a view or a virtual table means the file was changed by something else, and SQLite's known faults with a file made to harm are in those; asked before anything reads the tables themselves); `PRAGMA integrity_check`; and it is a PigeonRacers database (its first migration is there). A restore never removes the backup it is restoring from to make room for the one made before it. Test restore regularly. A backup that has never been restored hasn't been proven to work.
- **A damaged file at start-up** (owner's decision, 12 Nov 2026): when the records can't be opened because the file itself is damaged (SQLite's "corrupt" or "not a database"; a locked file isn't), the app offers to restore the newest backup that passes the check above, passing over a damaged one and saying when it was made. **Yes** keeps the damaged file in a "before restore" backup, restores and starts again; **No** closes without changing anything. Settings, Backups can't be reached until the records open, which is why it is offered here (L-09).
  - **Each backup can be downloaded** (owner's request, 11 Nov 2026): **Download**, beside **Restore** in Settings, Backups, saves the backup's folder (database and photos) as one zip, to keep away from the computer. **Restore from a file** takes a backup's `pigeonracers.db` or such a zip. A zip is restored only if it holds the database and nothing but photos beside it, under the names the app gives them and each once, isn't far bigger than any loft's backup (8 GB, 200,000 files), and can't unpack outside its own folder; it is unpacked into the app's folder, restored as any backup is, and the unpacked copy is removed (L-09, L-16).
  - **A restore is remembered and shown** (owner's request, 11 Nov 2026): the restored records remember it (`AppSettings` key `Backup.LastRestore`: when, from which backup or file, and the Windows account) (L-37). Settings, Backups shows the last restore; Home says so for 7 days, and where the records from before it are (the backup made just before the restore).
  - What this computer has already announced stays announced: how far it has read each club server's bulletin board (`AppSettings` keys `Bulletin.SeenUntil.{server}`) keeps the later of the replaced and the restored value, so posts already seen don't come back as new and pop up again (owner's report, 11 Nov 2026). The records, reminders included, go back to the backup.
- **Friendly touch:** Settings shows "Last backup: today 08:14", and a warning if no backup has succeeded for 7 days, or none ever has.
- **An unexpected error** (22 Dec 2026, decided for William while he was away): one net around every page (Blazor's error boundary in the frame) shows what happened, that the records are safe, the error log's reference, and Reload this page or Go to Home. At start-up, a failure nothing else handles is said in Windows' own box, with where the records and backups are and that the version before can be installed over this one. **One copy at a time per data folder:** a second start on the same folder brings the first window forward and ends.
- **Health check** (owner's request, 12 Nov 2026), Settings, Tools, **Health check**, run when it is opened or asked again:
  - **What it looks at:** the records file (SQLite's `integrity_check` and `foreign_key_check`, its size and the room records removed for good left, updates waiting); backups (the last one, and whether their folder can be written to); the app (its version, the folder the records are kept in and the space left on its disk, problems in the last week, birds' photos missing or no bird's, settings holding a value their page couldn't save); the network (connected or not, and each club server this computer is connected to, and no other address); USB (whether clocks are watched for, and what is connected).
  - **What it says:** Good, Note, Attention or Problem, in words with an icon, with the details to open.
  - **Try to fix,** only where a fix is safe: restore the newest sound backup (the damaged file kept first, as at start-up), write the log into the file, compact it, back up now, start again for waiting updates, clear a missing photo from its bird, remove photo files no bird has, put a setting back to its usual value, look for clocks again. Each fix that writes makes a backup first (`BackupReason` "before a repair"), and none removes a record (L-07).
  - **Otherwise** it says what is wrong, and **Copy the report** copies everything, cleaned as the logs are (L-37).
- **Factory reset** (owner's request, 12 Nov 2026), Settings, Tools, **Factory reset**: the last resort, PigeonRacers as a clean install.
  - **First** it asks: "You are about to factory reset this machine", **Yes** or **No**. A race day on this computer holding arrivals its club hasn't had yet is named.
  - **Then a backup** is made, even over damaged records ("before factory reset"). The person saves it as a zip outside PigeonRacers' own folder (the backups folder will do); the app reads the zip back and checks its records file's SHA-256. Only then can **Factory reset** be pressed.
  - **The reset** signs out of every club server, leaves a note in the app's folder (`factory-reset.json`) and starts PigeonRacers again. At the next start, before anything opens the records, the saved zip is checked again; if it is gone or changed, nothing is removed. Then it removes only what PigeonRacers keeps, by name: the records file and its companions (`-wal`, `-shm`, `-journal`), a restore's working files, the certificates' PDFs, stored photos, the clubs' logos it keeps (`club-logos`), its logs, the saved club sign-ins and the web view's cache and profile (L-09, L-27).
  - **The backups stay** (owner's decision, 12 Nov 2026), and so does anything else in the folder. Settings, Backups, **Restore from a file** brings the saved zip back.

---

## Implementation notes (EF Core)

- **Query filters:** use EF Core 10 named filters. The soft-delete filter and, later, the owner filter (`OwnerUserId == currentUser`) then sit side by side, and the Bin screen can switch off only the soft-delete filter. Before EF Core 10 a second `HasQueryFilter` call silently replaced the first.
- **DbContext in Blazor:** components live a long time and a `DbContext` is not thread-safe. Use `IDbContextFactory<T>` and one short-lived context per operation.
- **Check constraints:** `ToTable(t => t.HasCheckConstraint("CK_Eggs_HatchedPigeon", "PigeonId IS NULL OR Outcome = 'Hatched'"))`.
- **Partial unique indexes:** `HasIndex(e => new { e.RaceId, e.PigeonId }).IsUnique().HasFilter("IsDeleted = 0")`.
- **Case-insensitive text:** `Property(p => p.RingNumber).UseCollation("NOCASE")`, plus normalising in the app. NOCASE only folds the ASCII letters A–Z.
- **Bulk operations:** `ExecuteDeleteAsync`/`ExecuteUpdateAsync` skip change tracking and interceptors, so set `UpdatedAtUtc` explicitly in bulk updates.
- **Enums:** `HasConversion<string>()`, storing the codes listed in each table.
- **Built-in reference data:** the clock catalogue is seeded with fixed IDs from a versioned list in code. It is refreshed at start-up (see **Clock catalogue**), not through migrations, so adding a model never needs a schema change.

---

## Changing the schema safely

**Goal: every version of the app can always open and fully use any PigeonRacers database, older or newer.** There is no read-only mode and no lock-out. This comes from one rule: **the local database only ever grows.**

1. **Every change is an EF Core migration** kept in source control. A migration that has shipped is never edited or deleted.
2. **On start-up the app takes a backup** (see **Reliability**), then applies any of its migrations the database doesn't have yet. Running them at start-up is safe here because exactly one app uses the file.
3. **Allowed changes**, which an older app can live with while reading and writing normally:
   - New tables.
   - New columns that are nullable or have a database default (`HasDefaultValue`/`HasDefaultValueSql`). A row inserted by an older app, which doesn't know the column, is then still valid.
   - New indexes, as long as nothing an older app writes can break them.
   - New values in fixed lists. They are stored as strings, so this needs no migration at all.
4. **Never allowed:** renaming or dropping a table or column, changing a column's type or meaning, making an optional column required, or adding a `CHECK` or unique rule that an older app's normal saves could break.
   - **Instead of a rename:** add the new column, copy the data in the same migration, and let new versions use only the new column. **Leave the old column in place for ever**; an unused column costs almost nothing in SQLite.
   - **New rules** that older apps can't know about are enforced in the app, not the database.
5. **Newer versions accept what older versions wrote.**
   - An empty new column means "not set".
   - On start-up, stored calculations (velocity, coefficient, expected hatch date) are recalculated for rows changed since the last run. These are rows whose `UpdatedAtUtc` is later than `AppSettings` `Recalc.LastRunAtUtc`.
6. **Older versions cope with newer data.**
   - EF Core applies only the migrations missing from the database and ignores extra entries in its migration history.
   - Unknown tables and columns are simply not read.
   - Unknown codes are shown as "Other" (or the raw code), never as an error.
   - Settings shows a friendly, non-blocking note: "This data was also used by PigeonRacers 1.6. Update to see all features." The app keeps `App.HighestVersionSeen` in `AppSettings` for this. It is on **Settings, Updates**, **This copy** (from 1.0.4).
   - **Before going back** (owner's request, 13 Nov 2026), the newer version says what the older one won't show: the migrations after the older version's own newest (the release feed's `schema`), in plain words, and that nothing is lost (`PigeonRacers_Domain_Plan.md`, **App updates**).
7. **A build-time test enforces the rule.** It loads every migration through EF Core's `IMigrationsAssembly` and fails the build if a migration's `UpOperations` contains any of these:
   - `DropTableOperation`, `DropColumnOperation`, `RenameTableOperation` or `RenameColumnOperation`.
   - `AlterColumnOperation`.
   - `AddCheckConstraintOperation` on an existing table.
   - An `AddColumnOperation` that is required and has no default.

   Migrations from before the first public release are listed as exceptions.
8. **Keeping users up to date:** the Windows app updates itself (see **App updates** in `PROJECT_BRIEF.md`). Being behind never breaks local use; it only means missing the newest features.
9. **Exports and backups carry a format version**, as `SnapshotJson` and the club backup file do, so files from older versions can still be read.
10. **The device database and the club server database are separate.** They meet only through the versioned API, so a change to one never forces a change to the other.

---

## Open decisions

1. **Sync and deletions.** If sync later needs to know about deletions older than 60 days, add a small deletion log (table name, `Id`, `DeletedAtUtc`) at that point, not before.
2. **Multi-loft:** `MedicationRecords.LoftId` and per-loft distances wait until multi-loft is a real feature.
3. **Fostering:** an optional `FosterPairId` on `Eggs`, if it turns out to matter.
4. **Encrypting the database file** (SQLCipher): optional hardening. It needs a key-management story, and password recovery becomes impossible.
5. **Reading race times directly from clocks:** this needs each maker's data format and a check of federation approval. Until then, import the maker's export file.

---

## Appendix: suggested values (free text)

What each list starts with, stored once as the person's own (see **Settings, Variables**), so each can be changed or deleted.

**Colours:** `Blue Bar` · `Blue Check` · `Silver Bar` · `Silver Check` · `Mealy (Ash-Red Bar)` · `Red Check` · `Recessive Red` · `Recessive Yellow` · `Black (Spread)` · `Grizzle` · `Lavender` · `Indigo` · `Opal` · `Dun` · `Pied` · `White` · `Brown Bar` · `Brown Check` · `Other`

**Strains:** `Janssen` · `Van Loon` · `Jan Aarden` · `Stichelbaut` · `Heremans-Ceusters` · `Vandenabeele` · `Koopman` · `Meulemans` · `Busschaert` · `Vanbruaene` · `Delbar` · `Huyskens-Van Riel` · `Sion` · `Devriendt` · `Grondelaers` · `Hofkens` · `Other / Mixed`

**Treatment types:** `Deworming` · `Canker (Trichomoniasis)` · `Coccidiosis` · `Respiratory Infection` · `Paramyxovirus (PMV) Vaccination` · `Pigeon Pox Vaccination` · `Salmonella / Paratyphoid` · `External Parasite / Mite` · `Vitamin / Supplement` · `Antibiotic` · `Other`

**Finance categories:**
- Income: `Pigeon Sale`, `Race Winnings`, `Stud Fee`, `Other Income`
- Expense: `Feed`, `Medication / Vet`, `Ring Purchase`, `Equipment / Loft Maintenance`, `Race Entry Fees`, `Travel / Transport`, `Membership / Club Fees`, `Pigeon Purchase`, `Other Expense`

---

## Change log

Newest first.

### 2026-12-22 — Batch A7: the copy of records that failed their check (22 Dec 2026, decided by the coordinator while William was away)
- **Backups:** the copy made before an update is kept apart as `pigeonracers-unchecked-before-update`, so the day's failed backup no longer replaces it within the hour; an old copy that can't be removed no longer costs the new one, which goes beside it under its date and time, and the failure said is still the records' own. No table or column changes, no migration.

### 2026-12-22 — Batch A6: what the reviews of A5 found (22 Dec 2026, decided by the coordinator while William was away)
- **Backups:** the coordinator's addition to E/A2 (a backup that fails its check is still a failed backup): when the records themselves fail the check, their copy is kept as it is in `pigeonracers-unchecked` until a backup passes, and before an update the person may go on with the records as they are, restore the newest sound backup, or close. Working folders wait an hour again (a shared folder); a photo is compared as it is when its copy ends; a name like a backup's that can't be one is skipped. Tools, Export's race records CSV offers the same separator choice, through the same part. No table or column changes, no migration.

### 2026-12-22 — Batch A5: backups proved and kept weekly, and what else was decided on 21 Dec (21 Dec 2026, decided for William while he was away)
- **Backups:** a backup counts only once its copy passes the restore's check and every photo is there with its size; leftovers under a working name go when the next backup starts (they waited an hour); besides the newest `Backup.KeepCount`, the newest of each of the 8 weeks before this one is kept (Settings, Backups: the sentence, the **Weekly** tag, the total size). An export's CSV may separate values with a semicolon (`Export.CsvSeparator`, this computer's own setting like a list's view, never exported). No table or column changes, no migration.

### 2026-12-22 — Backups after review (22 Dec 2026, decided for William while he was away)
- **Backups:** the folder and how many to keep also in `backup-settings.txt` beside the records file and kept through a restore; a backup named only when whole; a failed daily backup tried at the next hours (four tries), then the next day; no warning before a backup was due. No table or column changes, no migration.

### 2026-12-22 — Backups that can't be missed, errors explained, one copy per folder (22 Dec 2026, decided for William while he was away)
- **Reliability:** a failed backup before a migration stops the migration (Try again, Choose another folder or close; L-07). A failed backup is kept as `Backup.LastFailed` and said on Home and under the bell until one works; Settings, Backups gains Change folder and How many to keep, and warns when no backup ever worked. The daily backup is also made while the app stays open across days. An unexpected error on a page or at start-up is explained; one copy of the app runs per data folder. One new `AppSettings` key, no table or column changes, no migration.

### 2026-12-22 — Cards or List (22 Dec 2026, decided for William while he was away)
- **AppSettings, Known keys:** `View.Birds`, `View.ArchivedBirds` and `View.PublicClubs`, the choice of List or Cards for Bird Data, Archived birds and Public's Find a club on this computer, never exported. No table or column changes, no migration.

### 2026-12-08 — List or Calendar (owner's request)
- **AppSettings, Known keys:** the seven `View.*` keys, each list's choice of List or Calendar on this computer, never exported. No table or column changes, no migration.

### 2026-12-08 — A fancier's feedback (Rene), and the research (decided by the advisor at William's request)
- **Pigeons.Status:** a new value, `BreedingStock` ("Breeding stock"), in the loft and paired like `Active`, never raced. Borrowed and on loan stay worked out from Distribution's open loans, never stored (Rene asked for them as statuses; a second, stored copy of a loan could disagree with it). `StandIn` is no longer offered in the status list. No table or column changes: an older version reads `BreedingStock` as an unknown status.
- **Fixed lists no longer offered** (records that have them keep them, and their forms still show them): the transfer kinds Club distribution and Loss or theft (Record as lost still makes a loss), the route Topical. **Reworded:** a purchase reads Bought coming in and Sold going out; Over the feed; Orally, one bird; the distance category Sprint reads Short (Marathon stays, for FCI races over 700 km).
- **A course's reminders:** each day of a running course gets a reminder (see `CourseDays`), not only the next dose. The key is `MedicationCourse:{id}:{day}`.
- **Rings written number first** (`804 RADR ZA 20`) are read the right way round for their running number, year and ring batch. How rings are stored is unchanged.
- **Wording on the pages** (no stored code, route or export key changes): Stations are **Liberation points** (Races) and Training points the **Liberation map** (Training); Road training is **Tossing**; a race's Race day is its **Liberation date**, which follows the liberation time once it is typed; Kind of race is **Race category**; Nest box is **Cage**; Their loft number is **Their loft name**; Racing system (a team's) is **Racing method**; the bird form reads ring and name, looks, then family; a vet is a tick ("A vet gave or prescribed it"), off by default. Export headings changed with their JSON keys kept (`Liberation date|raceDay`, `Liberation point|station`, `Cage|nestBox`).
- **Pedigree certificates** show when they were made at the top left, with the time when made on this computer.
- **Average velocity** (Reports, a bird's results, Young birds, Fitness, tosses and the Liberation map) is the total distance over the total flying time, never the mean of the velocities (Research R-40). **Per 1,000** is the FCI's way; the RPRA has no coefficient rule (Research R-42). The RPRA Secretary's Guide's worked example is a test (Research R-11, R-21).
- **Calculators** work out the answer as you type, and keep what is typed (a minus sign, a trailing zero) while they do.

### 2026-11-17 — An ancestor never changes a bird kept here (owner's decision)
- **A file for a new owner:** a bird they already keep that the file names as an ancestor is protected whole. The file fills only its empty fields (no value, or a sex not yet known) and a parent only where none is known, and nothing about it is asked. Before, its other fields followed the person's choice and only its status was held. No table or column changes.

### 2026-11-17 — Help is the website's docs; Import checked a second time (owner's requests)
- **The ?:** Help opens `https://pigeonracers.org/docs` in the browser (L-18), Take a tour, Updates; Visit our website is gone. The BitLocker advice (L-04) is a card on Settings, Backups. The welcome tour's last step names the menu so.
- **Import (R-07):** a field a record must have (a sex, a date, a kind) written empty is refused with why, never taken as its type's first value; the questions before the lofts and birds pass over a value the file holds wrongly (its record is left out when read); a bird already here, the same but for a parent later in the file, is linked to it once the file's birds are in; a check made after a record is saved never reports it refused; the note that an import is under way is cleared after it finishes, and a note that can't be cleared never undoes it. A team membership's joining day is filled before it is checked and kept on one already here. No table or column changes.

### 2026-11-16 — The review's open choices decided; the app back to 1.0.0 (owner's decisions)
- **Import:** the birds a new owner is given go into their loft, or the one they choose (see **Import & Export**). No table or column changes.
- **Decided against, or later:** Import anyway for a damaged file (L-16 stays strict); Everything as a zip with photos (a backup moves photos); remembering both computers' ids for a record made on each; merging a ringless bird with a ringed one; a backup before the Bin's automatic emptying; a placeholder clock model; unique titles for two unnamed races on one day (ids keep them apart). Later: one all-or-nothing import, if putting the backup back ever isn't enough.
- **Version:** the app's first standard release is **1.0.0**; its feed started afresh (Domain Plan). The records only grow, so 1.0.0 opens records the test versions made; one that 1.0.6 used says so under Settings, Updates.

### 2026-11-16 — Exports and imports, format 2 (the owner's review, `Scope & other\PigeonRacers_Export_Import_Review.md`)
- **No new table or column:** each record's existing `Id` travels as its identity. JSON exports are format 2: ids and link ids, `null` for empty, times with their offset, the stored units, codes for fixed choices, and `appVersion` and `timeZone` in the header. Format 1 is refused; nothing has been released, and the version goes back to 1.0.0 for the first release (owner's decision).
- **Everything** gains your own clock models, rounds and breeder evaluations; races their time zone, night hours, currency (always) and club race; treatments their vet and notes (two ticks on Health); lofts their notes and established date; team birds their notes; birds their ring batch and the day archived; money its transfer, treatment and ring batch. Bin days no longer travel (H5).
- **Import** finds records and links by id, then by their words; refuses a record in the Bin; never changes an archived bird; offers **Keep the newer**; asks for a loft's position; finds teams by name and season exactly, eggs' pairs by their own key, and a ringless bird by its id only; writes only what differs, so an empty field is emptied; never re-adds a deleted Variables value; puts the backup back if it stops, and Home offers it after a crash. See **Import & Export**. Checklist L-06, L-16.

### 2026-11-16 — Training (the advisor's choices at the owner's request; app 1.0.6)
- **Races:** `TeamId` (a value, not a link: an existing table can't gain one without a rebuild) and `ReleaseMethod`, for training tosses. **RaceEntries:** `ReleasedAtUtc`, `ReturnTiming`, `ConditionOnReturn`, and the status `Returned`. All nullable; one migration, `20261115191512_Training`, that only adds.
- **Tables 25 and 26:** `LoftFlights` and `LoftFlightBirds`. **Notifications.NotificationType:** `ClubTraining`, for a club training flight booked. **AppSettings:** `Training.LateAfterMinutes`, `Training.RestDaysWarn`, `Training.HotAboveC` (exported), `Training.LoftFlightStartedAtUtc` (this computer's own).
- **Velocity** runs from a bird's own release when it has one. Import: teams come in before races; a toss whose team isn't here comes in without it. The details are in `PigeonRacers_Training_Design.md`.

### 2026-11-14 — A newer version under the bell (owner's request)
- **Notifications.NotificationType:** a new value, `AppUpdate`: a newer version found by the update check, once for that version (`Updates.Told`), linking to Settings, Updates, and removed once that version is installed. Never exported or sent to a club server. No change to any table.

### 2026-11-14 — A time zone, clubs' formatted documents, and Clear selection as a button (owner's requests and decision)
- **Settings → General → Time zone:** every zone the computer knows, starting on This computer's; every moment is shown and typed in it (**Dates and times**). New nullable column `Races.TimeZoneId` (migration `RaceTimeZone`): a race keeps the zone it was flown in.
- **A club's policy and rules** are shown with their formatting when the club's server sends it (`PolicyHtml`, `RulesHtml`), element by element, never as markup. No change to any table.
- **Lists:** Clear selection is a button beside the ticked bar's others; on a narrow window a page's tabs are a dropdown (the shared `parts.css`).

### 2026-11-14 — Variables: a club part only where clubs send values (owner's request)
- **Settings, Variables:** only Colours, Strains and Eye colours have **From your clubs**, which now also holds the club's whole server's values (`FromServer`, which an official can't take off a club's list). Tabs stack three to a row on a narrow window (the shared `parts.css`). No change to any table.

### 2026-11-13 — Stand-in birds on import, and ticks on more lists (owner's requests)
- **Pigeons.Status:** a new value, `StandIn`. **Import** lists the birds that records name but that aren't here (a bird in the Bin is named as such, never stood in for) and asks once, before the first list that needs them: add stand-ins, or leave those records out. An egg's youngster and a money entry's bird are optional: without the bird they come in, with a note.
- **Ticks** on Lofts, Variables, a bird's race results and Archived birds, for **Export**'s "the rows you ticked". No change to any table.

### 2026-11-13 — Going back's warning and kept copy, sub-tabs, and Export on Lofts (owner's requests)
- **Changing the schema safely:** the older version's friendly note is built, and going back warns first. **Backups:** a "before going back" backup, kept as a zip in `Backups\Kept before going back` (never pruned by a version; the newest three).
- **Settings:** Notifications in two sub-tabs (Reminders, Club notifications), Updates in three (This copy, Go back, History). **Lofts** has Export (name and federation number; the position only when ticked in), and import brings the federation number back. No change to any table.

### 2026-11-13 — A station's and a loft's links, Export on Linked records, and a backup before every update (owner's requests)
- **The Bin:** a station's and a loft's message link to what keeps them; Linked records has Export.
- **Updates:** a backup before any version installs, and on a new version's first start when it was installed another way; one new `AppSettings` key (`Updates.BackupFor`), and each history entry keeps its notes. No change to any table.

### 2026-11-13 — Linked records, and Settings, Updates (owner's requests)
- **The Bin:** a bird's message links to what keeps it (every pair, not only the first), with **Archive** beside **OK** and a **Linked records** page for the bird.
- **Settings, Updates:** its own tab, with going back to the previous version (`PigeonRacers_Domain_Plan.md`, **App updates**); the **?** has **Updates** under Take a tour. Three new `AppSettings` keys (`Updates.LastRun`, `Updates.History`, `Updates.Notes`), and the update keys listed. No change to any table.

### 2026-11-12 — Every number one way on every computer (owner's decision)
- **Numbers** are written `100 000.00` on every computer, in lists as in boxes; dates keep the computer's language. No change to any table.

### 2026-11-12 — Amounts typed as 100 000.00 (owner's request)
- **An amount box** groups the digits as they are typed, a space between thousands and a point before the cents, and fills in the cents when it is left. No change to any table.

### 2026-11-12 — The currency's own list, the handover as steps, a name dice and fuller samples (owner's requests)
- **The currency** is the app's own list, not the computer's: it always opens below its box, in view, and finds a currency by its code or name; leaving it with anything else puts back the one chosen.
- **Handing a bird over** is a step form (Money, then What to do, in short groups) with **Make a pedigree certificate** (see **Handing a bird over**).
- **Pigeons.Name:** a dice suggests one of 250 names, none again until every other has been offered.
- **Sample records** (Settings, Tools) are a bit of everything: pedigree-only ancestors, a bird dead, lost, borrowed, and sold and archived with its price and certificate, transfers of each kind, a training toss, a team, certificates, a breeder evaluation, a bird's earlier history, a reminder of your own and money of each kind. Remove takes them all, with anything made for a sample bird. No change to any table.

### 2026-11-12 — Handing a bird over (owner's decision)
- **Transfers:** an Out sale, gift, trade, loss or theft opens a popup: the price of a sale for Money, the status, Archive, a file for the new owner, and telling your clubs it has gone (see **Handing a bird over**). A loan, a club distribution or Other keeps the bird yours.
- **New table 24, `PigeonHistory`:** a bird's races and pairings from its earlier owners, from their file, read-only.
- **Import & Export:** a file of kind `handover` is imported as its lists; the bird comes in as the new owner's and its ancestors as pedigree-only. Export, Everything carries the history too.

### 2026-11-12 — Archived birds (owner's decision)
- **Archive** puts a bird away: out of the lists, pickers and its own records' lists, kept where other birds' history needs it, locked, its links going to its page under **Archived birds**, a new page with a tab for each part of its history; **Restore** and **Delete** there (see **Archived birds**). No change to any table.

### 2026-11-12 — Settings, Variables (owner's request)
- **Settings, Variables:** the forms' nine lists, a sub-tab each, your own values changed or deleted with their records, clubs' shown; a deleted value leaves records empty or **Unknown** (see **Settings, Variables**). `PigeonAttributeOptions` holds the six new lists too (no new column); new `AppSettings` key `Lists.Seeded`; a backup reason "before changing a list".

### 2026-11-12 — The welcome tour (owner's request)
- **The welcome tour:** a welcome and 7 short steps, once by itself on a computer and again from the ?'s Take a tour (see **The welcome tour**). One new `AppSettings` key, `Tour.Seen`; no change to any table.

### 2026-11-12 — Where a Bin item came from, and Settings, Tools: Sample records, a Health check and a Factory reset (owner's requests)
- **The Bin:** each item says where it came from, and the list is filtered by it (see **Emptying the Bin by hand**).
- **Settings, Tools** (the last tab): **Sample records** (moved there), a **Health check** that looks at the records, the app, the network and USB and puts right what it safely can, and a **Factory reset** that goes ahead only once its backup is saved and checked, keeping the backups (see **Reliability**). No change to any table.

### 2026-11-12 — No activity log, a damaged file mended at start-up, the new logo and a dark sidebar (owner's decisions)
- **Logs:** the app keeps club sign-ins and problems only; what the person changes isn't logged, and the old Activity log's files are removed at start-up (see **Logs**). A restore is still remembered in `Backup.LastRestore` and shown.
- **A damaged file at start-up** offers the newest sound backup, the damaged file kept first; a restore never removes the backup it restores from (see **Reliability**). The audit's two rule changes (a plain copy of damaged records before a restore, and an import's saves not waiting for the disk) are agreed.
- **The look:** William's brand kit (`Scope & other\new Logo\pigeonracers-brand`): the white tile logo, in its small-size cut, in the sidebar and as the window icon; the sidebar is dark like the club server's, with "Desktop app" under the name and a line beneath. No change to any table.

### 2026-11-12 — The app's audit: backups, import and speed (owner's request)
- **Restore:** a backup must hold plain tables and indexes only, checked before its tables are read; a restore goes ahead when the current records are the damaged ones, keeping them as files; a zip holds the database and photos under the app's names, each once (L-07, L-09, L-16).
- **Import:** a record holding a value the app can't take is left out with why, never stopping the import; an import's saves don't wait for the disk until it ends (see **Import & Export**). A JSON export gives distances and speeds to six decimals, so a file comes back exactly as it went out.
- **Reminders:** the check for what is due asks the database for the next few minutes only. No change to any table.

### 2026-11-11 — Home's figures, sub-tabs, a team's birds leaving together (owner's requests)
- **Home** adds At a glance (birds in the loft by sex, pairs together, this season's races with birds sent and clocked, the best placing; training tosses left out), Shortcuts and the latest races, read from the records as Needs your attention is. No change to any table.
- **Teams:** a team's birds still in it can be ticked and leave together, each through the team's own rule (`TeamMembers.DateRemoved`).
- **Sub-tabs** for Export (Everything, A pedigree, Race records) and Settings, Clocks (Connected now, Your clocks, Clock models).

### 2026-11-11 — Certificates as PDFs, a tags column, calculator tabs, and Settings' tabs (owner's requests)
- **Pedigree certificates** download as PDF files, one or several in a zip, and their list has filters, ticks and Delete selected (see table 13). No change to any table.
- **Settings** has General (units, money, the Bin), **Notifications** (reminders on the computer and by email, and what each club tells you), Lofts, Clocks, Backups and **Sample records**.
- **Lists:** a bird's Favourite and Archived, and a race's Training toss, sit in a Tags column just before the buttons. A team's birds have filters. The calculators are in four tabs (Distance, Speed and time, Placings, Breeding), and each answer can be copied; a copy the computer refuses says so.
- **The sidebar** shows the app's logo.

### 2026-11-11 — Backups to download, restores logged, and more in Everything (owner's requests)
- **Backups:** each one can be downloaded as a zip and restored from it; a restore is remembered in `AppSettings` (`Backup.LastRestore`), logged with the Windows account that did it (the one name the logs hold, L-37) and shown in Settings and, for a week, on Home (see **Reliability**). No change to any table.
- **Everything** also holds clocks, pedigree certificates, each race's weather and clock variations, prize tiers (with Money), the clock a result was timed on, and the person's settings; only photos stay in backups. Import brings them back through their own services (see **Import & Export**).
- **Settings** has General, Lofts, Clocks and Backups; the Icons tab, for development only, is gone.

### 2026-11-11 — Import & Export, eye colour, and the menus (owner's requests)
- **Import & Export** between Logs and Settings, Import first; Export moved from Settings (see **Import & Export**). JSON exports carry a header and the records' SHA-256 (L-16). No change to any table.
- **`Pigeons.EyeColor`** is free text with suggestions, like colour and strain (table 1); the column was always `TEXT` with no rule on its values, so no migration. New colours, strains and eye colours added in the bird form are kept as your own picker values (club design table 2).
- **Restore** keeps how far each club's bulletin board was read (see **Reliability**).
- **The menus:** no + New in the top bar (Home's Quick add stays) and no New race in the side menu (All races has it).

### 2026-11-10 — The new look everywhere, exports, deleting logs, and a few fields (owner's requests)
- **Columns, all optional (the local database only grows):** `Races.WinningVelocityMpm`, `RaceEntries.NestCondition`, `RaceEntries.Points`, `Teams.RacingSystem`, `BreederEvaluations.GrandchildrenCount` (tables 9, 10, 14 and 15). Migration `RaceAndBreedingDetails`.
- **Every page in the look of Money, Health and the Birds pages:** the whole width of the window, a title with what the page is for, filters, a list with ticks, **Export** and Delete, and adding or editing as a popup with a `?` on each field. The club pages too: New race, Add a station, New standing, Add a member and Add a racer are popups.
- **Export:** the lists of the loft's records (birds, distribution, band ranges, health, money, pairs and eggs, progeny, races, results, reports, stations, teams, logs) export what their filters show as CSV or JSON, private columns only when ticked in (L-06); the club's races, its members and a result sheet too; and **Export, Everything** writes one JSON file of the loft's records, with notes, money, people and the loft's position each ticked in.
- **Calculators:** Expected arrival, Speeds, Positions and Breeding dates, beside the ones that were there.
- **Logs:** entries can be deleted (see **Logs**).
- **Bulletin board:** posts as notes on a board, each opening to read in full with its pictures.

### 2026-11-09 — A Logs page (owner's request)
- **Logs** between Bin and Settings, laid out as the club server's: the Activity log, Club sign-ins and the Error log (see **Logs**). The app's log files are now JSON lines, one set per log, still 10 files of 1 MB in all. No change to any table.

### 2026-11-09 — Bulletin board posts under the bell (owner's request)
- **`NotificationType` `ClubBulletin`** and the `AppSettings` key `Bulletin.SeenUntil.{server}`. No change to any table.

### 2026-11-09 — A club's meetings as reminders (owner's request)
- **`NotificationType` `ClubMeeting`:** a club's meetings come under the bell. A new value, with no change to any table (see the club design, **Meetings in the app**).

### 2026-11-08 — The Birds pages as PigeonRacers Birds.pdf, field notes, and amounts read safely (owner's requests)
- **`Pigeons.BreederName` and `Transfers.CounterpartyLoftNumber`:** two new nullable columns (see tables 1 and 6), from what sale sheets and a union's ring transfer ask for.
- **Bird Data, Pedigree, Distribution, Band Ranges:** filters, ticks, Export (CSV or JSON) and Delete selected, and every form as a popup. + Add on a pedigree adds a pedigree-only ancestor. A ring batch says how many rings are used, how many are left and the next free one.
- **Every field that adds or changes something has a `?`** saying what it is for, on hover, focus or tap. Escape hides the note without closing the popup.
- **One currency control and one country control** in every form. A country box finds by code or name; a federation's own letters can still be typed.
- **An amount is read the same whichever way it is typed:** 12,50 and 12.50 are both twelve-fifty on any computer. Before, 12,50 on a computer using a decimal point read as 1,250. What could mean two things is refused.
- **Money's export:** who was paid and the descriptions now stay out unless ticked in.
- **Lofts and clocks** in Settings are added and edited in popups. Long lists draw only the rows on screen.

### 2026-11-06 — Health as PigeonRacers Health.pdf, with course length and batch number (owner's request)
- **`MedicationRecords.CourseDays` and `BatchNumber`:** two new nullable columns (see table 2). Vaccine certificates and medicine-record rules list the batch number; medicines in the drinking water run as a course of days.
- **Health page:** what needs a dose, filters, the treatments with ticks, Export (CSV or JSON) and Delete selected, and adding, editing or logging the next dose as a popup.

### 2026-11-06 — The amount box (owner's request)
- **Every amount** is one box: the currency's own sign in front (R for ZAR, $ for USD, from Windows' region data, so offline too), the amount, and on **Money** the currency to choose at the end. Nothing stored changes.

### 2026-11-05 — Reminders: notifications on the computer, emails from the club server (owner's decision)
- **The app no longer emails.** Its mail account settings, mail client and **Settings → Email** are gone; at start-up it removes the old `Email.*` settings and the mail password. `Notifications.EmailSentAtUtc`, `EmailAttempts` and `EmailLastError` stay, unused, because the database only grows.
- **Windows notifications** before each reminder, 10 minutes unless changed in **Settings → General**.
- **Emails come from the club server,** after the member says yes once: the app sends its upcoming reminders to that one server (see **Reminders on the computer and by email**). New `AppSettings` keys under `Reminders.`.

### 2026-11-05 — What money was for (owner's request)
- **`FinanceEntries.Purpose`, `Quantity`, `Unit` and `OtherParty`:** four new nullable columns, so the ledger says what money was for and asks only for what fits (see table 8). Categories are one whatever their capitals.
- **Money:** Add an entry is a popup, with a category box that finds as you type.

### 2026-11-04 — Coefficient choice, night hours, clock variation and club results (owner's decisions)
- **Coefficient:** shown per 100 or per 1,000 birds, the `AppSettings` key `Units.Coefficient`; a club's pages follow the club's own choice.
- **`Races.NightStartsAt` and `NightEndsAt`:** night hours that don't count in a race over more than one day. Closes the open decision on night neutralisation.
- **`Races.ClubConnectionId` and `ClubRaceId`,** with **Add to my race records** (see **Linking the race log to club races**). Closes the open decision on linking the race log to club races.
- **New `ClockVariations` (table 23):** clocks set and struck against the master clock, with arrivals corrected in proportion, and the race page lists the clocks used.

### 2026-11-04 — SSL/TLS for email (owner's request)
- **Email reminders** can use SSL/TLS (port 465, recommended) as well as STARTTLS (port 587), chosen in **Settings → Email**; the Gmail preset uses SSL/TLS. Sending uses the program's own small mail client on .NET's `SslStream`, because `SmtpClient` can't do SSL/TLS. No table changes: the choice is the `AppSettings` key `Email.Security`.

### 2026-11-03 — Email failure reasons
- **Email reminders:** when the mail server hangs up without a reason (Gmail does after a wrong password), Settings shows a plain explanation instead of the server's reply, which `SmtpClient` can't read. Sending still uses `SmtpClient`.

### 2026-11-03 — Ring series
- **`BandRanges.Series`** (optional, typed by the user): the letters between the year and the number, such as `N` on RPRA rings or a club code on AU and IF rings. Overlapping batches are now judged by `Prefix` + `Year` + `Series`, and the next free ring includes the series (`GB-2026-N10457`).
- **Ring numbers** are normalised to one form, with series letters kept on their number, so `GB26N12345`, `GB 26 N 12345` and `GB-26-N-12345` are the same ring. A batch ring also fits when its year is written with two digits, and one batch number can't be on two birds.

### 2026-11-02 — Restore wording
- **Restoring:** a batch can only need a record from a batch binned **later**, not an older one. The example now shows a bird binned with its race entries, whose race was binned afterwards.

### 2026-11-02 — Emptying the Bin by hand
- **Tools → Bin** can delete selected items or empty the whole Bin before the 60 days are up.
- Items go whole, together with any older items that still need them, after a dangerous confirmation and an automatic backup, and are removed the same way as the automatic purge.

### 2026-11-02 — Wording corrections
- **Distance formula:** Vincenty's formula works on the WGS-84 ellipsoid. It was wrongly called a great-circle formula, which assumes a sphere.
- **Soft delete:** the "every table except three" rule now says that the club tables sharing the database file follow the club design's own rules.

### 2026-11-02 — Clocks: catalogue, your own clocks and plug-and-play detection
- **New `ClockModels`:** built-in makes and models (Benzing, TauRIS, Bricon, Unikon, Mega, Tipes, Vizion), plus your own additions, and a club list later.
- **New `Clocks`:** the clocks you own, with one default clock, and the serial number and Windows device ID remembered.
- **`RaceEntries.ClockId`:** records which clock recorded each arrival.
- **Plug-and-play detection:** recognises a clock when it is connected, never sends anything to it, and always has a manual option.
- **Clocks in use now:** Benzing, TauRIS and Unikon (Deister), so these are tested first.
- **Note recorded:** reading race times directly needs makers' formats and federation approval.

### 2026-11-02 — Email reminders
- `Notifications` can be emailed through the user's own mail account (SMTP, for example Gmail with an app password). It is off by default and always encrypted.

### 2026-11-02 — The database only grows
- Any app version can open and use any database. Schema changes only add things, and a build-time test enforces this.
- This replaced an earlier plan to open newer databases read-only.

### 2026-11-02 — Review of the first design (v1 → v2)
The first design document has since been removed. These 30 findings are what the review changed.

| # | Area | Problem in the first design | Fix in this design | Severity |
|---|---|---|---|---|
| P-01 | Logic | The purge rules call `MedicationRecords` and `Transfers` "leaf" tables, but `FinanceEntries`, `Notifications` and `PedigreeCertificates` point at them. With `Restrict` on every link, purging them fails. (Checked against SQLite.) | Purge is redesigned around link types. See **The Bin, Archive and Purge**. | High |
| P-02 | Logic | Binning a bird or race left its race entries, treatments and transfers active, pointing at a hidden row. | Records are binned **as a group** (`DeleteBatchId`) with everything they own, and restored as a group. | High |
| P-03 | Privacy | "Anonymise instead of delete" kept rows for ever, and could not clear `Lofts.Latitude/Longitude` (required columns), which is effectively the user's home location. | Purge now really deletes. Anonymising is no longer needed. | Medium |
| P-04 | Function | `Races.LiberationTime` was a time of day with no date or time zone, so delayed (next-day) liberations, races over midnight and international races calculated the wrong velocity. | All moments are stored as UTC date-times (`LiberationAtUtc`, `ArrivalAtUtc`). | High |
| P-05 | Function | Money used `REAL` (binary floating point), so totals can drift by fractions of a penny. There was also no currency. | Money is stored as whole minor units (pence/cents) with a currency code. | High |
| P-06 | Function | Distances in miles or km per race, so velocities from different races could not be compared or averaged. | One stored unit (metres, metres/minute). The screen shows the user's preferred units. | Medium |
| P-07 | Logic | Stored calculations (`Velocity`, `RaceCoefficient`, `ExpectedHatchDate`) had no rule for when to recalculate, so editing an arrival time left a stale velocity. | Every stored calculation lists exactly what triggers a recalculation. | Medium |
| P-08 | Logic | The reminder generator skipped duplicates only while unread, so a reminder came back after it was read. Hatch reminders had no link to the clutch. | `DedupKey` makes generation safe to repeat. New `ClutchId` link. | Medium |
| P-09 | Logic | A recurring treatment's old `NextDueDate` was never closed, so the "due" list would show it as overdue for ever. | Only the latest record in a treatment series counts. | Medium |
| P-10 | Logic | Pedigree ancestors you never owned had to be `Pigeons` rows, but there was no status for them and their ring number was mandatory. | New status `PedigreeOnly`. Ring number may be blank only for those birds. | Medium |
| P-11 | Logic | Nothing stopped a bird being its own parent or ancestor, which would make the pedigree query loop for ever. | Database checks plus an app loop check, and a depth limit on the pedigree query. | Medium |
| P-12 | Logic | Missing uniqueness: the same round number twice for a pair, two "egg 1"s in a clutch, a bird open twice in the same team, one ETS chip on two live birds. | Partial unique indexes for each. | Medium |
| P-13 | Logic | A gift or club distribution set the bird's status to `Sold`. Loans had no visible status at all. | New status `Transferred`. Loans are shown as "On loan" (worked out from the transfer, not stored). | Medium |
| P-14 | Logic | Many rules that only involve one row (date order, death date, archive flag, return dates, egg outcome) were left to the app. | Added as database `CHECK` constraints. | Low |
| P-15 | Function | `AU-2024-12345` and `au 2024 12345` were different ring numbers, which slips past the unique rule. | Ring numbers are normalised on save and compared case-insensitively. | Medium |
| P-16 | Function | "Which rings in this batch are unused" needed parsing free-text ring numbers. | New `Pigeons.RingSerial` (the running number). | Low |
| P-17 | Logic | A ledger entry could link a treatment, a transfer and a ring batch all at once. Race winnings could be counted twice (result sheet and ledger). | At most one source link per entry. The ledger is the only place money totals come from. | Medium |
| P-18 | Logic | Every prize tier needed a cash amount, even a trophy, and the column called `Description` really held the prize type. | `PrizeType` column. An amount is required only for cash. | Low |
| P-19 | Function | SQLite checks `RESTRICT` row by row, so a purge that removes a bird and its offspring in one statement fails. (Checked against SQLite.) | Use `NoAction`: the same protection, but checked at the end of the statement. | Medium |
| P-20 | Logic | Tailwind/headwind detection did not say that wind direction is where wind blows **from**, a classic source of inverted results. | Convention and formula written down. | Medium |
| P-21 | Reliability | No backup or restore for the personal database (years of pedigree and race history). | Automatic backups, a backup before every schema migration, and a tested restore. | High |
| P-22 | Privacy | No list of what counts as personal data, and nothing about what exports may include. | Data classification table and an export allow-list. | Medium |
| P-23 | Security | `PhotoPath` could point anywhere on disk. | Photos are copied into the app's own folder and stored as a relative path. | Medium |
| P-24 | Security | No rule for showing user-typed text inside the Blazor WebView. | Never render user text as raw HTML. | Medium |
| P-25 | Function | Adding the future `OwnerUserId` filter the obvious way would silently replace the soft-delete filter. | EF Core 10 named filters. | Low |
| P-26 | Friendliness | Fixed lists were stored as display text (`Died in Shell`, `Topical / Spray / Dip`), which makes renaming or translating labels a data migration. | Stored as stable codes, shown as friendly labels. | Low |
| P-27 | Consistency | The club design refers to `AppSettings`, but no such table existed. | `AppSettings` added (table 20). | Low |
| P-28 | Friendliness | References to sections that no longer existed. Preset lists sat in the middle of the tables. | Reorganised, with a glossary, and rules split into "database enforces", "app blocks" and "app warns". | Low |
| P-29 | Friendliness | Errors and destructive steps had no user-facing guidance. | Friendly messages, restore offers and a warning before purge. | Low |
| P-30 | Function | `FinanceEntries.Date` uses an SQL keyword as a column name. | Renamed `EntryDate`. | Low |
