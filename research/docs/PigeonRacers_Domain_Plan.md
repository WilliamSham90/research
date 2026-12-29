# PigeonRacers — pigeonracers.org: website, downloads, updates and licensing

The design for everything on `pigeonracers.org`: the website, the downloads and their release feeds, how the app and the club server update themselves, and the licence server. Decided with the owner on 12 and 13 November 2026 (see **Change log**). The club server's own licensing rules stay in `PigeonRacers_ClubServer_DB_Design.md`, **Licensing**.

## 1. Overview

```mermaid
flowchart LR
  subgraph cPanel["cPanel hosting"]
    W["pigeonracers.org<br/>website (static,<br/>one PHP file: the contact form)"]
    D["downloads.pigeonracers.org<br/>installers, server packages,<br/>signed release feeds"]
    L["licence.pigeonracers.org<br/>licence API and staff pages (PHP)"]
    P["portal.pigeonracers.org<br/>customer portal (PHP)"]
  end
  K["The release key<br/>(the owner's computer, offline)"]
  S["Club servers"]
  A["Windows app"]
  K -. "signs each feed" .-> D
  W -- "reads the feeds" --> D
  L -- "reads the feeds (same account)" --> D
  S -- "activate / renew" --> L
  P -- "private API: keys, paid time" --> L
  S -- "an update: feed and package" --> D
  A -- "an update: feed and installer" --> D
  A -- "club API" --> S
```

- **Four folders, four git repositories,** each deployed to its own address: `pigeonracers.org` (the website), `downloads.pigeonracers.org` (the downloads, the feeds and the release tools), `licence.pigeonracers.org` (the licence server) and `portal.pigeonracers.org` (the customer portal, section 6a).
- **The names are frozen, not the host.** `downloads.` is built into every app and server, and `licence.` into every server's `LicenceServerUrl`. Moving either to another host later is a DNS change that nobody notices.
- **The free app calls only the downloads feed**, to update itself (L-39). It sends nothing: a plain download of a public file, with no identifier. There is no licence code in the app.

## 2. The downloads and the release feeds

**Paths on `downloads.pigeonracers.org`:**

```
/app/releases.json                                   ← the app's feed: every version
/app/releases.json.sig                               ← its signature
/app/latest/win-x64, /app/latest/win-x86             ← redirect to the newest installer (the website's links)
/app/1.0.1/PigeonRacers-Setup-1.0.1-x64.exe
/app/1.0.1/PigeonRacers-Setup-1.0.1-x86.exe
/app/1.0.2/SHA256SUMS.txt                            ← each file's SHA-256 and name, as sha256sum reads them (written by publish)
/server/releases.json, /server/releases.json.sig
/server/1.0.1/PigeonRacers.Server-1.0.1-linux-x64.zip
/.well-known/security.txt                            ← where to report a security problem; Expires renewed with the website's
```

**One feed per product, every version listed:**

```json
{
  "product": "app",
  "published": "2026-11-13T12:00:00Z",
  "versions": [
    { "version": "1.0.1", "date": "2026-11-13",
      "notes": ["Updates itself.", "…"],
      "contract": false,
      "schema": "20261112161205_PigeonHistory",
      "withdrawn": null,
      "files": [ { "platform": "win-x64", "url": "https://downloads.pigeonracers.org/app/1.0.1/PigeonRacers-Setup-1.0.1-x64.exe",
                   "size": 61004800, "sha256": "…" } ],
      "checksums": "https://downloads.pigeonracers.org/app/1.0.1/SHA256SUMS.txt" }
  ]
}
```

- **`withdrawn`** keeps a version listed but never offered, with the reason (for example a security hole, L-34, S-45).
- **`contract`** (server only) marks a release whose database change drops what older versions used. Going back past it needs the backup taken before it (section 5).
- **`schema`** (app only, owner's request, 13 Nov 2026) is the version's newest database migration, written by `release.cs publish` from the app's source (`release.cs schema` sets it on a version already published). Going back compares it with the records' own migrations to say, before it starts, what the older version doesn't know.
- **`checksums`** (22 Dec 2026, decided for William while he was away) is where the version's `SHA256SUMS.txt` is, on every version published since; `release.cs verify` then requires it in the site folder and on the hosting, and the website shows its link only where a version has one. The app and the club server don't read it.
- **The newest version** is the highest one that isn't withdrawn. The website, the licence server, the app and the club server all read it from the feed.
- **A feed started afresh** (owner's decision, 16 Nov 2026): `release.cs restart --product app --confirm app` takes every version out of a feed, moves their files beside the site (`retired\`, never uploaded), and signs the empty feed with its `published` time still moving forward, so the next version may be lower. The app's feed started afresh at **1.0.0**, its first standard release, after the test versions 1.0.1 to 1.0.6. A copy already on a higher version never updates to a lower one by itself: **Go back** (Settings, Updates) to it, or reinstall. The club server's feed wasn't restarted (it stays at 1.0.2).
- **Static files:** the feeds are the downloads API. Nothing on `downloads.` runs code.

**Every feed is signed with the release key** (owner's decision, 13 Nov 2026), because the hosting is shared and the installers aren't code-signed yet: whoever took over the hosting account could otherwise push their own program to every computer through the updates.
- **The key:** an ECDSA P-256 key, made once on the owner's computer by `release.cs new-key` (in the downloads repository's `tools\`) and kept there in Windows' key store, for the owner's Windows account only, **never on the hosting and never in a repository**. A copy, encrypted with a passphrase by `release.cs backup-key`, is kept offline (a USB stick in a drawer). Losing it means no update can be published until a new key ships in an installer people download by hand.
- **The signature:** `releases.json.sig` is `{"keyId": "release-2026-11", "signature": "…"}`, an `ES256` signature (the two 32-byte numbers side by side, base64) over the exact bytes of `releases.json`.
- **The public key is built into the app and the club server**, by key ID, with room for a second key: a new key ships one release before it signs anything (as for licences, R-09).
- **Publishing:** `release.cs publish` first checks each file's own version, platform and build date against what it is published as, and refuses with the reason (S5); then it copies the files into the site folder, measures their size and SHA-256, adds the version to the feed, signs it, and writes the `latest` redirects. The site folder is then uploaded, and `release.cs verify --live` compares the hosting with the signed copy (read only).
- **Caching:** the feeds, installers and packages are sent `Cache-Control: no-cache`, so a browser asks again on every use (with the ETag or Last-Modified the hosting sends) and a build replaced under its own number is never served stale. `publish --replace --confirm-uploaded` stays (owner's decision, 18 Nov 2026) and says plainly that copies already on that number are never offered the new build, and that the next number is the safe way.

**What the app and the club server check before installing anything:**
1. The feed comes from `https://downloads.pigeonracers.org` and is at most 1 MB.
2. Its signature is valid for a key built into the program, and its `product` is right.
3. Its `published` time isn't older than the newest feed this program has already seen, so an old feed can't be replayed to hold back a fix.
4. The version is newer than the one running, isn't withdrawn, and has a file for this platform on `https://downloads.pigeonracers.org`.
5. The downloaded file has exactly the feed's size and SHA-256. It is checked again just before it runs.

Anything else is refused and logged; the program carries on as it is.

**Code signing (Authenticode)** comes on top once a certificate is bought (open decision; certificates now last at most 460 days, and Azure Artifact Signing is the cheapest route). The installers, the app's `.exe` and the server's files are signed then; the feed signature stays. The app's build is ready (owner's request, 17 Nov 2026): `build-installers.ps1 -CertificateThumbprint <thumbprint>` signs the app's own files (`PigeonRacers.exe`, `PigeonRacers.dll`, `PigeonRacers.Shared.dll`), each Setup and its uninstaller, SHA-256 with an RFC 3161 timestamp, with any certificate Windows' store holds (a hardware token's or a cloud signing service's shows there too), and checks each Setup's signature after. The installers name their publisher **Pigeon Racers**.

## 3. App updates

- **Installed per user** (owner's decision, 13 Nov 2026), into `%LOCALAPPDATA%\Programs\PigeonRacers` (`PigeonRacers (32-bit)` for the 32-bit build), so updates need no administrator and no Windows prompt. The installers are the Inno Setup ones from `Pigeon Racers Local\installer\`; ClickOnce isn't used.
- **Checking:** in the background, 30 seconds after the app opens and then once a day while it runs, never delaying the start; offline it simply fails quietly and tries again later. **Settings, Updates** (its own tab, owner's request, 13 Nov 2026; also the **?** menu's **Updates**; in three sub-tabs, **This copy**, **Go back** and **History**) shows this copy (version, 32 or 64-bit, installed per user, the downloads site, when it last checked), **Check now**, **Check for updates automatically** (on unless turned off), what's new, **Go back to an earlier version**, and the versions this computer has had, each with **View** for the notes of the version it went to (owner's request, 13 Nov 2026: a jump over several versions shows the one reached).
- **Downloading:** the daily automatic check downloads a newer version by itself; **Check now** only finds it and shows its size ("PigeonRacers 1.0.3 is available: a 58.2 MB download.") with **Download now**, which downloads it with its progress (owner's request, 13 Nov 2026). Either way the installer for the app's own architecture goes to `%LOCALAPPDATA%\PigeonRacers\Updates`, is checked (section 2), and only then is the person told it is downloaded and checked, with **Restart and apply**.
- **Installing:** on closing the app (or **Restart and apply**), the app first backs up the records and photos ("before update", owner's request, 13 Nov 2026; once per version, and nothing installs if it fails), then starts the installer silently and closes. The installer waits for the app to have closed (up to a minute), installs, and with **Restart and apply** opens the new version. Nothing is asked.
- **Running an installer by hand over an installed copy** (owner's request, 13 Nov 2026) updates that copy in its own folder: no location page, a Welcome page saying which version it replaces and that the records stay, and an existing desktop shortcut kept. Over the same version it asks before repairing; over a newer one it asks before putting the older back (No is the default). A silent run, the app's own update or **Go back**, is never asked.
- **Until the installers are signed** (R-06; the owner's choice, 13 Nov 2026: not yet), Windows SmartScreen warns on a first download from the website ("Unknown publisher"). The Download page says so beside the buttons: compare the SHA-256 first, then **More info**, **Run anyway**. Updates from inside the app never show it, as the app downloads and checks them itself.
- **The records:** the new version backs the database up before changing it, as every start does (L-07); its first start also backs up when it was installed some other way, by hand or by an older version, so every step has a copy from just before. The local database only ever grows, so any version still opens it (`PigeonRacers_DB_Design_v2.md`, **Changing the schema safely**).
- **Older versions:** each version's installers stay on `downloads.` and the website lists them. An older version installs over a newer one the same way and ignores the newer columns; it updates itself back to the newest version unless **Check for updates automatically** is turned off.
- **Going back** (owner's requests, 13 Nov 2026): **Go back to an earlier version** lists every version the signed feed offers this platform (the same rules: signed, not withdrawn, from the downloads site), each with its day and download size. The list starts on the running version and the button says **Stay on 1.0.x**; picking an older one shows its notes and size and adds **Go back to 1.0.y**. When the records hold information added after that version (its `schema` is older than their newest migration), a warning says what, in plain words, and that nothing is deleted: it stays in the records, isn't shown or changed by the older version, and shows again after updating (the records only ever grow, so nothing is ever removed). Its installer is downloaded and checked as any update's, the records are backed up ("before going back") and that backup is also kept as a zip in `Backups\Kept before going back`, a folder no version prunes (the newest three are kept; it restores with Restore from a file), and it installs to reopen; a newer update waiting is dropped. An older version opening records a newer one used says so on **Settings, Updates** ("This data was also used by PigeonRacers 1.0.4. Update to see all features."). Once that installer has started, **Check for updates automatically** is turned off, or the older version would update itself straight back: the person turns it on again once a fixed version is out, and until then gets no updates, fixes included. Only ever at the person's request.
- **The browser preview** has no updates.

## 4. Club server updates

The licence renewal (every 14 days, or **Check for updates** under **Settings**, **System info**) names the newest version (`latestServerVersion`). When it is newer than the running version, the server reads the signed server feed and shows the update and its notes to server admins on **System info** and in the bell.

**Docker (the setup in `docker\`):**
1. A server admin presses **Update now**. The prompt says: "PigeonRacers makes a backup, updates the database while the server keeps running, then restarts. Nobody can use the server for up to 5 minutes (usually under one)." If a race is being clocked today it says so too.
2. The program downloads the package to the shared `updates` volume, checks it (section 2), and writes an update request. It never runs the update itself.
3. **The `updater` service** (no published port, never on the internet-facing network, no Docker socket) checks the request against the signed feed again, with its own built-in key, then:
   - takes a full backup with the backup login (`COPY_ONLY`, named `…_before-<version>.bak`), which the `backup` job copies to the backup folder within seconds (only SQL Server's own user and its group can read its backup files);
   - unpacks the package into the `program` volume (`versions/1.0.2/`), refusing any path that leaves it;
   - runs the new version's migration bundle with the migration login, while the old version keeps serving (expand → migrate → contract keeps the old version working on the new schema);
   - switches `program/current` to the new version and asks the program to restart.
4. **The program restarts** (Docker starts it again) and runs the newest version it finds: the one in the `program` volume when it is newer than the one built into the image, otherwise its own. Its folder is mounted read-only.
5. **If the new version doesn't start** within 3 minutes, the updater switches back to the previous version, which still works on the new schema, unless the release is a `contract` one; then it says so and the backup is restored by hand (section 5).
6. **Progress** ("Backing up", "Updating the database", "Restarting", "Done" or what failed) shows on **System info** and in the updater's log. The two previous versions are kept in the volume.

- **The program never holds** the migration login, the backup login or the Docker socket; the updater holds the first two, as the `migrate` and `backup` jobs do.
- **Windows servers:** for now **System info** shows the update with its download link and the steps (back up, run the migration bundle with the migration login, replace the program folder, start the service). A Windows updater service comes later.
- **Your own hosted service on Azure** is updated by your own deployment.

## 5. Older versions

- **The app:** **Settings, Updates**, **Go back to an earlier version**, or any version's installer from the website's **Older versions** list. No restore is needed (section 3).
- **The server:** going back is safe within expand → migrate → contract: the previous version still works on the newer schema. **A contract release** (its feed entry says `"contract": true`, and its notes say so) can't be gone back past without the backup taken before it: stop the server, restore that backup, start the older version.

## 6. The licence server

**Plain PHP on the cPanel hosting** (owner's decision, 12 Nov 2026), grown from the test licence server, using only PHP's own `openssl`, `pdo_mysql`, `curl` and `mbstring`: no Composer packages, keeping the spirit of the first-party rule. It keeps the test server's API and licence format exactly, so club servers need no change beyond its public key; a licence's header is typed `licence+jwt`, which installed club servers accept without asking for it (LA-21).

| The design (`PigeonRacers_ClubServer_DB_Design.md`) | On cPanel |
|---|---|
| ASP.NET Core 10 | PHP 8.5 or newer (owner's decision, 13 Nov 2026: the version on the hosting), with `mbstring` as well; on CloudLinux hosting the MySQL driver is ticked as `nd_pdo_mysql` (the same driver built with mysqlnd). A PHP missing any of these is named on every page and command. `public/` is the subdomain's document root and holds only `index.php`, `.htaccess`, `.user.ini` (PHP's settings for the site) and the staff pages' stylesheet; everything else is in `private/`, outside it. 8.5.14 or newer is strongly advised (the newest 8.5 when last checked; 8.5.12 fixed two critical flaws): the staff pages' **Server info** warns below it. Session upload progress is off, as PHP advises. |
| The signing key in Key Vault (S-50) | **For now a key file** (owner's decision, 13 Nov 2026), in `private/keys/`, readable only by the hosting account and never committed. **S-50 is open** until it moves to Key Vault, which PHP calls over REST with a certificate credential. **A next key** (S3): made ahead by `private/bin/key.php make` (its private half encrypted with a passphrase and kept offline), named in `config.php` and published with the current one at `/licence/v1/keys` (a JWK set), so a club server release trusts both, under the same issuer; once it does, `key.php switch` makes it the one that signs in a single change of `config.php`. |
| Azure SQL, `OrganizationLicences` temporal | **MySQL (MariaDB) on the same host**, Remote MySQL off. The temporal history becomes `organization_licences_history`, a row written by the code on every change. |
| `LicenceEvents` insert-and-read only | `licence_events` and `organization_licences_history` live in a **second database** where the program's login may only `INSERT` and `SELECT`. |
| Staff with two-step verification (S-50) | Staff sign in with a password and an authenticator code (TOTP), required before anything else, set up at the first sign-in by scanning a QR code the server draws itself (or typing the key); sessions end after 12 hours, or after an hour unused; passwords are stored and checked as the customer portal's (Argon2id, 12 to 128 characters, not a common one or the person's name; one stored the old way still works and is stored anew at its next sign-in); a password made for someone (a new account, a reset) works for 3 days and only to choose their own before any page opens; every form carries an anti-forgery token; sign-in is throttled. There are two kinds: **Staff** look after the installations, their licences and the logs; an **Admin** does that too, and adds, blocks, removes and resets the others, changes their kind, blocks internet addresses and removes installations, each change needing a fresh code from the admin's own authenticator and recorded in `staff_events` (in the events database, with every sign-in and refused password or code). Nobody does it to themselves, and there is always an admin left; a password change, a block, a removal or a reset ends that person's sessions at once. A removed person's name stays on what they did. **A blocked address** (one, or a range) is refused on every staff page, sign-in included; the API for club servers and the customer portal is never held up by it, and whoever holds the hosting account can undo a block from cPanel's Terminal. Plus two-step on the cPanel account itself. |
| A background job every hour | `private/bin/cron.php`, run hourly by cPanel's cron, and before every renewal: trials end, grace starts, suspension follows. It prints nothing when all is well and one plain line per problem, so its email means something. |
| Backups | `private/bin/backup.php`, nightly from cron: a dated copy of both databases at one moment, in plain PHP through PDO (no `mysqldump`), owner-only, never in `public_html` or the site's folder (only under `private/`); the signing key only when asked, encrypted with a passphrase. `private/bin/restore.php` puts a copy back, checked against its manifest, loaded beside the live tables and swapped in only once every table's rows check out and `config.php`'s `data_key` reads it (a copy that fails changes nothing; `data_key` is kept with the key copy, never in a database copy); the tables it replaced stay parked until `--undo` puts them back or `--finish` drops them, and a run stopped at any step is ended by one of the two; it ends every staff session and names what it undid (staff changes and customer-portal time since the copy); the checks prove copy, wipe and restore on MySQL and MariaDB (S2). A server that renewed after the copy needs a new activation code. |
| A health check | `GET /health` answers `200 {"status":"fine"}` only when both databases answer, the key signs, the hourly job ran in the last two hours and the feeds read, otherwise `503`; never which part (staff see that on **Server info**). No-store, rate-limited, for an outside uptime checker. `/licence/v1/meta` stays fixed words. |
| — | **The newest versions** come from the feeds on the same account (section 2) and are named in every activation and renewal (`latestServerVersion`). |

- **The staff pages:** **Installations**, filtered and searched as the app's Bird Data (name, contact, notes, version or ID; who hosts it; its state; its licence), with **Needs attention** (a trial in its last 3 days, a payment due within 30, overdue or suspended, no renewal for three weeks, an activation code that ran out unused, a refused login in the last 30 days) and **Export CSV** (each export recorded in `staff_events`); an installation in tabs (**Overview** with its details and notes, editable; **Licence and payments**; **Actions**, each confirmed with a tick; **Events**), and, for an admin, one or several removed for good after a page that names them and asks for a fresh code (what happened to them stays in the logs; a club server still using one is refused at its next renewal and becomes read-only when its stored licence and grace end); **Staff** (People and Blocked addresses); **Logs** (sign-ins, staff changes, every licence event, and the errors, each searched, filtered by what, who and day, and exported; nothing in them can be changed or deleted); and under the person's name in the bar, **Server info** (PHP's version, both databases, the signing key's fingerprint and that it signs, the setup token, the hourly job's last run, database changes not yet applied, the feeds; and the secret files' protection: `private/.htaccess` refusing, `private/` not answered over the web, `config.php` and the key readable by the hosting account alone, more than one admin able to sign in; each line saying what is wrong and what to do); **Your account** (change your password, end your other sessions). No script runs on them.
- **The first staff account** is made once, either with `php private/bin/staff-add.php` in cPanel's Terminal or on `/staff/setup` with the one-time setup token from `private/config.php`; either makes an admin. That page refuses once any staff account exists. When nobody can sign in to make one (a first password ran out unused), `php private/bin/staff-reset.php <email>` gives an account a new first password, as **New password** under Staff does.
- **Email:** none yet (owner, 13 Nov 2026). Activation codes are shown to staff and passed on by hand.
- **Plans and features:** the launch plan (price 0, every feature) is seeded; new plans are added by a database change until a plans page is needed.
- **The risk, honestly:** whoever takes over the hosting account can sign licences while the key is a file. Two-step on cPanel, a separate cPanel account for `licence.` where the plan allows it, nothing else running beside it, and moving the key to Key Vault are the answers. Changing the key means a club server release with the new public key, and every server activated again.
- **Until the real key exists,** club servers trust only the test key, so the real licence server can run at `pigeonracers.createdbywilliam.co.za` with that test key.

## 6a. The customer portal

**portal.pigeonracers.org** (owner's decision, 15 Nov 2026), its own design document: `PigeonRacers_Customer_Portal_Design.md`. Where the people who run club servers make an account (optional two-step, Remember me and remembered computers for 30 days), get a free trial key or buy 1, 3, 6 or 12 months (test prices in rand; payments emulated for now), copy their keys, see their billing and receipts, and ask for help. Its own PHP program and database, on the same hosting, asking the licence server over a private API (`/portal/v1`, its key's hash in the licence server's settings) to make keys and add paid time (owner's decision). One free trial per server's internet address (owner's request). While it is tested it sits behind cPanel's Directory Privacy, and refuses every page without it (owner's decision).

## 7. The website

- **Static pages, and one PHP file for the contact form** (no WordPress): Home, Download (the two Windows installers, their notes, size and SHA-256, and older versions), For clubs (the club server), FAQ, Docs, Blogs, Privacy, Contact, a 404 page, `/.well-known/security.txt`, `robots.txt` and `sitemap.xml`.
- **Folders and addresses** (owner's request, 15 Nov 2026): `site/pages/` holds the pages (`/download` is `pages/download.html`); `site/Documentation/DesktopApp/` and `ClubServer/` the docs, one folder per category (`/docs/desktopapp/<category>/<page>`); `site/Blogs/` the posts (`/blogs/<post>`). `.htaccess` maps them, sends the files' own paths and the old `.html` addresses to the one address, and answers anything else with the 404 page. A product has no docs page of its own (owner's request, 17 Nov 2026): `/docs/desktopapp` and `/docs/clubserver` lead to its first page, whose menu lists the rest; `site.cs check` makes sure they still do. Folder names keep their capitals (the hosting is case-sensitive); addresses are lower case.
- **One header and footer, one style:** `pigeonracers.org/tools/site.cs` (run on this computer, never on the hosting) stamps every page's head, header and footer from `tools/layout`, the docs' menus and the docs' front-page lists, the blog's lists and the sitemap, and checks links, icons, headings, titles and descriptions. It also joins the style from its parts (`styles/`, one file per section; owner's request, 9 Dec 2026) into `site/css/site.css`, the one file a visitor loads, and its check fails when that file is stale. Its `test-live` proves `.htaccess` on Linux Apache (`tests/apache`).
- **The menu** (owner's request, 15 Nov 2026): Home, Downloads (Desktop app, Club server), Blogs, FAQ, Docs, Contact and **Portal**, which links to `#` and says *Coming soon* until the portal exists. Downloads' list (each choice with a line under it, and its icon in the phone's panel) opens on hover or keyboard focus without the script, and by click, tap and Escape with it (hover only with a mouse on a wide screen); on a wide screen it fades and slides in and out with GSAP (owner's design, 9 Dec 2026). Below 64rem, with the script, the menu is a **Menu** button opening a full-screen panel that slides in from the right with GSAP (owner's request, 15 Nov 2026; at once for reduced motion): the page behind is inert and doesn't scroll, focus goes to its X and back to Menu, and the X, Escape, a followed link or a wider window close it. Without the script its links wrap.
- **The footer** (owner's design, 9 Dec 2026): the logo and its one line; The app (Download for Windows, Older versions, Installing PigeonRacers, Your first steps), Clubs (Club servers, What a server needs, Activating your licence, Joining your club) and Learn (Docs, FAQ, Blogs); then a line with © and Privacy and Contact. Wide, the columns sit beside the logo; on a tablet in a row under it; on a phone in two columns, Learn across under them. Its parts rise into view a moment apart when it is scrolled to (opacity and position only, so its links never leave the Tab order); a footer already on screen, or with reduced motion, stands still. Links to social media wait for the owner's addresses.
- **The home page:** the opening (the words in the middle, then the app itself, large, standing on a tinted floor that holds four plain facts), three picture rows (birds and pedigrees; race day; breeding, health and money), the club server, how it works in three steps, five questions beside three good places to start, the latest posts, reviews (an invitation until there are real ones: none are made up) and a closing call to download. A section's heading has its line beside it and pictures take turns left and right, so no section leans to one side (owner's request, 15 Nov 2026; kept this way since 9 Dec 2026).
- **The other pages** (owner's request, 9 Dec 2026): each opens with the same head, its name and what it is for with one picture beside them. **FAQ** has its groups' names beside them to jump by; a question eases open and shut, and a link to one question opens it. **Docs'** front page lists every page of each product under its category, made from the pages themselves. **Blogs** shows each post as its picture, day, reading time, name and a line about it; a post has its picture under its name, its words in one column and one next step at its end. **Download** has a button in its head, then the two installers, what's new, which one to take, installing in three steps, updates and older versions. **Contact** is the form with the email address and what to tell us beside it. **Privacy** has its parts' names beside it to jump by, as FAQ has. **For clubs**, **FAQ** and **Blogs** end in a closing call. **The 404 page** says "This page has flown" under a large 404, with Home and Download and a list of the places most likely wanted.
- **Pictures** (owner's request, 9 Dec 2026): every page has at least one, but Privacy, the two pages after a message and some of the docs' own pages. The docs' pictures show the desktop app itself, whole and with a caption, from a loft of made-up birds (owner's request, 26 Dec 2026); one frame holds all the others (4:3, 16:9, or the app's own 16:10); the home page's opening and Download's head show the app itself, and until the owner's own pictures are in, every other one shows one stand-in, `site/img/placeholder.svg`. The site's README lists every place and how to put a picture in. JPEG and WebP are served and cached as the other pictures are.
- **Docs and the blog** have no scroll animation: GSAP is on every page for the menus and the footer, ScrollTrigger only on pages that move.
- **The look** (owner's request, 9 Dec 2026: clean, easy to read, not generic): light pages, with navy only in the menu, the footer and the home page's closing call. The app's colour tokens; Saira (a little narrower for the pages' headings, by the font's own width axis) and Barlow, served from the site itself; `--radius-base: 4px`; no box-shadows; a visible 2px focus outline; never colour alone (a link in a sentence keeps a thin line under it); the brand kit's logo and favicon (white logo on navy or blue only). A page is built from shared parts (section, page head, picture and picture rows, steps, link list, questions, post cards, closing call), listed in the site's README: a new page reuses them. No capitals-only labels over headings and no grids of icon cards. The menu and the footer stay as the owner designed them (9 Dec 2026).
- **Animation:** GSAP with ScrollTrigger (owner's request, 13 Nov 2026), served from the site itself at a pinned version, never from a CDN, and used sparingly (owner's request, 9 Dec 2026). A link's hover is one line that draws in from the left and leaves to the right; the current page keeps a 2px line (owner's request, 9 Dec 2026). Arrows and pictures move a little when pointed at, and questions ease open and shut. The home page's opening plays once: the words, the picture, then, on a wide screen, the line home (a bird's line to the loft) drawn behind the picture. Pictures rise into view once as they are scrolled to; nothing else does. Everything appears at once for people who ask their system for reduced motion, and the pages work without JavaScript.
- **Downloads without JavaScript:** the buttons link to `/app/latest/win-x64` and `win-x86` on `downloads.`; with JavaScript the page also shows the version, size, SHA-256 and notes from the feed.
- **Headers:** a strict Content-Security-Policy (scripts and styles only from the site, `connect-src` only `downloads.pigeonracers.org`, forms posting only to the site), HSTS, `nosniff`, no framing, no referrer outside the site. No cookies and no analytics.
- **Contact:** a form, with the owner's email address beside it (owner's decision, 13 Nov 2026).
- **The contact form** (owner's request and choice, 15 Nov 2026: small PHP on the website, S-86): name, email address, what it's about (the app, a club server licence, something not working, a review, something else) and the message. It posts to `/send-message`, the site's only PHP file (`site/send-message.php`); its code and settings are in `site-private`, beside the web folder (in the home folder when the site is in `public_html`). The message is emailed over SMTP (SSL/TLS or STARTTLS only, the club server's rules) from the site's own mailbox to the one address in its settings, with the visitor's address as the Reply-To; they get no copy, and nothing is stored. Only the site's own pages may post; a hidden field catches robots (they, like anyone whose browser filled it in, hear "not sent"); at most 3 messages from an address in 10 minutes, 10 a day and 50 from everyone a day, the address kept only as a hash with a daily key. The visitor lands on **Message sent** or **Message not sent** (not indexed), whose **Back to the form** keeps what they typed. Until the settings are filled in, every message is "not sent" and points to the email address. `site-private/bin/test-send.php` tries the settings from cPanel's Terminal. PHP 8.5, as the licence server's.

## 8. Hosting checklist (cPanel)

The step-by-step guide is `Scope & other\guide\cPanel-setup.md`.
- [ ] The subdomains `downloads.` and `licence.` added, each with its own document root outside the website's folder; `www.` redirects to the apex.
- [ ] AutoSSL covers all four names; every name redirects HTTP to HTTPS and sends HSTS (no preload yet).
- [ ] The licence databases and their two logins; Remote MySQL off; the hourly cron.
- [ ] Limits: disk, inodes, the largest file and monthly bandwidth (a version of the two installers and a server package is about 170 MB).
- [ ] `security.txt` with an `Expires:` less than a year ahead, and a reminder to renew it.
- [ ] The contact form: a mailbox for it, `site-private` beside the web folder with its `config.php`, and a test message.
- [ ] Email DNS: SPF, DKIM and DMARC at the apex once a mailbox exists; `v=spf1 -all` on `downloads.` and `licence.`.
- [ ] CAA records only after checking which certificate authority AutoSSL uses.
- [ ] The licence databases backed up off the host every day.

## 9. The release flow

1. Run the release gate (Part 3 of the security checklist).
2. **App:** raise `<Version>` in `Directory.Build.props`, then `installer\build-installers.ps1`, into `Builds\app\<version>\` in the project's root. **Server:** the same, then `tools\build-server-package.ps1`, into `Builds\server\` (the Dockerfile's `package` stage, zipped with `/` in its paths, as Linux reads them).
3. `release.cs publish` in the downloads repository's `tools\`: adds the version to its feed, signs it, writes the `latest` redirects. Mark any version with a known hole as `withdrawn`.
4. Upload the downloads site folder (the new version's files first, the feed last).
5. Everything else follows: the website lists it, the licence server names it at the next renewal, servers offer **Update now**, apps update themselves.

## 10. Still open

- Code signing: which certificate and in which name (country, personal or business).
- The CA used by AutoSSL, before any CAA record.
- The cPanel plan's limits, whether its outbound address is fixed, and whether `licence.` can have its own cPanel account.
- Moving the licence key to Key Vault (S-50).
- A Windows updater service for self-hosted Windows servers, and a container registry for Docker images.
- **The customer portal's real payments, VAT and more currencies** (`PigeonRacers_Customer_Portal_Design.md`, **Still open**). The website's Portal link stays `#` until it opens.

## Change log

Newest first.

### 2026-12-26 — The desktop app's docs in detail, with pictures of the app (owner's request)
- **The website:** the desktop app's docs cover every part of the app but its club pages, with five new pages (Finding your way round, A bird's own page, Pedigrees and certificates, A toss from basket to home, A race from start to finish) and 63 pictures of app 1.0.2 with made-up birds. The Clubs pages wait for the owner's word.

### 2026-12-26 — The licence server: admins and staff, blocked addresses, Logs, installations removed (owner's request)
- **Two kinds of staff account**, Staff and Admin; a person can be removed. **Blocked addresses** for the staff pages. **Logs**, one entry with everything recorded, searched, filtered and exported; PHP's errors in `private/data`. **Installations can be removed**, one or several. **Server info** (was "This server"), Your account and Sign out are one menu under the person's name. New: `staff_users.role` and `removed_at`, `blocked_addresses` (`007`), an index on `licence_events` (events `004`).
- **Decided while building it, for William to confirm:** every account there before is an Admin and a new one is Staff unless chosen; staff still block an installation and read and export the logs, and only admins remove one; a block covers the staff pages alone, never the API; a removed person's email address stays in the logs with what they did; removing a server that had a free trial lets its internet address start another.

### 2026-12-22 — The licence server: a restore parked until finished or undone, and the bug review's fixes (decided for William while he was away)
- `restore.php` keeps the data it replaced parked until `--finish` (drops it, for good) or `--undo` (puts it back), and refuses a copy that `config.php`'s `data_key` can't read; `staff-reset.php` makes a new first password for an account when nobody can sign in to; `/health` takes 360 calls an hour per address and counts a feed failing only once its reads have failed for 6 hours. (22 Dec 2026, decided for William while he was away: the bug review of batch L3, `agent\board\briefs-2026-12-21\licensing-L4-review-fixes.txt`.)

### 2026-12-22 — The licence server: a licence's own type, a next key, backups (decided for William while he was away)
- A licence's header is typed `licence+jwt` (issued, never required: LA-21); **a next key** is made ahead, published at `/licence/v1/keys` and switched to by `key.php switch` (S3); **backups**: `backup.php` and `restore.php`, the restore proved in the checks (S2); `/.well-known/security.txt` as the website's. (22 Dec 2026, decided for William while he was away: the research's items 1 to 3, `licensing-portal-downloads.md`, and Suggestions S2 and S3; William makes the real key and its next key himself, by the guide's 6j.)

### 2026-12-22 — The downloads: a version's checksums named in its feed (decided for William while he was away)
- A version published from now on carries **`checksums`**, the address of its `SHA256SUMS.txt`, so `release.cs verify` can require the file where it was written and the website can stop guessing by date. Additive: the app and the club server ignore it. (22 Dec 2026, decided for William while he was away: the review of batch D1, finding 4.)

### 2026-12-22 — The downloads: what publish is given, the hosting checked, installers revalidated (decided for William while he was away)
- **Publishing** checks each file's own version, platform and build date first (S5), and `release.cs verify --live` compares the uploaded site with the signed copy. **Caching:** installers and packages are `no-cache` instead of a year's `immutable`, so a build replaced under its number is never served stale; `--replace --confirm-uploaded` stays and says what it costs. **Also:** a `SHA256SUMS.txt` beside each new version's files, `/.well-known/security.txt` on downloads, HSTS with `includeSubDomains` there. (22 Dec 2026, decided for William while he was away: Suggestions S5 and S6, the handoff of 8 Dec 2026, and the Small items of the research's downloads list, `licensing-portal-downloads.md`.)

### 2026-12-22 — The licence server: health, the secret files' protection, staff passwords (decided for William while he was away)
- **This server** checks the private folder's lock, that `private/` isn't answered over the web, the files' permissions and that more than one staff account can sign in (S8); **a health address**, `/health`, fine or failing for an outside checker, with the detail on This server (S4); the hourly job prints only problems.
- **Staff:** passwords stored and checked as the customer portal's; a password made for someone works for 3 days and only to choose their own; sessions also end after an hour unused; each CSV export recorded. A repeated customer portal order with other contents is refused. This server asks for PHP 8.5.14. (21 Dec 2026, decided for William while he was away: the research's items 4 to 10, `licensing-portal-downloads.md`.)

### 2026-12-20 — The licence server: the logo, and requests at once (owner's requests)
- **The staff pages show the logo** in their bar, sign-in included: the brand kit's small cut, `public/logo.svg`, the one image the site serves; its policy lets images in from the site alone.
- **Requests at once:** one free trial key per customer portal account is kept by a unique column (`trial_account_id`, migration `005-trial-account.sql`); a transaction the database undid to break a deadlock is run again; the login a renewal replaced is answered `409` in the minute after that renewal, so two renewals sent at once are one renewal; after that minute it keeps working until the server first uses a newer one, and each renewal with it is shown to staff under Needs attention (S-65).

### 2026-12-20 — Brought in line with what is built (the documents checked against the code, owner's request)
- **The release tool** is one file, `release.cs` (`new-key`, `backup-key`, `publish`, `withdraw`, `restart`, `schema`, `verify`); this plan still named `new-release-key.cs` and `publish-release.cs`. The key lives in Windows' key store for the owner's Windows account, with a passphrase-encrypted copy offline, as built on 13 November 2026 (the downloads repository's `README.md`).
- **Builds wait in `Builds\`** in the project's root, the installers in `Builds\app\<version>\` and the server's packages in `Builds\server\` (owner's request, 20 Dec 2026), until `release.cs publish` copies them into the site folder.

### 2026-12-09 — The website's pages reworked (owner's request)
- **The website:** the owner found the pages generic and without pictures, and asked for a clean, easy to read site with subtle movement and reused sections. The pages (not the menu or the footer, which stay as designed) are rebuilt from shared parts on light pages. This replaces the navy band at the head of every page, the grids of icon cards, the capitals labels over headings, and the centred headings and alternating tinted bands of 15 Nov 2026 (what those were for is kept: a heading's line sits beside it and pictures take turns, so no section leans to one side). Every page but Privacy, the two after a message and the docs' own pages has a picture, one stand-in until the owner's own are in. FAQ and Privacy have a jump list, and questions ease open; the docs' front page lists every page; the blog's cards carry pictures; Download has a button in its head; the 404 page is fuller. Scroll animation is cut back to pictures rising into view, and the opening's line no longer keeps moving. The style is one file per section, joined by `site.cs`; JPEG and WebP are served and cached.

### 2026-12-09 — The website's wide menu, footer and links (owner's design and request)
- **The website:** on a wide screen the menu is the owner's design: a line under each link drawn in on hover, 2px for the current page, and Downloads' list as titles with a line under each, fading in and out with GSAP; the phone's panel is unchanged. A new footer (The app, Clubs, Learn, then © with Privacy and Contact) rising into view as it is scrolled to. Every link's hover is the same drawn line; links in sentences keep a thin line at rest. The design's rounder corners, shadow and social links are left out (house rules; the addresses aren't known yet).

### 2026-11-17 — The docs' product pages gone, every site's fonts its own, the installers ready to be signed (owner's requests)
- **The website:** `/docs/desktopapp` and `/docs/clubserver` lead to each product's first page (one click fewer; the docs' menu beside it lists the rest); their two pages are deleted, and the app's ? Help opens `/docs`.
- **The licence server:** its staff pages carry Saira and Barlow in `public/fonts`, under `font-src 'self'`. No site loads a font, style or script from anywhere else (the portal's Google map stays the one approved exception).
- **Signing (R-06):** the app's build signs when given a certificate (see **Code signing**); which one to buy stays open.

### 2026-11-16 — The app's feed started afresh at 1.0.0 (owner's decision)
- The test versions 1.0.1 to 1.0.6 come out of the app's feed (their installers kept on the owner's computer); 1.0.0 is the first standard release. `release.cs restart` does it, signed (see **The downloads and the release feeds**). The server's feed is unchanged.

### 2026-11-15 — The customer portal (owner's requests and decisions)
- **New section 6a:** portal.pigeonracers.org, the customer portal, with its own design document; its own program and database, asking the licence server over a private API (owner's decision); one free trial per server address. The overview names four sites. **Still open** loses the portal's name (decided: `portal.pigeonracers.org`, called the customer portal) and gains its payments, VAT and currencies.

### 2026-11-15 — A contact form, a full-screen phone menu and a more even home page (owner's requests and choice)
- **The website:** a contact form that emails the message, with one PHP file in the site and its code and settings beside the web folder (the owner chose small PHP on the website; S-86); the policy's `form-action` is now the site itself. On a phone the menu is a full-screen panel sliding in from the right; Downloads' list left-aligned with a line under each choice; a roomier footer without the trademark line; the home page with centred headings, alternating bands and a three-step How it works.

### 2026-11-15 — The website in folders, a new menu, FAQ, Docs and Blogs (owner's requests)
- **The website:** pages in `pages`, `Documentation` (DesktopApp, ClubServer) and `Blogs` behind plain addresses; the menu Home, Downloads, Blogs, FAQ, Docs, Contact and Portal (coming soon); a FAQ page, 13 docs pages and two posts; a new home page; one header and footer stamped by `tools/site.cs`. Still open: the portal's subdomain and name.

### 2026-11-15 — The licence server's staff pages made easier, and a security pass (owner's requests and answer)
- **Staff pages:** the pages before signing in centred; the authenticator set up by scanning a QR code (drawn by the server, no package); an installation in tabs, its details and notes editable, every one-click action confirmed; the installations filtered and searched as the app's Bird Data, with Needs attention and Export CSV; **Staff** (owner's answer: managed in the browser, each change with a fresh code, recorded), **Your account** and **This server**. New: `installations.notes`, `staff_users.sessions_valid_after`, and `staff_events` in the events database; `.user.ini` in `public/`.
- **Security:** PHP 8.5.12 or newer advised, This server warning below it; session upload progress off as PHP advises (CVE-2026-115560); only wrong codes count towards the code limit, so several changes in a row never lock anyone out.

### 2026-11-13 — What an older version doesn't know, a kept copy, sub-tabs, and the website's menu (owner's requests)
- **App updates:** each app version's `schema` in the feed; going back warns what the older version doesn't know and keeps its backup as a zip no version prunes; Settings, Updates in sub-tabs. **The website's menu:** Home, Download (Desktop app, Club server), Contact.

### 2026-11-13 — Download now, going back to a picked version, a backup before every update (owner's requests)
- **App updates:** Check now shows the size and **Download now** downloads with its progress, then **Restart and apply**; going back lists every version to pick from; the records are backed up before any version installs; **View** shows an update's notes.

### 2026-11-13 — Installing over an installed copy, and SmartScreen (owner's requests and choice)
- **App updates:** an installer run by hand over an installed copy updates it in place, and asks before repairing or going backwards (from the next release). Signing stays open (not yet); the Download page explains SmartScreen's warning beside the buttons.

### 2026-11-13 — Settings, Updates, and going back (owner's requests)
- **App updates:** its own Settings tab, also under the **?**; **Go back to the previous version**, which turns automatic checks off once it has started. Setup's licence page shows the EULA formatted (RTF), its words unchanged. The licence server names a missing PHP extension; CloudLinux's `nd_pdo_mysql` is its MySQL driver.

### 2026-11-13 — The licence server on PHP 8.5 (owner's decision)
- **PHP 8.5 or newer**, the hosting's version; the licence server refuses to start on an older one. Its API, licences and tables are unchanged.

### 2026-11-13 — The plan decided and built (owner's decisions)
- **Updates:** the Inno Setup installers, installed per user, with the app's own updater, replace ClickOnce. Club servers on Docker update from the portal through an `updater` service.
- **Release feeds are signed** with a release key kept off the hosting, checked by the app and the server before anything is installed.
- **The licence server:** plain PHP and MySQL on cPanel, its key a file for now (S-50 open); no email yet.
- **The website:** static, GSAP served from the site, the owner's email as the contact.
- Dropped from the draft: ClickOnce, `licence-test.`, a docs repository and `latestAppVersion` in the renewal (the app reads its own feed).

### 2026-11-12 — Second draft
- One feed per product listing every version; older versions offered; the licence API on cPanel (option A); one repository per product.
