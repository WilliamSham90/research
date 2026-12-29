# PigeonRacers — Export, Import and Delete

**What this is:** how every export, every import and every delete works, page by page: what goes in each file, how linked records are written and found again, and what happens to them when something is deleted. It describes the **Windows app 1.0.0** (export **format 2**, after the owner's review in `PigeonRacers_Export_Import_Review.md`; the first standard release, 16 November 2026), and, in its own part near the end, the **club server 1.0.2**, which the review didn't change.

**Words on the pages, brought up to 20 December 2026:** since 8 December 2026 (a fancier's feedback) the pages and the CSV headings say **Liberation point** (was Station), **Liberation date** (was Race day), **Cage** (was Nest box), **Liberation map** (was Training points) and **Tossing** (was Road training). The JSON keys (`station`, `stationId`, `raceDay`, `nestBox`) and the kind `stations` are as they were, so older files still come in. This guide names pages and headings by their new words, and still says "station" for the record and its key. Import's own field names were not all renamed (it still says "Race day").

**Public (owner's request, 20 December 2026):** a result opened under **Public**, in the app's Club group and on the portal, has its own export (6.23 and 8.1). Import refuses its kind, `publicResults`, with a club's other lists.

**Rewritten 16 November 2026** from the code itself, and held to it by tests that run with every build:
1. **Every column of every table** is read from the database itself. Each one either comes back, by its record's id, from a loft in one time zone and units into a loft in another, or is on a written list of columns left out, each with why. A new column on neither fails the build.
2. **Back into the loft that made it,** with each of the 16 combinations of ticks, a file changes nothing and asks nothing.
3. **Cases format 2 claims:** a renamed race, team or station; an emptied field; a chip moved between birds; records in the Bin, and the database's own link check after the Bin is emptied; an import that stops part way; damaged and cut-off files; Keep the newer over several imports; archived birds; a deleted Variables value; an unknown list; a velocity that comes out different; twins on every own key (the same pair twice in a season, two doses on one day, two unnamed tosses from one point on one day) and an arrival in the hour the clocks go back.

What still stays behind is in **Things that don't come back, and other gaps** at the end.

**The design documents decide.** This is a reference: if it and a design document disagree, the design document wins, and this file should be corrected. It lives in `Scope & other\`, which isn't in git, so keep a copy before changing it.

---

## Contents

1. [The quick map](#1-the-quick-map)
2. [How every export works](#2-how-every-export-works)
3. [Linked records: how they are written and found again](#3-linked-records-how-they-are-written-and-found-again)
4. [How every import works](#4-how-every-import-works)
5. [How deleting works](#5-how-deleting-works)
6. [Page by page](#6-page-by-page)
7. [Import & Export page: Everything, a pedigree, race records, and other files](#7-import--export-page-everything-a-pedigree-race-records-and-other-files)
8. [The club server](#8-the-club-server)
9. [Things that don't come back, and other gaps](#9-things-that-dont-come-back-and-other-gaps)

---

## 1. The quick map

Every list's **kind** is written inside its JSON file, and Import uses it to know what the file holds. The **import order** is the order Import takes lists in (section 4.3), so a record's links are already there when it arrives.

A record is found here **by its id first** (section 3), so the last column is only for a record made separately on two computers, or a file without ids.

| Kind (in the file) | Exported from | Import? | Else the record here with the same… | Import order |
|---|---|---|---|---|
| `lofts` | Settings → Lofts; Everything | Yes | name | 1 |
| `clockModels` | Everything only (your own models) | Yes | brand and model | 2 |
| `clocks` | Everything only | Yes | name | 3 |
| `stations` | Races → Liberation points; Everything | Yes | name | 4 |
| `ringBatches` | Birds → Band Ranges; Everything | Yes | prefix, year, series and first ring | 5 |
| `birds` | Birds → Bird Data; Archived birds; Everything; a new owner's file | Yes | ring number. A bird without a ring is found by its id only, never by a name another bird may have | 6 |
| `transfers` | Birds → Distribution; Everything; a new owner's file | Yes | bird, date, in or out, and kind | 7 |
| `certificates` | Everything; a new owner's file | Yes | bird, issue date, generations and purpose | 8 |
| `breederEvaluations` | Everything only | Yes | bird and the day evaluated | 9 |
| `history` | Everything; a new owner's file | Yes | bird, kind, date and title | 10 |
| `treatments` | Health; Everything; a new owner's file | Yes | date, bird (or whole loft), treatment and medicine | 11 |
| `pairs` | Breeding → Breeding System; Everything | Yes | cock, hen and pairing date | 12 |
| `rounds` | Everything only | Yes | pair and round number | 13 |
| `eggs` | A pair's page; Everything | Yes | round and egg number | 14 |
| `teams` | Races → Teams; Everything | Yes | name and season | 15 |
| `races` | Races → All races; Training log (tosses); Everything | Yes | race day and title | 16 |
| `raceWeather` | Everything only | Yes | race | 17 |
| `prizeTiers` | Everything only, with **Money** ticked | Yes | race, from and to position | 18 |
| `clockVariations` | Everything only | Yes | race and clock | 19 |
| `results` | A race's page; Your birds' results; Everything | Yes | race and bird | 20 |
| `loftFlights` | Training log → Loft flying; Everything | Yes | day, time out and team | 21 |
| `loftFlightBirds` | Everything only | Yes | loft flight and bird | 22 |
| `teamBirds` | A team's page; Everything | Yes | team, bird and date joined | 23 |
| `money` | Money; Everything with **Money** ticked | Yes | every field | 24 |
| `reminders` | Settings → Reminders; Everything | Yes, your own only | words and time due | 25 |
| `settings` | Everything only | Yes, your own choices only | the setting's name | 26 |
| `lists` | Settings → Variables; Everything | Yes, adds only | list and value | 27 |
| `everything` | Import & Export → Export → Everything | Yes: each list above, in order | — | — |
| `handover` | Distribution (a bird going out as a sale, gift, trade or loss); an archived bird's page → File for the new owner | Yes: birds, transfers, treatments, certificates, history | — | — |
| `young` | Breeding → Progeny | **No:** worked out from records | — | — |
| `season` | Races → Season reports | **No:** worked out from records | — | — |
| `fitness` | Training → Fitness | **No:** worked out from records | — | — |
| `logs` | Logs | **No** | — | — |
| `linkedRecords` | A bird's Linked records | **No** | — | — |
| `clubMembers`, `clubRaces`, `clubResults` | A club's pages | **No:** the club's server keeps them | — | — |
| `publicResults` | Club → Public → Results, an opened result | **No:** the club's server keeps it | — | — |

**Not a list export, and not imported:**
- **A pedigree** (a web page to print);
- **race records** (CSV);
- **a pedigree certificate** (PDF);
- **a club's whole data** (from the club's server);
- **backups** (the whole records file and the photos, restored under Settings → Backups). **To move everything to another computer, photos included, use a backup.**

---

## 2. How every export works

### 2.1 The Export popup

Every list has an **Export** button, which opens the same popup (`ExportPopup`).

- **What to export** (only on lists with tick boxes):
  - **The rows you ticked (N)**: chosen to start with when something is ticked.
  - **Everything that matches your filters (N)**: chosen when nothing is ticked.
- On a list without ticks, everything the page shows goes, and the popup says what that is.
- **Format:** **CSV spreadsheet** (opens in Excel, Numbers or Google Sheets) or **JSON** (for other programs, and to import again).
- **Private things**, each a tick box, all **off** until ticked (security check L-06). See 2.4.
- A line under the choices says what the file holds and what stays out.
- **Download** opens Windows' Save dialog with a suggested file name, such as `Birds.csv` or `Health 2026.json`. Nothing is written until a place is chosen. A file that can't be written (a full disk, a locked file) says so, and the popup stays open.

### 2.2 CSV files

A CSV file is **for people to read**. Import takes JSON only: a CSV is refused with "It isn't a JSON file, or it is damaged."

- The first row is the column headings, in plain words ("Liberation date", "Distance (km)").
- **Dates** are `2026-11-16`, and **times** `2026-11-16 07:15:00`, in the app's own time zone (Settings → General → Time zone). The one exception is the Logs export, whose heading says "When (UTC)".
- **Numbers** have a point and no thousands separator (`1205.5`), so any spreadsheet anywhere reads them as numbers. A negative number, such as a southern latitude (`-26.2041`), stays a number.
- **Yes / No** for ticks such as Favourite or Archived; a fixed choice (a status, a sex) in the words the app shows.
- An empty value is an empty cell.
- **Safety:** text that starts with `=`, `+`, `-`, `@`, a tab or a line break gets a `'` in front, so a spreadsheet never runs it as a formula. The same `'` goes before a `=`, `+`, `-` or `@` that comes straight after a `;`, a tab, a line break or a quote inside a value: where Windows' list separator is `;`, as in South Africa, a spreadsheet starts a new cell there and would make a formula cell of the rest. Only a negative figure, such as a southern latitude (`-26.2041`), is left alone; a phone number kept as `+27115550199` gets the `'`, so a spreadsheet keeps its plus. The wide (full-width) forms of the four signs get the `'` too. A value with a comma, quote or line break is put in quotes.
- The file starts with a UTF-8 marker, so Excel shows accents (é, ü) correctly.
- **Distances and velocities** are in the units chosen under Settings → General (km or miles, m/min or yd/min), and the heading names the unit. Amounts have their currency's decimals (`250.50`).
- Ids aren't in a CSV file: they mean nothing to a person.

### 2.3 JSON files (format 2)

A JSON export is wrapped so Import can check it (security check L-16):

```json
{
  "madeWith": "PigeonRacers",
  "format": 2,
  "kind": "birds",
  "exported": "2026-11-16",
  "appVersion": "1.0.6",
  "timeZone": "South Africa Standard Time",
  "sha256": "…a damage check over the records…",
  "records": [ { "id": "0193…", "ring": "ZA-2025-3001", "name": "Blue Boy", "loftId": "0193…", "loft": "Home", "updatedAt": "2026-11-16T07:15:00.1234567+02:00", … }, … ]
}
```

- **`kind`** is the list (section 1). **`appVersion`** and **`timeZone`** are for a person reading the file: what made it, and the zone its times' offsets come from.
- **`sha256` is a damage check, not a seal.** Import works it out again over the records, and a file damaged or changed after it was exported is refused. Anyone could work it out again after changing a file, so the real protection is that every record goes through its own rules as it comes in. It doesn't cover the envelope's day, version or zone.
- **Every record carries its `id`,** made once when the record was made, the same on every computer it travels to, and **`updatedAt`**, when it was last changed. Each **link** carries the linked record's id beside the words a person reads: `"loftId": "…", "loft": "Home"` (section 3).
- **Field names are fixed** (`raceDay`, `distanceMeters`), whatever the screen's words, and a test holds them to what Import reads.
- **An empty field is written as `null`,** so Import can empty it here. **A field a tick left out is absent,** so Import never touches it.
- **Times** are written with their offset, to the tick: `2026-11-16T07:15:00.1234567+02:00`, so a time means the same moment whatever zone either computer is set to. **Days** are `2026-11-16`. A night's start or end is `21:30:00`.
- **A fixed choice** is written by its code (`Clocked`, `DrinkingWater`, `OldBird`), never the words on screen, which may change. Import also reads the words a person may have typed.
- **Units are the ones the app keeps,** whatever is shown: distances in metres (`distanceMeters`), velocities in metres a minute (`…Mpm`), amounts in the currency's smallest unit (`…Minor`: `25050` is 250.50), wind in km/h and temperature in °C.
- **A whole-loft treatment** says `"wholeLoft": true`, never "Whole loft" as a bird.
- No UTF-8 marker.

**Format 1**, written by the test versions before 16 November 2026, named records only by their words, so it is **refused** ("export it again"): the owner's call, as nothing has been released yet. The app's version goes back to 1.0.0 for the first release.

### 2.4 What stays out unless ticked

| Tick (wording varies by page) | What it adds |
|---|---|
| **Notes** ("Include my notes", "my private notes", "my descriptions") | The notes you wrote on birds, lofts, ring batches, transfers, pairs, rounds, eggs, treatments, races, results, stations, teams, team birds, reminders, loft flights, certificates, breeder evaluations, clocks, your clock models, weather, prize tiers, clock variations; a money entry's description. |
| **Other people's names** ("breeders' names", "vets' names", "other people's names, clubs and loft numbers", "who you paid") | A bird's **Bred by**; a transfer's **With**, **Their club**, **Their loft number**; a treatment's **Vet**; a money entry's **Who**. In Everything also the **Breeder** values under Settings → Variables. |
| **Money** ("prize pools", "prizes") | A race's prize pool; a result's prize; in Everything also each race's prize tiers and the whole money ledger. A race's **currency** always goes: only the amounts are money. |
| **Where my loft is** ("each loft's position and address", "the distance and heading to my loft") | A loft's latitude, longitude and address; each station's distance and heading to the loft (a training release point is a station, so its heading too). |

Beside **Where my loft is**, the Export page says plainly: **even without it, the loft's position can be worked out from race distances and the stations' positions** (the owner's review, M14). Hiding it would mean leaving out every distance.

**Always in the file, whatever is ticked** (the Export page says so too): descriptions, a treatment's reason, history titles and details, who issued a ring batch or organised a race, federation numbers and clock serial numbers. Keep anything private out of those.

**Never in any export:**
- a bird's photo (a backup carries photos);
- passwords and keys;
- this computer's own settings: the backup folder, devices, a clock's port, the loft-flight timer, **Bin days**, the time zone;
- a club's sign-in, and a club race day in progress (they belong to the club's server).

---

## 3. Linked records: how they are written and found again

A record that points at another (a result at its race and bird, a bird at its loft) is written **twice over**: by the linked record's **id**, and by **what a person would recognise** (a ring number, a name, a day and title), so the file can still be read without the app.

Import finds a link **by its id first**: a record in the files being imported (wherever it now is here), or one already on this computer. Only when the id isn't found does it go by the words. A bird's link by words is by its **ring**; by its name only in a file without ids, as a name another computer gave may be another bird's here.

If the linked record isn't on this computer or in the files, one of these happens:

- **Refused:** the record is left out, and the import report says why.
- **In the Bin:** refused with "… is in the Bin: restore it from the Bin, then import again", or, for a link the record can do without, it comes in without it, and **Worth knowing** says the record is in the Bin.
- **Stand-in offered:** the one question about missing birds (4.5).
- **Comes in without it:** the link is empty, and **Worth knowing** says so.
- **Left as it was:** a bird's parent named but not found.

A note about a missing link is given only when the record is added, or that field is changed: a record kept as it is says nothing. And **Use imported** changes only the fields that differ, so a link here to a record in the Bin isn't emptied by a change to another field.

| A … | points at its … | written as | if it isn't there |
|---|---|---|---|
| bird | loft | `loftId`, `loft` (name) | comes in without a loft, with a note |
| bird | sire / dam | `sireId` / `damId`, `sire` / `dam` (ring, or name if it has none); set **after** every bird is in | an empty one in the file empties it here; one named but not found is left as it was, with a note |
| bird | ring batch | `ringBatchId` | comes in without it, with a note |
| clock | model | `clockModelId`, `brand`, `model` (your own models are in `clockModels`; the built-in ones have the same id on every computer) | **refused** ("… isn't a clock PigeonRacers knows, or in the file") |
| clock | loft | `loftId`, `loft` | comes in without a loft, with a note |
| transfer, certificate, evaluation, history line, result, team bird, loft-flight note | bird | `birdId`, `ring`, `bird` (name) | **stand-in offered**, else **refused** ("… isn't in your records or in the file") |
| treatment | bird | `wholeLoft`, `birdId`, `ring`, `for` (the bird as shown) | **stand-in offered**, else **refused** |
| pair | cock / hen | `cockId` / `henId`, `cockRing` / `henRing`, `cock` / `hen` | **stand-in offered** (cock or hen, by its part), else **refused** |
| round | pair | `pairId`, else the pair's own key: `cockRing` / `cock`, `henRing` / `hen` and `paired` (its day) | **refused** ("its pair isn't in your records or in the file") |
| egg | round | `roundId`, else the pair (as a round finds it) and `round` (its number) | pair missing: **refused**; round missing: **made**, with the id the file gives it |
| egg | youngster | `birdId`, `ring`, `bird` | **stand-in offered**; after a no, comes in without its youngster, with a note |
| certificate | transfer | `transferId`, `transferDay` | comes in without its transfer, with a note |
| race | station | `stationId`, `station` | **refused** ("… isn't one of your stations, or in the file") |
| race (a toss) | team | `teamId`, `team`, `teamSeason` | comes in **without a team**, with a note |
| race | the club race it came from | `clubServer`, `clubId` (the club's server and its id there), `clubRaceId` | linked again on a computer connected to that club; else comes in without it, with a note |
| weather, prize tier, clock variation, result | race | `raceId`, `raceDay`, `race` (title) | **refused** ("the race … on … isn't in your records or in the file") |
| clock variation | clock | `clockId`, `clock` | **refused** |
| result | team | `teamId`, `team`, `teamSeason` | comes in **without its team**, with a note |
| result | clock | `clockId`, `clock` | comes in **without its clock**, with a note |
| loft flight | team | `teamId`, `team`, `teamSeason` (a team in the Bin is still written) | comes in **without a team**, with a note |
| loft-flight note | loft flight | `loftFlightId`, else `day` and `wentOut` | **refused** |
| team bird | team | `teamId`, `team`, `teamSeason` | **refused** |
| money entry | bird | `birdId`, `ring`, `bird` | comes in **without its bird**, with a note |
| money entry | race | `raceId`, `raceDay`, `race` | comes in **without its race**, with a note |
| money entry | transfer, treatment, ring batch | `transferId`, `treatmentId`, `ringBatchId` | comes in without it, with a note |
| money entry | what for | `purpose` (its code, such as `Feed`); `whatFor` is the words, for reading | **refused** ("… isn't something PigeonRacers knows") |
| setting | — | `setting` (its key, such as `Units.Distance`) | only your own choices travel: units, currency, the notification lead and the three training settings (late after, rest days, heat). Anything else is **refused** ("It isn't a setting PigeonRacers takes from a file.") |
| list value | its list | `list` (its name, such as "Colours") | **refused** |

A team is found by its name **and season, exactly**: never another season's team of that name.

**Worked out, never read back:** some fields are figures the app calculates, and Import works them out again:
- a result's velocity and coefficient: Import compares the velocity it works out with the file's, and names any that differ under **Worth knowing** (the race's times are then worth a look);
- a ring batch's used, left and next free;
- a pair's rounds, eggs, hatched and ringed;
- a race's "your birds sent / clocked / best";
- a station's race count, distance and heading;
- a team's birds now;
- a toss's state, sent, home, late, missing, fastest, average and wind;
- a loft flight's birds noted (each is its own `loftFlightBirds` record);
- a bird's place in its ring batch (from its ring);
- a list value's "Used on".

---

## 4. How every import works

**Where:** Import & Export → **Import** → **Import files**. The page says: **Import adds and changes. It never deletes.** A record deleted on another computer stays here until it is deleted here too.

### 4.1 Choosing files

- Choose JSON files, or drop them on the window: up to **20** at once.
- Each file is read straight away and listed with what it holds, such as "12 birds, 3 races", or why it can't be imported.
- **Import N files** then brings them all in together.

### 4.2 The checks on each file (L-16)

In this order; the first that fails refuses the whole file, with these words:

| Check | Refused with |
|---|---|
| More than 50 MB | "It is too big to be a PigeonRacers export (more than 50 MB)." |
| Not JSON, damaged, or nested deeper than 16 levels | "It isn't a JSON file, or it is damaged. Choose a file exported as JSON from PigeonRacers." |
| A bare list (exported before Import existed) | "It was exported before PigeonRacers could import its files. Export it again, then import the new file." |
| Not `madeWith: PigeonRacers`, or no valid format number | "It isn't a file exported from PigeonRacers." |
| A newer format than this app reads | "It comes from a newer version of PigeonRacers. Update this app, then import it." |
| Format 1 | "It was exported by an earlier version of PigeonRacers. Export it again from this version, then import the new file." |
| A worked-out list (`young`, `season`, `logs`, `fitness`) | "It is a list of young from Progeny / a season report / a log / a Fitness list: its figures are worked out from your records, so there is nothing in it to bring back." |
| A club's list (`clubMembers`, `clubRaces`, `clubResults`, `publicResults`) | "It holds a club's records, which are kept on the club's server, not on this computer." |
| The damage check doesn't match | "It is damaged, or was changed after it was exported, so it isn't imported. Export it again from PigeonRacers." |
| Any other kind (such as `linkedRecords`) | "It isn't a list PigeonRacers can import." |

An `everything` or `handover` file is read as its lists. A list in it this version doesn't know is left out, and named under **Worth knowing**.

### 4.3 What happens, step by step

1. **A backup first.** The whole records file is backed up ("Before an import"), and the app notes that an import is under way.
2. **List by list, in the import order** (section 1, 1 to 27), across all the files together. Links therefore point at records already in: lofts before birds, races before results, a team before the toss that names it.
3. **Three questions, each asked at most once:**
   - **Where is this loft?** (just before the lofts): for each loft the files bring without its position (it is left out unless ticked) that isn't on this computer. Type its latitude and longitude and it comes in, with its birds and clocks; leave it out and it is refused, and its birds come in without a loft.
   - **Which loft for the birds you were given?** (just before the birds): when a file for a new owner brings birds that aren't here and this computer has several lofts. With one loft they go into it without asking; with none, or nobody to ask, they come in without one. Each way is said under **Worth knowing**. Ancestors, and birds already here, never move.
   - **The missing birds** (4.5), just before the first list that names birds.
4. **Each record:**
   1. its fields are read;
   2. a value of the wrong kind leaves that one record out, with why;
   3. it is matched against what is already here (4.4);
   4. a new record is **saved through its own service**, with the **id the file gives it**, so the forms' own rules apply and the next import knows it. It keeps the moment the file says it was last changed.
   A record that breaks a rule is **left out, with the rule's message**, and the import goes on.
5. **Birds' parents and archiving last.** Once every bird is in, each bird's sire and dam are set, and birds marked archived are archived, **on the day the file gives**. A parent can then be later in the file, and an archived bird's history can still come in before it locks.
6. **The report** (4.6).

Nothing a file says can stop the import part-way. **A real fault** (a full disk, a locked file) **puts the records back** as they were before the import, from the backup made first, and PigeonRacers restarts on them; the page says so. If they can't be put back, it names the backup to restore under Settings → Backups.

**An import that never finished** (the app closed, or the computer stopped, part way) is offered on **Home** at the next start: "An import didn't finish", with **Put my records back as they were** (that backup, after one of the records as they are now) or **Keep them as they are**.

### 4.4 A record that's already here

A record is found **by its id** (section 2.3), else by its **own key** (section 1), one to one: each record here can be matched by one record in a file.

- **New:** added, with its id.
- **In the Bin** (by its id; a row without an id, by its own key): **left out**, with "it is in the Bin: restore it from the Bin, then import again". It is never added a second time. A row whose id isn't here is a different record, even if its own key matches one in the Bin (two doses of one medicine on one day).
- **Here, and the file has nothing different:** counted as **Already here**; nothing changes.
- **Here, and different:** a popup, "*Bird ZA-2025-3001 Blue Boy* is already here", with a table of each differing field, **Here now** beside **In the file** ("Empty" where one is empty), and **when each was last changed**. Then:
  - **Keep:** yours stays as it is.
  - **Use imported:** the fields that differ are taken from the file. **An empty field in the file empties it here**; a field the file doesn't have (a tick left it out) is never touched.
  - **Keep the newer:** whichever was changed last. A record taken from a file is as new as the later of the two (not the day it came in), and a time in the future counts as now, so the next import still knows which side changed last.
  - **Do the same for every other … already here that differs:** answers for the rest of that list.
- **A bird named as an ancestor in a file for a new owner**, that the new owner already keeps, isn't asked about either: the file fills only its empty fields (no value, or a sex not yet known) and a parent only where none is known here; everything known here stays (section 7.4).
- **An archived bird** that differs isn't asked about: it is counted as **Kept**, and **Worth knowing** names it ("Archive locks a bird's records; unarchive it, then import again"). A file never unarchives a bird.
- **An id that belongs to another record here** (outside the list, such as a built-in clock model) is **left out**: a file never takes one over.
- Two identical rows in one file are two records.
- **Settings → Variables values** (`lists`) are only added. **A value you deleted or renamed here isn't brought back** by a file; add it again under Settings → Variables to have it. This computer remembers what you deleted; a new computer has nothing deleted, so a file of lists brings every value there.
- **"Never twice" holds:** a renamed race, team or station, a bird ringed since, money exported without names or notes, a loft flight whose team is in the Bin: each is found by its id. A test imports every file back into the loft that made it, with each of the 16 tick combinations, and nothing changes.

### 4.5 Birds that aren't here: stand-ins

Before the first list whose records name birds, Import looks through **all** of them for birds that are neither on this computer nor in the files. If there are any, one popup lists each with how many records name it, such as "3 results, 1 transfer".

- **Add stand-ins:** each becomes a **stand-in** bird, **with the id the file gives it**, so its records come in and its own record, imported later, finds it:
  - a ring number: a bird with that ring, Status **Stand-in**;
  - a name only: a pedigree-only bird.
  Its notes say "Added by an import so the records that name it could come in. Complete it here, or import its own record." Find them in Bird Data, Status: Stand-in.
- **Leave their records out:** those records are left out, with why.
- **A bird in the Bin** is listed but **never** stood in for: its ring is still taken. Restore it from the Bin, then import again.

### 4.6 The report

**Import finished**, with:
- a table: **List**, **Added**, **Changed**, **Kept**, **Already here**, **Left out**;
- **Left out, and why:** each record refused, as "file: record: reason";
- **Worth knowing:** records that came in without a link (a loft, a clock, a team, a race, a youngster, a transfer, a ring batch, a club), parents left as they were, stand-ins added, archived birds left as they are, a velocity that came out different, and lists this version doesn't know;
- where the backup made before the import is.

---

## 5. How deleting works

### 5.1 The Bin (most records)

**Delete** (a bin icon in a row, "Move to Bin" as its hint; or **Delete selected** on a list with ticks) moves a record to the **Bin**. Nothing is removed straight away.

- **Asked first:**
  - Delete selected asks in a red dialog how many are going.
  - A single Delete says "It can be restored from the Bin for 60 days, together with everything that goes with it", then "Going with it: 3 race entries, 2 treatments", or what stops it.
- **One action, one Bin item.** Everything deleted together, the record and what it takes with it, is one item: restored together, removed together. The Bin shows it with:
  - a description;
  - **where it came from**, as the menu names the page (Bird Data, Breeding System, Health, Training log, …);
  - when it was deleted;
  - the day it will be removed for good.
- **Reminders** about deleted records (a treatment's next dose, a race reminder, a bird's) are deleted with them.
- **Money is never taken along.** Deleting a bird or a race leaves its money entries; they lose the link only if the bird or race is removed for good.

**What goes with what:**

| Delete a … | It takes with it |
|---|---|
| bird | its treatments, transfers, race entries, pedigree certificates, breeder evaluations, lines of earlier history, team memberships and notes on loft flights |
| race or training toss | its entries, prize tiers, weather and clock variations |
| pair | its rounds and their eggs |
| round | its eggs |
| team | its memberships. A toss that names it keeps it, shown as "(in the Bin)"; a loft flight shows no team until the team is restored, and the team is cleared from both if it is removed for good |
| loft flight | the birds' notes on it |
| loft, station, ring batch, clock, treatment, transfer, money entry, certificate, breeder evaluation, egg, race entry, prize tier, clock variation | only itself |

**What stops it** (it says why, and nothing changes):
- **A bird that is a parent:** "*Blue Boy* is the sire of 3 birds. Change their parents first, or archive *Blue Boy* instead."
- **A bird in a pair:** "*Blue Boy* is in *the 2026 pair*. Bin or edit the pair first."
- **A station a race starts from:** "2 races start from *Thurso*."
- **A loft birds live in:** "5 birds live in *Home loft*. Move them to another loft first."
- **Archive is a lock:** an archived bird, or any record of one (an entry, a treatment, a note), can't go to the Bin from the ordinary pages: "*Blue Boy* is archived, so its records can't go to the Bin. Delete it from Archived birds, or restore it first." It is deleted on its own page under **Archived birds**, where that is chosen. Even there, a parent stays archived to keep its young's pedigrees whole.

**Archive instead of delete:** a bird can be **archived** (its own button) instead. It leaves the lists and its records lock, but it stays for pedigrees and history. It is restored from Archived birds.

### 5.2 In the Bin

- **Restore** brings an item back whole. If something it points at was deleted later (a race entry whose bird went to the Bin after it), that item has to come back too, and is restored with it.
- A restore that clashes with something added since is refused with why:
  - "Its ETS chip is now on another live bird. Take the chip off one of them first."
  - "Something with the same details was added after this went to the Bin (for example the same bird entered in the race again). Change or bin that first."
- **Removed for good** after **60 days** (Settings → General → "Days things stay in the Bin", 0 to 3,650; 0 removes them at the next check).
  - A reminder comes 7 days before.
  - The check runs when the app opens and every 24 hours while it is open.
  - An item that couldn't be removed is marked as needing attention and logged in the error log.
- **Empty by hand:** select items and remove them for good.
  - A backup is made first ("Before emptying the Bin").
  - Older items that still point at the chosen ones (a bird's entry in a race being emptied) are named and must go too.
- **Removing for good** deletes children before parents, in one step per item. A bird's **photo file** is deleted with it. A team gone for good is cleared from the tosses that name it. Optional links to it (a money entry's bird or race, a bird's ring batch) are emptied.

### 5.3 Deleted outright, never through the Bin

| What | How it goes |
|---|---|
| **A reminder** | **Clear** (or done, then cleared) deletes it at once. Reminders made from records come back from the records. |
| **Log entries** | Logs → select, **Delete**: gone for good. The log keeps entries 90 days anyway. |
| **A value under Settings → Variables** | Deleted after a backup. Records that had it are left empty, or "Unknown" where they must have one. Refused while an archived bird has it. "Unknown" itself can't be deleted. |
| **Your own clock model** | Deleted at once; refused while one of your clocks (even one in the Bin) is that model. Built-in models can't be deleted. |
| **A bird's note on a loft flight** | Taken off in the loft flight's popup: gone when the flight is saved. A whole loft flight goes to the Bin. |
| **A bird leaving a team** | Not deleted: it gets a **Left** date and stays in the team's history. |
| **A bird unticked from a toss's basket** | Not deleted: its entry becomes **Withdrawn**. |
| **A club, taken off this computer** | **Remove from this computer** puts it in the Bin under **My clubs**, restorable. Refused while it has a race day on this computer. Nothing is sent to the club. Removed for good, the picker values it gave stay as your own. |
| **The sample records** | Settings → Tools → **Remove the sample records**: removed outright with what hangs off them. Refused, with nothing changed, while one of your own records uses one. |
| **Everything** | Settings → Tools → **Factory reset**: the records, photos, logs and this computer's settings, after a final backup. |

---

## 6. Page by page

In the sidebar's order. For each page:
- **Export:** the kind and the file's suggested name;
- **Columns:** CSV heading → JSON field, and whether it is always there or only ticked in. **Every JSON record also carries `id` and `updatedAt`** (2.3), which the tables don't repeat; a "—" heading is JSON only;
- **Import:** how a record is matched, and what is read or ignored;
- **Delete:** what the button does.

### 6.1 Home

No export, import or delete. Its figures are worked out from the records.

### 6.2 Birds → Bird Data

**Export:** kind `birds`, file **Birds**, ticked rows or the filters.

| CSV heading | JSON | When |
|---|---|---|
| Ring | `ring` | always |
| Name | `name` | always |
| Sex | `sex` | always |
| Colour | `colour` | always |
| Strain | `strain` | always |
| Eye colour | `eyeColour` | always |
| Born | `born` | always |
| Ring year | `ringYear` | always |
| Status | `status` | always |
| Died | `died` | always |
| Loft | `loftId`, `loft` (its name) | always |
| Sire | `sireId`, `sire` (ring, or name) | always |
| Dam | `damId`, `dam` (ring, or name) | always |
| — | `ringBatchId` (the batch it was ringed from) | always |
| ETS chip | `etsChip` | always |
| Favourite | `favourite` | always |
| Archived | `archived`, and `archivedAt` (when) | always |
| Bred by | `bredBy` | **Include breeders' names** |
| Notes | `notes` | **Include my private notes** |

- **Not in the file:** the photo (a backup carries it), the loft's position.
- **Import:**
  - matched by its **id**, else its **ring number**; a bird without a ring by its id only;
  - refused with neither a ring nor a name ("it has neither a ring number nor a name.");
  - every column above is read; an empty one empties it here;
  - the loft and the ring batch by id, else the loft by name (missing: comes in without it, with a note);
  - **sire, dam and Archived are set last**, once every bird is in; a bird is archived on the day the file gives, and a file never unarchives one;
  - a bird archived here isn't changed or asked about (4.4).
- **Delete:** the bin icon or **Delete selected** (section 5.1: takes its records; blocked for a parent, a bird in a pair, an archived bird). **Archive** is its own button.

### 6.3 Birds → a bird's own page

- **Linked records** (the young and pairs a bird is linked to): **Export**, kind `linkedRecords`, file "Linked to *bird*". Columns: Linked to, Record, What, Details, Year, Archived. **Not importable.**
- **Training section:** no export (its flights are in the Training log's and Races' exports).
- **Delete:** the bird to the Bin, as in 6.2. **Archive** moves it to Archived birds.

### 6.4 Birds → Pedigree

- No list export.
- The printable pedigree is under Import & Export → Export → **A pedigree** (7.2).
- A **pedigree certificate** issued here is a record of its own:
  - saved as a **PDF** (7.5);
  - exported in Everything (`certificates`), where it keeps its pedigree exactly as it was issued, never made again from today's records;
  - **deleted** to the Bin on its own; its **Where** is Pedigree.

### 6.5 Birds → Distribution

**Export:** kind `transfers`, file **Distribution**, ticked rows or the filters.

| CSV heading | JSON | When |
|---|---|---|
| Date | `date` | always |
| Ring | `birdId`, `ring` | always |
| Bird | `bird` | always |
| In or out | `direction` | always |
| Kind | `kind` | always |
| Due back | `dueBack` | always |
| Came back | `cameBack` | always |
| With | `with` | **Include other people's names, clubs and loft numbers** |
| Their club | `theirClub` | same tick |
| Their loft number | `theirLoftNumber` | same tick |
| Notes | `notes` | **Include my private notes** |

- **Import:**
  - matched by its **id**, else **bird, date, in or out, and kind**;
  - the bird must be here or in the files (else the stand-in question, or refused);
  - every column is read.
- **Handing a bird over:** saving a bird going **out** as a sale, gift, trade or loss opens the hand-over popup, which can save **the file for its new owner** (7.4).
- **Delete:** the transfer to the Bin, alone. A money entry made from it stays.

### 6.6 Birds → Band Ranges

**Export:** kind `ringBatches`, file **Band ranges**, ticked rows or the filters.

| CSV heading | JSON | When |
|---|---|---|
| Prefix | `prefix` | always |
| Year | `year` | always |
| Series | `series` | always |
| First ring | `firstRing` | always |
| Last ring | `lastRing` | always |
| How many | `howMany` | always (worked out) |
| Used | `used` | always (worked out) |
| Left | `left` | always (worked out) |
| Next free | `nextFree` | always (worked out) |
| Issued by | `issuedBy` | always |
| Date bought | `dateBought` | always |
| Notes | `notes` | **Include my private notes** |

- **Import:** matched by its **id**, else **prefix, year, series and first ring**. How many, Used, Left and Next free are worked out and ignored.
- **Delete:** to the Bin, alone. Birds ringed from it keep their rings; their link to the batch is emptied if it is removed for good.

### 6.7 Birds → Archived birds

- **Export:** kind `birds`, file **Archived birds**; the same columns and ticks as Bird Data. Imported, the birds come in **archived**, on the day they were archived.
- **File for the new owner:** on an archived bird's page, the same file as from Distribution (7.4).
- **Delete:** on an archived bird's own page. It goes to the Bin with its records, and comes back from the Bin to Archived birds. A parent of other birds stays archived to keep their pedigrees whole.

### 6.8 Breeding → Breeding System

**Export:** kind `pairs`, file **Pairs *season***, ticked rows or the filters.

| CSV heading | JSON | When |
|---|---|---|
| Season | `season` | always |
| Cage | `nestBox` | always |
| Cock ring | `cockId`, `cockRing` | always |
| Cock | `cock` | always |
| Hen ring | `henId`, `henRing` | always |
| Hen | `hen` | always |
| Paired | `paired` | always |
| Unpaired | `unpaired` | always |
| Rounds | `rounds` | always (worked out) |
| Eggs | `eggs` | always (worked out) |
| Hatched | `hatched` | always (worked out) |
| Ringed | `ringed` | always (worked out) |
| Notes | `notes` | **Include my notes** |

- **Import:**
  - matched by its **id**, else **cock, hen and pairing date**;
  - cock and hen must be here or in the files (else the stand-in question, as cock and hen, or refused);
  - Rounds to Ringed are ignored.
- **Delete:** the pair to the Bin with its **rounds and eggs**.

### 6.9 Breeding → a pair's page

**Export:** kind `eggs`, file **Eggs *pair season***: every egg of the pair.

| CSV heading | JSON | When |
|---|---|---|
| — | `roundId`, `pairId` | always |
| Season | `season` | always |
| Cage | `nestBox` | always |
| Cock ring | `cockRing`, and `cock` (its name) | always |
| Hen ring | `henRing`, and `hen` (its name) | always |
| — | `paired` (the pair's day) | always |
| Round | `round` | always |
| Egg | `egg` | always |
| Laid | `laid` | always |
| Candled | `candled` | always |
| Candling result | `candlingResult` | always |
| Expected hatch | `expectedHatch` | always |
| Hatched | `hatched` | always |
| Outcome | `outcome` | always |
| Ring | `birdId`, `ring` | always (the youngster's) |
| Bird | `bird` | always (the youngster's name) |
| Notes | `notes` | **Include my notes** |

- **Import:**
  - matched by its **id**, else **round and egg number**;
  - the round by its id, else the pair (by its id, else cock, hen and the day they were paired) and the round's number; a round the pair doesn't have is made, with the id the file gives it;
  - a pair that isn't here: refused;
  - a youngster that isn't here: the stand-in question; after a no, the egg comes in without it, with a note.
- A round's own notes travel in Everything (`rounds`).
- **Delete:** a **round** (with its eggs) or an **egg** alone, to the Bin.

### 6.10 Breeding → Progeny

- **Export:** kind `young`, file **Young of *bird*** (or Grandchildren of): every bird shown. Columns: Ring, Bird, Sex, Born, Ring year, Status, Through, Other parent, Races, Best placing, Best coefficient, Average velocity.
- **Not importable:** "a list of young from Progeny".

### 6.11 Health

**Export:** kind `treatments`, file **Health *year***, ticked rows or the filters.

| CSV heading | JSON | When |
|---|---|---|
| Given | `given` | always |
| For | `for` (the bird as shown; "Whole loft" in CSV, empty in JSON) | always |
| — | `wholeLoft` (true for the whole loft), `birdId`, `ring` | always |
| Treatment | `treatment` | always |
| Medicine | `medicine` | always |
| Dosage | `dosage` | always |
| Given by | `givenBy` (the route) | always |
| Course (days) | `courseDays` | always |
| Batch number | `batchNumber` | always |
| Next dose | `nextDose` | always |
| Reason | `reason` | always |
| Given by a vet | `givenByAVet` | always |
| Vet | `vet` | **Include vets' names** |
| Notes | `notes` | **Include my private notes** |

- **Import:**
  - matched by its **id**, else **date, bird (or whole loft), treatment and medicine**;
  - `wholeLoft` means a treatment for every bird (a bird called "Whole loft" is still a bird);
  - a bird that isn't here: the stand-in question, or refused.
- **Delete:** to the Bin, alone; its next-dose reminder goes with it.

### 6.12 Training → Training log

**Tossing and Planned tabs.** Export: kind `races` (so it imports as tosses), file **Training tosses *season***, ticked rows or the filters.

| CSV heading | JSON | When |
|---|---|---|
| Liberation date | `raceDay` | always |
| Race | `race` (its title), and `name` (its own name, or empty) | always |
| Liberation point | `stationId`, `station` | always |
| Kind ("Training toss") | `trainingToss` (true) | always |
| Liberated | `liberated`, and `timeZone`, `nightStarts`, `nightEnds` | always |
| Distance (km or miles) | `distanceMeters` | always |
| Age group | `ageGroup` | always |
| Team | `teamId`, `team`, `teamSeason` (a team in the Bin too) | always |
| How released | `howReleased` | always |
| — | `currency`, the club race fields (as All races) | always |
| State | `state` | always (worked out) |
| Sent / Home / Late / Missing | `sent`, `home`, `late`, `missing` | always (worked out) |
| Fastest / Average (velocity) | `fastestMpm`, `averageMpm` | always (worked out) |
| Wind | `wind` | always |
| Notes | `notes` | **Include my notes** |

**Loft flying tab.** Export: kind `loftFlights`, file **Loft flights *date***, ticked rows or the filters.

| CSV heading | JSON | When |
|---|---|---|
| Day | `day` | always |
| Went out | `wentOut` | always |
| Minutes | `minutes` | always |
| Team | `teamId`, `team`, `teamSeason` (a team in the Bin too) | always |
| Birds out | `birdsOut` | always |
| Kind | `kind` | always |
| How they flew | `howTheyFlew` | always |
| Birds noted | `birdsNoted` ("ring: what happened; …") | always |
| Notes | `notes` | **Include my notes** |

- **Import, tosses:**
  - as races: matched by its **id**, else **race day and title**; the release point by its id, else its name (refused if it isn't here);
  - the team by its id, else its name and season (a toss whose team isn't here comes in **without it**, with a note);
  - State to Wind are ignored;
  - each bird on a toss travels in **results** (6.17), not in this file.
- **Import, loft flights:**
  - matched by its **id**, else **day, time out and team**;
  - **Birds noted is text only and isn't read.** The birds' notes come back only from **Everything** (`loftFlightBirds`).
  - A loft flight that comes in alone leaves the notes already on it as they are.
- **Delete:**
  - **a toss** (on its page, or in the list): to the Bin with its entries, prize tiers, weather and clock variations; its **Where** is Training log;
  - **a loft flight:** to the Bin with its notes on birds.
- **Not deleted:** a bird unticked from a basket (it becomes Withdrawn); a note taken off in the loft flight's popup is deleted outright when the flight is saved.

### 6.13 Training → Fitness

- **Export:** kind `fitness`, file **Fitness *date***: every bird shown, no ticks, no notes. Columns: Ring, Bird, Last flight, Days since, Tosses, On the road, Races, Longest, Next race, Loft minutes, Flown, Home on time, Average velocity, Timed tosses, Flags.
- **Not importable:** "a Fitness list".

### 6.14 Training → Liberation map

No export of its own: a point's direction with its distance gives away where the loft is (L-47), so a liberation point's heading goes only with **Where my loft is**, as every station's does (6.19). Nothing to delete here; the map's points are the Liberation points (the `stations` records).

### 6.15 Races → All races

**Export:** kind `races`, file **Races *season***, ticked rows or the filters. The list starts on races only; set Kind to include tosses.

| CSV heading | JSON | When |
|---|---|---|
| Liberation date | `raceDay` | always |
| Race | `race` (its title), and `name` (its own name, or empty) | always |
| Liberation point | `stationId`, `station` | always |
| Kind ("Race" or "Training toss") | `trainingToss` | always |
| Liberated | `liberated` | always |
| — | `timeZone` (the race's own), `nightStarts`, `nightEnds` | always |
| Distance | `distanceMeters` | always |
| Birds in race | `birdsInRace` | always |
| Winning velocity | `winningVelocityMpm` | always |
| Age group | `ageGroup` | always |
| Distance category | `distanceCategory` | always |
| Organised by | `organisedBy` | always |
| Team | `teamId`, `team`, `teamSeason` | always (tosses; a team in the Bin too) |
| How released | `howReleased` | always (tosses) |
| Prize pool | `prizePoolMinor` | **Include prize pools** |
| Currency | `currency` | JSON always; CSV with the prize pool |
| — | `clubServer`, `clubId`, `clubRaceId` (a race added from a club's result) | always |
| Your birds sent / clocked | `yourBirdsSent`, `yourBirdsClocked` | always (worked out) |
| Your best placing / velocity | `yourBestPlacing`, `yourBestVelocityMpm` | always (worked out) |
| Notes | `notes` | **Include my notes** |

- **Import:**
  - matched by its **id**, else **race day and title**, so two unnamed races from one station on one day are each themselves;
  - it keeps its own **time zone and night hours**, so its velocities come out as they did;
  - the station must be here or in the files (refused otherwise);
  - a toss's team, if not here, is left empty, with a note;
  - the club race it came from is linked again on a computer connected to that club, else left empty, with a note;
  - "your birds…" columns are ignored.
- **Delete:** the bin icon or **Delete selected**: to the Bin with its entries, prize tiers, weather and clock variations. Refused if one of its entries belongs to an archived bird.

### 6.16 Races → a race's page

**Export:** kind `results`, file ***race title***: your birds in this race, one row each.

| CSV heading | JSON | When |
|---|---|---|
| Liberation date | `raceId`, `raceDay` | always |
| Race | `race` | always |
| Liberation point | `station` | always |
| Distance | `distanceMeters` | always |
| Ring | `birdId`, `ring` | always |
| Bird | `bird` | always |
| Status | `status` | always (Sent, Clocked, Home (no time), Lost, Withdrawn (entered, not basketed), Disqualified) |
| Arrived | `arrived` | always |
| Position | `position` | always |
| Birds in race | `birdsInRace` | always |
| Velocity | `velocityMpm` | always (worked out) |
| Coefficient | `coefficient` (as a fraction; the CSV shows it per 100 or 1000) | always (worked out) |
| Points | `points` | always |
| Nest condition | `nestCondition` | always |
| Team | `teamId`, `team`, `teamSeason` | always |
| Clock | `clockId`, `clock` | always |
| Own release | `ownRelease` | always (a toss's single-up release) |
| Came home | `cameHome` (late, next day, days later) | always |
| Condition | `condition` | always |
| Prize | `prizeMinor` | **Include prizes** |
| Currency | (CSV only, with the prize) | **Include prizes** |
| Notes | `notes` | **Include my notes** |

- **Import:**
  - matched by its **id**, else **race and bird**;
  - the race by its id, else its day and title (refused if not here);
  - the bird (stand-in question, or refused);
  - the team (comes in without it, with a note);
  - the clock (comes in without it, with a note);
  - **velocity and coefficient are worked out again**, from the race (its zone and night hours), the arrival, any own release and the clock's variation (which comes in before results). A velocity that comes out different from the file's is named under **Worth knowing**.
- **Delete:** on this page, a **race entry**, a **prize tier** and a **clock variation** each go to the Bin alone; the race with everything (6.15). Weather goes with its race.

### 6.17 Races → Your birds' results

- **Export:** kind `results`, file **Results *season***, ticked rows or the filters; the same columns and ticks as 6.16.
- **Import:** as 6.16.
- **Delete:** from the race's page.

### 6.18 Races → Season reports

- **Export:** kind `season`, file **Season *year***: the birds shown. Columns: Ring, Bird, Races, Clocked, Best placing, Best coefficient, Average velocity, Points.
- **Not importable:** "a season report".

### 6.19 Races → Liberation points

**Export:** kind `stations`, file **Liberation points**, ticked rows or the filters.

| CSV heading | JSON | When |
|---|---|---|
| Name | `name` | always |
| Federation code | `federationCode` | always |
| Country | `country` | always |
| Latitude | `latitude` | always |
| Longitude | `longitude` | always |
| Races | `races` | always (worked out) |
| Description | `description` | always |
| Distance to loft | `distanceToLoftMeters` | **Include the distance and heading to my loft** |
| Heading to loft (degrees) | `headingToLoftDegrees` | same tick |
| Notes | `notes` | **Include my notes** |

- **Import:** matched by its **id**, else its **name** (ignoring case), so a renamed station is still itself; Races, Distance and Heading are ignored.
- **Delete:** to the Bin, alone; refused while a race or toss starts from it.

### 6.20 Races → Teams, and a team's page

**Teams list.** Export: kind `teams`, file **Teams**, ticked rows or the filters.

| CSV heading | JSON | When |
|---|---|---|
| Team | `team` | always |
| Season | `season` | always |
| Kind | `kind` | always |
| Age group | `ageGroup` | always |
| Racing system | `racingSystem` | always |
| Birds now | `birdsNow` | always (worked out) |
| Description | `description` | always |
| Notes | `notes` | **Include my notes** |

**A team's page.** Export: kind `teamBirds`, file **Team *name***: every bird that is or was in it. Columns: Team (`teamId`, `team`, `teamSeason`), Ring (`birdId`, `ring`), Bird, Sex, Joined, Left; in Everything, **Notes** with **My notes**.

- **Import:**
  - teams are matched by their **id**, else **name and season**;
  - team birds by their **id**, else **team, bird and date joined**: the team must be here, by its id, else its name and season exactly (refused otherwise), the bird the stand-in question; a **Left** date in the file sets the bird as having left.
- **Delete:**
  - a team to the Bin with its memberships;
  - a bird **leaving** a team is a Left date, not a delete.

### 6.21 Races → Calculators

No export, import or delete.

### 6.22 Money

**Export:** kind `money`, file **Money *year***, ticked rows or the filters.

| CSV heading | JSON | When |
|---|---|---|
| Date | `date` | always |
| Type | `type` (`Income` / `Expense`) | always |
| Category | `category` | always |
| What for | `purpose` (its code, or empty when the category decides), and `whatFor` (the words) | always |
| Bird | `birdId`, `ring`, `bird` (the name shown) | always |
| Race | `raceId`, `raceDay`, `race` (its title) | always |
| — | `transferId`, `treatmentId`, `ringBatchId` (what it was made from) | always |
| Quantity | `quantity` | always |
| Unit | `unit` | always |
| Currency | `currency` | always |
| Income / Expense | `amountMinor` (in the currency's smallest unit), and `amount` (for reading) | always (CSV: two columns) |
| Who | `who` | **Include who you paid or who paid you** |
| Note | `note` | **Include my descriptions** |

- **CSV only:** exporting by the filters (not ticked rows) adds a **Total** row for each currency. Amounts are never added across currencies.
- **In Everything** only with **Money** ticked.
- **Import:**
  - matched by its **id**, else **every field together**;
  - What for must be one the app knows (refused otherwise);
  - the bird, the race and what it was made from are optional: each by its id (the race else its title and day), and one that isn't here leaves the entry without it, with a note.
- **Delete:** to the Bin, alone. Never taken along with a bird or race.

### 6.23 Club → My clubs, and a club's pages

- **My clubs:** **Remove from this computer** puts the club in the Bin (5.3); no export.
- **A club's Members:** export, kind `clubMembers`, file **Club members**. Columns: Name, Status, Number, Role, Joined, Lofts, Birds; **Email, Phone, Address** only with **Include email addresses, phone numbers and addresses**.
- **A club's Races:** export, kind `clubRaces`. Columns: Date, Race, Season, Age group, Liberation point, Organised by, Status, Liberated (in the app's time, like every export; in JSON with its offset).
- **A club race's results:** export, kind `clubResults`. Columns: Position, Ring, Fancier, Club, Distance, Velocity, Coefficient.
- **Club → Public → Results, an opened result:** export, kind `publicResults`, file ***race club date* result** (such as `Bloemfontein Rand Flyers 2026-03-14 result.csv`). One row for each bird on the result as published: its place, ring number, fancier, club, colour, sex, distance, clock time, speed and coefficient, where the result has them. No contact details or loft positions, and no ticks.
  - **Every line:** the whole result, not only the page on screen, read from the club's server a page at a time.
  - **All or nothing:** if a page can't be read (offline, too many requests, anything), it stops with a notice and writes no file.
  - **Download PDF** prints the same lines.
  - **Public's other tabs** (Races, Find a club, Bulletin board) have no export.
- **Export the club's data** (officials, on the club's Members page): one file from the club's server with its members, lofts, birds, races, entries, results and standings. Names, contact details, loft positions and prize money are included only when ticked. See 8.2.
- **Import:** none of these. A club's lists are refused ("kept on the club's server").
- **Delete:** a club's records are deleted on its server, not here.

### 6.24 Bin

No export or import. See section 5.

### 6.25 Logs

- **Export:** kind `logs`, file **PigeonRacers *log name* *date***, ticked rows or the filters.
  - CSV: When (UTC), Level, Area, What happened, Where in the app, Reference, Details.
  - JSON: `log`, `atUtc`, `level`, `area`, `what`, `where`, `reference`, `details`.
  - The logs hold no names, notes, amounts, places or passwords, but an error's details can name files on this computer.
- **Not importable:** "a log".
- **Delete:** selected entries, or all, **for good** (no Bin).

### 6.26 Import & Export

See section 7 (Export) and section 4 (Import).

### 6.27 Settings

- **General:** no list export. Your choices (units, currency, notification lead, the three training settings) travel in Everything (`settings`) and come back with it, each checked as its page checks it. This computer's own settings never travel, and nor does **Bin days**: a safety setting for this computer, which a file must never lower (the owner's review, H5).
- **Reminders** (Settings → Reminders): export kind `reminders`, file **Reminders**: every reminder in the list.
  - Columns: Reminder, When, Kind, Repeats, Done; **Notes** with **Include my notes**.
  - **Import** brings back **only your own reminders** (Kind `General`), matched by their **id**, else **words and time due**. Reminders made from records (treatments, hatching, races, the Bin, clubs) are skipped and made again from the records.
  - **Delete:** clearing a reminder deletes it outright.
- **Lofts:** export kind `lofts`, file **Lofts**, ticked rows or all.
  - Columns: Name, Federation number, Established; **Latitude, Longitude, Address** with **Include each loft's position and address**; in Everything, **Notes** with **My notes**.
  - **Import:** matched by its **id**, else its **name**. A loft that comes without its position and isn't here is asked for (4.3); without one it isn't added: "the file has no position for it (it is left out of exports unless ticked), and none was given. Add the loft under Settings, Lofts."
  - **Delete:** to the Bin, alone; refused while birds live in it.
- **Clocks:** no list export. Your clocks travel in **Everything** (`clocks`: id, name, `clockModelId`, brand, model, serial number, `loftId`, loft, default, notes), and **your own clock models** with them (`clockModels`: brand, model, maker, kind, status, connection, USB ids, the name Windows shows, notes), so a clock of your own model comes in with it.
  - **Import:** clocks matched by their **id**, else **name**; the model by its id (the built-in ones are the same on every computer), else brand and model (refused if this computer doesn't know it and the file doesn't bring it). Imported models are always your own; a file can't change a built-in one.
  - **Delete:** a clock to the Bin; your own clock model outright, refused while a clock is that model.
- **Variables:** export kind `lists`, file *list name*, ticked rows or all.
  - Columns: List, Value, From (Yours or a club), Used on. For the Breeder list the popup warns the file holds people's names.
  - **Import:** only adds; every value comes in as your own, tidied, within the list's limit, never "Unknown"; From and Used on are ignored. A value you deleted or renamed here isn't brought back (4.4).
  - **Delete:** outright (5.3).
- **Backups:** not an export. A backup is the whole records file (photos included) and is restored under Settings → Backups. Backups are made daily, by hand, and before an import, an update, a restore, emptying the Bin, a change under Variables, a repair, going back to an earlier version and a factory reset.
- **Tools:** sample records (add or remove) and **Factory reset** (5.3).

---

## 7. Import & Export page: Everything, a pedigree, race records, and other files

### 7.1 Export → Everything

One JSON file, kind `everything`, **PigeonRacers records *date*.json**. It is every list's own export put together, so the same rules decide what each list may hold. Four ticks, each off until ticked, with **Select all**:

- **My notes**
- **Money**
- **Other people's names**
- **Where my loft is**

What each section holds, as the export writes it (read from an export of the samples and a fixture filling every field). Every record also has `id` and `updatedAt`, except settings and list values, which are matched by their name. "+" marks what a tick adds.

| Section | Fields | Added by a tick |
|---|---|---|
| `lofts` | name, federationNumber, established | + latitude, longitude, address (**Where my loft is**); + notes |
| `clockModels` | your own only: brand, model, maker, deviceKind, status, connectionType, usbVendorId, usbProductId, deviceNameHint | + notes |
| `clocks` | name, clockModelId, brand, model, serialNumber, loftId, loft, default | + notes |
| `birds` | ring, name, sex, colour, strain, eyeColour, born, ringYear, status, died, loftId, loft, sireId, sire, damId, dam, ringBatchId, etsChip, favourite, archived, archivedAt | + notes; + bredBy (**Other people's names**) |
| `ringBatches` | prefix, year, series, firstRing, lastRing, howMany, used, left, nextFree, issuedBy, dateBought | + notes |
| `transfers` | date, birdId, ring, bird, direction, kind, dueBack, cameBack | + notes; + with, theirClub, theirLoftNumber (**Other people's names**) |
| `certificates` | birdId, ring, bird, issued, generations, purpose, transferId, transferDay, pedigree (as issued, according to the file) | + notes |
| `breederEvaluations` | birdId, ring, bird, evaluated, offspring, racedOffspring, averageCoefficient, distinctMates, grandchildren | + notes |
| `history` | birdId, ring, bird, kind, date, title, distanceMeters, position, birdsInRace, velocityMpm, details | — |
| `pairs` | season, nestBox, cockId, cockRing, cock, henId, henRing, hen, paired, unpaired, rounds, eggs, hatched, ringed | + notes |
| `rounds` | pairId, cockRing, cock, henRing, hen, paired, round | + notes |
| `eggs` | roundId, pairId, season, nestBox, cockRing, cock, henRing, hen, paired, round, egg, laid, candled, candlingResult, expectedHatch, hatched, outcome, birdId, ring, bird | + notes |
| `treatments` | given, wholeLoft, birdId, ring, for, treatment, medicine, dosage, givenBy, courseDays, batchNumber, nextDose, reason, givenByAVet | + notes; + vet (**Other people's names**) |
| `stations` | name, federationCode, country, latitude, longitude, races, description | + notes; + distanceToLoftMeters, headingToLoftDegrees (**Where my loft is**) |
| `races` | raceDay, race, name, stationId, station, trainingToss, liberated, timeZone, nightStarts, nightEnds, distanceMeters, birdsInRace, winningVelocityMpm, ageGroup, distanceCategory, organisedBy, teamId, team, teamSeason, howReleased, currency, clubServer, clubId, clubRaceId, your birds… | + notes; + prizePoolMinor (**Money**) |
| `raceWeather` | raceId, raceDay, race, windFrom, windSpeedKph, wind, temperatureC, visibility, rainOrSnow, liberationDelayed | + notes |
| `clockVariations` | raceId, raceDay, race, clockId, clock, set, secondsAheadWhenSet, struck, secondsAheadWhenStruck | + notes |
| `results` | as 6.16 | + notes; + prizeMinor (**Money**) |
| `teams` | team, season, kind, ageGroup, racingSystem, birdsNow, description | + notes |
| `teamBirds` | teamId, team, teamSeason, birdId, ring, bird, sex, joined, left | + notes |
| `loftFlights` | day, wentOut, minutes, teamId, team, teamSeason, birdsOut, kind, howTheyFlew, birdsNoted | + notes |
| `loftFlightBirds` | loftFlightId, day, wentOut, birdId, ring, bird, whatHappened | + notes |
| `reminders` | your own only: reminder, when, kind, repeats, done | + notes |
| `settings` | setting, value (your own choices, only those you've saved) | — |
| `lists` | list, value, from | the Breeder list's values only with **Other people's names** |
| `prizeTiers` | **only with Money:** raceId, raceDay, race, fromPosition, toPosition, prize, amountMinor | + notes |
| `money` | **only with Money:** the whole ledger, as 6.22 | + note; + who (**Other people's names**) |

- **Not in Everything:** photos (a backup carries them, and the Export page says so); this computer's own settings and details (section 2.4).
- **Import:** each section as its own list, in the import order (section 1). With all four ticks, from a loft in one time zone and units into an empty loft in another, every field comes back, by id, and nothing is refused (the guard test in the header).

### 7.2 Export → A pedigree

- A **web page** (`Pedigree *ring*.html`), not importable: the bird and its ancestors for the generations chosen (1 to the most the app keeps).
- Each ancestor: ring, name, sex, colour, strain, eye colour and birth year (or ring year). An unknown ancestor shows "Unknown".
- **Other people's names are never included.**
- Ticks:
  - **Include the bird's notes (private)**;
  - **Include my loft's name and location (your home address)**: the loft's name, position and address.
- Every value is written as text, so a name can never run as code in the page. Open it in any browser to print.

### 7.3 Export → Race records

- A **CSV** (`Race records *season*.csv`), not importable: one row per bird per race, newest first.
- Its **first line is a title**, "PigeonRacers race records, format 2"; the headings are on the second line.
- Columns: Liberation date, Race, Liberation point, Distance, Ring, Bird, Status, Arrived, Position, Birds in race, Velocity, Coefficient. **Prize, Currency** with **Include prize money**; **Notes** with **Include notes (private)**.
- **It includes training tosses** (the season filter is the only one), unlike All races, which starts on races only.

### 7.4 The file for a bird's new owner (Distribution, or an archived bird's page)

Kind `handover`, imported like Everything. It holds:

- **birds,** each with its id, and each parent by its id and ring:
  - the bird or birds handed over, as **Active**;
  - every ancestor the app keeps, once each, marked **pedigree-only**, with **only what the file knows of it**, so a fuller record of it the new owner keeps is never emptied. On import, a bird the new owner already keeps that the file names as an ancestor is protected whole: the file fills only the fields empty here (no value, or a sex not yet known), a parent only where none is known here, and nothing about it is asked, whatever the person chooses for the rest of the file (owner's decision, 17 Nov 2026). **A ringless ancestor is found by its id only**, so a bird of the same name the new owner has is never taken for it.
  - A parent the file doesn't know (past the pedigree's cut-off, or in the Bin) is **left out**, so a parent the new owner already has for that bird stays.
  - **Never the loft:** it was the old owner's. On import the birds handed over go into the new owner's loft, or the one they choose (4.3). The ETS chip goes only for the birds handed over.
  - Bred by and notes are only included when ticked.
  - **A bird bought back** is the one the new owner archived: found by its id, it stays archived and is named under **Worth knowing**.
- **transfers:** one **In** transfer per bird on the day it went, as the kind it went as (Other for a loss). Who it was with is left for the new owner to fill in.
- **treatments:** the bird's own, never the whole loft's; the vet and notes only when ticked.
- **certificates:** the bird's, as issued according to the file (a damage check isn't proof: a seller could change a file); never its transfer, which was the old owner's.
- **history:** the history it came with, plus its races (not training tosses) and its pairings with their young, as read-only lines.

### 7.5 A pedigree certificate as a PDF

- Saved from the certificate's page, printed by the app's own web view with its print styles (never a PDF library).
- A file to keep or give; not importable.
- The certificate record itself travels in Everything and in the new owner's file.

---

## 8. The club server

The club server has **no import**. Its data is entered on the portal and in the app, and restored only from a server backup.

### 8.1 The portal's Export buttons

On the portal's pages, a list's **Export** gives CSV or JSON.

- **Access:** read through the same access check as the page it is on. An official exports only their own clubs; contact details and loft positions only where they may see them. A result under **Public** is exported by anyone who may read Public, a member included; it holds no contact details or loft positions.
- **Limits:** at most 10,000 rows.
- **Never kept:** files are never cached, and each one is written to the **audit log** (who, which list, how many rows, whether personal data was ticked).

| Page | List | Columns | Ticked in |
|---|---|---|---|
| A club → Members | `members` | Name, Role, Status, Membership number, Joined, Lofts, Birds | Email, Phone, Address (officials and admins only; never for a regional union's official) |
| A club → Birds | `birds` | Ring, Year, Sex, Colour, Owner, Status, Retired reason | — |
| A club → Birds | `lofts` | Loft, Owner, Loft number, Verified | Latitude, Longitude ("where each loft is") |
| A club → Races | `races` | Name, Date, Season, Age group, Status, Liberation point, Run by, Liberation (UTC) | — |
| A club → Races | `stations` | Name, Code, Latitude, Longitude, Whose | — |
| A race | `results` | Ring, Owner, Club, Distance, Status, Arrival (UTC), Velocity | — |
| A standing | `standing` | Place, Ring, Name, Score, Races | — |
| Clubs (server admins) | `clubs` | Name, Kind, Belongs to, Country, Time zone, Currency, Address, Members | — |
| Server members (server admins) | `people` | Name, Email, Role, Two-step, Clubs, Last sign-in (UTC), Blocked | — |
| Public → Results, an opened result | `publicResults` | One row for each bird on the result as published, every line: place, ring number, fancier, club, colour, sex, distance, clock time, speed and coefficient, where the result has them | — |

**Logs** (sign-in, audit, error) have their own Export. Entries can be deleted from the sign-in and error logs, **never from the audit log**, which records each deletion.

### 8.2 The club's whole data, and Download my data

- **The club's export** (an official, through the app's **Export the club's data**): one JSON file. It holds the club, members, lofts, birds, races, entries, clock variations, result sheets, results, standings and their lines, its information, special dates, meetings, bulletin posts and training flights (each with its total booked). Personal data is included only when asked. It works even while the server is read-only, and is audited.
- **Download my data** (any member, in the app): the person's profile, memberships, lofts, birds, race entries, results and their training-flight bookings, as JSON. Audited.

### 8.3 Deleting on the server: the recycle bin

**Official records are never deleted:** results depend on them. Instead the recycle bin lists what was **removed, retired or cancelled**, with **Restore**.

| Tab | What | Restore |
|---|---|---|
| Members | memberships that ended | back as a plain member (not someone erased, blocked, or who joined again); only a server admin brings back an official |
| Accounts (server admins) | accounts blocked from signing in | allows sign-in again |
| Clubs (server admins) | clubs moved to the bin | the club as it was |
| Races | cancelled races | back where it stood, unless one of its birds is now in another race that day |
| Birds | retired birds | verified again, unless another bird has the ring now |
| Lofts | retired lofts | while the owner is still a member |
| Stations and lists | retired stations and picker values | unless the club added the same since |
| Meetings, dates and training | cancelled meetings, removed special dates, cancelled training flights | a meeting or training flight whose day hasn't passed (a training flight as it was) |
| Bulletin posts | removed posts | back on the board, telling nobody again |

- **Gone for good:** only meetings, special dates, training flights and bulletin posts, by the daily clean-up, after the days set under Settings → General (60 until changed). Everything else stays.
- **Never in it:** someone whose data was erased (the law requires it to be gone).
- **A whole club deleted at its request:** a server admin's maintenance command, with a final export (see `docker\README.md`). It takes its members' memberships, birds with their history, races, stations, meetings, posts and training flights; refused while another organisation relies on it.

---

## 9. Things that don't come back, and other gaps

Format 2 (16 November 2026) closed the gaps the round trip and the owner's review found: breeder evaluations, a race's night hours, time zone, currency and club link, a treatment's vet and notes, a loft's notes and established date, a round's and a team bird's notes, the day a bird was archived, a bird's ring batch, money's links, and your own clock models all travel now, and money and loft flights no longer come in twice. The guard test in the header holds it so: a new column that no file carries fails the build until it is exported or listed below with why.

**Left out on purpose** (the guard test's list):

| What | Why |
|---|---|
| A bird's photo | a file on this computer; **a backup** carries photos, and the Export page says so |
| When a record was added | this computer's own; when it was last changed does travel (`updatedAt`) |
| A record in the Bin | Everything carries what is in use; a record in the Bin is restored, never added again |
| A bird's place in its ring batch | worked out from its ring and batch |
| A result's velocity and coefficient | worked out again on import, and compared with the file's |
| A clock's device, port and when it last connected | this computer's own |
| A reminder made from the records, and its links | made again from the records |
| Whether a reminder was e-mailed | this computer's own |
| A club's sign-in, and a club race day in progress | the club's server keeps them |
| Which club sent a list value, and when | a club's value comes in as your own |
| This computer's settings, Bin days and time zone included | this computer's own (H5) |

**Other things worth knowing:**
- **Race records (7.3) include training tosses,** while All races starts on races only.
- **A loft flight exported from the Training log** carries the birds noted as text only. Those notes come back only from an export of **Everything** (`loftFlightBirds`).
- **A record made separately on two computers** (the same race typed on both) has a different id on each. Import finds it by its own key, but doesn't keep the other computer's id: if it is renamed on one computer before the next import, it comes in a second time. A ringed bird is always found by its ring, so this can't happen to birds; a record that travelled by file has the same id on both, so it can't happen to that either.
- **A hand-edited file** that empties a field the app can't leave empty (such as `"sex": null`) sets it to that field's first value rather than refusing it. PigeonRacers never writes such a file.
- **Import adds and changes; it never deletes** (4).
- **Server:** the portal has no import, and that is by design (8).

**Checked, and not so** (items the review asked to check, which the code shows are already right):
- A certificate's pedigree is a flat list, so its depth can't pass Import's limit (L1); it holds no breeders' names or loft address (L2).
- Ring numbers are tidied the same way on save and on match (L7).
- A bird's colour, strain and breeder don't depend on Settings → Variables, so a full list never changes a bird (M11).
- The logs already replace the Windows user's folder with `%USERPROFILE%` and take out e-mail addresses (L4, L-37).
- A CSV of numbers was never escaped by the shared table export, but the hand-written ones (Bird Data, Distribution, Band Ranges, Money) did turn `-26.2` into text; now a plain number stays a number everywhere (M10).

**Decided by the owner** (16 November 2026, on the review's open choices):

| Choice | Decision |
|---|---|
| Import anyway, for a damaged file (M9) | **No.** Exporting again, or a backup, covers it; L-16 stays strict. |
| Everything as a zip with the photos | **No, for now.** A backup moves photos. Again only if people want photos in the new owner's file. |
| Remembering both computers' ids for a record made on each (H1) | **Not now:** rare (the same record typed on two computers, then renamed). |
| One all-or-nothing import (H4) | **Later.** Putting the backup back is enough; tested by hand on 16 Nov 2026 (closed mid-import, and a real fault). |
| Merging a ringless bird with a ringed one (M4) | **No:** a ringless bird is found by its id only. |
| A backup before the Bin's automatic emptying (L8) | **No:** the daily backups cover it. |
| The club server's limits (L9, L10) | **Done:** "the first 10,000 of N" in the export popup; the restore as numbered steps in `docker\README.md`, followed once on a throwaway stack. |
| A placeholder clock model (H6) | **No:** your own clock models travel. |
| A loft for the birds you are given (M15) | **Done:** your only loft, or the one you choose (4.3). |
| Unique titles for two unnamed races on one day (M4) | **No:** their ids keep them apart. |
| An ancestor in a new owner's file, for a bird they already keep (17 Nov 2026, from the second check of Import) | **Protected whole:** the file fills only the fields empty here, a parent only where none is known, and nothing is asked. |

---

*Change this file when exports, Import or the Bin change. Where the code and this file disagree, the code and the design documents win; correct this file.*
