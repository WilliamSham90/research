# PigeonRacers — Project Brief

_Last updated 20 December 2026 (ninety-third revision): Public, a read-only entry in the app's Club group and on the portal for what the clubs on a server share with everyone signed in; before that (ninety-second revision), the folders tidied with `Builds/` and `checked/`, the documents checked against the code, the December package patch, and the second round of tests; before that, 9 December 2026 (ninety-first revision): the website's pages reworked on shared sections, light, with a picture on every page; before that (ninetieth revision), the website's wide menu and footer, moving with GSAP, and one hover line for every link; before that, 8 December 2026 (eighty-ninth revision): List or Calendar, a month calendar on the app's seven date lists; before that (eighty-eighth revision), a fancier's feedback on the app (Breeding stock, a course's daily reminders, rings written number first, and the club wording: liberation points, liberation date, tossing, cage), and the research checked against the code (average velocity as the total distance over the total time); before that, 19 November 2026 (eighty-seventh revision): members on the server's portal, with two-step verification, seeing their own clubs; before that (eighty-sixth revision), the members' club menu order with Races and Members tabs, finding a bird by its ring or name everywhere, and the licence under the server's General settings; before that, 18 November 2026 (eighty-fifth revision), tabs on the pages with parts in the app and on the portal, and Upcoming races in the app's Club group; before that (eighty-fourth revision), racing's past results seen by every member of the server, and races on linked servers in My races; before that (eighty-third revision), racing's late entries for anyone allowed to enter, the unpaid reminder for linked servers' members, and the arrival file's reason; before that, 17 November 2026 (eighty-second revision), the racing system's last questions answered; before that (eighty-first revision), the racing system agreed, and officials' two-step in the app; before that (eightieth revision), an ancestor never changes a bird kept here, links for the Maps key, and a guide to the club server's backups, Settings and the app; before that (seventy-ninth revision), Help is the website's docs, the installers ready to be signed, the second check of Import, and the docs' product pages gone; before that (seventy-eighth revision), the review's open choices decided, and the app's first standard release, 1.0.0; before that (seventy-seventh revision), exports and imports, format 2, after the owner's review; before that (seventy-sixth revision), Training; before that (seventy-fifth revision), the customer portal, portal.pigeonracers.org; before that (seventy-fourth revision), a contact form on the website (one PHP file), a full-screen phone menu and a more even home page; before that (seventy-third revision), the website in folders, with a new menu, FAQ, Docs and Blogs and a new home page; before that (seventy-second revision), the licence server's staff pages made easier (centred sign-in, a QR code for the authenticator, an installation in tabs, filters, Staff, This server) and a security pass of the server, the app and the licence server; before that, 14 November 2026 (seventy-first revision): Google's map on a station's form, Invite members, and a newer app version under the bell; before that, General settings on the server and in each club, hourly backups with the newest 10 of each kind kept, a time zone in the app, Closed days, special dates ticked and removed together, and View for policy and rules; before that, Settings regrouped (Notifications, Connections with a read-only Database), the server's own Variables, and the portal full width on a phone; before that, the portal's Settings in tabs, default hours and dates for new clubs, formatted policy and rules, and a Backup tab; before that, stand-in birds on import, ticks on more lists, and the portal in the app's style with a search; before that, the website and updates (fifty-ninth to sixty-sixth revisions). Earlier, 12 November 2026 (fifty-eighth revision): every number one way on every computer (100 000.00); before that, amounts typed as 100 000.00 and a sweep of the app, and before that, the currency's own list, the handover as steps, a name dice and fuller samples, and archived birds and handing a bird over. Earlier, 9 November 2026 (thirty-ninth revision): the portal's Bin as its own page, and a Logs page in the app; before that, server admins running clubs' races and birds, a recycle bin, the bulletin board, saying whether you're going to a meeting, and clearing the portal's bell. See the **Change log** at the end._

Pigeon racing club management software. Being built incrementally in Visual Studio, one small step at a time, verified after each change. If you're a new agent picking this up: read this whole file, then the design documents in the **Documentation map**, before suggesting anything. Several of the "obvious" choices below exist specifically *because* the obvious alternative was tried and failed, or was tested and rejected.

## Core requirements (non-negotiable, set at project start)

- **Platform (now)**: Windows 10 and Windows 11, both x64 and x86 builds
- **Platform (planned, future)**: macOS, iOS, Android via .NET MAUI — see "Cross-platform plan" below. Linux desktop is ruled out; no credible first-party path exists.
- **Offline-first**: must fully work with zero internet connection. A person who is not part of any club can use every core feature forever, permanently, with no account. This is why we rejected a component library (BlazorBootstrap) that defaulted to loading its CSS from a CDN — that would silently break the UI on any offline machine. **The same applies to fonts:** Saira and Barlow ship inside the app and are never loaded from Google's servers.
- **No third-party dependencies** — first-party Microsoft packages only (EF Core, WebView.Wpf, Extensions.Hosting). Icons come from the official Bootstrap Icons SVG source files, built into the app — not a NuGet or JS package. **The same rule applies to the planned club server**, which is why it uses SQL Server and not PostgreSQL (its EF Core provider, Npgsql, is third-party). Email is sent over standard SMTP by the programs' own small mail client, built on .NET's own TLS (`SslStream`), because `SmtpClient` can't do SSL/TLS and MailKit is third-party. Other outside services (payments, later) are called over plain HTTPS with `HttpClient`, never through their SDKs. **Approved exceptions:** QRCoder on the club server, for authenticator QR codes (3 Nov 2026); SkiaSharp on the club server, for decoding and re-encoding profile pictures (4 Nov 2026); GSAP on the website only, served from the site itself (13 Nov 2026); Inno Setup, a build tool for the app's installers, never part of the app (13 Nov 2026); Google's Maps JavaScript API on the portal, loaded only on pages that draw a map and only while a key is saved, with Google's nonce-based header on those pages alone (14 Nov 2026, S-84).
- **Free for individuals, for ever** — the app contains no licence keys, checks or trial screens. **Club servers pay** for club features: one signed licence per server, renewed from your licence server, covers every club on it, whether you host the server or a club does; members connect for free (see **Club server and licensing**). Local data is designed now with the club upgrade path in mind (nullable `OwnerUserId` on every entity).
- **The app always opens the user's data.** Any version of the app can open and use any PigeonRacers database, older or newer. There is never a read-only mode or a lock-out (see **Data design rules**).
- Security, accounts and roles were built **last**, on purpose (with the club server, from 3 November 2026) — functionality first, security once there was something real to protect. **The security rules themselves were decided first** (see **Security rules**), so nothing built may contradict them.

## Documentation map

| File | What it is | Status |
|---|---|---|
| `PROJECT_BRIEF.md` | This file: requirements, decisions, status | Current |
| `PigeonRacers_DB_Design_v2.md` | Local loft database (SQLite), 26 tables including the clock catalogue and your clocks, with business rules, security, backups and schema-change rules | **Current design** |
| `PigeonRacers_Server_Racing_System.md` | Racing on the club server: club race settings and EFT details, entering with teams and fees, payments and approval, late entries, basketing, results, race close and lost birds, notices | **Current design** (agreed 17 Nov 2026; built in phases 63 to 71; server 1.0.3) |
| `PigeonRacers_Training_Design.md` | Training: tosses, loft flying, Fitness, the Liberation map, and a club's training flights on the server | **Current design** (app 1.0.6, server 1.0.2) |
| `PigeonRacers_Club_DB_Design_v2.md` | Club features on the device: connection, signing in, picker values, offline race day, backups, sync | **Current design** |
| `PigeonRacers_ClubServer_DB_Design.md` | Club server database (SQL Server): where it runs (Azure, Windows, Docker), sign-in, leaderboards, server links, signed licences and the licence server, the API rules and email | **Current design** |
| `PigeonRacers_EULA.md` | The app's end-user licence agreement | **Current**: the Windows installers show it word for word, formatted, and it must be accepted to install |
| `PigeonRacers_Domain_Plan.md` | pigeonracers.org: the website, the downloads and their signed release feeds, how the app and the club server update themselves, and the licence server on cPanel | **Current design** |
| `PigeonRacers_Customer_Portal_Design.md` | portal.pigeonracers.org, the customer portal: accounts, keys, buying licence time, billing and help for the people who run club servers | **Current design** |
| `PigeonRacers_Export_Import_and_Delete.md`, `PigeonRacers_Club_Server_Backups_Settings_and_App.md` | Plain guides to what is built: the app's exports, imports and deleting; the club server's backups, its Settings tabs, and what connects it to the app | **Reference** (written 16 to 17 Nov 2026, the pages' words brought up to 20 Dec 2026): they describe; the design documents decide |
| `PigeonRacers_Export_Import_Review.md` | The owner's review of the export, import and delete guide (16 Nov 2026) | **Dated review**: kept as written |
| `PigeonRacers_ToDo_App_and_Server.md` | The owner's to-do list, each item sized so it can be built and tested, with where each stands | **Working list** (as of 8 Dec 2026): not a design |
| `PigeonRacers_Website_Pigeon_Recovery.md` | A researched plan for a "Found a pigeon?" page on the website, in three stages | **Plan** (17 Nov 2026): not built |
| `PigeonRacers_Security_Checklist.md` | Tickable security checks: local app first, then the server, then a release gate | **Current**: tick items as they are built and checked |
| `../Research/` | The research of 30 Nov 2026 with every source, in two groups: `Pigeon Racing/` (the sport) and `Software/` (building and running it); `README.md` is its index | **Reference**: dated, kept as written |
| `../Feedback and reviews/` | What came back about the project: a fancier's feedback, the changes of 8 Dec 2026 with their questions for the owner, the project review of 30 Nov 2026 | Kept as written |
| `../guide/cPanel-setup.md` | How to set the four sites up on the cPanel hosting, and how to upload a release | **Current** |
| `../../checked/` | What was tested and why: the security, stress and load checks, each round's results, and the list of every check and its tool | **Current**: read `README.txt` before testing again |
| `../archive/` | Papers that are finished or replaced, kept for reference: `build-local-app.md` (the local app's build plan, finished 3 Nov 2026), `PigeonRacers_Checks.txt` (the checks run on the design on 2 Nov 2026) `PigeonRacers-Colours-and-Fonts.md` (the colour tokens and fonts, now in **Design system conventions**), and `design-tools/` (the design checks and the schema viewers' builder, retired 13 Nov 2026, see **Verification**) | Not used |

**Rules for the documents:**
- The design documents decide the details; this brief summarises them.
- **Design documents describe only the current design.** Each one ends with a dated **Change log** (newest first).
  - Never mark changes inline with "New" or "Changed".
  - The v1 documents were removed on 2 Nov 2026, and their review findings live on as the oldest change-log entry.
  - The `_v2` file names are kept so existing references stay valid.
- When a decision changes, update the design document **and** this brief in the same change, and add a **Change log** line here.

## Tech stack (versions checked 3 November 2026)

| Part | Version | Notes |
|---|---|---|
| **.NET / C#** | **.NET 10 (LTS) / C# 14**, latest `10.0.x` patch | Supported until **14 Nov 2028** (Microsoft's .NET support policy). .NET 11 (released 10 Nov 2026; Research, DN-01) is a short-term release whose support *also* ends in Nov 2028, so it buys no extra time. **Skip it** and move to the next LTS, .NET 12 (due Nov 2027), within six months of its release. |
| **WPF** | .NET 10, `net10.0-windows10.0.17763.0` | Current Windows host shell (see gotchas for why the Windows version must be explicit). |
| **Blazor Hybrid** | `Microsoft.AspNetCore.Components.WebView.Wpf` 10.0.x | Razor Components are the actual UI framework, rendered natively in-process, no Kestrel/localhost involved. Uses the Evergreen WebView2 runtime, which Windows keeps up to date. |
| **Entity Framework Core + SQLite** | `Microsoft.EntityFrameworkCore.Sqlite` 10.0.x | The native SQLite layer (`SQLitePCLRaw.lib.e_sqlite3`) comes in through EF Core. Let EF Core's patch releases update it, and override it only for a security fix. |
| **Dependency injection** | `Microsoft.Extensions.DependencyInjection` 10.0.x | A plain `ServiceCollection` built in `MainWindow.xaml.cs` (not a full Generic `Host`) — Microsoft's own official WPF Blazor tutorial pattern. The services every host shares are registered by `AddPigeonRacers` in `PigeonRacers.Shared`. |
| **Bootstrap Icons** | v1.13.2 (the latest) | SVG source files only, in `PigeonRacers.Shared/Icons/bootstrap-icons-1.13.2`, built into the DLL and read from there, not a package dependency. Their MIT licence ships in `wwwroot/licenses/`. |
| **Fonts** | Saira (headings), Barlow (text) | Free Google Fonts under the SIL Open Font License, **bundled in the app** (see **Design system conventions**). |
| **Clock detection** | `System.Management` and `System.IO.Ports` 10.0.x | Microsoft packages, Windows only. They watch for USB devices being plugged in and list COM ports, and never send anything to a clock. |
| **CSS** | Plain CSS, no framework | Custom design tokens, split one file per concern. |
| **.NET MAUI** (planned) | .NET MAUI 10 | macOS/iOS/Android, sharing code with the WPF app via a Razor Class Library. Not started yet (see below). |
| **Club server** (built) | ASP.NET Core 10 Web API, `Microsoft.EntityFrameworkCore.SqlServer` 10.0.x, ASP.NET Core Identity, ASP.NET Core Data Protection (with `Microsoft.AspNetCore.DataProtection.EntityFrameworkCore` when self-hosted), `Microsoft.IdentityModel.JsonWebTokens` to check licences | Runs on **Azure** (App Service or Container Apps, with Azure SQL Database), a **Windows server** (IIS), or **Linux with Docker** (Microsoft's `aspnet:10.0` and SQL Server 2025 images, pinned to exact versions). QRCoder for authenticator QR codes and SkiaSharp for profile pictures (approved exceptions); optional picture storage in Azure Blob Storage through its REST API, signed in with `Azure.Identity` (Microsoft's). **SQL Server 2025 Express** (free, 50 GB per database) wherever Azure isn't used; it needs x86-64 and about 2 GB of memory. LocalDB for development. |
| **Licence server** (built, yours only) | PHP 8.5 or newer (8.5.12 or newer advised) with only its own `openssl`, `pdo_mysql`, `curl` and `mbstring`; MySQL (MariaDB) on the cPanel hosting | Signs every club server's licence. The key is a file for now and moves to Azure Key Vault later (S-50 open), with a next key made ahead and published beside it (S3); both databases copied nightly by its own command, the key only when asked (S2). Same API and licences as the test server it grew from. See `PigeonRacers_Domain_Plan.md`, **The licence server**. |
| **Website** | Static HTML and CSS, and one PHP file for the contact form (owner's choice, 15 Nov 2026); GSAP 3 with ScrollTrigger (owner's request, 13 Nov 2026) | `pigeonracers.org` on the cPanel hosting. GSAP is served from the site at a pinned version, never a CDN. |
| **Windows installers** | Inno Setup 6.7.3 | A build tool only, never part of the app (owner's request, 13 Nov 2026): `Pigeon Racers Local/installer/` makes `PigeonRacers-Setup-x64.exe` and `PigeonRacers-Setup-x86.exe`. They install per user, and the app updates itself from the signed release feed. They carry Microsoft's WebView2 Runtime installer, checked as signed by Microsoft and run only where the runtime is missing. |

No third-party NuGet packages beyond the first-party Microsoft ones listed above.

**Version rules:**
- **SDK:** pin it in `global.json` (`"version": "10.0.100"` with `"rollForward": "latestFeature"`), so every machine builds with .NET 10 and picks up its newest feature band and patches.
- **Packages:** keep every package version in one `Directory.Packages.props` (Central Package Management), with all `Microsoft.*` packages on the **same** `10.0.x` patch.
- **Monthly check:** .NET patches come out on the second Tuesday of each month. After that, run `dotnet list package --outdated` and `dotnet list package --vulnerable --include-transitive`, update, build, run the tests, and note it in the **Change log**.
- **Security warnings:** keep NuGet Audit on (the default) and treat its warnings as errors in Release builds.

## Architecture

- **WPF + BlazorWebView ("Blazor Hybrid")** — not a hosted web app, not (yet) MAUI. Chosen specifically because it's the same underlying mechanism MAUI Hybrid uses, keeping a future mobile/Mac expansion realistic without committing to it now.
- Razor Components render inside a native window via an embedded WebView2 control.
- **Local data**: SQLite via EF Core, file lives at `%AppData%\PigeonRacers\pigeonracers.db` on Windows. SQLite stays the local database on every platform. It was reviewed against the alternatives and is the right tool for one user, offline, with no installation.
- **Club features on the device** (club v2): club pages are fetched **live** from the club API and never stored locally. The only local club tables are `ClubConnections`, `PigeonAttributeOptions`, and the temporary offline race-day tables.
- **Email is sent only by the club server,** through an SMTP account its administrator enters on the admin pages:
  - **What it sends:** licence notices, invitations, codes, and members' reminders.
  - **Reminders** (owner's decision, 5 November 2026): the app has no mail account of its own. After the first sign-in to a club it asks once whether that club's server may email the member their reminders; with a yes it sends its upcoming reminders there (only their words and times), and the server emails each one shortly before it is due, 20 minutes unless its admins change it. On the computer itself each reminder pops up as a Windows notification, 10 minutes before unless changed in **Settings → General**.
  - **Always** encrypted (SSL/TLS on port 465, recommended, or STARTTLS on port 587, with the certificate checked), with a password sign-in.
  - **Microsoft mailboxes (Outlook.com, Hotmail, Microsoft 365) won't work.** They require "Sign in with Microsoft" (OAuth), which plain SMTP can't do.
- **Club server** (designed, not built): a separate online API project with **SQL Server** as the central club database.
  - **Apps talk only to the versioned API (`/api/v1/...`), never to the database.** A database password inside an installed app could be extracted, exposing every club's data. The API keeps it on the server, checks every request and cleans every input (see **Security rules**).
  - One database serves many organisations (clubs, federations, one-loft races), kept apart by `OrganizationId` on every row, plus row-level security.
  - **It runs anywhere with a real server:** Azure, or any VPS or machine with root (Linux) or administrator (Windows) access, on Windows or Linux with Docker. **Shared web hosting (cPanel or shared ASP.NET) can't run it:** it can't keep the background jobs running, has no SQL Server or Docker, and gives no command line for setup and recovery. A club or federation can host its own copy; only secrets, backups and certificates are set up differently.
  - **Every copy runs on a signed licence** from your separate licence server, so a self-hosting club can't edit or extend it in its own database.
  - **Servers can link to each other as equals**, so members see other servers' races live and can ask to enter them.
  - Devices sync only their own owned records up, and never pull other members' private data down. Deliberately last in the roadmap.

## App updates

- **Windows: the Inno Setup installers and the app's own updater** (owner's decision, 13 Nov 2026; `PigeonRacers_Domain_Plan.md`, **App updates**). `PigeonRacers-Setup-x64.exe` and `-x86.exe` from `Pigeon Racers Local/installer/` hold the app self-contained and install it **per user** (`%LOCALAPPDATA%\Programs\PigeonRacers`), so updates need no administrator. Steps: Welcome, Licence (`PigeonRacers_EULA.md`, accepted to go on), Install location (with a tick for a desktop shortcut), Install, Finish. The 64-bit installer refuses 32-bit Windows; Windows 10 1809 or later. ClickOnce isn't used.
- **The app updates itself:** in the background it reads the signed release feed on `downloads.pigeonracers.org`, downloads a newer installer, checks its signature, size and SHA-256, backs up the records and photos, and installs it silently when the app closes, or straight away with **Restart and apply**. Offline it starts normally with no delay or error. **Settings, Updates** can check by hand (showing the download's size, then **Download now**), turn the daily check off, or go back to an earlier version picked from a list (L-32, L-39, L-07). Code signing with a certificate comes on top once one is bought, so Windows SmartScreen trusts the installers.
- **MSIX was considered and set aside for now.** A packaged app's writes to `%AppData%` are redirected into a private package folder that Windows **deletes on uninstall**, which would put the loft database at risk. Revisit only with that handled, for example if publishing through the Microsoft Store.
- **Backups default to a folder outside the app**, in `Documents\PigeonRacers\Backups`, so uninstalling or reinstalling never touches them.
- **Updates don't wait for the server.** When the server changes, it keeps the previous API version working for at least 6 months. An app older than the server's `minimumSupportedAppVersion` sees "Update PigeonRacers to keep using club features" on club pages only, and the automatic update normally sorts this out first. **Local features never depend on the server or on being up to date.**
- **MAUI (later):** updates come from the app stores.

## Data design rules (settled by the November 2026 review — don't relitigate)

Details and reasons are in the design documents. These are the rules most likely to be "simplified" by mistake.

**Local database (SQLite)** — `PigeonRacers_DB_Design_v2.md`

- **Base columns:** `Id` (UUIDv7 via `Guid.CreateVersion7()`, stored as `TEXT`), `CreatedAtUtc`, `UpdatedAtUtc`, `OwnerUserId` (nullable). `UpdatedAtUtc` is set by a `SaveChanges` interceptor. Bulk `ExecuteUpdate` calls set it themselves, because they skip interceptors.
- **`DbContext` in Blazor:** components are long-lived and a `DbContext` is not thread-safe, so use `IDbContextFactory<AppDbContext>` with one short-lived context per operation.
- **Soft delete is a separate `ISoftDeletable` interface:** `IsDeleted`, `DeletedAtUtc`, `DeleteBatchId`. Every table uses it except `Notifications` and `AppSettings`. Register the filter once with a reflection loop, as an EF Core 10 **named** query filter, so the future owner filter can sit beside it.
- **The Bin:**
  - A record goes to the Bin **together with the rows it owns**, sharing one `DeleteBatchId`, and comes back as a group.
  - Binning is **blocked** while something still needs the record (for example a bird that is another bird's parent).
  - **Purge really deletes** after 60 days, in one transaction per batch.
  - **Emptying by hand** (Tools → Bin): selected items or the whole Bin, whole batches only, after a dangerous confirmation and an automatic backup, removed the same way as the purge.
- **Delete behaviour:**
  - `NoAction` for owned rows and blocking references.
  - `SetNull` for optional links.
  - `Cascade` only from `Notifications`.
  - Not `Restrict`: SQLite checks `RESTRICT` row by row, so purging a bird together with its offspring in one statement fails. This was tested.
- **Unique rules** are partial (`WHERE IsDeleted = 0`). Exception: `Pigeons.RingNumber` is fully unique, so the app offers **Restore** instead of allowing a duplicate.
- **Moments** are UTC `DateTime` in columns named `...AtUtc`. Calendar days are `DateOnly`. SQLite returns `DateTime` with `Kind = Unspecified`, so a value converter marks it UTC.
- **Money** is `INTEGER` minor units (pence/cents) plus an ISO 4217 currency code. Never `REAL`, and not `decimal` (stored as `TEXT` by the SQLite provider).
- **Measurements** are stored metric (metres, m/min, km/h, °C) and shown in the user's units from `AppSettings`.
- **Fixed lists** are stored as stable PascalCase codes (`DiedInShell`) with friendly labels in the UI. Suggested lists (colour, strain) stay free text.
- `COLLATE NOCASE` folds only A–Z. Anything needing non-ASCII case-insensitivity uses a normalised key column.
- **Clocks:**
  - **The catalogue** (`ClockModels`) is built in: Benzing, TauRIS, Bricon, Unikon, Mega, Tipes and Vizion, updated with app updates. Users can add their own models, and a club list may follow.
  - **Your clocks** (`Clocks`) have one default, and remember their Windows device ID.
  - **Plug-and-play detection** only reads what Windows reports and never writes to a clock. A manual option is always available.
  - **Race times** come from the maker's export file, or are typed in, until a maker's data format and federation approval allow direct reading.
- **Stored calculations** (velocity, coefficient, expected hatch date) are recalculated in one domain service whenever an input changes, and on start-up for rows changed since the last run.
- **Backups:** WAL journal mode. Back up automatically at most daily and **always before a migration** (a migration whose backup fails doesn't run, unless only the records' own check failed and the person chooses to go on with them as they are: the local design's **Reliability**), with `SqliteConnection.BackupDatabase` or `VACUUM INTO`. **Never copy the `.db` file**: in WAL mode recent changes may still be in the `-wal` file (the one exception, damaged records kept before a restore, is in the local design's **Reliability**).
- **The local database only ever grows, so every app version can always use it:**
  - Migrations add tables, nullable or defaulted columns, and indexes older apps can't break.
  - Nothing is ever renamed, dropped, retyped or made required. Old columns are left in place.
  - Older apps ignore what they don't know and show unknown codes as "Other".
  - Newer apps accept what older ones wrote.
  - **A build-time test fails any migration that drops, renames or alters something.** This replaced the earlier read-only guard.

**Club server (SQL Server)** — `PigeonRacers_ClubServer_DB_Design.md`

- **Keys:** server-generated GUIDs use EF Core's default sequential GUID generator. **Not** `Guid.CreateVersion7()`: SQL Server sorts GUIDs by their last bytes, so UUIDv7 arrives in random order for its clustered indexes. Append-only logs use `bigint IDENTITY`.
- **Types:** `datetime2(3)` UTC, money as `bigint` minor units, exact `decimal` for distances and velocities, and codes with no `CHECK (... IN ...)` lists.
- **Official records are never deleted on the server.** They end with a status or date, and a recycle bin shows them and brings them back; only meetings, special dates and bulletin posts go for good, 60 days on unless **Settings → General** says otherwise (7 to 3,650). History is kept by temporal tables. `AuditLog` and `LicenceEvents` are insert-and-read only for the API login.
- **Races:** one race = one liberation, with one `RaceEntries` row per bird per race. The same ring can't be entered twice in one race, even through two clubs. One flight can appear on several `ResultSheets`. Offline checkouts: one active per race **for each club**.
- **Schema changes:**
  - Migrations are applied by the deployment pipeline, **never at server start-up**.
  - Renames and removals go expand → migrate → contract across releases.
  - The previous API version keeps working for at least 6 months.

## Security rules (decided now, built with accounts)

**The full, tickable list is `PigeonRacers_Security_Checklist.md`** (IDs `L-xx` for the app, `S-xx` for the server, `R-xx` for releases). The rules below are the summary.

- **Club backup files are JSON data, never `.sql` scripts.** Restoring a `.sql` file means running whatever SQL it contains against the whole database. This was the review's one critical finding.
- **The API treats every request as untrusted** (details in the server design, **The API**):
  - Who is calling comes from the sign-in token, never from IDs in the request.
  - Permissions (role, licence feature, read-only state, record ownership) are checked on every endpoint.
  - Requests and replies use their own data classes (DTOs), never database entities.
  - Input is **validated and rejected, not repaired**, then normalised. Text fields are **plain text only**; no HTML is accepted, except a bulletin post's and a club's policy and rules' formatting, which is cleaned to `RichText`'s allow-list and shown element by element (L-17, S-76, S-79).
  - Size limits and rate limits apply, writes are safe to retry, and errors never leak internals.
- **SQL:** never built from strings. Raw SQL only through `FromSql`/`ExecuteSql` with interpolated parameters.
- **Showing text:** never render user, imported or server text through `MarkupString`; Razor's encoding is the protection. A bulletin post's formatting is read by `RichText` into a short allow-list of basic elements, with only the CSS that changes how words look and no links, and shown element by element (`RichTextView`), never as HTML; `RichText.cs` is the same file in the app and the server. A post's links are a field of their own (**Links**), each a checked web address. The portal's header still refuses inline styles: its editor and read view set the cleaned styles through the page's style objects.
- **WebView:** never navigate the Blazor WebView to a remote page. External links keep the default behaviour of opening in the system browser.
- **Photos:** copied into the app's own folder under generated names and stored as relative paths. Images are checked by decoding, not by file extension.
- **Secrets:** tokens and offline-checkout keys go in the platform secure store (DPAPI on Windows, `SecureStorage` on MAUI). Never in SQLite, backups or logs.
- **Club server addresses** must use `https://`, enforced by a database check. Certificate checks are never switched off.
- **Roles:** the local `Role` and membership status only shape the menu. **The server authorises every action.**
- **Two-step sign-in and Remember me:**
  - **Authenticator codes** (TOTP, 6 digits) are required for ClubOfficials and server admins, and optional for members. Each code works once, and there are 10 recovery codes. Authenticator secrets are encrypted in the database.
  - **Remember me** keeps a sign-in for **30 days from signing in, never extended**. Without it, the sign-in ends when the app closes (at most 12 hours). On the portal, sessions last at most 12 hours unless **Remember me** is ticked.
  - **Refresh tokens** are rotated and stored only as hashes. Reusing an old one ends the session.
  - **On the device**, the refresh token goes in the secure store only with Remember me.
- **Clocks:** detection never sends anything to a clock and installs no drivers.
- **Personal data** (loft location, email addresses, other people's names, money, notes) is excluded from exports by default. Logs never contain personal data.
- **Email (SMTP) is always protected:**
  - **Encrypted and signed in:** SSL/TLS or STARTTLS with the certificate checked, plus a password sign-in sent only inside the encryption. There is no unencrypted option.
  - **Password kept safe:** the server's SMTP password is encrypted with Data Protection, never stored readable, in backups or in logs. The app keeps no mail password.
  - **Server sending domain:** publishes SPF, DKIM and DMARC.
  - **Server SMTP host:** can never point at addresses inside the server's own network.
- **First server admin and recovery:** only by a command run on the server machine itself, which prints a one-time setup link. Never through a web page.
- **Profile pictures:** decoded and re-encoded to a 512 px JPEG with all metadata removed, never stored as uploaded. Decoded with SkiaSharp (approved exception). Stored in the database, or in Azure Blob Storage if a server admin chooses.
- **Joining and invitations:** joining with a club's code waits for an official's approval. Invitation codes are 6 digits, valid 10 minutes, 5 tries, stored only as hashes.
- **Boards are opt-in:** members only by default; linked servers or a public read-only web page only when a club's officials choose.
- **Public shows only what a club already shares:** the Public pages (the app's Club group and the portal) are read only by signed-in people with an active membership of an active club, and server admins, checked on every request and never anonymous. One class holds each list's rule, replies are built field by field, and nothing there changes anything (S-94).
- **Signed licences:** checked with public keys built into the program, never with anything in settings or the database. The signing key stays in your Key Vault.
- **Server links:** one random login per direction (256-bit, shown once, stored as a hash or encrypted), HTTPS only with certificate pinning for IP addresses, public data only, and every call from another server treated as untrusted.
- **Offline race results are tamper-evident:** raw device times, `RecordedAtUtc`, a per-entry `EntryMac` signed with a server-issued key, and server-side checks and audit.

## Club server and licensing (built)

- **Where it runs:** Azure, a Windows server, or Linux with Docker, hosted by you or by a club. **SQL Server 2025 Express** is the low-cost database. PostgreSQL (third-party EF Core provider, no temporal tables) and SQLite (no row-level security, one writer) were compared and not chosen.
- **Sign-in:** two-step verification, and `UserSessions` caps Remember me at 30 days with database checks (see **Security rules**). The people who run a server are `ServerAdmin`s; only they create clubs. The first one is created, and access is recovered, only from the server machine.
- **Profiles and joining:** `Users` holds first name, surname, display name, email, phone and a picture (`ProfilePhotos`).
  - A club can create a racer before they use the app. The racer takes it by creating an account with that email at the club's address, and from then on the profile is theirs to edit.
  - **Every club has its own address** (`/c/midlands-fc`), which replaces join codes and invitation links. Joining there waits for an official's approval (`Pending`).
- **Who can do what:** a permission table by role. Club roles act only in their own club. A `ServerAdmin` can do anything in any club on the portal, and needs a membership for a club's pages in the app.
- **Boards:** members-only by default. Linked servers, or a public read-only web page at `/board/{club}`, only when the club's officials opt in.
- **Public** (owner's request, 20 Dec 2026): one read-only entry in the app's Club group and in the portal's sidebar, apart from a person's own clubs, for server admins, club officials and active members of an active club. Nobody sees more there than a club's settings already allow, and nothing can be changed; the only action is downloading a result. Four tabs:
  - **Races:** the races to come of clubs whose board is public, and races open to every club on the server, until their result is published. No entrants, counts or fees.
  - **Results:** every published result of the clubs on the server, as Past results, a page at a time; an opened result has **Export**. A club in the Bin shows nothing, its results included, until it is restored.
  - **Find a club:** every active club by name, with its kind, country and address to join, unless its officials untick **List this club under Find a club** (ticked until then; unticked, it is left out for everyone, its own members included); its email, phone and website only while its officials tick **Show the email, phone and website under Public**.
  - **Bulletin board:** the posts a club ticked **Also show under Public**, words and links only, never pictures.

  See the server design's **Public**, and the club design's **Public in the app**.
- **Race integrity:**
  - A member's entry needs a verified loft before its distance is worked out (club server only; the free local app is unchanged).
  - Offline race-day arrivals keep the device's monotonic timer, so Windows correcting its clock on reconnecting can't skew times.
  - Registrations link to the app's own bird ID (`DevicePigeonId`), not the ring number, and have a `Reverify` status and retirement reasons.
  - Outside entries carry the loft's area rounded to 0.1° for plausibility checks, and count towards standings only when a standing's rules say so.
- **Leaderboards:** per race (club, federation, section and combine result sheets), per bird (its whole race history, including races on linked servers), and per season (`Standings`: ace pigeon, fancier, averages, with scoring rules as data).
- **Server links:** servers connect as equals with one login per direction. Bulletin boards are read live and never stored. Only the bird (to the host) and the race (to the home server) are copied, and only for an entry. The hosting club's official approves each outside entry by hand, the host owns the result, and the home server pulls it back. Disconnecting keeps the copies as a frozen record.
- **Capacity** was tested on SQL Server 2025 LocalDB with 1,000,000 entries (200 races × 5,000 birds):
  - Ranking a race into 11 result sheets took 0.3–0.5 s.
  - Re-ranking after a correction took about 0.15 s.
  - One bird's 200-race history took under 15 ms.
  - An ace-pigeon standing over 10 races of 5,000 birds took under a second.
- **Licensing model (per server):**
  - **One licence per club server** covers the whole installation and every club on it. Whoever runs the server pays. There are no per-club licences, statuses or limits, and no federation cover.
  - **Copies:** the installation login changes at every renewal, so a copied server can't keep renewing alongside the original. The licence's limits are stated plainly: a clock held back, or the program itself rewritten, can't be fully prevented on a machine the club controls.
  - **Signed licences:** every club server holds a licence signed by your licence server. It renews every 14 days and lasts 30, and the renewal sends only the program version, nothing about clubs. If renewal keeps failing: warnings from 14 days before expiry, then 14 days' grace with everything working, then read-only until renewed. Nothing is ever deleted, and a renewed licence restores everything at once.
  - **On the licence server:** `Installations`, `Plans`, optional on/off `Features` (`PlanEntitlements`), `OrganizationLicences` (one current licence per installation) and `LicenceEvents`. Each club server keeps only its `InstallationLicence`, plus `OutboundEmails` and `SmtpSettings` for notices.
  - A new optional feature needs no migration. Plans never change once used; a price change is a new plan.
  - **The licence server** is plain PHP with MySQL on the cPanel hosting, its key a file for now (`PigeonRacers_Domain_Plan.md`, **The licence server**).
  - **Updates:** a club server on Docker updates from its portal (**Update now**): a backup, the database change run by its `updater` service, then a restart (`PigeonRacers_Domain_Plan.md`, **Club server updates**).
- **Current terms:**
  - **Prices are 0** for now.
  - **7-day trial** for every newly activated server.
  - **14 days' grace** after a missed payment.
- **Read-only, never deleted:**
  - When a server stops paying (trial ended, grace over, or cancelled), or its licence couldn't be renewed, every club on it stays readable: everyone can still sign in, see and export all their data **for ever**, but nothing can be created, added, approved or edited. A club can still take back what it shares: a post under Public, its contact details and listing under Public, its board's visibility.
  - Races already under way finish normally (clocking, offline sync, results) for 7 days.
  - **Paying again restores full use immediately, as if nothing happened.** The data is the clubs': it is deleted only if a club asks, or when a member asks for their own personal data to be erased.
- **Notifications by email, to server admins only,** so they are never caught out. Club officials and members get no licence emails; they see a read-only banner in the app only if the server becomes read-only.
  - **Trial:** at the start and 2 days before it ends.
  - **Renewal:** reminders before the paid period ends.
  - **Grace:** day 0, 7 days left, 3 days left, and the day before read-only.
  - **Read-only:** at the start, then weekly for 4 weeks, then monthly.
  - **Payment received:** "welcome back".
  - **Licence renewal:** when under 14 days are left, on grace days 0, 7, 11 and 13, when read-only begins, and when it is renewed.
  - **How they're sent:** through an outbox table (`OutboundEmails`) with duplicate protection, retries and a sending pace limit, at 09:00 in the server's time zone.
- **Email account:** standard SMTP, entered by an administrator on the admin pages (`SmtpSettings`).
  - There is one server account for licence notices. Later, clubs can add their own for emails to their members.
  - A test email must be delivered before new settings are used.
  - **WhatsApp was dropped** on 2 Nov 2026.
  - **Not Azure Communication Services**, whose Email service retires on 30 Sep 2028.
- **Payment provider:** deliberately last.
- **No card data is ever stored.**

## Cross-platform plan (decided; the split is done)

If/when macOS, iOS, or Android support is added, it will be via **.NET MAUI Blazor Hybrid** — confirmed to officially support Android, iOS, Mac Catalyst, and Windows. Linux is explicitly not supported by MAUI and has no credible first-party path, so it's ruled out entirely; a genuinely different, non-Blazor framework (e.g. Avalonia) would be the only route there, and that's a much bigger decision than what's documented here.

**The projects** (the split was done on 4 November 2026):
1. **`PigeonRacers.Shared`** (a Razor Class Library) — holds essentially everything: all `.razor` files, `ToastService`, `DialogService`, `AppDbContext`, entities, migrations, the services and all CSS. `AddPigeonRacers` registers the services every host shares.
2. **The WPF project**, slimmed down to `App.xaml(.cs)` / `MainWindow.xaml(.cs)` and Windows' own adapters, referencing the shared library.
3. **A new MAUI project** (when this happens) — its own thin shell (`MainPage.xaml`, `MauiProgram.cs`), also referencing the shared library.

A fourth host, **`PigeonRacers.Preview`**, shows the shared pages in a browser (interactive server rendering, in Docker's `preview` profile) for looking at and trying the app. It is never given to fanciers: the Windows app is the product.

**Platform-specific adapters** (an interface in the shared library, a small implementation per platform, swapped via DI):
- Clipboard — `IClipboardService`: WPF's clipboard; the browser's in the preview.
- Local file paths — `IAppPaths`: `Environment.SpecialFolder.ApplicationData` on Windows; MAUI's `FileSystem.AppDataDirectory` is the platform-correct equivalent.
- Secure credential storage — `ISecureCredentialStore`: DPAPI on WPF, `SecureStorage` on MAUI; memory only in the preview.
- File dialogs and restarting — `IShell`.
- Bird photos — `IPhotoStore`, decoded with the platform's own image decoder (the preview has none, so no photos).
- Clock detection — `IDeviceSource` (WMI and COM ports on Windows).
- Waking from sleep — the host calls `RaceClock.Resumed()` (Windows' power event).
- Icons — built into the shared DLL as resources, so every platform reads them the same way.

**Also anticipated, not yet scoped**: a mobile-friendly nav (the current dropdown/hover-based bar is desktop-oriented; phone screens likely want a drawer/hamburger pattern instead), per-platform app icons/manifests, and that iOS builds specifically require a networked Mac.

**Database**: no technology change — SQLite via EF Core on every platform, only the file-path adapter above differs.

**The MAUI project is not started, on purpose** — revisit once the core Windows app has a real feature set.

## Critical technical gotchas already solved — don't relitigate these

- **`Sdk="Microsoft.NET.Sdk.Razor"`**, not plain `Microsoft.NET.Sdk` — required for Razor component compilation to work reliably in this WPF host.
- **`<TargetFramework>net10.0-windows10.0.17763.0</TargetFramework>`** — must include an explicit Windows version. Tested bare `net10.0-windows` directly: compiles and even runs fine right up until a `BlazorWebView` is actually instantiated, at which point it throws `FileNotFoundException: Microsoft.Windows.SDK.NET` at runtime. This is a real .NET 10 regression (WebView2CompositionControl), not a style choice.
- **`<RootNamespace>PigeonRacers</RootNamespace>`** explicitly set — workaround for a known Razor bug (dotnet/maui#5861) where a `Components` folder can otherwise collide with C#'s implicit namespace resolution and throw a confusing `CS0234`.
- **`Routes.razor`** (the Blazor `<Router>` component), not `App.razor` — naming it `App.razor` collides with the WPF `App` class in `App.xaml.cs`, since both would compile to `PigeonRacers.App`.
- **Watch for folder names colliding with entity class names** — a `Resources/Pages/Pigeon/` folder once collided with the `Pigeon` entity class the same way (`PigeonRacers.Resources.Pages.Pigeon` vs. `PigeonRacers.Data.Entities.Pigeon`); renamed to `PigeonPages`.
- DI uses a simple `ServiceCollection` built directly in `MainWindow.xaml.cs`, not a full Generic `Host` — deliberate, keeps things simple while still being a real DI container everything (DbContext, ToastService, DialogService) registers into.
- `wwwroot` content sometimes needs an explicit `<Content Update="wwwroot\**" CopyToOutputDirectory="PreserveNewest" />` in the `.csproj` — MSBuild's auto-copy of `wwwroot` can go stale when large numbers of files are pasted in via File Explorer rather than added through Visual Studio (bit us with the 2,000-file icon pack).
- Any file consumed outside the Blazor web view (app/window icons, anything MSBuild/Windows touches directly) needs its own `Content` entry with `CopyToOutputDirectory="PreserveNewest"` and should live outside `wwwroot` — `wwwroot` is specifically for content the Blazor web view serves.
- **A file the app's code reads itself (not through an address) is built in as a resource.** `dotnet publish` and ClickOnce put a class library's `wwwroot` under `wwwroot/_content/PigeonRacers.Shared/`, never beside the program: after the split, the icons and the host page's styles went missing from published builds while ordinary builds looked fine. Host pages load the shared styles from `_content/PigeonRacers.Shared/…`, and a test checks they exist.

## Design system conventions — keep consistent

Clean, white and easy to use. **Light theme only** (no dark theme).

**Fonts:**
- **Saira** for headings, page titles, tab labels and buttons (weights 600–700).
- **Barlow** for everything else (400 for text, 500 for labels, 600 for emphasis).
- **Both are bundled in the app**, never loaded from Google's servers, because the app must work offline. Download them from fonts.google.com ("Get font" → "Download all").
  - Keep `Saira-VariableFont_wdth,wght.ttf` and `Barlow-Regular/Medium/SemiBold/Bold.ttf` in `PigeonRacers.Shared/wwwroot/fonts/`.
  - Ship their `OFL.txt` licence files alongside, as the licence requires.
  - Declare them once in `main.css` with `@font-face` and `font-display: swap`.
  - Fallback stack: `"Segoe UI", Arial, sans-serif`.
- **Numbers:** times, velocities and money in tables use `font-variant-numeric: tabular-nums` so digits line up. Check this once with Barlow.
- **Scroll bars** (owner's request, 12 Nov 2026): thin, without arrows, in `--color-border-strong`; on the dark sidebars a lighter grey, with room kept so the menu doesn't shift.

**Colours:** all of these are CSS custom properties in `main.css`'s `:root`, never hard-coded elsewhere. Every text colour passes WCAG AA contrast (at least 4.5:1) on both white and the surface grey; the ratios below are measured on white.

| Token | Value | Use | Contrast on white |
|---|---|---|---|
| `--color-bg` | `#FFFFFF` | Page background | — |
| `--color-surface` | `#F5F8FA` | Panels, toolbars, table headers | — |
| `--color-border` | `#D7DFE5` | Dividers and card borders | — |
| `--color-border-strong` | `#7A8B99` | Input and checkbox borders | 3.5:1 (meets the 3:1 rule for controls) |
| `--color-text` | `#18232D` | Main text | 15.9:1 |
| `--color-text-muted` | `#586773` | Secondary text, hints | 5.8:1 |
| `--color-primary` | `#006491` | **Kept from the existing brand.** Main buttons, links, active tab, focus ring | 6.5:1 (white text on it: 6.5:1) |
| `--color-primary-hover` | `#004E71` | Hover and pressed states | 9.0:1 |
| `--color-primary-soft` | `#E6F1F7` | Selected rows, highlighted backgrounds | — |
| `--color-secondary` | `#33495C` | Secondary buttons, nav text (slate, like a blue-bar pigeon) | 9.3:1 |
| `--color-accent` | `#D9660A` | Racing orange for icons, markers and badges (favourite, 1st place, "New"). **Not for text.** | 3.6:1 |
| `--color-accent-text` | `#B04F05` | Orange when it has to be text | 5.3:1 |
| `--color-success` | `#1B7A3D` | Saved, verified, clocked | 5.4:1 |
| `--color-warning` | `#9A5800` | Due soon, needs review | 5.6:1 |
| `--color-error` | `#B42318` | Errors, Bin, dangerous actions | 6.6:1 |
| `--color-info` | `#2D5F9A` | Information toasts and notes | 6.5:1 |

**Other rules:**
- **Corners**: single `--radius-base: 4px` variable, used by everything — nav, dropdowns, dialogs, buttons, toasts, toolbars.
- **No box-shadows anywhere** — explicit, repeated instruction. Depth comes from borders and the surface colour.
- **Focus**: every interactive element shows a visible 2px `--color-primary` outline when reached by keyboard.
- **Never colour alone**: status always has a word or icon too (for example "Overdue" plus the warning colour).
- **Tables, buttons and popups** (owner's decision, 5 Nov 2026): one table template in the app and the server, in `parts.css`, the same file in both: a white box, a grey head row and roomy rows. Buttons are white (secondary) or blue (primary). In a table, **Move to Bin** is the bin icon alone, with "Move to Bin" as its hint. Popups are centred at every size.
- **Heading sizes** (`h1`–`h6`) and text utility classes (`.text-small`, `.text-large`, `.text-muted`) are centralized in `main.css` — new pages should use these rather than one-off `font-size` values.
- CSS files are split by concern, one file per system, in `PigeonRacers.Shared/wwwroot/css/` and linked from each host page (`index.html` in the Windows app, `App.razor` in the browser preview) as `_content/PigeonRacers.Shared/css/…`, in this order: `main.css` (theme and type tokens, buttons, notices), `forms.css` (fields and form layout), `popup.css`, `auth.css` (the sign-in look), `parts.css` (tables, cards, pills, banners, tabs, lists and the bulletin board), then the project's own `nav.css` (its frame) and `pages.css` (rules for single pages), and in the app `toast.css` and `icon-browser.css`. **`main`, `forms`, `popup`, `auth` and `parts` are the same files in the app and the server** (owner's request, 10 Nov 2026), with `js/field-help.js`; a test in each project compares them, so a change is made in the app's copy and copied over.
- **Pages use the whole width of the window** (owner's request, 10 Nov 2026), and every page follows the look of Money, Health and the Birds pages: a title row (the heading, what the page is for, and its main button), filters in a card, the list in its own box with its count, ticks, **Export** and Delete, and adding or editing in a popup of a width that suits the form (`popup-narrow`, `popup-form`, `popup-wide`).
- **List or Calendar** (owner's request, 8 Dec 2026; the app only): seven date lists on five pages, the Training log's **Tossing**, **Planned** and **Loft flying**, **Health**, **Money**, **All races** and **Distribution**, have **Show as: List | Calendar** on its own row between the filters and the list's box. Each record sits on the one day its list shows and sorts by (a toss's or race's liberation date, a loft flight's day, a treatment's Given, an entry's or a transfer's date). One result, two views: the calendar draws exactly the list's rows under the same list bar, so the count and **Export** agree; it has no ticks or Delete selected (switching clears the ticks). It looks like the portal's Meetings: the month before and after, **This month**, the computer's first day of the week and language, today saying **Today**. While a search or filter is on, one match is found (the list's first row to begin with), its month shown and its entry marked by weight, a dark border and a search icon, never colour alone; **Previous match** and **Next match** go down the list, across months, and round at the ends. A day shows at most three lines; from four entries, two and **+N more**, which opens the day's entries in the table template. A toss's or race's entry opens its page; the others their Edit popup. Each list remembers its own choice on this computer; a calendar opens on this month, then on the month it was left on until the app closes. No calendar on the other lists, nor on the portal.
- **Cards or List** (22 Dec 2026, decided for William while he was away): lists whose records have a face and are browsed, in the app **Bird Data**, **Archived birds** and Public's **Find a club**, have **Show as: List | Cards** in the same place and control as List or Calendar (`ViewSwitch`); no list has both. **List** is the default, and each list remembers its own choice on this computer, never exported. On the club server's portal, **Clubs** (still opening as **Cards**) and Public's **Find a club** (opening as **List**) have the same switch as two links, **List** then **Cards**, beside the count; the choice lives in the address (`?view=list`, `?view=cards`) and goes with the page's filters and links, and a printed page is always the list. A card is the club tile (`club-grid` and `club-tile` in `parts.css`, `club-grid-narrow` for a bird, so three stand side by side at 1280 by 800): a cover (the bird's photo or the feather; a club's initials, never its logo), a heading with the one link to the record, its tags, the same facts on every card each under its label (one that is missing says so: "No name", "Not shared"), and the row's own buttons in its foot (the bin alone, with its hint). The cards are the list's own records in its order under the same list bar, so the count and **Export** agree; they have no ticks or Delete selected (switching clears the ticks). A long list shows the first 48 and **Show more** with "Showing 48 of N", never endless scrolling; Find a club keeps the server's pages of 50. On a phone the cards go one across and the switch stays. Results, standings, ledgers, logs, a club's pages, the date lists and the bulletin board (cards only) keep one view.
- **User-facing wording**: plain language that names what fanciers recognise ("Bin", "Archive (lock)", "Pedigree only"). Errors say how to fix the problem ("Ring GB-2024-N12345 belongs to 'Blue Boy', which is in the Bin. Restore it?"). Block only impossible data; merely unusual data gets a warning the user can confirm.

## Reusable systems already built (use these, don't rebuild)

- **`ToastService`** (one per window: a singleton in the Windows app, one per browser tab in the preview) — `Toast.ShowSuccess(...)`, `ShowError`, `ShowWarning`, `ShowInfo`. Auto-dismisses after 4s, except an error, which stays until it is closed. Rendered via `<ToastContainer />` in `MainLayout.razor`.
- **`DialogService`** (one per window, like `ToastService`) — `await Dialog.ConfirmAsync("Title", "Message", confirmText:, cancelText:, isDangerous:)` returns `bool`. Rendered via `<ConfirmDialogHost />`, also in `MainLayout.razor`. The v2 Bin confirmation (list what goes to the Bin, offer export first) is built on this.
- **`DropdownMenu.razor`** (`Resources/Components/Forms`) — generalized reusable dropdown/popover. Takes `Label` (text trigger) or `IconName` (icon trigger), plus `Tooltip`, `AlignRight`, `ShowArrow` (default true), and `ChildContent`. `LabelIcon` and `TriggerClass` make a button of it, such as **+ New**. Used by the top bar's + New and its Help/Notifications/Connection icons, and intended for future form pickers too.
- **`Popup.razor`** (`Resources/Components/Dialog`) — the popup every help and the code use, with `HelpPopup.razor` on top of it. It draws outside the app's frame, which goes inert while it is open, and stays centred at every size (owner's decision, 5 Nov 2026), instead of coming up from the bottom on a phone. **Every help opens as a popup** (owner's decision, 5 Nov 2026), on the server too, where `HelpPopup.razor` uses the browser's own popover.
- **`MonthCalendar.razor`** and **`ViewSwitch.razor`** (`Resources/Components/Shared`) — a date list as a month calendar (List or Calendar, under **Design system conventions**): `MonthCalendar` takes the page's shown list (`Items`, in the list's order) with `Date`, `Label` (plain words, never markup, L-17), `Key`, `Details`, `Href` or `OnOpen`, `Filtered`, `Count` and `Month`/`MonthChanged`, over `Services/CalendarMonth.cs`; `ViewSwitch` is parts.css's `segmented` as radios. `Services/ListViews.cs` keeps each list's choice in `AppSettings` (`View.*`, this computer's own) and its month in memory. Their styles are the `month-*` block of the shared `parts.css` (the same file on the club server and the customer portal); the bell's small calendar keeps its own (`nav.css`).
- **`Icon.razor`** (`Resources/Components/Shared`) — `<Icon Name="trash" />`. Reads the matching `.svg` built into `PigeonRacers.Shared` (cached after first read). Browse available names at the in-app `/icons` page (paginated, 48 at a time, click-to-copy).
- **A page's buttons** sit in its own title row (`title-row`), beside the heading.
- **`ConnectionStatusButton.razor`** (`Resources/Layout`) — icon-only dropdown: green wifi when signed in to a reachable club server, red wifi-off otherwise. Its popover shows each connected club as signed in (until when), signed out (with **Sign in to …**, which opens that club's sign-in on the Club page), or out of reach. Checked at start-up in the background, every 5 minutes, on network changes and with **Check now**.

## Folder structure (current)

```
PigeonRacers/                       ← the owner's working folder
├── CLAUDE.md, .claude/commands/    ← instructions and commands for coding agents (read from this folder)
├── agent/                          ← the project's agents (builders, deciders, coordinator), their board and their test tools
│                                     (.claude/agents is a link to it)
├── Builds/                         ← everything built to hand out: app/<version>/ the installers, server/ the update packages
├── checked/                        ← what was tested and why: each round's results, and the list of every check and its tool
├── Scope & other/                  ← everything that isn't a program
│   ├── docs/                       ← the design documents (the source of truth) and the EULA
│   ├── Research/                   ← the research of 30 Nov 2026: Pigeon Racing/ (the sport) and Software/ (building and running it)
│   ├── Feedback and reviews/       ← a fancier's feedback, the changes of 8 Dec 2026 with their questions, the project review
│   ├── new Logo/                   ← the brand kit (logos, favicon, guidelines) the app and server logos come from
│   ├── Login Bg Images/            ← the original photos for the sign-in pages
│   ├── guide/                      ← how to set the sites up on the cPanel hosting
│   └── archive/                    ← finished or replaced papers and the retired design tools, kept for reference
├── Pigeon Racers Club/             ← the club server (its own git repository)
│   ├── PigeonRacers.Club.slnx, global.json, Directory.*.props, PROGRESS.md
│   ├── src/PigeonRacers.Server/    ← one ASP.NET Core 10 program: the API and the admin portal
│   │                                 (Api/, Components/ for the portal pages, Data/, Hosting/, Migrations/, wwwroot/)
│   └── tests/PigeonRacers.Server.Tests/ ← MSTest against SQL Server LocalDB
├── docker/                         ← the club server on Docker (its own git repository)
│   ├── compose.yaml, server.Dockerfile, new-secrets.cs, README.md
│   ├── compose.azurite.yaml        ← Microsoft's storage emulator, for trying Azure Blob Storage (testing only)
│   ├── preview.Dockerfile          ← the browser preview of the app (compose profile "preview")
│   ├── sql/                        ← database setup and SQL Server's TLS settings
│   └── secrets/                    ← passwords and certificates, never committed
├── licence.pigeonracers.org/       ← the licence server, PHP and MySQL (its own git repository): public/ is the document root, private/ the code
├── downloads.pigeonracers.org/     ← the downloads (site/, the document root) with the signed release feeds, and the release tools (its own git repository)
├── pigeonracers.org/               ← the website, static but for its contact form (its own git repository): site/ is the document root, site-private/ the form's code and settings beside it
├── portal.pigeonracers.org/        ← the customer portal, PHP and MySQL (its own git repository): public/ is the document root, private/ the code
└── Pigeon Racers Local/            ← the local Windows app (its own git repository)
    ├── global.json                 ← SDK 10.0.100 with latestFeature
    ├── Directory.Build.props       ← code analysis, NuGet Audit (its warnings fail Release builds)
    ├── Directory.Packages.props    ← every package version (Central Package Management)
    ├── PigeonRacers.slnx
    ├── PROGRESS.md                 ← what is built, how it was verified, open questions
    ├── src/PigeonRacers.Shared/    ← the pages, data and services every host shares (Razor Class Library)
    │   ├── Routes.razor            ← Blazor Router (kept at root, not in a "Routes" folder — see gotchas)
    │   ├── _Imports.razor
    │   ├── Data/                   ← AppDbContext, AppSettingsStore, ClockCatalog, model conventions
    │   │   ├── Entities/           ← BaseEntity, SoftDeletableEntity, ISoftDeletable and the tables
    │   │   └── Configurations/     ← each table's checks, indexes and link kinds
    │   ├── Migrations/             ← only ever add (build-time test)
    │   ├── Services/               ← the rules and the work, one service per area (pigeons, breeding,
    │   │                             racing, money, Bin, backups, reminders, clock detection, …),
    │   │                             AddPigeonRacers, and the platform adapters' interfaces
    │   ├── Icons/bootstrap-icons-1.13.2/ ← about 2,000 SVGs, built into the DLL, not trimmed
    │   ├── Resources/
    │   │   ├── Components/ (Dialog, Forms, Shared, Toast)
    │   │   ├── Layout/ (MainLayout, AppNav, Sidebar, TopBar, BirdSearch, BottomBar, NotificationBell, ConnectionStatusButton, ClockDetectionNotice)
    │   │   └── Pages/ (Home, Notifications; PigeonPages/, RaceManagement/, Club/, Tools/ with SettingsPages/)
    │   └── wwwroot/
    │       ├── fonts/              ← Saira and Barlow with their OFL licences
    │       ├── licenses/           ← the Bootstrap Icons licence
    │       └── css/ (main, forms, popup, auth, parts: shared with the server; nav, pages, toast, icon-browser)
    ├── src/PigeonRacers/           ← the Windows app
    │   ├── App.xaml/.cs, MainWindow.xaml/.cs (DI setup)
    │   ├── Assets/PigeonRacersLogo.ico ← app/window icon, outside wwwroot on purpose
    │   ├── Services/               ← Windows' adapters: DPAPI store, file dialogs, photos, clipboard, paths, devices
    │   ├── Properties/PublishProfiles/ ← ClickOnce profiles, no longer used (the installers replaced them)
    │   └── wwwroot/index.html      ← the host page, with the Content Security Policy
    ├── src/PigeonRacers.Preview/   ← the browser preview (ASP.NET Core): App.razor, Program.cs, its stand-ins
    ├── installer/                  ← the Windows installers: PigeonRacers.iss (shared), PigeonRacers-x64.iss,
    │                                 PigeonRacers-x86.iss and build-installers.ps1 (build/ and redist/ never committed)
    └── tests/PigeonRacers.Tests/   ← MSTest: schema checks, rules, services and source rules
```

## Nav structure (current)

The owner's layout (`PigeonRacers Navigation.pdf`, 4 Nov 2026), with the design system's own square corners and no shadows. `AppNav.cs` holds the list.

**The sidebar:** dark like the portal's, headed by the logo with PigeonRacers and "Desktop app" over a line (owner's request, 12 Nov 2026). Home · Birds (Bird Data, Pedigree, Distribution, Band Ranges, Archived birds) · Breeding (Breeding System, Progeny) · Health, with the number due · Training (Training log, Fitness, Liberation map; 15 Nov 2026) · Races (All races, Your birds' results, Season reports, Liberation points, Teams, Calculators) · Money · Club (My clubs, Bulletin board, Upcoming races, 18 Nov 2026, and Public, 20 Dec 2026), and at the bottom Bin · Logs · Import & Export · Settings, which stay there however many groups are open. A group's pages sit further in than its name, on a line from its icon, like files in a folder. **Inside a club** (owner's sketch, 9 Nov 2026) the sidebar shrinks to a strip of its icons and the club's own menu comes over the rest, headed by a back arrow to My clubs and the club's name, so it's plain the work is the club's; any icon, or the back arrow, leaves it.

**The top bar:** search birds by ring number or name (Ctrl K, live results, Enter for every match) · Connection status · Notifications · **?**, a small menu (owner's request, 12 Nov 2026): Help (the website's docs, pigeonracers.org/docs, in the browser; owner's request, 17 Nov 2026), Take a tour, and Updates (Settings, Updates; 13 Nov 2026). The advice to turn on BitLocker (L-04) is on Settings, Backups, so it reads offline. **The welcome tour** (app only): a welcome and 7 short steps (Birds, Breeding, Health, Races, Club, the search, the ?), each ringing its part of the screen with its card beside it; Next, Back and Skip on every step, Escape and the arrow keys too. It shows by itself once on a computer, until finished or skipped, and again from Take a tour (see the local design, **The welcome tour**). There is no + New (owner's request, 11 Nov 2026): each page has its own Add button, and Home has Quick add.

**Home:** Needs your attention (treatments due, eggs due to hatch in the next 7 days, the next race, and Training: birds not back from a toss, else the next planned toss, with the last 7 days' tosses and loft minutes); At a glance (birds in the loft by sex, pairs together, this season's races with birds sent and clocked, and the best placing, training tosses left out); Shortcuts (the quick adds, Pedigree, your birds' results, Calculators and Back up) beside the latest three races your birds flew. All from this computer's records, so it works offline.

**A phone-sized window:** the sidebar becomes tabs along the bottom (Home, Birds, Breeding, Races, More). A tab with several pages, and More (Health, Training, Money, Club, Bin, Logs, Settings), opens a sheet. Home's figures go two across.

What the less obvious items hold:
- **Reports** is a season summary: for one season, each bird's races, birds clocked, best placing, best coefficient and average velocity (the total distance over the total flying time, never the mean of the velocities), with loft totals. It can grow later.
- **Distribution** is the `Transfers` table: birds in and out (purchases, sales, gifts, loans, club distributions, losses), including "On loan until…" and "Borrowed, return by…". A sale, gift, trade, loss or theft opens the handover popup, a step form: a sale's price for Money first, then the status, Archive, a pedigree certificate and a file for the new owner, and telling your clubs it has gone.
- **Bin** restores and empties; each item says where it came from (Bird Data, Breeding System, Health, Money and so on), and the list is filtered by it. **Calculators** (distance, velocity, coefficient, expected arrival, speeds, positions and breeding dates) are under Races, in four tabs (Distance, Speed and time, Placings, Breeding), each answer with **Copy**.
- **Logs** (owner's request, 9 Nov 2026) looks like the server's Logs: Club sign-ins and an Error log (what you change isn't logged, owner's decision, 12 Nov 2026), with filters, ticks, Export, Delete and an entry's details as a popup. Kept on this computer for 90 days (see the local design, **Logs**).
- **Export** (owner's request, 10 Nov 2026): each list of records exports what its filters show as CSV or JSON, and **Export, Everything** writes one JSON file of the loft's records. Notes, money, people and where the loft is go only when ticked in (L-06). A CSV separates its values with a comma, or with a semicolon when chosen, for a spreadsheet that shows each line in one cell (the app remembers the choice; the portal's Export and its logs ask each time).
- **Import & Export** (owner's request, 11 Nov 2026), between Logs and Settings, has two tabs, **Import** first: Import brings JSON files exported from PigeonRacers back in, several at once, chosen or dropped, each record through the forms' own rules; each record and link is found by its id, so a record already here is never added twice, even renamed, and where a file has it differently the person chooses **Keep**, **Use imported** or **Keep the newer**, for one or for the rest. Import adds and changes; it never deletes. Export (moved from Settings) writes everything in one file (every list, certificates, clocks and your own clock models, race weather, clock variations, breeder evaluations and your settings; to move photos too, use a backup), pedigrees and race records. A backup is made before an import, and put back if it stops (see the local design, **Import & Export**).
- **Settings** has tabs: General (units, the coefficient, currency, days in the Bin), **Notifications** (reminders on the computer and by email, and what each club tells you), Lofts, Clocks, Backups (each to restore or download as a zip, and a file to restore from; the last restore, who did it, is shown there and for a week on Home), **Variables** (owner's request, 12 Nov 2026: the forms' lists, a sub-tab each, your own values to add, change or delete and your clubs' to see; see the local design, **Settings, Variables**), and **Tools** with three sub-tabs: **Sample records** to add or remove; a **Health check** of the records, the app, the network and USB, which puts right what it safely can after a backup and otherwise gives the error to copy; and a **Factory reset**, the last resort, which goes ahead only once its backup is saved outside PigeonRacers and checked, and keeps the backups (see the local design, **Reliability**).

The status icons are icon-only, with no arrow, and open a small popover on click.

**The club server's portal** follows the same layout: a dark sidebar (Overview, Race days, Clubs, Members, then **Public** for everyone signed in (owner's request, 20 Dec 2026), and at its foot under a line, Bin, Logs and Settings; a club official sees only Overview, Clubs with their own clubs, Members and Public; a member, with two-step verification, only the Overview, Public and their own clubs' pages, as the app shows them (owner's decision, 19 Nov 2026); inside a club, the same strip of icons and the club's own menu as in the app), a top bar with the server's name, the licence, a bell whose panel down the right lists what needs you, and the person's menu (Your account, Help, Signed-in devices, Sign out), a rail of icons on a tablet and a drawer on a phone. **Logs** (Sign-in log, Audit log, Error log) and **Settings** (Licence, Email, Server links, Storage, System info) are pages with tabs. An entry's details open as a popup. Inside a club the menu reads Overview, Races, Training (15 Nov 2026), Birds, Members, About the club (tabs: Contact and hours, Rules, Policy), Meetings, Bulletin board, Bin, Settings (owner's request, 10 Nov 2026). The lists have **Export**; entries can be deleted from the sign-in and error logs, never from the audit log. See the server design's change log.

Every item has its screen. The bell opens a panel of reminders by day with a calendar at its foot, and **All reminders** (`/notifications`) has the rest. Reminders also pop up as Windows notifications, and the club server can email them (see **Email**). The connection icon shows each club's connection (club design, **What the user sees**).

**The Club menu** (club v2, built):
- **No club connected:** it opens "Connect to your club".
- **Connected and offline:** it **stays visible**. Live pages explain that they need a connection, while **Offline race day** and **Backups** keep working.
- **Signed out** (the app was closed without Remember me, or 30 days have passed): one "Sign in" button. Offline race day keeps working.
- **Server read-only** (its licence isn't active): everyone sees a banner, with viewing and export still working. There are no club-level payment banners, because licensing is per server.
- **Hiding the menu offline was rejected.** That would also hide offline race day, which only exists for when there's no signal.

## Role model (built with the club server's accounts)

No-account/local-only users get full local functionality forever; `Member` = same plus club sync eligibility; `ClubOfficial` = has all the tools of the clubs they're listed at, on the app and the server's pages. Roles are **per club**: one person can be an official of several clubs, and a club can have several officials. Only a server admin makes someone an official or takes it away, and a club always keeps one. Joining a club with its code waits for an official's approval, and clubs can create racers who claim their profile later. The people who run a server use `PlatformRole` (`ServerAdmin`), who see everything and step in when a club can't sort something out, and your own licence-server staff have separate accounts. A regional union's officials run the union as any club's officials do, and can only read its member clubs, without contact details; a national body's officials run its page and post to everything under it. The server checks every role. Officials and server admins must use two-step verification. Officials and server admins can change a member's phone number and address, and the member is emailed. A suspended member can only download their data, and after 30 days the membership ends, with the account too if it was their last club. See the server design's **Who can do what** and **Suspending a member**. A first-run choice is still only planned: "Log in" vs. "Not part of a club — continue here," the latter remembered permanently once chosen.

## Deferred — designed on paper, not yet built

**Sync**: local SQLite stays source of truth offline; a future outbox-pattern `BackgroundService` pushes owned records to the club API once built. Not started, and not designed in detail yet. Club pages themselves are live and never synced; the one thing kept is each club's logo, asked about at most once a day by its ETag (owner's request, 12 Nov 2026; club design, **Club logos on this computer**). Offline race day has its own manual, repeat-safe sync (club v2).

**Cross-platform (MAUI)**: see "Cross-platform plan" above. Not started.

## What's next (as of this brief)

**The local Windows app is built** (November 2026, following `build-local-app.md`, now in `Scope & other/archive/`, to the end of Phase 8): every table in `PigeonRacers_DB_Design_v2.md` with its checks and screens, backups and restore, the Bin, clock detection and reminders. `Pigeon Racers Local\PROGRESS.md` records what was verified and how.

Before the first release:
1. **Owner decisions:** the code-signing certificate, and the hosting details still open in `PigeonRacers_Domain_Plan.md` (see **Open decisions**).
2. **Checks only the owner can do** (listed in `PROGRESS.md`):
   - A second Windows user (L-01, L-03).
   - The real Benzing, TauRIS and Unikon clocks (L-40).
   - A reminder's Windows notification in the installed app, and a reminder email from a club server to a real mailbox (L-44, S-69).
   - Uninstall and reinstall (L-08), and restore on a clean computer (L-10).
   - F12 in a Release build (L-21), and the app with the network unplugged (L-19).
   - Ticking `PigeonRacers_Security_Checklist.md` against a real build.
3. **Every month:** the package checks under **Version rules**, after Patch Tuesday.

**Now: pigeonracers.org** (`PigeonRacers_Domain_Plan.md`, 13 November 2026): the licence server, the downloads and their signed feeds, the app's and the club server's updates, the website, and a guide to setting them up on cPanel. Progress is in `Pigeon Racers Club\PROGRESS.md`.

**Before that, the club server** (`PigeonRacers_ClubServer_DB_Design.md`), started on 3 November 2026 and run in Docker. Its plan and progress are in `Pigeon Racers Club\PROGRESS.md`. The order of work, agreed with the owner:
1. Get everything ready: the server's frame, accounts, activation and email.
2. Connect the app and the server, and check that the data arriving on each side is correct.
3. Then the functionality.
4. Then styling, performance (for example ranking large races faster) and security hardening. Security best practices are followed from the start, so hardening later is small.

## Open decisions (owner to decide)

- **Local app:**
  - Encrypting the database file (SQLCipher: needs a key-management story).
  - Multi-loft support.
  - Egg fostering.
  - A deletion log for sync.
- **Club features:**
  - Registering a new bird offline on race day.
  - Allowing more than one clocking device per club per race.
  - How long offline backup files are kept.
- **Club server:**
  - Real prices and plan tiers (0 for now).
  - A free tier for very small clubs.
  - Payment provider and sales tax/VAT (deliberately last).
  - A more secure email option later (an email service's HTTPS API), and "Sign in with Microsoft" if Microsoft mailboxes must be supported.
  - Other federation rule keys, such as velocity limits (night hours and the coefficient choice are built).
  - How long temporal history is kept.
  - Whether hosting clubs accept arrival times forwarded from a linked server (the design's default), or insist on reading the clock themselves.
  - Recording or taking entry fees for outside entries (for now, officials approve once paid outside the system).
  - A written promise that self-hosted servers get a final version without licence checks if your licence server ever closes.
  - What to offer a customer who can't run SQL Server (2 GB of memory, x86-64): PostgreSQL would break the first-party rule.
- **Public** (the app's Club group and the portal, 20 Dec 2026):
  - Later: a Standings tab; pictures on public posts; a "find a club" page without signing in; a download on the public web board; a season in one file.
- **Clocks:**
  - Confirm the model lists with each maker.
  - Get makers' data formats, and check federation approval, before reading race times directly from clocks.
  - Decide whether members' clocks are registered with the club server.
- **Distribution:**
  - The hosting details in `PigeonRacers_Domain_Plan.md`, **Still open** (the cPanel plan's limits, the CA for CAA records, a separate account for `licence.`).
  - Which code-signing certificate to buy (owner, 13 Nov 2026: not yet; 17 Nov 2026: later, the build ready for it). Azure Artifact Signing is open to individuals only in the USA and Canada, so for now it means an OV certificate, on a hardware token or a certificate company's cloud signing, as certificates' keys must now be.
  - Whether to publish through the Microsoft Store later.

## Verification

The design rules are checked by the programs' own tests, which run on every change (`dotnet test`):

- **The app** (`Pigeon Racers Local`): each table's checks and partial unique indexes are refused against a migrated SQLite database, the local database only ever grows (a build-time test), and the services' rules.
- **The club server** (`Pigeon Racers Club`): against SQL Server LocalDB, including the cross-club access, permission-table and link-scope tests (R-04).

The design tools of 2–4 November 2026 (`verify_v2_schema.py`, `verify_logic.py`, `verify_server_schema.sql` and the viewer builder) were retired on 13 Nov 2026 and kept in `Scope & other/archive/design-tools/`. They no longer match the design, so they aren't run.

## Change log

- **2026-11-02 — Database design review.**
  - **Designs:** v2 of the local and club designs, with 55 findings fixed, one of them critical (executable `.sql` backups). New club server design: SQL Server confirmed, plus licensing tables. Schema-change rules for both the device and the server.
  - **Tools:** HTML viewers and self-check scripts added in `design-tools/`.
  - **This brief:** added the documentation map, the settled data rules, security rules, the club server and licensing summary, next steps, open decisions and verification. Updated the requirements and the planned Club menu.
- **2026-11-02 (second revision) — Owner decisions applied.**
  - **Local database:** it now only ever grows, so any app version can always use any database. This replaced the read-only guard.
  - **App updates:** automatic, through ClickOnce. MSIX was set aside because of the `%AppData%` deletion risk.
  - **API:** API-only access confirmed, with its input-handling rules.
  - **Licensing:** prices 0, a 7-day trial and 14 days' grace. Read-only access for ever after a club stops paying, with full use back on payment. Email and WhatsApp licence notifications added.
  - **Design system:** Saira and Barlow, bundled locally. White background, light theme only, and a new palette checked for accessibility (`#006491` kept as primary). The HTML viewers were restyled to match.
  - **Tech stack:** versions confirmed (.NET 10 LTS stays: .NET 11 is not out yet and is short-term; Bootstrap Icons 1.13.2 available). Version rules added.
  - **Providers:** Azure Communication Services ruled out (retirement announced).
- **2026-11-02 (third revision) — Email only, and a security checklist.**
  - **WhatsApp removed.** Notifications are email only, over standard SMTP that the user (local app, Settings → Email) or the administrator (server admin pages) sets up. Encryption and a password sign-in are always required.
  - **Microsoft mailboxes:** documented as unsupported, because they require OAuth.
  - **New:** `PigeonRacers_Security_Checklist.md`, with the local app first, then the server, then a release gate.
  - **Server design:** new `SmtpSettings` table, and `OutboundMessages` renamed to `OutboundEmails`.
  - **Local design:** optional email reminder columns on `Notifications`.
  - **Checks:** both self-checks updated.
- **2026-11-02 (fourth revision) — Clocks, two-step sign-in, Remember me, and current-version documents.**
  - **ETS clocks:**
    - Built-in catalogue (`ClockModels`): Benzing, TauRIS, Bricon, Unikon, Mega, Tipes and Vizion. Users can add their own models.
    - Your own clocks (`Clocks`), with `RaceEntries.ClockId`.
    - Plug-and-play detection that never writes to a clock, plus a manual option.
    - Clocks in use now: Benzing, TauRIS and Unikon.
  - **Two-step sign-in:** authenticator codes (TOTP), required for Admins, ClubOfficials and staff.
  - **Remember me:** 30 days from signing in, never extended (`UserSessions`, enforced by database checks).
  - **v1 documents removed.**
    - The local and club designs were rewritten to describe only the current design, each with a dated change log.
    - The original review findings are kept as the oldest change-log entry.
  - **HTML viewers:** they now show the current design with a **Change log** tab. The builder enforces the change-log rules.
  - **Checks:** the self-checks pass, 115 on SQLite and 64 on SQL Server.
- **2026-11-02 (fifth revision) — Self-hosting, signed licences, server links and leaderboards.**
  - **Hosting:** the club server runs on Azure, a Windows server or Linux with Docker, and clubs may host their own. SQL Server 2025 Express (free, 50 GB) is the low-cost database.
  - **Signed licences:** renewed every 14 days, valid for 30, then 14 days' grace, then read-only until renewed. Licensing tables moved to a separate licence server that only you run.
  - **Server links:** servers connect as equals, with one login per direction, live bulletin boards, outside entries approved by hand, and results pulled back.
  - **Leaderboards:** season standings (ace pigeon, fancier, averages) alongside the per-race result sheets and per-bird history.
  - **Viewers:** a third page, `PigeonRacers_ClubServer_Schema.html`, shows the club server's 34 tables. The club page shows only the 4 tables kept on the device.
  - **Checks:** the SQL Server self-check grew to 122 checks, and the security checklist to 108 items.
- **2026-11-02 (sixth revision) — Accounts, profiles, permissions and review fixes.**
  - **Accounts:** first server admin and access recovery only from the server machine. Profiles with names, phone and a re-encoded picture. Clubs create racers who claim them with an emailed code. Joining with the code waits for approval.
  - **Permissions:** a table by role; `ServerAdmin` can do anything in a club on the portal.
  - **Boards:** opt-in for linked servers and a public read-only web page.
  - **Race integrity:**
    - Verified lofts for entries.
    - Monotonic clocking that survives Windows' clock resync.
    - Bird links by the app's ID, not the ring number.
    - `Reverify` status and retirement reasons.
    - Rough loft areas for outside entries.
    - Outside birds kept out of standings unless a standing's rules say otherwise.
  - **Licence:** a new installation login at every renewal against copied servers, and the licence's limits stated plainly.
  - **Device:** `ClubConnections` keyed by server + club, with one sign-in per server.
  - **Fixes:**
    - .NET 10 support ends 14 Nov 2028.
    - Disk 60 GB, and shared hosting ruled out.
    - DNS-rebinding checks at connect time.
    - Erasure wording (S-39).
    - Vincenty wording and the soft-delete exceptions.
  - **Checks:** SQL Server 157, SQLite 120, the new logic check 30, and the security checklist now has 119 items. See `PigeonRacers_Checks.txt`.
- **2026-11-02 (seventh revision) — Licensing per server, and second-review fixes.**
  - **Licensing is per server:**
    - One licence per installation covers every club on it, and whoever runs the server pays.
    - Removed: per-club licences and statuses, per-club limits, federation cover, `LicensedOrganizations`, and the club list in the renewal.
    - The 7-day trial and 14-day grace are the server's.
    - Licence emails go to server admins only, and there are no club-level payment banners.
  - **First server admin:** not claimed until the setup link is used. The `Users` check allows a server admin with no club.
  - **Erasure:** a separate maintenance login (`CONTROL` on `RegisteredPigeons` and its history table only) pauses system versioning.
  - **Outside entries:**
    - The 8 km comparison is a sanity check, not an integrity control.
    - Races can require lofts verified by the home federation.
  - **Offline ring corrections:** compared on the next connection and decided by the owner, with nothing stored on the device.
  - **Row-level security for people:** `Users`, `UserSessions` and `ProfilePhotos` are visible to the person, and to officials of clubs they belong to. Display names come only from `dbo.GetDisplayNames`.
  - **Permission table:** rows for suspending or removing a member, creating stations, and appointing a club's first Admin.
  - **Approve as existing racer:** the club-managed profile is deleted only if it has no other memberships.
  - **Checks:**
    - SQL Server 171, SQLite 120, the logic check 42, and the security checklist 119 items.
    - The scratch database is now owned by `sa`, for computers away from their Windows domain.
- **2026-11-02 (eighth revision) — Nav: Distribution, Tools and Settings.**
  - **Distribution** (Pigeon menu) is the `Transfers` table: birds in and out, with loans shown as "On loan until…" and "Borrowed, return by…".
  - **Tools** becomes a menu: Bin (restore and empty), Export (personal data off by default), calculators (distance, velocity, coefficient) and the Icons browser, which leaves the top bar.
  - **Settings** holds units, currency, backups and restore, clocks and email.
- **2026-11-02 (ninth revision) — Emptying the Bin by hand.**
  - **Tools → Bin** can delete selected items or empty the whole Bin before the 60 days are up.
  - Whole batches only, together with any older items that still need them, after a dangerous confirmation and an automatic backup, removed the same way as the purge. Details in `PigeonRacers_DB_Design_v2.md`, **Emptying the Bin by hand**.
- **2026-11-02 (tenth revision) — Restore wording.**
  - `PigeonRacers_DB_Design_v2.md`, **Restoring**: a batch can only need a record from a batch binned **later**, not an older one (when it was binned, everything it pointed at was still active). The example was corrected.
  - The `design-tools\` viewers are no longer regenerated; William uses them only to view the design.
- **2026-11-03 (eleventh revision) — Ring series, and Reports.**
  - `PigeonRacers_DB_Design_v2.md`: ring batches get an optional **Series** typed by the user (`N` on RPRA rings such as `GB26N12345`, a club code on AU and IF rings), and ring numbers are normalised so the same ring typed different ways is one ring. Details in its change log, **Ring series**.
  - **Pigeon › Reports** is a season summary per bird, with loft totals.
- **2026-11-03 (twelfth revision) — The local app is built.**
  - The local Windows app is complete through Phase 8 of `build-local-app.md`. **What's next**, **Folder structure** and **Nav structure** now describe the built app, and Bootstrap Icons is at 1.13.2.
  - Monthly check: SDK 10.0.403 and runtime 10.0.14 are the latest. `dotnet list package --outdated` and `--vulnerable --include-transitive` found nothing.
  - **Email failure reasons:** when a mail server hangs up without a reason (Gmail does after a wrong password), Settings shows a plain explanation, because `SmtpClient` carries on after a refused sign-in. Details in `PigeonRacers_DB_Design_v2.md`, **Email failure reasons**. Checklist item L-24's check says the same.
- **2026-11-03 (thirteenth revision) — The club server starts.**
  - The club server is being built in `Pigeon Racers Club\`, on Docker (`docker\`). **Folder structure** and **What's next** describe it, with the order of work agreed with the owner.
  - **QR codes for sign-in:** QRCoder is an approved exception to the first-party rule, for authenticator QR codes on the club server. The open decision is closed.
  - **A temporary PHP test licence server** at `pigeonracers.createdbywilliam.co.za` stands in for the real licence server while the club server is built. Details in `PigeonRacers_ClubServer_DB_Design.md`, **The licence server**.
- **2026-11-04 (fourteenth revision) — Owner decisions on results.**
  - **Names in results:** everyone who sees a published result, standing or board sees each owner's display name and club, and nothing else about them (from `dbo.GetDisplayNames`, as designed).
  - **Revoking an offline checkout:** server admins can do it from the portal, as well as a club's admin for its own club. Checklist item S-17 updated.
  - **Standings are exact:** `StandingLines.Score` keeps 6 decimals, like each coefficient.
  - **SkiaSharp** is an approved exception, for profile pictures on the club server. Pictures are kept in the database, or in Azure Blob Storage if a server admin chooses (new `PictureStorage` table).
  - **The public web board** is offered, off for every club until its admin turns it on.
  - **Azure Blob Storage can be tried in Docker** with Microsoft's storage emulator (Azurite), for testing only. Saving the choice checks the server can use the container.
- **2026-11-04 (fifteenth revision) — The app's pages in a shared project, and a browser preview.**
  - The split in **Cross-platform plan** is done: `PigeonRacers.Shared` holds the pages, data, migrations and services; the Windows app keeps its window and Windows' adapters. Nothing changes for fanciers, and the local database is untouched.
  - **Browser preview** (`PigeonRacers.Preview`, the Docker profile `preview`, https://localhost:8444 on this computer only) shows the app's pages in a browser, for looking and trying. It has its own test records; choosing files needs the Windows app.
  - **Icons are built into the app** instead of read from a folder, because published builds put a library's files elsewhere. **Folder structure**, **Reusable systems** and the gotchas describe it; checklist item L-19's wording follows.
- **2026-11-04 (sixteenth revision) — Erasure without rewriting history (owner's decision), backups and retention.**
  - **Owner names stay out of history:** a host no longer copies an outside owner's name onto the bird; results show it from the entry request, which keeps no history. SQL Server can't pause versioning on a table under row-level security, so the maintenance login is removed. Checklist items S-04 and S-39 updated.
  - **Erasure** is done by a server admin on the portal, and travels to linked hosts for 30 days.
  - **Backups** run in Docker as their own login (full nightly, a differential every hour, the newest 10 of each kind kept, monthly restore test), and the retention rules run daily.
- **2026-11-04 (seventeenth revision) — The club server's basic functions.**
  - **Seed lists** for a club's country, time zone and currency, offered to search in the portal.
  - **A forgotten password** is reset with an emailed code (not for staff), as S-12 needs.
  - **A club's admin can export its data** as one file, also on a read-only server; personal data only when asked.
  - Officials edit, transfer, retire and restore birds; a federation's officials verify its member clubs' lofts. The club server design's change log has the details.
- **2026-11-04 (eighteenth revision) — Deleting an organisation (owner's decision).**
  - An organisation's data is deleted at its request by a command on the server machine (`admin delete-organization`), run with the migration login after its final export, history included. It is refused while other organisations rely on its records. The forgotten-password flow is confirmed.
- **2026-11-04 (nineteenth revision) — Club logos (owner's request).**
  - Each club, federation or one-loft race can have a logo, set by its admin or a server admin, checked like profile pictures and kept as a PNG. Where the apps show it is decided later.
- **2026-11-04 (twentieth revision) — Licence emails built.**
  - Server admins get the licence emails in the club server design's table, from 09:00 in the server's time zone (`Server:TimeZone`). Each series sends only its latest stage, so a server that was off sends one up-to-date email.
- **2026-11-04 (twenty-first revision) — Alerts.**
  - The club server logs JSON lines with each request's trace ID, and emails its server admins when failed sign-ins, server errors, refused requests or failed emails spike (S-43). Deleting an organisation is the one job that uses the migration login outside deployment (S-04).
- **2026-11-04 (twenty-second revision) — SSL/TLS for email (owner's request).**
  - The app and the club server send email by SSL/TLS (port 465, recommended) or STARTTLS (port 587), with their own small mail client on .NET's `SslStream`, because `SmtpClient` can't do SSL/TLS. The club server now connects to the exact address it checked. Checklist items L-22, S-27 and S-30 updated.
- **2026-11-04 (twenty-third revision) — The app's club screens.**
  - Joining by invitation, a forgotten password, invitations and changed terms on the Club page, **Your account** (with signed-in devices), and for officials and admins **Members** (with **Kept by the club**, was The club's racers) and **The club's register** (with the pick lists). The club design's change log lists them.
- **2026-11-04 (twenty-fifth revision) — Sign-in log, adding people to clubs, moving accounts (owner's requests).**
  - **Club server:** the portal's nav grouped (Logs, Settings); a **Sign-in log** (table 39) of every try from the portal and the app; club admins and server admins put someone with an account straight into a club, who agrees to its terms first; an account's records move into another account by request, proof from both accounts, a day's wait and a server admin's approval (table 40). The server design's change log lists them. Checklist items S-12, S-17 and S-43 updated.
  - **App:** adding a member, a club that added you, and moving your records; the connection button turns green as soon as you sign in. The app's calculations were checked against the design and federation practice (velocity, coefficient, Vincenty distance, hatch date, wind, units): all correct.
- **2026-11-04 (twenty-fourth revision) — The error log, the Users page, sample records and the connection button (owner's request).**
  - **Club server:** an **Error log** on the portal (table 38: every warning, error and crash with when, where and the reference people see, 90 days) and a **Users** page (add staff with a setup link shown once, correct names and phones, staff roles, block sign-in). The server design's change log lists them. A fault on a portal page now shows the portal's error page instead of a blank one. Checklist items S-17, S-43 and S-59 updated.
  - **App:** **Sample records** under Settings, General (a loft, ten birds, a pair, treatments, three races with results, money), removed again in one go; the connection icon shows each club's connection; Remember me survives starting offline. The club design's change log lists them.
- **2026-11-04 (twenty-sixth revision) — The owner's layout, and race options (owner's decisions).**
  - **Layout:** the app and the portal follow `PigeonRacers Navigation.pdf`: sidebars, top bars, Home's Needs your attention, phone tabs and the portal's drawer. The PDF's rounder corners and soft shadows are not followed: the design system's 3px corners and no shadows stay.
  - **Signing in:** the code in its own popup; a computer remembered for 90 days in the app (table 41); the code again to add a club; the portal always asks.
  - **Races:** coefficients per 100 or per 1,000 birds, chosen by each club and in the app; night hours for races over more than one day; clock variation with the clocks used listed per race (local table 23); **Add to my race records** for a club result. Closes the local design's open decisions on night hours and linking club results.
- **2026-11-04 (twenty-seventh revision) — Sub-items set in, and Help in the portal's person menu (owner's request).**
  - In the app and the portal, a group's pages sit further in than its name, on a line, like files in a folder. The portal's `?` is gone: Help opens in the person's menu under **Your account**. The app keeps its `?`.
- **2026-11-05 (twenty-eighth revision) — New sign-in pages, and the owner's answers (owner's decisions).**
  - **Sign-in pages** in the app and on the server follow `PigeonRacers Sign-in.pdf`: a white card over a photo from `Login Bg Images`, random and never the same twice running. `tools/sign-in-images.py` in the club project makes the crops for phone, tablet and desktop (48 WebP files, 5.9 MB, in each project). Python and Pillow are only for making them; nothing of theirs ships.
  - **Club server:** the code is a popup; a forgotten password is a link by email for staff; **Storage** replaces **Pictures**; **Server setup** comes last; clock variation for officials (table 42).
  - **Both:** a computer is remembered 30 days for an admin or staff, 60 for a club official, 90 for everyone else; every help is a popup; corners are 4px.
- **2026-11-05 (twenty-ninth revision) — Clubs have their own address (owner's decision).**
  - **Every club has its own address,** which members paste in the app. Join codes, **I was invited** and the claim code are gone; approval by an official is what keeps a club to its members.
  - **Staff** can stay signed in for 30 days and skip the code on a remembered computer, as the app's users can.
  - **The sign-in look is the house style from now on:** a white card over a photo for anything before signing in, and help as a popup. The photo holds from form to form, and the 13 photos have no pigeons.
- **2026-11-05 (thirtieth revision) — The portal's Logs and Settings, Your clubs, and one look for tables (owner's decisions).**
  - **The portal:** Logs and Settings at the foot of the sidebar, each a page with tabs; a log entry opens as a popup; logs can be exported, which is audited; Settings has a new System info tab with an update notice from the licence server.
  - **The app:** Your clubs lists a card per club, signing in comes back to it, and each club has its own page.
  - **Both:** one table template, the bin as an icon in tables, popups centred. Signing in with a code covers adding a club for 10 minutes.
- **2026-11-05 (thirty-first revision) — Money, removing a club, and the portal's bell (owner's requests).**
  - **Money:** Add an entry is a popup; a category box finds as you type, asks once about a new category, and treats other capitals as the same one; what the money was for picks the fields (four new nullable columns on `FinanceEntries`).
  - **A club can be removed from the app** once signed out of it; it goes to the Bin, and the club's own records don't change.
  - **The portal has a bell** listing what needs staff. The club menu, reminders and the Reminders page follow the shared look; the sidebar's bottom group stays put.
- **2026-11-05 (thirty-second revision) — Reminders by notification and by the club server's email (owner's decision).**
  - **The app no longer emails.** Its mail account, mail client and **Settings → Email** are gone, and the old settings and password are removed at start-up.
  - **Windows notifications** before each reminder, 10 minutes unless changed in **Settings → General**.
  - **The club server emails reminders** to members who say yes (asked once after signing in to a club; changed in **Settings → General**), 20 minutes before each unless its admins change it under **Settings → Email**. New server table `MemberReminders`; checklist L-22 to L-25 retired, L-44 and S-69 added.
  - **The bell** opens a side panel by day with a calendar at its foot; **Money**'s type is a plain choice of two.
- **2026-11-06 (thirty-third revision) — The portal's bell as a panel, and the amount box (owner's requests).**
  - **The portal's bell** opens a panel down the right, laid out like the app's.
  - **Amounts** are one box: the currency's sign in front (R, $, £), the amount, and on **Money** the currency at the end.
- **2026-11-06 (thirty-fourth revision) — Health (owner's design, PigeonRacers Health.pdf).**
  - **The Health page:** what needs a dose with **Log the next dose**, filters, the treatments with ticks, **Export** (CSV or JSON, never vets' names or notes) and **Delete selected**, and every form as a popup.
  - **Two new nullable columns on `MedicationRecords`:** `CourseDays` and `BatchNumber`, from what vaccine certificates and medicine records ask for.
- **2026-11-08 (thirty-fifth revision) — The Birds pages, field notes, and amounts read safely (owner's requests).**
  - **Bird Data, Pedigree, Distribution and Band Ranges** follow `PigeonRacers Birds.pdf`: filters, ticks, Export and Delete selected, every form a popup, + Add on a pedigree, and how far through each ring batch is. Two new nullable columns from the research: `Pigeons.BreederName` and `Transfers.CounterpartyLoftNumber`.
  - **A `?` on every field that adds or changes something,** in the app's own forms, its club forms and Settings, saying what the field is for on hover, focus or tap.
  - **One currency control and one country control** everywhere; a race's currency is at the end of its prize pool's box.
  - **Amounts:** 12,50 and 12.50 both mean twelve-fifty on any computer. Before, 12,50 on a computer using a decimal point read as 1,250.
  - **Privacy:** Money's export no longer includes who was paid or the descriptions unless ticked in.
  - **Long lists** draw only the rows on screen, so a loft of thousands of birds opens in a quarter of a second. Lofts and clocks in Settings are added and edited in popups.
- **2026-12-26 — The desktop app's docs on the website, in detail and with pictures (owner's request).**
  - **pigeonracers.org:** five new pages and 63 pictures of app 1.0.2 with made-up birds; every part of the app but its club pages, which wait for the owner's word (Domain Plan, **The website**).
- **2026-12-26 — The licence server: admins and staff, blocked addresses, Logs (owner's request).**
  - **Its staff pages:** two kinds of account, **Staff** and **Admin** (admins manage people, block internet addresses and remove installations); a **Logs** entry with everything recorded, searched, filtered and exported; **Server info** (was "This server"), Your account and Sign out in one menu under the person's name (`PigeonRacers_Domain_Plan.md`, **The licence server**; S-81).
- **2026-12-22 — The club server: the last fixes (22 Dec 2026, decided by the coordinator while William was away; batch S9a).**
  - **Club server:** someone erase-again sets apart (the database's own list held them while not erased in it) may have been erased after the backup was made: named with what is known, and erased with `--include-set-apart`, part of the code (S-39). An emailed code hands an address's account to whoever proves it only if nobody ever used it (never signed in, no two-step); any other needs its own password with the code, and the portal asks for the address before two-step set-up (S-08, S-10). A hand-over or an account move waits for a race day's sync rather than deadlocking with it, and a move cancelled as it is approved stays cancelled (S-34). A clock variation can be taken off after its member's bird was withdrawn (S-21). Details in `PigeonRacers_ClubServer_DB_Design.md` and the Docker README.
- **2026-12-22 — The club server: what the reviews of batch S7 found (22 Dec 2026, decided by the coordinator while William was away; batch S7b).**
  - **Club server:** `admin erase-again` names everyone it would erase, what they are and the list's date, to the console only, and erases only with `--confirm <the code it printed>` (a short hash over them and the flags; another list, other flags or a changed database is refused); someone the database's own list holds while never erased is named apart and never erased; each erasure made again is audited with how; the list goes in on standard input (`--list -`), and an erasure lists the accounts merged into the person's. This replaces batch S7's "counted, not named" (S-04, S-39). The watch sees a database that is down at the alert job's first firing, reads a sleep only from that job's own wait, and never trusts a time after now (S-43). The backup job keeps sqlcmd's messages out of the list of erasures, refuses a folder of that name, makes the copy off the machine only with room for it twice over, and keeps a hash of the list it sent, not the list (S-07, S-39); what of those fails it tells the program in `backup-problems.txt`, raised under the bell, by email and at `/health/watch` (S-43). Details in `PigeonRacers_ClubServer_DB_Design.md` and the Docker README.
- **2026-12-22 — The club server: what the reviews of batch S2b found (22 Dec 2026, decided by the coordinator while William was away; batch S7).**
  - **Club server:** `admin erase-again` first only says who would go, naming the server admins and officials among them, and erases with `--confirm` (a server admin only with `--include-admins`), given `erasures.txt` alone for its run; the list never holds an account a merge closed (S-04, S-39). The folder off the machine is the less trusted side, and the list of erasures goes there encrypted; the restore test restores only the backup job's own names (S-07). `/health/watch` is never counted as a server error, the watch starts with the program and sees a database that is down at once, a computer that slept raises nothing for that alone, and every failing job is named (S-13, S-43, S-57). Details in `PigeonRacers_ClubServer_DB_Design.md`'s change log.
- **2026-12-22 — The app: the copy of records that failed their check, and signing in again for two-step (22 Dec 2026, decided by the coordinator while William was away; batch A7).**
  - **Backups:** the copy made before an update is kept apart in `pigeonracers-unchecked-before-update`, the update's only way back (L-07): the day's failed backup no longer replaces it, and a backup passing never removes it. When an old copy can't be removed, the new one goes beside it under its date and time, and the failure said is still the records' own, naming that folder.
  - **Club:** when a club server asks for a fresh sign-in before two-step is turned on, the words come with a white **Sign in again** button: out of that server only, its sign-in with the same address, and the set-up starts again once signed in.
- **2026-12-22 — The app: what the reviews of batch A5 found (22 Dec 2026, decided by the coordinator while William was away; batch A6).**
  - **Popups:** the coordinator took A5's Escape rule (E/A4) back: every form opens with the cursor in its first box, so Escape never closed one, and a popup opened by mistake could only be left with the mouse, against William's "keep the current UI flow". Escape and a click outside close a popup that nobody has typed or chosen anything in, as before A5; once something was typed or chosen in it (an input or change event from inside it, or a choice that fires none: a list's option, a photo, a row added or taken off), they do nothing. The X and Cancel close at once.
  - **Backups:** when the records file itself fails its check (it copies, but a restore would refuse the copy), the copy is kept as it is in one folder, `pigeonracers-unchecked`, until a backup passes, and Home, the bell and Settings, Backups say where it is and that Restore is in Settings, Backups. Before an update the person is told plainly and chooses: go on with the records as they are (the update goes ahead, as before A5), restore the newest backup that passes (only when there is one; what was entered after it is lost), or close. The coordinator's addition to E/A2: a backup that fails its check is still a failed backup. Working folders wait an hour again (a shared backup folder), a photo is compared as it is when its copy ends, and a folder named like a backup that can't be one is skipped.
  - **Export:** the semicolon file guards a formula after a comma (S-68); Tools, Export's race records CSV offers Comma or Semicolon through the Export popup's own part.
  - **Messages and the window:** the same words never stack twice, a tall stack scrolls inside the window, and a warning that something didn't happen or was left out stays until closed; the window opens in the middle of the screen; a shutdown another program stopped no longer keeps the next close from installing a waiting update; Public, Races' **Open the race** carries the race's name for a screen reader.
- **2026-12-22 — The app: what was decided on 21 Dec and not yet built (21 Dec 2026, decided for William while he was away; batch A5).**
  - **Public:** Races has **Open the race** for a race the person's own club may enter, to its page in the club's pages; the bulletin's search says it looks through the 500 newest shared posts; its words as the product decider wrote them (C/F5), the portal's to follow.
  - **Popups and messages:** Escape doesn't close a popup while the cursor is in a box, and a click outside doesn't close one holding a box (the portal's rule; taken back by the coordinator on 22 Dec 2026, batch A6 below); an error message stays until closed.
  - **Window and updates:** the window never opens larger than the screen's working area (maximised on a 1366 by 768 laptop); Windows shutting down or signing out leaves a downloaded update for the next ordinary close, with no backup or installer then.
  - **Export:** a CSV may separate its values with a semicolon (Comma by default, so today's files don't change); the app remembers the choice on this computer.
  - **Backups:** a backup counts only once its copy passes the restore's check and every photo is there with its size; leftovers go when the next backup starts; one a week is kept for the 8 weeks before the newest `Backup.KeepCount` (Settings, Backups: the sentence, the Weekly tag, the total size). Details in `PigeonRacers_DB_Design_v2.md`, **Reliability**.
  - **Club results:** a speed shows to three decimals on the app's club pages fed by a server and in their files, and a distance is rounded once (`Units.DistanceForFile`), so a page and its file agree; the app's own races keep two decimals.
- **2026-12-22 — The club server: what was decided on 21 Dec and not yet built (21 Dec 2026, decided for William while he was away; batch S8).**
  - **Public:** a club can keep itself out of **Find a club** (Settings, About the club, Contact and hours: **List this club under Find a club**, ticked until an official unticks it); the portal's words as the app's (C/F5); an opened result is where the page lands, on Past results too; the bulletin's search says it looks through the 500 newest shared posts. The decided points come out of Open decisions, Public.
  - **Read-only server:** a club can still take back what it shares: a post under Public, its contact details and listing under Public, its board's visibility (S-37, S-94).
  - **Names on the public web page:** the club's public web page shows "J. de Wet" by default, while the name is still the member's own first name and surname; a name written for results shows as written; signed-in pages and files keep the display name (S-64, S-74).
  - **Export and the portal:** the portal's exports and its logs' CSV ask **Separate values with**: Comma or Semicolon (S-68); **Add a server admin** opens as a popup on Server members.
  - **Club results:** the portal's result pages and Public's file round a distance once, in decimal, and show a speed to three decimals, the club's public web page and a standing's average speed included.
- **2026-12-22 — The app's backups can't be missed, errors are explained, one copy per data folder (22 Dec 2026, decided for William while he was away; Suggestions A1, A3, A5, A7).**
  - **Backups:** when the backup before a migration fails, the migration doesn't run (Try again, Choose another folder, or close; L-07). A failed backup is said on Home and under the bell until one works; Settings, Backups gains Change folder and How many to keep; the daily backup is also made while the app stays open across days. Details in `PigeonRacers_DB_Design_v2.md`, **Reliability**.
  - **Errors and copies:** a page that fails is explained in place, with the error log's reference; a start-up failure is said instead of the app closing; a second start on the same data folder brings the first window forward.
- **2026-12-22 — The licence server's next key and backups (22 Dec 2026, decided for William while he was away; Suggestions S2, S3, research LA-21).**
  - **Licence server:** a next signing key made ahead and published, and a command that switches to it; nightly copies of both databases and a tested restore; licences typed `licence+jwt`, issued and never required. The real key and its next key are still William's to make (`PigeonRacers_Domain_Plan.md`, section 6; the guide's 6i and 6j).
- **2026-12-22 — Cards or List (22 Dec 2026, decided for William while he was away; the product decider's I/1 to I/5).**
  - **Design system:** a **Cards or List** paragraph beside List or Calendar. Bird Data, Archived birds and Public's Find a club have **Show as: List | Cards** in the app, List by default; the card is the club tile, a narrower one for a bird. A popup with boxes opens with the cursor in its first one, and the keyboard goes back to what opened it when it closes (I/6).
  - **Club server:** the portal's **Clubs** keeps **Cards** first and calls its blocks Cards, its list the shared folding table; Public's **Find a club** gets the switch with **List** first, a card showing what its row shows and no more (S-94). The choice is in the address; a printed page is the list (the server design's **A club's pages** and **Public: Find a club**).
- **2026-12-22 — Fair request limits and one copy of the club server (22 Dec 2026, decided for William while he was away; Suggestions C4, F13, C6).**
  - **Club server:** a signed-in person is counted per person (600 requests a minute), everyone else per address (300), under a ceiling of 3000 a minute per address; the bundled files are not counted (S-21). Downloading a result from Public: 30 in any 10 minutes per person, so the open decision on a download limit comes out. One copy of the club server runs against a database; several copies behind a load balancer are no longer promised (S-06).
- **2026-12-22 — The club server tells its owner, backups are proved, and an erased person stays erased (22 Dec 2026, decided for William while he was away; Suggestions C2, C3, C5).**
  - **Club server:** an old newest backup, a timed job that stops finishing and a database at 80% are emailed to the server admins once a day each, shown under the bell, and make the anonymous `/health/watch` say `attention` (`/health` unchanged; S-43, S-57, S-13). Every backup copy is compared with what it copied, the monthly restore test restores the copies, and an optional encrypted copy off the machine is written by the backup job (`compose.offsite.yaml`; S-07). Each erasure is listed (`dbo.Erasures`, an id and a time) and copied beside the backups, and `admin erase-again` erases them again after a restore, a step of the restore (S-04, S-39). Details in `PigeonRacers_ClubServer_DB_Design.md`, **Security 6** and **Security 10**, and the Docker README.
- **2026-12-20 (ninety-third revision) — Public (owner's request; decided by the product and architecture deciders).**
  - **Public** is one read-only entry in the app's **Club** group (its fourth page, after Upcoming races) and in the portal's sidebar (after the Members group, for everyone signed in): what the clubs on a server share with everyone signed in, apart from a person's own clubs. Server admins, club officials and active members of an active club read it, checked on every request. Nobody sees more than a club's settings already allow; nothing there can be changed, and the only action is downloading a result.
  - **Four tabs:** **Races** (the races to come of clubs whose board is public, and races open to every club on the server), **Results** (every published result, as Past results), **Find a club** (every active club by name, with its address to join) and **Bulletin board** (posts a club ticked, words and links only, never pictures).
  - **Two ticks, off until a club's officials choose, set on the portal:** a post's **Also show under Public** (`BulletinPosts.ToWholeServer`, migration `BulletinPostsToWholeServer`, expand only) and a club's **Show the email, phone and website under Public** (`SettingsJson`, `publicContact`).
  - **The server:** `/api/v1/public/...`, GET only, read through one class (`PublicService`) in a platform scope, so its rules and tests are the guard there (S-94; S-93 lists the portal's `/public` addresses). **Past results** are paged in SQL, 50 races to a page, for a club's page and Public alike.
  - **The app:** asked once per server and only when the person acts; nothing stored on the device; a result's export is kind `publicResults`, refused on import.
  - **After the reviews (21 Dec 2026):** a club in the Bin shows nothing under Public or Past results, its published results included, until restored; a disabled or erased account reads nothing; a whole result is every line or no file (the app reads up to 49,000 lines, the portal's file holds up to 10,000 and says so when it cut); a CSV cell is kept from running as a formula on computers whose list separator is ";" too, in the app and on the server, and only a negative figure goes without the apostrophe (the wide, full-width forms of the signs are guarded too); a result's file gives each figure to the decimals its page shows, the coefficient rounded as on the page (in the app too, where page and file now share one figure); a result's lines are read for their own race (a page of a 1,000-bird result read 98,000 database pages, now about 11,800); Find a club shows a club's address on a phone too; a linked server reads a result only through the club that organised its race; an address past a result's end shows its last page.
  - **Words put right:** "Results can be seen by" offers "Signed-in members of this server" and "Anyone (public)", as decided on 18 Nov 2026.
  - **Open decisions** lists what is kept for the owner. The server, racing and club designs' change logs have the details.
- **2026-12-20 (ninety-second revision) — Folders, tests and the documents brought up to date (owner's requests).**
  - **Folders:** everything built to hand out now lives in `Builds/` in the root (`app/<version>/`, `server/`), and the build scripts write there; the research is in two groups (`Pigeon Racing/`, `Software/`); loose notes are in `Scope & other/Feedback and reviews/`. `checked/` in the root records what was tested, why and each round's results, and is read before testing again. **Folder structure** and the **Documentation map** show them, and the map lists every document in `docs/` (three had no row, two were written as if a folder up).
  - **Status words:** the club server and the licence server are built, not being built (the server's plan is done through phase 74 and its feed offers 1.0.3); the role model moved out of **Deferred**, where only sync and the cross-platform plan remain; the app's Club menu lists Upcoming races (18 Nov 2026) and its states are built, not planned; .NET 11 is released.
  - **Words on the pages:** the two reference guides, the security checklist's L-47 and the club design use the pages' words of 8 December 2026 (liberation point, Liberation date, Cage, Liberation map, Tossing); keys and tables are unchanged. The Domain Plan names the release tool as built (`release.cs`, the key in Windows' key store).
  - **Monthly check:** NuGet Audit reported `Microsoft.Extensions.Validation` 10.0.15 (app) and `Microsoft.Bcl.Cryptography` 10.0.2 and Identity 10.0.15 (server). Every `Microsoft.*` package moved to **10.0.16** and the Docker images to `10.0.16` / SDK `10.0.405`; no version number moved, so the fix reaches people with the next version the owner names.
  - **The second round of tests** (`checked/2026-12-20.txt`): the server answers as on 8 December (307 to 319 requests a second from 16 clients, no errors) and tops out near 300 to 360 a second on this computer without failing up to 128 clients; the app's calls to it are 1 to 7 SQL statements each with no query per row; every club route still refuses the wrong club. **Fixed:** a member's first meeting answer or training booking sent twice at once was a server error (server `8c260dc`). **Left for the owner** (each a migration or a choice, no design changed): the index on `RegisteredPigeons (OrganizationId, Status)`, without which the birds-to-check count on every club page reads 59 database pages or 4,044 depending on which club's page is opened first after a start; the other two indexes SQL Server asks for; the app's race page asking eight things one after another.
- **2026-12-09 (ninety-first revision) — The website's pages reworked (owner's request).**
  - **pigeonracers.org:** the pages are rebuilt from shared parts on light pages, with navy only in the menu, the footer and the home page's closing call; the menu and the footer stay as the owner designed them. Gone: the navy band at the head of every page, the grids of icon cards, the capitals labels over headings, and the centred headings and alternating bands of 15 Nov 2026 (a heading's line now sits beside it and pictures take turns, so no section leans to one side). Every page but Privacy, the two after a message and the docs' own pages has a picture, one stand-in until the owner's own are in. FAQ has a jump list and questions that ease open, the docs' front page lists every page, the blog's cards carry pictures, and the 404 page is fuller. Movement is cut back to the link's hover line, small answers to the pointer, the home page's opening once, and pictures rising into view. The style is one file per section (`styles/`), joined by `site.cs`. Details in `PigeonRacers_Domain_Plan.md`, section 7.
- **2026-12-09 (ninetieth revision) — The website's wide menu, footer and links (owner's design and request).**
  - **pigeonracers.org:** on a wide screen the menu follows the owner's design: a line drawn under each link on hover, 2px for the current page, and Downloads' list as titles with a line under each, fading in and out with GSAP; the phone's panel is unchanged. A new footer (The app, Clubs, Learn, then © with Privacy and Contact) rises into view as it is scrolled to. Every link's hover is one drawn line; links in sentences keep a thin line at rest. The design's rounder corners, shadow and social links are left out (house rules; no addresses yet). Details in `PigeonRacers_Domain_Plan.md`, section 7.
  - **The club server portal's Meetings** uses the shared `month-*` styles (a list of days, not a grid) and writes **Today** beside today's date, never colour alone.
  - **The licence server's staff pages and the customer portal** take the same hover line, in their own `staff.css` and `portal.css` (the shared files unchanged; the app and the club server portal keep their links as they were).
- **2026-12-08 (eighty-ninth revision) — List or Calendar (owner's request; decided by the product and architecture deciders).**
  - **Seven date lists in the app** (Training log's Tossing, Planned and Loft flying; Health; Money; All races; Distribution) show as a list or a month calendar, in the look of the portal's Meetings, each remembering its choice on this computer (`AppSettings` `View.*`, not exported). A search or filter finds a match and steps through them with **Previous match** and **Next match**; a crowded day shows **+N more**. **Design system conventions** and **Reusable systems** describe it.
  - **The calendar's styles** are a `month-*` block in the shared `parts.css` (copied to the club server and the customer portal); the portal's Meetings is to move to it, the bell's calendar is unchanged.
  - **No table, column or migration:** the app stays on its schema; the version is unchanged.
- **2026-12-08 (eighty-eighth revision) — A fancier's feedback on the app (Rene; decided by the advisor at William's request).**
  - **Breeding stock** is a new status: in the loft, paired and treated, never raced. Rene's breeders, saved as Pedigree only (an ancestor never in the loft), couldn't be paired. Borrowed and on loan are shown from Distribution's loans, not stored.
  - **Health:** a reminder for each day of a running course; Over the feed, Orally; Topical no longer offered; a vet is a tick, off by default.
  - **Distribution:** Bought and Sold; Club distribution and Loss or theft no longer offered; Their loft name.
  - **Wording a club uses:** Liberation points (were Stations), the Liberation map (was Training points), Tossing (was Road training), Liberation date (was Race day; it follows the liberation time), Race category, Cage (was Nest box), Racing method; a ring's number may be written first (804 RADR ZA 20). The local design's change log has the details. The portal says liberation point too.
  - **The research (`Scope & other\Research`, 30 Nov 2026) checked against the code:** an **average velocity** is the total distance over the total flying time, never the mean of the velocities (RPRA Rule 185; R-40), in the app and in the server's standings; **per 1,000** is the FCI's way (the RPRA has no coefficient rule; R-42); the RPRA's worked example is a test in both (R-11, R-21); the server's velocity is kept to a thousandth of a metre per minute, as its columns always were (the racing design no longer says "full precision"). Findings not built are listed, with their research IDs, in `PigeonRacers_ToDo_App_and_Server.md`, section 13.
  - **Calculators** work out their answer as you type.
- **2026-11-19 (eighty-seventh revision) — Members on the portal (owner's decisions).**
  - **Members sign in to the server's portal**, with an active membership of an active club and always with two-step verification, set up there after the right password; in the app it stays their choice (S-10, S-93).
  - **They see their own clubs as the app shows them** (Overview, Lofts and birds, Races, Training, Past results, Bulletin board, Meetings, About the club, Your account) and make the small answers there: meetings, training bookings, what they're told about. Entering races, paying, registering birds, joining and new terms stay in the app.
  - An official or admin who is a plain member of another club sees it the same way. The portal's remembered browser lasts 30 days for everyone; its forgotten-password link reaches members.
  - Built in phases 72 (sign-in, two-step, the frame), 73 (the club pages) and 74 (the small answers); the server stays **1.0.3**, rebuilt over the uploaded build at the end.
- **2026-11-19 (eighty-sixth revision) — The members' menu, Races and Members tabs, finding a bird (owner's request).**
  - **A club's menu in the app** (the members' view): Overview, Lofts and birds, Races, Training, Past results, Bulletin board, Meetings, Members, About the club, Your account. **Races** has tabs Racing, Offline racing, Standings, Other servers and Settings; **Members** has **Kept by the club** (was The club's racers) before The club, with a ? explaining it. The portal's officials' menu is unchanged.
  - **To verify** (Lofts and birds) splits into Birds and Lofts sub-tabs, each with a search and filters as Bird Data's.
  - **Choosing a bird** is a box that finds it by ring number or name as you type: `BirdPicker` in the app, the portal's own box when an official enters a member's bird.
  - **The server's Settings:** Licence is a part of General.
  - The app stays **1.0.0** and the server **1.0.3**, rebuilt and signed again over the uploaded builds.
- **2026-11-18 (eighty-fifth revision) — Tabs, and Upcoming races (owner's request).**
  - **Tabs** on the pages with parts: the app's own race page (Your birds, Clocks, Prizes, Weather; no Prizes for a training toss), and a club's Your account, Members, About the club and Lofts and birds; on the portal, Your account (with Signed-in devices), a club's Members and its Birds. The app and the portal share one `PageTabs` (a dropdown on a phone), kept the same by a test.
  - **Upcoming races** in the app's **Club** group, after Bulletin board: every race still to fly in the person's clubs, soonest first, opening on its club's race page.
  - The app stays **1.0.0** and the server **1.0.3**, rebuilt and signed again over the builds not yet uploaded.
- **2026-11-18 (eighty-fourth revision) — Racing: past results for every member, linked races in My races (owner's decisions).**
  - **Results set to signed-in members** are seen by every signed-in member of the server, in the app's Past results; the public board still shows only races set to public.
  - **My races** lists the member's races on linked servers too, as any other for the member; their club's officials and the server's admins see them tagged **From another server**.
- **2026-11-18 (eighty-third revision) — Racing: late entries for anyone allowed to enter, the linked reminder, the arrival file's reason (owner's decisions).**
  - **Late entries and entering for someone:** the organising club's officials may do either for anyone on the server allowed to enter the race, found by their Profile ID (now on the app's account page); a linked server's member gets a one-time late-entry code for their own server instead.
  - **Linked servers' members** get the 3-day unpaid reminder like everyone, by their home server's email.
  - **An arrival file after the results are published** needs the official's reason and makes a new version, still provisional until an official makes it official; members whose place changed are told.
  - **The gaps settled while building phases 64 to 70** stand (racing design, change log). Phase 71 is split: 71a past results and race history, 71b a test as the server's real database login and a hand-run race, 71c the release, after the owner says 71b passed. The 1.0.3 release notes name the public board's change: results only of races set to anyone.
- **2026-11-17 (eighty-second revision) — The racing system's last questions answered (owner's decisions).**
  - **Q12:** an official may pay and approve their own entry, marked **Self** wherever money is shown; payment lines are never edited or deleted.
  - **Q13:** linked servers' entrants pay like everyone, with a Profile ID of the organising server's own; only name, club, Profile ID, entries, payment and approval state cross the link.
  - **Q14:** clock times by the PigeonRacers arrival file at the clock-opening, typed, or offline race day; reading clocks live through the app waits until a clock can be read (none can today).
  - **Q15:** no chip numbers on the server; basketing is a tick per bird. Phases 63 to 70 follow one another (owner's request), with a stop before 71.
- **2026-11-17 (eighty-first revision) — The racing system agreed; officials' two-step in the app (owner's decisions).**
  - **Racing:** `PigeonRacers_Server_Racing_System.md` is the design for racing on the club server. Members do everything in the app; a late entry is opened in the app; fanciers without the software are the server's racer profiles; the defaults of its questions Q1 to Q11 stand. It extends the server's races, entries and results rather than adding them twice, and is built in phases 63 to 71; the server's next version, 1.0.3, carries it. The app's own racing stays separate from it. The app stays 1.0.0, and nothing is uploaded until the racing phases are done.
  - **Two-step verification:** club officials need it in the app as on the portal; without it they are refused at sign-in and sent to the portal to set it up, a Remember me isn't renewed, and being made an official ends every sign-in (S-10).
- **2026-11-17 (eightieth revision) — An ancestor never changes a bird kept here; links for the Maps key; a guide to the club server (owner's decisions and requests).**
  - **The app (1.0.0, not yet uploaded):** a bird the new owner already keeps, named in a hand-over file as an ancestor, is protected whole: the file fills only its empty fields (no value, or a sex not yet known) and a parent only where none is known, and nothing about it is asked (L-16, the local design and the reference, `ImportTests`).
  - **The club server (not released, still 1.0.2):** Settings → Connections → Google Maps links each step of **How to make the key** to Google's own page.
  - **A new guide:** `../PigeonRacers_Club_Server_Backups_Settings_and_App.md`, the server's backups, each Settings tab and sub-tab, and what passes between the app and the server; added to the documentation map. Checklist L-16, S-84.
- **2026-11-17 (seventy-ninth revision) — Help is the website's docs, signing made ready, Import checked a second time (owner's requests).**
  - **The app (still 1.0.0, rebuilt before upload):** the **?**'s Help opens `https://pigeonracers.org/docs` in the browser, and Visit our website is gone; the BitLocker advice the Help popup held moves to Settings, Backups (L-04). The installers name their publisher **Pigeon Racers**, and `build-installers.ps1 -CertificateThumbprint` signs the app's own files, each Setup and its uninstaller with a timestamp (R-06); which certificate to buy stays open, and until then they are unsigned.
  - **Import, checked a second time (R-07):** a field that must have a value written empty is refused (a sex was taken as Cock); a malformed name or ring never stops the questions before the lofts and birds; a bird already here gets a parent that comes later in the file; a result saved isn't reported as refused when its velocity can't be read; a finished import is never put back for a note it couldn't clear; a team membership never leaves before it joined.
  - **pigeonracers.org:** `/docs/desktopapp` and `/docs/clubserver` have no page of their own: they lead to each product's first page, whose menu lists the rest (one click fewer). The licence server's staff pages carry Saira and Barlow themselves, as the website and the customer portal do: no site loads a font, style or script from anywhere else. Checklist L-04, L-16, L-18, R-06, R-07, S-81.
- **2026-11-16 (seventy-eighth revision) — The review's open choices decided, and the app's first standard release, 1.0.0 (owner's decisions).**
  - **The app (1.0.0):** the birds a new owner is given go into their loft (the only one, or the one they choose; none without a loft). The app's feed started afresh: the test versions 1.0.1 to 1.0.6 are out of it, and 1.0.0 is the first standard release; a copy on 1.0.6 goes back to it under Settings, Updates, or is reinstalled. Checked by hand on scratch records: a 1.0.6 loft opened in 1.0.0, lofts without a position, a conflict with Keep the newer, the app closed mid-import and put back from Home, a real fault put back with the app restarting, and a bird given with two lofts.
  - **The club server (not released, still 1.0.2):** a list longer than one export file says "the first 10,000 of N"; `docker\README.md` has the real restore as numbered steps, followed once on a throwaway stack.
  - **Decided against, or later:** Import anyway for a damaged file (L-16 stays strict); Everything as a zip with photos; remembering both computers' ids for a record made on each; merging a ringless bird with a ringed one; a backup before the Bin's automatic emptying; a placeholder clock model; unique titles for twin races. Later: one all-or-nothing import. Checklist L-16, S-07, S-74, R-05, R-10.
- **2026-11-16 (seventy-seventh revision) — Exports and imports, format 2 (the owner's review, `Scope & other\PigeonRacers_Export_Import_Review.md`; the advisor's plan).**
  - **The app:** every exported record carries its id and its links' ids, so Import finds a record by its id, then its words, and never adds one twice; an empty field is written empty and emptied on Use imported; times carry their offset, and a race its time zone and night hours; JSON is in the units kept; Everything leaves out nothing but photos and this computer's own (a test checks every column). Import gains **Keep the newer**, the Bin for every list, archived birds left alone, a loft's position asked for, the backup put back if it stops and offered after a crash, and deleted Variables values that stay deleted. Bin days no longer travel. Health's export gains vets' names and notes, each a tick. Format 1 files are refused: nothing has been released, and the version goes back to 1.0.0 for the first release (owner's decision). No table or column changes. Checklist L-06, L-16.
  - **Left for the owner:** Import anyway behind a warning, Everything as a zip with photos, an alias table for records made on two computers, plan-then-apply in one transaction, and the club server's export limits (see the reference, section 9).
- **2026-11-16 (seventy-sixth revision) — Training (owner's request; the advisor's choices at his request).**
  - **The app (1.0.6):** a Training group before Races: the **Training log** (Road training, Planned, Loft flying), a toss's own page (the basket, Before you go, Released now or one at a time, Home now, All home, Repeat this toss), **Fitness** (facts and flags, no score) and **Training points** (drawn by the app, no map). Tosses stay race records with five added columns; loft flights are two new tables. All races starts on races only. A bird's page and Home gain their training. Exports and Import carry it all.
  - **The club server (1.0.2):** a club's **training flights**: officials plan them and give the liberation time; members book a number of birds, nothing more. Never a race, a board or a result. The club's menu gains Training after Races, in the app and on the portal; the app reminds members of flights they booked and adds a flight to their own log.
  - **Decided** (the advisor, at the owner's request): the name Training; tosses stay race records; club flights with a number of birds; late after 30 minutes, a flag after 7 days, heat at 30 °C; no GPS tracks and no forecast for now. Checklist L-46, L-47, S-91, S-92. See `PigeonRacers_Training_Design.md`.
- **2026-11-15 (seventy-fifth revision) — The customer portal (owner's requests and decisions).**
  - **portal.pigeonracers.org:** where the people who run club servers make an account (optional two-step; Remember me and remembered computers for 30 days), get a free trial key or buy 1, 3, 6 or 12 months (test prices in rand, payments emulated), copy their keys, see billing and receipts, and ask for help. Its own PHP program and database asking the licence server over a private API (owner's decision); one free trial per server address (owner's request); paid time after the trial (owner's decision); behind cPanel's Directory Privacy while tested (owner's decision). Passwords there are at least 15 characters (NIST SP 800-63B-4: two-step is optional). Checklist S-87 to S-90. See `PigeonRacers_Customer_Portal_Design.md`.
- **2026-11-15 (seventy-fourth revision) — A contact form, a full-screen phone menu and a more even home page (owner's requests and choice).**
  - **The contact form:** the website's Contact page is a form that emails the message to the owner; the website gains one PHP file for it, with its code and settings beside the web folder (the owner chose this over a third-party form service). SMTP as the club server sends it; nothing stored; limits and a robot trap. Checklist S-86. See `PigeonRacers_Domain_Plan.md`, **The website**.
  - **The website's look:** a full-screen phone menu sliding in with GSAP, Downloads' list tidied, a roomier footer without the trademark line, and a home page with centred headings, alternating bands and How it works in three steps.
- **2026-11-15 (seventy-third revision) — The website in folders, a new menu, FAQ, Docs and Blogs (owner's requests).**
  - **pigeonracers.org:** pages in `pages`, `Documentation` (DesktopApp, ClubServer) and `Blogs`, behind plain addresses (`/download`, `/docs/desktopapp/<category>/<page>`, `/blogs/<post>`); the menu Home, Downloads, Blogs, FAQ, Docs, Contact and Portal (coming soon); a FAQ page, 13 docs pages, two posts and a new home page; one header and footer, stamped and checked by `tools/site.cs`. Still open: the portal's subdomain and its name. See `PigeonRacers_Domain_Plan.md`, **The website**.
- **2026-11-15 (seventy-second revision) — A security pass, and the licence server's staff pages made easier (owner's requests and answer).**
  - **The club server:** a club official's portal pages now run held to their club by the query filters and row-level security, as designed (they ran as whole-server work); IPv6 addresses that carry an IPv4 one are judged as it for links and the mail host; the portal's fonts are cached. SkiaSharp 4.156.1. No design change.
  - **The licence server:** sign-in centred; the authenticator set up by scanning a QR code; an installation in tabs with editable details and notes and every one-click action confirmed; the installations filtered and searched as Bird Data, with Needs attention and Export CSV; **Staff** managed in the browser (owner's answer), each change with a fresh code and recorded; **Your account**; **This server**. PHP 8.5.12 or newer advised (This server warns below it); session upload progress off. See `PigeonRacers_Domain_Plan.md`, **The licence server**.
- **2026-11-14 (seventy-first revision) — Google's map, Invite members, and updates under the bell (owner's requests and answers).**
  - **Settings, Connections, Google Maps:** a browser key (locked once saved: masked, Edit and Remove, each asking first) and a live preview. A station's form then shows Google's map: search, or move the map so the page's own pin sits on the release point, and its latitude and longitude follow; without a key, or one Google refuses, the boxes are typed as before. Owner's answers: Google's script is an approved exception, on map pages only; stations only, never members' lofts. New table `MapsSettings`; checklist S-84.
  - **Invite members** on a club's Members: email someone the club's address (sent at once, nothing of the address kept but a hash for a week's check) or copy it; they ask to join and an official approves them. New table `ClubInvitations`; checklist S-85.
  - **The app:** a newer version found by the update check goes under the bell once for that version (a new notice kind, `AppUpdate`), and goes once that version is installed. No change to any table.
- **2026-11-14 (seventieth revision) — General settings, hourly backups, a time zone in the app, hours and dates, and View (owner's requests and answers).**
  - **Settings → General** on the server: distance, velocity, coefficient, default currency, the server's time zone and the Bin's days (60 until changed), for the whole server. Each club follows the units until its officials choose its own under its new **General** tab, which also holds its currency and time zone (split from The club; the coefficient moved there from Board and results). A new club starts with the server's currency and time zone.
  - **Backups:** every hour a differential (everything since that night's full backup) instead of the log every 15 minutes, and the newest 10 of each kind kept instead of 30 days, so the disk never fills (owner's answer: differentials, each restoring with its nightly backup alone).
  - **The app:** Settings, General has a **Time zone**, every zone the computer knows, starting on This computer's; every time is shown and typed in it, and a race keeps the zone it was flown in, so its results never change (owner's answer). A club's policy and rules show their formatting. Clear selection is a button.
  - **The portal:** opening hours have a **Closed** button per day; special dates have ticks, Edit, the bin and Delete the ticked ones; **View** beside a policy's or rules' Save shows members' view of the draft; the country, currency and time zone boxes are the app's own; on a phone, a page's tabs are a dropdown.
- **2026-11-14 (sixty-ninth revision) — Settings regrouped, the server's own Variables, and the portal full width on a phone (owner's requests and answers).**
  - **Settings:** Notifications (Emails, Reminder emails) and Connections (Server links, Storage, and a read-only **Database**: where it is, never changed in the portal, owner's answer) group the old tabs; a new **Variables** tab holds the whole server's colours, strains and eye colours, on top of each club's own (owner's answer), which the app already reads with each club's.
  - **The app:** Settings, Variables shows **From your clubs** only on Colours, Strains and Eye colours; a server's value can't be taken off a club's list. Not released (owner).
  - **On a phone:** a club's portal pages use the whole width; tabs stack three to a row instead of scrolling (the shared stylesheet: the portal, and the app's pages in a browser that narrow; the app's own window is never that narrow).
- **2026-11-13 (sixty-eighth revision) — The portal's Settings in tabs, default hours and dates, formatted policy and rules, and a Backup tab (owner's requests and answers).**
  - **Settings:** Club documents is **Default club settings** (Hours and dates, Policy, Rules); **System info** in sub-tabs (Health, Build and system, Sample data); a **Backup** tab like the app's: the backups, **Back up now**, **View** and **Save** (the code typed again). The automatic backups stay as they are, and the newest 10 Back up now copies are kept on top; no Restore button, the steps instead (owner's answers).
  - **A club's Settings:** The club, Logo, Board and results, **About the club** (moved there for those who run the club, with its sub-tabs) and, for server admins, **Tools** (Move to the Bin).
  - **New clubs** start with the server's default opening hours and the special dates still to come; until a server admin saves their own, weekday hours and the public holidays kept in most countries, worked out afresh each day.
  - **The policy and rules** are written in the bulletin's editor, at the club and in Settings; the plain words stay beside the formatting for older apps, and only new words ask members to agree again.
  - **Security checklist:** S-76 rewritten for formatted documents (only new words ask members again); S-83 added (a backup handed over only to a server admin who types the code again; the program reads the backups, never makes or deletes one).
  - **The server stays at version 1.0.1** until the owner says otherwise (13 Nov 2026); app 1.0.5 isn't released yet.
- **2026-11-13 (sixty-seventh revision) — Stand-in birds on import, ticks on more lists, and the portal in the app's style (owner's requests).**
  - **Import:** records naming a bird that isn't on this computer are no longer lost without a word. Before the first such list, the app lists those birds (a bird in the Bin is named as such and never stood in for) and asks once: **Add stand-ins** (a bird with the status **Stand-in**, its ring, the note why, and nothing else) or **Leave their records out**. A record that only mentions a bird (an egg's youngster, a money entry) comes in without it, with a note. Tested by importing each list without the lists it names, under both answers.
  - **Ticks** on Lofts, Variables, a bird's race results and Archived birds, so **Export** can take only the ticked rows.
  - **The portal in the app's style** (from now on one style, unless the owner says so): every list's filters in an always-open card like Bird Data's, applied as they change; the search box with its glass; **Clear filters** as the app's. **Clubs** shows blocks like the app's My clubs, or a list. The top bar's server name and licence give way to a **search** of clubs, members, birds and races, each found only as its own list finds it (the licence shows only with a warning, to server admins, or when nothing can be changed). The logs' count and Export sit at the top of the list, as in the app. The account menu has who is signed in (name, email address, role) over its links, then a line and **Sign out**.
- **2026-11-13 (sixty-sixth revision) — Going back's warning and kept copy, sub-tabs, Export on Lofts, and the website's menu (owner's requests).**
  - **Going back:** says first what the older version won't show (from each version's `schema` in the release feed), and that nothing is lost; backs up "before going back" and keeps that backup as a zip no version prunes. An older version says when a newer one used the records.
  - **Settings:** Updates in three sub-tabs, Notifications in two (Reminders, Club notifications); **Lofts** has Export. A bird from a loft another computer doesn't have imports without its loft, listed in the report (now tested).
  - **The website's menu:** Home, Download (Desktop app, Club server), Contact.
  - **Released as 1.0.4** (owner's choice).
- **2026-11-13 (sixty-fifth revision) — Download now, going back to a picked version, a backup before every update, and more links (owner's requests).
  - **Updates:** **Check now** shows the size, **Download now** downloads with its progress, then **Restart and apply**; **Go back to an earlier version** lists every version (day and size), starting on **Stay on** the current one; the records and photos are backed up before any version installs; **View** shows an update's notes.
  - **The Bin:** a station's and a loft's message link to their races and birds, as a bird's does; **Linked records** has Export.
  - **The installers:** the logo sits at the left of each page's heading. The app is **1.0.3**, with these and the sixty-fourth revision's Setup changes (owner's choice: released now).
- **2026-11-13 (sixty-fourth revision) — Installing over an installed copy, and SmartScreen (owner's requests and choice).
  - **The installers** (from the next release) update an installed copy in place, with no location page and a Welcome page saying so, and ask before repairing the same version or putting back an older one; a silent run never asks.
  - **Signing:** not yet (owner's choice); the website's Download page explains Windows' "protected your PC" beside the buttons, checking the SHA-256 first.
- **2026-11-13 (sixty-third revision) — Settings, Updates, going back, and a bird's links (owner's requests).**
  - **Updates:** its own Settings tab, also under the top bar's **?** (after Take a tour): this copy, what's new, the versions this computer has had, and **Go back to the previous version**, which turns automatic checks off once it has started (L-32 reworded).
  - **A bird that can't be deleted:** the message links to what keeps it, with **Archive** beside **OK**, and a **Linked records** page laid out as Bird Data.
  - **The installers** show the EULA formatted rather than as Markdown, word for word. The app is **1.0.2**.
  - **Licence server:** on CloudLinux hosting its MySQL driver is `nd_pdo_mysql`; a missing extension is named.
- **2026-11-13 (sixty-second revision) — The licence server on PHP 8.5 (owner's decision).**
  - **Licence server:** PHP 8.5 or newer, the version on the owner's cPanel; it refuses to start on an older one. Tested on PHP 8.5.12 with MySQL 8.4 and MariaDB 11.4.
- **2026-11-13 (sixty-first revision) — pigeonracers.org: website, downloads, updates and the licence server (owner's decisions).**
  - **`PigeonRacers_Domain_Plan.md`** is the current design for the website, the downloads, the updates and the licence server, replacing its drafts.
  - **App updates:** the Inno Setup installers, installed per user, and the app's own updater replace ClickOnce; the check can be turned off (L-32, L-39 reworded).
  - **Release feeds** are signed with a release key kept off the hosting; the app and the server check the signature, size and SHA-256 before installing anything (S-82, R-10, R-12).
  - **Club servers on Docker** update from the portal through an `updater` service that holds the migration and backup logins; the program never does (S-80).
  - **The licence server** is plain PHP and MySQL on cPanel, its key a file for now (S-50 open, S-81). No email yet.
  - **The website** is static, with GSAP served from the site (an approved exception) and the owner's email as the contact (R-11).
- **2026-11-13 (sixtieth revision) — The design tools retired (owner's decision).**
  - **Design tools:** `verify_v2_schema.py`, `verify_logic.py`, `verify_server_schema.sql` and the viewer builder no longer matched the design (the roles changed on 9 Nov), so they moved to `Scope & other/archive/design-tools/`. The programs' own tests check the rules instead (see **Verification**, and R-01, L-14, S-04, S-11 and S-65 in the checklist). The schema viewers aren't used, and the documents no longer point at them.
- **2026-11-13 (fifty-ninth revision) — Windows installers, and the folders tidied (owner's requests).**
  - **Installers:** `PigeonRacers-Setup-x64.exe` and `PigeonRacers-Setup-x86.exe`, built with Inno Setup from `Pigeon Racers Local/installer/` (see **App updates**). ClickOnce or the installers for releases is added to **Open decisions**; signing (R-06) and the bundled .NET patch (R-02) wait for the owner.
  - **Folders:** the documents, design tools, brand kit and sign-in photos are in `Scope & other/`; `build-local-app.md`, `PigeonRacers_Checks.txt` and `PigeonRacers-Colours-and-Fonts.md` in `Scope & other/archive/`; the test licence server's folder is `licence.pigeonracers.org`; `downloads.pigeonracers.org` and `pigeonracers.org` wait, empty, for the download site and the website. `PigeonRacers_EULA.md` is in the documentation map.
- **2026-11-12 (fifty-eighth revision) — Every number one way on every computer (owner's decision).**
  - **Numbers** read `100 000.00` on every computer (a space between thousands, a point before the decimals), in lists, boxes and reports, set once at start-up; dates and month names stay in the computer's language.
- **2026-11-12 (fifty-seventh revision) — Amounts typed as 100 000.00, and a sweep of the app (owner's request).**
  - **An amount box** groups the digits as they are typed (`100 000.00`: a space between thousands, a point before the cents, a comma taken as the point) and fills in the cents when it is left; it reads its own text the same on every computer.
- **2026-11-12 (fifty-sixth revision) — The currency's own list, the handover as steps, a name dice and fuller samples (owner's requests).**
  - **The currency** is the app's own list: it always opens below its box, can be searched by code or name, and never keeps a half-typed code.
  - **The handover popup** is a step form (Money, then What to do in short groups), with a tick to make a pedigree certificate for the new owner.
  - **A dice on a bird's Name box** suggests one of 250 names, none again until every other has been offered, never one a bird already has.
  - **Sample records** have a bit of everything, the new records included; the officials' move of a bird to another member stays on the portal (William: as I think best).
- **2026-11-12 (fifty-fifth revision) — Archived birds, and handing a bird over (owner's decisions).**
  - **Archived birds** (Birds, after Band Ranges): an archived bird leaves the lists and pickers and is kept where other birds' history needs it, marked; its own page has a tab for each part of its history, with **Restore** and **Delete**. Archive is an icon button with its hint, as the bin's.
  - **Handing a bird over:** a sale, gift, trade, loss or theft saved in Distribution offers the price (into Money), the status, Archive, a file for the new owner, and telling your clubs. The file brings the bird in as the new owner's with its pedigree, treatments, certificates, and its races and pairings as history in a new table, `PigeonHistory` (L-06, L-16, L-17).
  - **Club server:** an owner may retire a bird as `Transferred`; the app does it in every club, now or when it next reaches the club, and the new owner registers it again.
- **2026-11-12 (fifty-fourth revision) — Settings, Variables (owner's request).**
  - **The forms' lists** in a new Settings tab, a sub-tab each: colours, strains, eye colours, breeders, treatments, medicines, income and expense categories, nest conditions. Your own values (the built-in ones included) are added, changed or deleted with their records, after a backup; your clubs' are shown under the club, kept up to date by it. A deleted value leaves records empty, or **Unknown** where a value is needed, which is never offered; an archived bird's values, and its treatments' and race entries', wait until it is unarchived.
  - **In every backup**, with **Export** on each list, in Export, Everything, and back in with Import, which only adds (L-07, L-16). No new table or column.
- **2026-11-12 (fifty-third revision) — A welcome tour, and the ? as a menu (owner's request).**
  - **The welcome tour** (the app only): a welcome and 7 short steps round the main parts, each part ringed with its card beside it, in plain words; Skip on every step. Once by itself on each computer, then from **Take a tour**. Built in the app, with no outside package.
  - **The ? in the top bar** opens a menu: Help (the same popup), Take a tour, and Visit our website (pigeonracers.org, opening in the browser, L-18).
- **2026-11-12 (fifty-second revision) — Club logos in the connection icon's list, kept on the computer (owner's request).**
  - **The connection icon's list** shows each club's logo, or its initials when it has none.
  - **Logos are kept on the computer,** the one thing from a club's server that is: fetched once, then asked about at most once a day (or with **Check now**) by their ETag, so an unchanged logo costs a short "not modified" and no picture; a new one replaces it, a removed one goes, and offline the kept one still shows. Never in a backup; a factory reset removes them (L-45).
  - **The club server** answers that question from the logo's hash, without reading the picture from storage.
- **2026-11-12 (fifty-first revision) — Where a Bin item came from; Settings, Tools; a post's CSS and its Links (owner's requests).**
  - **The Bin** says where each item came from, as the menu names the page, and can be filtered by it (L-38).
  - **Settings, Tools** (the last tab): Sample records moves there; a **Health check** looks at the records file, backups, the app, the network and USB, says what it found in words, puts right what it safely can (each fix that writes after a backup, none removing a record) and otherwise gives the error to copy; a **Factory reset** asks first, makes a backup the person must save outside PigeonRacers, checks it, signs out of the club servers and gives a clean install at the next start, keeping the backups (owner's decision) (L-07, L-09, L-27, L-37).
  - **A post** keeps basic HTML and the CSS that changes only how words look (colours, highlight, size, alignment, spacing, borders), and no links, meta tags or scripts; the editor gains text colour, highlight and alignment, in the brand's colours, each named. Its links are a field of their own, **Links** (up to 5, words and a web address), checked when saved and again when read, opening in the browser. Server table 52 gains `LinksJson` (expand only) (S-79, L-17).
- **2026-11-12 (fiftieth revision) — Scroll bars, My clubs as a grid, and a post's formatting, pictures and lightbox (owner's requests).**
  - **Scroll bars** are thin and in the frame's grey, in the app and on the portal; lighter on the dark sidebars, which keep room for them.
  - **My clubs** is a grid of cards like the bulletin board's: each club's logo, or its initials, on top opens the club; every card the same height.
  - **A post** is written in an editor with its tools and an HTML view on the portal, and keeps only a short allow-list of formatting (S-79, L-17); every other reader still gets plain words. In the app it opens with its pictures in a grid; a picture opens in a lightbox that steps through them; **Download** shows on each picture and beside the lightbox's **Close** when the club ticked **Members can download the pictures**. A post's words keep to their share of a page of the feed, so a page always fits what the app takes.
- **2026-11-12 (forty-ninth revision) — The new logo, a dark sidebar in the app, no activity log, and a damaged file mended at start-up (owner's decisions).**
  - **The logo:** William's brand kit (`new Logo/pigeonracers-brand`): the white tile, in its small-size cut, in both sidebars, on the sign-in card and the results board; the app's window icon and the portal's favicon too.
  - **The app's sidebar** is dark like the portal's, with the logo, PigeonRacers and "Desktop app" over a line.
  - **The app keeps no activity log:** Logs has Club sign-ins and the Error log, and the old activity files are removed at start-up. A restore is still shown in Settings, Backups and on Home.
  - **A damaged records file at start-up** offers the newest sound backup, keeping the damaged file first (L-09). The forty-eighth revision's two rule changes are agreed: a plain copy of damaged records before a restore, and an import's saves not waiting for the disk.
  - **The server** is on the 10 November patch: `Microsoft.*` 10.0.15, the .NET 10.0.15 images (SDK 10.0.404), and SQL Server 2025 CU10 GDR1.
- **2026-11-12 (forty-eighth revision) — The app's audit: security, speed, and export, import and backups tested twice (owner's request).**
  - **Backups:** a restore goes ahead when the current records are the damaged ones, keeping them as files; a backup must hold plain tables and indexes only, and a zip the database and photos under the app's names (L-07, L-09, L-16).
  - **Import:** a value the app can't take leaves out that one record and never stops the import; a file comes back exactly as it went out; a big loft's file comes in in half the time, because an import's saves don't wait for the disk until it ends.
  - **A club's server:** nothing is sent except over https, redirects are never followed, a club's export and Download my data come down whatever their size up to 100 MB, and what a club sends becomes a link only when it is a plain address (L-26, L-27).
  - **Measured** on a loft of twenty years (3,000 birds, 8,000 results): the app starts as quickly as on a small loft, every page draws in under half a second, it uses 0.02% of the computer when nothing is happening, and its memory levels off.
  - Monthly check: the app's packages move to the 10 November security patch (`Microsoft.*` 10.0.15, WebView.Wpf 10.0.130, MSTest 4.5.3); `dotnet list package --vulnerable --include-transitive` found nothing. SQLite's fixes of this year that aren't in a package yet (3.54.0) concern files made to harm, which the restore check now refuses.
- **2026-11-11 (forty-seventh revision) — Lists' arrows, and Select all (owner's requests).**
  - Every list's arrow is the same chevron as a choose-or-type box's (the Colour box), in size, weight and place, in the app and on the portal. Export, Everything has **Select all** (then **Clear all**) for its four choices.
- **2026-11-11 (forty-sixth revision) — Home's figures and shortcuts, sub-tabs, and lists' arrows (owner's requests).**
  - **Home** is fuller but calm: At a glance (birds, pairs, this season's races, the best placing), Shortcuts and the latest races join Needs your attention.
  - **Sub-tabs:** Import & Export, Export has Everything, A pedigree and Race records; Settings, Clocks has Connected now, Your clocks and Clock models. Settings, General shows units and money three across.
  - **The look:** every list's arrow is a thin chevron with room from the edge (the currency box's too, on the portal as well); calculator cards side by side are the same height with the answer at the foot; the bell's panel reaches the foot of the window again.
  - **Teams:** a team's birds can be ticked and leave together. **Stations:** the form links to Google Maps, with a ? on copying a position from it.
- **2026-11-11 (forty-fifth revision) — Certificates as PDFs, a tags column, calculator tabs, and Settings' tabs (owner's requests).**
  - **Pedigree certificates:** **Download** saves one as a PDF (the app's own web view prints it, no PDF library), and the list has filters, ticks, **Download selected** (a zip of PDFs) and **Delete selected**. Print and the PDF fit five generations on one A4 portrait page.
  - **Settings:** Reminders and Club notifications move to a **Notifications** tab, and Sample records to a tab of their own.
  - **The look:** the app's logo in the sidebar, and the program's logo on the portal's sign-in card; tags (Favourite, Archived, Training toss) in a column of their own just before the buttons; space above Import's drop zone; the calculators in four tabs with **Copy** on each answer; a team's birds filtered like every list; each row of the portal's licence with its **?**.
- **2026-11-11 (forty-fourth revision) — Backups to download, restores logged, more in Everything, and the last forms as popups (owner's requests).**
  - **Backups:** **Download** beside **Restore** saves a backup as one zip; **Restore from a file** takes it back, after checking it holds only a backup (L-09, L-16). A restore is logged with the Windows account that did it, the one name the logs hold (L-37, owner's decision), and shown in Settings and, for a week, on Home.
  - **Everything** also carries clocks, certificates, race weather, clock variations, prize tiers (with Money) and the person's own settings, and Import brings them back through their own rules; only photos stay in backups.
  - **Popups:** a long form scrolls inside its popup, with Cancel and Save as its bottom edge. The forms left on a club race's page, the register and Races' Other servers tab are popups too.
  - **Settings** loses the Icons tab, which was for development only; the tabs are General, Lofts, Clocks and Backups.
- **2026-11-11 (forty-third revision) — Import & Export, a pedigree's + Add, picker values, and the menus (owner's requests).**
  - **The app:** **Import & Export** between Logs and Settings, Import first: exported JSON files come back in, checked by the forms' rules, never twice (Keep or Use imported, for one or the rest), after a backup; JSON exports carry a header and the records' SHA-256 (L-16). Export moved there from Settings; the Everything file now holds the birds' parents and your own reminders, and the Reminders page has an Export. A pedigree's **+ Add** chooses a bird already here or adds a new one. Colour, strain and eye colour (now free text) offer a new value as "Add … as a new colour" and keep it; Bred by, Medicine and Nest condition get the same box. No + New in the top bar and no New race in the side menu. A restore no longer announces club posts already seen.
- **2026-11-10 (forty-second revision) — The new look everywhere, exports, deleting logs, and a few fields (owner's requests).**
  - **Both:** pages use the whole width and follow the look of Money, Health and the Birds pages; adding and editing are popups with a `?` on each field; the stylesheets `main`, `forms`, `popup`, `auth` and `parts` are the same files in the app and the server, compared by a test. The page toolbar and `toolbar.css` are gone: a page's buttons sit in its title row. The bulletin board shows posts as notes on a board.
  - **The app:** new optional columns `Races.WinningVelocityMpm`, `RaceEntries.NestCondition`, `RaceEntries.Points`, `Teams.RacingSystem` and `BreederEvaluations.GrandchildrenCount`; Export on each list of records and **Export, Everything**; four more calculators; log entries can be deleted; the club pages' adding forms are popups.
  - **Club server:** in a club's menu Races and Birds come under Overview, and Contact and hours, Rules and Policy are tabs of **About the club**; Export on the portal's lists, audited; entries can be deleted from the sign-in and error logs, never the audit log. The designs' change logs list them.
- **2026-11-09 (forty-first revision) — Clubs as one page, and a club's own menu (owner's sketch).**
  - **The portal:** Clubs is one entry listing the clubs a person may open, officials included; inside a club, its own menu comes over the sidebar, which shrinks to its icons, and replaces the club's tabs. Lists turn into cards below 76rem.
  - **The app:** Club holds My clubs (was Your clubs) and Bulletin board; inside a club, the same club menu. A club's bulletin board has its own address.
- **2026-11-09 (fortieth revision) — The portal's sidebar stays (owner's decision).**
  - **The portal:** a layout like Umbraco's back office (sections along a dark top bar, and a left bar that changes with the section) was tried and taken back out, as it looked worse. The sidebar and tabs stay.
- **2026-11-09 (thirty-ninth revision) — Bin and Logs at the foot of both menus (owner's request).**
  - **The portal:** the Bin is its own page, above Logs. **The app:** a Logs page between Bin and Settings, laid out as the portal's (L-37).
- **2026-11-09 (thirty-eighth revision) — Admins run clubs, RSVP, the recycle bin and the bulletin board (owner's decisions).**
  - **Server admins can do anything in a club** on the portal, races and birds included. Replaces "`ServerAdmin` has no rights inside clubs".
  - **A recycle bin** replaces "No Bin on the server": by category, under Logs for server admins and on each club's page for its officials; official records still aren't deleted. Checklist S-78.
  - **The bulletin board:** clubs, unions and national bodies post news with pictures, now or later; members read every club's in one list and are told unless they turned it off. National bodies now have officials, to post. Checklist S-79.
  - **Meetings:** yes or no in the app and on the portal; the invitation email optional; reminders 1 week to 1 hour before, chosen per meeting; meeting emails can be turned off.
  - **Members** replaces People in the portal's menu; erasing and moving someone are buttons beside them, and an official's asks a server admin. The portal's bell lines can be deleted, one or all. Checklist S-77.
- **2026-11-09 (thirty-seventh revision) — A club's pages, and regional unions (owner's decisions).**
  - **Clubs on the portal:** All clubs for server admins, and a page for each club with tabs for its overview, members, contact details and hours, rules, policy, meetings, its lofts, birds and results, and settings. Officials see only their own clubs. Checklist items S-74 to S-76 added.
  - **Policy and rules:** each club's own, or the server's standard, or a basic built-in text. New members read them before joining, and everyone can read them again in the app. A new policy asks members to agree again; new rules don't.
  - **Meetings:** officials book them on a calendar and choose All, Officials only or Members only, minus anyone left out. Those invited are emailed, and the app shows the meetings and reminds them.
  - **Regional unions and federations:** their officials read their member clubs without contact details, and don't suspend. National bodies have no people of their own. This closes that open decision.
- **2026-11-09 (thirty-sixth revision) — Server admins and club officials (owner's decisions).**
  - **Roles:** server admins and club officials. The support role is gone, and a club's admin role is merged into its officials, who have every tool of their clubs; only a server admin chooses them. Checklist items S-70 to S-73 added.
  - **Server members and Club members** replace the portal's Users page. Officials sign in to the portal and see only their own clubs, one at a time; only server admins see Server members, Logs and Settings.
  - **A member's phone number and address** can be changed by their officials or a server admin, and they are emailed who did it and who to contact. New: `Users.Address`, `Organizations.ContactEmail`, `ContactPhone`.
  - **Suspending:** with a reason and 30 days' notice, only **Download my data** meanwhile, then the membership ends, and the account is erased if it was their last club. Officials are suspended only by a server admin, and a club's only official needs someone to take over in the same step.
  - **Sample data** on the server, under Settings, System info, only where `SAMPLE_DATA` is turned on.
