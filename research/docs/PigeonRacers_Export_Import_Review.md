# PigeonRacers: Export, Import and Delete review

**What this is:** a review of *PigeonRacers — Export, Import and Delete* (the 16 November 2026 reference for app 1.0.6 and club server 1.0.2). It covers anything that stops a record being exported, imported, restored or handed over cleanly, and the smallest fix for each.

**Reviewed 16 November 2026, from the reference only.** No code was available in this session. Two passes were made independently, one by Claude and one by the Fable adviser, then merged, and every claim was checked against the reference by line number. The logic of each finding and fix was then checked a second time (13 points corrected), and a third time by the Fable adviser and Claude against both documents (27 more corrected). Each finding is marked:
- **Confirmed:** the reference says it in so many words (line numbers point at the reference).
- **Check:** it follows from the reference, but only the code can show whether it really happens.

**Severity:**
- **High:** data lost, wrong, or duplicated when moving a loft.
- **Medium:** wrong links, or a confusing result, in some cases.
- **Low:** polish, privacy edges, or something worth knowing.

"Line" and "ref. §" point at the reference; a bare § is a section of this file. The reference wins where this file and it disagree. No code or design documents were changed.

---

## Contents

1. [The short version](#1-the-short-version)
2. [The gaps you already found, and how to close each](#2-the-gaps-you-already-found-and-how-to-close-each)
3. [New findings: High](#3-new-findings-high)
4. [New findings: Medium](#4-new-findings-medium)
5. [New findings: Low](#5-new-findings-low)
6. [Documents that disagree](#6-documents-that-disagree)
7. [Places where the reference contradicts itself](#7-places-where-the-reference-contradicts-itself)
8. [Tests that stop gaps coming back](#8-tests-that-stop-gaps-coming-back)
9. [Suggested order of work](#9-suggested-order-of-work)
10. [What this review could not check](#10-what-this-review-could-not-check)

---

## 1. The short version

The design is careful. It validates at the trust boundary, takes a backup before an import, lets one Bin item hold everything deleted together, offers stand-ins, and keeps privacy ticks off by default. Most of what goes wrong comes from four root causes. Fixing those closes most of the findings below.

| # | Root cause | What it causes | Fix |
|---|---|---|---|
| 1 | **Records have no identity that travels.** Matching relies on natural keys, and some of those aren't unique, change when a record is edited, or depend on what was ticked. | Money and loft flights come in twice; renamed races, teams and stations come in twice; two unnamed races on one day become one; a name-only bird can link to the wrong bird. | Give every record a random **`uid`** (a GUID made once, when the record is created) and write it in every JSON export and every link. Match on `uid` first, then on the natural key. (H1) |
| 2 | **"Everything" leaves out records and fields.** | Breeder evaluations, night hours, time zones, notes and links are lost. Clocks of your own models are refused, and that knocks on to results and clock variations. | Make a JSON export of Everything with all four ticks lossless for record data. Add a test that fails when a table column is neither exported nor on a written "left out on purpose" list. (§2, §8) |
| 3 | **Times are written without an offset**, and the race's time zone and night hours stay behind. | Velocities that Import works out again can come out different on another computer, or after a summer-time change. | Write JSON times in ISO 8601 with their offset, and write the race's time zone and night hours. (H2) |
| 4 | **An empty value is left out, so it can't be told from a field that wasn't exported.** | Use imported can never clear a field, such as a Died date entered by mistake or a parent set to unknown. | Write `null` for an empty field that was exported. Leave a field out only when a tick kept it out. (H3) |

**One more High that isn't a root cause:** an Everything export made with the default ticks (all off) can't recreate your lofts on an empty computer. Every bird then arrives without a loft (H7).

---

## 2. The gaps you already found, and how to close each

Every one of these is **Confirmed** (reference §9). These are recommendations only.

| Gap | Recommended fix | Severity |
|---|---|---|
| Breeder evaluations not exported | Add a `breederEvaluations` list (bird by ring/`uid`, plus all its fields; notes under **My notes**). Put it in Everything and in the new owner's file if the evaluations go with the bird. | High |
| A race's night hours | Write `nightHours` (start and end of darkness) on races. Without them, multi-day races work out different velocities after import (see H2). | High |
| A race's time zone | Write `timeZone` as an IANA name (`Africa/Johannesburg`). On import use it, not the importing computer's zone. | High |
| A race's currency when the prize pool isn't ticked | Write `currency` always. A currency isn't private, only the amount is. | Low |
| A race's link to its club result | Write the club's own race reference (club + club race ID or date + name). On import, relink it if this computer knows the club; otherwise leave it empty with a note. Stops the second race when the club result is added again. | Medium |
| A treatment's vet and notes | Add one tick, **Vet and treatment notes** (off by default, L-06 kept), or put them under the existing **My notes** and **Other people's names** ticks. | Medium |
| A loft's notes and established date | Add both to `lofts` (notes under **My notes**). | Low |
| A round's notes (and any other round fields) | Add a `rounds` list (pair key + round number + its fields), imported before `eggs`. | Low |
| A team membership's notes | Add `notes` to `teamBirds` under **My notes**. | Low |
| When a bird was archived | Write `archivedOn`; on import, archive on that date, not the import day. | Low |
| A bird's ring batch | Write `ringBatch` (prefix, year, series, first ring) on birds; or let Import find the batch whose range holds the bird's ring. | Medium |
| Money's link to its transfer, treatment or ring batch | Write each link by the linked record's natural key (or `uid`). Order is fine: money (21) comes after ring batches (4), transfers (6) and treatments (9). | Medium |
| Your own clock models | Add a `clockModels` list (your own models only), imported before `clocks`. **This also stops a cascade:** today a refused clock leaves its results without their clock and refuses its clock variations. | High |
| Photos | Either say plainly that a backup is the way to move photos, or export Everything as a `.zip` holding the JSON plus a `photos/` folder (photo file named by bird `uid`). Don't put photos in the JSON as base64, which would run into the 50 MB limit. | Medium |
| Money comes in twice (5 of 8) | Fixed by `uid` (H1). Until then, write the ticks used in the envelope (`"ticks": [...]`, additive), and leave `who` / `note` out of the comparison only when that tick was off. "Compare only what the file holds" would be wrong: an empty field is left out too (line 123), so a genuinely who-less entry would be dropped as Already here. A 1.0.6 file has no tick list, so match it as now. Match one-to-one, so two identical entries here meet two in the file. | High |
| A loft flight whose team is in the Bin comes in twice | Fixed by `uid`. Until then, check two things in the code. (1) Does the team lookup see the Bin? If not, writing the binned team's name won't help. (2) Does a flight with no team ever match? "Added again each time" (line 989) suggests an empty team never equals an empty team (`NULL = NULL` isn't true in SQL), which would duplicate every team-less flight too. Import a team-less flight twice to see, then fix what the code shows. | Medium |
| A deleted Variables value comes back | Remember the values deleted here (a short "deleted values" list). Import doesn't add one of those back unless an imported record uses it, and then says so under **Worth knowing** ("Mealy was added back because 3 birds in the file use it"). A new computer has no such list, so a Variables file still brings every value there. Then fix the code comment to say what the code does. | Low |

---

## 3. New findings: High

### H1. No identity that travels, so "never twice" can't hold — Confirmed (cause), Check (extent)
- **Where:** ref. §3 (line 148: "never written by the app's internal ID"), ref. §4.4, ref. §9.
- **What happens:** every match relies on a natural key. A natural key breaks when:
  - **a field in it is left out by a tick:** money (`who`, `note`);
  - **the record is renamed:** a race's title, a team's or station's name, a bird's name when it has no ring;
  - **a bird gets or changes its ring** between two exports (every youngster, once ringed): its key goes from name to ring (line 40);
  - **it isn't unique:** two unnamed races from one station on one day; two name-only birds both called "Blue hen"; two certificates for one bird on one day with the same generations and purpose.
- **Failure:** rename a race on computer A, then import A's Everything into B, which has the old name. B gets a second race with a second full set of results (results are keyed on race and bird, line 52), so each bird has two results for one flight and season figures count it twice.
- **Fix:** add a `uid` column (GUID) to every table, filled for existing rows by a one-off migration. Write it in JSON as `uid`, and write every link with the linked record's `uid` beside the readable key (`"race": "Thurso 2026-06-01", "raceUid": "…"`). Import matches:
  1. by `uid`;
  2. else by the natural key (files from older versions, or records made separately on two computers). It then keeps this computer's `uid` and stores the file's as an **alias** for that record, so the next import matches by `uid` even after a rename;
  3. one-to-one either way: each record here can be matched by only one record in the file.

  A link whose `…Uid` isn't found falls back to the readable key.

  Why the alias: without it, two computers that already share records through 1.0.6 files get different random `uid`s from the migration and never line up. Deriving each `uid` from the natural key (UUIDv5) would line them up without an import, but it breaks where natural keys aren't unique (M4).

  A GUID isn't an internal ID. It means nothing to anyone, works on any computer, and the readable fields stay, so the file can still be read without the app. CSV doesn't need it.

### H2. Times written without an offset; race time zone and night hours stay behind — Confirmed (format), Check (effect on velocity)
- **Where:** line 96 (times "in the app's own time zone"), line 124 (JSON "written as in CSV"), ref. §9 (night hours and time zone not written), ref. §6.16 (velocity "worked out again" on import).
- **Failure 1:** a 2-day race neutralises the night hours. Imported elsewhere, the night hours are gone, so the velocity is worked out over the full time. It comes out lower, and the coefficient and any table built on velocity change.
- **Failure 2:** the importing computer is set to a different time zone. Times are written as wall-clock text and read in this computer's zone (line 969), so the clock times look the same, but each now means a different instant. That is wrong against anything kept in UTC (a club's races, line 96). The time from liberation to arrival changes when a summer-time change falls inside the race in one zone and not the other, by an hour.
- **Failure 3:** reminders (key: words and **time due**) and loft flights (key: day and **time out**) come in twice only if the zone changed between storing and reading: Time zone changed under Settings, or a backup restored on a computer set to another zone, then a file imported. (Check: depends on whether times are stored as UTC.)
- **Why it's worse than it looks:** the app's own Time zone setting is not among the settings that travel (lines 183, 798), so the file gives the importer no way to know which zone its times are in. That covers liberation, arrival, and a clock variation's set and struck times. The repeated hour when summer time ends can't be resolved at all. Because Import ignores the file's velocity and works it out again, any change is silent.
- **Fix:**
  - In JSON only, write instants as ISO 8601 with their offset (`2026-11-16T07:15:00+02:00`).
  - Write the exporting app's time zone in the envelope (`"timeZone": "Africa/Johannesburg"`). A 1.0.6 file has neither an offset nor this, so read it in this computer's zone, as now, and say so under **Worth knowing**.
  - Write `timeZone` and `nightHours` on races.
  - **Safety net:** compare each velocity Import works out with the one in the file, and list any that differ by more than the file's rounding under **Worth knowing**. The file already carries both.
  - CSV can stay in local time for people.

### H3. An empty field can't be told from a field left out, so Use imported can't clear a field — Confirmed
- **Where:** line 123 ("Empty values are left out"), line 250 ("A field the file doesn't have … is never emptied").
- **Failure:** a bird's Died date, a transfer's Due back, a team bird's Left date or a wrong parent was set by mistake and cleared on computer A. Import A's file into B and choose Use imported. B keeps the wrong value, and nothing tells the user. Worse: an ETS chip moved from bird A to bird B on computer A stays on bird A on computer B. Bird B's import then breaks the one-chip-one-bird rule and is refused.
- **Fix:** write `null` for a field that is part of the export but empty, and leave a field out only when a tick kept it out. Use imported then sets the `null` and still never touches a missing field. Show it in the conflict table as "(empty)". Also apply clears before sets, or check one-chip-one-bird only at the end of the import. Otherwise the chip case above still fails or works depending on which bird comes first in the file.

### H4. The import isn't one transaction — Check
- **Where:** line 235 ("saved through its own service"), line 240 ("A real fault … still stops it"), the stand-in question asked mid-import (line 230) and the Keep / Use imported popups (ref. §4.4).
- **Failure:** the disk fills up, the app crashes, or the user closes the window during a popup halfway through list 13. Lists 1 to 12 are in and 13 to 24 aren't, and the birds' parents and archiving (step 5) never run. Birds that should be archived are left unlocked, and none has its parents. The loft is half-imported. The backup can undo it, but only by throwing away the whole import.
- **Fix (best practice: plan, then apply):**
  1. **Plan:** read every file, resolve every link, find every new record, conflict, stand-in and refusal, and change nothing.
  2. **Ask everything at once:** stand-ins, then the conflicts, with "do the same for the rest".
  3. **Apply** in one database transaction, then run step 5 in it too. A record that breaks a rule is still left out and reported (line 236). Only a real fault (line 240) rolls everything back.
  Keep the backup first as well. If the services each open their own transaction, give them a shared unit of work for the import. Bonus: the plan step can show the report as a preview ("Will add 120, change 3, leave out 2") before anything is written.

### H5. A file can set Bin days to 0 and empty the Bin for good — Confirmed (each step), Check (no popup)
- **Where:** line 183 and line 798 (Bin days travels in `settings`, "checked as its page checks it", and the page allows 0), line 323 ("0 removes them at the next check").
- **Failure:** an Everything file from a computer with Bin days set to 0 is imported where the setting was never saved, so it is simply added, with no conflict popup. At the next check, within 24 hours, every item in the Bin is removed for good. The items survive only in the "Before an import" backup (line 228), and restoring that undoes the import and everything done since.
- **Fix:** don't take Bin days from a file. It's a safety setting for this computer. If it must travel, never lower it by import without a popup that says what would be removed.

### H6. A clock refused for its model takes its results and clock variations with it — Confirmed (chain)
- **Where:** line 162 (clock with unknown model **refused**), line 173 (clock variation whose clock is missing **refused**), line 175 (result comes in **without its clock**), ref. §6.16 (velocity uses the clock's variation).
- **Failure:** a loft that uses one of its own clock models exports Everything. On the new computer the clock is refused, its clock variations are refused, and its results come in without a clock. Every velocity is then worked out with no clock correction.
- **Fix:** export your own clock models (§2). Also: when a clock's model is unknown, bring the clock in with a stand-in model ("Unknown model: *Brand X Model*") rather than refuse it, as birds have stand-ins.

### H7. An Everything export with the default ticks can't recreate your lofts — Confirmed
- **Where:** line 805 ("A loft without its position isn't added … Add the loft under Settings, Lofts"), line 135 (position only with **Where my loft is**, off by default), line 159 (a bird whose loft isn't there "comes in without a loft"). Your own round trip ran without the ticks too (line 6), but only the all-ticks result is reported.
- **Failure:** someone moves to a new computer with Everything, leaving the private ticks off, as they are by default. Every loft is refused, every bird and clock comes in without a loft, and each bird has to be put back in its loft by hand.
- **Fix:** add a loft without its position, marked "position needed", and ask for the position the first time something needs it (a distance, a velocity). Or ask for it during the import. The privacy tick still keeps the position out of the file.

---

## 4. New findings: Medium

### M1. Money names its bird by name and its race by title only — Confirmed (race), Check (bird)
- **Where:** line 179 (`bird`: written as "the bird's name as shown", found by "ring, else name"), line 180 (`race`: written as "the race's title", found by "title; of two, the one nearest the entry's date"). Check whether "the name shown" carries the ring: line 160 tells "the name shown" from "the name".
- **Failure:**
  - Two birds called "Blue Boy": the entry links to the wrong one. Because money is matched on every field, the bird it lands on is part of the key, so re-importing can also add it twice.
  - A race called "Open Race" every season: "the one nearest the entry's date" is a guess. It goes wrong for a fee paid more than half a year ahead, or when two races of that name are close together.
- **Fix:** write `ring` (and `uid`) for the bird and `raceDay` for the race, as results already do. Keep the readable name.

### M2. An egg finds its pair by season, but a pair is keyed by pairing date — Confirmed
- **Where:** line 45 (pair key: cock, hen and **pairing date**), line 167 (egg finds "the pair by cock, hen and **season**").
- **Failure:** the same cock and hen are paired, split, and paired again in one season. That gives two pairs. Eggs are keyed on round and egg number (line 46), so the second pair's eggs meet the first pair's. They are Already here, or Use imported overwrites the first pair's eggs, and the second pair gets none.
- **Also:** eggs carry only `cockRing` / `henRing` (lines 497–498), while a pair can be found by name (line 166). An egg of a pair with a ringless parent can't find its pair and is refused. (Check.)
- **Fix:** write `paired` (the pair's date) and the `cock` / `hen` names in each egg, and match the pair on its full key.

### M3. Teams are found four different ways — Confirmed
- **Where:** line 171 (a toss: "the race's season first, else the latest"), line 174 (a result: "the race's season"), line 176 (a loft flight: "the flight's **year**"), line 178 (a team bird: "the **year joined**").
- **Failure:** a team for the 2027 season takes in a bird in December 2026. That team bird looks for the team in 2026 and is **refused**. Where a season isn't the calendar year (a winter season, or one written "2026/27"), loft flights and team birds miss their team. Results are refused when the team is missing, while tosses come in without it. A toss whose team isn't in its season takes the **latest** team of that name, from another season, and the reference names no note for it.
- **Fix:** write `teamSeason` beside every `team`, match on name + season everywhere, and drop the "else the latest" fallback. Keep today's lookup for files without `teamSeason`. A result whose team isn't here should come in without it, with a note, as a toss does (the reference's §9 says the same).

### M4. Natural keys that aren't unique inside the app — Confirmed
- **Where:** line 638 (two unnamed races from one station on one day share a title), line 252 (two identical rows in one file are two records), line 40 (a bird is keyed by ring, or by name only when it has none).
- **Failure:**
  - The second unnamed race is "already here", and its results join the first race.
  - A bird that gets or changes its ring between two exports (every youngster, once ringed) no longer matches itself, and is there twice.
  - **Treatments** (date, bird, treatment, medicine): a morning and an evening dose of one medicine on one day. Both come in from one file (line 252). Import a later file, and if matching isn't one-to-one, both file rows meet the morning dose. One is Already here, the other "differs", and Use imported overwrites the morning dose with the evening one. (Check.)
  - **A certificate's transfer** is found as "the bird's transfer on that day" (line 169). A bird bought in and sold on the same day has two transfers that day, so the link is a guess. A loan is one transfer, with Came back.
- **Fix:** `uid` (H1). Also make the key unique where it is saved: two unnamed races from one station on one day get "(2)" added to the title, or liberation time is part of the key. When a ringed bird arrives and a ringless one of that name is here, offer to merge them. Match one-to-one (H1).

### M5. Records in the Bin, for kinds other than birds — Check
- **Where:** line 164 and line 267 cover only a **bird** in the Bin. Nothing is said for a race, team, station, loft, clock, pair, transfer or money entry.
- **Failure:**
  - A race is in the Bin and a file holds the same race. If Import doesn't see binned races, it adds a second. Restoring the binned race later is then refused ("Something with the same details was added after this went to the Bin").
  - Or the other way: a station or team is in the Bin, and the file doesn't hold it. Its races or results are refused with "isn't one of your stations", which misleads: it is, in the Bin. Birds get "restore it from the Bin"; these should too.
- **Fix:** treat every kind as birds are treated. A match in the Bin is reported ("*Thurso 2026-06-01* is in the Bin: restore it, then import again"), or the plan step offers to restore it.

### M6. Use imported can overwrite newer data with older data — Check
- **Where:** ref. §4.4. The conflict table shows Here now beside In the file, but not which is newer.
- **Failure:** last month's Everything file is imported to recover one deleted record, and the user picks Use imported for every bird. A month of edits is quietly undone.
- **Fix:** keep an `updated` timestamp on each record and export it. Show "changed here 3 Nov / in the file 12 Oct", and offer **Keep the newer** as a third choice.

### M7. Use imported against an archived bird — Check
- **Where:** line 315 (an archived bird's "records lock"), ref. §4.4 (Use imported).
- **Unanswered:**
  - Does Use imported change an archived bird's locked fields, breaking the lock? Or does the service refuse, so the record is "left out" with a message the user doesn't expect?
  - Can a file with `archived: false` un-archive a bird archived here?
  - A second import carries new results for a bird already archived here: are they left out, or let past the lock?
- **Fix:** decide each one, give it its own message, and test it. Suggested: don't ask about archived records; count them as **Kept**, with "archived, so its records are locked" under **Worth knowing**; never un-archive by import.

### M8. Units in JSON follow the display setting — Confirmed (format), Check (rounding)
- **Where:** line 125 (`distanceKm` or `distanceMiles` "by the unit in use").
- **Failure:**
  - Exported in miles, rounded to the decimals shown, then imported as km. The distance moves by up to tens of metres, and the velocity worked out again moves with it.
  - Imported back into the loft that made it, every race then shows as **differs** in the conflict popup.
  - If both `distanceKm` and `distanceMiles` are in one record, which wins isn't defined.
- **Possibly inconsistent already:** history lines appear to write `distanceKm` and `velocityMMin` whatever the unit (line 840 lists them so, but that round trip may have run in km). Check.
- **Fix:** in JSON, always write the stored unit (km or metres) at full precision, whatever the display, as history appears to. Keep reading the old `distanceMiles` for older files. CSV keeps the display unit.

### M9. The fingerprint isn't tamper protection — Confirmed (design), Check (canonical form)
- **Where:** line 107 ("wrapped so Import can trust it"), line 121.
- **Issue:** a SHA-256 with no secret is a **checksum**. Anyone who edits the file can work out the new fingerprint, so it catches damage, not tampering. The real protection is what you already do: every record goes through its service's rules. It also covers `records` only, not `kind` or `format`.
- **Where it matters:** a pedigree certificate in a new owner's file is kept "as issued". A seller can edit the pedigree, work out the fingerprint again, and the buyer's app shows it as issued. A seller could as easily enter false ancestors before issuing, so no file check fixes this. The wording does.
- **Risk:**
  - If the fingerprint is worked out from records serialised again, and a later .NET writes numbers, escapes or field order differently, 1.0.6 files stop verifying and are refused as "changed".
  - One damaged byte makes someone's only export unusable.
- **Fix:**
  - Call it a damage check in the docs and on screen.
  - Work the hash out over the exact bytes of the `records` text as written, or over a defined canonical form (RFC 8785, JSON Canonicalization Scheme).
  - Keep 1.0.6 files in the tests (§8).
  - Changing what the hash covers makes 1.0.6 refuse new files as "changed" (line 221), so it belongs in format 2 (§9).
  - If the JSON still reads, offer **Import anyway** behind a warning; every record still goes through its rules. This changes security check L-16, so change the design document first.
  - Don't call an imported certificate "as issued" unless it can be proved. Say "as issued, according to the file".

### M10. CSV formula escaping may turn negative numbers into text — Check
- **Where:** line 100 (`-` gets a `'` in front), line 97 ("any spreadsheet anywhere reads them as numbers").
- **Failure:** every southern-hemisphere latitude (`-26.2041`), western longitude, negative clock seconds, temperature below zero or negative amount becomes `'-26.2041`, which a spreadsheet reads as text. The two rules in the reference clash. Only the code shows which one wins.
- **Fix:** escape text cells only. A value the code holds as a number, or that parses as one, is written as a number. Test it with a ZA station.

### M11. Variables values over a list's limit — Check
- **Where:** line 812 ("within the list's limit").
- **The question:** `lists` arrive last (24), after birds (5), so the lists import can't decide what a bird's colour, strain or breeder became. That depends on what saving a bird does with a value not yet in this computer's lists, and on whether "limit" means a count or a length. A full list could turn a bird's colour into "Unknown" without a word.
- **Fix:** whatever the code does, a value an imported record uses must come in with it, or the record is listed under **Left out**. Never quietly change a record's value.

### M12. Links left pointing at a record removed for good — Check
- **Where:** line 306 (a clock, transfer or egg goes "only itself"), line 330 (the links emptied are "a money entry's bird or race, a bird's ring batch").
- **Links not mentioned:**
  - an **egg's youngster** when the youngster is removed;
  - a **certificate's transfer** when the transfer is removed;
  - a **clock** in results and clock variations when the clock is removed;
  - an **archived bird's loft** when the loft is removed (the block counts birds that "live in" it, line 312; archived birds may not count).
- **Also unanswered:** do the blocks ("2 races start from *Thurso*", "is the sire of 3 birds") count records **in the Bin**? If not, a race can be binned and then its station. Emptying by hand forces the older race out too (line 329), and the automatic purge removes the older item first. So the race is left without its station only if Bin days changes between the two deletes. Check.
- **Failure:** the purge fails ("needing attention"), or, if the link cascades, it deletes more than it should.
- **Fix:** list every link in the database with its action on purge (empty it, block, or take along) and on restore. Test each in every order (bin child, then parent; purge parent; restore child). Run the database's foreign-key check (for SQLite, `PRAGMA foreign_key_check`) after each purge in the tests.

### M13. Field names and values come from the words on screen — Confirmed
- **Where:** line 122 ("Field names come from the column headings"); values such as "Whole loft" (line 165), "Training toss", "Income" / "Expense", status words, what-for names (line 182).
- **Failure:** a heading is reworded, or the app is translated. The field names and values in new files change, old files stop matching, and "Whole loft" is no longer recognised, so a whole-loft treatment looks for a bird of that name. A bird actually named "Whole loft" is already ambiguous today.
- **Fix:** freeze field names and values as constants that never change with the wording on screen. Write a whole-loft treatment as `"wholeLoft": true` with no bird. Keep reading the old words for 1.0.6 files.

### M14. "Where my loft is" can be worked out anyway — Confirmed
- **Where:** line 618 (a race's distance "always"), lines 701–702 (a station's latitude and longitude "always"), line 605 and L-47 (a point's direction with its distance "gives away where the loft is").
- **Failure:** the distance from three stations whose positions are in the file draws three circles that meet at the loft. Velocity times flight time gives the distance too. The tick hides the loft's position, but the file reveals it.
- **This is a design choice:** distance is a main input. Leaving it out would lose real data, and race results with distances are often published. Pick one:
  - **Say it:** beside the tick, "Your loft's position can still be worked out from race distances and stations." The smallest change.
  - **Or hide it:** with the tick off, leave out race distances and velocities. That really hides the loft, but it loses real data, since distance is what velocity is worked out from. Leaving out only the station positions doesn't help: race points are named towns anyone can look up.
  - **Recommended:** say it. Hiding it costs more than it protects.

### M15. The new owner's file: edge cases — Check
- **Where:** ref. §7.4.
- **Cases:**
  - **`loft`:** if birds carry the seller's loft name, and the new owner has a loft of the same name ("Home loft"), the birds go into it without being asked. Pedigree-only ancestors get a loft they never lived in.
  - **A ringless ancestor** matches by name, so a seller's "Blue Boy" meets the buyer's unrelated "Blue Boy", and the bird handed over gets the wrong grandsire.
  - **An ETS chip clash:** the bird passes the missing-birds check, then is refused for its chip. Its transfer, treatments and certificates are each refused after it.
  - **Whole-loft treatments,** if "the bird's own" (line 890) includes them, would become whole-loft treatments of the buyer's loft.
  - **A bird bought back** is archived on the first owner's computer, so it hits the archive lock (M7).
- **Fix:**
  - Leave `loft` and whole-loft treatments out of the hand-over file.
  - Put handed-over birds in the importer's default loft, or ask.
  - For a ringless ancestor, ask once: "*Blue Boy* is already here. Is it the same bird?" (or `uid`, H1). Adding it as new every time would duplicate it on every re-import.
  - Check the chip in the plan step (H4), so the whole bird is reported once.
  - Test a bird bought back.

---

## 5. New findings: Low

| # | Finding | Status | Fix |
|---|---|---|---|
| L1 | **The 16-level depth limit vs a certificate's pedigree.** If the "as issued" pedigree is nested (sire → its sire → …), a certificate of many generations may be deeper than 16, and the whole file, Everything included, is refused as "damaged". Export has no matching check, so the app can write a file it won't read. The same goes for 50 MB. | Check | Store and write the pedigree as a flat list of positions (`"position": "SD"`). Make Export check Import's limits before it saves. Test the most generations the app allows. |
| L2 | **The certificate's "as issued" pedigree may carry private data past the ticks:** breeders' names, your loft's name and address as printed. | Check | Filter the snapshot by the same ticks, or say on the popup that certificates carry what was printed on them. |
| L3 | **Free text and identifiers always exported:** a station's or team's Description; a history line's Title and Details (and in a new owner's file, earlier owners' history); a loft flight's What happened; a treatment's Reason; Organised by; Issued by; a loft's Federation number; a clock's Serial number. People write names and places in such fields, and a federation number identifies the fancier. | Confirmed (fields), Check (contents) | Put free text under **My notes** and the federation number under **Where my loft is**, or say on the popup that they always go. |
| L4 | **Log export can carry the Windows user name** inside file paths (`C:\Users\<name>\…`). | Confirmed (paths), Check (user name) | Replace the profile folder with `%USERPROFILE%` when writing logs. |
| L5 | **Unknown lists are skipped** (line 224). The reference doesn't say whether the report mentions it, or what happens to an unknown field. A file from a newer version can lose data and nobody knows. | Confirmed (skipped), Check (reported; fields) | List them under **Worth knowing** ("2 lists this version doesn't know were skipped: …"). |
| L6 | **Format versioning.** Only a "newer format" refusal is defined. If adding breeder evaluations bumps `format` to 2, every 1.0.6 user is told to update, even though nothing they could read changed. The envelope also doesn't say which app version, time zone or units made the file. | Confirmed | Bump `format` only for a change an older reader would misread. New lists and fields are additive: keep `format: 1`, and 1.0.6 skips them, as long as it really ignores a field it doesn't know. Check that first, and whether 1.0.6 reports what it skipped (L5). Add `appVersion` and `timeZone` to the envelope (H2). See also M13. |
| L7 | **Ring numbers: is the match normalised?** Lofts and stations match "ignoring case". Birds' rings don't say. `ZA-2025-3001` vs `za 2025 3001` would make a second bird. | Check | One `NormaliseRing` used on save and on match: trim, upper case, one separator. |
| L8 | **No backup before the automatic purge** (the reference names one only before emptying by hand, line 328). | Check | Low value: an item 60 days in the Bin is in every daily backup of that time (line 814). Add one only if old backups are pruned sooner, or Bin days can be very short (H5). |
| L9 | **Club server: 10,000-row limit** (line 911). It isn't said whether a bigger list is cut short without a word. | Check | Say so in the file and on screen ("first 10,000 of 12,345"). |
| L10 | **Club server: the club's export can't be restored.** Recovery depends on server backups alone. | Confirmed | Document and test the server's backup and restore, at least once per release. An import of the club export can come later, if ever. |
| L11 | **Import never deletes.** That's right, but it isn't said. Someone moving data both ways between two computers will expect a deletion on one to reach the other. | Confirmed (ref. §4.3 has no delete step) | Say it in the reference and on the Import page: "Import adds and changes. It never deletes." |

---

## 6. Documents that disagree

The documents' words in rows 1 and 2 are as you reported them. The reference itself quotes only the Export page (line 860) and the code comment (line 998). What happens instead is **Confirmed** by your own tests.

| Document says | What happens | Recommendation |
|---|---|---|
| The Export page and the 11 Nov design change log: "Only photos stay in backups" | The reference's §9 lists 15 things that stay behind | Make the export lossless (§2, H1–H3, H6), then the words become true. Until then: "Some details stay only in backups: photos, breeder evaluations, …" or simply "To move everything to a new computer, use a backup." |
| CLAUDE.md and the brief: Import never adds a record twice | Money and loft flights come in twice; reminders and loft flights can too after a time-zone change (H2); renamed records come in twice (H1) | `uid` (H1) makes it true. Until then, change the wording to "never twice, except …". |
| A code comment: a deleted Variables value stays deleted | The code adds it back | Fix the code as in §2 (remember values deleted here, and add one back only when an imported record uses it, saying so), then the comment. |

---

## 7. Places where the reference contradicts itself

Found by the adviser and checked line by line. Each needs the code to say which side is right, and then one side of the reference corrected.

| The reference says | And also says | Which is it? |
|---|---|---|
| "Never in any export: a training release point's direction (it gives away where the loft is, L-47)" (line 142) | Release points are stations (line 605), and stations export "Heading to loft (degrees)" with **Where my loft is** ticked (line 706) | The direction does go, when ticked. Fix the words, or keep a release point's heading out even when ticked. |
| JSON distances and velocities follow the unit in use (line 125) | History lines list `distanceKm` and `velocityMMin` (line 840) | Check. If history ignores the unit, history has it right (M8). |
| An egg's missing youngster: stand-in offered, and only "after a no" does it come in without (line 168) | Ref. §6.9: "a youngster that isn't here: the egg comes in without it, with a note" (line 515) | Probably line 168. Correct ref. §6.9. |
| "Two identical rows in one file are two records" (line 252) | Two unnamed races from one station on one day "are one record to Import" (lines 638, 995) | If both are in one file, are they added twice? Say which, and fix by M4. |
| The single-Delete dialog: "restored from the Bin for 60 days" (line 287) | Bin days can be 0 to 3,650 (line 323); the reminder comes 7 days before (line 324) | Does the dialog use the setting? What does the reminder do when Bin days is under 7? |
| "This computer's own settings … the loft-flight timer" never travel (line 141) | "The three training settings" travel (lines 183, 798) | Confirm the timer isn't one of the three, and name the three. |
| Archived birds "come in archived, as they are here" (line 459) | They are archived on the day of the import (line 976) | Probably means the status, not the date. Still worth saying the date isn't kept until `archivedOn` travels (§2). |
| The round trip ran "with and without the ticks" (line 6) | Only the all-ticks result is reported (line 861), and without **Where my loft is** lofts aren't added (line 805) | Report the no-ticks run too. It shows H7. |

---

## 8. Tests that stop gaps coming back

Most of these gaps happened because a column was added to a table and no exporter was told. The guard is a test, not a review.

1. **Column coverage (the key one).** For every table, list its columns from the database schema. Each column must be either read and written by Import/Export, or on one written list, `NotExported`, with a reason ("velocity: worked out", "port: this computer's own"). A new column that is on neither fails the build.
2. **Full round trip.** Use a fixture that fills **every** column of every table, not the sample records, which leave many empty. Include:
   - a bird in the Bin, an archived bird, a stand-in, a ringless bird;
   - a multi-day race with night hours, a race in another time zone, an arrival in the repeated summer-time hour;
   - negative latitudes and longitudes, a certificate of the most generations allowed;
   - twins on every natural key: two unnamed races from one station on one day, two doses on one day, the same pair twice in a season;
   - two lofts, a clock of your own model;
   - miles as the display unit.
   Export Everything with all ticks, import into an empty loft with a **different** time zone and **km**, and compare every column except the `NotExported` ones. Leave items in the Bin out of the comparison (Everything presumably doesn't carry them); they are in the fixture to test links to them (M5). Every velocity worked out again must equal the file's, to the file's rounding.
3. **Import twice.** For each of the 16 tick combinations, import the same file twice. The second import must change nothing (all **Already here**). With the ticks off, the first import into an empty loft must still bring the lofts in (H7).
4. **Back into the same loft.** Export each list, import into the loft that made it, and check that nothing is added or changed.
5. **Old files.** Keep a 1.0.6 export (format 1) in the tests for ever. Every later version must import it, and its fingerprint must still check.
6. **Bin.** For each kind: delete, restore, compare (equal); delete, purge, then the database's foreign-key check finds nothing.
7. **Atomic import (after H4).** Make the save fail at list 13 (a test double that throws), then check that the database equals the one before the import.
8. **CSV.** A station at `-26.2041, 28.0473` comes out as numbers; `=1+1` comes out as text.
9. **Bad files.** Feed the reader random and cut-off JSON. It must refuse with one of the ref. §4.2 messages, never crash, and never write.

---

## 9. Suggested order of work

Each step is useful alone.

1. **Tests 1, 2 and 4 from §8**, failing as they should. They show the size of the work and keep it honest.
2. **H5** (Bin days from a file) and **H7** (lofts without a position): small, and each stops a real loss.
3. **`uid` on every record (H1).** It closes the duplicates, renames and collisions, and most of M1, M4 and M15.
4. **The missing lists and fields (§2):**
   - clock models first (H6);
   - the race's time zone and night hours (H2), so velocities survive a move;
   - breeder evaluations;
   - the rest in any order.
   Also write the stored unit in JSON (M8). Fix the Export page's words when done.
5. **Format 2, in one release:** times with an offset (H2), `null` for empty fields (H3), frozen field names and values (M13), and the fingerprint's form (M9). See below.
6. **Plan, then apply, in one transaction (H4).**
7. **Medium and Low items** as they come up.

**Which changes need a new format number (L6):**
- **Additive (keep `format: 1`):**
  - `uid` and the `…Uid` links (step 3);
  - the new lists and fields, the race's time zone and night hours, and the stored unit in JSON (step 4). Import already reads either unit.
  - the tick list in the envelope (§2, money).
  This holds only if 1.0.6 ignores fields it doesn't know (L5). Check that first.
- **Not additive:**
  - times with an offset (H2);
  - `null` for empty (H3);
  - frozen field names and values (M13);
  - the fingerprint's form (M9).
  These change how existing fields are written, and 1.0.6 may misread them, leave records out, or refuse the file as "changed". Ship the four together as `format: 2`, once (step 5). A 1.0.6 app then says "Update this app" instead of misreading, and the new app keeps reading format 1. A buyer still on 1.0.6 can't open a format-2 file for a new owner, so say so in the hand-over popup.

---

## 10. What this review could not check

- **No code.** Every **Check** item needs a look at the code. If the code already handles one, strike it out here.
- **The sizes** of a real loft's Everything file (for the 50 MB limit), and how the pedigree snapshot is shaped (L1).
- **A backup as the way to move.** This review recommends it, but the reference doesn't say whether a restore on another computer carries this computer's own settings (backup folder, devices, clock port; line 141) or club sign-ins. Check before telling users to move that way.
- **The club server** was reviewed from the reference's section 8 only, and lightly.
