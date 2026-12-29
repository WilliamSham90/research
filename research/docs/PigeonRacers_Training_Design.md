# PigeonRacers — Training (design)

**Current design (version 2), 16 November 2026.** The **Training** part of the Windows app and of the club server: logging road training (tosses), flying round the loft, each bird's work and how it came home, and where you train from. Built in app 1.0.6 and club server 1.0.2. The owner asked the advisor to make the open choices (15 Nov 2026); they are under **Decided**. GPS tracks and a forecast are left out (**Left out on purpose**).

Related documents, which this one follows and never contradicts:
- `PROJECT_BRIEF.md`: requirements and rules.
- `PigeonRacers_DB_Design_v2.md`: the local database ("the local design"). Its conventions (base columns, the Bin, link kinds, units, "the database only grows") apply to every table here.
- `PigeonRacers_Club_DB_Design_v2.md` ("the club design") and `PigeonRacers_ClubServer_DB_Design.md` ("the server design").
- `PigeonRacers_Security_Checklist.md`: the new checks are in **Security and privacy**.

---

## The idea in one minute

- **One new sidebar group, Training,** with three pages: **Training log** (tabs Planned, Tossing, Loft flying), **Fitness** (each bird's work) and the **Liberation map** (where you train from, drawn round the loft).
- **Words on the pages (8 Dec 2026, a fancier's feedback):** a release point is a **liberation point**, as clubs say, and road training is **Tossing**. This document's "release point" means a liberation point.
- **A training toss stays a race record.** The local database already has `Races.IsTrainingToss`. Training gets its own pages over those same rows, with five small added columns, instead of a second home for the same thing. Stations, the basket list, weather, velocity, clocks, teams, the Bin, import and export all work as they do today.
- **Flying round the loft is new:** two small tables (`LoftFlights`, `LoftFlightBirds`).
- **The route** is the release point and its line home (distance and direction, worked out). A GPS ring's recorded track is left out until a real ring's file is in hand.
- **Training records never leave the computer.** They are a fancier's own business and a competitive secret. The club server only organises **club training flights**: the date, the release point, the liberation time, and how many birds each member is sending. Two server tables.
- **Facts, not a score.** The app shows what each bird did and flags what needs a look. It never invents a "fitness number".

---

## What the research says, and what it changed

Summarised from fanciers' guides, national bodies and tracking studies (links under **Sources**). The guides disagree on numbers, so the app records what the fancier does and never enforces a schedule.

| Finding | Where it comes from | What the design does with it |
|---|---|---|
| Road training is a gradual ladder. One American Racing Pigeon Union guide lists 10, 12, 15, 20, 25, 30, 40, 50, 60 and 70 miles and at least twenty tosses before a first 100-mile race; the RPRA's beginner guide starts at 1–2 miles and builds to 20. | ARPU, RPRA | **Plan a ladder** makes a run of planned tosses. A step more than double the team's longest recent toss gets a warning. |
| Move on only after good tosses; after a bad one, step back and repeat. | ARPU; one fancier guide asks for three good tosses a point | After a toss with losses or many late birds, the app offers **Repeat this toss**. |
| Old birds' schedules are built backwards from the race dates. | ARPU | Fitness shows each bird's longest recent flight beside the next race's distance. |
| What to write down for each toss: date, release point, distance, release time, weather and wind, which birds, when each came home, and whether it trapped quickly, came late or came the next day. | Several guides; the classic paper sheet has rings down the side and a mark per toss | These are the toss's fields. "Late", "next day" and "condition on return" are added to the entry. |
| Many fanciers don't time every bird in training. | The paper-sheet practice | A bird can be **home without a time** (`Returned`), and **All home** closes a toss in one click. |
| Single-up and small-group releases are common, to make birds find their own way. | Fancier guides | Each bird can have its own release time, and velocity uses it. |
| Loft flying: commonly 30 to 60 minutes, once or twice a day; widowhood cocks about an hour twice a day in one account, 90 minutes four mornings a week in another. Fanciers judge form by how the birds fly. | ARPU widowhood sheet, other guides | A loft flight is its minutes, which team, and **how they flew**. No "right" number is built in. |
| Road training once or twice a week between races is typical. | Fancier guides | Fitness counts tosses in 7, 14 and 28 days. |
| Don't release into rain, heavy wind or fog; check the release point **and** the line home. The RPRA publishes no numeric limits. | RPRA weather reporting, guides | Warnings on the weather words the app already has (fog, heavy rain, storm, snow, poor visibility) and on heat above a setting. Never a block. |
| ETS clocks have a training mode: the Benzing M1 registers every bird for a training, lists arrived and missing, and works out velocity from a typed distance and release time. | Benzing M1 manual | Arrivals for a toss come in exactly as a race's do (typed, or from the maker's export file where the race pages read one). No new clock code. |
| Released again and again from one place, pigeons settle on their own fixed route, and get more direct over the first few releases; pairs and groups learn faster. | GPS studies (Oxford group; Taylor et al. 2017) | **Training points** shows how often each point was used. |
| GPS rings exist for fanciers (AviRings, Skyleader). They store a flight and show route, speed and height in the maker's own software. I could not confirm which file formats they export. | Makers' and resellers' pages | Tracks are left out until a real file from a real ring is in hand. |

---

## The name, and where it sits

**Call it Training.** It is the fanciers' own word everywhere ("training toss", "road training", "training flight"). "Practice flying" isn't used in the sport, and "Fitness" is one page inside it.

- **The sidebar:** Home · Birds · Breeding · Health · **Training (Training log, Fitness, Liberation map)** · Races · Money · Club. Training sits before Races, as it does in a season.
- **A phone-sized window:** Training is under **More**.
- **All races** keeps training tosses, as older versions show them there; its Kind filter (Races and tosses, Races only, Training tosses only) starts on **Races only**, and shows both when opened from a station. The "Training toss" tag stays.
- **Home:** *Needs your attention* gains a **Training** card: the birds not back from a toss, else the next planned toss, with the last 7 days' tosses and loft minutes. *Next race* and the season's race figures leave tosses out.
- **A bird's page** gains a **Training** section (its tosses, races and loft flights, with a small line of its toss velocities); an archived bird's page, which has tabs, a **Training** tab.
- **The Bin** names where a training record came from as **Training**.

---

## What lives where

| Place | Holds |
|---|---|
| This device: SQLite | Training tosses (`Races`, `RaceEntries`, `RaceWeather`, as today, with added columns), `LoftFlights`, `LoftFlightBirds`. |
| Club server | `TrainingFlights` and `TrainingBaskets`: a club's organised training flights and a **number of birds** per member. Never which birds, never times, never results. |
| Nowhere | A fitness score. A weather forecast. A map from the internet. |

---

## Local database: added columns

All nullable, so the database only grows and every older version keeps working. Added columns take no database check (the local design's rule); their rules are the app's.

### `Races` (local design table 9)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `TeamId` | `TEXT` (GUID) | A value, not a database link | Yes | The team a toss is planned for. It fills the basket list. An existing table can't gain a link without being rebuilt, and the database only grows, so the app checks the team, a binned team shows as "(in the Bin)", and purging a team clears it here. |
| `ReleaseMethod` | `TEXT` | | Yes | `Flock` / `SmallGroups` / `SingleUp`. Empty = not said. |

### `RaceEntries` (local design table 10)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `ReleasedAtUtc` | `TEXT` (DateTime, UTC) | | Yes | This bird's own release, in a single-up or small-group toss. Empty = the toss's `LiberationAtUtc`. |
| `ReturnTiming` | `TEXT` | | Yes | `Late` / `NextDay` / `DaysLater`, set by the fancier for a bird home without a time. Empty = nothing noted. For a timed bird it is worked out (see **Calculated values**). |
| `ConditionOnReturn` | `TEXT` | | Yes | `Fresh` / `Normal` / `Tired` / `Injured`. |

`Status` gains one code, **`Returned`**: home, time not taken. A new code in a fixed list needs no migration, and the checks already there allow it (no arrival time, no position). Older versions show it as "Other".

**Rules**

- *App blocks:* `ReleasedAtUtc` before the toss's `LiberationAtUtc`, or after the bird's `ArrivalAtUtc`. A team, a release method or a bird's own release time on a real race (they are for tosses).
- *App warns:* the bird wasn't an open member of the toss's team that day (the same warning `RaceEntries.TeamId` has today).
- *Velocity:* `DistanceMeters ÷ minutes(corrected arrival − the bird's own release, or the toss's liberation − night hours)`. `ReleasedAtUtc` joins the inputs of the one domain service that recalculates it, so no screen can forget.
- *On the toss's page,* a bird that came home `Injured` offers **Add a treatment** (the Health form, for that bird), and a missing bird (`Lost`) offers **Record as lost** (the Distribution form, for that bird, as a loss). Nothing else changes: birds often come home days later, so nothing is done silently; when one does, the entry becomes `Returned` with `DaysLater`, or `Clocked`.
- *Entries made from a toss's basket* get `RaceEntries.TeamId` from the toss when the bird is in the team that day; an extra bird ticked in flies with the team but isn't counted in it.

---

## Local database: new tables

Both are soft-deletable and follow the local design's conventions.

### 25. LoftFlights (`LoftFlights`)

One time the birds flew round the loft.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | From `BaseEntity`. |
| `FlightDate` | `TEXT` (Date) | Indexed | No | The day, in the app's time zone. |
| `StartedAtUtc` | `TEXT` (DateTime, UTC) | | Yes | When they went out, if noted. |
| `DurationMinutes` | `INTEGER` | | No | How long they flew. |
| `TeamId` | `TEXT` (GUID) | **FK → Teams.Id** (optional link) | Yes | Which team flew. Empty = the loft, not said which birds. |
| `BirdsOut` | `INTEGER` | | Yes | How many went out, if counted. |
| `ExerciseType` | `TEXT` | | No, default `Free` | `Free` (out as they please) / `Flagged` (kept in the air). |
| `FlightQuality` | `TEXT` | | Yes | How they flew: `Ranging` (went off out of sight) / `Keen` / `Normal` / `Reluctant` (kept landing). |
| `Notes` | `TEXT` | | Yes | Private, as every note. |

- *Database enforces:* `CHECK (DurationMinutes BETWEEN 1 AND 1440)` and `CHECK (BirdsOut IS NULL OR BirdsOut >= 1)`.
- *App blocks:* a `StartedAtUtc` whose local day is more than a day from `FlightDate`.
- *App warns:* more than 180 minutes (usually a typo), and a second flight for the same team that overlaps one already there.
- *Two flights a day* (morning and evening) are two rows.

### 26. LoftFlightBirds (`LoftFlightBirds`)

Only the birds worth a note on a loft flight. A flight where everything went as usual has no rows here, which is what keeps logging it to one click.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `LoftFlightId` | `TEXT` (GUID) | **FK → LoftFlights.Id** (owned), partial unique with `PigeonId` | No | |
| `PigeonId` | `TEXT` (GUID) | **FK → Pigeons.Id** (owned), partial unique with `LoftFlightId` | No | |
| `Outcome` | `TEXT` | | No | `StayedIn` / `LandedEarly` / `LateBack` / `NotBack` / `Injured`. |
| `Notes` | `TEXT` | | Yes | |

- *Database enforces:* unique `(LoftFlightId, PigeonId) WHERE IsDeleted = 0`.
- *App blocks:* a `PedigreeOnly` or archived bird.
- *`NotBack`* (a hawk, or a bird that went with a passing flock) is treated as a toss's `Lost` is: shown as missing, with **Record as lost**. *`Injured`* offers **Add a treatment**.

### The Bin

Added to the local design's tables:

| When you bin… | These go to the Bin with it |
|---|---|
| a `Pigeon` | also its `LoftFlightBirds` |
| a `LoftFlight` | its `LoftFlightBirds` |

- `LoftFlights.TeamId` is an optional link and `Races.TeamId` a value, so binning a team is never blocked by training; the pages show the team as "(in the Bin)". Purging a team clears `Races.TeamId` for its tosses first.
- **Purge order:** `LoftFlightBirds` before `LoftFlights`; `LoftFlights` before `Races`, `Teams` and `Pigeons`.
- **Where it came from:** a training toss, or a toss's entries binned alone, and a loft flight are named as from **Training**.
- **Archive is a lock:** an archived bird's entries and loft-flight notes can't be changed, as its other history can't.

### Settings (`AppSettings`)

| Key | Default | Meaning |
|---|---|---|
| `Training.LateAfterMinutes` | `30` | A timed bird is late when it took this much longer than the toss's fastest bird. |
| `Training.RestDaysWarn` | `7` (`0` is off) | Fitness flags a bird with no flight for this many days. |
| `Training.HotAboveC` | `30` (−20 to 60) | The heat warning before a toss. Stored in °C, typed and shown in the person's unit. |
| `Training.LoftFlightStartedAtUtc` | none | "Birds out since 07:10", so the timer survives closing the app. This computer's own: never exported. |

The first three are the person's own choices, under **Settings → General**, and go in an export's settings.

---

## What the pages do

Every page follows the app's look: a title row with its main button, filters in a card, the list in its own box with its count, ticks, **Export** and Delete, and adding or changing in a popup. The Training log's three lists can each show as a month calendar instead (**Show as: List | Calendar**, the brief's **List or Calendar**): a toss on its day (it opens its page), a loft flight on its day (it opens its Edit popup); Next match goes back in time on Tossing and Loft flying and forward on Planned, as each list is ordered.

### Training log → Tossing

The tosses flown or still out: date, release point, distance and direction, team, sent, home, late, missing, fastest and average velocity, wind (the word and an icon, never colour alone). Filters: season, team, release point, age group, state (birds still out, done, missing or late birds). **Add a toss** opens the toss form; a toss for today then opens its own page, to basket the birds.

**A toss, step by step.** The state is worked out from the records, not stored:

1. **Planned.** A date today or later, a release point and usually a team, with no release time. It has a reminder (`RaceReminder`, as a race has).
2. **Basket.** Tick who goes. The team's open members are ticked to start with; ticking makes entries (`Sent`). **Before you go** shows its warnings (below).
3. **Released.** **Released now** stamps the time, or type it, with how they go (all together, small groups, one at a time); the basket is saved as they go. For small groups or one at a time, **Release first** lets the first bird go and **Release next** stamps the next, each bird's own time. The weather is the race page's (**Weather and clocks**), with the wind suggestion it already has.
4. **Home.** **All home** (one confirmation) marks every bird still out as `Returned`. Or, bird by bird, **Home now** (`Clocked`, asking first when the velocity would be unusual, as after a click too soon) or **Home** without a time (`Returned`). Then the exceptions, in each bird's **Edit**: the time, late, next day or days later, condition, missing.
5. **Done.** Nothing is still out. The summary reads "24 sent, 23 home (2 late), 1 missing. Fastest 1,312 m/min, average 1,240."

- A toss whose day has passed with no release time and nothing home is **Not flown**, with **Move to another day** and **Delete**.
- **Not back, then not recorded:** a bird still out counts as **not back yet** for 14 days after its toss; after that it is **not recorded**, the toss counts as done, and nothing flags it. Before 1.0.6 a bird home without a time could only stay `Sent`, so on an older toss `Sent` means nobody wrote it down; an older toss with birds on it and no release typed counts as flown, not as Not flown. **Home** (without a time) and **Edit** still record such a bird; **Home now** is only offered while birds are out.
- A toss shows its basket and the release only while it is planned; once flown, with or without a release typed, it shows its birds.
- A toss's distance is measured from its release point to the loft when left empty; without the loft's position, the person is told to add it under Settings, Lofts.
- A bird still `Sent` after the day shows as **not back yet**, on the toss, on Fitness and on Home, until it is marked home or lost.
- **Add a liberation point** in the toss form links to Races, **Liberation points**, where it is added. Liberation points are `Stations`, the races' and the tosses' alike, nearest first in the form.
- **Cost:** fuel goes in Money as it does today (purpose Travel, linked to the toss by `FinanceEntries.RaceId`). Nothing new.

**Before you go** (warnings only; fanciers know their birds):

| The app says | When |
|---|---|
| "Blue Boy is on a course until 14 Nov." | A treatment's `DateAdministered` and `CourseDays` cover the toss day, for that bird or the whole loft. |
| "Blue Boy is entered for Thurso on Saturday." | The bird is in a race, or another toss, within 2 days. |
| "Blue Boy came home tired on Tuesday." | Its last flight's condition was `Tired` or `Injured`, or it is still not back. |
| "A big step: 80 km, and this team's longest toss in 28 days is 32 km." | The distance is more than double. |
| "Fog at the release point." / "30 °C or more." | The weather typed in is fog, heavy rain, storm, snow or poor visibility, or the temperature is at or over `Training.HotAboveC`. |

Shown above the basket before release, and asked about once more when **Released now** is pressed.

**After a poor toss** (a bird missing, or more than a quarter late): "Fanciers usually repeat a distance before going further. **Repeat this toss**". It copies the release point, distance and team to a new planned toss on a day the person picks. **Repeat this toss** is on every finished toss's page too.

### Training log → Planned

Tosses to come, soonest first, then those not flown, each with **Move** and **Delete**. **Plan a toss** is the toss form for tomorrow. **Plan a ladder** is a popup: a team, the first day, which days of the week, and release points (nearest first in the lists) with how many times at each, 1 to 20, at most 60 tosses in all. It makes that many planned tosses, one a day on the chosen days, each to move or delete on its own. There is no plan table: a plan is its tosses.

### Training log → Loft flying

The list of loft flights: day, time, minutes, team, how they flew, notes on birds. Filters: dates, team, type.

- **Add a loft flight** is a short popup: day (today), when they went out (optional), minutes, team (the last one used), kind, how they flew, birds out, notes. **Log again** on any row copies it to today, without its notes on birds.
- **Birds out** starts a timer (`Training.LoftFlightStartedAtUtc`, shown as "Birds out since 07:10"), and **All in** opens the popup with the minutes and the time they went out filled in.
- **Birds to note** in the popup adds `LoftFlightBirds` rows: stayed in, landed early, late back, not back, injured.

### Fitness

One row for each bird you keep (not archived, not pedigree-only), for the last 7, 14 or 28 days or the season, filtered by team.

| Column | From |
|---|---|
| Last flight, and days since | The latest of its tosses, races and its teams' loft flights. |
| Tosses, and kilometres on the road | Its toss entries that were sent. Races are counted beside them, apart. |
| Longest flight | Its longest toss or race in the period, beside the next race it is entered for. |
| Loft minutes | The loft flights of the teams it was an open member of that day, less any it `StayedIn`. Flights with no team count for the loft's totals only. |
| Home on time | Of the flights it was sent on, the share it came home from without being late. |
| Average velocity | Timed tosses only, with how many, and each toss's wind beside it on the bird's own page. |
| Flags | **Not back** · **Late 2 of last 3** · **Tired** or **Injured** last time · **On a course** · **No flight for 9 days**. Each a word with an icon. |

- **No score and no "ready" verdict.** Nothing published gives a formula that would be honest, and a tailwind alone can add hundreds of metres a minute. The figures and flags are for the fancier to judge.
- **Velocities are never "corrected" for wind.** The wind is shown beside them instead.
- **A bird's Training section** (a tab on an archived bird's page) lists its flights by day, with a small line of its toss velocities drawn by the app itself (inline SVG, no chart package).
- **Filters:** the period, a team (its open members today), flagged birds only, and a search by ring or name.
- **Export:** CSV or JSON of what the filters show. It holds no notes.

### Liberation map

Where you train from, for this season, the last 12 months or every year. A drawing with the loft in the middle and north at the top, rings at round distances in the person's unit (at most four), a dot for each release point tossed from in the period (bigger the more it was used), and the period's race points as hollow squares, so the line of the races shows against the lines trained. Beside it, a table: release point, which way home is ("SSW, 203°"), distance, tosses, birds home of those sent, average velocity, last used.

- Drawn by the app from the coordinates it has (inline SVG). **No map is loaded:** the app loads nothing from the internet (L-19).
- Without the loft's position the table still shows, and the drawing says to add it under Settings, Lofts.
- **No export:** a point's direction with its distance gives away where the loft is (L-47).

---

## Calculated values

Worked out every time, never stored:

- **A toss's state** (Planned, Out, Done, Not flown), with the 14 days of **not back**.
- **Direction:** the bearing from the release point to the loft, from the same geodesic calculation that gives the distance.
- **Late, for a timed bird:** its flying time is more than `Training.LateAfterMinutes` longer than the fastest bird's on that toss. Flying time, not arrival time, so it is right for single-up releases too.
- **Everything on Fitness and the Liberation map.**

Stored, and recalculated by the one domain service: `RaceEntries.VelocityMpm`, now also when `ReleasedAtUtc` changes.

**Worked examples**

- **Single-up:** a 40 km toss. The first bird goes at 07:00, Blue Boy at 07:12, and he is home at 07:52. His flying time is 40 minutes, so **1,000 m/min**, not the 769 that the toss's 07:00 would give.
- **Late:** the fastest bird took 38 minutes and the setting is 30. A bird that took 70 minutes is late (32 behind); one that took 60 is not.
- **Loft minutes:** the widowers flew 45 minutes in the morning and 50 in the evening. A cock noted as `StayedIn` in the evening has **45**.

---

## Import, export and backups

- **Tosses** travel with races, and the added columns with them: a toss's team and how it was released with the races, a bird's own release, when it came home and its condition with the results. Teams now come in before races, so a toss finds its team; a toss whose team isn't on the computer (in the Bin, or not in the file) comes in without it, never refused. A binned team's name is left out of exports.
- **The training log's toss export** is headed as the races' export (Race day, Race, Station, Kind…), so it imports again as tosses; its loft-flight export is the `loftFlights` list.
- **Export, Everything** gains `loftFlights` and `loftFlightBirds`. **Import** takes them after teams and results: a loft flight is matched by its day, the time it went out and its team; a bird's note by its flight and bird. A loft flight that comes in alone keeps the notes already on it.
- **Notes** only when ticked, as every export. A release point's direction is never exported.
- **A file for a bird's new owner** still leaves training out, as it leaves tosses out today.
- **Backups** hold everything, since it is all in the records file.

---

## Club training flights (the club server)

Many clubs run a transporter to a training point in the weeks before and during the season. This is the one part of training the server has a job in: saying when and where, taking bookings, and giving the liberation time.

**The server holds no training results.** Not which birds went, not when any came home. Each member keeps that on their own computer.

### 60. TrainingFlights (`TrainingFlights`)

A club's organised training flight. Its own table, not a kind of `Races`: races feed result sheets, standings, checkouts, boards and linked servers, and a separate table can't leak into any of them.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | The club. |
| `StationId` | `uniqueidentifier` | **FK → Stations.Id** | No | The release point. |
| `Name` | `nvarchar(150)` | | No | |
| `FlightDate` | `date` | | No | |
| `Status` | `nvarchar(30)` | | No, default `Planned` | `Planned` → `BookingOpen` → `Basketed` → `Liberated` → `Finished`, or `Cancelled`. |
| `LiberationAtUtc` | `datetime2(3)` | | Yes | Typed by an official from the convoyer's call. |
| `Note` | `nvarchar(500)` | | Yes | Plain text for members: "Basketing Friday 18:00 at the clubhouse." |
| `CancelledAtUtc` | `datetime2(3)` | | Yes | |
| `CancelledFromStatus` | `nvarchar(30)` | | Yes | So the recycle bin brings it back as it was. |
| `UpdatedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* `CHECK (Status NOT IN ('Liberated', 'Finished') OR LiberationAtUtc IS NOT NULL)`.
- *Index:* `(OrganizationId, FlightDate)`.
- *API blocks:* a liberation time more than 2 days from `FlightDate`, or in the future.

### 61. TrainingBaskets (`TrainingBaskets`)

How many birds one member is sending on one training flight.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | |
| `TrainingFlightId` | `uniqueidentifier` | **FK → TrainingFlights.Id**, unique with `MembershipId` | No | |
| `MembershipId` | `uniqueidentifier` | **FK → Memberships.Id** | No | |
| `BirdCount` | `smallint` | | No | |
| `Status` | `nvarchar(30)` | | No, default `Booked` | `Booked` / `Basketed` / `Withdrawn`. |
| `UpdatedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* unique `(TrainingFlightId, MembershipId)` and `CHECK (BirdCount BETWEEN 1 AND 1000)`.
- Both tables carry `OrganizationId`, so the query filter and row-level security hold them to their club. Neither is temporal, and neither holds personal data (only Ids), so erasing a member changes nothing here.

### Rules

- **A club's own members only,** in this first version.
- **Booking** is open only while the flight is `BookingOpen`. A member sets, changes or withdraws **their own** number; who they are comes from the sign-in token. It needs an active membership, and nothing else: no registered birds, no verified loft, because nothing official comes of it.
- **Basketing night:** an official ticks each basket as it arrives and corrects the number to what was brought.
- **Never** on the club's board, the public web board, a linked server, a result sheet or a standing.
- **A read-only server** (its licence isn't active) shows training flights and refuses new ones and bookings, as with everything else.
- **The recycle bin:** a cancelled training flight is treated as a cancelled meeting is: restored while its day hasn't passed, gone for good the Bin's days on. It is not an official record.
- **Download my data** includes a member's own bookings. The club's export includes its training flights and each one's total.

### The API (added to `/api/v1`, nothing changed)

| Call | Who | What |
|---|---|---|
| `GET /api/v1/clubs/{id}/training` | An active member | Training flights from 30 days back onwards: name, day, release point (name and coordinates), state, liberation time, note, the total birds booked, and the caller's own basket. An official also gets each member's basket, by display name. |
| `PUT /api/v1/clubs/{id}/training/{flightId}/basket` | A member, for themselves | `{ birdCount }`. Safe to repeat. `DELETE` withdraws. |
| `POST` and `PUT /api/v1/clubs/{id}/training`, and `…/{flightId}/status` | An official | Plan and change a flight; open booking, basket, liberate (with the time), finish, cancel. |
| `PUT /api/v1/clubs/{id}/training/{flightId}/baskets/{membershipId}` | An official | Basketing night: the number brought, and `Basketed`. |

All of it under the server's existing rules: DTOs, validate and reject, plain text, limits, `rowversion`, the audit log for officials' actions.

### Who can do what (added rows)

| What | Member | ClubOfficial | ServerAdmin |
|---|---|---|---|
| See the club's training flights, the total booked and their own booking | Yes | Yes | Yes, on the portal |
| Book, change or withdraw their own basket (a number of birds) | Yes | Yes | — |
| Plan, open, basket, liberate, finish and cancel training flights; see and correct each member's basket | — | Own club | Yes, on the portal |

A regional union's officials don't see a member club's training flights: they aren't among what a union reads.

### In the app and on the portal

- **A club's own menu** gains **Training**, after Races, in the app and on the portal. Read live, never kept on the device, like every club page.
- **On the portal,** for the club's officials and server admins: the list from 30 days back, **Plan a training flight** (name, one of the club's stations, the day, a note for members), and each flight as a popup to move it on (open booking, basketing done, liberated with the time in the club's own zone, finished, or a step back), to set each member's basket on basketing night or add one for a member who brought birds without booking, to change it, and to cancel it (a red button, confirmed).
- **In the app, a member** sees what's coming, books a number while booking is open (changes it, or withdraws), and after liberation reads the time and "52 km from your loft, flying NNE". The distance is worked out on the device from the member's own loft, which the server isn't asked about. An official sees each member's basket, and plans flights on the portal.
- **Add to my training log** (once basketed) copies the flight into the member's own records as a toss (release point by name, day, liberation time, `ClubConnectionId` and `ClubRaceId`, so doing it again updates the same toss, keeping a liberation typed there while the club has none). They tick their own birds there. Nothing about those birds goes back. Without the loft's position, they are told to add it first.
- **Reminders:** with the connection check, each coming flight the member has booked becomes a reminder on the computer (`NotificationType = ClubTraining`, a key made from the connection, the flight and its day), at 18:00 the evening before, following a move or a cancellation, as meetings do. Once liberated, a line under the bell gives the time.
- **A server before 1.0.2** has no training and answers 404: the app's page says the club's server needs updating, and the sync goes on quietly.

No device tables are needed.

---

## Security and privacy

What is new to protect: a second kind of home location (a release point's direction and distance), and a new kind of club record.

1. **Training stays on the computer.** Tosses, loft flights and notes on birds are never sent to a club server, by any call. The only thing that goes is a number of birds for a club training flight, when the member books.
2. **A release point's direction with its distance is the home location,** as together with the release point they give the loft's position. The direction is shown, never exported; the Liberation map has no export.
3. **Nothing is loaded from the internet** to draw a route: no map, no forecast.
4. **Logs** never hold coordinates, as today.
5. **On the server,** a booking is the member's own, a club sees only its own flights (query filters and row-level security), and a training flight can't reach any official record.

**Checks in `PigeonRacers_Security_Checklist.md`** (the next free numbers; S-86 to S-90 had gone to the website and the customer portal):

- **L-46 Training records stay on the computer.** *Check:* watch the network while logging tosses and loft flights; nothing is sent. Booking a club training flight sends one number.
- **L-47 A release point's direction counts as where the loft is.** *Check:* export Everything and the training log's lists with the default ticks; no bearing or loft coordinate is in the files.
- **S-91 A training flight makes no official record and stays inside its club.** *Check:* tests that a training flight makes no race, and that another club's member gets `404` for it; row-level security, as the program's own database user, shows it to its club only.
- **S-92 A booking is the member's own.** The member comes from the token; other members see only the total; only the club's officials see each basket. *Check:* a plain member's reply holds no other member's basket; officials' calls are refused to a member.

---

## Build order

Small steps, each checked before the next, as the brief asks.

Steps 1 to 6 are built (app 1.0.6, server 1.0.2), the app's database changes in one migration (`20261115191512_Training`: five added columns and two tables) and the server's in one (`TrainingFlights`).

1. **The Training group over what exists.** Training log → Road training; the basket, **All home** and the `Returned` status.
2. **The five added columns.** Team and release method on a toss, a bird's own release time (and the velocity service), when it came and its condition. The Planned tab, **Plan a ladder**, **Before you go**, **Repeat this toss**.
3. **`LoftFlights` and `LoftFlightBirds`.** Loft flying, the timer, the Bin's new rows, import and export.
4. **Fitness,** the bird's Training section and Home's card. All worked out.
5. **Training points.**
6. **The club server:** `TrainingFlights`, `TrainingBaskets`, the API, the portal's page, the app's club page, **Add to my training log**, reminders.

GPS tracks are left out (**Left out on purpose**).

---

## Decided

The owner asked the advisor to choose (15 Nov 2026):

1. **The name:** Training.
2. **Tosses stay race records,** with the five added columns.
3. **Club training flights are built,** with a number of birds only.
4. **The defaults:** late after 30 minutes, a flag after 7 days without a flight, the heat warning at 30 °C, each changeable under Settings, General.
5. **GPS tracks are out** (no `FlightTracks` until a real ring's file is in hand).
6. **No forecast.**

## Advice kept for later

1. **Make logging quicker than a notebook, or it won't be kept up.** A normal morning's toss takes about nine clicks from adding it to All home; a loft flight with the timer three; **Log again** one. Cut fields before adding any.
2. **Don't add a fitness score.** A made-up number looks like knowledge and will be wrong in a tailwind.
3. **Keep the server's part as small as this.** Sharing training results between members would turn a private notebook into something fanciers won't fill in honestly.
4. **A forecast in the app would be its first call to an outside service that carries a location,** against L-19 and L-39 as they stand. If it comes, make it opt-in and send the release point's coordinates only, never the loft's.
5. **This is the feature a phone app would help most.** The fancier is at the release point with a phone, so **Released now** will mostly be typed in afterwards. When the MAUI app is started, releasing from the phone is the first thing to give it.
6. **In the existing design:** a race export holds each release point's coordinates and the distance to the loft. Three such races are enough to work out where the loft is, even with the loft's own coordinates left out. Worth a look under L-06, apart from this work.

## Left out on purpose

- **GPS tracks** (a `FlightTracks` table, reading GPX and KML, the track drawing, a track's efficiency and **Save as GPX**): until a real file from a real ring is in hand. When built, a GPS file is untrusted data (GPX and KML only, a size limit, DTDs prohibited, every point checked), a track counts as where the loft is, and it gets its own L- check.
- A fitness or form score, and wind-corrected velocities.
- A weather forecast and a map from the internet.
- Reading a clock's training list directly (the clocks' open decision covers it).
- Makers' own GPS formats, and tracks for loft flying.
- Weather on a loft flight (its notes take it), and ticking every bird for a loft flight (a team says who flew).
- A day-by-day diary view, and a plan as a record of its own.
- A training flight run by a union for its clubs, a limit on birds for a transporter, and fees (entry fees are already an open decision).
- A step in the welcome tour.
- Rules on when birds may be released at all (for example avian influenza controls): the app can't know them.

## Sources

Read as search summaries; I did not open every page in full, and the fanciers' guides are opinion, not rules.

- American Racing Pigeon Union, young bird guide: <https://pigeon.org/pages/pdf-beginner/6PACKYOUNGBIRDYELLOW.pdf>
- American Racing Pigeon Union, old bird guide: <https://www.pigeon.org/pages/pdf-beginner/OLDBIRDGOLD.pdf>
- American Racing Pigeon Union, widowhood sheet: <https://www.pigeon.org/pages/pdf-beginner/WIDOWHOOD.pdf>
- RPRA, a beginner's guide: <https://www.rpra.org/about-rpra/getting-started/a-beginners-guide/>
- RPRA racing handbook, weather reporting: <https://www.rpra.org/racing-handbook/weather-reporting/>
- Pigeonbasics, training articles and the record sheet: <https://pigeonbasics.com/articles/article43.html>, <https://pigeonbasics.com/articles/article46.html>
- Homing pigeons training (old birds; beginners' guide): <https://sites.google.com/site/homingpigeonstraining/racing-pigeons-training>, <https://sites.google.com/site/homingpigeonstraining/beginers-guide>
- Widowhood explained: <https://bestpigeons.com/widowhood-explained>
- Farmer's Weekly, fitness tips for racing pigeons: <https://www.farmersweekly.co.za/animals/pigeons/fitness-tips-for-racing-pigeons/>
- What to do if a racing pigeon doesn't return: <https://vetverified.com/articles/what-to-do-if-your-racing-pigeon-doesnt-return-home>
- A club's training flight notices: <https://www.victoriafallswcpr.com/news.php?id=723>
- Benzing M1 fancier manual (training): <https://manualshive.com/en/manual/benzing/m1/2735673?page=28>
- Taylor et al. 2017, Journal of Experimental Biology (route familiarity over 20 releases): <https://sjportugal.com/wp-content/uploads/2013/06/taylor-et-al-2017-jeb.pdf>
- GPS studies of route learning and flocks: <https://pmc.ncbi.nlm.nih.gov/articles/PMC4013699>, <https://pmc.ncbi.nlm.nih.gov/articles/PMC8595992>, <https://pmc.ncbi.nlm.nih.gov/articles/PMC3913685>
- An early GPS logger and its analysis software: <https://archive.measuringbehavior.org/events/mb2000/program/abstracts/lipp2.html>
- AviRings GPS: <https://gps.avirings.com>

---

## Change log

Newest first.

### 2026-12-08 — List or Calendar (owner's request)
- **The Training log's Tossing, Planned and Loft flying** can each show as a month calendar, remembered per list on this computer (**What the pages do**; the brief's **List or Calendar**). No change to what is stored.

### 2026-12-08 — A fancier's words, and average velocity (decided by the advisor at William's request)
- **Words on the pages** (Rene's feedback): Training log's Road training tab is **Tossing**; Training points is the **Liberation map**; a toss's release point is a **liberation point**. Routes, codes and export keys are unchanged.
- **Average velocity** (Fitness, tosses, the Liberation map) is the total distance over the total flying time of the timed flights, never the mean of their velocities (Research R-40).

### 2026-11-16 — Current design, as built (app 1.0.6, server 1.0.2)
- The owner asked the advisor to make the open choices (**Decided**): the name Training, tosses stay race records, club training flights with a number of birds, the defaults, GPS tracks and a forecast out. `FlightTracks` and reading a GPS file moved to **Left out on purpose**.
- Not back for 14 days, then not recorded (the advisor's final review, after opening a 1.0.5 loft in 1.0.6): older tosses read as flown. A club training flight's reminder stays on the computer, out of reminder emails.
- As built: `Races.TeamId` is a value, not a database link (an existing table can't gain one without a rebuild); purging a team clears it. A bird's page has a Training section, an archived bird's a tab. Home has a Training card. Record as lost and Add a treatment are on the toss's page. Training points has no export.
- Import and export: teams come in before races; a toss whose team isn't here comes in without it; a binned team's name stays out of exports.
- The club side as built: the portal's page, the app's page, the 18:00 reminder the evening before, a server before 1.0.2 told apart by its 404.
- The checks are L-46 and L-47 (directions), S-91 and S-92: S-86 to S-90 had gone to the website and the customer portal.

### 2026-11-15 — First version (proposed)
- The Training group, the added columns on `Races` and `RaceEntries`, `LoftFlights`, `LoftFlightBirds`, `FlightTracks`, and the club server's `TrainingFlights` and `TrainingBaskets`. Nothing built.
