# PigeonRacers — Club Server Database Design

The central database behind club features. It is the server-side companion to `PigeonRacers_Club_DB_Design_v2.md` (what the app keeps on the device) and `PigeonRacers_DB_Design_v2.md` (the free, local loft database). It follows the decisions in `PROJECT_BRIEF.md`: SQL Server for the club server, first-party Microsoft packages only, and apps that talk to a separate online API, never to this database directly. The same program runs on Azure, on a Windows server or on Linux with Docker, so a club or federation can host its own copy. Every copy runs on a signed licence from your licence server (see **Licensing**).

Every change is recorded in the **Change log** at the end.

---

## Short answers

| Question | Answer |
|---|---|
| Which database does the club server use? | **SQL Server**, as `PROJECT_BRIEF.md` decided. On Azure, **Azure SQL Database**. On your own or a club's server, **SQL Server 2025 Express**, which is free, holds up to 50 GB and runs on Windows, Linux and Docker. See **Database for low-cost hosting**. |
| Where can the club server run? | **Azure, a Windows server, or Linux with Docker.** It is one program with the same database everywhere. Only secrets, backups and certificates are set up differently. See **Where the club server runs**. |
| Should the local app keep SQLite? | **Yes.** It is the right tool for a single-user, offline app on Windows, macOS, iOS and Android, and the brief already settles this. See the comparison below. |
| Can it handle 5,000+ entries per race and many races? | **Yes, easily.** A season of 200 races × 5,000 birds is 1 million entries. This design was tested with that many on SQL Server LocalDB. See **Capacity**. |
| The same bird flies in different races. Is that covered? | **Yes.** `RaceEntries` is one row per bird per race, so a bird can be in any number of races. One flight can also count in several result sheets (club, federation, combine) without being entered twice. See **How one bird races in many races**. |
| Licensing | The local app stays free and contains **no licence code at all**. **One signed licence per club server covers the whole installation and every club on it.** It comes from your licence server, renews every 14 days, lasts 30, and can't be edited or extended in the server's database. Prices are 0 for now. A newly activated server gets a 7-day trial, and a missed payment gets 14 days' grace, with email reminders to the server's admins. A server that stops paying keeps read-only access to its clubs' data for ever, and carries on as before once it pays again. See **Licensing**. |
| Should apps talk to the API or straight to the database? | **The API, always.** A database password inside an installed app can be extracted by anyone, so every club's data would be exposed. The API keeps the password on the server, checks every request and cleans every input. See **The API**. |
| Can one server connect to another? | **Yes, as equals.** Each side gives the other its own login. Members then see the other server's races and results live, and can ask to enter its races. Only the bird and the race are copied, and only for an entry. See **Server links**. |
| Are there leaderboards? | **Yes.** Per race: the club, federation, section and combine result sheets. Per bird: its whole race history, including races on linked servers. Per season: standings such as ace pigeon and fancier championship. See **Leaderboards**. |
| Will new features break the database? | Not if the rules in **Changing the schema safely** are followed. New paid features are new **rows**, not new columns, and every structural change goes through a versioned API. |

---

## Why SQL Server on the server and SQLite on the device

They do different jobs, and they never talk to each other directly. The apps send JSON to the API, and the API writes to SQL Server. Using two engines costs nothing, because EF Core supports both.

| Need | Device (loft app) | Club server |
|---|---|---|
| Users at once | One person | Hundreds of members and officials, many clubs |
| Works with no internet | Must | Not needed |
| Installation | None: one file in `%AppData%` | Managed service or server |
| Writers at once | One | Many: officials clocking, members submitting birds, results recalculating |
| Backups | App copies the file (see program v2) | Automatic, with point-in-time restore |
| Keeping clubs apart | Not needed | Row-level security per organisation |
| History of every change to results | Not needed | Built-in temporal tables |
| Package rule in the brief | `Microsoft.EntityFrameworkCore.Sqlite` (first-party) | `Microsoft.EntityFrameworkCore.SqlServer` (first-party) |

**Why not something "better" locally?** SQLite handles databases far larger than any loft will ever need (millions of rows, files of many gigabytes), runs inside the app with no installation, and works on every platform MAUI targets. A server database on the device would need installing and running, would break "works offline with no account", and gains nothing for one user.

**Why not PostgreSQL on the server?** Technically it would serve equally well. Its EF Core provider (Npgsql) is a third-party package, though, which the brief rules out. SQL Server keeps the whole stack first-party.

**Editions:**
- **SQL Server 2025 Express** is free, with a 50 GB limit per database, about 1.4 GB of memory for data, and the lesser of 1 CPU socket or 4 cores. That holds roughly 25 million race entries with their results: decades of racing for a server with a handful of clubs. It has no SQL Server Agent, so backups run from a scheduled task (see **Where the club server runs**).
- **Azure SQL Database** is recommended for your own hosted service. Backups and point-in-time restore are automatic, encryption at rest is on by default, and it scales up without code changes. Its free offer (100,000 vCore seconds and 32 GB per database each month) is enough to start.
- **SQL Server Standard** suits a large federation that outgrows Express on its own server.

### Database for low-cost hosting

Clubs may host the server on cheap machines, so the database has to be cheap to run too. **Recommendation: keep SQL Server, and use SQL Server 2025 Express wherever Azure isn't used.**

| Option | Cost | Fits this design? |
|---|---|---|
| **SQL Server 2025 Express** (recommended) | Free. Needs an x86-64 machine, and at least 2 GB of memory for SQL Server itself. | **Yes, completely:** row-level security, temporal history, filtered indexes, and the same migrations and tests. 50 GB per database. |
| Azure SQL Database free offer | Free within its monthly allowance | Yes. A good way to start your own hosted service. |
| PostgreSQL | Free, and needs less memory | Only through a third-party EF Core provider (Npgsql), which the brief rules out. It has no built-in temporal tables, so history would have to be rebuilt, and every migration and test would exist twice. |
| SQLite on the server | Free, a single file | No. It has no row-level security or temporal history, only one process can write at a time, and it doesn't suit many clubs at once. |

- **The real cost is memory, not licences.** A small virtual server with 2 CPU cores and 4 GB of memory runs both the API and SQL Server Express.
- **ARM machines don't work.** SQL Server runs only on x86-64, so cheap ARM servers and a Raspberry Pi are out.
- **One engine keeps one set of migrations, tests and rules.** A second engine would double that work for every future feature. Revisit only if a real customer can't run SQL Server at all.

---

## Where the club server runs

The club server is one ASP.NET Core 10 program. The same build runs in three places, with the same database design.

| | Azure (your hosted service) | Windows server | Linux with Docker |
|---|---|---|---|
| **The program** | Azure App Service or Azure Container Apps | IIS, or a Windows service | Microsoft's `mcr.microsoft.com/dotnet/aspnet:10.0` image, run as its built-in non-root `app` user |
| **The database** | Azure SQL Database | SQL Server 2025 Express or Standard | Microsoft's SQL Server 2025 image (`mcr.microsoft.com/mssql/server`) with `MSSQL_PID=Express` |
| **Secrets** (connection strings, certificate password) | Azure Key Vault | Environment variables readable only by the service account | Docker secrets, or an env file readable only by root |
| **Database sign-in** | Managed identity, no password | Windows authentication for the service account | A SQL login with a long random password, kept as a secret |
| **Data Protection keys** | Azure Blob Storage, encrypted with a Key Vault key | In the database, encrypted with a certificate | In the database, encrypted with a certificate |
| **HTTPS certificate** | Managed by Azure | In IIS, for example from Let's Encrypt | A reverse proxy in front, or Kestrel with a certificate |
| **Backups** | Automatic, with point-in-time restore | A scheduled task (below) | A scheduled job (below) |

**What hosting works:**
- **A virtual private server (VPS) or a dedicated machine** with root access (Linux) or administrator access (Windows) is the minimum. Azure is the managed alternative.
- **Shared web hosting can't run the club server.** That includes cPanel hosting and shared ASP.NET hosting.
  - It can't keep a .NET program running all the time, which the background jobs need (licence renewal, emails, results).
  - It offers no SQL Server or Docker.
  - It gives no command line, which **Setting up a new server and recovering access** needs.

**Smallest machine:** 2 CPU cores, 4 GB of memory and 60 GB of disk, on x86-64.
- **Size the disk at about three times the database:** the data file, its transaction log, and a few days of local backups before they are copied off the machine.
- Express caps the data file at 50 GB, but logs and backups come on top. Grow the disk before the database reaches a third of it.

**Rules that apply everywhere:**
- **The database is never reachable from the internet.** On Docker it sits on an internal network with no published port. On Windows the firewall blocks port 1433 from outside.
- **Nothing secret is built into the image or the program.** Settings come from ASP.NET Core configuration (environment variables or secrets). The licence server's *public* keys are the one thing built in, on purpose (see **Signed licences**).
- **Data Protection keys are kept and backed up.** They encrypt SMTP passwords, server-link logins, checkout keys and authenticator secrets.
  - On your own server they are stored in the database through `Microsoft.AspNetCore.DataProtection.EntityFrameworkCore` (a first-party package with its own `DataProtectionKeys` table), and encrypted with a certificate kept outside the database.
  - **Back up that certificate separately.** Without it, those secrets can never be read again.
- **Backups without SQL Server Agent.** Express has no Agent, so a scheduled task (Windows Task Scheduler, cron, or a small backup container) does the work:
  - a full `BACKUP DATABASE` every night, and every hour a differential (`WITH DIFFERENTIAL`): everything changed since that night's full backup, so each one goes back with that full backup alone, to the hour (owner's request, 14 November 2026). The database uses the simple recovery model, so its log empties itself and needs no backups of its own;
  - the newest 10 of each kind are kept in the backup folder (nightly, hourly, Back up now, before an update), so the backups never fill the disk: the oldest goes as a new one comes, and the nightly backup a kept differential builds on is always among the ten. Each copy is compared with what it copied before it takes its real name, and one that differs is removed and tried again at the next round. The folder is copied to another machine or cloud storage too; on Docker the backup job can also write each copy encrypted (AES-256, the key from a passphrase kept away from the machine) into a folder of its own for that (`compose.offsite.yaml`, off unless chosen), the list of erasures too, each made in the job's own folder and moved into place, and only its own exact names ever removed there (that folder is the less trusted side);
  - a restore to a copy is tested every month, from the copies in the backup folder, as a real restore is.
  - **Settings → Connections → Database** (owner's answer, 14 November 2026) shows where the database is, how the server signs in to it (never the login, its password or the connection itself), whether the connection is encrypted, its version and how full it is (against Express's 50 GB, or Azure SQL's own limit). It is set where the server is installed and never changed in the portal: a wrong value would stop the server and the page that could fix it, a stolen admin sign-in could point the server elsewhere, and the migration, backup and update jobs keep logins of their own.
  - **Settings → Backup** (owner's request and answers, 13 November 2026), on the Docker setup: the backup folder's backups in sub-tabs (Back up now, Nightly, Every hour), **View** (what it holds, how long it is kept, and the steps to put it back, with the file names of the backups it needs) and **Save** (a server admin only, with the authenticator code typed again however recently, picked from the folder's own listing, never cached, audited). **Back up now** asks the `updater` service for a copy-only full backup; the newest 10 are kept, as of every kind. The program reads the folder read-only and can't make or delete a backup itself. There is no restore in the portal: putting a backup back replaces every club's records, so it is done on the server machine. Elsewhere the tab says where the host keeps them.
- **Behind a reverse proxy,** forwarded headers are accepted only from that proxy's address, so the client address and HTTPS state can't be faked.
- **The clock is right.** The machine syncs its time with NTP, because offline race day corrects device clocks against this server (`GET /time`). Docker containers use the host's clock.
- **Health checks:** `/health` (ASP.NET Core health checks) tells Docker, IIS or a monitor whether the API and database are working, without showing any details. `/health/watch` tells an outside monitor whether the server watch (Security 10) last found anything: `ok` (200) or `attention` (503), nothing more, read from what was last found (also `attention` when it hasn't looked for 15 minutes), so an anonymous call starts no work; counted per address.
- **Updating:** back up first, run the migration bundle with the migration login, then start the new version. On Docker the portal's **Update now** does all three through the `updater` service, while the old version keeps serving until the restart; on Windows it is done by hand for now (`PigeonRacers_Domain_Plan.md`, **Club server updates**). Docker images are pinned to exact versions, never `latest`.
- **One copy of the program** runs against a database. Its timed jobs (emails, reminders, standings, links, the licence, clean-up, schedules, alerts), the licence's state, its cached settings, its alert counts and its request limits all live in that one process, so a second copy on the same database would send and work things out twice. Running more than one copy is not supported. The Data Protection keys are kept in the database, so a restarted, updated or restored copy still reads what the last one protected.
- **Row versions:** the database keeps row versions (`READ_COMMITTED_SNAPSHOT`, as Azure SQL does by default), so a page being read never waits for a change being saved. The program's own migration `RowVersions` turns it on (the migration job, or an update's migration bundle; `init-db.sql` doesn't), once. What relied on a reader waiting takes its own lock, right with row versions on or off: every change to a race (its status, arrivals, night hours, clock variations, a device's sync) takes the race's lock first, before its transaction begins, then reads the race again and checks and changes it (result lines keep their history by when their transaction began; a device's sync reads its checkout again too, so a device revoked while it waited syncs nothing, and holds it until it commits (`UPDLOCK`), so a revoke or an official's hand-over made while it saves waits for it). Who may change the race is checked before the lock: another club's official is told "not found" at once and never takes a place in the queue. A download for race day (a checkout), a sync, an arrival, a clock variation and an arrival file are only for the organising club or a club with an approved entry not withdrawn; a clock variation asks again once the lock is held. A standing reads result lines with `READCOMMITTEDLOCK`, so it still waits for a line being written. A person's change that waits more than 20 seconds for the race's lock is answered "Another change to this race is taking a while. Try again in a moment." (409, nothing saved), and at most 8 people wait for one race: the ninth is told so at once, without opening a connection. The timed closing of races and its lost time take each race on its own, in the order they were due, so one that fails holds up no other; they don't wait for a busy race until it is 5 minutes past its time, and wait their turn after that, until the program stops. The lock always goes back: if giving it back fails, or taking it fails or is broken off, its connection is closed for good, which frees it.

---

## Setting up a new server and recovering access

A new server has no accounts, and nothing can be set up over the network. There is no sign-up page for the first account and no "first visitor becomes admin" step, because anyone could reach a page like that before you do.

**The first server admin is created on the machine itself:**

1. **Run the setup command** where the server runs:
   - Windows: `PigeonRacers.Server.exe admin create --email you@example.org --first-name Ann --surname Smith`
   - Docker: `docker compose exec api dotnet PigeonRacers.Server.dll admin create --email you@example.org --first-name Ann --surname Smith`
2. **It prints a one-time setup link.** The command uses the server's own settings, so it reaches the same database. It creates the account with `PlatformRole = ServerAdmin`, and prints a setup link to the terminal only, valid for 24 hours. **It doesn't set `ClaimedAtUtc`:** that is set when the setup link has been used, password and authenticator included. Until then the account can't sign in, and it belongs to no club, which the database allows because `PlatformRole` is set. The link is never logged or emailed, because email may not be set up yet.
3. **The link opens the admin portal's setup page:** choose a password, set up the authenticator app, and save the 10 recovery codes. The link is ASP.NET Core Identity's own password-reset token, so it stops working once used, because setting the password changes the account's security stamp.
4. **The portal then asks for the activation code** (see **Signed licences**) and the email settings.

**Recovering access** when the only server admin has lost both their authenticator and their recovery codes, or their password:
- Run `admin reset-access --email you@example.org` on the machine. It works only for accounts with a `PlatformRole`; everyone else is reset by a server admin in the portal.
- It switches off two-step verification, deletes the authenticator key and recovery codes, ends every session (`RevokedReason = LocalRecovery`) and prints a new one-time setup link. Two-step verification must be set up again before the account can do anything.
- It writes an `AuditLog` row (`ServerAdmin.AccessRecoveredLocally`, with the machine name and the operating-system user), and emails the person if email is working.

**Why this is safe:** anyone who can run commands on the machine can already read the database and its keys, so these commands give them nothing new. Nobody on the network can use them.

- **Keep two server admins.** The portal shows a warning while there is only one.

**Admins on the portal (the Server members page).** Once a server admin can sign in, more are added on the portal, never on a web page anyone can reach:
- **Adding a server admin:** a server admin enters the person's name and email address. The account is made like `admin create` makes one: it can't sign in until its one-time setup link (24 hours, works once) has been used. The link is shown **once**, on the page, to give to the person in person or by phone. It is never emailed or kept.
- **A lost password:** a server admin or club official uses **Forgot your password or can't sign in?** on the sign-in page, and gets a link by email (see **Forgotten password**).
- **A lost phone, or no email:** another server admin makes a new setup link for that server admin or club official (**Make a new setup link**), which does what `admin reset-access` does: two-step verification off, every sign-in ended, the person emailed that it happened (without the link). Nobody makes one for themselves; with no other server admin, it is `admin reset-access` on the machine.
- **Correcting people:** a server admin corrects anyone's names, display name, phone number and address, and the person is emailed (see **Changing a member's details**). The email address is the sign-in, so it isn't changed there.
- **Roles:** a server admin gives or takes the server admin role, never their own, and the last server admin keeps it. The person's sign-ins end, so the new role applies at once; they need two-step verification before the portal lets them in. Who is a club official is decided under **Club members** (see **Who can do what**).
- **Blocking sign-in:** a server admin blocks an account (`DisabledAtUtc`), which ends its sign-ins and refuses new ones, or allows it again. Never their own, never the last server admin, and never a club's only official.
- Every change is written to `AuditLog`.
- **`admin list`** shows the server admins, and whether two-step verification is on for each.

---

## Capacity

| | One race | One season (200 races) | Ten seasons |
|---|---|---|---|
| Race entries | 5,000 | 1,000,000 | 10,000,000 |
| Result lines (≈3 result sheets per flight) | 15,000 | 3,000,000 | 30,000,000 |

- **Race day writes:** 5,000 arrivals over about two hours averages under one write per second. Even bursts of 100 per second are light work for SQL Server.
- **Race day reads:** the busy part is members refreshing results. Results are stored in `ResultSheets`/`ResultLines`, recalculated only when a time changes, and served through ASP.NET Core output caching, so a page view never recalculates anything.
- **Every race query is bounded:** it touches at most one race's entries (thousands of rows, never millions), through the indexes listed under each table.
- **Tested on SQL Server 2025 LocalDB (Express) on a laptop**, with 1,000,000 entries: 200 races, the same 5,000 birds in every race.

  | Operation | Time |
  |---|---|
  | Rank one race into 11 result sheets (federation + 10 clubs, 10,000 lines) | 0.3–0.5 s |
  | Re-rank the 5,000-bird federation sheet after a corrected time | about 0.15 s |
  | One bird's history across all 200 races | under 15 ms |
  | Federation top 100 | under 15 ms |
  | Ace-pigeon standing over 10 races (50,000 result lines, 5,000 birds) | about 0.8 s |

  Times are the range over two runs. Loading all 1,000,000 rows in one go took about 2½ minutes. That is a one-off bulk load; in real use entries arrive a race at a time over a season. A production server is faster than LocalDB.
- **Partitioning** is not needed at this scale. Revisit only if a single table passes roughly 100 million rows.

---

## Conventions (server)

| Kind of value | SQL Server type | Notes |
|---|---|---|
| Primary keys | `uniqueidentifier` | Generated **by the server** with EF Core's default sequential GUID generator for SQL Server. Do not use `Guid.CreateVersion7()` here: SQL Server sorts GUIDs by their *last* bytes, so UUIDv7 values arrive in random order for its clustered indexes. EF Core's generator is built for SQL Server's order. The device apps keep UUIDv7 for their own SQLite rows (program v2). |
| Append-only logs | `bigint IDENTITY` | `AuditLog`, `ErrorLog`, `SignInLog`, `LicenceEvents`. |
| Moments | `datetime2(3)`, always UTC, names end `AtUtc` | Millisecond precision, matching clocking times. Exception: `OfficialArrivalTime` and `ArrivalTimeReportedByRacer` keep the names the club design already uses. |
| Calendar dates | `date` | |
| Money | `bigint` minor units + `char(3)` ISO 4217 | Same rule as the device (program v2). |
| Coordinates | `decimal(9,6)` | About 10 cm precision. |
| Distances / velocity | `decimal(12,2)` metres, `decimal(9,3)` m/min | Exact, so official results never drift. |
| Text | `nvarchar(n)` with a case-insensitive collation | Ring numbers and emails compare case-insensitively by default. |
| Fixed lists | `nvarchar(30)` codes | Validated by the API, with **no** `CHECK (... IN (...))` lists, so adding a value is not a migration (see **Changing the schema safely**). |
| JSON settings | `nvarchar(max)` + `CHECK (ISJSON(col) = 1)` | Switch to the native `json` type where the server supports it (Azure SQL, SQL Server 2025). Used only for settings, never for data that is searched or joined. |
| Concurrency | `rowversion` | EF Core `IsRowVersion()`. Two officials editing the same result get a clear "someone changed this, reload" instead of silently overwriting each other. |

**Tenancy.** Every row that belongs to a club, federation or one-loft race carries `OrganizationId`. The API scopes every query with an EF Core global query filter. SQL Server **row-level security**, keyed on `SESSION_CONTEXT('OrganizationId')`, is a second lock, so even a bug in one query can't show one club another club's data. A tenant column must exist from day one: adding it later is the most expensive change there is. A few tables belong to the server as a whole, not to a club (`InstallationLicence`, `ServerLinks`, `ServerLinkLogins`, `LinkedRaces`), so they have no `OrganizationId`. Only server admins manage them, and members see only the public race details in `LinkedRaces`. People (`Users`, `UserSessions`, `ProfilePhotos`) also belong to the server rather than to one club, because one person can be in several clubs. Who may see them is checked through memberships, and **row-level security enforces it**:
- **A person always sees their own rows.** The API puts the signed-in person's `UserId` into `SESSION_CONTEXT`, next to `OrganizationId`.
- **A club's official sees a person only if that person has a current membership in that club** (including pending and invited ones), and only while acting in that club (`OrganizationId` in the session). The predicate checks the caller's own membership and role in the database, rather than trusting a flag.
- **Everyone else sees nothing,** including other members, other clubs' officials and anonymous visitors.
- **Display names in results and boards** come from one narrow procedure, `dbo.GetDisplayNames`. It runs as the database owner and returns only `Id`, `DisplayName` and the short name for the public web page (the display name cut to an initial and surname while it is still the person's own first name and surname, otherwise the display name itself), which are public by design. It is the only way round the filter.
- **Whole-server work** (background jobs, and the server-admin pages that find an account to reset its two-step verification) uses the `IsPlatform` bypass, and is written to `AuditLog`.
- **The Public pages** read across clubs through one class, `PublicService`, in the same whole-server scope, and only read. There row-level security is not a second lock: the rules in that class, and its tests, are the guard (see **Public**; S-94).

**Official records are never deleted.** They end with a status or a date (`LeftDate`, `RetiredAtUtc`, `Status = Cancelled`), and the **recycle bin** shows them and brings them back (see **The recycle bin**). History is kept by temporal tables. When a member asks to be forgotten, their personal fields are anonymised and their birds' results stay as "Former member". All foreign keys use `NoAction`, because nothing is hard-deleted in normal use.

**History.** `RaceEntries`, `ResultLines` and `RegisteredPigeons` (and `OrganizationLicences` on the licence server) are SQL Server **system-versioned temporal tables** (EF Core `IsTemporal()`). Every earlier version of a row is kept automatically, and each row also stores `UpdatedByUserId`, so the history shows **who** changed an official time, not just when.

**Only the API touches the database.** Neither the WPF app nor the MAUI app ever connects to SQL Server. That is what lets the schema change without breaking installed apps.

---

## Table map

| Area | Tables |
|---|---|
| Organisations and people | `Organizations`, `Users`, `Memberships`, `ConsentVersions`, `UserSessions`, `MemberInvites`, `ProfilePhotos`, `OrganizationLogos`, `AccountMoves` |
| Birds and lofts | `MemberLofts`, `RegisteredPigeons`, `AttributeOptions`, `ServerAttributeOptions` |
| Racing and results | `Stations`, `Races`, `RaceEntries`, `ResultSheets`, `ResultLines` |
| Leaderboards | `Standings`, `StandingRaces`, `StandingLines` |
| Offline race day | `OfflineCheckouts` |
| Licence and email | `InstallationLicence`, `OutboundEmails`, `SmtpSettings`, `MemberReminders` |
| A club's pages | `ClubInformation`, `ClubSpecialDates`, `ClubMeetings`, `ClubMeetingExclusions`, `ClubMeetingAnswers`, `StandardDocuments`, `StandardSpecialDates`, `BulletinPosts`, `BulletinPostClubs`, `BulletinImages` |
| The portal | `PersonRequests`, `NotificationDismissals`, `ServerSettings`, `MapsSettings`, `ClubInvitations` |
| Training | `TrainingFlights`, `TrainingBaskets` (see `PigeonRacers_Training_Design.md`) |
| Server links | `ServerLinks`, `ServerLinkLogins`, `LinkedEntryRequests`, `LinkedRaces`, `LinkedRaceEntries` |
| Audit and logs | `AuditLog`, `ErrorLog`, `SignInLog` |
| **Licence server** (a separate database that only you run) | `Installations`, `StaffUsers`, `BlockedAddresses`, `Features`, `Plans`, `PlanEntitlements`, `OrganizationLicences`, `LicenceEvents` |

How the device's club tables map onto these:

| Device (club v2) | Server |
|---|---|
| `ClubConnections.RacerIdOnClub` | `Memberships.Id` (per club, never shared with other clubs) |
| `ClubConnections.ConsentVersion` | `ConsentVersions.Version` |
| `PigeonAttributeOptions` (club rows) | `AttributeOptions` |
| `OfflineRaceSessions.Id` | `Races.Id` |
| `OfflineRaceSessions.CheckoutId` | `OfflineCheckouts.Id` |
| `OfflineRaceDayEntries.Id` / `RegisteredPigeonId` | `RaceEntries.Id` / `RegisteredPigeons.Id` |
| Clock offset measurement | `GET /time`, answered from the server's NTP-synced clock |

---

## Tables

### 1. Organizations (`Organizations`)

A club, federation, national body or one-loft race. The server's licence covers all of them (see **Licensing**).

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrgType` | `nvarchar(30)` | | No | `Club` / `Federation` / `National` / `OneLoftRace`. |
| `Name` | `nvarchar(150)` | | No | |
| `ParentOrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | Yes | A club inside a federation. Federation races take entries from member clubs. |
| `JoinCode` | `nvarchar(16)` | **Unique** | No | No longer used: clubs are joined at their address. Still filled in because the column is required; it goes in a contract step. |
| `PublicSlug` | `nvarchar(60)` | Unique when set | Yes | The last part of the club's address, for example `midlands-flying-club`: used to join at `/c/{PublicSlug}`, and for the public board at `/board/{PublicSlug}`. **Find a club** under **Public** gives it as the club's address to join. Lower-case letters, digits and hyphens only. Made from the name when the club is created; clubs from before were given one by migration. |
| `CountryCode` | `char(2)` | | No | ISO 3166-1 alpha-2, from the server's seed list. |
| `TimeZoneId` | `nvarchar(64)` | | No | IANA name, such as `Europe/London`, from the server's seed list. Used to show race times locally. |
| `DefaultCurrencyCode` | `char(3)` | | No | ISO 4217, from the server's seed list. |
| `ContactEmail` | `nvarchar(256)` | | Yes | Who members contact: named in the notices they are sent. Set by its officials or a server admin. Shown under **Public** only while the club ticks it (`publicContact`). |
| `ContactPhone` | `nvarchar(32)` | | Yes | In international form. Under **Public** as the email is. |
| `SettingsJson` | `nvarchar(max)` | | Yes | Organisation rules: how coefficients are shown (`coefficientPer`: 100 as the KBDB does, or 1000 as the FCI does; the RPRA's rule book has no coefficient rule, Research R-42), how its distances and speeds are shown (`distanceUnit`: `Kilometers` or `Miles`; `velocityUnit`: `MetersPerMinute` or `YardsPerMinute`), each the server's (table 57) while unset, velocity limits, who sees the club's board (`boardVisibility`), and whether its email, phone and website show under **Public** (`publicContact`: true or false, and off while absent; see **Contact and hours**). New rule types need no new columns. |
| `Status` | `nvarchar(30)` | | No, default `Active` | `Active` / `Archived` (in the recycle bin) / `Closed`. |
| `ArchivedAtUtc` | `datetime2(3)` | | Yes | When a server admin moved it to the recycle bin. |
| `CreatedAtUtc` | `datetime2(3)` | | No | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* `CHECK (ParentOrganizationId IS NULL OR ParentOrganizationId <> Id)`, `CHECK (SettingsJson IS NULL OR ISJSON(SettingsJson) = 1)`, unique `PublicSlug WHERE PublicSlug IS NOT NULL`, and `CHECK (PublicSlug IS NULL OR PublicSlug COLLATE Latin1_General_BIN NOT LIKE '%[^a-z0-9-]%')` (the binary collation makes capital letters fail).
- *API blocks:* loops in the parent chain, a parent that is not a `Federation` or `National`, and a country, time zone or currency that isn't in the server's seed lists.
- *Seed lists:* countries, currencies and time zones are made once from .NET's own globalization data and kept in the program, not in the database. The portal's **Create a club** form offers them as lists to search, by code or name.
- *Who creates them:* only a server admin, while the server's licence allows it. Club officials manage only their own organisation.

### 2. Users (`Users`)

A person with an account. Sign-in uses **ASP.NET Core Identity** (first-party). This is its user table, extended from `IdentityUser<Guid>`, so passwords and two-factor settings live in Identity's own columns and are never designed by hand.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | Becomes the device's `OwnerUserId` when the program's sync upgrade arrives. |
| `Email` | `nvarchar(256)` | Unique when set | Yes | Personal data. Required once the account is claimed. A profile that a club manages for someone without email may have none. |
| `FirstName` | `nvarchar(100)` | | No | Personal data. |
| `Surname` | `nvarchar(100)` | | No | Personal data. |
| `DisplayName` | `nvarchar(100)` | | No | Shown in results, for example "J. & S. Smith" for a partnership. Starts as the first name and surname. |
| `PhoneNumber` | `nvarchar(32)` | | Yes | Personal data. Identity's own column, limited to 32 characters and stored in international form (`+447700900123`). Never shown on boards. |
| `ClaimedAtUtc` | `datetime2(3)` | | Yes | When the person took charge of the account, by signing up or by claiming an invitation. `NULL` = a profile the club manages, which can't sign in. |
| `CreatedByOrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | Yes | The club that created the profile. Only its officials may edit its names, and only until it is claimed. |
| `EmailConfirmed` | `bit` | | No | Identity's own column. Email notices go only to confirmed addresses. |
| `TwoFactorEnabled` | `bit` | | No | Identity's own column. Required before a person can act as a ClubOfficial or server admin (see **Sign-in, two-step verification and sessions**). |
| `Address` | `nvarchar(300)` | | Yes | Personal data, on one line. The person changes it, and so can their club's officials (see **Changing a member's details**). Never shown on boards. |
| `LastAuthenticatorTimeStep` | `bigint` | | Yes | The 30-second step of the last accepted authenticator code, so the same code can't be used twice. |
| `PlatformRole` | `nvarchar(30)` | | Yes | `ServerAdmin`: the people who run **this installation**. That is you on your hosted server, and the club's or federation's own administrator on a self-hosted one. Server admins create clubs and set up email, server links and the licence. `NULL` for everyone else. Club roles live in `Memberships`. |
| `CreatedAtUtc` | `datetime2(3)` | | No | |
| `LastSignInAtUtc` | `datetime2(3)` | | Yes | |
| `DisabledAtUtc` | `datetime2(3)` | | Yes | |
| `ErasedAtUtc` | `datetime2(3)` | | Yes | Set when personal data was anonymised on request. |
| `MuteMeetingEmails` | `bit` | | No, default `0` | They turned off emails about their clubs' meetings. |
| `MuteBulletin` | `bit` | | No, default `0` | They turned off being told about new bulletin board posts. |

- *Database enforces:*
  - Unique `Email WHERE Email IS NOT NULL`, case-insensitive through the collation.
  - A claimed account has an email address: `CHECK (ClaimedAtUtc IS NULL OR Email IS NOT NULL)`.
  - An unclaimed account is either a profile a club manages, or a server admin who hasn't finished setup: `CHECK (ClaimedAtUtc IS NOT NULL OR CreatedByOrganizationId IS NOT NULL OR PlatformRole IS NOT NULL)`. A brand-new server has no clubs, so its first server admin needs the last case.
- *Profiles:* who may edit what, pictures and invitations are in **Profiles, invitations and joining**.

### 3. Memberships (`Memberships`)

A person's membership of one organisation. Its `Id` is the `RacerIdOnClub` the device stores.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | |
| `UserId` | `uniqueidentifier` | **FK → Users.Id** | No | |
| `MembershipNumber` | `nvarchar(30)` | Unique per organisation | Yes | |
| `Role` | `nvarchar(30)` | | No, default `Member` | `Member` / `ClubOfficial` (brief's role model). Only a server admin makes someone an official. |
| `Status` | `nvarchar(30)` | | No, default `Active` | `Pending` (asked to join at the club's address) / `Invited` (the club invited an existing account) / `Active` / `Suspended` / `Lapsed` / `Declined`. |
| `RequestedAtUtc` | `datetime2(3)` | | No | When the request, invitation or club-created membership began. |
| `JoinedDate` | `date` | | Yes | When the membership became active. Empty while pending or invited. |
| `LeftDate` | `date` | | Yes | `NULL` = current member. |
| `ConsentVersion` | `nvarchar(20)` | | Yes | What the member agreed to (club v2). Set when they connect, claim or accept. Nothing is shared from their device before that. |
| `ConsentGrantedAtUtc` | `datetime2(3)` | | Yes | |
| `RemovalDueAtUtc` | `datetime2(3)` | | Yes | While suspended: when the membership ends unless the suspension is lifted (see **Suspending a member**). A membership that ended this way stays `Suspended`, with `LeftDate` set. |
| `SuspensionReason` | `nvarchar(500)` | | Yes | Why, as the member was told. Personal data: gone once the suspension ends or is lifted, and never in `AuditLog`. |
| `SuspendedByServerAdmin` | `bit` | | No, default `0` | A server admin suspended them, so only a server admin can lift it. |
| `OfficialTitle` | `nvarchar(60)` | | Yes | An official's title, such as Secretary. Shown to the club's members. Cleared when the person's account is erased. |
| `HideContact` | `bit` | | No, default `0` | An official's email and phone stay hidden from the club's members. Set by the official or a server admin. |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:*
  - Unique `(OrganizationId, UserId) WHERE LeftDate IS NULL`: one current membership, counting pending and invited ones. Rejoining later is fine.
  - Unique `(OrganizationId, MembershipNumber) WHERE MembershipNumber IS NOT NULL`.
  - `CHECK (LeftDate IS NULL OR JoinedDate IS NULL OR LeftDate >= JoinedDate)` and `CHECK (Status <> 'Active' OR JoinedDate IS NOT NULL)`.
  - A declined request is closed, so the person can ask again: `CHECK (Status <> 'Declined' OR LeftDate IS NOT NULL)`.
  - The consent version and its date are set together (two checks).

### 4. ConsentVersions (`ConsentVersions`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | |
| `Version` | `nvarchar(20)` | Unique per organisation | No | |
| `Summary` | `nvarchar(2000)` | | No | Plain-language list of what is shared, shown before consenting. |
| `PolicyText` | `nvarchar(max)` | | Yes | The policy's words when this version was published, so what someone agreed to can still be read. Empty on versions from before there was a policy. |
| `PolicyHtml` | `nvarchar(max)` | | Yes | The same words' formatting from the editor, cleaned to `RichText`'s allow-list. Empty when they were plain. A change of formatting alone updates it on the current version (see **Policy and rules**). |
| `PublishedAtUtc` | `datetime2(3)` | | No | The newest one is current. Members on an older version are asked again (club v2). |

### 5. MemberLofts (`MemberLofts`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `MembershipId` | `uniqueidentifier` | **FK → Memberships.Id** | No | |
| `Name` | `nvarchar(100)` | | No | |
| `Latitude` | `decimal(9,6)` | | No | Personal data (home location). |
| `Longitude` | `decimal(9,6)` | | No | Personal data. |
| `FederationLoftNumber` | `nvarchar(30)` | | Yes | |
| `VerifiedAtUtc` | `datetime2(3)` | | Yes | Official distances need verified coordinates. |
| `VerifiedByUserId` | `uniqueidentifier` | **FK → Users.Id** | Yes | |
| `VerifiedByOrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | Yes | Whose official verified it: the member's club, or its federation. |
| `RetiredAtUtc` | `datetime2(3)` | | Yes | Moving loft means retiring this row and adding a new one, so past results keep the old distance. |

- *Database enforces:* latitude between −90 and 90, longitude between −180 and 180, and the verification is all or nothing: `CHECK ((VerifiedAtUtc IS NULL AND VerifiedByUserId IS NULL AND VerifiedByOrganizationId IS NULL) OR (VerifiedAtUtc IS NOT NULL AND VerifiedByUserId IS NOT NULL AND VerifiedByOrganizationId IS NOT NULL))`.
- *API blocks:* changing the coordinates of a verified loft.

### 6. RegisteredPigeons (`RegisteredPigeons`) — temporal

A bird registered with one club. A racer in two clubs registers the bird in each, and each club verifies it separately. A bird from a linked server that is entered in one of this server's races also gets a row here, marked with where it came from (see **Server links**).

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | |
| `OwnerMembershipId` | `uniqueidentifier` | **FK → Memberships.Id** | Yes | `NULL` only for a bird from a linked server. |
| `RingNumber` | `nvarchar(32)` | Unique per organisation (see rules) | No | Normalised exactly as on the device (`AU-2024-12345`). |
| `RingYear` | `smallint` | | Yes | |
| `Sex` | `nvarchar(30)` | | No | |
| `Color` | `nvarchar(50)` | | Yes | Only the fields the club needs (club v2 privacy rule). |
| `Status` | `nvarchar(30)` | | No, default `Submitted` | `Submitted` / `Verified` / `Reverify` / `Rejected` / `Retired`. See **Changes, transfers and losses** below. |
| `RejectionReason` | `nvarchar(200)` | | Yes | Shown to the racer in plain words. |
| `SubmittedAtUtc` | `datetime2(3)` | | No | |
| `VerifiedAtUtc` | `datetime2(3)` | | Yes | |
| `OriginServerLinkId` | `uniqueidentifier` | **FK → ServerLinks.Id** | Yes | Only for a bird from a linked server: the server it came from. |
| `OriginPigeonId` | `uniqueidentifier` | | Yes | The bird's `Id` on its home server, so its home server can find its result. |
| `OriginClubName` | `nvarchar(150)` | | Yes | The bird's home club, shown in results. |
| `OriginOwnerDisplayName` | `nvarchar(100)` | | Yes | Not used, and left empty: the owner's name stays on the entry request (`LinkedEntryRequests.OwnerDisplayName`), which keeps no history, so erasure can remove it. Dropped in a later release (expand → migrate → contract). |
| `DevicePigeonId` | `uniqueidentifier` | | Yes | The bird's `Id` in the owner's own loft app (`Pigeons.Id`), sent when the owner submits it from the app. Links the two without relying on the ring number (see **Linking your birds to the club register** in the club design). |
| `ReverifyReason` | `nvarchar(200)` | | Yes | What changed, for example "Ring number changed from GB-2026-N10457 to GB-2026-N10475". |
| `RetiredAtUtc` | `datetime2(3)` | | Yes | |
| `RetiredReason` | `nvarchar(30)` | | Yes | `Died` / `Lost` / `Transferred` (to a new owner) / `OwnerLeft` / `Other`. The owner may give the first three; `Other` is an official's, and `OwnerLeft` comes only from removing the member. |
| `UpdatedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | Who made this version. History is in the temporal table. |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:*
  - Unique `(OrganizationId, RingNumber) WHERE Status <> 'Retired'`, case-insensitive through the collation, and `CHECK (Status <> 'Rejected' OR RejectionReason IS NOT NULL)`.
  - **A bird belongs to a member, or comes from a linked server, never both:** `CHECK ((OwnerMembershipId IS NOT NULL AND OriginServerLinkId IS NULL AND OriginPigeonId IS NULL AND OriginClubName IS NULL AND OriginOwnerDisplayName IS NULL) OR (OwnerMembershipId IS NULL AND OriginServerLinkId IS NOT NULL AND OriginPigeonId IS NOT NULL AND OriginClubName IS NOT NULL))`.
  - Unique `(OrganizationId, OriginServerLinkId, OriginPigeonId) WHERE OriginServerLinkId IS NOT NULL`, so an outside bird is copied only once per club.
  - `CHECK (Status <> 'Reverify' OR ReverifyReason IS NOT NULL)`.
- *Index:* `(OrganizationId, Status)` for a club's birds by where they stand: the birds waiting to be checked, counted in every club page's menu, and the lists by status.
  - **Retired exactly when it has a date and a reason:** `CHECK ((Status = 'Retired' AND RetiredAtUtc IS NOT NULL AND RetiredReason IS NOT NULL) OR (Status <> 'Retired' AND RetiredAtUtc IS NULL AND RetiredReason IS NULL))`.
  - Unique `(OrganizationId, DevicePigeonId) WHERE DevicePigeonId IS NOT NULL AND Status <> 'Retired'`.
- *Birds from linked servers* arrive `Verified`, because the host trusts the home server's verification. Their ring number must still be unique in the club, so a clash with a local bird is refused and shown to the official.

#### Changes, transfers and losses

| What happens | Effect on the registration |
|---|---|
| The owner changes the ring number, ring year or sex of a verified bird | `Reverify`, with `ReverifyReason`. The bird can't be entered in new races or basketed until an official decides. Entries already made keep the ring number they copied. The official accepts the change (`Verified`), or rejects it, which restores the verified values from the temporal history. |
| The owner changes the colour or other description | Stays `Verified`: a description isn't identity. |
| An official edits any field | Stays `Verified`, because the official is the verifier. The change goes into `AuditLog`. |
| Sold, given or traded, to anyone, in the club or not | The owner's app retires it with reason `Transferred` (owner's decision, 12 November 2026), in every club, when the owner records the transfer or when the app next reaches the club. The new owner registers it again, and it is verified again. Until then its ring number is taken, and the new owner is told so and what frees it. Its results stay. |
| Sold or given to another member of the same club, moved by an official | Instead of the above, an official may change `OwnerMembershipId`. It stays `Verified`, and `DevicePigeonId` is cleared until the new owner links it in their own app. Past entries keep the owner they had (`RaceEntries.OwnerMembershipId`). |
| Died, lost or stolen | The owner (their app does it for a loss or theft recorded there) or an official retires it with reason `Died` or `Lost`, and its results stay. A lost bird that comes home can be restored to `Verified` by an official, as long as no other registration in the club has taken its ring number. |
| The owner leaves the club | Their birds are retired with reason `OwnerLeft` when `LeftDate` is set. |

The temporal history keeps every earlier version, so who changed what, and when, is always visible. A bird already copied to a linked server keeps the details it had when it was entered there; a later request sends the new ones.

### 7. AttributeOptions (`AttributeOptions`)

The club's curated colour, strain and eye-colour values, which devices pull into `PigeonAttributeOptions`.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | |
| `AttributeType` | `nvarchar(30)` | | No | `Color` / `Strain` / `EyeColor`. |
| `Value` | `nvarchar(50)` | | No | Same limits the device enforces (1–50 characters). |
| `RetiredAtUtc` | `datetime2(3)` | | Yes | |

- *Database enforces:* unique `(OrganizationId, AttributeType, Value) WHERE RetiredAtUtc IS NULL`. The API returns at most 500 values per type, matching the device's limit.
- **The whole server's values come on top** (table 56, owner's answer, 14 November 2026): a club's reply holds its own values, then the server's it doesn't have already (whatever the capitals), within the 500, each server value marked `fromServer`. A club's officials see them on its **Picker lists**, marked, and can't retire them.

### 8. Stations (`Stations`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | A federation's stations are visible to its member clubs. |
| `Name` | `nvarchar(100)` | | No | |
| `FederationCode` | `nvarchar(20)` | | Yes | |
| `Latitude` | `decimal(9,6)` | | No | |
| `Longitude` | `decimal(9,6)` | | No | |
| `RetiredAtUtc` | `datetime2(3)` | | Yes | |

### 9. Races (`Races`)

One liberation: the birds released at one station at one moment.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | Same `Id` the device's offline session uses. |
| `OrganizerOrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | A club, or a federation running a race for its clubs. |
| `StationId` | `uniqueidentifier` | **FK → Stations.Id** | No | |
| `Name` | `nvarchar(150)` | | No | |
| `RaceDate` | `date` | | No | |
| `Season` | `smallint` | | No | Declared, like `BreedingPairs.Season`, because southern-hemisphere seasons span two calendar years. |
| `AgeGroup` | `nvarchar(30)` | | Yes | `OldBird` / `YoungBird`. |
| `Status` | `nvarchar(30)` | | No, default `Planned` | `Planned` → `EntriesOpen` → `Basketed` → `Liberated` → `Clocking` → `Provisional` → `Final`, or `Cancelled`. |
| `LiberationAtUtc` | `datetime2(3)` | | Yes | |
| `ClockingClosesAtUtc` | `datetime2(3)` | | Yes | |
| `FinalisedAtUtc` | `datetime2(3)` | | Yes | Set only when `Status = Final`. **Results lock**: offline syncs are refused after this (club v2). |
| `RulesJson` | `nvarchar(max)` | | Yes | A **copy** of the organiser's `SettingsJson` taken when the race is created, so changing club rules never changes past results. An official adds the race's night hours here (`nightHours`: `from`, `to` and the organiser's `timeZone`) until the results are final, because they differ from race to race. |
| `CurrencyCode` | `char(3)` | | No | |
| `AcceptsOutsideEntries` | `bit` | | No, default `0` | Ticked by an official to let members of linked servers ask to enter this race (see **Server links**). |
| `CancelledAtUtc` | `datetime2(3)` | | Yes | When it was cancelled. |
| `CancelledFromStatus` | `nvarchar(30)` | | Yes | Where it stood, so the recycle bin brings it back as it was. |
| `RequireFederationVerifiedLofts` | `bit` | | No, default `0` | Ticked by an official to accept outside entries only when the bird's loft was verified by the home club's federation, not just by the club. |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* `CHECK ((Status = 'Final') = (FinalisedAtUtc IS NOT NULL))` (written as two checks in SQL Server) and `CHECK (RulesJson IS NULL OR ISJSON(RulesJson) = 1)`.
- *Index:* `(OrganizerOrganizationId, Season, RaceDate)` for season lists.

### 10. RaceEntries (`RaceEntries`) — temporal

One bird in one race. This is the big table: about 1 million rows per season in the capacity example.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | Same `Id` the device's offline entry uses. |
| `RaceId` | `uniqueidentifier` | **FK → Races.Id** | No | |
| `EnteringOrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | The club the bird was entered (basketed) through. In a federation race this is the member club. |
| `RegisteredPigeonId` | `uniqueidentifier` | **FK → RegisteredPigeons.Id** | No | |
| `RingNumber` | `nvarchar(32)` | Unique with `RaceId` | No | Copied from the registration. Stops the **same physical bird** being entered twice through two clubs. |
| `OwnerMembershipId` | `uniqueidentifier` | **FK → Memberships.Id** | Yes | Owner at entry time. Later transfers don't rewrite results. `NULL` for a bird from a linked server. |
| `MemberLoftId` | `uniqueidentifier` | **FK → MemberLofts.Id** | Yes | Loft at entry time. `NULL` for a bird from a linked server, whose loft stays private to its home server. |
| `DistanceMeters` | `decimal(12,2)` | | No | Station to this loft, calculated once at entry. Every loft has its own distance. For a bird from a linked server, its home server works it out from the verified loft and sends only the distance. |
| `Status` | `nvarchar(30)` | | No, default `Entered` | `Entered` / `Basketed` / `Clocked` / `Lost` / `Withdrawn` / `Disqualified`. |
| `BasketedAtUtc` | `datetime2(3)` | | Yes | |
| `ArrivalTimeReportedByRacer` | `datetime2(3)` | | Yes | The racer's own report. Not official. |
| `OfficialArrivalTime` | `datetime2(3)` | | Yes | The corrected, authoritative time. |
| `ArrivalSource` | `nvarchar(30)` | | Yes | `OfflineSession` / `ElectronicSystem` / `Manual` / `LinkedServer` (reported through the bird's home server). |
| `RawDeviceArrivalUtc` | `datetime2(3)` | | Yes | Uncorrected device time from an offline session. Kept as evidence (club v2). |
| `ClockOffsetAppliedMs` | `int` | | Yes | The correction the server applied. |
| `DeviceMonotonicMs` | `bigint` | | Yes | The device's monotonic timer at the arrival, from an offline session. Kept as evidence with the raw time. |
| `DeviceClockEpochId` | `uniqueidentifier` | | Yes | Which unbroken run of that timer the arrival belongs to (see **Clock accuracy** in the club design). |
| `ClockCorrectionMethod` | `nvarchar(30)` | | Yes | How the official time was worked out: `Monotonic`, `MonotonicFromSync`, `MonotonicFromDownload`, `DeviceClock` or `Manual`. |
| `RecordedAtUtc` | `datetime2(3)` | | Yes | Device time of the last change. The newer value wins on sync (club v2). |
| `OfflineCheckoutId` | `uniqueidentifier` | **FK → OfflineCheckouts.Id** | Yes | Which checkout delivered the time. |
| `LinkedEntryRequestId` | `uniqueidentifier` | **FK → LinkedEntryRequests.Id** | Yes | Set for an approved entry from a linked server. |
| `VelocityMpm` | `decimal(9,3)` | | Yes | `DistanceMeters ÷ minutes(corrected arrival − LiberationAtUtc − night hours)`. The arrival is corrected when the member's clock has a row in table 42. Every night of `nightHours` in `Races.RulesJson` between liberation and arrival is taken off, in the organiser's time. Setting or changing them recalculates the clocked birds and the provisional results at once. |
| `ReviewStatus` | `nvarchar(30)` | | No, default `None` | `None` / `NeedsReview` / `Resolved`. |
| `ReviewReason` | `nvarchar(200)` | | Yes | For example "Older than the time already recorded". |
| `UpdatedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | |
| `RowVersion` | `rowversion` | | No | |

**Rules**

- *Database enforces:*
  - Unique `(RaceId, RegisteredPigeonId)` and unique `(RaceId, RingNumber)`.
  - **An entry is a member's, or an approved outside request:** `CHECK ((OwnerMembershipId IS NOT NULL AND MemberLoftId IS NOT NULL AND LinkedEntryRequestId IS NULL) OR (OwnerMembershipId IS NULL AND MemberLoftId IS NULL AND LinkedEntryRequestId IS NOT NULL))`.
  - Unique `LinkedEntryRequestId WHERE LinkedEntryRequestId IS NOT NULL`, so one request makes one entry.
  - `CHECK (OfficialArrivalTime IS NULL OR Status IN ('Clocked', 'Disqualified'))`.
  - `CHECK (Status <> 'Clocked' OR OfficialArrivalTime IS NOT NULL)`.
  - `CHECK (DistanceMeters > 0)` and `CHECK (VelocityMpm IS NULL OR VelocityMpm > 0)`.
  - `CHECK (ReviewStatus <> 'NeedsReview' OR ReviewReason IS NOT NULL)`.
  - The timer value and its run are set together: `CHECK ((DeviceMonotonicMs IS NULL AND DeviceClockEpochId IS NULL) OR (DeviceMonotonicMs IS NOT NULL AND DeviceClockEpochId IS NOT NULL))`.
- *API blocks:*
  - The bird belongs to `EnteringOrganizationId`, which is the organiser or one of its member clubs.
  - The registration is `Verified`.
  - **The loft is verified.** A member's entry needs a loft with `VerifiedAtUtc` set and no `RetiredAtUtc`, and `DistanceMeters` is worked out only from that verified loft. This applies on the club server only: the free local app's own race records never need verification.
  - An outside entry is created only when an official approves its request, in the same transaction (see **Server links**).
  - The **same bird can't be basketed for two races whose liberation days overlap**, since a bird can only fly one race at a time. Separate result sheets for one flight are not separate races.
- *Indexes:* `(RaceId, EnteringOrganizationId)` for club result sheets and checkout downloads, `(RegisteredPigeonId)` for a bird's race history, and `(OwnerMembershipId, RaceId)`, carrying `RingNumber` and `Status`, for "my entries": a member's races and their entries in one race are read from the index alone.

### 11. ResultSheets (`ResultSheets`)

One ranking of one flight, such as the club result, the federation result or a combine.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `RaceId` | `uniqueidentifier` | **FK → Races.Id** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | Whose ranking it is. |
| `Kind` | `nvarchar(30)` | Unique with race and organisation | No | `Club` / `Federation` / `Section` / `Combine` / `Other`. New kinds (pools, nominations) need no schema change. |
| `Status` | `nvarchar(30)` | | No, default `Provisional` | `Provisional` / `Final`. |
| `BirdsCompeting` | `int` | | No | Basis for the coefficient. |
| `PublishedAtUtc` | `datetime2(3)` | | Yes | |
| `FinalisedAtUtc` | `datetime2(3)` | | Yes | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* unique `(RaceId, OrganizationId, Kind)` and `CHECK (BirdsCompeting >= 0)`.
- *Recalculation:* when an official time changes on a **provisional** sheet, the sheet is re-ranked in one set-based statement (`RANK() OVER (ORDER BY VelocityMpm DESC)`). Equal velocities share a position. A **final** sheet never changes by itself. Reopening it needs an admin, a reason and an `AuditLog` entry.

### 12. ResultLines (`ResultLines`) — temporal

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `ResultSheetId` | `uniqueidentifier` | **FK → ResultSheets.Id** | No | |
| `RaceEntryId` | `uniqueidentifier` | **FK → RaceEntries.Id** | No | The same entry can appear on several sheets. |
| `Position` | `int` | | No | |
| `VelocityMpm` | `decimal(9,3)` | | No | Copied, so the published sheet stays as published. |
| `Coefficient` | `decimal(9,6)` | | No | `Position ÷ BirdsCompeting`, shown ×100 or ×1000 as the organisation's rules say. |
| `PrizeAmountMinor` | `bigint` | | Yes | In `Races.CurrencyCode`. |
| `UpdatedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | |

- *Database enforces:* unique `(ResultSheetId, RaceEntryId)`, `CHECK (Position >= 1)` and `CHECK (PrizeAmountMinor IS NULL OR PrizeAmountMinor >= 0)`.
- *Index:* `(ResultSheetId, Position)` for showing a sheet in order.

### 13. OfflineCheckouts (`OfflineCheckouts`)

Which device holds a race offline (club v2).

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | The device's `CheckoutId`. |
| `RaceId` | `uniqueidentifier` | **FK → Races.Id** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | The club clocking its own members' birds. |
| `IssuedToMembershipId` | `uniqueidentifier` | **FK → Memberships.Id** | No | Must be a `ClubOfficial`, checked at issue time. |
| `DeviceName` | `nvarchar(100)` | | No | |
| `KeyProtected` | `varbinary(512)` | | No | The signing key for `EntryMac`, encrypted with ASP.NET Core Data Protection (first-party). Never returned after issue. |
| `IssuedAtUtc` | `datetime2(3)` | | No | |
| `ReleasedAtUtc` | `datetime2(3)` | | Yes | Set by **Finish and clear** on the device. |
| `DownloadServerTimeUtc` | `datetime2(3)` | | Yes | Clock anchor at download: this server's time, as the device measured it. |
| `DownloadMonotonicMs` | `bigint` | | Yes | The device's monotonic timer at that moment. |
| `DownloadClockEpochId` | `uniqueidentifier` | | Yes | The run of that timer at that moment. |
| `SyncServerTimeUtc` | `datetime2(3)` | | Yes | The same three values, measured again at sync. |
| `SyncMonotonicMs` | `bigint` | | Yes | |
| `SyncClockEpochId` | `uniqueidentifier` | | Yes | |
| `RevokedAtUtc` | `datetime2(3)` | | Yes | Set by an official or a server admin, for example after a lost laptop, or when the official it was issued to stops being one. Syncs are refused from then on. |
| `RevokedByUserId` | `uniqueidentifier` | **FK → Users.Id** | Yes | |

- *Database enforces:* **one active checkout per race per club**, as a unique `(RaceId, OrganizationId) WHERE ReleasedAtUtc IS NULL AND RevokedAtUtc IS NULL`. In a federation race each member club clocks its own birds at the same time, but two devices in one club can't.
- *Clock anchors:* each set of three is all filled or all empty (two checks). The server corrects arrival times with them (see **Clock accuracy** in the club design), and keeps them so a correction can be redone later.

### 14. AuditLog (`AuditLog`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `bigint IDENTITY` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | | Yes | |
| `UserId` | `uniqueidentifier` | | Yes | |
| `Action` | `nvarchar(60)` | | No | For example `ResultSheet.Reopened`, `Checkout.Revoked`, `Licence.PlanChanged`. |
| `EntityType` | `nvarchar(60)` | | No | |
| `EntityId` | `uniqueidentifier` | | No | |
| `OccurredAtUtc` | `datetime2(3)` | | No | |
| `DetailsJson` | `nvarchar(max)` | | Yes | Never secrets, tokens or keys. |

**Deliberate exception:** `EntityType` + `EntityId` is the polymorphic pair the program design forbids for relationships. A log records what happened and is never joined for integrity, so the rule doesn't apply. The app's database login has `INSERT` and `SELECT` only on this table, so entries can't be edited or deleted.

---

## How one bird races in many races

- **Over a season:** "Blue Boy" (`GB-2026-N10457`) has one `RegisteredPigeons` row and one `RaceEntries` row per race he flies. His history is `RaceEntries WHERE RegisteredPigeonId = …`, served by its own index.
- **In two clubs:** his owner registers him in both clubs, which gives two registrations. When both clubs belong to a federation race, unique `(RaceId, RingNumber)` stops him being entered twice for the same flight.
- **One flight, several results:** on Saturday he flies the federation race from Thurso. That is **one** `RaceEntries` row, ranked on the club's sheet (14th of 600), the federation's sheet (212th of 5,400) and any combine. Each ranking is a `ResultLines` row on its own `ResultSheets`, so nothing is entered twice and every sheet can be final on its own schedule.
- **On another server:** if his owner's club is on Server A and he enters a race on linked Server B, Server B holds a copy of his details and ranks him like any other bird. Server A keeps a copy of the race and his result, so his history shows it (see **Server links**).

---

## Leaderboards

| Leaderboard | Where it comes from |
|---|---|
| **Per race** | `ResultSheets` and `ResultLines`: the club, federation, section and combine results of one flight. |
| **Per bird** | The bird's race history: every `RaceEntries` row with its positions on each sheet, plus `LinkedRaceEntries` for races on linked servers. Best positions, average speed (the total distance over the total flying time) and average coefficient are worked out from it. |
| **Per season** | `Standings`, such as ace pigeon, fancier championship, or the best average over a set of races. |
| **For linked servers** | Published result sheets and standings, shown live on the bulletin board (see **Server links**). |

**How standings work:**
- **An official sets one up:** a name, the season, the kind, which races count (`StandingRaces`), which sheet counts (normally the club sheet), and the scoring rules in `RulesJson`.
- **Scoring rules are data.** For example points by position (`[100, 90, 80, …]`), the sum of coefficients with the lowest total winning (the usual ace-pigeon rule), or average velocity: the total distance over the total flying time (each line's distance ÷ its velocity), never the mean of the velocities, which the RPRA calls "NOT acceptable" (Rule 185; Research R-40). Rules can also say "best 5 of 8 races" and "at least 3 races to qualify". A federation's own rule is a new `RulesJson` shape, not a new table.
- **Recalculated, then frozen.** When a counted race's sheet changes, the standing is recalculated in one set-based statement, like a result sheet. A **final** standing never changes by itself. Reopening it needs an admin, a reason and an `AuditLog` entry.
- **Birds from linked servers** appear on result sheets because they flew, and their places count in the sheet's positions and coefficients like any bird's. They count towards a standing only if its rules say so (`"includeOutsideBirds": true`). That is off by default, because club awards are normally for members.
- **Fancier standings** count only this organisation's members. **Races flown on other servers** never count towards the home club's standings, because they aren't its races.
- **The local app** works out its owner's own rankings (for example best birds by average coefficient) from its own race records, with no extra table.

### 15. Standings (`Standings`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | Whose standing it is. |
| `Season` | `smallint` | | No | |
| `Name` | `nvarchar(150)` | Unique with organisation and season | No | For example "Old Bird Ace Pigeon 2027". |
| `Kind` | `nvarchar(30)` | | No | `AcePigeon` / `Fancier` / `Average` / `Other`. New kinds need no schema change. |
| `SheetKind` | `nvarchar(30)` | | No, default `Club` | Which result sheet counts: `Club`, `Federation`, `Section` or `Combine`. |
| `RulesJson` | `nvarchar(max)` | | No | Scoring: points table, coefficient sum or average velocity, best N races, minimum races. |
| `Status` | `nvarchar(30)` | | No, default `Provisional` | `Provisional` / `Final`. |
| `RecalculatedAtUtc` | `datetime2(3)` | | Yes | |
| `FinalisedAtUtc` | `datetime2(3)` | | Yes | Set only when `Status = Final`. |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* unique `(OrganizationId, Season, Name)`, `CHECK (ISJSON(RulesJson) = 1)`, and `FinalisedAtUtc` is set exactly when `Status = 'Final'` (two checks).

### 16. StandingRaces (`StandingRaces`)

Which races count towards a standing.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `StandingId` | `uniqueidentifier` | **FK → Standings.Id** | No | |
| `RaceId` | `uniqueidentifier` | **FK → Races.Id** | No | |

- *Database enforces:* unique `(StandingId, RaceId)`.
- *API blocks:* a race from another season, or one this organisation's members didn't fly in.

### 17. StandingLines (`StandingLines`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `StandingId` | `uniqueidentifier` | **FK → Standings.Id** | No | |
| `Position` | `int` | | No | Equal scores share a position. |
| `RegisteredPigeonId` | `uniqueidentifier` | **FK → RegisteredPigeons.Id** | Yes | For bird standings (ace pigeon, average). |
| `MembershipId` | `uniqueidentifier` | **FK → Memberships.Id** | Yes | For fancier standings. |
| `Score` | `decimal(15,6)` | | No | Points, coefficient sum or average velocity, as the rules say. Kept to 6 decimals, like each coefficient, so a sum is never rounded. |
| `RacesCounted` | `int` | | No | |

- *Database enforces:*
  - **Exactly one subject:** `CHECK ((RegisteredPigeonId IS NOT NULL AND MembershipId IS NULL) OR (RegisteredPigeonId IS NULL AND MembershipId IS NOT NULL))`.
  - Unique `(StandingId, RegisteredPigeonId) WHERE RegisteredPigeonId IS NOT NULL` and unique `(StandingId, MembershipId) WHERE MembershipId IS NOT NULL`.
  - `CHECK (Position >= 1)` and `CHECK (RacesCounted >= 0)`.
- *Index:* `(StandingId, Position)`, carrying what a line shows (`RegisteredPigeonId`, `MembershipId`, `Score`, `RacesCounted`), so a page of a standing is read in order from the index alone. A bird's ring number and owner come from its entries in the standing's own races.

---

## Licensing

### The model

- The **local app is free for ever**. It contains no licence keys, checks or "trial expired" screens. A person who isn't in a club never meets licensing, as the brief requires.
- **Each club server is licensed as a whole.** One licence covers the installation and every club, federation and one-loft race on it. Whoever runs the server pays: you for your hosted server, or the club or federation that hosts its own. Members never pay, so connecting to a club is free for the racer.
- **Every club server holds a signed licence** from your licence server, wherever it runs, including your own hosted one. It says what the server may do (see **Signed licences**).
- **Everything is enforced on the club server.** Each API endpoint declares the feature it needs (an ASP.NET Core endpoint filter, for example `RequireFeature("offlineRaceDay")`). The app only displays what the server says.
- **Optional features are flags on the server's plan,** kept on the licence server (`Features` and `PlanEntitlements`), for example offline race day or server links. A new one is a new row, with no migration and no app update. There are no per-club limits: a plan doesn't count members or races.
- **Plans don't change once used.** A new price or new flags means a new plan row. Existing customers keep their plan (grandfathering) until they move.
- **Current terms:**
  - The licence server's plans are priced 0; the **customer portal** sells paid time at the prices in its own settings (test prices in rand, payments emulated for now; `PigeonRacers_Customer_Portal_Design.md`).
  - Every newly activated server starts with a **7-day trial**.
  - A missed payment gets **14 days' grace**, after which the server becomes **read-only, for ever, until it pays again**. Every club on it is read-only together.
  - The payment provider is chosen last.

### Signed licences

Every club server needs a valid licence, wherever it runs. Your own hosted server is licensed the same way as one a club hosts itself. A self-hosting club controls its own database, so the licence can't just be a row there: it is a **signed token** that only your licence server can make.

1. **Your licence server signs it.** The licence is a JSON Web Token signed with `ES256` (an ECDSA P-256 signature), made with `Microsoft.IdentityModel.JsonWebTokens`, a first-party package. The private key never leaves Azure Key Vault, which does the signing itself.
2. **The club server only checks it.** The matching public keys are **built into the club server program**, not kept in settings or the database, so nobody can swap in a key of their own and sign their own licence.
3. **What it says:**
   - which installation it is for, when it was issued, and when it expires (**30 days** later);
   - the server's plan flags, and its dates: trial end, paid-until date, cancelled.
4. **Renewal:** every **14 days** the club server calls your licence server (`POST /licence/v1/renew`, signed in with its installation login). It sends only its program version, and gets a fresh 30-day licence back. Nothing about its clubs or members is sent.
   - It renews **daily** instead while the server is on trial, overdue or read-only, or the licence has less than 14 days left, so a payment shows up within a day.
   - A server admin can press **Renew now** at any time, for example straight after paying.
   - **The newest version:** the reply may also name the newest club server version (`latestServerVersion`, owner's request, 5 Nov 2026). The server keeps it only as a plain version number, and **Settings**, **System info** shows an update when it is newer than the running version. **Check for updates** there renews the licence. When a newer version is named, the server reads the signed server feed on `https://downloads.pigeonracers.org` for its notes, and a server admin can update from there (`PigeonRacers_Domain_Plan.md`, **Club server updates**). Nothing about the server is sent there: they are plain downloads of public files.
5. **Checked every time it is used.** The club server verifies the signature, the installation ID and the dates whenever it loads the licence. The dates copied into `InstallationLicence` are for display only and are never trusted.
6. **A clock set back counts as expired.**
   - The server's time may never be earlier than the licence's own signed issue time, which can't be edited.
   - It also remembers the latest time it has seen (`HighestTimeSeenUtc`), and treats a clock more than a day earlier as expired, telling server admins why.
   - That remembered value sits in the club's own database, so it catches accidents, not someone determined (see below).

**What this protects, and what it can't:**
- **Not possible:** editing, extending or inventing a licence in the database, or using a licence on a different installation.
- **Possible on a machine the club controls, and not fully preventable:**
  - **Setting the clock back and holding it there.** The clock can't go earlier than the last licence's signed issue time, but holding it inside that licence's 30 days keeps the licence valid. It also breaks the server for real use: authenticator codes from phones stop matching, so admins and officials can't sign in, and offline race-day times are corrected against a wrong clock.
  - **Copying the whole server,** database and keys included, which copies its licence login too. The login changes at every renewal (see **Installations**), so only one copy can keep renewing. The other is refused at its next renewal, its admins see why, and you get a `LicenceEvents` warning.
  - **Rewriting the program itself,** which gets past any licence check in any self-hosted product. The licence terms cover it.

**If your licence server is down,** nothing happens straight away. Each licence lasts 30 days and renewal is retried every day, so a club notices nothing unless renewal fails for more than two weeks.

### When renewal keeps failing

| Licence age | What happens | What server admins see |
|---|---|---|
| Days 0–14 | Normal. The renewal at day 14 gives a fresh 30 days. | Nothing |
| Under 14 days left (renewal has been failing) | Normal. Renewal is retried every day. | A portal warning and an email: "The licence expires on 1 Dec. Automatic renewal has failed since 17 Nov. Check this server can reach the licence server, or renew now." |
| Day 30: the licence expires | **14 days' grace.** Everything keeps working normally. | A warning on every portal page, and emails on grace days 0, 7, 11 and 13: "The licence has expired and must be renewed." |
| Day 44: grace is over | **Every club on the server becomes read-only** (see the next table). Nothing is deleted. | "This server is read-only until its licence is renewed." Everyone else sees the read-only banner in the app (club v2). |
| A valid licence arrives | **Everything works again immediately.** | "Licence renewed. Everything works again." |

- **A brand-new server** with no licence yet lets server admins sign in and enter an activation code, but can't create clubs until it is activated.
- **Two things can make the server read-only,** and the stricter one applies: its payment status (trial ended, grace over, cancelled), and a licence that couldn't be renewed. Either way, every club on the server is affected together.

### What each licence status allows

| Status | Members | Officials and admins | Races already under way |
|---|---|---|---|
| `Trial` (7 days), `Active` | Everything the plan includes | Everything the plan includes | Normal |
| `PastDue` (14 days' grace) | Everything | Everything. Only server admins see a payment warning, in the server's admin portal. | Normal |
| `Suspended` (grace over), `Expired` (trial ended or period ran out), `Cancelled` (on request), **or the server's licence lapsed** (grace over) | **Read-only, for ever**: sign in, see and export everything (races, results, birds, members, history) | **Read-only**: nothing can be created, added, approved or edited. No new clubs, races, birds, members, registrations, entry approvals (including from linked servers) or checkouts, and no changes to existing records. | **They finish normally.** A race that was basketed or later when read-only began can still clock, sync from offline race day, calculate results and finalise for **7 days**, so no race that has flown is ever lost. |

**A club can still take back what it shares:** a post under Public, its contact details and listing under Public, its board's visibility. Each is one narrow path past the read-only check (`Clubs\TakeBack.cs`) that only narrows, for the club's own officials on the portal; widening any of them is still refused.

**Paying again, or renewing the server's licence, restores everything immediately.** The next licence switches full use back on, and every club carries on as if nothing had happened. Nothing was deleted, so nothing needs restoring.

**Data is kept for ever. It is the club's data.** Ending a licence never deletes anything. Data is deleted only:
- when the organisation itself asks for its data to be deleted. The server's owner runs `admin delete-organization` on the server machine, with the migration login, never the program's own. The organisation's exact name is the confirmation, and its final export (personal data included) is written before anything is deleted. History goes too: inside one transaction, history is switched off on the three temporal tables and the row-level security rule on `RegisteredPigeons` is lifted (SQL Server won't switch history off under it), and both are back before the transaction ends. It is refused, with the reasons listed, while other organisations rely on its records: member clubs, other clubs' birds in its races, its birds in other organisations' races or standings, its stations used by other organisations' races, or lofts it verified in other clubs. Profiles it made that nobody claimed go with it; members' own accounts stay. The audit log keeps the record of the deletion. Or
- when a member asks for their own personal data to be erased, which the law requires. Their personal fields are anonymised and race results stay as "Former member".

A member's own loft data on their device is never affected by anything here.

### Licence notifications (email)

**Licence emails go to server admins only**, well ahead of anything that limits the server, so nobody is caught out. Club admins, officials and members get no licence emails; if the server becomes read-only, they see the read-only banner in the app (club v2). The club server sends these emails itself, from the dates in its licence, so they go out on time even when the licence server can't be reached.

| When | Message (summary) | Sent to |
|---|---|---|
| Trial starts | "This server's 7-day trial has started. It ends on 9 Nov." | Server admins |
| 2 days before the trial ends | "The trial ends in 2 days. Activate to keep full use." | Server admins |
| Trial ended without activation | "This server is now read-only. Your data is safe, and you can activate any time." | Server admins |
| 14 and 3 days before the paid period ends | "This server's subscription renews on 1 Dec." | Server admins |
| Payment missed (grace day 0) | "Payment is overdue. You have 14 days before the server becomes read-only." | Server admins |
| Grace days 7, 11 and 13 | "7 days left to pay" (then 3 days, then 1 day). | Server admins |
| Read-only begins (grace day 14) | "This server is read-only. Races already under way can finish until 23 Nov." | Server admins |
| While read-only | A reminder that full use returns on payment | Server admins: weekly for 4 weeks, then monthly |
| Payment received | "Welcome back. Everything works again." | Server admins |
| Cancelled on request | "Cancelled. Your data stays, and you can come back any time." | Server admins |
| Licence renewal failing: under 14 days left | "Automatic licence renewal has failed since 17 Nov. The licence expires on 1 Dec." | Server admins |
| Licence expired (grace day 0) | "The server licence has expired. Renew within 14 days to keep full use." | Server admins |
| Licence grace days 7, 11 and 13 | "7 days left to renew the server licence" (then 3 days, then 1 day). | Server admins |
| Read-only after renewal failed (grace day 14) | "This server is read-only until its licence is renewed. Races already under way can finish." | Server admins |
| Licence renewed after lapsing | "Licence renewed. Everything works again." | Server admins |

**Sending rules:**
- **Email only.** Every recipient with a confirmed email address gets the message. WhatsApp was considered and dropped on 2 November 2026.
- **Timing:** licence emails go at 09:00 in the server's time zone (a server setting in its configuration, `Server:TimeZone`, UTC unless set), so a whole day's notices arrive together. The server works them out every hour from its licence's dates, and each one is sent once.
- **One up-to-date email:** the trial, the payment and the licence each send only their latest stage. A server that was switched off for a while sends, for example, "3 days left", not every notice it missed. "Welcome back" and "Licence renewed" go once for each lapse that was told about.
- **Wording:** every message says what happens, by which date, and the one thing to do. Messages carry a plain sign-in link, never a login token or password.
- **Opting out:** licence and billing emails to **server admins** are essential and can't be turned off. Members can turn off non-essential emails.
- **Reliability:** see `OutboundEmails` below for duplicate protection, retries and the server admins' list of failed emails.
- **Reuse:** the same table and worker can carry other emails later (results published, bird verified, race reminders). Each is a new `TemplateKey`, with no schema change.

### 18. InstallationLicence (`InstallationLicence`)

This club server's own licence. There is only ever one row.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `int` | **PK** | No | Always `1`. |
| `InstallationId` | `uniqueidentifier` | | Yes | Given by the licence server at activation. `NULL` until then. |
| `LicenceServerUrl` | `nvarchar(255)` | | No | Your licence server's address, `https://` only. |
| `InstallationSecretProtected` | `varbinary(512)` | | Yes | This server's login to the licence server, encrypted with Data Protection. |
| `LicenceToken` | `nvarchar(max)` | | Yes | The newest valid signed licence, exactly as received. **Verified again every time it is loaded.** |
| `TokenIssuedAtUtc` | `datetime2(3)` | | Yes | Copied from the token, for display only. |
| `TokenExpiresAtUtc` | `datetime2(3)` | | Yes | Copied for display only. Editing it changes nothing, because the token itself is checked. |
| `LastRenewalAttemptAtUtc` | `datetime2(3)` | | Yes | |
| `LastRenewalSucceededAtUtc` | `datetime2(3)` | | Yes | |
| `LastRenewalError` | `nvarchar(500)` | | Yes | In plain words for the admin page, for example "Could not reach the licence server". Never the secret. |
| `LatestServerVersion` | `nvarchar(30)` | | Yes | The newest club server version the licence server last named, digits and dots only. `NULL` when it named none. For the update notice only. |
| `HighestTimeSeenUtc` | `datetime2(3)` | | No | The latest time this server has seen, to spot a clock set back by accident. It can be edited like any row, so the licence's signed issue time is the real floor. |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:*
  - **One row only:** `CHECK (Id = 1)`.
  - `CHECK (LicenceServerUrl LIKE 'https://%')`.
  - The installation and its login are set together: `CHECK ((InstallationId IS NULL AND InstallationSecretProtected IS NULL) OR (InstallationId IS NOT NULL AND InstallationSecretProtected IS NOT NULL))`.
  - A token needs an installation and both its dates: `CHECK ((LicenceToken IS NULL AND TokenIssuedAtUtc IS NULL AND TokenExpiresAtUtc IS NULL) OR (LicenceToken IS NOT NULL AND InstallationId IS NOT NULL AND TokenIssuedAtUtc IS NOT NULL AND TokenExpiresAtUtc IS NOT NULL AND TokenExpiresAtUtc > TokenIssuedAtUtc))`. Every column is tested with `IS NOT NULL` first, because a comparison with an empty value counts as "unknown", and SQL lets "unknown" pass a check.

### Working out what the server may do

One function, `GetEntitlements()`, cached for a few minutes and cleared whenever a new licence arrives:

1. **Check the server's licence.** If there is none, or it is more than 14 days past its expiry, the whole server is **read-only**.
2. **Work out its status from its dates:** trial end, paid-until date plus 14 days' grace, and cancelled. If the status allows the action, the plan's flags decide the optional features (for example offline race day or server links).
3. **Otherwise the server is read-only, for every club on it.** Signing in, viewing and exporting need no entitlement and always work. Creating or changing anything is refused. Racers see "This club server is read-only until its licence is active again. Your own loft records are unaffected."

### Sending email: standard SMTP, set up by the administrator

- **How:** SMTP through the program's own small mail client, built on .NET's own TLS (`SslStream`), which is first-party. .NET's `SmtpClient` can't do SSL/TLS on port 465, and Microsoft no longer recommends it for new code; the library Microsoft points to instead (MailKit) is third-party. The administrator enters the mail account on the server's admin pages (`SmtpSettings`, below). No email SDK or outside email API is needed.
- **Security is not optional:**
  - **Always encrypted, two ways:** **SSL/TLS** on port 465 (encrypted from the first byte; recommended, RFC 8314) or **STARTTLS** on port 587 (or 2525), which must succeed before anything else is sent. There is no "unencrypted" setting.
  - **Certificates and TLS:** the operating system checks the mail server's certificate (chain, dates and name) and chooses the TLS version (Microsoft's advice). The password is only ever sent inside the encryption, and anything a STARTTLS server sends before encryption starts is refused (RFC 3207).
  - **Always signed in:** with a username and password, or an *app password* where the mail service offers one. The password is encrypted with ASP.NET Core Data Protection and never shown again after saving.
  - **Sender domain protected:** the domain in the From address must publish **SPF, DKIM and DMARC** records. Recipients' mail servers then trust the emails, and nobody can send fake ones in your name. The admin page shows a warning until a test email has been delivered.
- **Which mail services work:** any service that accepts a password over SSL/TLS or STARTTLS, such as a web host's mailbox, an SMTP relay service, or Gmail and Google Workspace with an app password (`smtp.gmail.com`, port 587, 2-step verification on).
- **Microsoft mailboxes don't work with plain SMTP passwords.** Outlook.com and Hotmail need "Sign in with Microsoft" (OAuth) for SMTP since September 2024, and Microsoft 365 switches password sign-in off by default at the end of December 2026. Use another service for sending.
- **The mail client's limits:** it sends plain-text notification emails with a password sign-in (PLAIN or LOGIN, only inside the encryption). It can't sign in with OAuth.
- **A more secure option later:** an email service's HTTPS API, called with `HttpClient`, can be added without table changes (see **Open decisions**).
- **Not Azure Communication Services.** Microsoft announced in September 2026 that its standalone Email service retires on 30 September 2028, and new sign-ups closed on 23 October 2026.

### 19. OutboundEmails (`OutboundEmails`)

The "outbox": every email to be sent, with its delivery result.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `bigint IDENTITY` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | Yes | |
| `RecipientUserId` | `uniqueidentifier` | **FK → Users.Id** | No | The address is read from `Users` at send time, never copied here. |
| `TemplateKey` | `nvarchar(100)` | | No | For example `licence.grace.daysLeft`. The wording lives in templates, not in the database. |
| `TemplateDataJson` | `nvarchar(max)` | | No | Values filled into the template (club name, date, days left). Never secrets or tokens. |
| `DedupKey` | `nvarchar(200)` | **Unique** | No | For example `licence:{InstallationId}:{PaidUntil}:grace-7d:{UserId}`. |
| `Status` | `nvarchar(30)` | | No, default `Pending` | `Pending` / `Sent` / `Failed` / `Skipped` (no confirmed address, or the reason no longer applies, such as payment arriving first). |
| `NotBeforeUtc` | `datetime2(3)` | | No | Send time (09:00 local). |
| `Attempts` | `int` | | No, default `0` | |
| `NextAttemptAtUtc` | `datetime2(3)` | | Yes | |
| `SentAtUtc` | `datetime2(3)` | | Yes | |
| `MessageId` | `nvarchar(200)` | | Yes | The email's `Message-ID` header, to match bounce reports. |
| `LastError` | `nvarchar(500)` | | Yes | The mail server's reply code and text. Never the recipient's address or any password. |
| `CreatedAtUtc` | `datetime2(3)` | | No | |

- *Database enforces:*
  - Unique `DedupKey`, `CHECK (Attempts >= 0)` and `CHECK (ISJSON(TemplateDataJson) = 1)`.
  - `SentAtUtc` is set exactly when `Status = 'Sent'` (two checks).
- *Index:* `(NextAttemptAtUtc) WHERE Status = 'Pending'` for the worker.
- *Before sending,* the worker checks that the reason still applies. A "7 days left" email for a club that has since paid becomes `Skipped`.
- *Duplicates:* a scheduler that runs twice, or a server restart, can't send an email twice, because the `DedupKey` already exists.
- *Pace:* the worker sends at most a set number of emails per minute (a setting), so it stays within the mail account's sending limits.
- *Retries:* after 1 minute, 5 minutes, 30 minutes, 2 hours and 12 hours, then `Failed`. Failed emails appear on a list for server admins. A fault about one email while it is being prepared (a record it needs that can't be read) is a try for that email, and the outbox goes on to the next; an email whose words can't be made at all fails at once. Only a fault of the whole run (the database away) ends the run.
- *Retention:* sent emails are kept for 2 years as proof the club was told, then deleted. This is system data, not club data.

### 20. SmtpSettings (`SmtpSettings`)

The mail account the server sends through, entered by an administrator on the admin pages.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id**, Unique | Yes | `NULL` = **the server's own account**, used for licence notices and every other server email. Later, a club can add its own row, so its emails to members come from its own address. |
| `Host` | `nvarchar(255)` | | No | For example `smtp.gmail.com`. |
| `Port` | `int` | | No, default `587` | `465` for SSL/TLS; `587` or `2525` for STARTTLS. |
| `Security` | `nvarchar(20)` | | No, default `StartTls` | `SslTls` (encrypted from the start) / `StartTls` (upgraded before anything else is sent). |
| `UserName` | `nvarchar(255)` | | No | |
| `PasswordProtected` | `varbinary(1024)` | | No | Encrypted with ASP.NET Core Data Protection. **Never returned by the API**: the admin page shows "•••• (saved)" and only accepts a new one. |
| `FromAddress` | `nvarchar(256)` | | No | Must belong to a domain with SPF, DKIM and DMARC. |
| `FromName` | `nvarchar(100)` | | No | For example "PigeonRacers". |
| `ReplyToAddress` | `nvarchar(256)` | | Yes | |
| `LastTestedAtUtc` | `datetime2(3)` | | Yes | |
| `LastTestSucceeded` | `bit` | | Yes | |
| `ReminderLeadMinutes` | `int` | | Yes | How many minutes before a member's reminder is due its email goes out; `NULL` is 20. Set under **Settings → Notifications → Reminder emails**: 5, 10, 15, 20, 30, 45, 60, 90 or 120. Only on the server's own row. |
| `UpdatedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | |
| `UpdatedAtUtc` | `datetime2(3)` | | No | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:*
  - Unique `OrganizationId`. SQL Server allows only one `NULL` in a unique index, so there is exactly **one** server account.
  - **Always encrypted, on the usual ports only:** `CHECK ((Security = 'SslTls' AND Port = 465) OR (Security = 'StartTls' AND Port IN (587, 2525)))`.
  - `LastTestSucceeded` is set exactly when `LastTestedAtUtc` is (two checks).
- *API rules:*
  - **Who can edit:** only server admins (`PlatformRole = ServerAdmin`) may change the server account. A club `Admin` may change only their own club's row, once that feature exists.
  - **Test before use:** after any change, a test email must reach the editor's own address. Until then the previous settings keep being used.
  - **Audit:** every change goes into `AuditLog`, without the password, and so does every test email (`Email.Tested`: who sent it, whether the mail server took it and why not, never the password or the address, which is the sender's own; 22 Dec 2026, batch S10).
  - **No probing the internal network:** the host is looked up before connecting, and the server refuses to connect to private, loopback or link-local addresses. Otherwise anyone who can edit the settings could probe machines inside the server's own network. The host is checked when saved and again just before each send, and the program then connects to the very addresses it checked, so a DNS answer that changes in between (DNS rebinding) can't point it inside the network.

## Members' reminders

The server emails members their reminders shortly before each is due (owner's decision, 5 November 2026). The reminders are kept in the member's app; the app sends the upcoming ones here only after the member says yes (see `PigeonRacers_Club_DB_Design_v2.md`, **Reminder emails**). One server emails each member: the one they said yes to.

- **The app's two calls:** `PUT /api/v1/me/reminders` sends one computer's whole list (`deviceId` and up to 200 reminders, each with `id`, `title`, `area`, `when` and `dueAtUtc`), replacing what that computer sent before. `DELETE /api/v1/me/reminders/{deviceId}` forgets that computer's list when the member says no. Both need a signed-in member and act only on their own rows.
- **Checked, not repaired:** a list with more than 200, the same reminder twice, missing or over-long words, control characters, or a time more than 2 days ago or more than 31 days ahead is refused with `400` and nothing changes.
- **The job,** every minute: reminders not yet emailed that are due within the lead time (`SmtpSettings.ReminderLeadMinutes`, 20 unless changed) go into `OutboundEmails` as **one email per person**, so reminders due together arrive together. Only to confirmed addresses of people who are neither blocked nor erased. A reminder more than 30 minutes late isn't emailed.
- **Once each:** a reminder emailed isn't emailed again, unless the app sends it with a new time (a repeating reminder moving on), when it is emailed again before that time. The outbox's `DedupKey` (`member.reminders:{UserId}:{minute}`) stops a job that runs twice from sending twice.
- **The email** (`member.reminders`) lists each reminder's words, area and time as the member's own computer wrote it, because the server doesn't know their time zone, and says how to stop them.
- **Nothing kept for long:** each reminder is deleted 2 days after it was due, all of a member's when they are erased, and a computer's list when the member says no there.

### 43. MemberReminders (`MemberReminders`)

A member's upcoming reminders, from their app, for the emails.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `UserId` | `uniqueidentifier` | **PK**, **FK → Users.Id** | No | |
| `DeviceId` | `uniqueidentifier` | **PK** | No | A random number the app made for itself, so two computers don't overwrite each other's lists. |
| `ReminderId` | `uniqueidentifier` | **PK** | No | The reminder's own number in the app. |
| `Title` | `nvarchar(200)` | | No | |
| `Area` | `nvarchar(30)` | | No | Such as Health, Races, Breeding or Your reminder. |
| `DueText` | `nvarchar(40)` | | No | When, as the member's computer writes it, such as "Thu 5 Nov, 08:00". |
| `DueAtUtc` | `datetime2(3)` | | No | |
| `EmailedAtUtc` | `datetime2(3)` | | Yes | Set when its email is queued. Cleared when the app sends it with a new time. |
| `UpdatedAtUtc` | `datetime2(3)` | | No | |

- *Index:* `(EmailedAtUtc, DueAtUtc)` for the job.
- *Tenancy:* a person's own, not a club's: row-level security filters it to the person (`dbo.PersonPredicate(UserId)`), and the job uses the `IsPlatform` bypass.
- *Retention:* as above. Never in exports or backups of a club, because it belongs to no club.

---

## Sign-in, two-step verification and sessions

Signing in has three steps. All of them happen in the API, and the app only shows the screens (`PigeonRacers_Club_DB_Design_v2.md`, **Signing in**).

1. **Email and password**, checked by ASP.NET Core Identity, which also hashes the password. After 5 wrong attempts the account locks for 15 minutes.
2. **Two-step verification** with an authenticator app, using TOTP (RFC 6238): 6-digit codes that change every 30 seconds. Microsoft Authenticator, Google Authenticator, Authy, 1Password and similar apps all work.
   - **Required** for anyone who is a ClubOfficial in any club, and for server admins, in the portal and the app alike (owner's decision, 17 November 2026). They can't use those roles until it is set up. A club official who signs in to the portal without it is taken to set it up, once the password is right; in the app they are refused, after the right password only, with where to set it up (`twoStepSetupNeeded`, naming the portal's sign-in page). A Remember me sign-in of an official or admin without it isn't renewed, and someone made an official without it has every sign-in ended, so no older sign-in carries on. **Required for members on the portal** too (owner's decision, 19 November 2026; **A member's own pages on the portal**): taken to set it up once the password is right, as an official. **Optional** for members in the app, and encouraged.
   - **Setting it up:**
     - The server makes a secret key (Identity's `ResetAuthenticatorKeyAsync`) and shows it as text in groups of four.
     - It also shows a QR code of `otpauth://totp/PigeonRacers:{email}?secret=…&issuer=PigeonRacers`, made with QRCoder (the approved exception to the first-party rule for this).
     - Setup finishes when the user enters one valid code.
   - **Recovery codes:** 10 single-use codes (Identity's `GenerateNewTwoFactorRecoveryCodesAsync`), shown once. Making new ones cancels the old ones.
   - **Each code works only once.** A code is accepted in its own 30-second step, or one step either side for clock drift, but never twice: `Users.LastAuthenticatorTimeStep` records the last step used. A code someone saw over your shoulder is then useless.
   - **Secrets are encrypted.** Identity keeps the authenticator key and recovery codes in its `AspNetUserTokens` table. They are stored **encrypted with ASP.NET Core Data Protection** (through a small custom user store), so a copy of the database alone can't produce codes.
   - **Wrong codes** count towards the same lockout as wrong passwords. Every wrong try is counted before the password or code is checked, in one statement, so however many arrive at once at most 5 are checked before the account locks.
   - **Turning it on** needs a sign-in from the last 15 minutes to start and from the last 30 to confirm the code, so a start at minute 14 isn't lost at minute 16 (the portal's set-up runs on its own 15-minute sign-in; in the app an older one is answered 403, "Sign in again, then turn on two-step verification."), and the owner is emailed that it was turned on.
   - **Remembered computers:** signing in to the app with a code can ask the server to remember that computer (`RememberDevice`). It gets a random key once, and the server keeps only its SHA-256 hash (table 41). Later sign-ins that send the key need the password only, and the sign-in log says so (`SignedInRemembered`). A computer is remembered from the code, never extended, for **30 days for a ClubOfficial and a server admin, and 90 for everyone else**, by the person's highest role in an active membership. The role is read at every sign-in, so someone promoted gets the shorter time on computers already remembered. The reply that asks for the code says how many days, so the app's popup can too; it is sent only after the right password. On the portal the key is in a `__Host-` cookie that scripts can't read, for those who tick it (owner's decision, 5 Nov 2026), and a browser is remembered for 30 days whoever it is (19 Nov 2026); it should stay off on a shared computer.
   - **On the portal the code is a popup** after the password, the same as in the app. The password goes no further than the first step and isn't sent back in the page: the popup carries a sealed note (Data Protection) saying who and when, which lasts 5 minutes and ends when the account's security stamp changes. A wrong code stays in the popup and counts towards the lockout.
   - **Adding a club asks for the code again,** even on a remembered computer: joining a club, or accepting an invitation, is refused with `authenticatorCodeNeeded` until the code is sent with it. A new club means new people seeing your details, so a stolen laptop with a saved password can't do it.
   - **The code typed to sign in counts for 10 minutes** (owner's decision, 5 Nov 2026): adding a club then doesn't ask again. Only that sign-in's first access token carries when the code was typed, inside the protected token, so a refreshed token, or a remembered computer's sign-in, still asks.
   - **Lost phone:** only a server admin (or support) can reset two-step verification, after checking the person's identity. A server admin's own reset needs another server admin, or the command on the machine if there is none (see **Setting up a new server and recovering access**). The reset is written to `AuditLog`, and all the person's sessions are ended.
3. **A session starts** (a `UserSessions` row) and the app receives two tokens:
   - An **access token**, valid for 15 minutes. The server doesn't store it.
   - A **refresh token**, a random 256-bit value given to the app once. The server keeps only its SHA-256 hash. Each refresh replaces it with a new one.

**How long you stay signed in:**

| Choice | Session ends | Where the app keeps the refresh token |
|---|---|---|
| **Remember me** off | When the app closes, and at most **12 hours** after signing in | Memory only |
| **Remember me** on | **30 days after signing in**, however often the app is used. The end date never moves. | The device's secure store |
| On the portal | The same: at most 12 hours, or 30 days with **Remember me** (owner's decision, 5 Nov 2026) | A cookie, which outlives the browser only with Remember me |

After a session ends, the person signs in again with their password and, unless the computer is remembered, an authenticator code. During a session no further codes are asked for.

**Forgotten password:** the app's sign-in screen asks the server to email a 6-digit code. The code is Identity's own password-reset token, made when the email is sent, so it never waits in the outbox, and it works once, for a few minutes, and only within 15 minutes of its email, at most five such emails a day (as every emailed code: **Inviting a racer**, step 4). The reply is the same whether or not the address has an account (S-12). Typing the code and a new password sets the password, ends every session and emails the person. Wrong codes count towards the lockout. Server admins and support use their own way, below.

**Forgotten password, on the portal:** the portal's sign-in page asks for the address and emails a **link** (owner's decision, 5 Nov 2026). The reply is the same for everyone and for unknown addresses (S-12), and only the claimed, open accounts of those who may sign in to the portal get anything (server admins, club officials, and members of an active club, 19 Nov 2026). The link's token has its own provider, lasts **1 hour** and carries the security stamp, so it works once; it is made when the email is sent, so it never waits in the outbox. It goes to an unconfirmed address too, since a server admin often hasn't confirmed theirs. Two-step verification stays on, so the email alone doesn't get anyone in. Saving a new password ends every sign-in, forgets every remembered computer and emails the person.

**Sessions end early when:**
- the person signs out, or uses **Sign out everywhere**;
- the password or two-step settings change, which ends every other session;
- an admin ends a lost device's session, or the account is disabled;
- **an old refresh token is used again.** That means a copy exists somewhere, so the session ends and the person gets an email.

The **Signed-in devices** page lists the person's open sessions (device name, signed in, ends, last used), and each one can be signed out.

### 21. UserSessions (`UserSessions`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `UserId` | `uniqueidentifier` | **FK → Users.Id** | No | |
| `DeviceName` | `nvarchar(100)` | | No | Given by the app, for example "PigeonRacers on LOFT-PC (Windows)". Shown on **Signed-in devices**. |
| `RememberMe` | `bit` | | No | |
| `CreatedAtUtc` | `datetime2(3)` | | No | The moment of signing in. |
| `ExpiresAtUtc` | `datetime2(3)` | | No | Fixed end: 30 days after signing in with Remember me, 12 hours without. **Never moved.** |
| `RefreshTokenHash` | `binary(32)` | **Unique** | No | SHA-256 of the current refresh token. The token itself is never stored. |
| `PreviousRefreshTokenHash` | `binary(32)` | | Yes | The token just replaced, kept to spot reuse. |
| `LastRefreshedAtUtc` | `datetime2(3)` | | Yes | |
| `RevokedAtUtc` | `datetime2(3)` | | Yes | |
| `RevokedReason` | `nvarchar(30)` | | Yes | `SignOut` / `SignOutEverywhere` / `PasswordChanged` / `TwoFactorChanged` / `TokenReuse` / `AdminRevoked` / `AccountDisabled` / `LocalRecovery`. |

- *Database enforces:*
  - Unique `RefreshTokenHash`.
  - `CHECK (ExpiresAtUtc > CreatedAtUtc)`.
  - **The 30-day limit:** `CHECK (ExpiresAtUtc <= DATEADD(day, 30, CreatedAtUtc))`.
  - **The 12-hour limit without Remember me:** `CHECK (RememberMe = 1 OR ExpiresAtUtc <= DATEADD(hour, 12, CreatedAtUtc))`.
  - `RevokedAtUtc` and `RevokedReason` are set together (two checks).
- *Index:* `(UserId) WHERE RevokedAtUtc IS NULL`, for the Signed-in devices page.
- *Refreshing:* allowed only while `RevokedAtUtc IS NULL` and `ExpiresAtUtc` is in the future. A refresh swaps `RefreshTokenHash` (keeping the old one in `PreviousRefreshTokenHash`) and leaves `ExpiresAtUtc` alone.
- *Clean-up:* sessions that ended more than 90 days ago are deleted.

---

## Profiles, invitations and joining

### The profile

A person's profile is part of `Users`: first name, surname, display name, email, phone number, and a picture (`ProfilePhotos`).

- **A club can create it** before the person has ever used the app (see **Inviting a racer**). That club's officials can edit it until it is claimed.
- **Once claimed, it belongs to the person,** and they can change all of it. Their club's officials and a server admin can also change their phone number and address, because people's details change and they often ask the club to see to it (see **Changing a member's details**). Only the person changes their names and email address, except that a server admin can correct names.
- **Club details stay with the club:** membership number, role, status and lofts are in `Memberships` and `MemberLofts`, and officials keep editing those.
- **Who sees it:** the person, plus officials of the clubs they belong to, and server admins. Other members see only display names, in results. Boards and linked servers never show email addresses, phone numbers, addresses or pictures.

### Changing a member's details

Owner's decision, 9 November 2026. On the portal's **Club members** page a club's official, or a server admin, changes a member's phone number, address and membership number. One profile can belong to several clubs, so one club's change shows in the others; the email and the audit row are what keep that honest.

- **The email address stays the person's own,** because a password reset goes to it: letting someone else change it would let them take the account.
- **The member is emailed at once** (`member.details-changed`): "[Name] has on behalf changed your personal details (phone number, address), please have a look. If you did not authorise this, please contact your club official", with the club's contact details (`Organizations.ContactEmail`, `ContactPhone`) and the person's who changed it. It names which fields, never what they became. The contact details are read when the email is sent, so none of them waits in the outbox. Someone with no confirmed address can't be told, and the page says so.
- **Audited** (`Member.DetailsChangedOnBehalf`), also by field name only.

### Suspending a member

Owner's decision, 9 November 2026. For someone who oversteps: nothing is deleted at first, they get 30 days' notice, and all they can do meanwhile is download their data.

| Rule | Detail |
|---|---|
| Who | A club's official or a server admin, for an ordinary member. Only a server admin, for a club official or another server admin. Nobody suspends themselves. Also in the app, for officials. |
| Asked for | A reason, in plain words. The member reads it. |
| What happens | `Status = Suspended`, `RemovalDueAtUtc` 30 days on, and an email (`member.suspended`) with the reason, the date, what happens then and who to contact. Their club pages are refused. |
| What they can still do | Sign in and download everything held about them (`GET /api/v1/me/export`, **Download my data** in the app). If they are suspended in every club they belong to, their profile can't be changed either. In another club where they're active, nothing changes. |
| Lifting it | Before the date, the club's official or a server admin; but what a server admin decided only a server admin undoes. They become an ordinary active member, and the email says so (`member.reinstated`). |
| A club official | Stops being one at once and doesn't get it back by being reinstated. Any race day they downloaded is revoked so the club can carry on, and their sign-ins end. If they were the club's **only** official, someone takes over in the same step (see below). |
| When the date comes | A job every hour ends the membership as removing a member does: `LeftDate` set, birds retired as `OwnerLeft`, results kept. The club's results show them as "Former member". |
| The account | **If it was their last club, the account is erased,** the same way as a request to be forgotten (see **Security 6**). **If they still belong to another club it stays:** one club can't delete what another club's member relies on. A server admin's account always stays. A membership that is only pending or invited doesn't keep an account. |
| Their own computer | The records in their app are theirs and aren't touched. |

**A club always keeps an official.** Suspending, removing or taking the status from a club's only active official needs the new official named in the same step, an active member who can sign in, or it is refused; with nobody to name, someone has to be added to the club first. A club's only official can't be erased or blocked either until someone takes over.

### Profile pictures

| Rule | Detail |
|---|---|
| Who can upload | The person, or an official of the club that manages an unclaimed profile. |
| Accepted files | JPEG and PNG, recognised from their first bytes. The file name and the declared type are ignored. |
| Upload limits | 5 MB per request, and 10 uploads an hour per person. |
| Before decoding | The image size in the file's header is read first. More than 8,000 pixels on a side, or 40 megapixels, is refused, so a small file can't expand into gigabytes of memory (a "decompression bomb"). |
| Decode check | The whole image is decoded. A broken or crafted file fails here and is refused. |
| What is stored | A new JPEG made from the decoded pixels: at most 512 × 512 pixels, quality 85, with **all metadata removed**, including the GPS location that phone cameras record. Nothing from the uploaded file itself is kept. |
| Where it is stored | In the database by default (`ProfilePhotos`, at most 200 KB each). Backups, restores and every kind of hosting then work the same, with no extra file storage. A thousand members take about 50 MB. A server admin can choose **Azure Blob Storage** instead (`PictureStorage`): a private container, reached through its REST API over HTTPS with the server's managed identity, so no key is stored. Pictures already stored stay where they are. |
| Serving | Only to signed-in people allowed to see the profile, from `/api/v1/users/{id}/photo`, as `image/jpeg` with `X-Content-Type-Options: nosniff`, private caching, and an ETag made from its hash. |
| Erasure | Erasing the person deletes the picture. |

**Decoding needs a library.** .NET has no first-party image decoder that runs on Linux: `System.Drawing` is Windows-only since .NET 6. The server uses **SkiaSharp**, the cross-platform option Microsoft's own documentation points to, with its Linux library that needs no extra system libraries. It is an approved exception to the first-party rule (4 November 2026), pinned to an exact version and patched monthly. The camera's orientation is applied to the pixels, so the stored picture stands upright.

### Club logos

Each club, federation or one-loft race can have one logo. It shows on the club's page, on the portal and in the app.

| Rule | Detail |
|---|---|
| Who sets it | The club's officials, from the app (`PUT /api/v1/clubs/{id}/logo`) or on the club's page in the portal, or a server admin there. Removing it works the same way. |
| Checks | The same as profile pictures: JPEG or PNG by their first bytes, 5 MB, 10 uploads an hour, the header size checked before decoding, the whole image decoded. |
| What is stored | A new **PNG** made from the decoded pixels, so a see-through background stays see-through: at most 512 × 512 pixels and 200 KB (made smaller until it fits), with nothing from the uploaded file kept. |
| Where it is stored | Where the server keeps pictures (`PictureStorage`): the database (`OrganizationLogos`) or Azure Blob Storage. |
| Who sees it | The club's members, from `/api/v1/clubs/{id}/logo`, and its officials and server admins on the portal. Served as `image/png` with private caching and an ETag. In the app it heads the club's card under **My clubs** (owner's request, 12 Nov 2026), and the club's own page, and shows in the connection icon's list. |
| Asked again | The app keeps a logo and asks with its ETag at most once a day (owner's request, 12 Nov 2026). The access check comes first; then an unchanged logo is answered **304 Not modified** from its hash alone, with its ETag and caching, without reading the picture (from Azure Blob Storage, say). A page asks for a logo with `?v=` the start of its hash (12 characters): that address only ever holds that picture, so it is answered `private, max-age=31536000, immutable` and the browser downloads it once; asked for without `v`, or with another, `private, max-age=300` (22 Dec 2026, batch S10). |
| Audit | Every change and removal goes into `AuditLog`. Deleting the organisation deletes its logo. |

### Inviting a racer

1. **An official creates the racer:** first name and surname, plus optionally email, phone number and membership number.
   - The server creates an unclaimed profile (`ClaimedAtUtc` empty, `CreatedByOrganizationId` set to the club) and an `Active` membership.
   - The club can now record lofts, register birds and enter races for them, whether or not they ever use the app.
2. **If an email address is given,** the server sends an invitation (`MemberInvites`, valid for 14 days). It names the club, gives **the club's address** and says: "Open PigeonRacers, choose **Connect to your club**, paste the address, then choose **Create an account** with this email address."
3. **The racer creates an account there,** with that email address. The app needs nothing else: it's the same screen as for anyone joining. The reply is the same whether or not a profile is waiting, so the screen can't be used to find out who is a member.
4. **The emailed code proves the address and hands over the profile.** The confirmation code goes to that address, and the app sends it with the password typed at sign-up. Wrong codes count towards the lockout, because a right one hands over a profile; so do a new sign-up's, because a right one confirms an address that someone else may have typed (each counted before it is checked). Every refusal gets the one answer, which never tells whether the address has an account or is locked: "That code isn't right, or it's more than a few minutes old. Ask for a new one; after several wrong tries, wait 15 minutes first." This code and a forgotten password's (a move's keeps its own rule) count only within 15 minutes of an email of their kind, as the outbox shows it (sent less than 15 minutes ago, or still waiting to go and asked for less than 15 minutes ago); an older one is answered as a wrong code, its try counted first. At most five emails with a code of one kind go to an account in a day, counted where they are queued: the calls anyone can make answer as before, and the portal's Home says "We've emailed you five codes today, the most we send in a day. Try again tomorrow." (23 Dec 2026, batch S12p; S-08, S-12).
   - **Whoever proves the address chooses the password** (S-08): if someone else signed up with the address first, the account becomes the confirmer's, with the password sent with the code; every sign-in and remembered computer of the first ends and two-step verification is taken off, all in one transaction with the confirmation (a failure in the middle leaves the first password and a code that still works), and the address is emailed that its password was changed. The names they typed stay until changed. This is only for an account nobody ever used (never signed in, no two-step): any other, such as a server admin's later made an ordinary account, is confirmed only with the right code and its own password, and a wrong password is refused like a wrong code and counted. This confirms only an open account with no platform role, as sign-up and sending the code again do: a server admin confirms on the portal's Home, signed in. On the portal, an account whose address is not proved is told so after the right password ("Confirm your email address first"), before any two-step set-up.
   - `ClaimedAtUtc` is set, the profile is now theirs, and the invitation is marked as accepted. The address is emailed that the profile the club kept is now its account, and to tell the club at once if that wasn't them, queued in the same transaction (23 Dec 2026, batch S12p; S-08).
   - The club's terms are asked for when they next open **Club**, as for someone a club put straight in (see **Putting someone straight into a club**). Nothing of theirs is shared until they agree.

5. **If the email already belongs to an account** on this server, no second profile is made.
   - The membership is created as `Invited` for that account, and the person accepts or declines it in the app after signing in.
   - The official gets the same "invitation sent" message either way, and sees only the email address they typed until the invitation is accepted.
   - Finding the account is whole-server work for that one lookup, because row-level security hides people outside the official's own club.
   - If that account is itself an unclaimed profile another club created, creating an account with the address makes it the person's, and both clubs' memberships come with it.
6. **No email address?** The profile stays managed by the club. An official can add an email address later and send the invitation then.

An official can resend an invitation, which cancels the earlier one, or cancel it outright.

### Putting someone straight into a club

A club's **official** (in the app, Members) can put someone who already has an account straight into **their own** club as a member, and a **server admin** can do it for any club (the portal, on a person's page), with a role and a membership number (owner's decisions, 4 and 9 Nov 2026).

- Only accounts that can sign in. For anyone else, the club adds a racer it keeps and invites them (see **Inviting a racer**).
- The membership is `Active` at once. A join request or invitation the person had becomes it.
- **What they agreed to stays theirs to give (S-42).** They are emailed at once. Until they agree to the club's terms in the app, nothing of theirs is shared with the club and their changes there are refused, exactly as when a club's terms change. They can say no instead, which ends the membership (unless the club has meanwhile given them birds).
- The app shows such a club with its terms, **Agree** or **I'm not a member**, also before any club on that server is saved on the computer: signing in while connecting shows it first.
- Audited (`Membership.AddedDirectly`).

### Moving an account

A person can move one account's records into another account: to a **new email address** (they sign up with it first), or into an account they **already have** (owner's decision, 4 Nov 2026). It needs a request, proof from both accounts, and a server admin's approval.

1. **The request:** in the app, signed in to the account the records leave (**Your account**, **Move your records to another account**), the person types the other account's address and **this account's password** again. Wrong passwords count towards the lockout. The reply is the same whether or not the address has a suitable account (S-12). At most three moves are asked for from one account in 24 hours, cancelled ones counted; the fourth is refused, saying when to ask again.
2. **The other account proves it:** a 6-digit code goes to that account's confirmed address, made when the email is sent and good only for this move; 5 wrong codes cancel it, each try counted before the code is checked, in one statement, so however many arrive at once at most 5 are checked. The account the records leave is emailed too.
3. **Either account can cancel** in the app until it is done. The other account sees the request coming.
4. **A server admin approves** on the portal (**Move** beside the person under Server members or Club members, or **Account moves** on Server members), after checking it really is the person asking, and **not before a day after the code was typed**. The page shows both accounts and, for each club, what will happen, and anything that stops it. Declining needs a reason, which the person is sent.
5. **The move, in one transaction:**
   - A membership the other account doesn't share moves whole (lofts, birds, entries, results); past memberships too.
   - Where both accounts are current members of one club, the lofts, birds, race entries, outside entries, race-day checkouts and standing lines join the other membership, which keeps the higher role and a membership number if it had none; this one is closed. A standing that counted both is worked out again; a **final** one blocks the move until the club's officials reopen it. A suspended membership on either account blocks it too, so a move can't dodge a suspension.
   - A join request or invitation on either side gives way to a membership.
   - The picture moves if the other account has none.
   - The account the records left is **closed**: its name, address, phone, password and sign-in secrets are removed, as erasure does, and its sign-ins end.
   - Audited (`Account.Merged`), and the other account is emailed.
- **A server admin's account** isn't moved this way.

### Joining with the club's address

**Every club has its own address** (owner's decision, 5 Nov 2026): `https://{server}/c/{PublicSlug}`, for example `https://clubs.example.org/c/midlands-flying-club`. It is made from the club's name when the club is created, numbered if the name is taken. People never use the server's own address, and there is no join code or invitation link to pass around.

**Joining needs an official's approval.** The address isn't a secret, so this is what keeps a club's pages to its members.

1. The racer pastes the club's address in the app. The app shows the club's name, which anyone may read (`GET /api/v1/join/{address}`, rate-limited like signing in), then they sign in or create an account, read the club's policy and rules (see **A club's pages**), and agree to the consent version.
2. The membership is created as `Pending`. The app shows "Waiting for Midlands Flying Club to approve your request", and only public pages are available meanwhile.
3. An official either approves it (`Active`, with `JoinedDate` set) or declines it (`Declined`, with `LeftDate` set, so the person can ask again later).
   - **Already managed by the club?** When the requester matches a club-managed profile by name, the official can approve the request as that racer instead. The club's existing membership moves to the person's account, bringing its lofts, birds and results with it, because all of those hang off the membership. In one transaction, the pending request is closed first, then the membership moves. The club-managed profile and its picture are deleted only if it has **no other memberships**, current or past; otherwise it stays, because another club still uses it. The database refuses the delete anyway while any membership points at it. The change goes into `AuditLog`.
4. If the person already has an invitation from that club, or the club added them, the app shows that instead of asking to join.

**In a browser,** the address opens a small page with the club's name and how to use it in the app, and a link to the board if it is public.

**Officials** see the address under **Members** in the app, and server admins on the portal. An official can change it in the settings of a public board; the old address stops working, and members already connected carry on. Join attempts are rate-limited.

### 22. MemberInvites (`MemberInvites`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | |
| `MembershipId` | `uniqueidentifier` | **FK → Memberships.Id** | No | The membership the invitation is for. |
| `Email` | `nvarchar(256)` | | No | Where it was sent. Personal data. |
| `CreatedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | The official who sent it. |
| `CreatedAtUtc` | `datetime2(3)` | | No | |
| `ExpiresAtUtc` | `datetime2(3)` | | No | 14 days after sending. |
| `ClaimCodeHash` | `binary(32)` | | Yes | No longer used: the address is proved by the sign-up's emailed code. Goes in a contract step. |
| `ClaimCodeExpiresAtUtc` | `datetime2(3)` | | Yes | No longer used, as above. |
| `ClaimCodeAttempts` | `int` | | No, default `0` | No longer used, as above. |
| `AcceptedAtUtc` | `datetime2(3)` | | Yes | |
| `RevokedAtUtc` | `datetime2(3)` | | Yes | Resent, cancelled by an official, or the membership ended. |

- *Database enforces:*
  - **One open invitation per membership:** unique `(MembershipId) WHERE AcceptedAtUtc IS NULL AND RevokedAtUtc IS NULL`.
  - `CHECK (ExpiresAtUtc > CreatedAtUtc AND ExpiresAtUtc <= DATEADD(day, 30, CreatedAtUtc))`.
  - The code and its expiry go together (`CHECK ((ClaimCodeHash IS NULL AND ClaimCodeExpiresAtUtc IS NULL) OR (ClaimCodeHash IS NOT NULL AND ClaimCodeExpiresAtUtc IS NOT NULL))`), and `CHECK (ClaimCodeAttempts BETWEEN 0 AND 5)`.
  - An invitation is accepted or cancelled, never both: `CHECK (AcceptedAtUtc IS NULL OR RevokedAtUtc IS NULL)`.
- *Clean-up:* invitations closed more than a year ago are deleted.

### 23. ProfilePhotos (`ProfilePhotos`)

One picture per person, kept apart from `Users` so that loading people never loads pictures.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `UserId` | `uniqueidentifier` | **PK**, **FK → Users.Id** | No | |
| `ImageBytes` | `varbinary(max)` | | Yes | The re-encoded JPEG, never the uploaded file, when it is kept in the database. |
| `StorageKey` | `nvarchar(400)` | | Yes | The picture's full `https://` address in Azure Blob Storage, when it is kept there. |
| `Width` | `smallint` | | No | |
| `Height` | `smallint` | | No | |
| `Sha256` | `binary(32)` | | No | Used as the ETag. |
| `UploadedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | The person, or an official while the profile is unclaimed. |
| `UploadedAtUtc` | `datetime2(3)` | | No | |

- *Database enforces:* **in one place only:** `CHECK ((ImageBytes IS NOT NULL AND StorageKey IS NULL AND DATALENGTH(ImageBytes) BETWEEN 1 AND 204800) OR (ImageBytes IS NULL AND StorageKey IS NOT NULL AND StorageKey LIKE 'https://%'))`, and `CHECK (Width BETWEEN 1 AND 512 AND Height BETWEEN 1 AND 512)`.

### 36. PictureStorage (`PictureStorage`)

Where new pictures go, chosen by a server admin on the portal, under **Settings**, **Storage**. One row, for the whole server.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `int` | **PK** | No | Always 1. |
| `Provider` | `nvarchar(30)` | | No, default `Database` | `Database` / `AzureBlob`. |
| `BlobContainerUrl` | `nvarchar(400)` | | Yes | For Azure Blob Storage: the container's address, such as `https://account.blob.core.windows.net/pictures`. The server's managed identity needs the Storage Blob Data Contributor role on it. |
| `UpdatedByUserId` | `uniqueidentifier` | **FK → Users.Id** | Yes | A server admin. |
| `UpdatedAtUtc` | `datetime2(3)` | | Yes | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* `CHECK (Id = 1)` and `CHECK (Provider <> 'AzureBlob' OR BlobContainerUrl LIKE 'https://%')`.
- *API blocks:* a container address that isn't `https://` on `*.blob.core.windows.net` with exactly one container name, and a container the server can't use. Saving checks it as the server (made private if it isn't there yet), so a wrong address or a missing role is found at once.
- *For testing only:* a server started with Microsoft's storage emulator (Azurite; `docker\compose.azurite.yaml`) also takes that emulator's one account. The program signs in to it with a test token only the emulator accepts and pins its certificate, and its log says so at start-up. Real servers never set it.
- *Audit:* every change goes into `AuditLog`.

### 37. OrganizationLogos (`OrganizationLogos`)

One logo per organisation, kept apart from `Organizations` so that loading clubs never loads pictures (see **Club logos**).

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `OrganizationId` | `uniqueidentifier` | **PK**, **FK → Organizations.Id** | No | |
| `ImageBytes` | `varbinary(max)` | | Yes | The re-encoded PNG, never the uploaded file, when it is kept in the database. |
| `StorageKey` | `nvarchar(400)` | | Yes | The logo's full `https://` address in Azure Blob Storage, when it is kept there. |
| `Width` | `smallint` | | No | |
| `Height` | `smallint` | | No | |
| `Sha256` | `binary(32)` | | No | Used as the ETag. |
| `UploadedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | The club's admin, or a server admin. |
| `UploadedAtUtc` | `datetime2(3)` | | No | |

- *Database enforces:* **in one place only:** `CHECK ((ImageBytes IS NOT NULL AND StorageKey IS NULL AND DATALENGTH(ImageBytes) BETWEEN 1 AND 204800) OR (ImageBytes IS NULL AND StorageKey IS NOT NULL AND StorageKey LIKE 'https://%'))`, and `CHECK (Width BETWEEN 1 AND 512 AND Height BETWEEN 1 AND 512)`.
- *Tenancy:* the query filter shows a club only its own logo. A logo isn't personal data, so it has no row-level security rule.

### 38. ErrorLog (`ErrorLog`)

Every warning, error and crash the program logs, kept so a server admin can see what went wrong, when and where, and look up the reference a person was shown (see **Security 10**). It belongs to the server as a whole: no `OrganizationId`.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `bigint IDENTITY` | **PK** | No | |
| `OccurredAtUtc` | `datetime2(3)` | | No | Indexed. |
| `Level` | `nvarchar(12)` | | No | `Warning` / `Error` / `Critical`. |
| `Category` | `nvarchar(200)` | | No | Where in the program: the logger's category, usually the class. |
| `EventId` | `int` | | No | |
| `EventName` | `nvarchar(100)` | | Yes | |
| `Message` | `nvarchar(4000)` | | No | Email addresses are blanked out. |
| `ExceptionType` | `nvarchar(200)` | | Yes | |
| `ExceptionDetails` | `nvarchar(max)` | | Yes | The exception with its stack trace and inner exceptions, at most 32,000 characters. Email addresses are blanked out. |
| `TraceId` | `nvarchar(64)` | | Yes | The reference the error page and API errors show. Indexed. |
| `RequestMethod` | `nvarchar(10)` | | Yes | |
| `RequestPath` | `nvarchar(400)` | | Yes | The address the fault happened at, **without** its query string, which can hold one-time links. |
| `UserId` | `uniqueidentifier` | | Yes | Who was signed in, if anyone. No link: a log is never joined for integrity. |
| `AppVersion` | `nvarchar(32)` | | Yes | The PigeonRacers app's version, when the app made the request. |
| `ServerVersion` | `nvarchar(64)` | | No | |
| `Machine` | `nvarchar(64)` | | No | In Docker, the container. |

- *Never:* passwords, tokens, query strings or IP addresses.
- *Rate:* at most 100 entries a minute, with one line saying how many were left out, so a fault repeating in a loop can't fill the database. The program's own log keeps every line.
- *The database away:* entries wait in memory (up to 1,000) and are saved once it is back, so an outage's own errors are kept.
- *Rights:* the program's role adds, reads and deletes rows, and can't edit them.
- *Retention:* the daily clean-up deletes entries after 90 days (S-41). A server admin can delete entries sooner (see **The portal's Logs page**).
- *Who sees it:* server admins and support, on the portal under **Logs**, **Error log**, where each entry opens as a popup with its time in UTC and in the server's time zone (`Server:TimeZone`).

### 39. SignInLog (`SignInLog`)

Every try at signing in, to the portal and from the app, so a server admin can help someone who can't sign in and spot someone else trying. It belongs to the server as a whole.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `bigint IDENTITY` | **PK** | No | |
| `OccurredAtUtc` | `datetime2(3)` | | No | Indexed. |
| `UserId` | `uniqueidentifier` | | Yes | The account the typed address matched. **The address itself is never kept**: people sometimes type a password into that box. Indexed; no link, as a log is never joined. |
| `Result` | `nvarchar(30)` | | No | `SignedIn` / `CodeAsked` / `WrongPassword` / `WrongCode` / `LockedOut` / `EmailNotConfirmed` / `NoAccount` / `NotSetUp` / `Blocked` / `NotStaff` / `NoTwoStep`. Staff see the real reason; the person is told only what they may be (S-12). |
| `Channel` | `nvarchar(10)` | | No | `Portal` / `App`. |
| `DeviceName` | `nvarchar(100)` | | Yes | The name the app sent. |
| `AppVersion` | `nvarchar(32)` | | Yes | |
| `IpAddress` | `nvarchar(45)` | | Yes | As the server sees it; behind a reverse proxy, the client's own (only the listed proxy is believed). |

- *Rights:* the program's role adds, reads and deletes rows, and can't edit them.
- *Retention:* the daily clean-up deletes entries after 90 days (S-41). Erasing a person deletes theirs, and so does deleting an organisation's unclaimed profiles. A server admin can delete entries sooner (see **The portal's Logs page**).
- *Who sees it:* server admins and support, on the portal under **Logs**, **Sign-in log**, and a person's last five tries on their Users page.

**The portal's Logs page** (owner's design, 5 Nov 2026) has three tabs: the sign-in log, the audit log (in plain words, with an area such as Members or Security) and the error log, each with how many entries it keeps, filters with dates, and an entry's details as a popup. The **Bin** is a page of its own, just above Logs (see **The recycle bin**).
- **Export** takes the entries ticked, or every one matching the filters (up to 10,000), as CSV or JSON. It is for server admins, who read the logs, needs the form's antiforgery token, is never cached, and is written to the audit log (`Logs.Exported`). A CSV cell that starts like a formula (`=`, `+`, `-`, `@`) gets an apostrophe first, so a spreadsheet shows it instead of running it (S-68). So does a part of a value that starts so straight after a `;`, a tab, a line break or a quote, because a spreadsheet on a computer whose list separator is `;` (South Africa's) starts a new cell there. Only a negative figure such as `-26.2041` is left alone; a phone number kept as `+27115550199` gets the apostrophe. The wide (full-width) forms of the four signs, which a spreadsheet on East Asian settings reads as the signs themselves, are guarded the same way. The rule is the app's own (`ExportService.Csv`), for every CSV the portal writes.
- **Delete** (owner's request, 10 November 2026) takes the entries ticked, or every one matching the filters, out of the **sign-in log** and the **error log**, after a question. They are gone for good, not in the Bin. It is for server admins, needs the form's antiforgery token, and is written to the audit log (`Logs.Deleted`, with the log and how many). The **audit log is never deleted from**: its page has no Delete, the endpoint refuses it, and the database denies it (S-04).

### 40. AccountMoves (`AccountMoves`)

A request to move one account's records into another account (see **Moving an account**).

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `FromUserId` | `uniqueidentifier` | **FK → Users.Id** | No | The account the records leave; the person asked while signed in to it. |
| `ToUserId` | `uniqueidentifier` | **FK → Users.Id** | No | Indexed. |
| `Status` | `nvarchar(20)` | | No, default `CodeSent` | `CodeSent` (the code went to the other address) / `Waiting` (both accounts proven, for a server admin) / `Done` / `Declined` / `Cancelled`. |
| `CodeAttempts` | `int` | | No | 5 wrong codes cancel it. |
| `RequestedAtUtc` | `datetime2(3)` | | No | |
| `ConfirmedAtUtc` | `datetime2(3)` | | Yes | When the code was typed in; approval waits a day from here. |
| `DecidedAtUtc` | `datetime2(3)` | | Yes | |
| `DecidedByUserId` | `uniqueidentifier` | **FK → Users.Id** | Yes | The server admin. |
| `DeclineReason` | `nvarchar(500)` | | Yes | Sent to the person. |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* `CHECK (FromUserId <> ToUserId)`; a decided request has `DecidedAtUtc`; `Waiting` and `Done` have `ConfirmedAtUtc`; one open request (`CodeSent` or `Waiting`) per `FromUserId`.
- *Never stored:* the code. It is Identity's own email token for that one move, made when the email is sent.

### 41. TrustedDevices (`TrustedDevices`)

A computer remembered after a two-step code (see **Remembered computers** under **Sign-in, two-step verification and sessions**).

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `UserId` | `uniqueidentifier` | **FK → Users.Id** | No | |
| `KeyHash` | `binary(32)` | Unique | No | SHA-256 of the key. The key itself goes to the app once and is never stored here. |
| `DeviceName` | `nvarchar(100)` | | No | |
| `CreatedAtUtc` | `datetime2` | | No | |
| `ExpiresAtUtc` | `datetime2` | | No | 30, 60 or 90 days from the code, by the person's role then, never extended. A shorter time from a later promotion also applies. |
| `LastUsedAtUtc` | `datetime2` | | Yes | |
| `RevokedAtUtc` | `datetime2` | | Yes | |

- *Database enforces:* `CHECK (ExpiresAtUtc > CreatedAtUtc AND ExpiresAtUtc <= DATEADD(day, 90, CreatedAtUtc))`.
- *Ended by:* a new password, signing out everywhere and a two-step reset, for every computer at once. Signing out of one session keeps the computer remembered.
- *Retention:* deleted with old sessions, and with the person when they are erased or their organisation is deleted.

### 42. ClockVariations (`ClockVariations`)

A member's clock in one race, for race rules that correct for clock variation (owner's decision, 5 Nov 2026). The server doesn't know the clocks themselves (see **Members' clocks** under **Still open**), so a row belongs to the member. Optional: with no row, arrivals stand as clocked.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `RaceId` | `uniqueidentifier` | **FK → Races.Id** | No | |
| `OwnerMembershipId` | `uniqueidentifier` | **FK → Memberships.Id** | No | |
| `SetAtUtc` | `datetime2` | | No | When the clock was set, by the master clock. |
| `SetErrorSeconds` | `decimal(7,3)` | | No | Seconds ahead of the master clock when set (minus when behind). Usually 0. |
| `StruckAtUtc` | `datetime2` | | No | When it was struck after the race, by the master clock. |
| `StruckErrorSeconds` | `decimal(7,3)` | | No | Seconds ahead when struck (minus when behind). |
| `RecordedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | |
| `RecordedAtUtc` | `datetime2` | | No | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* unique `(RaceId, OwnerMembershipId)`, `CHECK (StruckAtUtc > SetAtUtc)`, and both errors within an hour either way.
- *The correction:* the error grows evenly from setting to striking, so an arrival is put back by `SetErrorSeconds + (StruckErrorSeconds − SetErrorSeconds) × (arrival − SetAtUtc) ÷ (StruckAtUtc − SetAtUtc)`, the same as the app's own table 23. `OfficialArrivalTime` stays as the clock showed it; `VelocityMpm` uses the corrected time.
- *Who:* an official of the organiser, or of the club the member entered through, until the results are final (`Race.ClockVariationChanged` in the audit log). Speeds and provisional results follow straight away, and a new implausible speed goes to review.
- *It goes with:* the club's export, deleting an organisation, and an account move (the row on the membership that stays wins).

## A club's pages

**Clubs is its own part of the portal** (owner's decision, 9 November 2026). **Clubs**, one entry in the side menu, lists every club a person may open, each with its own page: every club for a server admin, and for anyone else only their own and those under their union (owner's request, 9 November 2026). Only a server admin sees **New club**. The clubs show as **Cards**, which Clubs opens with (each club's logo or initials, kind, members, what it belongs to, and **Open**), or as a **List** in the shared folding table with the same clubs, order, filters, count and **Open**; the switch reads **List** then **Cards**, a link each, and the choice lives in the address (`?view=list`, `?view=cards`), carried by the page's filters and links. Printed, Clubs is always the list (22 Dec 2026, decided for William while he was away). A club official of two clubs sees those two. Any other club's page answers **Club not found**, so nobody learns more of what else is on the server than **Public** shows those who may read it: each active club's name, kind, country and address to join (see **Public**).

**Inside a club** (owner's sketch, 9 November 2026) the side menu shrinks to a strip of its icons, and the club's own menu comes over the rest: a back arrow to **Clubs**, the club's name (and **Read-only** for a regional union's official looking at a member club), then its pages, each saying where it stands in words. Any icon in the strip, or the back arrow, leaves the club; Bin, Logs and Settings stay at the foot. On a phone it's all in the drawer, and the bar names the club. The menu appears only for a club the person may open.

Each club's page has its logo, name and slogan at the top, and these pages in its menu:

| Page | What's on it |
|---|---|
| **Overview** | Where the club stands, and what needs doing. |
| **Races** | Races, standings and stations: everything the app offers officials, from creating a race to final results (owner's decision, 9 November 2026). Second in the menu, with Birds (owner's request, 10 November 2026). |
| **Training** | The club's training flights (training design, 15 November 2026): plan one, open booking, basket, liberate and finish, or cancel; each member's basket. After Races. Not for a regional union's officials looking at a member club. |
| **Birds** | Birds, those waiting to be verified, retired ones, lofts and picker lists. |
| **Lofts, birds and results** | Read-only, for a regional union's officials looking at a member club, in place of Races and Birds. |
| **Members** | The club's members (see **Who can do what**), at `/server/clubs/{id}/members`. |
| **About the club** | Three parts (owner's request, 10 November 2026), each saying where it stands: **Contact and hours** (contact details, its officials, opening hours and special dates), **Rules** (the club's rules, or the standard ones) and **Policy** (the membership terms and privacy policy (EULA), or the standard ones, with every version published). For those who run the club it is a tab of **Settings**, its parts sub-tabs (owner's request, 13 November 2026); a regional union's officials, who only read a member club, keep it in the club's menu. Their addresses and checks are as before. |
| **Meetings** | The calendar and the meetings. Not for a regional union's officials looking at a member club. |
| **Bulletin board** | The club's posts, and those from above it (see **The bulletin board**). |
| **Bin** | The club's own (see **The recycle bin**). |
| **Settings** | Tabs (owner's request, 13 November 2026): **The club** (name, slogan, country; only a server admin changes what kind of body it is and which body it belongs to), **General** (owner's request, 14 November 2026: the server's **Settings → General** for one club, without the Bin, which is the server's alone: how its distances, speeds and coefficients are shown, each **The server's** until it chooses its own, its currency and its time zone), **Logo**, **Board and results** (who sees its board, and its address), **About the club**, and for a server admin **Tools** (**Move to the Bin**, a sub-tab). Not for a regional union's officials looking at a member club. |

Every page saves the same way: a form or popup, a clear refusal, and then the page again from the start, so what's on the screen is what was saved.

**How the pages look** (owner's request, 10 November 2026): as the app's Money, Health and Birds pages. A page uses the whole width, with a title or tabs and the page's own button on one row; filters and **Show** sit on one row; adding or changing is a popup with two fields to a row; and every field that adds or changes something has a `?` with a short note (`FieldLabel`, the app's own component and script). The look is one set of stylesheets, the same files in the app and the server (`main`, `forms`, `parts`, `popup`, `auth`), which a test in each project compares.

**Export** (owner's request, 10 November 2026): the lists have an **Export** button, a popup offering CSV or JSON. A club's members, birds, lofts, races, stations, a race's entries and a standing; and for server admins, the clubs and the server members. Every row of the list goes, not only the page shown, up to 10,000. A list that can be longer (members, lofts, a race's entries, a standing, the clubs, the server members) is counted as its popup opens, and past 10,000 the popup says so: "This list has 12 345 rows: the file holds the first 10 000 of them" (owner's decision, 16 Nov 2026).
- It reads through the page's own check and services (`ListExports`), so it gives nobody more than the page does: a regional union's official gets a member club's list without contact details or loft positions whatever is ticked (S-74), and a club that isn't theirs isn't found.
- Email addresses, phone numbers and addresses (members), and where a loft is (lofts), go only when ticked in, and only for someone who runs the club.
- It needs the form's antiforgery token, is never cached, uses the logs' CSV (a cell, or a part of one after a `;`, that starts like a formula gets an apostrophe), and is written to the audit log (`Organization.ListExported` or `Server.ListExported`, with the list, the format, how many rows and whether personal details went) (S-68).

### Policy and rules

Each club can write its own, or use the server's standard, and something is always there to read:

1. **The club's own words,** if it wrote any.
2. **The server's standard,** which a server admin sets under **Settings → Default club settings** (Policy, Rules).
3. **A basic text built into the program,** when both are empty. It is a starting point, not legal advice, and the pages say so.

- **New members read both and agree before asking to join,** in the app. Members can read them again at any time under **About the club**.
- **A policy change asks members to agree again.** Each change that alters the words publishes a new `ConsentVersions` row holding the words as they were then, so an older version can still be read and it stays clear what someone agreed to. Saving the same words changes nothing. Changing the standard policy publishes a new version in every club using it, and asks all their members.
- **A rules change applies at once,** and nobody is asked again.
- **Written in the bulletin's editor** (owner's request, 13 November 2026): headings, lists, bold and the rest of its formatting, cleaned to `RichText`'s allow-list when saved and shown element by element, never as markup (S-76, L-17). The plain words are kept beside the formatting (`…Text` and `…Html`), so older apps, exports and the version rules read the words; without the editor's script the box takes plain words, up to 50,000 characters, as before.
- **The words decide a version,** however they are spaced or broken into lines: new formatting alone, or saving from the editor without a change, updates the current version's formatting and asks nobody to agree again.
- **View** (owner's request, 14 November 2026), beside each editor's Save (a club's and the standard ones): a popup of what members will read, as the app shows it, made from what is in the editor then. The server cleans and draws it exactly as saving would (`POST /server/documents/preview`, signed in to the portal, with the form's antiforgery token) and keeps nothing; a policy shows its summary first, and the standard or basic words show when those are chosen or the box is empty. The app shows the formatting too, wherever members read the policy or rules.

### Contact and hours

So a member can reach the club, the app's **About the club** shows the club's email, phone, website and where it meets, its officials, its hours and its special dates.

- **Officials' details:** each official can have a title, such as Secretary. Members see their name and title, and their email and phone unless `HideContact` is set. That choice is the official's own or a server admin's, not another official's. The app reads them through `GET /api/v1/clubs/{id}/about`, for active members only.
- **Hours** are in the club's own time zone: a time for each open day, an optional note, and optional dates for a club that only runs part of the year, such as a racing season. On the portal each day has a **Closed** button (owner's request, 14 November 2026): pressed, the day's times are cleared and greyed and it says Closed; **Open this day** gives them back to fill in. The same for the hours new clubs start with.
- **A new club starts with the server's defaults** (owner's request, 13 November 2026): the hours and the special dates still to come under **Settings → Default club settings → Hours and dates** (tables 48 and 55). They are the club's own from then on. Hours alone don't count as contact details, so a new club's **Contact and hours** still says **Not set** until its email, phone or address is given.
- **Special dates** are a holiday, a closure, other hours or a club event, across one or more days. On the portal each has a tick, **Edit** and the bin, and the ticked ones go together (owner's request, 14 November 2026): a club's to the recycle bin, the server's defaults deleted for good (clubs keep the copies they have). Each is confirmed first.
- **Under Public** (owner's request, 20 December 2026): under the contact fields on the portal is a tick, **Show the email, phone and website under Public**, off until an official ticks it.
  - Above it, **List this club under Find a club**, ticked until an official unticks it (see **Public: Find a club**); a save that leaves the tick out keeps the club's choice; while it is unticked, the contact tick says "Not shown while the club is not listed under Find a club."
  - Its `?`: "The members of every club on this server can then see them when they look for a club: not the web, and not linked servers. The address and hours stay for your members." The hint under it: "If the email or phone is an official's own, ask them first."
  - **While it is ticked,** **Find a club** under **Public** shows the club's email, phone and website, and only those: never where it meets, its hours, rules, policy, member counts, logo or any official's own details. Unticked, they are gone on the very next request.
  - **Kept** in the club's `SettingsJson` as `publicContact`, saved with the contact details and written to the audit log with them (`Organization.ContactChanged`). It is set on the portal only; the app doesn't change it.

### Meetings

Officials book meetings on a calendar on the portal. Members see the ones they're invited to in the app, read-only.

- **What a meeting holds:** kind (general, committee, annual general, marking or basketing, social, other), title, subtitle, date, start and end times in the club's time zone, location, online link and notes. Only the kind, title, date and start time are needed. A time that has passed, or an end before the start, is refused.
- **Who's invited:** **All**, **Officials only** or **Members only**, then everyone it covers is ticked and any of them can be unticked. Only those left out are stored, so someone who joins later sees what's coming up in the app, without an email.
- **Who's told:** everyone invited and active is emailed (`club.meeting`), with the time written in the club's own time zone. A change to its time, place, link or title emails them again; a change to only its notes doesn't. Cancelling emails them too, and the meeting stays on the calendar marked **Cancelled**. Each email is sent once (`DedupKey`), and the address is read at send time.
- **Training flights in the app:** `GET /api/v1/clubs/{id}/training`, `PUT` and `DELETE …/training/{flightId}/basket` for a member's own booking, and for officials `POST` and `PUT …/training`, `PUT …/training/{flightId}/status` and `PUT …/training/{flightId}/baskets/{membershipId}` (training design, **The API**). A server before 1.0.2 answers 404, which the app reads as "not on this server yet".
- **In the app:** `GET /api/v1/clubs/{id}/meetings` answers an active member, official or not, with the meetings they're invited to, and their own answer. Officials see all of them on the portal. The app turns those coming up into reminders (see the club design, **Meetings in the app**).

### The bulletin board

A club's news for its members (owner's request, 9 November 2026). Not to be confused with the club's **board** of races and results, which linked servers read (see **Who sees a club's board**).

- **Who posts:** the club's officials, and server admins, on the club's **Bulletin board** page. A **regional union** or a **national body** posts the same way, and can send a post to every club and body under it, as far down as it goes, as well as its own members. Who it reached is fixed when it goes up, so a club that joins later doesn't get old posts.
- **Who reads:** only active members of a club it reached, in the app (`GET /api/v1/me/bulletin`). Someone in several clubs reads them all in one list, newest first, each post once, with the clubs it came through. Row-level security holds each club to what reached it (`dbo.BulletinPredicate`), checked one club at a time. A post ticked **Also show under Public** is read more widely: see the next point.
- **Also show under Public** (owner's request, 20 December 2026): a tick on the post's form, beside the other two, off until ticked: no post shows under Public but by its own tick.
  - **Who ticks it:** whoever may write the post, for any kind of organisation, whether or not the post is sent to all clubs under it. It can be ticked or unticked on any later change.
  - **Its `?`:** "Tick to share this post with every club on this server. It shows under Public."
  - **The hint under it:** "Everyone signed in to this server can read its words and links, not only those it is sent to: not the web, and not linked servers. Its pictures stay with those it is sent to, and nobody extra is emailed."
  - **What it does:** once the post is up, everyone who may read **Public** reads it on Public's **Bulletin board**: its title, subtitle, club, date, formatted words and links. Never its pictures, who posted it, or which clubs it reached (see **Public**). Unticking it, or moving the post to the Bin, takes it off Public at once.
  - **Nobody extra is emailed or told.**
  - **Kept** as `BulletinPosts.ToWholeServer`, written to the audit log with the post (`BulletinPost.Written`, `BulletinPost.Changed`), and carried in a post's reply as `toWholeServer`. It is set on the portal only; a change that arrives without it leaves the stored tick as it is, never clears it.
- **A post:** a title, an optional subtitle, the words (up to 10,000 characters) and up to 6 pictures.
- **Formatting** (owner's requests, 12 November 2026: basic HTML and CSS only; no links, meta tags or scripts): **What it says** is an editor with its tools (bold, italic, underline, struck through, a heading, a smaller heading, ordinary text, a quote, bulleted and numbered lists, a line, text colour, highlight, align left, centre and right, clearing, undo and redo) and an **HTML** view. Only `RichText`'s allow-list is kept:
  - **Elements:** paragraphs and line breaks, bold, italic, underline, struck-through, two sizes of heading, bulleted and numbered lists, quotes, lines across, and spans. A link keeps its words only (a post's links are its **Links**). Scripts, style sheets, frames, forms, pictures and the like go with what is in them; any other tag is left out and its words kept.
  - **CSS:** the one attribute kept is `style` (and the older `align`, and a `font`'s colour, read as CSS), cleaned to properties that change only how words look: `color` and `background-color`; `font-weight`, `font-style` and `font-size` (8 to 48 pixels, 0.5 to 3 rem, or a size by name; never em, % or larger, which would multiply through words inside each other); `text-align`, `text-decoration`, `text-transform`, `line-height`, `letter-spacing` and `vertical-align` (baseline, sub, super); `list-style-type`; `margin` and `padding` (0 to 64 pixels); `border`, its sides, colour, style and width (up to 8 pixels) and `border-radius`. A value is written only with letters, digits, spaces and `# . , % ( ) -`, so nothing can load (`url(`), import, escape, comment or say `!important`; nothing places, sizes, hides or covers a box. At most twelve declarations an element; the last of a property counts.
  - Anything else, pasted or typed in the HTML view, is left out when it is saved (the editor leaves it out on paste too), and the markup is at most 20,000 characters. Without the portal's script the box takes plain words as before (`BodyFormat` says which came). The same `RichText.cs` cleans it in the app, which shows it element by element (S-79, server rule 6).
  - **The portal's header** (`style-src 'self'`) stays as it is: it refuses style attributes, so the editor sets each cleaned style through the page's style objects, which it allows, and keeps a copy in `data-style` (Chrome's list and alignment commands, and Redo after them, rebuild the words and drop the refused attributes; a style the browser takes off an element already there, as Undo does, stays off). The read view sends `data-style`, and the portal's script sets it the same way.
  - **Colours** are the brand's own: text in the colour tokens (Automatic, Blue, Slate, Green, Brown, Orange, Red, Grey), highlights in light tints of them; each is named, never shown by colour alone.
- **Links** (owner's request, 12 November 2026): up to 5 under a post, each the words to show (plain text, up to 100 characters, or none, which shows the site) and an absolute `http` or `https` address with a host and no name or password in it, of up to 2,000 characters as written out, where a letter such as ë counts as `%C3%AB` (`RichText.WebAddress`, which gives the same answer asked again); one typed without `https://` gets it. Kept in `LinksJson` and checked again whenever read. Readers see the words and the site's name as the address has it (an international name as `xn--…`, so a look-alike can't hide), and open it in a new tab (`noopener`, `noreferrer`, no referrer) or, in the app, their web browser.
- **What other readers get:** plain words: the API's `Body` (apps from before formatting show it as it comes), the board's cards and the emails. `BodyHtml` carries the formatting; a plain post's is its paragraphs and lines. `Links` carries its links. Each post's words and links keep to 30 KB of a reply, so a page of the feed (30 posts) fits the 1 MB the app takes.
- **Downloading pictures** (owner's request, 12 November 2026): **Members can download the pictures** on a post shows a download button on each picture, and in its lightbox, in the app (`PicturesDownloadable`). The pictures are on members' screens anyway: the tick only makes saving them easy.
- **On the page** (owner's request, 10 November 2026): posts are notes on a board, as many across as fit, each with who posted it and when, its first picture and its first lines. **Read it** opens the whole post in a popup: the subtitle as a lead, the formatted words, and its pictures in a grid (one whole, two side by side, more in rows of three), each opening full size; the club's own posts also have Change and Move to Bin, and one set for later has **Post it now**.
- **Pictures** are made the way a profile picture is (see **Profile pictures**): JPEG or PNG by their first bytes, 5 MB each, the header's size checked before decoding, the whole picture decoded, then a new JPEG of at most 1,600 pixels on a side and 1 MB, with nothing kept from the file, so no camera position survives. 30 an hour per person. Kept where the server keeps pictures, and served only to someone the post reached, or to the club's page on the portal. Never under **Public**, which has no address for a picture, on the portal or in the API.
- **When:** now, or at a date and time in the club's own time zone, within a year. A post set for later can be changed, or put up at once. Every minute the server puts up what has come due; it waits while the server is read-only.
- **Telling people:** once a post is up, everyone it reached is emailed once (`club.bulletin`), with its title and the start of its words, unless they've turned it off; the app adds it under the bell. Changing a post afterwards tells nobody again.
- **Each person's choice:** `Users.MuteBulletin`, set in the app's **Settings → General** or on the portal's **Your account**. It follows them to any computer, because the server keeps it.
- **Removing a post** sends it to the recycle bin, and off the board, and off **Public**, at once.

### Saying whether you're going, and reminders

- **Yes or no:** a member says whether they're going, in the app (a popup asks about each meeting coming up that they haven't answered, and the Meetings page has the same buttons) or on the portal. They can change their mind until it has passed. A new time asks everyone again, because an answer was about the old one. Officials see who's going, who can't make it and who hasn't said.
- **Emails, chosen per meeting:** whether to email those invited when it's booked or changed (`ClubMeetings.NoInviteEmail`), and reminders 1 week, 3 days, 1 day, 12 hours, 3 hours or 1 hour before (`RemindBefore`; 1 day and 1 hour unless changed). A reminder isn't sent to anyone who said they can't make it, or who has turned meeting emails off (`Users.MuteMeetingEmails`). A reminder more than half an hour late, or one already past when the meeting was booked, isn't sent. Each goes once.
- **In the app:** someone who said no isn't reminded on the computer either.

### 44. ClubInformation (`ClubInformation`)

What a club says about itself. One row per organisation, made when first saved.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `OrganizationId` | `uniqueidentifier` | **PK**, **FK → Organizations.Id** | No | |
| `Slogan` | `nvarchar(150)` | | Yes | |
| `Website` | `nvarchar(256)` | | Yes | `http` or `https` only. |
| `Address` | `nvarchar(300)` | | Yes | Where the club meets. |
| `HoursJson` | `nvarchar(max)` | | Yes | A list of a day, opening time and closing time. A day that isn't listed is closed. |
| `HoursNote` | `nvarchar(300)` | | Yes | |
| `OpenFrom`, `OpenTo` | `date` | | Yes | For a club that doesn't run all year. |
| `RulesText` | `nvarchar(max)` | | Yes | Empty: the standard rules. Always the plain words. |
| `RulesHtml` | `nvarchar(max)` | | Yes | Their formatting, cleaned; empty when plain. |
| `RulesUpdatedAtUtc` | `datetime2(3)` | | Yes | |
| `PolicyText` | `nvarchar(max)` | | Yes | Empty: the standard policy. Always the plain words. |
| `PolicyHtml` | `nvarchar(max)` | | Yes | Their formatting, cleaned; empty when plain. |
| `UpdatedAtUtc` | `datetime2(3)` | | No | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* `CHECK (HoursJson IS NULL OR ISJSON(HoursJson) = 1)`.

### 45. ClubSpecialDates (`ClubSpecialDates`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | |
| `Title` | `nvarchar(150)` | | No | |
| `Kind` | `nvarchar(30)` | | No | `Holiday` / `Closed` / `SpecialHours` / `Event`. |
| `FromDate`, `ToDate` | `date` | | No | |
| `Opens`, `Closes` | `time` | | Yes | Only for `SpecialHours`. |
| `Notes` | `nvarchar(300)` | | Yes | |
| `DeletedAtUtc` | `datetime2(3)` | | Yes | In the recycle bin since then; gone for good the Bin's days on (table 57). |

- *Database enforces:* `CHECK (ToDate >= FromDate)`, and both times or neither, with `Closes` after `Opens`.
- *Index:* `(OrganizationId, FromDate)`.

### 46. ClubMeetings (`ClubMeetings`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | Row-level security filters on it (`dbo.OrgPredicate`). |
| `Kind` | `nvarchar(30)` | | No | `General` / `Committee` / `AnnualGeneral` / `Marking` / `Social` / `Other`. |
| `Title` | `nvarchar(150)` | | No | |
| `Subtitle` | `nvarchar(150)` | | Yes | |
| `Notes` | `nvarchar(4000)` | | Yes | |
| `Location` | `nvarchar(300)` | | Yes | |
| `OnlineLink` | `nvarchar(256)` | | Yes | `http` or `https` only. |
| `StartsAtUtc` | `datetime2(3)` | | No | |
| `EndsAtUtc` | `datetime2(3)` | | Yes | |
| `Audience` | `nvarchar(30)` | | No, default `Everyone` | `Everyone` / `Officials` / `Members`. |
| `Status` | `nvarchar(30)` | | No, default `Scheduled` | `Scheduled` / `Cancelled`. |
| `CreatedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | |
| `CreatedAtUtc`, `UpdatedAtUtc` | `datetime2(3)` | | No | |
| `CancelledAtUtc` | `datetime2(3)` | | Yes | In the recycle bin since then; gone for good the Bin's days on (table 57), with its answers. |
| `NoInviteEmail` | `bit` | | No, default `0` | Those invited aren't emailed when it's booked or changed. |
| `RemindBefore` | `nvarchar(60)` | | Yes | Reminders by email, in minutes before it starts: some of 10080, 4320, 1440, 720, 180 and 60. |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* `CHECK (EndsAtUtc IS NULL OR EndsAtUtc > StartsAtUtc)`, and `CancelledAtUtc` is set exactly when `Status = 'Cancelled'`.
- *Index:* `(OrganizationId, StartsAtUtc)`.
- *Retention:* with the club's records. In the club's export, and removed when the organisation is deleted.

### 47. ClubMeetingExclusions (`ClubMeetingExclusions`)

Someone left out of a meeting they would otherwise be invited to.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `MeetingId` | `uniqueidentifier` | **PK**, **FK → ClubMeetings.Id** | No | |
| `MembershipId` | `uniqueidentifier` | **PK**, **FK → Memberships.Id** | No | |

### 48. StandardDocuments (`StandardDocuments`)

This server's standard policy and rules, and what a new club starts with (**Settings → Default club settings**). One row, once saved.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `int` | **PK** | No | Always 1, by a `CHECK`. |
| `PolicyText`, `RulesText` | `nvarchar(max)` | | Yes | Empty: the basic text built into the program. Always the plain words. |
| `PolicyHtml`, `RulesHtml` | `nvarchar(max)` | | Yes | Their formatting, cleaned; empty when plain. |
| `HoursJson` | `nvarchar(max)` | | Yes | The opening hours a new club starts with, as `ClubInformation.HoursJson`. |
| `HoursNote` | `nvarchar(300)` | | Yes | |
| `HoursSavedAtUtc` | `datetime2(3)` | | Yes | Empty: the built-in hours (Monday to Friday 08:00 to 17:00, Saturday 08:00 to 12:00). |
| `DatesSavedAtUtc` | `datetime2(3)` | | Yes | Empty: the built-in special dates (table 55). |
| `UpdatedAtUtc` | `datetime2(3)` | | No | |
| `UpdatedByUserId` | `uniqueidentifier` | | No | |

- *Database enforces:* `CHECK (HoursJson IS NULL OR ISJSON(HoursJson) = 1)`.

### 49. PersonRequests (`PersonRequests`)

An official asking a server admin to erase someone or to help move their records. Only a server admin can do either, because an account can be in several clubs.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `UserId` | `uniqueidentifier` | **FK → Users.Id** | No | Who it is about. |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | The club that asked. Row-level security filters on it. |
| `Kind` | `nvarchar(30)` | | No | `Erase` / `Move`. |
| `RequestedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | |
| `RequestedAtUtc` | `datetime2(3)` | | No | |
| `HandledAtUtc`, `HandledByUserId` | | | Yes | Set when a server admin dealt with it, or when the person was erased. |

- Asking again while one waits changes nothing. The server admins are emailed with only the club's name and a link, and see it under the bell and on the person's page.

### 50. NotificationDismissals (`NotificationDismissals`)

A line someone cleared from their own bell on the portal.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `UserId` | `uniqueidentifier` | **PK**, **FK → Users.Id** | No | Row-level security filters to the person. |
| `Key` | `nvarchar(200)` | **PK** | No | The line's key. It changes when there is something new to say (another failed email, a newer version), so a cleared line comes back only then. |
| `DismissedAtUtc` | `datetime2(3)` | | No | Removed by the daily clean-up after 90 days. |

### 51. ClubMeetingAnswers (`ClubMeetingAnswers`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `MeetingId` | `uniqueidentifier` | **PK**, **FK → ClubMeetings.Id** | No | |
| `MembershipId` | `uniqueidentifier` | **PK**, **FK → Memberships.Id** | No | |
| `Answer` | `nvarchar(30)` | | No | `Going` / `NotGoing`. |
| `AnsweredAtUtc` | `datetime2(3)` | | No | |

### 52. BulletinPosts (`BulletinPosts`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | Who it's from: a club, a regional union or a national body. |
| `Title` | `nvarchar(150)` | | No | |
| `Subtitle` | `nvarchar(150)` | | Yes | |
| `Body` | `nvarchar(max)` | | No | Plain words, or formatting cleaned to `RichText`'s allow-list (at most 20,000 characters, of up to 10,000 characters of words). |
| `BodyIsHtml` | `bit` | | No | Whether `Body` is formatting. Default 0: posts from before formatting are plain. |
| `PicturesDownloadable` | `bit` | | No | Members may save its pictures from the app. Default 0. |
| `LinksJson` | `nvarchar(max)` | | Yes | Its **Links**: up to 5 `{ "title", "url" }`, at most 12,000 characters; null when none. Check: `ISJSON`. |
| `ToClubsUnder` | `bit` | | No | A union's or national body's post to everything under it. |
| `ToWholeServer` | `bit` | | No | **Also show under Public**: everyone who may read Public reads its words and links (see **Public**). Default 0, so a post from before the column isn't shown. Migration `BulletinPostsToWholeServer`, expand only. |
| `PublishAtUtc` | `datetime2(3)` | | No | When it is to go up. |
| `PublishedAtUtc` | `datetime2(3)` | | Yes | When it went up. |
| `NotifiedAtUtc` | `datetime2(3)` | | Yes | When its emails were queued, so that happens once. |
| `EditedAtUtc`, `DeletedAtUtc` | `datetime2(3)` | | Yes | In the recycle bin since `DeletedAtUtc`; gone for good the Bin's days on (table 57). |
| `CreatedByUserId`, `CreatedAtUtc` | | | No | |
| `RowVersion` | `rowversion` | | No | |

- *Row-level security:* `dbo.BulletinPredicate(Id, OrganizationId)`: the whole server's work, the post's own organisation, or a club it reached. Public's posts are read as the whole server's work, held to the ticked, published, unbinned posts of active clubs by one rule in code, `BulletinService.OnPublic` (see **Public**).

### 53. BulletinPostClubs (`BulletinPostClubs`)

Which organisations a post reached, fixed when it went up. `(PostId, OrganizationId)` is the key; row-level security filters on `OrganizationId`.

### 54. BulletinImages (`BulletinImages`)

A post's pictures, kept apart from posts so that loading posts never loads pictures. The same columns as `ProfilePhotos` (`ImageBytes` or `StorageKey`, `Width`, `Height`, `Sha256`, `UploadedByUserId`, `UploadedAtUtc`), with `Id`, `PostId` and `Position`.

- *Database enforces:* in one place only, at most 1 MB in the database, and `CHECK (Width BETWEEN 1 AND 1600 AND Height BETWEEN 1 AND 1600)`.
- *Caching* (22 Dec 2026, batch S10): an image's `Id` is made new for each picture uploaded and its picture is never changed (an edit removes pictures and adds new ones), so a picture by its id is answered `private, max-age=31536000, immutable`, with its ETag and 304 as before. Every request that reaches the server is checked as before: a picture whose post is deleted or whose club is closed stops being served by the server at once, and the copy kept is only in the person's own browser (`private`), never in a shared cache.

---


### 55. StandardSpecialDates (`StandardSpecialDates`)

The special dates a new club starts with (owner's request, 13 November 2026), as `ClubSpecialDates` without a club: every club can read them, as `StandardDocuments`. Until a server admin first changes one, the program works out the built-in list each day instead: the public holidays kept in most countries (New Year's Day, Good Friday, Easter Monday, Workers' Day, Christmas Day, Boxing Day) from today to the end of next year, so it never goes stale. The first change stores that list as it was shown, then changes it.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | A built-in date's id comes from its day and name, so it is the same from day to day. |
| `Title` | `nvarchar(150)` | | No | |
| `Kind` | `nvarchar(30)` | | No | As `ClubSpecialDates.Kind`. |
| `FromDate`, `ToDate` | `date` | | No | |
| `Opens`, `Closes` | `time` | | Yes | Only for `SpecialHours`. |
| `Notes` | `nvarchar(300)` | | Yes | |

- *Database enforces:* the same `CHECK`s as `ClubSpecialDates`.
- *Index:* `FromDate`.
- **A new club gets a copy** of the hours and of the dates still to come, made with the club. The copy is the club's own: changing the defaults never changes a club already there.


### 56. ServerAttributeOptions (`ServerAttributeOptions`)

The colours, strains and eye colours the whole server offers (owner's request and answer, 14 November 2026: **Settings → Variables**, a sub-tab each, starting empty), on top of each club's own (table 7). Belongs to no club, so every member reads it.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `AttributeType` | `nvarchar(30)` | | No | `Color` / `Strain` / `EyeColor`. |
| `Value` | `nvarchar(50)` | | No | Plain text, 1 to 50 characters, as table 7. |
| `AddedAtUtc` | `datetime2(3)` | | No | |

- *Database enforces:* unique `(AttributeType, Value)`; the page refuses the same value in other capitals too. At most 500 a type.
- **Removing one** deletes the row (audited): apps stop getting it, an app that has it already keeps it (club design table 2), and birds that have the value keep it.

### 57. ServerSettings (`ServerSettings`)

**Settings → General** (owner's request, 14 November 2026), as the app's own Settings, General: the units and money, the time zone and the Bin for the whole server. One row, once saved; until then the app's defaults (kilometres, metres per minute, per 100, GBP, 60 days) and the time zone the server was installed with (`Server:TimeZone`, else UTC). Belongs to no club, so every page reads it; the program holds it for 30 seconds and forgets it as soon as it is saved.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `int` | **PK** | No | Always 1, by a `CHECK`. |
| `DistanceUnit` | `nvarchar(30)` | | No | `Kilometers` / `Miles`: how distances are shown. Every club follows it until it chooses its own (`Organizations.SettingsJson`). |
| `VelocityUnit` | `nvarchar(30)` | | No | `MetersPerMinute` / `YardsPerMinute`, likewise. Races are kept in metric, so either can change at any time. |
| `CoefficientPer` | `int` | | No | 100 or 1,000, likewise; the app shows a club's pages the way the club's, or else the server's, says. |
| `CurrencyCode` | `nvarchar(3)` | | No | ISO 4217: what a new club starts with. |
| `TimeZoneId` | `nvarchar(64)` | | No | IANA: the server's own, for its emails' sending hour and the logs' second time, and what a new club starts with. |
| `BinDays` | `int` | | No | How long a club's cancelled meetings, removed special dates and bulletin posts wait in the recycle bin before the daily clean-up removes them. |
| `UpdatedAtUtc` | `datetime2(3)` | | No | |
| `UpdatedByUserId` | `uniqueidentifier` | | No | |

- *Database enforces:* `CHECK (Id = 1)`, `CHECK (BinDays BETWEEN 7 AND 3650)`. The page refuses any unit, currency or zone not in the lists.
- **A club's General tab** keeps a club's own units in its `SettingsJson` (empty: the server's) and its currency and time zone in `Organizations`; the Bin stays the server's. The club's pages, its races and records, and its public board show its units; exports stay metric.
- **Saving** is a server admin's, audited (`Server.GeneralChanged`, with the Bin's days before and after), as is a club's (`Organization.GeneralChanged`).

### 58. MapsSettings (`MapsSettings`)

**Settings → Connections → Google Maps** (owner's request and answers, 14 November 2026): the Google Maps Platform browser key that puts a map on a station's form. One row, once saved.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `int` | **PK** | No | Always 1, by a `CHECK`. |
| `ApiKey` | `nvarchar(100)` | | No | A browser key: every browser that draws the map sees it, so its protection is Google's own restrictions (this server's address; Maps JavaScript API and Places API (New)). Letters, digits, `-` and `_` only. Shown masked once saved; never in the audit or logs. |
| `SavedAtUtc` | `datetime2(3)` | | No | |
| `SavedByUserId` | `uniqueidentifier` | | No | |

- **Locked once saved:** Settings shows the first and last four characters, with **Edit** and **Remove**, each asking first, and a live preview (whether Google takes the key can only be seen in a browser on this server's address).
- **How to make the key** (owner's request, 17 November 2026): each step links to Google's own page for it, in a new tab (`noopener noreferrer`): Google Maps Platform, billing, the Maps JavaScript API and Places API (New) in the API library, Keys and credentials, Google's API security best practices and its whole guide; the key box's hint links to Keys and credentials too.
- **Where the map is:** a station's form only (owner's answer: never a member's loft, whose address would go to Google). Google's script is an approved exception on those pages alone, with Google's nonce-based header there and nowhere else (checklist S-84). The pin is the page's own, at the map's centre; what is saved is where the official puts it, because Google lets a search result's coordinates be kept only 30 days. Without a key, without the script, or with a key Google refuses, the map stays hidden and the latitude and longitude are typed.

### 59. ClubInvitations (`ClubInvitations`)

**Invite members** (owner's request, 14 November 2026): what is kept of an invitation a club emailed. The email goes at once with the club's own address (the invitation is the club's address, as **Joining with the club's address** says); the address itself is never kept.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `bigint IDENTITY` | **PK** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | Row-level security, as every club table. |
| `AddressHash` | `binary(32)` | | No | SHA-256 of the club and the address in capitals: the same address is refused again within 7 days. |
| `SentByUserId` | `uniqueidentifier` | | No | |
| `SentAtUtc` | `datetime2(3)` | | No | At most 20 a day for a club. Removed by the daily clean-up 8 days on. |

### 60. TrainingFlights (`TrainingFlights`) and 61. TrainingBaskets (`TrainingBaskets`)

A club's organised training flights, and how many birds each member is sending (training design, 15 November 2026). Their columns, rules and API are in `PigeonRacers_Training_Design.md` (**Club training flights**), which decides them.

- Both carry `OrganizationId`: the query filters and row-level security (`OrgIsolation`) hold them to their club. Neither is temporal, and neither holds personal data (only Ids).
- *Database enforces:* `CHECK (Status NOT IN ('Liberated', 'Finished') OR LiberationAtUtc IS NOT NULL)`, unique `(TrainingFlightId, MembershipId)`, `CHECK (BirdCount BETWEEN 1 AND 1000)`.
- **Never a race:** its own tables, so a training flight never reaches a result sheet, a standing, a board or a linked server (S-91).
- **Kept:** the club's export holds its flights with each one's total; **Download my data** a member's own bookings; a club deleted at its request takes them; a cancelled flight waits in the recycle bin and goes with the Bin's days.

## The recycle bin

**What has been removed, retired or cancelled, and a way to bring it back** (owner's decision, 9 November 2026). Official records are still never deleted, because results depend on them: the bin shows them by what ended them (`LeftDate`, `RetiredAtUtc`, `Status = Cancelled`, a blocked account), and **Restore** undoes it under the same rules as everywhere else.

| Tab | What's in it | Restore |
|---|---|---|
| **Members** | Memberships that ended: removed, or their suspension ran out. | Back as a plain member, with their birds retired as owner left. Not someone erased, blocked, or who has joined again since. Only a server admin brings back an official (as a member: only a server admin makes officials) or undoes what a server admin decided. |
| **Accounts** | Accounts blocked from signing in. Server admins only. | Allows sign-in again. |
| **Clubs** | Clubs a server admin moved to the bin. Server admins only. | The club as it was. |
| **Races** | Cancelled races. | Back to where it stood, unless one of its birds has since been entered in another race that day. |
| **Birds** | Retired birds. | Verified again, unless another bird has the ring number now. |
| **Lofts** | Retired lofts. | While the owner is still a member. |
| **Stations and lists** | Retired stations and picker values. | Unless the club has added the same value since. |
| **Meetings, dates and training** | Cancelled meetings, removed special dates, and cancelled training flights. | A meeting that hasn't passed, telling those invited; a training flight as it was, while its day hasn't passed. Gone for good the Bin's days on. |
| **Bulletin posts** | Removed posts. | Back on the board, telling nobody again. Gone for good the Bin's days on. |

- **Who sees it:** server admins, for the whole server, on the **Bin** page, at the foot of the side menu above Logs (owner's request, 9 November 2026); a club's officials, and server admins, on the club's **Bin** page, for that club only, held to it by the query filters and row-level security. Each row says when and who, from the audit log.
- **Never in it:** someone whose data was erased. The law requires it to be gone, so they show, but can't come back.
- **A club in the bin** (`Organizations.Status = Archived`): only a server admin, on its Settings, confirmed in a dialog, and refused while clubs still belong to it or one of its races is under way. Its pages, joining at its address and its members' access stop; nothing is deleted.
- **Only meetings, special dates, training flights and bulletin posts** really go, with the daily clean-up, once they have been in the Bin the days set under **Settings → General** (60 until changed; 7 to 3,650, owner's request, 14 November 2026). Everything else stays, as before.

---

## A member's own pages on the portal

**Members sign in to the portal too** (owner's decisions, 19 November 2026). Until then the portal was for server admins and club officials only, and members used the app alone.

- **Who:** anyone with an active membership of an active club, beside the server admins and club officials. A pending, invited, suspended, lapsed or declined membership, a club in the recycle bin, or no club at all gets the same answer as a wrong password.
- **Two-step verification is required** on the portal for members as for officials (S-10): after the right password, someone without it is taken to set it up, then signs in again. In the app it stays a member's choice, but it belongs to the account, so once it is on the app asks for the code too (the setup page says so). A lost phone is reset by a server admin, as for anyone (S-47).
- **A remembered browser** lasts 30 days on the portal, whoever it is (table 41); the app's 90 days for members are unchanged.
- **The forgotten-password link** of the portal's sign-in page reaches members too.
- **What a member sees:** their clubs as the app shows them, never more. The side menu has the Overview, which lists their clubs, and **Public** (see **Public**); inside a club, its own menu comes over the strip of icons as for an official, in the app's members' order: Overview, Lofts and birds, Races, Training, Past results, Bulletin board, Meetings, About the club, Your account. The person's menu has Your account (Details, What you're told about), Signed-in devices, Help and Sign out. No search, no Clubs, Members, Race days, Bin, Logs or Settings, and no exports but a result's under Public.
- **What a member does there:** reads every page, and the small answers: going to a meeting or not, booking how many birds go on a training flight, and what they're told about. Entering races, paying and proof of payment, registering birds, joining a club and agreeing to new terms stay in the app (`PigeonRacers_Server_Racing_System.md`, 21.7).
- **An official or admin who is a plain member of another club** sees that club the same way, under **Clubs you're a member of** on their Overview, beside the clubs they run.
- **How it is held to their own clubs (S-93):** the sign-in carries the role `Member`, which no officials' or admins' page accepts (`AccountsSetup.SignedInPolicy` admits it only to the Overview, Your account, Signed-in devices, the bell, a member's own club pages and the Public pages, listed in one test). A member's club page runs the same membership check as the app's API before it sets the club for the query filters and row-level security, never does whole-server work itself, and reads through the same services as the app with the officials' parts off; those services keep their own narrow reads beyond the club, as for the app (published results across the server, racing design 13; the officials' names on About the club). The Public pages check `PublicService.MayReadAsync` instead of one club's membership, and are the one place a member's page reads beyond their own clubs, only through `PublicService` (S-94). Someone made an official sees the officials' pages from their next sign-in.

## Who can do what

**Two kinds of people run things** (owner's decision, 9 November 2026):
- **A server admin** (`PlatformRole = ServerAdmin`, shown as **Admin**) sees everything on the server and can do anything in any club on the portal, races and birds included (owner's decision, 9 November 2026), through the same services and rules as the club's officials. The database bypass for whole-server work is used only by background jobs, the audited pages of the portal that only server admins can open, and, to read only, the Public pages through `PublicService` (see **Public**). Inside a club's own pages in the app, a server admin needs a membership like anyone else.
- **A club official** (`Memberships.Role = ClubOfficial`) has all the tools of the clubs they are listed at, and nothing else. One person can be an official of several clubs, and a club can have several officials. Only a server admin makes someone an official or takes it away.

**A regional union or federation's officials** are club officials of that union (`OrgType = Federation`, owner's decision, 9 November 2026), so they run its own races, verify lofts and manage its own page like any club. Over its member clubs (`ParentOrganizationId`) they can only read: display names, membership numbers, lofts, birds and results. They never see contact details, because `Users` stays hidden by row-level security and names come only through `dbo.GetDisplayNames`. They can't change a member's details or suspend anyone, and a member club's settings and meetings aren't theirs. A club's own officials still run the club.

**A national body's officials** (owner's decision, 9 November 2026, when the bulletin board was asked for) run its own page and post to every union and club under it. They don't read its member bodies' records.

**The portal has two lists.** **Server members** lists the admins and club officials, and only server admins can open it. **Club members** lists members: every club's for a server admin, and for a club official only the clubs they're an official of, one club at a time. Officials can sign in to the portal, with two-step verification; so can plain members (owner's decision, 19 November 2026), who see only their own clubs' members' pages and **Public**, and never these lists (**A member's own pages on the portal**, S-93). An official's page checks that they are an official of the club before it says which club it is acting in, and row-level security then shows that club's people and no one else's (S-15, S-70).

**Club roles act only inside their own club.** Every request is checked against the caller's membership in that club, and row-level security backs it up.

| What | Member | ClubOfficial | ServerAdmin |
|---|---|---|---|
| The club's board: upcoming and past races, published results, standings | Yes | Yes | Only if public |
| Read the bulletin board posts that reached their clubs; turn being told on or off | Yes | Yes | Yes, on the portal |
| Read **Public**: the races, results, clubs and posts the clubs on this server share with everyone signed in; download a result there (see **Public**) | Yes, with an active membership of an active club | Yes | Yes |
| Post on the bulletin board, now or later, with pictures, and tick whether it also shows under Public; change or remove a post | — | Own club, and a union's or national body's to everything under it | Yes, on the portal |
| Say whether they're going to a meeting; turn meeting emails on or off | Yes | Yes | — |
| See who's going to a meeting | — | Own club | Yes, on the portal |
| The recycle bin: see and restore | — | Own club (not officials, nor what a server admin decided) | Yes, the whole server |
| Move a club to the recycle bin | — | — | Yes, on the portal |
| Ask a server admin to erase someone or move their records | — | Own club | — |
| Erase someone's data on request | — | — | Yes, on the portal |
| Their own profile, lofts, birds, entries and results; downloading all they hold | Yes | Yes | Own only |
| Submit birds, report a bird dead, lost or gone to a new owner, enter their own verified birds, ask to enter races on linked servers | Yes | Yes | — |
| See members' details: names, email, phone, address, pictures, lofts | — | Own club | Yes, on the portal |
| Change a member's phone number, address and membership number (they're emailed) | Own only | Own club | Yes, on the portal |
| Organise races: create, open entries, basket, liberate, clock, set the night hours, record clock variations, publish, reopen final results | — | Own club | Yes, on the portal |
| Offline race-day checkout, and revoking one (for example after a lost laptop) | — | Own club | Revoke, on the portal |
| Add and retire `AttributeOptions`; verify, reject and edit birds; transfers; restore a lost bird | — | Own club | Yes, on the portal |
| Verify lofts (a federation's officials can also verify its member clubs' lofts) | — | Own club | Yes, on the portal |
| Create and retire stations; set up and finalise standings; approve or decline entries from linked servers | — | Own club | Stations and standings, on the portal |
| Create racers, send invitations, approve or decline join requests; update the profiles of racers the club keeps | — | Own club | — |
| Change club settings (who sees the board, how coefficients are shown), its contact details and whether its email, phone and website show under Public, hours, special dates, rules and logo; publish its policy and consent versions | — | Own club | Yes, on the portal |
| Set the server's standard policy and rules | — | — | Yes, on the portal |
| Read the club's contact details, officials, hours, special dates, rules and policy | Yes | Yes | Yes, on the portal |
| Book, change and cancel the club's meetings | — | Own club | Yes, on the portal |
| See the meetings they're invited to | Yes | Yes, and all of the club's on the portal | All of them, on the portal |
| See the club's training flights, the total booked and their own booking | Yes | Yes | Yes, on the portal |
| Book, change or withdraw their own basket on a training flight (a number of birds) | Yes | Yes | — |
| Plan, open, basket, liberate, finish and cancel training flights; see and correct each member's basket | — | Own club | Yes, on the portal |
| Open a club's page on the portal | — | Own club, and a union's member clubs read-only | Yes |
| List all clubs | — | — | Yes |
| Export the club's data: members, lofts, birds, races, entries, results and standings, also when the server is read-only. Names, contact details, loft locations and prize money only when asked | — | Own club | — |
| Suspend a member, lift it, or remove them from the club (see **Suspending a member**) | — | Own club, members only | Yes, on the portal |
| Put someone who has an account straight into the club (see **Putting someone straight into a club**) | — | Own club, as a member | Yes, on the portal, with a role |
| Make someone a club official, or take it away; suspend or remove a club official | — | — | Yes, on the portal |
| Create clubs and federations | — | — | Yes |
| Server links, the server's email account, the licence and activation; sample data | — | — | Yes |
| Reset someone's two-step verification; add server admins; correct a person's names; block or allow their sign-in (see **Admins on the portal**) | — | — | Yes |
| Approve or decline moving an account's records (see **Moving an account**) | — | — | Yes |
| Read the audit log, the error log and the sign-in log | — | — | Yes |
| Delete entries from the sign-in log and the error log (never the audit log) | — | — | Yes |
| Export a club's lists from the portal (see **A club's pages**) | — | Own club; a union's official, a member club's without contact details | Yes |
| Export the list of clubs and of server members | — | — | Yes |

- **Pending and invited members** see only what anyone may see: public boards. Not **Public**, which needs an active membership of an active club.
- **Every row is an automated test.** Each role is tried against each endpoint, and anything not marked "Yes" or "Own club" must be refused.

---

## Who sees a club's board

The bulletin board is the club's public face: upcoming, ongoing and past races, published result sheets, and standings. It never includes email addresses, phone numbers, pictures, loft locations or membership numbers.

| Club setting (`SettingsJson`, the club's officials) | Who sees the board |
|---|---|
| **Members only** (the default) | The club's members, in the app |
| **Linked servers** | Also members of linked servers, through their own server (see **Server links**) |
| **Public** | Also anyone, on a read-only web page |

- **Opt-in.** Nothing is shown outside the club until an official chooses it, and the club's consent summary tells members before it changes.
- **The setting** is kept in the club's `SettingsJson` as `boardVisibility` (`MembersOnly`, `LinkedServers` or `Public`). For **Public**, the official also chooses the page's address, `Organizations.PublicSlug`: lower-case letters, digits and dashes.
- **The public web page** is at `https://{server}/board/{PublicSlug}`.
  - It is served by the club server itself with ASP.NET Core's static server rendering (first-party, no JavaScript needed). Members can check results on any phone on race day without installing anything.
  - It is read-only: no sign-in, no forms, no cookies.
  - It shows the same public data as the linked-server board.
  - Pages are cached for 60 seconds, and requests are rate-limited.
  - It sends strict security headers: `Content-Security-Policy`, `X-Content-Type-Options` and HSTS.
- **Everything else stays in the app,** behind sign-in: entering birds, members' details, and officials' work.
- **Under Public:** the races of a club whose board is **Public** are also listed under **Public**, for everyone signed in to this server who may read it (see **Public**). **Linked servers** doesn't count there. The setting's hint on **Board and results** says so: "A public board's races also show under Public to everyone signed in to this server."

---

## Public

**The server-wide, read-only side of the clubs** (owner's request, 20 December 2026). **Public** is one entry on the portal and in the app, apart from a person's own clubs: the races, results, clubs and news that the clubs on this server share with everyone signed in.

- **The one rule:** nobody sees more than a club's settings already allow. Clubs choose what is shared. Nothing under Public can be changed; the only action is downloading a result.
- **Who may read it:** server admins, club officials and active members of an active club. Not a pending, invited, suspended or ended member, not a linked server's member, and never anyone signed out. One method decides, `PublicService.MayReadAsync(userId)`: an account in use (not disabled or erased) with a current `Active` membership of any `Active` organisation, or a server admin. It is called on every request, API and portal, and who is asking is never taken from the request.
- **One page, four tabs,** in this order: **Races**, **Results**, **Find a club**, **Bulletin board**. Its heading is **Public**, and under it: "Races, results, clubs and news that the clubs on this server share with everyone signed in. You can read and download results; nothing here can be changed." The app says "the clubs on your club's server".
- **On the portal** it is a link, **Public**, in the side menu after the Members group, for everyone signed in; inside a club its icon stays in the strip. Each tab has its own address: `/public` (and `/public/races`, the same page), `/public/results` (`?race=<id>` opens a result), `/public/clubs` and `/public/bulletin`. `POST /public/export` downloads a result. The pages admit `AccountsSetup.SignedInPolicy`, then call `MayReadAsync`, and answer not found to anyone it refuses, as a member's club page does. They are laid out as a member's Past results: `PageTabs`, a filter card with its search, and the list in a `list-card`.
- **In the app** it is the Club group's fourth page, after Upcoming races (`PigeonRacers_Club_DB_Design_v2.md`, **Public in the app**).
- **Tags:** a row of a club the viewer belongs to carries **Your club**; on Find a club, a club they have asked to join carries **Waiting for approval**. The page works both out from the viewer's own memberships. They are never part of the shared lists, which are the same for every viewer.
- **More of a list:** each list comes a page at a time, with its own button for the next one (named under each tab). In the app the next page is added to the list, and while there is more the count is the rows shown so far. On the portal each page is its own address with **Previous page** beside the next one, and a count that isn't the whole list's says so ("50 on this page").
- **The portal's addresses keep the filters:** `find`, `club`, `season`, `status`, `race` (an opened result), `page`, `birds` (the page of an opened result's lines), `before` and `post` (an opened post). A value that can't be read is never a server error.
- **Times on the portal** (when entries open or close, when a post went up) are in the server's own time zone (Settings, General), since Public's lists belong to no one club; Races and the Bulletin board say so under the heading: "Times are in this server's time zone (Africa/Johannesburg)."

### Public: Races

Races still to come, soonest first, 50 to a page (**Show later races**), under the list bar **Races to come** with its count.

- **Which races:** the races of every club whose board is **Public** (see **Who sees a club's board**), and every race whose **Who can enter** is "Every club on this server". A board set to **Linked servers** doesn't count. A race for chosen clubs shows only when its organiser's board is Public.
- **Never:** a draft (`Planned`) or cancelled race, or the race of a club that isn't `Active`.
- **Only while it has no published result:** once its result is published, a race is under **Results**. A race flown more than 14 days ago (UTC) that still has no result drops off.
- **Columns:** Date, Race, Club, Liberation point, Status, Entries, Tags.
  - **Status** is in the words members read on a club's Races page, not the public web board's, except that a race that is `Provisional` or `Final` with no published sheet reads "Waiting for results".
  - **Entries** reads "Opens 3 Mar, 08:00" while entries are open (`EntriesOpen`) with the opening time still ahead, "Open until 12 Mar, 18:00" while they are open with a closing time, "Closed" once entries are closed, at basketing and when basketed, and nothing otherwise. Under it, small, who may enter, in the words of a club's Races page ("Every club on this server", "This club and the clubs chosen", or its words for this club only).
- **Not shown:** how many birds are entered, the places left, the fee, or who entered. No **Export**.
- **Filters:** a search ("A race, a club or a liberation point"), **Club** ("Every club"), **Status** ("Every status") and **Clear filters**. Status offers entries open, entries closed, basketing, basketed, postponed, liberated, clocking, and "Waiting for results", which finds a race that is `Provisional` or `Final`.
- **A race's name** is plain text on the portal. There is no second way to enter a race.
- **Empty:** "No races shared yet", then "A club's races show here when its officials make the club's board public (club Settings, Board and results), or open a race to every club on this server." With a filter on: "Nothing matches."

### Public: Results

Past results (`PigeonRacers_Server_Racing_System.md`, 13.1) for the whole server: the same rule, columns, search and names as a club's Past results, and the same rows.

- **Which results:** every published result of the `Active` clubs on the server: the organiser's own sheet with `PublishedAtUtc` set, of a race that is `Provisional` or `Final`. No sharing setting applies, so a members-only club's published results show too (owner's decision, 18 November 2026).
- **A club in the Bin** (`Archived`) is as if it weren't there, here and under a club's Past results alike: its published results show again when it is restored. Nothing is deleted.
- **Names** show as Past results shows them.
- **Filters and list:** a search ("A ring, a name or a race"), **Club** and **Season**; the list bar **Races with results**; each row's button **Result**. 50 races to a page (**Show older races**); an opened result's lines a page at a time (**Show more birds**, offered only while there are more: the portal knows the result's size, the app offers it after a full page). The figures and units read as Past results shows them.
- **An opened result has Export** (CSV or JSON), the one download under Public. The file holds every line of the result's current published version, not only the page on screen, up to the most an export holds (`ListExports.MostRows`, 10,000); a longer result's file says that it was cut there. If another version is published while the file is being read, no file is made (not found), so a file never mixes two versions.
  - **The popup:** "Export the result"; "One row for each bird on the result."; and "The file holds this race's result as published: each bird's place, ring number, fancier, club, colour, sex, distance, clock time, speed and coefficient. It has no contact details or loft positions." Only the columns the result really has are exported, and the notice names only those.
  - **The file's name:** the race, the club, the date and "result", such as `Bloemfontein Rand Flyers 2026-03-14 result.csv`.
  - **On the portal** it is `ListExport` posting to `/public/export` with `list=publicResults` and the race's id. It goes through the page's own check (`MayReadAsync`), reads its rows from `PublicService`, needs the form's antiforgery token, is never cached, and is written to the audit log (`Server.ListExported`). The portal has no PDF button; the app has **Download PDF**.
- **Empty:** "No results yet.", then "A race's result shows here as soon as its club publishes it. Everyone signed in to this server can read published results." With a search, a Club or a Season chosen, or on a later page: "Nothing found."
- **Standings** are not under Public.

### Public: Find a club

Every `Active` organisation on the server (clubs, regional unions, national bodies, one-loft races) whose officials have not unticked **List this club under Find a club** (Contact and hours; ticked for every club until then, kept as `publicListed` in `Organizations.SettingsJson` and filtered in SQL; unticked, the club is left out for everyone, its own members included, on the portal and in `/api/v1/public/clubs`), found by name, 50 to a page (**Show more clubs**), under the list bar **Clubs** with its count.

- **Shown:** its name, its kind ("Club", "Regional union", "National body" or "One-loft race"), its country by name, and how to join. No town.
- **Headings on the portal:** Club, Kind, Country, Contact, Tags, and **Address to join** with **Copy**: the club's own address, made from `PublicSlug`. Under the list: "To join, open the PigeonRacers app, choose My clubs, then Add a club, and paste the club's address. One of the club's officials then approves you." On a phone, where the address column folds away, the address and **Copy** sit in the club's own cell. In the app the row has **Ask to join** instead, at every width.
- **Contact** shows only while the club's officials tick **Show the email, phone and website under Public** (see **Contact and hours**): the club's email and phone (`Organizations.ContactEmail`, `ContactPhone`) and its website (`ClubInformation.Website`), and nothing else. Otherwise it reads "Not shared".
- **Never:** where the club meets (`ClubInformation.Address`), its hours, rules, policy, logo or member counts, `JoinCode`, its officials or their own details, or its members.
- **Tags:** **Your club** and **Waiting for approval**.
- **Search:** "A club's name". **Empty:** "No club by that name on this server." No **Export**.
- **List or Cards** (22 Dec 2026, decided for William while he was away): the same switch as **Clubs**, in the list bar, with **List** what the page opens with; the choice lives in the address and is kept by the search, **Clear filters** and the page links. A card shows what the row shows and no more: the club's initials, never its logo; its name, with its kind and country; **Your club** or **Waiting for approval**; **Email**, **Phone** and **Website**, each "Not shared" unless ticked in; and the address to join with **Copy** in its foot (in the app, **Ask to join**). The same page of 50 in the same order, from the same reading. Printed, always the list.

### Public: Bulletin board

Only the posts ticked **Also show under Public** (see **The bulletin board**), newest first, 30 at a time (**Show older posts**).

- **Which posts:** one rule in code, `BulletinService.OnPublic`: ticked (`ToWholeServer`), up (`PublishedAtUtc` set), not in the Bin (`DeletedAtUtc` empty), and from an `Active` organisation. A post set for later shows only once it is up. Unticking it, or moving it to the Bin, takes it off at once.
- **Shown:** the title, the subtitle, the club's name, the date, the formatted words and the links.
- **Never:** its pictures, who posted it, or which clubs it reached. A post that has pictures says "This post has pictures for the club's own members." Public has no address for a picture, on the portal or in the API.
- **Laid out** as the Bulletin board page: notes on a board, each with **Read it**; a filter card with a search ("A title or words") and **Club**. A note's date reads as its popup does ("14 March 2026, 08:30"). On the portal an older page has **The newest posts** to go back.
- **The search reads the 500 newest shared posts** (older than the page's `before`) and stops there, so one search can never read every post on the server; older posts are still listed, only not searched. A post's words are stored formatted, so they are matched as they are shown, post by post.
- **Empty:** "No public posts yet.", then "A club's officials can share a post with everyone on this server: tick Also show under Public when writing it." No **Export**.

### Public's API

`/api/v1/public`, **GET only**; JSON names are camelCase. One filter, `PublicAccessFilter.CheckAsync`, answers before every route: `426` to an app that is too old, `401` without a token, and `403` to anyone `MayReadAsync` refuses, with "Only members of a club on this server can see this." An older server has no such routes and answers `404`, which the app reads as an older server. Every reply is `no-store`.

| Route | Query | Reply |
|---|---|---|
| `/api/v1/public/races` | `page`, `search`, `clubId`, `status` | `PublicPage<PublicRace>` |
| `/api/v1/public/results` | `page`, `clubId`, `season`, `search` | `PastResults` |
| `/api/v1/public/results/{raceId}` | `page` | A page of the result's lines (`ResultLineResponse`, through `HistoryService.PastResultAsync`); `404` when it isn't published |
| `/api/v1/public/clubs` | `page`, `search` | `PublicPage<PublicClub>` |
| `/api/v1/public/bulletin` | `before`, `search`, `clubId` | `PublicPage<PublicPost>`, 30 a call, older ones with `before` (a time without a zone is read as UTC), as `/api/v1/me/bulletin` pages |

- **`PublicPage<T>`** is one shape for the three lists: `items`, `more` and `clubs`. 50 to a page (posts 30). One row more is read to know whether there is more; nothing is counted.
  - **`clubs`** feeds the **Club** filter, by name: for races, every club with a race in the list before the club, status and search filters are applied; for posts, every club with a post under Public. For Find a club it is always empty.
- **`PublicRace`:** `Id`, `Name`, `RaceDate`, `ClubId`, `ClubName`, `Station`, `Status`, `EntryScope`, `EntriesOpenAtUtc`, `EntriesCloseAtUtc`. No coordinates, entrants, counts or fees, and nothing about the viewer.
- **`PublicClub`:** `Id`, `Name`, `OrgType`, `CountryCode`, `PublicSlug`, `Email`, `Phone`, `Website`, for all four kinds of organisation. The last three are empty unless the club's `publicContact` is on.
- **`PublicPost`:** `Id`, `ClubId`, `ClubName`, `Title`, `Subtitle`, `Body`, `BodyHtml`, `Links`, `PublishedAtUtc`, `HasPictures`. `Body` and `BodyHtml` are as a post's own reply gives them. No pictures or picture ids, no author, and no clubs it reached.
- **`PastResults`** (`Clubs`, `Seasons`, `Races`, `More`) is the reply of a club's Past results.
- **A result's lines** come a sheet page at a time, as any result sheet's do (`RaceService.PageSize`). A whole result is read page by page until a page comes back empty, never assuming a size. Its coefficient is on the scale of the reader's own club on this server (the first of their active clubs by name), or the server's own units for a server admin with no club, on screen and in the file alike. The file gives each figure to the decimals its page shows, and the coefficient rounds as on the page (a half goes up: first of 800 is 0.13 per 100 in both). On the portal an address asking for a page of lines the result doesn't have shows the nearest one it has (past the end, its last page), and the page's links count from the page shown.
- **Queries:** `page` is held between 0 and 10,000. `search` is trimmed, cut to 100 characters, and counts as none under 2 characters, on a club's Past results too. Races are filtered by `status` (the status code; `Provisional` also finds `Final`, since both read "Waiting for results") and `clubId` (the organiser), and ordered by `RaceDate`, `Name`, `Id`. Clubs are ordered by `Name`, `Id`, and their search matches the name. A post's search matches its title or its plain words, in the 500 newest shared posts.
- **No limit of its own:** the Public routes sit under the server's existing limits like every other route (S-21).

### How Public is guarded

- **One class.** Every rule above is in `PublicService` (`Public\PublicService.cs`; the routes are in `PublicEndpoints.cs`). The API and the portal's pages read through it alone.
- **It reads in a platform scope,** with each list's rule in code, as the results' history does. So row-level security is **not** a second lock here: the filters in `PublicService`, and its tests, are the only guard (S-94).
- **Replies are built field by field** into the records above; an entity is never returned. A test holds each record's JSON names to exactly those lists, so nothing extra can slip in later.
- **Nothing is cached on the server,** so unticking a post or a club's contact tick, or changing a board, takes effect on the very next request. A club's board setting is never filtered in SQL: the `Active` organisations' ids and settings are read fresh on each request, and the rule is decided in code.
- **No change to row-level security, and no index** for it.
- **Nothing there changes anything:** the API is GET only, and the portal's export of a result is its one POST.
- **A member's pages** (S-93): the `/public` addresses are in `FrameTests.OpenToMembers`. They check `MayReadAsync` instead of one club's membership, and are the one place a member's page reads beyond their own clubs.
- **No consent version** is published for it: Public shows no member's personal data to anyone who could not already see it.
- **Tests:** `PublicTests`, which also pass under the program's own SQL login; `access-sweep.cs` and `cross-club.cs` against Docker.

### Past results, a page at a time

Public's Results and a club's Past results are one query, `HistoryService.PastResultsAsync(clubId, season, search, page)`.

- **It pages over the races in SQL,** 50 to a page, then picks each of those races' sheet (the highest `Kind` first) for that page only. The reply says whether there are more (`More`).
- **The same rows:** `/api/v1/clubs/{id}/past-results?page=` and `/api/v1/public/results` return the same rows. The portal's and the app's Past results pages page the same way (**Show older races**).
- **Searching by name** goes through the owners' display names, matched in memory, so a member who left is still "Former member" and isn't found by their old name. A ring, a race's name and a linked owner's name are matched in SQL. What the search found in a result is read only for the page's sheets.

### Not under Public, and still open

- **Left out:** entering a race from Public, as a tab of its own or a second way in; standings; pictures and logos; linked servers' races and boards; counts, fees and places left; **Export** on Races, Find a club and Bulletin board; a whole season in one file; a tick for each contact field; notices for public posts; comments or reactions.
- **Kept for the owner:** the questions about Public are in `PROJECT_BRIEF.md`, **Open decisions**.

---

## Server links

Club servers can connect to each other **as equals**. Each one is its own installation, with as many clubs as its server admin creates: Server A might host clubs a, b and c, and Server B clubs 1 and 2. Linking two servers lets members of one see the other's races and results live, and ask to enter its races.

**The rules in one list:**
- **One login per direction.** If B gives A a login, A can view B's bulletin board and ask to enter B's races. For B's members to do the same on A, A gives B a login too. Any number of servers can be linked, each pair with its own logins.
- **Live, not copied.** The bulletin board (upcoming, ongoing and past races, published results and standings) is fetched from the other server each time it is viewed, through the member's own server. It is never saved in the database.
- **Only two things are ever copied,** and only when a member enters a race on another server: the **bird** (to the host) and the **race** (to the bird's home server).
- **The host decides.** An official of the hosting club approves each outside entry by hand, because entry fees are paid outside the system.
- **The host owns the result.** The bird's home server pulls it back and keeps a copy for the bird's history.
- **Disconnecting ends live access at once,** and the copies stay as a frozen record.

### Connecting two servers

1. **Server A's admin** opens **Server links → Add** and enters Server B's address (a domain name or an IP address), a name for it, and Server B's admin's email address.
2. **Server A makes a login for Server B to use:** a random username and a random 256-bit password from `RandomNumberGenerator`. Nobody types or chooses them. The password is shown **once** to copy, and Server A keeps only its SHA-256 hash.
3. **A's admin passes it to B's admin** by a separate channel, such as a phone call or a message, never in the same email as the address.
4. **Server B's admin** adds Server A the same way and pastes in the login from A. Server B keeps it encrypted with Data Protection and can now call Server A. If the link should work both ways, Server B makes its own login for Server A, and they repeat steps 3 and 4.
5. **Each side tests the connection** with `GET /links/v1/meta`, which returns the other server's name, version and supported link versions. The link then shows as working, or says plainly what is wrong.

**HTTPS always.** A domain name needs a normal, publicly trusted certificate. An IP address, or a certificate that isn't publicly trusted, works only once the admin pins it: the page shows the certificate's SHA-256 fingerprint, both admins compare it by phone, and from then on only that certificate is accepted. Plain HTTP is refused.

### Regenerating a login

- **A warning comes first:** "Other servers will lose their connection to this one. Continue?"
- **If the admin confirms,** a new username and password are made, and the old ones stop working **immediately**.
- **The other server's admin is told** by email, at the address stored with the link. The other server also shows "Server A no longer accepts our login" in its portal after its next call, and its admin must ask for the new login.
- **Copies already made stay** (see **Disconnecting**).

### The bulletin board (live)

- **What members see:** the other server's clubs, its upcoming, ongoing and past races, its published result sheets, and its season standings.
- **Public information only:** club, race and station names, dates, distances, ring numbers, bird details and owners' display names. **Never** email addresses, phone numbers, loft locations or membership numbers.
- **How it is fetched:** the member's own server asks the other server, signed in with the link login, so members never see or need that login. The answer may be kept **in memory for up to 30 seconds**, so a busy race day doesn't flood the other server. It is never written to the database.
- **If the other server is offline,** the page says "Server B is unavailable right now", and nothing else is affected.
- **Only clubs that opt in appear.** A club's officials choose who sees its board, and it starts as members only (see **Who sees a club's board**). A club's board lists the races it organises, and a result is read only through the club that organised its race: another club's address is no way to it.

### Entering a race on another server

1. **A member of a club on Server A** picks a race on Server B's board that accepts outside entries (`Races.AcceptsOutsideEntries`), and one of their own verified birds.
2. **Server A checks** the member, the bird and the race, and that the bird isn't entered in another race on overlapping days, on either server. If the race requires federation-verified lofts, Server A offers it only for a loft its federation verified, and says so in the request.
3. **Server A works out the distance** from the member's verified loft to Server B's station. The loft's exact location never leaves Server A. Only its area, rounded to 0.1°, goes with the request, so the host can check the distance is plausible.
4. **The member agrees** to what will be sent: "Your bird's ring number and details, your name and your club's name will be sent to Server B and shown in its results. Your loft's area, to about 10 km, is sent too, but not shown."
5. **Server A sends the request** (`POST /links/v1/entry-requests`) with the bird's details, the club name, the owner's display name, the distance and the loft's rounded area. The request carries Server A's `LinkedRaceEntries.Id`, so sending it twice still makes one request.
6. **Server B queues it** for the hosting club's officials (`LinkedEntryRequests`, status `Pending`). Server B trusts Server A's verification of the bird and doesn't check it again.
7. **An official approves or declines it by hand,** once the entry fee is sorted. Approving copies the bird into `RegisteredPigeons`, marked with where it came from, and creates its `RaceEntries` row, in one transaction. From then on the race runs as if the bird were local.
8. **Server A finds out** by asking every 15 minutes while a request is pending, and tells the member: "Approved by Severn Valley RPC", or "Declined: entry fee not received".
9. **A pending request expires** when the race closes its entries or the link is disconnected. The member can withdraw it until it is decided.

**Arrival times** of outside birds come through their home server. The member reports the time on Server A, which forwards it to Server B (`ArrivalSource = LinkedServer`). An official of the hosting club checks it, for example against the clock's print-out, and makes it official, exactly as for any reported time.

### Results and history

- **Server B owns the result.** Server A pulls it every 5 minutes while the race is being clocked or is provisional, and stops once Server B's sheet is final.
- **Server A keeps a copy** in `LinkedRaceEntries`: the position, birds competing, velocity and coefficient on the hosting club's sheet. The bird's history then shows the race even though it flew elsewhere.
- **A corrected result** on Server B reaches Server A at the next pull while the sheet is provisional.

### Disconnecting

- **Live access ends immediately.** Both logins are revoked and the link shows as disconnected.
- **Copies stay as a frozen record,** marked "origin server disconnected": the outside birds and their results on the host, and the copied races and results on the home server.
- **They are removed only if an admin asks.** On the home server, the copied races and results are deleted. On the host, the outside birds' details are anonymised instead, because their results are part of official race results (the same rule as "Former member").
- **Entries waiting for approval expire.** Approved entries stay in their race.

### What a link login can and can't do

| A link login can | A link login can never |
|---|---|
| Read the bulletin board: races, published results and standings | Sign in as a person, or reach `/api/v1` |
| Send entry requests, withdraw them, and report arrival times for its own approved entries | See or change requests from any other server |
| Read the status and result of its own requests | Read members' email addresses, loft locations or membership numbers |
| Pass on a member's erasure request for their copied birds | Create clubs, races or members, or change any setting |

### Security rules for links

- **Every request from another server is untrusted.** It goes through the same checks as the app's requests: DTOs, validation, plain text only, and size and rate limits for each link. Any ID it sends is looked up only among that link's own rows.
- **Calling another server is guarded too.**
  - HTTPS only, short timeouts, and a size limit on replies, so a slow or broken server can't hold this one up.
  - **Every connection checks the address it actually connects to.** The name is looked up, every address returned is checked, and the connection is made to that checked address (`SocketsHttpHandler.ConnectCallback`). A second DNS answer therefore can't swap in an internal address (DNS rebinding). Loopback, link-local and cloud-metadata addresses are always refused. Private network addresses are allowed only if the server admin turns on "Allow links on the local network".
- **Logins** are compared in constant time (`CryptographicOperations.FixedTimeEquals`) and sent only in the `Authorization` header. They are never logged, and never put in URLs or emails.
- **Audit:** adding, regenerating and disconnecting links, and every approval and decline, go into `AuditLog`.
- **Erasure travels.** When a member of Server A asks to be erased, Server A asks every linked host to anonymise that member's outside entries (`POST /links/v1/erasures`, by the Ids the host knows them by). The host clears the owner's name and area on those `LinkedEntryRequests`, the only place it keeps them, so its results show "Former member". Server A asks again with each link run for 30 days, so a host that was away still hears; asking twice changes nothing.
- **Licence:** links need the `serverLinks` feature. A read-only server still shows boards and pulls results, but can't send or approve new requests.

### 24. ServerLinks (`ServerLinks`)

Another server this one is linked to. A row is never deleted while copies refer to it.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `PeerName` | `nvarchar(100)` | | No | Shown to members, for example "Severn Valley server". |
| `PeerBaseUrl` | `nvarchar(255)` | Unique while active | No | `https://` plus a domain name or an IP address. |
| `PeerCertificatePin` | `binary(32)` | | Yes | SHA-256 fingerprint of the other server's certificate key. Required for an IP address or a certificate that isn't publicly trusted. |
| `PeerAdminEmail` | `nvarchar(256)` | | No | The other server admin's address, for notices such as a regenerated login. |
| `Status` | `nvarchar(30)` | | No, default `Active` | `Active` / `Disconnected`. |
| `LastContactAtUtc` | `datetime2(3)` | | Yes | The last successful call in either direction. |
| `LastError` | `nvarchar(200)` | | Yes | In plain words, for example "Our login was refused". Never a password. |
| `CreatedByUserId` | `uniqueidentifier` | **FK → Users.Id** | No | A server admin. |
| `CreatedAtUtc` | `datetime2(3)` | | No | |
| `DisconnectedAtUtc` | `datetime2(3)` | | Yes | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:* unique `PeerBaseUrl WHERE Status = 'Active'`, `CHECK (PeerBaseUrl LIKE 'https://%')`, and `DisconnectedAtUtc` is set exactly when `Status = 'Disconnected'` (two checks).
- *API blocks:* an IP address or untrusted certificate without a pin, and loopback, link-local or (unless allowed) private addresses.

### 25. ServerLinkLogins (`ServerLinkLogins`)

The logins of one link, with at most one working login in each direction.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `ServerLinkId` | `uniqueidentifier` | **FK → ServerLinks.Id** | No | |
| `Direction` | `nvarchar(30)` | | No | `Inbound`: made here, used by the other server to call this one. `Outbound`: made by the other server, used by this one to call it. |
| `UserName` | `nvarchar(64)` | Unique while an inbound login is active | No | Random, for example `link-7f3k9q2m`. |
| `SecretHash` | `binary(32)` | | Yes | **Inbound only:** SHA-256 of the 256-bit password. The password is shown once and never stored. |
| `SecretProtected` | `varbinary(512)` | | Yes | **Outbound only:** the other server's password for this one, encrypted with Data Protection. Never shown again. |
| `IssuedAtUtc` | `datetime2(3)` | | No | |
| `LastUsedAtUtc` | `datetime2(3)` | | Yes | |
| `RevokedAtUtc` | `datetime2(3)` | | Yes | |
| `RevokedReason` | `nvarchar(30)` | | Yes | `Regenerated` / `Disconnected` / `RefusedByPeer`. |

- *Database enforces:*
  - **One working login per direction:** unique `(ServerLinkId, Direction) WHERE RevokedAtUtc IS NULL`.
  - Unique `UserName WHERE Direction = 'Inbound' AND RevokedAtUtc IS NULL`, for looking up incoming calls.
  - **The right kind of secret for the direction:** `CHECK ((Direction = 'Inbound' AND SecretHash IS NOT NULL AND SecretProtected IS NULL) OR (Direction = 'Outbound' AND SecretHash IS NULL AND SecretProtected IS NOT NULL))`.
  - `RevokedAtUtc` and `RevokedReason` are set together (two checks).
- *History:* regenerated and revoked logins stay as rows, so it is always clear which login was in use when.

### 26. LinkedEntryRequests (`LinkedEntryRequests`)

On the **host**: requests from members of linked servers to enter one of this server's races.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `ServerLinkId` | `uniqueidentifier` | **FK → ServerLinks.Id** | No | Which server asked. |
| `RemoteRequestId` | `uniqueidentifier` | Unique with link | No | The home server's `LinkedRaceEntries.Id`. Sending the same request twice finds this row. |
| `RaceId` | `uniqueidentifier` | **FK → Races.Id** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | The race organiser, whose officials decide. |
| `RingNumber` | `nvarchar(32)` | | No | Normalised as everywhere else. |
| `RingYear` | `smallint` | | Yes | |
| `Sex` | `nvarchar(30)` | | No | |
| `Color` | `nvarchar(50)` | | Yes | |
| `OriginPigeonId` | `uniqueidentifier` | | No | The bird's `Id` on its home server. |
| `OriginClubName` | `nvarchar(150)` | | No | |
| `OwnerDisplayName` | `nvarchar(100)` | | No | Shown in results. No contact details are ever sent. |
| `DistanceMeters` | `decimal(12,2)` | | No | Worked out by the home server from the verified loft. |
| `CoarseLatitude` | `decimal(4,1)` | | No | The loft's latitude rounded to 0.1° (an area of about 11 × 7 km in Britain), for plausibility checks only. Never shown. |
| `CoarseLongitude` | `decimal(4,1)` | | No | Rounded the same way. |
| `LoftVerifiedByFederation` | `bit` | | No, default `0` | The home server's statement that the loft was verified by the home club's federation (`MemberLofts.VerifiedByOrganizationId` is that federation). |
| `HomeFederationName` | `nvarchar(150)` | | Yes | Required when `LoftVerifiedByFederation` is set. Shown to the official. |
| `Status` | `nvarchar(30)` | | No, default `Pending` | `Pending` / `Approved` / `Declined` / `Withdrawn` / `Expired`. |
| `DecisionReason` | `nvarchar(200)` | | Yes | Required when declined, and sent back to the member. |
| `DecidedByUserId` | `uniqueidentifier` | **FK → Users.Id** | Yes | The official who approved or declined. |
| `DecidedAtUtc` | `datetime2(3)` | | Yes | |
| `RequestedAtUtc` | `datetime2(3)` | | No | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:*
  - Unique `(ServerLinkId, RemoteRequestId)`.
  - **One live request per ring per race:** unique `(RaceId, RingNumber) WHERE Status IN ('Pending', 'Approved')`.
  - `CHECK (DistanceMeters > 0)` and `CHECK (Status <> 'Declined' OR DecisionReason IS NOT NULL)`.
  - **Only a person approves or declines:** `CHECK (Status NOT IN ('Approved', 'Declined') OR (DecidedByUserId IS NOT NULL AND DecidedAtUtc IS NOT NULL))`.
  - `CHECK (CoarseLatitude BETWEEN -90 AND 90 AND CoarseLongitude BETWEEN -180 AND 180)`.
  - `CHECK (LoftVerifiedByFederation = 0 OR HomeFederationName IS NOT NULL)`.
- *Sanity checks, not integrity controls:*
  - The host works out the distance from its station to the centre of the rounded area. Rounding moves a point by at most 7.9 km, so a declared distance more than 8 km from that figure is flagged to the official.
  - On arrival, the race's velocity limits (`Races.RulesJson`) send an implausible time to review (`ReviewStatus = NeedsReview`).
  - These catch mistakes, such as the wrong loft or a distance in miles. They don't prove anything: the home server supplies both the distance and the rough area, so a home server giving false figures passes them.
- *What actually protects the host:* the home server's verified loft, the race option `RequireFederationVerifiedLofts` for races that need a federation's verification, and the host's own official checking the clock's print-out. The host still can't verify the exact distance or arrival time itself; it trusts the home server's word, as it trusts its verification of the bird.
- *API blocks:* a request for a race that doesn't accept outside entries or has closed its entries, a request without `LoftVerifiedByFederation` for a race with `RequireFederationVerifiedLofts`, and any approval while the hosting club is read-only.
- *Index:* `(RaceId, Status)` for the officials' list.

### 27. LinkedRaces (`LinkedRaces`)

On the **home** server: a copy of a race on a linked server that one of this server's members entered.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `ServerLinkId` | `uniqueidentifier` | **FK → ServerLinks.Id** | No | |
| `RemoteRaceId` | `uniqueidentifier` | Unique with link | No | The race's `Id` on the host. |
| `Name` | `nvarchar(150)` | | No | |
| `HostClubName` | `nvarchar(150)` | | No | |
| `StationName` | `nvarchar(100)` | | No | |
| `StationLatitude` | `decimal(9,6)` | | No | Public: the liberation point, used to work out distances. |
| `StationLongitude` | `decimal(9,6)` | | No | |
| `RaceDate` | `date` | | No | |
| `Season` | `smallint` | | No | |
| `LiberationAtUtc` | `datetime2(3)` | | Yes | |
| `Status` | `nvarchar(30)` | | No | The host's race status when last pulled. |
| `LastPulledAtUtc` | `datetime2(3)` | | No | |

- *Database enforces:* unique `(ServerLinkId, RemoteRaceId)`, latitude between −90 and 90, and longitude between −180 and 180.

### 28. LinkedRaceEntries (`LinkedRaceEntries`)

On the **home** server: one member's bird in a race on a linked server, from request to result.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | Sent to the host as `RemoteRequestId`. |
| `LinkedRaceId` | `uniqueidentifier` | **FK → LinkedRaces.Id** | No | |
| `OrganizationId` | `uniqueidentifier` | **FK → Organizations.Id** | No | The member's own club on this server. |
| `RegisteredPigeonId` | `uniqueidentifier` | **FK → RegisteredPigeons.Id** | No | The bird, as registered on this server. |
| `RequestedByMembershipId` | `uniqueidentifier` | **FK → Memberships.Id** | No | |
| `MemberLoftId` | `uniqueidentifier` | **FK → MemberLofts.Id** | No | The verified loft the distance was worked out from. |
| `DistanceMeters` | `decimal(12,2)` | | No | |
| `Status` | `nvarchar(30)` | | No, default `Requested` | `Requested` / `Approved` / `Declined` / `Withdrawn` / `Expired`. |
| `DecisionReason` | `nvarchar(200)` | | Yes | From the host. |
| `RemoteEntryId` | `uniqueidentifier` | | Yes | The host's `RaceEntries.Id`, once approved. |
| `ReportedArrivalTime` | `datetime2(3)` | | Yes | Reported by the member and forwarded to the host. |
| `ResultPosition` | `int` | | Yes | On the hosting club's sheet. |
| `ResultBirdsCompeting` | `int` | | Yes | |
| `ResultVelocityMpm` | `decimal(9,3)` | | Yes | |
| `ResultCoefficient` | `decimal(9,6)` | | Yes | |
| `ResultStatus` | `nvarchar(30)` | | Yes | `Provisional` / `Final`, as on the host. |
| `ResultPulledAtUtc` | `datetime2(3)` | | Yes | |
| `RequestedAtUtc` | `datetime2(3)` | | No | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:*
  - **One live request per bird per race:** unique `(LinkedRaceId, RegisteredPigeonId) WHERE Status IN ('Requested', 'Approved')`.
  - `CHECK (DistanceMeters > 0)`, `CHECK (Status <> 'Declined' OR DecisionReason IS NOT NULL)` and `CHECK (RemoteEntryId IS NULL OR Status = 'Approved')`.
  - **A result is complete or absent, and only for an approved entry:** `CHECK ((ResultPosition IS NULL AND ResultBirdsCompeting IS NULL AND ResultVelocityMpm IS NULL AND ResultCoefficient IS NULL AND ResultStatus IS NULL AND ResultPulledAtUtc IS NULL) OR (RemoteEntryId IS NOT NULL AND ResultPosition IS NOT NULL AND ResultBirdsCompeting IS NOT NULL AND ResultVelocityMpm IS NOT NULL AND ResultCoefficient IS NOT NULL AND ResultStatus IS NOT NULL AND ResultPulledAtUtc IS NOT NULL AND ResultPosition >= 1 AND ResultPosition <= ResultBirdsCompeting AND ResultVelocityMpm > 0))`. The `IS NOT NULL` tests come first for the same reason as in `InstallationLicence`.
- *API blocks:* withdrawing after approval (the member contacts the hosting club instead).
- *Index:* `(RegisteredPigeonId)` for the bird's history.

## The licence server (yours only)

A small separate PHP program on your cPanel hosting, with its own MySQL databases, run only by you (owner's decision, 12 Nov 2026; `PigeonRacers_Domain_Plan.md`, **The licence server**). It holds every plan, price, trial and payment, and it signs the licences. Club servers never see its database and it never sees theirs: they meet only through the renewal API.

- **The signing key** is an ECDSA P-256 key in Azure Key Vault, marked non-exportable. Key Vault does the signing, so the private key never exists anywhere else.
  - **For now** (owner's decision, 13 Nov 2026) the key is a file outside the web folders, readable only by the hosting account, so **S-50 is open** until it moves to Key Vault, which PHP calls over REST with a certificate credential.
  - **Changing the key:** a new key ID is built into the club server program one release before it is first used, so servers that update normally never see an unknown key.
- **Your staff** sign in with their own accounts (`StaffUsers`): a password and an authenticator code, required before anything else, and sessions of at most 12 hours. **Admins** also manage the other accounts, block internet addresses from the staff pages and remove installations (`PigeonRacers_Domain_Plan.md`, **The licence server**). The first account, an admin, is made once, from cPanel's Terminal or a one-time setup page that refuses once any account exists.
- **What it knows about each club server:** the installation, its contact email and its program version. Nothing about its clubs, members, birds or results.
- **Activation:** you give the server admin a one-time activation code that expires after 7 days, or they get it from the **customer portal** (a free trial key, or one bought). The club server exchanges it for its installation login and its first licence. A customer portal key's first licence follows the portal's rules: one trial per internet address, and months bought before activation following the trial (customer portal design, section 5).
- **Renewal API:** `POST /licence/v1/renew`, signed in with the installation login, which changes at every renewal (see **Installations**). It is rate-limited, and refused for a `Blocked` installation.

**The test key.**
- **Where:** the licence server grew from a test licence server at `https://pigeonracers.createdbywilliam.co.za` (the `licence.pigeonracers.org` folder) with the same API and licences, signed with a test key. Club servers still trust only that test key, so the licence server runs there with it until the real key exists.
- **Leaving it:** the real key's public half is built into a club server release. From that release on, test licences are refused and every server is activated again from `https://licence.pigeonracers.org`.

**In MySQL.** The tables below keep their columns and rules, written for MySQL: `uniqueidentifier` is `CHAR(36)`, `datetime2(3)` is `DATETIME(3)` in UTC, `bit` is `TINYINT(1)`, `nvarchar` is `VARCHAR` in `utf8mb4`, `binary(32)` is `BINARY(32)`, and `rowversion` is a version number the code raises on every change. A filtered unique index ("unique when set") is a plain unique index, since MySQL lets several rows be empty. One current licence per installation is a column, `current_installation_id`, holding the installation while the licence is current and empty once it has ended (a check keeps it so), with a plain unique index: MariaDB refuses a computed column built on text. `OrganizationLicences`' history is `OrganizationLicencesHistory`, written by the code on every change; it and `LicenceEvents` sit in a second database where the program's login may only insert and read.

### 29. Installations (`Installations`)

One club server: your own, or one a club or federation hosts. An admin can remove one for good, with its licences; its `LicenceEvents` and licence history stay.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | The `InstallationId` inside every licence for this server. |
| `Name` | `nvarchar(150)` | | No | For example "Midlands Federation server". |
| `HostedBy` | `nvarchar(30)` | | No | `You` (your hosted service) / `Customer` (hosted by a club or federation). |
| `ContactEmail` | `nvarchar(256)` | | No | Who to contact about this server's licence. |
| `ActivationCodeHash` | `binary(32)` | Unique when set | Yes | SHA-256 of the one-time activation code. Cleared when it is used. |
| `ActivationCodeExpiresAtUtc` | `datetime2(3)` | | Yes | 7 days after the code was made. |
| `ActivatedAtUtc` | `datetime2(3)` | | Yes | |
| `SecretHash` | `binary(32)` | Unique when set | Yes | SHA-256 of the installation's current 256-bit login secret. The secret itself is only on the club server. |
| `PreviousSecretHash` | `binary(32)` | | Yes | The login the last renewal replaced. It keeps working until the server first uses a newer one, in case the answer to a renewal never arrived (a timeout, a crash before saving, a signing key the server doesn't trust yet), however often that happens in a row; each renewal with it is recorded (`RenewedWithPreviousLogin`) and shown to staff under Needs attention, and makes the login issued in between useless. Not accepted in the minute after `SecretRotatedAtUtc`, when a second request sent with the first is answered `409` and changes nothing. |
| `SecretRotatedAtUtc` | `datetime2(3)` | | Yes | |
| `Status` | `nvarchar(30)` | | No, default `Active` | `Active` / `Blocked` (renewals refused, for example after abuse). |
| `LastRenewedAtUtc` | `datetime2(3)` | | Yes | |
| `LastSeenVersion` | `nvarchar(30)` | | Yes | The club server's program version at its last renewal. |
| `CreatedAtUtc` | `datetime2(3)` | | No | |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:*
  - Unique `ActivationCodeHash WHERE ActivationCodeHash IS NOT NULL` and unique `SecretHash WHERE SecretHash IS NOT NULL`.
  - The code and its expiry go together: `CHECK ((ActivationCodeHash IS NULL AND ActivationCodeExpiresAtUtc IS NULL) OR (ActivationCodeHash IS NOT NULL AND ActivationCodeExpiresAtUtc IS NOT NULL))`.
  - A login exists only once activated: `CHECK ((SecretHash IS NULL AND ActivatedAtUtc IS NULL) OR (SecretHash IS NOT NULL AND ActivatedAtUtc IS NOT NULL))`.
  - `CHECK (PreviousSecretHash IS NULL OR (SecretHash IS NOT NULL AND PreviousSecretHash <> SecretHash))`.
- *A new login at every renewal:*
  - A renewal with the current login gets a licence and a new login. The login it used becomes `PreviousSecretHash`.
  - A renewal with `PreviousSecretHash` means the new login never arrived (a crash), or a second copy of the server. Either way it gets a licence and another new login, which makes the one issued before it useless. So only one copy can keep renewing.
  - Any other login is refused (`LicenceEvents`: `RenewalRefused`), and you are warned (`SuspectedCopy`).
  - **Restoring a backup from before the last renewal** brings back an old login, so that server is refused until you give it a new activation code. Meanwhile it keeps working on its stored licence (30 days, then 14 days' grace).

### 30. StaffUsers (`StaffUsers`)

Your own staff on the licence server, separate from every club server's `Users`.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `Email` | `nvarchar(256)` | **Unique** | No | |
| `DisplayName` | `nvarchar(100)` | | No | |
| `PasswordHash` | `varchar(255)` | | No | PHP's `password_hash` (bcrypt or Argon2). |
| `TotpSecretProtected` | `varbinary(128)` | | Yes | The authenticator secret, encrypted with a key from the configuration (AES-256-GCM). |
| `TotpLastStep` | `bigint` | | Yes | The last code's time step, so a code works only once. |
| `TwoFactorEnabled` | `bit` | | No | Must be on before any action. |
| `TemporaryPasswordUntilUtc` | `datetime2(3)` | | Yes | A password made for someone works until then, and only to choose their own. |
| `Role` | `nvarchar(30)` | | No, default `Staff` | `Staff` / `Admin` (also the people, the blocked addresses and removing installations). |
| `DisabledAtUtc` | `datetime2(3)` | | Yes | |
| `RemovedAtUtc` | `datetime2(3)` | | Yes | The row stays, with its name, for the records that name it; its email, password and authenticator are wiped, so the email can be used again. |

- *Code enforces:* nobody blocks, removes, resets or changes the kind of their own account, and an enabled admin is always left: the enabled accounts are locked and read afresh before each change.

### 30a. BlockedAddresses (`BlockedAddresses`)

Internet addresses refused on the licence server's staff pages, never on its API.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Address` | `varchar(64)` | **PK** | No | One address, or a range such as `203.0.113.0/24` or `2001:db8::/64`, always written the same way. |
| `Reason` | `nvarchar(300)` | | Yes | |
| `BlockedAtUtc` | `datetime2(3)` | | No | |
| `BlockedByStaffId` | `uniqueidentifier` | **FK → StaffUsers.Id** | Yes | |

### 31. Features (`Features`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `Key` | `nvarchar(64)` | **Unique** | No | Stable code used in code: `offlineRaceDay`, `results.federation`, `serverLinks`. Each is an on/off flag for the whole server. |
| `Name` | `nvarchar(100)` | | No | Shown on the plan comparison page. |
| `Description` | `nvarchar(500)` | | Yes | |
| `RetiredAtUtc` | `datetime2(3)` | | Yes | |

### 32. Plans (`Plans`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `Code` | `nvarchar(64)` | **Unique** | No | For example `club-standard-2027-yearly`. |
| `Name` | `nvarchar(100)` | | No | |
| `Description` | `nvarchar(1000)` | | Yes | |
| `IsPublic` | `bit` | | No | `false` = a private deal for one customer. A custom price is a private plan, not a special case in code. |
| `IsActive` | `bit` | | No | Can be bought now. Retired plans keep working for existing customers. |
| `BillingPeriod` | `nvarchar(30)` | | No | `Monthly` / `Yearly` / `None` (free or manually invoiced). |
| `PriceMinor` | `bigint` | | No | `0` allowed. **Launch plans are seeded with `0`** until prices are decided. Setting a price later means a new plan row (see the rule below). |
| `CurrencyCode` | `char(3)` | | No | |
| `TrialDays` | `smallint` | | No, default `7` | Every newly activated server gets a **7-day trial** to test the software. |
| `ExternalPriceId` | `nvarchar(100)` | | Yes | The payment provider's price ID, if one is used. |
| `CreatedAtUtc` | `datetime2(3)` | | No | |

- *Database enforces:* `CHECK (PriceMinor >= 0)` and `CHECK (TrialDays >= 0)`.
- *API blocks:* changing `PriceMinor`, `BillingPeriod` or entitlements of a plan that any licence has used.

### 33. PlanEntitlements (`PlanEntitlements`)

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `PlanId` | `uniqueidentifier` | **FK → Plans.Id** | No | |
| `FeatureId` | `uniqueidentifier` | **FK → Features.Id** | No | |
| `IsEnabled` | `bit` | | No | |

- *Database enforces:* unique `(PlanId, FeatureId)`.

### 34. OrganizationLicences (`OrganizationLicences`) — temporal

One licence per installation (club server), covering every club on it.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | **PK** | No | |
| `InstallationId` | `uniqueidentifier` | **FK → Installations.Id** | No | The club server this licence is for. |
| `PlanId` | `uniqueidentifier` | **FK → Plans.Id** | No | |
| `Status` | `nvarchar(30)` | | No | `Trial` / `Active` / `PastDue` / `Suspended` / `Cancelled` / `Expired`. |
| `Source` | `nvarchar(30)` | | No | `Manual` (you invoice and mark it paid) or `PaymentProvider`. |
| `StartedAtUtc` | `datetime2(3)` | | No | |
| `TrialEndsAtUtc` | `datetime2(3)` | | Yes | Required while `Trial`. |
| `CurrentPeriodEndsAtUtc` | `datetime2(3)` | | Yes | |
| `GraceEndsAtUtc` | `datetime2(3)` | | Yes | Required while `PastDue`. |
| `CancelAtPeriodEnd` | `bit` | | No, default `0` | |
| `EndedAtUtc` | `datetime2(3)` | | Yes | Required when `Cancelled` or `Expired`. |
| `PaymentProvider` | `nvarchar(30)` | | Yes | |
| `ExternalCustomerId` | `nvarchar(100)` | | Yes | Provider IDs only. **No card or bank details are ever stored here.** |
| `ExternalSubscriptionId` | `nvarchar(100)` | Unique when set | Yes | |
| `Notes` | `nvarchar(1000)` | | Yes | Staff notes. |
| `UpdatedByStaffId` | `uniqueidentifier` | **FK → StaffUsers.Id** | Yes | `NULL` when the payment provider changed it. |
| `RowVersion` | `rowversion` | | No | |

- *Database enforces:*
  - **One current licence per installation**: unique `(InstallationId) WHERE Status IN ('Trial', 'Active', 'PastDue', 'Suspended')`.
  - Unique `ExternalSubscriptionId WHERE ExternalSubscriptionId IS NOT NULL`.
  - `CHECK (Status <> 'Trial' OR TrialEndsAtUtc IS NOT NULL)`, `CHECK (Status <> 'PastDue' OR GraceEndsAtUtc IS NOT NULL)`, `CHECK (Status NOT IN ('Cancelled', 'Expired') OR EndedAtUtc IS NOT NULL)` and `CHECK ((Source = 'PaymentProvider') = (ExternalSubscriptionId IS NOT NULL))` (written as two checks in SQL Server).

### 35. LicenceEvents (`LicenceEvents`)

Append-only history of everything that happened to a licence, including payment-provider webhooks.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `bigint IDENTITY` | **PK** | No | |
| `InstallationId` | `uniqueidentifier` | **FK → Installations.Id** | No | |
| `OrganizationLicenceId` | `uniqueidentifier` | **FK → OrganizationLicences.Id** | Yes | |
| `EventType` | `nvarchar(60)` | | No | `TrialStarted`, `Activated`, `Renewed`, `PaymentFailed`, `GraceStarted`, `Suspended`, `PlanChanged`, `Cancelled`, `Expired`, `Reactivated`, `ManualPaymentRecorded`, `DeletionRequested`, `InstallationActivated`, `LicenceIssued`, `InstallationBlocked`, `InstallationRemoved` (its name, licence and account in the details), `RenewalRefused`, `SuspectedCopy`. |
| `Source` | `nvarchar(30)` | | No | `PaymentProvider` / `Staff` / `System`. |
| `ExternalEventId` | `nvarchar(100)` | Unique when set | Yes | The provider's event ID. A webhook delivered twice is recorded and applied once. |
| `ActorStaffId` | `uniqueidentifier` | **FK → StaffUsers.Id** | Yes | |
| `OccurredAtUtc` | `datetime2(3)` | | No | |
| `DetailsJson` | `nvarchar(max)` | | Yes | Amount, period and plan codes. Never card data. |

- *Database enforces:* unique `ExternalEventId WHERE ExternalEventId IS NOT NULL`. The licence server's app login can only insert and read.

### How statuses change

On the licence server, a cron job runs every hour, and the same check runs before every activation and renewal, so statuses change at the right moment:

| From | To | When |
|---|---|---|
| `Trial` | `Expired` | `TrialEndsAtUtc` passes without the licence being activated |
| `Active` | `PastDue` | `CurrentPeriodEndsAtUtc` passes without renewal; `GraceEndsAtUtc` = then + 14 days |
| `PastDue` | `Suspended` | `GraceEndsAtUtc` passes |
| `PastDue`, `Suspended` | `Active` (**same row**, new period dates) | Payment recorded, by staff for now, later by the payment provider |
| `Expired`, `Cancelled` | A **new** `Active` licence row | Payment recorded. The ended row stays as history. |

Each change writes its `LicenceEvents` row, and the next licence the club server collects carries the new dates. The club server works out the same changes from those dates by itself, every hour, so a trial ends or grace begins on time even between renewals. It queues each matching email once (`DedupKey`), and checks before sending that the reason still applies.


### Payments

- **Start simple:** `Source = Manual`. You send an invoice, and staff record the payment, which adds a `LicenceEvents` row.
- **Later, a payment provider:** use its hosted checkout page, so card details never touch your server. Call its REST API with `HttpClient` and receive its webhooks on an endpoint that verifies the signature with `System.Security.Cryptography`. This needs no third-party SDK, keeping the brief's first-party rule.
- **Webhooks are idempotent** through `ExternalEventId`. Status changes are applied in order of the provider's event time, not arrival time.
- **Sales tax/VAT:** either a "merchant of record" provider handles it for every country, or your accountant does. See **Open decisions**.
- **Only your staff** (`StaffUsers`) can create plans or change a licence by hand. Payments are recorded by staff, or by the **customer portal** for its own customers' servers, through the licence server's private API (`/portal/v1`: paid months, applied once by the order's ID, `Source = Portal`). Server admins see the server's plan and status on its admin pages, from the licence, and pay or buy time in the customer portal.

---

## The API

### Why apps use the API and never the database

| | App connects straight to SQL Server | App talks to the API (**decided**) |
|---|---|---|
| Database password | Inside every installed app, where anyone can extract it and read **every** club's data | Stays on the server |
| Rules (role, licence, results lock, plausibility) | Each app version enforces its own, and a modified app enforces none | Checked once, on the server, for every request |
| Changing the database | Breaks installed apps | Invisible to apps while the API version stays the same |
| Network | Database port open to the internet | Only HTTPS is exposed; the database is private |

### How the API handles incoming data

Every request is treated as untrusted, even from our own app, because anyone can call the API with their own tools.

1. **Who is calling comes from the sign-in token, never from the request.** The organisation and membership are looked up on the server. A club ID in the URL is checked against the caller's memberships, and IDs in the body are never trusted to say who someone is. Calls from linked servers sign in with a link login instead, and reach only `/links/v1` (see **Server links**).
2. **Permission is checked on every endpoint:** the role, the licence feature (`RequireFeature(...)`), whether the organisation is read-only, and whether the record belongs to the caller's organisation. The Public routes (`/api/v1/public`, GET only) ask one question instead: whether the caller may read Public at all (see **Public**, which lists them).
3. **Requests use their own data classes (DTOs), never the database entities.** A client can only send the fields that endpoint accepts. A racer can't slip in `Status = "Verified"` or someone else's `OwnerMembershipId`.
4. **Validate, don't repair.** Types, required fields, length limits that match the database, allowed codes, ranges (coordinates, dates), formats (ring number, currency code, email address) and maximum list sizes are all checked. Anything invalid is rejected with `400` and a plain-language message per field (ASP.NET Core `ProblemDetails`). Use the built-in validation: `AddValidation()` for Minimal APIs in .NET 10, or `[ApiController]` for controllers.
5. **Normalise before saving:** trim, collapse repeated spaces, Unicode NFC, upper-case ring numbers, lower-case email domains, and coordinates rounded to 6 decimals. Then the same value always looks the same, and duplicates are caught.
6. **Plain text only.** Text fields never accept HTML or markup, and control characters are removed (only line breaks are allowed, in notes). Text is stored as typed and **encoded when shown**: Razor does this automatically, and `MarkupString` is never used for it. If formatted text is ever needed, use a small allow-listed format, never raw HTML. The one such field is a bulletin post's words (owner's request, 12 Nov 2026): `RichText` cleans them to its allow-list of elements and looks-only CSS when saved, the app cleans them again, and both show them element by element, never as raw HTML (see **The bulletin board**; S-79). They hold no links: a post's links are a field of their own, each a checked web address.
7. **The database is reached only through EF Core with parameters.** No SQL is ever built from strings.
8. **Limits against abuse:**
   - Request body size limits (Kestrel `MaxRequestBodySize`).
   - The built-in ASP.NET Core rate limiter, per user and per IP, and stricter on sign-in: a signed-in request is counted per person (`RateLimits:PerPersonPerMinute`, 600), every other request per address (`RateLimits:PerAddressPerMinute`, 300), and one ceiling per address sits over both (`RateLimits:AddressCeilingPerMinute`, 3000). An IPv6 address is counted by its first 64 bits, which one home or phone holds. Links between servers are counted by address and by link (a link's own count by its user name and the address, since the name is read before it is checked); the bundled styles, scripts, fonts and logo are counted apart, per address (`RateLimits:StaticFilesPerAddressPerMinute`, 3000). Each limit is 1 or more: a 0 stops the program at start-up, naming the setting. Downloading a result from **Public** is held to 30 in any 10 minutes per person (`RateLimits:DownloadsPerTenMinutes`), since each download writes to the audit log; the next one is refused with "You have downloaded a lot of results in a short time. Wait a few minutes and try again."
   - A maximum page size on every list, and timeouts.
9. **Safe to retry.** Writes that may be repeated (offline sync, and payment webhooks once payments are added) are idempotent, through record IDs, `DedupKey`/`ExternalEventId`, or an `Idempotency-Key` header.
10. **Two people editing at once** get `409 Conflict` from the `rowversion` check, with a friendly "someone changed this, reload" message.
11. **Replies are DTOs too,** with only what the caller may see. Other members' email addresses and loft coordinates are never included; an owner appears by display name. Errors never contain stack traces or SQL, only a generic message and a correlation ID that staff can look up.
12. **Webhooks** (from the payment provider, once added) are accepted only with a valid signature, and processed once.
13. **Transport:** HTTPS only, with HSTS and TLS 1.2 or newer.
14. **Logs** are structured and carry a correlation ID. They never contain tokens, passwords (including SMTP passwords), email addresses or coordinates.

### API versions and app updates

- **URLs carry the version** (`/api/v1/...`). When a breaking change is needed, `/api/v2` is added and `v1` keeps running for **at least 6 months**, so updating the server never forces everyone to update the app the same day.
- **Every request says which app version sent it** (`X-PigeonRacers-App-Version`). `GET /api/meta` returns `minimumSupportedAppVersion` and `latestAppVersion`.
- **An app below the minimum** gets `426 Upgrade Required` with a clear message on **club** pages only: "Update PigeonRacers to keep using club features." The app's automatic update normally sorts this out first (see **App updates** in `PROJECT_BRIEF.md`).
- **The link API and the licence follow the same rule.** `/links/v1` keeps working for at least 6 months after a `/links/v2` appears, and a licence carries a format version that the club server's version understands (it reports its version on renewal).
- **Local features never depend on the server.** An out-of-date app still opens and edits the user's own loft data, as in `PigeonRacers_DB_Design_v2.md`.

## Changing the schema safely

The aim: adding features never breaks installed apps or existing data.

1. **Apps never touch the database.** The WPF and MAUI apps talk to a versioned API (`/api/v1/...`). The schema can change behind it as long as `v1` keeps answering the same way. Apps send their version, and the server publishes a `MinimumSupportedAppVersion` so very old apps get a friendly "please update" instead of errors.
2. **Add, don't change.** New tables and columns are added with defaults or as nullable, so existing rows and older code keep working.
3. **Renames and removals take three releases** (expand → migrate → contract):
   - Release 1 adds the new column and writes to both old and new.
   - A one-off job copies old data across.
   - Release 2 reads only the new column.
   - Release 3 drops the old one, once no supported app or API version uses it.
4. **Codes are strings with no database list.** A new status or kind is a new value the API accepts, with no migration. Apps must show unknown codes gracefully (as "Other" or the raw code) instead of crashing.
5. **New paid features are data** (`Features` + `PlanEntitlements` rows). The feature's own tables are added the normal, additive way.
6. **Organisation-specific rules go in `SettingsJson`** and are copied into `Races.RulesJson`. New rule types need no columns, and past races never change.
7. **Migrations are code-reviewed EF Core migrations in source control.** Production gets them from a migration bundle (`dotnet ef migrations bundle`) or an idempotent script (`dotnet ef migrations script --idempotent`), run by the deployment pipeline. They never run at app start-up, where several server instances could race each other. Take a restore point first, and test each migration against a copy of production-sized data.
8. **Never edit a migration that has run in production**, and never reuse a column for a new meaning. A release whose migration drops what older versions use (the contract step) is marked `"contract": true` in the server feed, because going back past it needs the backup taken before it.
   - An update from the portal runs the new version's bundle while the old version still serves, which the expand step makes safe. An older bundle never undoes newer migrations: it only applies the ones it is missing.
9. **Temporal tables keep history**, so a bad data fix can be seen and undone.
10. **The device databases follow their own rules** (see **Changing the schema safely** in `PigeonRacers_DB_Design_v2.md`). The device and server schemas only meet through the API, so changing one never forces a change in the other.

---

## Security

1. **Logins:** ASP.NET Core Identity with email confirmation and lockout.
   - **Two-step verification** with an authenticator app is required for ClubOfficials and server admins.
   - **Sessions** are capped at 30 days with **Remember me** and 12 hours without.
   - **Tokens:** access tokens last 15 minutes, and refresh tokens are rotated and stored only as hashes.

   See **Sign-in, two-step verification and sessions**.
2. **Least privilege:** three database logins, each with only what its job needs.
   - **The API's login** reads and writes data, but can't change the schema or pause system versioning.
   - **The migration login** changes the schema, and is used only by the deployment pipeline and by the command on the server machine that deletes an organisation at its request.
   - **The backup login** only backs the database up (`db_backupoperator`); it can't read or change the data.
   - Only that deletion command pauses system versioning, with the migration login, inside one transaction (see **What each licence status allows**). The API's and the backup logins can't. Personal data is never kept in a temporal table, so erasing a person never rewrites history.
   - `AuditLog` (and `LicenceEvents` on the licence server) are insert and read only.
3. **Isolation between organisations:** a query filter on `OrganizationId`, backed by row-level security, as described under Conventions. The Public pages are the stated exception: one class reads across clubs, read-only, under its own rules (see **Public**, S-94).
4. **Transport and storage:** TLS required for every connection, encryption at rest (on by default in Azure SQL; full-disk encryption such as BitLocker or LUKS on a self-hosted server), and backups (point-in-time restore on Azure, the scheduled backups in **Where the club server runs** elsewhere).
5. **Secrets:** checkout keys (`OfflineCheckouts.KeyProtected`), SMTP passwords (`SmtpSettings.PasswordProtected`), server-link passwords (`ServerLinkLogins.SecretProtected`) and the licence login (`InstallationLicence.InstallationSecretProtected`) are encrypted with ASP.NET Core Data Protection. Connection strings live in a secret store (Azure Key Vault, Docker secrets or protected environment variables), never in source control or an image.
6. **Personal data:** email addresses, names and loft locations.
   - **Erasure** anonymises `Users` (address included), `Memberships` (suspension reason included) and `MemberLofts` in place, and deletes the profile picture, the sessions and the sign-in secrets (authenticator key, recovery codes). These tables keep no history. Waiting emails to the person are skipped.
   - Race results stay, shown as "Former member". The temporal tables hold only Ids, so their history needs no change: personal data, including an outside owner's name and area on a host, is kept only in tables without history.
   - **How:** a server admin erases a person on request, with **Erase** beside them under **Server members** or **Club members**, or on their page, typing their email address to confirm in a popup. A club official's **Erase** asks a server admin instead (`PersonRequests`). A suspended member's account goes the same way when the notice runs out (see **Suspending a member**). It runs in one transaction, is written to `AuditLog`, and then travels to linked hosts (see **Security rules for links**). The person can't sign in again; an access token already issued can't add anything back in its last minutes.
   - Backups still hold the old data until they expire (30 days).
   - **A restore never brings an erased person back** (decided for William while he was away, 22 Dec 2026). Each erasure adds the person's id and the time, nothing else, to `dbo.Erasures` (no history, no row-level rule; the program may only read and add to it), inside its one transaction, with the id of every account merged into theirs (`dbo.AccountMoves` done to them, and what was merged into those, to the end of the chain; moves are never deleted), as a copy from before a merge holds that account alive (22 Dec 2026, batch S7b). The backup service reads it every 10 seconds (its login's role `pigeonracers_backup` may read that one table) and merges it into `erasures.txt` in the backup folder, beside the backups and outside the database, so the file only ever grows, also after an older backup is restored. After a restore, before anyone signs in, `admin erase-again --list -` (the maintenance profile, given `erasures.txt` on its standard input, so nothing is bound into the container: the maintenance service mounts no backups; `--list <file>` works too; a list of which no line was read is said, and ends with an error before the database is asked, as PowerShell runs the command even when it can't find the file; only lines in the list's own form count, at most 100 000 of them, any other is passed over and counted as unread, and no more than 200 characters of a line are ever held: 23 Dec 2026, batch S12p) first changes nothing: the list sits where others could write, so it names, to the console only, everyone the restored database holds and hasn't erased, what they are (server admin, official of a club, member of a club) and the date the list gives, and prints a short code over them (and over `--include-admins`, if given). Someone this database's own `dbo.Erasures` holds while not erased in it is set apart (an erasure and its row are one transaction, so the entry was put there by something other than an erasure, or they were erased after the backup was made): named apart with those words and left as they are, unless `--include-set-apart` is given, for someone known to have asked, which erases them too and is part of the code. With `--confirm <that code>` it erases them again (another list, other flags or another state of the database gives another code, and it refuses, showing the first run again), as no admin, writing `User.ErasedAgain` (with how: by erase-again, the code, and whether with `--include-admins`) and keeping the first date; a club's only official at the time of the backup goes too, but a server admin only with `--include-admins` as well (it says how many it left, and why). It ends by naming each club left without an official and, if no server admin is left, the `admin create` command; a confirmed run prints counts and club names only, can be run again safely, and ends with an error if anyone couldn't be erased. The migration that made the list filled it with the accounts erased so far, never one a merge closed (both carry a date; only an erasure's user name is `erased-<id>@erased.invalid`). An erasure in the last seconds before a machine is lost is in neither the newest backup nor the list. The list is kept as long as the backups are. **A known limit** (22 Dec 2026, decided for William while he was away, not built in this run): an erasure a linked home server asked for (`ForgetCopiesAsync`, clearing its member's name on this host's linked entries) isn't on the list, and the home server asks its hosts for 30 days only, so a host that restores a copy from before the request has the name back on those entries.
   - `OutboundEmails` never copies an address; it reads it from `Users` at send time.
7. **Payments:** no card data ever stored. Webhook signatures verified, events idempotent.
8. **Licences:** signed with a key that never leaves Key Vault, and checked against public keys built into the program (see **Signed licences**).
9. **Server links:** one login per direction, public data only, and every call from another server treated as untrusted (see **Security rules for links**).
10. **Logs and alerts:** the program logs one JSON line per event, with the request's trace ID (the same one an error reply shows), and never personal data. On Docker the logs stay on the host, five 10 MB files per container; on Azure they go to its monitoring. Every 5 minutes the program checks the last 15 minutes for spikes in failed sign-ins (50), server errors (10; never `/health/watch`'s own `attention`) and refused requests (100), and the last 2 days for emails that failed for good (3). A spike is logged as a warning and emailed to the server admins, at most once an hour (once a day for emails). The limits are settings (`Alerts:*`). The server watch (`ServerWatch`, made as the program starts; looked at by the alerts within its first minute and then every 5 minutes, before anything else, so a database that is down is seen at once; and by the bell; at most once a minute) raises four facts of its own: the newest backup is older than 3 times `Backups:ChangesMinutes` (60, the backup job's own number) and at least 90 minutes; a timed job has had no run finished for 3 of its periods, at least 10 minutes and at most 25 hours (`JobWatch`, told by the jobs' one loop); the database is at 80% of a known limit (the Database page's own measure); and what the backup job says is failing now, keeping the list of erasures or the copy off the machine (`backup-problems.txt` beside the backups, written by the job alone: a line a step, `<step>|<since, UTC>|<code>`, the code a word from the job's own fixed set and the sentence the program's own for it (a code it doesn't know: the step's general sentence), so no words from the file are shown, mailed or logged; read only as a regular file of at most 4 KB, never empty, its first 5 lines, each of exactly that form, one read at a time and given up after 2 seconds (whoever asks meanwhile gets the last answer; a read still under way after five minutes will never end, and is said as the item that follows), and anything else under its name (a folder, a link, a pipe or an empty file) raised as its own item, "The backup job's report can't be read", once it has lasted five minutes (23 Dec 2026, batch S12p); the job writes it again whenever it isn't what the job would write, and takes away anything else under its name; its key the step and its since, so it is told once while it lasts, and only once it has lasted five minutes by that since, a since after now at once (a database restarted for an update fails a step for some seconds); 22 Dec 2026, batch S7b). Each is emailed to the server admins once a day while it lasts, shown under the bell as a serious line linking to the page that shows it, and makes `/health/watch` say `attention`. A firing of the alert job that can't open the database (for the job's lock) is itself a look that found it down; a look kept from a time after now (a clock set back) is never fresh, a kept look serves only its own kind of asker (the alert job's only the alert job, a page's only pages; 23 Dec 2026, batch S12p), and a job's time after now counts from now; a backup named for a time after now (a minute's grace) is not the newest; and only a wait of the alert job 3 minutes or more longer than it asked, on the wall clock, is taken for the computer having slept, when each job and the backup get their full time again: never the gap between two looks, which stretches when a look hangs on a sick database, nor a look from the bell (22 Dec 2026, batch S7b). Every failing job is named, with since when, in the bell's one line and in the email; for jobs, one email a look names them all and goes only when it names a job not yet told that day, so a meltdown is one email and a later failure one more. **Settings**, **System info**, **Health** shows a server admin the same at a glance, one row each: the database, email, licence, picture storage and server links; the **last backup** (the newest nightly one, as **Backup** shows it, and the watch's own "No new backup" look, never worked out again); the **free space** where the backups are written (free and total, *Low* under 10 % or under 2 GB, whichever comes first; a disk it can't read says so); the **certificate** the server answers with (the last day of the file Kestrel is given, on Docker `/run/secrets/https_cert`, read at most once an hour; *Ends soon* 30 days before; given none, the proxy in front holds it); and the **clock** against the licence server's (the `Date` of the answers to the licence calls the server already makes; over 60 seconds ahead or behind needs seeing to, as a two-step code stops being accepted not far beyond that; no answer in the last two days reads *Not measured yet*, never a guess). None makes a call to the network or to SQL of its own. Under them, **Tools** links to **Send a test email**, **Export the logs** and **Back up now**, each on its own page with its own check and audit line (22 Dec 2026, batch S10). Every warning, error and crash is also kept in `ErrorLog` (table 38) for 90 days, found on the portal's **Error log** page by the reference the person was shown. A fault on a portal page shows the portal's own error page with that reference, also while the database is away. Every try at signing in is kept in `SignInLog` (table 39) for 90 days.

---

## Open decisions

**Decided on 4 November 2026:**
- **SkiaSharp for profile pictures,** as an approved exception to the first-party rule (see **Profile pictures**).
- **Picture storage:** the database by default, or Azure Blob Storage chosen by a server admin (`PictureStorage`).
- **The public web board** is offered, off for every club until its officials turn it on.

**Decided on 3 November 2026:**
- **QR code for authenticator setup:** QRCoder, a small MIT-licensed library, as a documented exception to the first-party rule. The key is still shown as text too.
- **A temporary PHP test licence server** at `pigeonracers.createdbywilliam.co.za` until the real licence server is built (see **The licence server**).

**Decided on 2 November 2026:**
- Prices are 0 for now.
- The trial lasts 7 days.
- A missed payment gets 14 days' grace, with reminders by **email only**. The email goes over standard SMTP, using settings an administrator enters, and is always encrypted and signed in (WhatsApp dropped).
- **One licence per server** covers every club on it, and licence emails go to server admins only.
- After a server stops paying, its clubs' data is **kept for ever** and stays visible read-only. Races already under way finish within 7 days, and paying again restores full use.
- **Clubs may host their own server**, on Azure, Windows or Linux with Docker. Every server runs on a signed licence that renews every 14 days and lasts 30, then gives 14 days' grace, then turns read-only until renewed.
- **SQL Server 2025 Express** is the database for low-cost hosting. PostgreSQL and SQLite were considered and not chosen.
- **Joining needs approval,** clubs can create racers who claim their profile later, and each profile belongs to its person once claimed.
- **Boards are members-only** until a club's officials opt in to linked servers or the public web page.
- **Servers link as equals,** with one login per direction. Only the bird and the race are copied, outside entries are approved by hand, and the host owns the result.

**Still open:**

1. **Prices and plan tiers.** Plans differ only by price, billing period and optional feature flags, because there are no member or race limits. Setting a price means new plan rows; no table changes.
2. **A free tier for very small servers,** for example one small club. It would be just a plan row.
3. **Payment provider and sales tax/VAT**, deliberately chosen last (merchant-of-record provider or own accounting).
4. **Better email options, if needed later:** an email service's HTTPS API, and "Sign in with Microsoft" for Microsoft mailboxes, which refuse plain SMTP passwords.
5. **Other federation rules.** Night hours (`Races.RulesJson`) and how coefficients are shown (`coefficientPer`) are settled; other `SettingsJson` keys, such as velocity limits, need writing down once real federation rule books are collected. Some federations add rules on top of night hours, such as the Dutch extra flight time for birds clocked in the night; those aren't built.
6. **How long temporal history is kept** (suggestion: results history for ever, licence history 7 years for accounting).
7. **Members' clocks.** Some federations want each member's ETS clock (model and serial number) registered with the club. If so, add a `MemberClocks` table linked to the same clock catalogue the app uses.
8. **Arrival times for outside entries.** The design lets a hosting club accept times forwarded from the bird's home server and check them against the clock's print-out. Some federations may insist that their own official reads the clock; that would need a way to send the clock's data.
9. **Entry fees in the system.** For now officials approve outside entries once the fee has been paid outside the system. Recording or taking fees would come with the payment provider.
10. **If your licence server ever closed for good,** self-hosted servers would become read-only. A written promise to release a final version without licence checks in that case would reassure clubs that host their own.
11. **Very small hosting.** SQL Server needs about 2 GB of memory on x86-64. If a real customer can't provide that, the choice is PostgreSQL (breaking the first-party rule) or your hosted service.

---

## Change log

Newest first.

### 2026-12-26 — The licence server's staff: admins, removal, blocked addresses (owner's request)
- `StaffUsers` has `Role` and `RemovedAtUtc` (and names `TemporaryPasswordUntilUtc`, there since 22 Dec 2026); new `BlockedAddresses`; an installation can be removed, recorded as `InstallationRemoved`. The rules are in `PigeonRacers_Domain_Plan.md`, **The licence server**.

### 2026-12-23 — The last findings, the program's half (23 Dec 2026, decided for William while he was away; batch S12p)
- **Emailed codes** (S-08, S-12): a sign-up's or a forgotten password's code counts only within 15 minutes of an email of its kind, and at most five such emails go to an account in a day (**Inviting a racer**, step 4); claiming a profile a club kept emails the address (step 4).
- **The watch** (S-43): the backup job's report is read one at a time, given up after 2 seconds, and something under its name that isn't a plain file with lines in it is its own item; a kept look serves only its own kind of asker. **erase-again** (S-39) counts only the list's own lines towards its 100 000 and never holds more than 200 characters of a line (Security 6).
- **After two reviewers read that batch** (the coordinator, 23 Dec 2026; S-43, S-21): a read of the backup job's report still under way after five minutes is said as "The backup job's report can't be read", whose words now end with restarting the server, since moving the thing away does not end a read that hangs (Security 10); saving an arrival, a withdrawal or a basketing made on a later page of a race's entries goes back to that page.

### 2026-12-22 — The last fixes, second half (decided for William while he was away; batch S9b)
- **The backup job tells the watch a code word** (`backup-problems.txt`), and the program holds each sentence; the job writes the file again whenever it isn't what it would write, and anything under one of its names that isn't a plain file is taken away (backup-problems.txt) or refused (erasures.txt), a pipe included (S-07, S-43).
- **The take-back at confirm-email** (S-08, S-12) is one transaction with the confirmation, and emails the address; every refusal of an emailed code ends "after several wrong tries, wait 15 minutes first".
- **Smaller:** a listed proxy that is the server's own gateway is warned of at start-up (S-21); a contact save without the Find a club tick keeps the club's choice, the take-back form takes exactly one name, and the sign-in log keeps no control characters (S-22, S-94); a long race's entries and a standing's places come a page at a time like a result's (S-34).
- **The watch, small** (S-43): what the backup job tells is raised once it has lasted five minutes (a since after now at once); "no new backup" counts from now, never from a program start after it, once the clock is set back; a look the alert job itself makes never names the alert job.

### 2026-12-22 — The last fixes (decided for William while he was away; batch S9a)
- **erase-again's set apart** (Security 6, a restore; S-39): someone the database's own list held while not erased in it may have been erased after the backup was made, so they are named with what is known and erased with `--include-set-apart`, which is part of the code. A list of which no line was read ends with an error that says so, never "Nobody to erase again".
- **Whoever proves the address chooses the password** only on an account nobody ever used (never signed in, no two-step); any other needs its own password with the code (S-08, S-10, S-12). The portal asks for the address before two-step set-up, with "Confirm your email address first".
- **Race days and what ends or moves them** (S-34): an official's hand-over and an account move's approval hold the person's race-day rows first, as a sync holds its own, so a sync saving meanwhile finishes first and neither is ended by a deadlock; the approval asks the move's status again under a lock first, so a move cancelled meanwhile stays cancelled.
- **A clock variation comes off** for whoever the list shows it to (the organiser, or the club that entered a bird of that member), whatever became of the entry; setting one still needs a bird racing (S-21).

### 2026-12-22 — A long result, pictures downloaded once, System info's health (William's to-do list, sections 3 and 10; decided for William while he was away; batch S10)
- **A result over 1,000 lines** prints whole (the print page reads every page, and shows the day the result was published) and is paged on the race, records, member and public board pages (**Previous page**, **Show more birds**; a page past the end is the last one), never cut off silently (S-21).
- **Pictures:** a logo asked for with `?v=` its hash, and a bulletin picture by its id, are kept a year by the person's own browser (`private, max-age=31536000, immutable`); the server still checks every request (**Club logos**, table 54; S-60, S-79). A club card's logo and a post's pictures in its edit form load when near the screen; the list view's logos don't, as they are also the cards' printed list.
- **System info, Health:** the last backup, the free space where backups are written, the certificate's last day and the clock against the licence server's, with **Tools** linking to three pages (Security 10; S-07, S-10, S-43). **The test email** is in the audit log (`Email.Tested`, table 20).
- **Numbers on the portal** read as the app's (the design system's **Numbers**): `1 402.317`, a space that never breaks between thousands, in one server format (`PageNumbers`); files, API and link replies stay invariant with no grouping.

### 2026-12-22 — What was decided on 21 Dec and not yet built (21 Dec 2026, decided for William while he was away; batch S8)
- **Public:** a club can keep itself out of **Find a club** (**List this club under Find a club**, Contact and hours; `publicListed`, no migration; S-94). A server that is read-only still lets a club's officials take back what it shares (**What each licence status allows**; S-37, S-94).
- **Names:** `dbo.GetDisplayNames` returns a third column, the short name for the club's public web page (migration `ShortNames`; S-64, S-74).

### 2026-12-22 — After the reviews of batch S6c (decided for William while he was away; batch S6c)
- **Accounts:** whoever proves an address chooses its password; the first sign-up's sign-ins and two-step go; confirming by the app serves only an open account with no platform role, and the portal's reset link never takes two-step away (**Inviting a racer**, 4; S-08, S-12, S-61). A cancelled account move stays cancelled, and three moves a day at most (**Moving an account**; S-12). Erase-again's confirm code is 16 characters (S-39).
- **A race's changes:** a checkout and a place in a race's wait only for a club taking part; a clock variation asks again under the lock; a sync holds its checkout until it commits (**Where the club server runs**, Row versions; S-21, S-34).
- **Logs:** a race's unknown night-hours zone is named once per race a start, with its club, the zone and the way out (S-43).
- **The address the server sees:** `REVERSE_PROXY` lists the proxy's one address, never a range; a range holding the server's own gateway is warned of once a start, and so is the gateway's own address listed, in words that say when that is right (`docker\README.md`; S-21).

### 2026-12-22 — After the reviews of batch S7 (decided for William while he was away; batch S7b)
- **Security 6, a restore:** `admin erase-again` names everyone it would erase (to the console only), what they are and the list's date, and erases only with `--confirm <the code it printed>`, a short hash over them and the flags, so nobody confirms unseen and a list changed between the two runs is refused; someone this database's own list holds while never erased is named apart and never erased; each erasure made again is audited with how (the code, `--include-admins`). It reads the list on its standard input (`--list -`), so the README's step binds no file. An erasure lists every account merged into the person's, to the end of the chain (S-04, S-39). This replaces S2b's "counted, not named".
- **Backups:** the list of erasures takes only lines of its own form (sqlcmd's messages go to the log alone, its first line only); a folder named `erasures.txt` is refused and said; the copy off the machine is made only with room for it twice over on the database's disk; what was last sent is kept as a hash, not the list (`docker\README.md`; S-07, S-39).
- **Logs and alerts:** the backup job tells the watch what fails (keeping the list of erasures, the copy off the machine) in `backup-problems.txt` beside the backups, shown as text under the bell, emailed and at `/health/watch` like the other three; the watch learns of every firing of the alert job, also one that couldn't reach the database; a sleep is read from the alert job's own wait, never from the gap between looks; a time after now is never fresh; a backup named for later is not the newest; the day's job email takes the number after the highest used (S-43).

### 2026-12-22 — After the review of batch S6b (decided for William while he was away)
- **A race's changes:** who may change a race is checked before its lock, so another club never waits or holds one of its 8 places; a device's sync reads its checkout again under the lock; the race close and lost time go in the order they were due, and their wait ends when the program stops (**Where the club server runs**, Row versions; S-21, S-34, S-43).
- **Accounts:** a move's code and a new sign-up's email code are counted before they are checked, like every other code; two-step verification starts from a sign-in of the last 15 minutes and is confirmed from one of the last 30 (**Signing in**; **Moving an account**; S-08, S-10, S-12).
- **A race's own night-hours zone this server doesn't know:** refused, naming the way out that works (save the race's night hours again on its page, or take them off; a club's own zone still names Settings, General), answered 400 on the portal too, and never logged or counted as a server error (S-15, S-43).
- **The address the server sees:** `HTTPS_BIND` publishes the port on one address; a proxy in `REVERSE_PROXY` is safe only when nothing else reaches the published port, and the gateway warning no longer suggests listing anything (`docker\README.md`; S-21).

### 2026-12-22 — After the review of batch S2b (decided for William while he was away)
- **Security 6, a restore:** `admin erase-again` first only says who would go, naming the server admins and officials among them; `--confirm` erases, a server admin only with `--include-admins`; it is given `erasures.txt` alone for its run (the maintenance service mounts no backups). The migration's first list holds only the erased, never an account a merge closed, and lets the backup job's user read the list after an update from the portal. A known limit: an erasure a linked home server asked for isn't on the list (S-04, S-39).
- **Backups:** the folder off the machine is the less trusted side: each file is made in the job's own folder and moved into place, only the job's own exact names are removed there, the list of erasures goes encrypted, and the checksum step of the way back is not optional. The restore test restores only the backup job's own names and drops its copy however it ends; a copy cut short leaves no `.partial` (S-07, S-43).
- **Logs and alerts:** `/health/watch`'s answers are never counted as server errors; the watch starts with the program, looks within its first minute and before the alert job's own query; after the computer slept nothing is "stopped" or "old" for that alone; every failing job is named, and a new one the same day is emailed (S-13, S-43, S-57).

### 2026-12-22 — After the review of batch S6 (decided for William while he was away)
- **A race's changes:** every change takes the race's lock before it reads the race, at most 8 people wait for one race, the race close and lost time go race by race and wait for a race 5 minutes past its time, and the lock always goes back (**Where the club server runs**, Row versions; S-21, S-24, S-34, S-43).
- **Accounts:** wrong tries are counted before the secret is checked (5 at most at once); two-step verification is turned on only from a sign-in of the last 15 minutes, and the owner is emailed (**Signing in**; S-10, S-12).
- **Emails:** a fault about one email is a try for it, and the run goes on (**Email**, Retries; S-31, S-43).
- **A club's time zone this server doesn't know:** shown times use UTC and it is logged; a time or a speed that would be stored is refused, naming the club's Settings, General (S-15, S-43).
- **Limits:** a link's own count goes by its name and address; one warning a start when requests come from the server's own network gateway that isn't a listed proxy, with how to check and the ways out in `docker\README.md`, The address the server sees (**Security rules**, 8; S-21).

### 2026-12-22 — An erased person stays erased after a restore (decided for William while he was away)
- **Security 6:** `dbo.Erasures` (an id and a time), copied by the backup service to `erasures.txt` beside the backups, and `admin erase-again`, a step of the restore straight after it (checklist items S-04, S-39).

### 2026-12-22 — Backups that are proved (decided for William while he was away)
- **Backups without SQL Server Agent:** every copy in the backup folder is compared with what it copied; the monthly restore test restores those copies, not SQL Server's own files; an optional encrypted copy off the machine (`compose.offsite.yaml`) (checklist item S-07).

### 2026-12-22 — The server tells its owner (decided for William while he was away)
- **Security 10, Logs and alerts:** the server watch raises an old backup, a timed job that stops finishing and a nearly full database, by email once a day each, under the bell and at the new anonymous `/health/watch` (`ok` or `attention`, nothing more); `/health` is unchanged (checklist items S-13, S-43, S-57).

### 2026-12-22 — After the review of batches S1 to S4 (decided for William while he was away)
- **A busy race says so:** a change that waits more than 20 seconds for the race's lock is answered "try again in a moment" (409), not a server error; the timed closing of races skips a busy race until its next run (**Where the club server runs**).
- **Wrong tries count:** the current password when changing it, the code that switches two-step verification on in the app, and the portal's email-confirm code count towards the same lockout as a wrong password at sign-in (5 tries, 15 minutes); the two app calls also take the sign-in limit per address (S-12).
- **Limits:** an IPv6 address is counted by its first 64 bits (S-21); the bundled files have their own limit per address (3000 a minute, `RateLimits:StaticFilesPerAddressPerMinute`); a limit or the migration time-out set to 0 stops the program at start-up with one line naming the setting.

### 2026-12-22 — List or Cards on the portal (decided for William while he was away; the product decider's I/1 to I/5)
- **Clubs** keeps **Cards** as what it opens with and calls its blocks Cards; its list is the shared folding table with each row's **Open**. **Public, Find a club** gets the same switch with **List** first and opens as the list; a card shows what its row shows and no more (S-94). Both switches read **List** then **Cards**, keep the choice in the address, and print as the list (**A club's pages**; **Public: Find a club**).

### 2026-12-22 — Fair request limits, one copy, row versions (decided for William while he was away)
- **Request limits:** a signed-in request is counted per person (600 a minute), every other request per address (300, as before), under one ceiling per address (3000); the bundled files are not counted (**Security rules**, 8; Suggestions C4; S-21).
- **Result downloads:** 30 in any 10 minutes per person on the portal's Public download (Suggestions F13; S-21).
- 21 Dec 2026: one copy of the program per database; several copies behind a load balancer are no longer promised (decided for William while he was away; Suggestions C6). Should a second copy be pointed at the same database by mistake, each timed job takes a lock in the database before it runs, so only one copy runs it at a time (S-06).
- **Row versions:** turned on by the migration `RowVersions`, with the race's lock for ranking and a locking read for standings (**Where the club server runs**; Suggestions F14).

### 2026-12-20 — Public: what the clubs share with everyone signed in (owner's request)
- **Public** is one read-only entry on the portal (after the Members group, for everyone signed in) and in the app's Club group, with four tabs: Races, Results, Find a club and Bulletin board (**Public**). Server admins, club officials and active members of an active club read it; one method checks that on every request (`PublicService.MayReadAsync`). Decided by the product and architecture deciders at the owner's request.
- **Two ticks, both off until a club's officials choose, set on the portal:** a post's **Also show under Public** (new column `BulletinPosts.ToWholeServer`, migration `BulletinPostsToWholeServer`, expand only; posts already there stay off), and a club's **Show the email, phone and website under Public** (`SettingsJson` key `publicContact`).
- **The API** gains `/api/v1/public/...` (races, results, a result, clubs, bulletin), GET only. One class, `PublicService`, holds every rule and reads in a platform scope, so its rules and tests are the guard there, not row-level security (S-94; S-93 lists the portal's `/public` addresses).
- **Past results** are paged in SQL, 50 races to a page, for a club's Past results and Public's Results alike. Before, every published sheet on the server was loaded on each call. A search under 2 characters counts as none.
- **A result can be exported** under Public (CSV or JSON), every line, audited on the portal as `Server.ListExported`. Nothing else under Public is exported.
- **Words put right:** "Results can be seen by" offers "Signed-in members of this server" and "Anyone (public)"; the portal's help still said "members of the clubs that may enter", which the owner's decision of 18 November 2026 replaced. **Board and results**, and a race's **Who can enter**, say what also shows under Public.
- **After the reviews (21 Dec 2026):**
  - A club in the Bin shows nothing under Public or Past results, its published results included, until it is restored. A disabled or erased account reads nothing.
  - Every reply under `/api/v1/public` is `no-store`. The Bulletin board's search reads the 500 newest shared posts and stops.
  - A result's file is every line of one published version (up to 10,000, saying so when it was cut) or isn't made. Its figures, units and coefficient scale are those of the reader's own club on this server, as Past results shows them.
  - "Waiting for results" finds a race that is `Provisional` or `Final`. On the portal, "Show more birds" is offered only while there are more, Races and the Bulletin board name the server's time zone, and an address value that can't be read is never a server error.
  - **A CSV cell** (S-68) is kept from running as a formula on computers whose list separator is `;` too: the apostrophe also goes before `=`, `+`, `-` or `@` straight after a `;`, a tab, a line break or a quote, and only a negative figure goes without it; the wide (full-width) forms of the four signs count as the signs. Every CSV the portal writes, as the app's.
  - **A result's file** gives each figure to the decimals its page shows, the coefficient rounded as the page rounds it (a half goes up, so first of 800 is 0.13 per 100 on the page and in the file; the file gave 0.12). On the portal an address past a result's end shows its last page, where it showed an empty table.
  - **A linked server reads a result only through the club that organised it** (S-53). The address of one result took any club whose board is open to linked servers and gave the organiser's result of a race that club merely sees (open to every club, or its federation's), when the race's results were set to anyone; the board never listed such a race, so its ids were not given out. The named club must now be the race's organiser.
  - **A result's lines are read for their own race.** The check of one request's work found a page of a 1,000-bird result reading 98,000 database pages, in a club's pages and under Public alike: SQL Server walked every entry the reader may see on the server. Naming the race in that one statement brought it to about 11,800, and it no longer grows with the server's history.
  - **Find a club on a phone** shows each club's address to join and its copy button in the club's own cell, where the address column has folded away.
- **Kept for the owner:** the questions about Public are in the brief's **Open decisions**.

### 2026-12-20 — The three indexes SQL Server asked for (owner's request)
- Under the load test of 20 December (`checked\2026-12-20.txt`) SQL Server asked for three indexes. Migration `PerformanceIndexes`, expand only:
  - **`RegisteredPigeons (OrganizationId, Status)`**, new: the count of birds waiting to be checked is in every club page's menu, and without the index one kept plan served every club, reading 59 pages for one club and 4,044 for another.
  - **`RaceEntries (OwnerMembershipId, RaceId)`** now carries `RingNumber` and `Status`, and **`StandingLines (StandingId, Position)`** carries what a line shows. Both are rebuilt in place (`DROP_EXISTING`), so the table is never without them. One index answers both of the shapes SQL Server asked for on race entries, so no second one is kept up on every clocking.
- **A standing's page** reads each listed bird's ring number and owner from its entries in the standing's own races, where it read every race the bird ever flew (17,521 rows for a page of 50 under load).

### 2026-12-20 — Requests at once on the licence server, and one renewal at a time (owner's request)
- **Two renewals sent at once are one renewal** (S-65): the replaced login worked at any moment until the newest login was used, so twenty renewals at once all succeeded. In the minute after a renewal it is now answered `409` with nothing changed, so the second can't make the first one's new login useless. After that minute it still works until the server first uses a newer login, so an answer that never arrived can't lock a real server out, and each renewal with it is recorded and shown to staff under Needs attention.
- **The club server sends one renewal at a time** (`LicenceGate`): the hourly job and **Renew** by hand, or two people pressing Renew, each read the row again and use the login then current.
- **One free trial key per customer portal account is kept by the licence database itself:** a new column `trial_account_id` on `installations`, the account again on its trial key's row only, unique (the licence server's migration `005-trial-account.sql`, expand only, rows already there filled first). Twenty requests at once make one key and nineteen plain refusals; a transaction the database undid to break a deadlock is run again.

### 2026-12-08 — The research checked against the code (decided by the advisor at William's request)
- **Average velocity** in standings and a bird's history: the total distance over the total flying time, never the mean of the velocities (RPRA Rule 185; Research R-40). The standings statement works it out so.
- **Coefficient per 1,000** is the FCI's; the RPRA's rule book has none (Research R-42).
- The portal says **liberation point** for a station (a fancier's feedback on the app); table and column names are unchanged.

### 2026-11-19 — Members on the portal (owner's decisions)
- **Members sign in to the portal**, always with two-step verification, which they set up there after the right password; in the app it stays their choice (S-10). Only an active membership of an active club lets them in.
- **They see their own clubs as the app shows them**, in the app's members' order, and make the small answers there (meetings, training bookings, what they're told about); entering races, paying, registering birds, joining and agreeing to terms stay in the app. An official or admin who is a plain member of another club sees it the same way (**A member's own pages on the portal**, S-93).
- **The portal's remembered browser** lasts 30 days for everyone, and its forgotten-password link reaches members. No change to any table.

### 2026-11-17 — Two-step verification for officials in the app too (owner's decision)
- **Sign-in:** a club official without two-step verification is refused in the app as on the portal (they set it up on the portal); a Remember me sign-in of an official or admin without it isn't renewed; making someone an official without it ends their sign-ins. Before, the app let an official without it sign in as a member (their officials' work was already refused). No table or column changes.

### 2026-11-17 — Links to Google's pages for the Maps key (owner's request)
- **Settings → Connections → Google Maps:** **How to make the key** links each step to Google's own page (see **58. MapsSettings**). No table or column changes. A plain guide to this server's backups, its Settings tabs and the app's connection is in `..\PigeonRacers_Club_Server_Backups_Settings_and_App.md` (a reference; this design decides).

### 2026-11-16 — Exports past 10,000 rows, and restoring step by step (owner's decisions on the app's export review)
- **Export:** a list longer than one file holds says "the first 10,000 of N" in its popup (see **Export**). Not released: the server stays at 1.0.2 until the owner says.
- **Backups:** `docker\README.md` has the real restore as numbered steps, followed once on a throwaway stack. No table or column changes.

### 2026-11-16 — Training flights (training design; the advisor's choices at the owner's request; server 1.0.2)
- **Tables 60 and 61:** `TrainingFlights` and `TrainingBaskets`, in one migration (`TrainingFlights`) that only creates them, with row-level security. A club's menu gains **Training** after Races; the recycle bin's meetings tab holds cancelled training flights; **Who can do what** gains three rows; the API gains the training calls. The club's export and **Download my data** include them. Checklist S-91 and S-92.

### 2026-11-15 — The customer portal sells keys and time (owner's decisions)
- **The licence server** gains a private API for portal.pigeonracers.org (`/portal/v1`: make a server and its key, list an account's servers, a new key, rename, add paid months once per order) and four columns on `Installations` (`portal_account_id`, `trial_key`, `prepaid_months`, `trial_address_hash`, expand only); `LicenceEvents.Source` may be `Portal`. A portal key's server gets one trial per internet address, and months bought before activation follow its trial. Statuses take every due step at once. See `PigeonRacers_Customer_Portal_Design.md`.

### 2026-11-14 — Google's map on a station's form, and Invite members (owner's requests and answers)
- **Settings → Connections → Google Maps:** new table 58 `MapsSettings` (migration `MapsKey`, expand only); Google's script and its header on map pages only (owner's answer; checklist S-84); stations only (owner's answer).
- **Invite members** on a club's Members: new table 59 `ClubInvitations` (migration `ClubInvitations`, expand only), under the club's row-level security (checklist S-85).

### 2026-11-14 — General settings, hourly backups, hours and dates, and View (owner's requests and answers)
- **Settings → General** (a tab after Licence): the units and money, the server's time zone and the Bin's days for the whole server; new table 57 `ServerSettings` (migration `GeneralSettings`, expand only). The Bin's 60 days and `Server:TimeZone` become its defaults.
- **A club's Settings:** a **General** tab (units, each the server's until chosen, currency, time zone), split from **The club**; the coefficient moved there from **Board and results**. New `SettingsJson` keys `distanceUnit` and `velocityUnit`; an unset `coefficientPer` is now the server's, not always 100. A new club's form starts on the server's currency and time zone.
- **Backups:** every hour a differential instead of a log backup every 15 minutes, the simple recovery model instead of full, and the newest 10 of each kind kept instead of 30 days (owner's answer: differentials, so each one restores with its nightly backup alone). The restore test restores the newest full backup and the newest differential on it.
- **Opening hours:** a **Closed** button on each day. **Special dates:** a tick, Edit and the bin on each, and the ticked ones removed together. **View** beside a policy's or rules' Save, and the app shows their formatting.
- **On a phone** a page's tabs are a dropdown (sub-tabs stay a row of boxes); the country, currency and time zone boxes are the app's own (type, or the arrow for every one).

### 2026-11-14 — Settings regrouped, the server's own Variables, and full-width pages on a phone (owner's requests and answers)
- **Settings' tabs:** Licence, **Notifications** (Emails, Reminder emails), **Connections** (Server links, Storage, **Database**: read-only, see **Where the club server runs**), Backup, **Variables**, Default club settings, System info. A tab with parts shows them as sub-tabs; every old address still opens its page.
- **Variables:** the whole server's colours, strains and eye colours, on top of each club's (owner's answer), reaching the app through each club's existing reply. New table 56 `ServerAttributeOptions`; migration `ServerVariables`, expand only.
- **On a phone** a club's pages use the whole width, and tabs stack three to a row instead of scrolling (the shared `parts.css`). No change to any other table.

### 2026-11-13 — Settings and a club's Settings in tabs, default hours and dates, formatted documents, and a Backup tab (owner's requests and answers)
- **Settings:** **Club documents** is **Default club settings** (its old address still opens it), with sub-tabs **Hours and dates**, **Policy** and **Rules**; **System info** has sub-tabs **Health**, **Build and system** and **Sample data**; a new **Backup** tab (see **Where the club server runs**; owner's answers: the automatic backups stay, with the newest 10 Back up now copies on top, and no Restore button).
- **A club's Settings:** tabs The club, Logo, Board and results, **About the club** (moved there for those who run the club, its parts as sub-tabs; a union's officials keep it in the menu) and, for a server admin, **Tools** with **Move to the Bin** (see **A club's pages**).
- **New clubs start with the server's default hours and special dates** (built-in until saved: weekday hours and the public holidays kept in most countries). New: `StandardDocuments.HoursJson`, `HoursNote`, `HoursSavedAtUtc`, `DatesSavedAtUtc`, and table 55 `StandardSpecialDates`.
- **The policy and rules are written in the bulletin's editor:** new `PolicyHtml`/`RulesHtml` on `ClubInformation` and `StandardDocuments`, and `ConsentVersions.PolicyHtml`, beside the plain words; the words decide a version, never the formatting (see **Policy and rules**). Migrations `ClubDefaults` and `RichDocuments`, expand only. Checklist: S-76 rewritten, S-83 added.

### 2026-11-13 — The portal in the app's style, its search, and Clubs as blocks (owner's requests)
- **Lists' filters** as the app's Bird Data: always shown in a card, applied as they change (a script; **Show** without it), the search box with its glass, **Clear filters** as a link.
- **Clubs:** blocks like the app's My clubs (logo or initials, kind, members, what it belongs to, **Open**) by default, or **List**, the table.
- **The top bar:** a search of the clubs, members, birds (by ring, with or without its spaces and dashes) and races the person can open, each found only as its own page finds it: an official's clubs one at a time, held to that club by the row-level security; a regional union's member clubs by name only, never by email address, with no birds or races (S-15, S-70, S-74). The licence shows there only with a warning (to server admins) or when nothing can be changed (to everyone).
- **The logs:** the count, Refresh, Export and Delete, and the ticked line, at the top of the list, as in the app's Logs.
- **The account menu:** name, email address and role over Your account, Help and Signed-in devices, then a line and **Sign out**. No change to any table.

### 2026-11-13 — The licence server's tables on MySQL and MariaDB alike
- **In MySQL:** one current licence per installation is kept by a `current_installation_id` column with a check and a unique index, so the same tables work on MySQL 8 and MariaDB (found while moving the licence server to PHP 8.5, the owner's decision). The rule itself is unchanged.

### 2026-11-13 — Updates from the portal, and the licence server on cPanel (owner's decisions)
- **Updates:** a server on Docker updates from **Settings**, **System info**: the signed feed on `downloads.pigeonracers.org`, a backup, the new version's migrations run by the `updater` service, then a restart; a failed start goes back to the previous version. The server now also reads that feed (`PigeonRacers_Domain_Plan.md`).
- **The licence server** is plain PHP with MySQL on cPanel (types mapped under **The licence server**), staff sign in with a password and an authenticator code, statuses change by an hourly cron job, and the key is a file for now (S-50 open).

### 2026-11-12 — A bird handed over is retired by its owner (owner's decision)
- **Changes, transfers and losses:** an owner may retire their bird as `Transferred` as well as `Died` or `Lost`; their app does it in every club when the bird is sold, given or traded, and the new owner registers it again. An official may still move a same-club sale instead. No change to any table.

### 2026-11-12 — Club logos asked about by their ETag (owner's request)
- **Club logos:** the app keeps them and asks with their ETag; an unchanged logo is answered 304 from its hash, without reading the picture (see **Club logos**, Asked again). No change to any table.

### 2026-11-12 — A post's CSS and its Links (owner's requests)
- **The bulletin board:** a post's words keep basic HTML and the CSS that changes only how words look, and no links; the editor gains text colour, highlight and alignment (see **The bulletin board**, **Formatting**). A post's links are a field of their own, **Links**: table 52 `BulletinPosts` gains `LinksJson` (expand only, null for every post until now, with an `ISJSON` check), and the feed's `Links`. Rule 6 says so.

### 2026-11-12 — A post's formatting, pictures to download, scroll bars and the logo (owner's requests)
- **The bulletin board:** **What it says** is an editor with an HTML view; posts keep `RichText`'s allow-list only, and every other reader still gets plain words (see **The bulletin board**). Table 52 `BulletinPosts` gains `BodyIsHtml` and `PicturesDownloadable` (expand only, both off for every post until now); `Body` holds up to 20,000 characters of markup. A post's words keep to 30 KB of a reply to the app (S-79).
- **The look:** thin scroll bars in the frame's grey, lighter on the dark sidebar; the new logo from William's brand kit; the patch of 10 November (.NET 10.0.15, SQL Server 2025 CU10 GDR1).

### 2026-11-10 — The new look, About the club, exports and deleting logs (owner's requests)
- **A club's menu:** Races and Birds come second, under Overview. **About the club** is one entry with tabs for Contact and hours, Rules and Policy (see **A club's pages**).
- **The pages' look:** the whole width, a title row, filters on one row, popups with two fields to a row, and a `?` on every field that adds or changes something. The stylesheets are the same files as the app's.
- **Export** on the portal's lists, checked and audited as the pages are (**A club's pages**, S-68, S-74). No change to any table.
- **Logs:** entries can be deleted from the sign-in log and the error log; never from the audit log, which records each deletion (**The portal's Logs page**).
- **The bulletin board** shows posts as notes on a board, each opening to read in full.
- **A mistyped address** whose value isn't what its page takes (an id that isn't one) shows Page not found, where it used to be a server error (S-22).

### 2026-11-09 — Clubs as one page, and a club's own menu (owner's sketch)
- **Clubs** is one entry in the side menu, listing the clubs a person may open; officials see theirs there too. It replaces All clubs and an entry per club.
- **Inside a club** its own menu comes over the side menu, which shrinks to its icons (see **A club's pages**). It replaces the club's tabs. A club's members are also at `/server/clubs/{id}/members`.
- **Lists turn into cards** below 76rem instead of 60rem, so they fit beside the wider menu, and a log's date and labels wrap on a phone.

### 2026-11-09 — The portal's sidebar stays (owner's decision)
- A layout like Umbraco's back office (sections along a dark top bar, and a left bar that changes with the section) was tried and taken back out: the owner found it looked worse. The portal keeps its dark sidebar and tabs.

### 2026-11-09 — The Bin as its own page (owner's request)
- **The Bin** is its own page at the foot of the side menu, above Logs (`/server/bin`; the address under Logs still leads there), and a club's tab is called **Bin**. Logs keeps its three tabs.

### 2026-11-09 — Admins run clubs, RSVP, the recycle bin and the bulletin board (owner's decisions)
- **Server admins can do anything in a club** on the portal: new **Races** and **Birds** tabs do what the app does for officials, through the same services. Replaces a server admin having no rights inside clubs.
- **The recycle bin** replaces "No Bin on the server" (see **The recycle bin**): by category, under Logs for server admins and on each club's page for its officials. New `Organizations.ArchivedAtUtc` (and the status `Archived`), `Races.CancelledAtUtc` and `CancelledFromStatus`, `ClubSpecialDates.DeletedAtUtc`. Special dates are no longer deleted at once.
- **The bulletin board** (see that section): new tables 52 `BulletinPosts`, 53 `BulletinPostClubs` and 54 `BulletinImages`, `dbo.BulletinPredicate`, `Users.MuteBulletin`. A national body now has officials, to post to everything under it; this replaces it having no people of its own.
- **Meetings:** yes or no (new table 51 `ClubMeetingAnswers`), the invitation email optional and reminders chosen per meeting (`ClubMeetings.NoInviteEmail`, `RemindBefore`), and `Users.MuteMeetingEmails`.
- **Members** replaces People in the portal's side menu. **Erase a person** and **Account moves** left it: they are buttons beside each person; an official's asks a server admin (new table 49 `PersonRequests`).
- **The portal's bell:** each line can be deleted, or **Clear all**, per person (new table 50 `NotificationDismissals`).

### 2026-11-09 — A club's pages, policy and rules, meetings, and regional unions (owner's decisions)
- **Clubs is its own part of the portal:** **All clubs** for server admins, and a page for each club under it, with tabs (see **A club's pages**).
- **Policy and rules for each club,** with the server's standard and a basic built-in text behind them. New tables 44 `ClubInformation` and 48 `StandardDocuments`, and `ConsentVersions.PolicyText` so each version keeps its words.
- **Contact details, officials, hours and special dates** for members to read. New table 45 `ClubSpecialDates`, and `Memberships.OfficialTitle` and `HideContact`. Server admins now change a club's settings on the portal too.
- **Meetings:** new tables 46 `ClubMeetings` and 47 `ClubMeetingExclusions`, a calendar for officials, and an invitation by email to All, Officials only or Members only, minus anyone left out.
- **Regional unions and federations** get read-only access to their member clubs, without contact details and without suspending. **National bodies** have no people of their own. This closes the open decision on people for these bodies.
- **What new members agree to** now says a union's officials can see these things. Clubs under a union that already have members need to publish new terms for them to see it.

### 2026-11-09 — Admins and club officials, two members pages, suspending, sample data (owner's decisions)
- **Roles:** the people who run things are **server admins** and **club officials**. The `Support` role is gone. A club's `Admin` role is merged into `ClubOfficial`, who now has every tool of their club, except that only a server admin makes someone an official or takes it away. Existing rows moved by migration.
- **Club officials on the portal:** they sign in with two-step verification and see their own clubs' members and details, one club at a time; the database's rules hold them to that (S-70). Logs and Settings are for server admins only.
- **Server members and Club members** replace the Users page (see **Who can do what**).
- **New columns:** `Users.Address`, `Organizations.ContactEmail` and `ContactPhone`, `Memberships.RemovalDueAtUtc`, `SuspensionReason` and `SuspendedByServerAdmin`.
- **Changing a member's details** (see that section): officials and server admins change a phone number and address, and the member is emailed. Replaces a claimed profile being changeable only by its owner.
- **Suspending a member** (see that section): 30 days' notice, only a download meanwhile, then the membership ends, and the account is erased if it was their last club. Replaces a suspension with no end. **Download my data** (`GET /api/v1/me/export`) works for everyone.
- **A club always keeps an official:** taking away its only one names who takes over in the same step.
- **Remembered computers:** 30 days for a club official now they have the club admin's tools, in place of 60.
- **Sample data:** a button under Settings, System info, only where `Server:SampleData` is on (S-73).

### 2026-11-06 — The portal's bell as a panel (owner's request)
- **The bell opens a panel down the right,** laid out like the app's: what needs a server admin under **Needs your attention**, each with where to see to it. The browser's own popover, so no script; Escape or a click outside closes it.

### 2026-11-05 — Members' reminders emailed (owner's decision)
- **New `MemberReminders` (table 43)** and **`SmtpSettings.ReminderLeadMinutes`:** with the member's yes, the app sends its upcoming reminders, and the server emails each one shortly before it is due, 20 minutes unless changed under **Settings → Email**. Reminders due together go in one email. See **Members' reminders**.
- The app no longer has a mail account of its own.

### 2026-11-05 — The portal's bell (owner's request)
- **A bell in the portal's top bar** lists what needs a member of staff, each with where to see to it: for server admins the licence, email not set up or failing, account moves waiting, server links offline, a newer version, and a single server admin; for everyone, errors in the last 24 hours and their own unconfirmed email.
- **Logs and Settings stay at the bottom of the sidebar** however many groups are open.

### 2026-11-05 — The portal's Logs and Settings, the update notice, and the code covering adding a club (owner's decisions)
- **The portal's sidebar:** Logs and Settings at its foot, under a line, as in the app. **Logs** has tabs for the sign-in, audit and error logs, with an entry as a popup and **Export** (see **The portal's Logs page**). **Settings** has tabs for Licence, Email, Server links, Storage and a new **System info** (health, build, and the update notice). The old page addresses lead to the new ones.
- **The update notice:** the licence server's replies may name `latestServerVersion`, kept in a new nullable column, `InstallationLicence.LatestServerVersion`.
- **The code typed to sign in covers adding a club for 10 minutes.**
- **The server's address** comes from `PUBLIC_URL` in Docker (`Server:PublicUrl`), instead of always `https://localhost`. Club addresses and email links use it.

### 2026-11-05 — Clubs have their own address, and staff can stay signed in (owner's decisions)
- **Every club has its own address,** `/c/{PublicSlug}`, which replaces join codes and invitation links. See **Joining with the club's address**. The address opens a small page in a browser. `PublicSlug` now always has a value, and a migration gave existing clubs one.
- **Inviting a racer:** the email gives the club's address, and the racer takes the profile by creating an account with that email. The separate claim code and `/api/v1/invitations/code`, `/terms` and `/claim` are gone. `JoinCode` and the `ClaimCode…` columns stay until a contract step.
- **Staff on the portal:** **Remember me** for 30 days, and **Don't ask for a code on this computer** for 30 days. Both replace the earlier rules of 12 hours at most and a code every time.
- **The sign-in photo** stays the same from form to form, in a cookie that ends with the browser; a reload or a new session changes it. The pigeon photos are gone: 13 remain.

### 2026-11-05 — New sign-in pages, recovering a password by link, and clock variation for officials (owner's decisions)
- **The sign-in pages** follow `PigeonRacers Sign-in.pdf`: a white card over a photo, random and never the same twice running, with a crop each for phone, tablet and desktop. Setup is Step 1 of 2 and Step 2 of 2.
- **The code is a popup on the portal too,** carried by a sealed 5-minute note, so the password isn't kept or sent back.
- **Forgotten password, on the portal:** a link by email, 1 hour, once, the same reply for everyone (see **Forgotten password, for staff**). Replaces staff having no way of their own.
- **Remembered computers:** 30 days for a club's Admin and staff, 60 for a ClubOfficial, 90 for everyone else, by the role at each sign-in.
- **New `ClockVariations` (table 42):** officials record a member's clock in a race.
- **Help** opens as a popup everywhere, on the browser's own popover, from the person's menu and the code popup.
- **The portal:** **Storage** replaces **Pictures**, and **Server setup** moves below **Records**. The sign-in pages load one small script of our own, for the eye, the live password checks and Copy; they work without it. The public board stays free of scripts.
- **`--radius-base`** is 4px.

### 2026-11-04 — Help in the person's menu, and sub-items set in (owner's request)
- **Help** moves from a `?` in the portal's top bar into the person's menu, under **Your account**.
- **The sidebar:** a group's pages sit further in than its name, on a line from its icon, like files in a folder. In the phone's drawer the headed sections stay as they are.

### 2026-11-04 — Remembered computers, coefficients, night hours and the portal's layout (owner's decisions)
- **New `TrustedDevices` (table 41):** the code once per computer for 90 days in the app, and again when adding a club. The portal always asks. Replaces the earlier rule of a code at every sign-in.
- **`coefficientPer` in `SettingsJson`:** a club's admin chooses per 100 or per 1,000 birds, beside the board setting; every member can read it, and the public board follows it.
- **Night hours:** `nightHours` in `Races.RulesJson`, set by an official (`PUT /races/{id}/night-hours`) until the results are final, audited as `Race.NightHoursChanged`. Every way of working out a speed takes them off.
- **The portal's layout:** a dark sidebar with Overview, Clubs, Race days, People (Users, Erase a person, Account moves), Server setup (Licence, Email, Server links, Pictures) and Records (Audit log, Error log, Sign-in log). The top bar has the server's name, the licence, help and the person's menu (Your account, Signed-in devices, Sign out). On a phone the sidebar is a drawer. No scripts: a checkbox and the browser's own details element.

### 2026-11-04 — Sign-in log, adding people to clubs and moving accounts (owner's requests)
- **`SignInLog` (table 39):** every try at signing in, from the portal and the app, with the real result for staff, the device and the address; never the typed address itself; 90 days; on the portal under **Logs** (checklist items S-12, S-43).
- **Putting someone straight into a club:** by the club's admin for their club, or a server admin for any club; the person agrees to the club's terms before anything of theirs is shared, or says no (**Who can do what**, checklist items S-17, S-42).
- **Moving an account** (table 40, `AccountMoves`): a request with the password again, a code to the other address, a day's wait, a server admin's approval, then the records move in one transaction and the old account is closed (checklist item S-17).
- **The portal's nav:** Overview, Clubs, Users, Race days, Logs (Audit log, Error log, Sign-in log) and Settings (Email, Licence, Server links, Pictures, Erase a person, Signed-in devices).

### 2026-11-04 — The error log and the Users page (owner's request)
- **`ErrorLog` (table 38):** every warning, error and crash, with when, where, the request, who was signed in and the reference the person was shown; 90 days; on the portal's **Error log** page (**Security 10**, checklist item S-43).
- **Staff on the portal:** the Users page adds staff with a one-time setup link shown once, makes a new link for staff who lost access, corrects names and phone numbers, gives or takes staff roles and blocks sign-in (**Setting up a new server and recovering access**, **Who can do what**, checklist items S-17 and S-59). Support also reads the error log.

### 2026-11-04 — For the app's club screens
- **Inviting a racer, step 4:** the app checks the emailed code before claiming (`POST /api/v1/invitations/terms`), which returns the club's name and current terms to show. Step 5: finding an existing account by email is whole-server work for that one lookup.
- **Memberships** (`GET /api/v1/me/memberships`) carry the current terms' text too, so an invited person, or a member whose club changed its terms, reads what they agree to.

### 2026-11-04 — SSL/TLS for email (owner's request)
- **Email can use SSL/TLS on port 465** as well as STARTTLS on 587 or 2525 (**Sending email**, `SmtpSettings.Security`). SSL/TLS is recommended (RFC 8314), as mail hosts such as cPanel's list it. Sending uses the program's own small mail client on .NET's `SslStream`, because `SmtpClient` can't do SSL/TLS and MailKit is third-party.
- **DNS rebinding ruled out:** the program connects to the very addresses it checked (**SmtpSettings**, checklist item S-30).

### 2026-11-04 — Alerts
- **Security 10, Logs and alerts:** JSON logs with the request's trace ID, and alerts to server admins on spikes in failed sign-ins, server errors, refused requests and failed emails (checklist item S-43).

### 2026-11-04 — Licence emails built
- **Licence notifications** are sent as the table says, from the licence's own dates (**Licence notifications**). Two details are written down: the time zone setting is `Server:TimeZone`, and each series sends only its latest stage, so a server that was off doesn't send a burst of old notices.

### 2026-11-04 — Club logos (owner's request)
- **Each organisation can have a logo** (**Club logos**, new table 37 `OrganizationLogos`), set by its admin or a server admin, kept as a PNG where the server keeps pictures. Where the apps show it is decided later.

### 2026-11-04 — Deleting an organisation (owner's decision)
- **An organisation's data is deleted** by a command on the server machine, `admin delete-organization`, run with the migration login after its final export, history included (**What each licence status allows**). It is refused while other organisations rely on its records. Chosen because SQL Server won't remove history from a table under row-level security without lifting the rule, which the running program must never be able to do.
- **The forgotten-password flow** is confirmed as written.
- **Security 2:** the migration login is also used by this command, and it is the only one that pauses system versioning. Checklist item S-04 says the same.

### 2026-11-04 — Seed lists, a forgotten password and the club export
- **Seed lists:** a club's country, time zone and currency come from lists in the program, made from .NET's globalization data, which the portal offers to search (**Organizations**).
- **Forgotten password:** written down under **Sign-in, two-step verification and sessions**, as checklist item S-12 needs: an emailed 6-digit code, the same reply for any address, and not for staff.
- **Club export:** a club's admin can download its data as one JSON file, also while the server is read-only, with personal data only when asked (**Who can do what**).
- **Federations verifying lofts:** a federation's officials see its member clubs' lofts that the federation hasn't verified yet, including ones the club has verified, with each owner's display name and club from `dbo.GetDisplayNames`.

### 2026-11-04 — Erasure without rewriting history, backups and retention
- **Owner names stay out of history** (owner's decision): the host's copy of an outside bird no longer stores its owner's name (`RegisteredPigeons.OriginOwnerDisplayName` is left empty, and dropped in a later release). Results show the name from the entry request, which keeps no history. SQL Server refuses to pause versioning on a table in a row-level security policy, so the old method could not work.
- **The maintenance login is removed:** no login may pause system versioning. **Security 2** names the backup login instead.
- **Erasure** is done by a server admin from the portal, and travels to linked hosts as `POST /links/v1/erasures`, asked again for 30 days (**Security 6**, **Security rules for links**).
- **Backups** run as the backup login, and the retention rules (sessions 90 days, sent emails 2 years) run daily.

### 2026-11-04 — Trying Azure Blob Storage in Docker
- **Picture storage:** saving the Azure Blob Storage choice checks the server can use the container, and makes it (private) if it isn't there yet. For testing, a server started with Microsoft's storage emulator (Azurite) takes the emulator's account too (**PictureStorage**).

### 2026-11-04 — Owner decisions: results, revoking checkouts, pictures and the public board
- **Revoking an offline checkout:** a server admin can do it too, from the portal, as well as the club's admin for its own club (**Who can do what**). Checklist item S-17 says the same.
- **`StandingLines.Score`** is `decimal(15,6)` (was `decimal(12,3)`), so a sum of coefficients keeps every decimal. Widening keeps every stored value and works with older code, so it is changed in place.
- **Display names in results:** confirmed as designed. Everyone who sees a published sheet, a standing or a board sees each owner's display name and club, from `dbo.GetDisplayNames`, and nothing else about them.
- **SkiaSharp** is approved for profile pictures; the weaker fallback for when it wasn't is removed. Open decisions 12 and 13 are closed.
- **Picture storage:** `ProfilePhotos.ImageBytes` is now nullable, with a new `StorageKey` for a picture kept in Azure Blob Storage, and a check that each picture is in exactly one place. New table 36, `PictureStorage`, holds the server admin's choice.
- **The public web board** is offered. The board setting's key (`boardVisibility`) and the page's address (`PublicSlug`) are written down under **Who sees a club's board**.

### 2026-11-03 — QR codes and a test licence server
- **Authenticator setup** also shows a QR code, made with QRCoder (approved exception). Open decision 7 is closed and the later ones are renumbered.
- **A temporary PHP test licence server** stands in for the real licence server while the club server is built, with a test key (see **The licence server**).

### 2026-11-02 — Licensing per server, and second-review fixes
- **Licensing is per server:** one licence per installation covers every club on it. `LicensedOrganizations` was removed and `OrganizationLicences` now has one licence per installation. The renewal request no longer lists organisations. Per-club statuses, limits (`members.maxActive`, `races.maxPerSeason`) and federation cover were removed. Features are on/off flags on the server's plan (`Features.ValueType` and `PlanEntitlements.LimitValue` removed). Licence emails go to server admins only.
- **First server admin:** `admin create` doesn't set `ClaimedAtUtc`; the `Users` check now allows an unclaimed server admin with no club.
- **Erasure:** a separate maintenance login, with `CONTROL` on `RegisteredPigeons` and its history table only, pauses system versioning.
- **Outside entries:** the 8 km comparison is described as a sanity check. Races can require lofts verified by the home federation (`Races.RequireFederationVerifiedLofts`, `LinkedEntryRequests.LoftVerifiedByFederation`, `MemberLofts.VerifiedByOrganizationId`).
- **People and row-level security:** `Users`, `UserSessions` and `ProfilePhotos` are filtered to the person, and to officials of clubs the person belongs to. Display names come from `dbo.GetDisplayNames`.
- **Permission table:** rows for suspending or removing a member, creating stations, and appointing a club's first Admin.
- **Approve as existing racer:** the club-managed profile is deleted only if it has no other memberships.

### 2026-11-02 — Accounts, profiles, permissions and review fixes
- **First server admin and recovery:** only by a command on the machine itself, with a one-time setup link. No first-account web page.
- **Profiles:** `Users` gains first name, surname, phone number and claim details, plus `ProfilePhotos` (decoded and re-encoded, metadata removed). A club edits a profile until the person claims it.
- **Invitations and joining:** `MemberInvites` with a 6-digit emailed code. Joining with the join code now waits for approval (`Pending`); `Memberships` gains `Invited` and `Declined`.
- **Who can do what:** a permission table by role. `PlatformRole` gives no rights inside clubs.
- **Boards:** members-only by default; linked servers and a public web page are opt-in (`Organizations.PublicSlug`).
- **Verified lofts:** a member's entry needs a verified loft before its distance is worked out.
- **Clock accuracy:** arrivals keep the device's monotonic timer, so Windows correcting its clock on reconnecting can't skew times (`RaceEntries` and `OfflineCheckouts` columns).
- **Bird registrations:** `DevicePigeonId` links the app's bird without relying on the ring number. `Reverify` status, and retirement reasons for transfers, deaths and losses.
- **Outside entries:** the loft's area rounded to 0.1° for plausibility checks. Outside birds count towards standings only when a standing's rules say so.
- **Licence:** a new installation login at every renewal, so a copied server can't keep renewing alongside the original. The licence's limits are now stated plainly.
- **Fixes:** the disk size (60 GB), shared hosting ruled out, address checks at connect time (DNS rebinding), and the erasure wording.

### 2026-11-02 — Self-hosting, signed licences, server links and leaderboards
- **Where it runs:** the same program on Azure, a Windows server or Linux with Docker, with rules for secrets, keys, backups, certificates and time.
- **Database for low-cost hosting:** SQL Server 2025 Express (free, 50 GB) wherever Azure isn't used. PostgreSQL and SQLite were compared and not chosen.
- **Signed licences:** every club server, including self-hosted ones, runs on a licence signed by your licence server. It renews every 14 days and lasts 30, then gives 14 days' grace, then read-only until renewed. Table `InstallationLicence` added.
- **The licence server:** a separate database that only you run. `Features`, `Plans`, `PlanEntitlements`, `OrganizationLicences` and `LicenceEvents` moved there, alongside `Installations`, `LicensedOrganizations` and `StaffUsers`.
- **Server links:** servers connect as equals with one login per direction, a live bulletin board, outside entries approved by hand, and results pulled back. Tables `ServerLinks`, `ServerLinkLogins`, `LinkedEntryRequests`, `LinkedRaces` and `LinkedRaceEntries` added. `RegisteredPigeons` and `RaceEntries` can now hold birds from linked servers, and `Races` has `AcceptsOutsideEntries`.
- **Leaderboards:** season standings (ace pigeon, fancier, averages) in `Standings`, `StandingRaces` and `StandingLines`.
- **Roles:** `PlatformRole` is now `ServerAdmin` / `Support`, the people who run each installation. Only server admins create clubs.

### 2026-11-02 — Two-step sign-in and 30-day Remember me
- **New section, Sign-in, two-step verification and sessions:**
  - Authenticator codes (TOTP), required for Admins, ClubOfficials and staff, with 10 recovery codes.
  - Codes can't be reused, and authenticator secrets are encrypted.
- **New table `UserSessions`:** Remember me is capped at **30 days from signing in** and 12 hours without it, enforced by database checks. Refresh tokens are rotated and stored only as hashes, with reuse detection.
- **New `Users` columns:** `TwoFactorEnabled` (Identity's) and `LastAuthenticatorTimeStep`.

### 2026-11-02 — Email only, over SMTP
- Licence notifications are **email only**. They go over standard SMTP, using an account an administrator enters (`SmtpSettings`), and are always encrypted and signed in.
- `OutboundMessages` became `OutboundEmails`. WhatsApp was dropped.

### 2026-11-02 — Licence terms and the API
- **Licence terms:**
  - Prices are 0, the trial is 7 days, and a missed payment gets 14 days' grace.
  - A club that stops paying keeps read-only access for ever, and paying again restores full use.
  - An hourly status job and the email reminder schedule were added.
- **New section, The API:** why apps never use the database, and how input is checked.

### 2026-11-02 — First version
- Written because the club designs referred to it.
- SQL Server, as the brief decided.
- Organisations, members, birds, races, result sheets, offline checkouts and licensing.
- Capacity tested with 1,000,000 race entries.
