# The club server: backups, Settings, and the app

A plain guide to three parts of the PigeonRacers club server, as built on 17 November 2026 (server 1.0.2, app 1.0.0). Since 8 December 2026 the pages say **liberation point** where they said station or release point, and since 19 November 2026 the licence is General's second sub-tab, not a tab of its own; this guide follows both (brought up to 20 December 2026). The rest stands as written then:

1. **Backups:** what is backed up, when, where it goes, and how a backup is put back.
2. **Settings, tab by tab:** what each of the seven tabs (and their sub-tabs) is for and what it changes.
3. **The app and the server:** what the Windows app takes from the server, what it sends, and how the two stay in step.

It describes what the server does today. Where it says why, the reason comes from the design. The design documents decide the details:
- `docs\PigeonRacers_ClubServer_DB_Design.md` (the server; **Where the club server runs** for backups);
- `docs\PigeonRacers_Club_DB_Design_v2.md` (the app's club features);
- `docs\PigeonRacers_Domain_Plan.md` (licences and updates);
- `..\docker\README.md` (running it on Docker, with the restore steps).

**Who sees what.**
- **Settings** is for **server admins** only.
- **Club officials** sign in to the portal for their own clubs, and use the app too.
- **Plain members** use the app, and may sign in to the portal with two-step verification to see their own clubs (owner's decision, 19 Nov 2026).

---

## 1. Backups

### 1.1 In one minute

- **Nightly:** the whole database every night.
- **Hourly:** every hour, everything changed since that night's backup.
- **Back up now:** a whole copy straight away, from the portal.
- **Before an update:** a whole copy before every update from the portal.
- **Kept:** the newest **10 of each kind** stay in the backup folder, so backups never fill the disk.
- **Copy them off the machine every day.** That part is yours: the server only keeps its own folder.
- **Test a restore every month**, with one command.
- **Told when they stop** (22 Dec 2026): when the newest backup is 3 times `BACKUP_CHANGES_MINUTES` old (3 hours by default, never less than 90 minutes), the server admins get an email once a day, a serious line under the bell and a notice on Settings, Backup, and `/health/watch` answers `attention` for an outside monitor (see the Docker README's **Watching the server from outside**).
- **No Restore button in the portal.** Putting a backup back replaces every club's records and signs everyone out, so it is done on the server machine, step by step.

### 1.2 How the backup job works (Docker)

The Docker setup runs a small `backup` service beside the database. SQL Server Express has no scheduler of its own (no SQL Server Agent), so this service does the work.

- **A full backup once a day,** from **02:00 UTC** (`BACKUP_FULL_HOUR`), and straight away the first time it starts.
- **A differential every hour** (`BACKUP_CHANGES_MINUTES`, 60): everything changed since that night's full backup.
  - Each one goes back on top of its nightly backup alone. With 10 kept, the database can be put back to the start of any of the **last 10 hours**, or to any of the **last 10 nights**.
  - The database uses SQL Server's *simple* recovery model, so its log empties itself and needs no backups of its own.
- **Every backup carries page checksums,** so a damaged file is found when it is read.
- **Where they go:**
  - SQL Server writes each one inside its own volume, and keeps it there no more than 3 days (and only the newest 10 of each kind).
  - The job copies it to the **backup folder**: `docker\backups` unless `BACKUP_FOLDER` names another.
- **Kept there:** the newest **10 of each kind**. The oldest goes as a new one comes. The nightly backup that a kept hourly one builds on is always among the ten.
- **It signs in as `pr_backup`,** a login that can back the database up and do nothing else.
- **The program can't touch backups.** It reads the backup folder read-only, so it can't make, change or delete one.
  - **Back up now** asks the separate `updater` service to make one.
  - The `updater` has no published port, isn't on the internet-facing network and has no Docker socket.

### 1.3 The four kinds of backup

| Kind | File name | Made | Kept |
|---|---|---|---|
| Nightly | `PigeonRacers_<when>_full.bak` | Every day from 02:00 UTC | Newest 10 |
| Every hour | `PigeonRacers_<when>_diff.bak` | Every 60 minutes | Newest 10 |
| Back up now | `PigeonRacers_<when>_manual.bak` | When a server admin presses **Back up now** | Newest 10 |
| Before an update | `PigeonRacers_<when>_before-<version>.bak` | By the updater, before **Update now** changes anything | Newest 10 |

`<when>` is the moment in UTC, such as `20261117T020000Z`. **Back up now** and **before an update** are *copy-only* full backups: they never change what the nightly and hourly ones build on.

### 1.4 What a backup holds, and what it doesn't

**It holds the whole database,** every club on the server together:
- the clubs, members, accounts, lofts, birds, races, results, standings, meetings and bulletin posts;
- the logs, and the server's own settings;
- **pictures,** while **Settings → Connections → Storage** keeps them in the database (Standard). Profile photos, club logos and bulletin pictures are then in the same backup. After a switch to Azure, the pictures stored before it stay in the database, and so in the backup.

**It doesn't hold:**
- **The `secrets` folder** (`docker\secrets`), with the database passwords, the HTTPS certificate, and the Data Protection certificate (`dp_cert`, `dp_key`).
  - That certificate unlocks what the database keeps encrypted: the mail password, server-link logins, the server's own licence login, offline race-day keys and authenticator secrets.
  - **Back the folder up separately and keep it safe.** A database put back on a new machine is no use without it.
- **Pictures kept in Azure Blob Storage,** if Storage was switched to it: those stored since the switch live in the Azure container, so protect that with Azure's own tools.
- **The program itself.** Versions installed from the portal live in their own Docker volume, and come back from the release feed.

**The files aren't encrypted** and hold every member's personal data. Keep every copy where only you can reach it.

### 1.5 Copying the backups off the machine

The backup folder sits on the server's own disk, so a lost or broken machine takes it with it.
- **Copy the whole folder to another machine or to cloud storage every day.** The newest of each kind are always there to copy.
- **Every copy in the folder is compared with what it copied** before it takes its real name (22 Dec 2026), so a file under its real name is a good copy; one that differs is removed and tried again at the next round.
- **Or an encrypted copy, written by the backup job itself** (optional, 22 Dec 2026): `compose.offsite.yaml` and a passphrase from `dotnet run new-secrets.cs -- --offsite` make it write each backup, encrypted (AES-256), into a folder of its own (`BACKUP_OFFSITE_FOLDER`) for a NAS share or a synced folder to carry elsewhere. **The passphrase must be written down and kept away from the machine**, or the copies can't be opened after the loss they are for. The Docker README gives the way back.
- On Linux the folder must be writable by the container's user: `sudo chown 10001 backups`.

### 1.6 The monthly restore test

`docker compose --profile restore-test run --rm restore-test`, from the `docker` folder. It:
1. restores the newest nightly backup, and the newest hourly backup after it, **from the copies in the backup folder** (what a real restore uses; 22 Dec 2026), into a **copy** of the database;
2. checks the copy with `DBCC CHECKDB`;
3. compares a few tables with the live database;
4. drops the copy. The live database is never touched.

Write down the date of each test (security check S-07).

### 1.7 Putting a backup back for real

**Everything since the backup is lost, and everyone has to sign in again: tell your clubs first.**

The exact commands are in `docker\README.md`, **Restoring for real, step by step**. In the portal, each backup's **View** gives the same steps with that backup's own file names. In short:

1. **Choose the backup:** the nightly one from before the moment to go back to, plus that hour's backup for a later hour of the same day.
2. **Older than 3 days?** Copy it back from the backup folder into SQL Server's own folder.
3. **Stop the program** (`docker compose stop api`).
4. **Restore with `sqlcmd` as `sa`**, typing the password when asked: the nightly backup, the hour's on top, then finish.
5. **Updated from the portal since?** Bring the restored database up to the running version with that version's own migrations; otherwise run the image's own (`docker compose run --rm migrate`).
6. **Erase again everyone erased since the backup** (22 Dec 2026), before anyone signs in: `erase-again` through the maintenance profile, in two runs, the list given on its standard input (`--list -`; the Docker README's step 9 has the commands for sh and PowerShell). The backup job keeps that list beside the backups (an id and a date for each person erased, nothing else), where a restore can't reach it. The first run changes nothing: it names everyone it would erase and prints a code; the same command with `--confirm <that code>` erases them (22 Dec 2026, batch S7b). A club whose only official was erased since is named, to be given one in the portal.
7. **Start everything again** (`docker compose up -d`), and look at a club in the portal.
8. **On a new machine,** put the `secrets` folder back first.
9. **Write down** when you restored, and from which backup.

**The licence after a restore.** Each renewal gives the server a new licence login, and the licence server still takes the one just replaced, once.
- **A backup from before the last renewal** therefore renews as usual.
- **A backup from before two or more renewals** brings back a login the licence server refuses. Give the server a **new activation code** (Settings → General → Licence).
- Meanwhile everything keeps working on the licence the backup holds: until 30 days from when that licence was issued, then 14 days' grace.

### 1.8 Backups before an update

**Update now** (Settings → System info) asks the `updater` service to:
1. check the new version's package against the signed release feed;
2. take a **before-update backup**;
3. run the new version's database changes while the old version keeps serving;
4. restart.

If the new version doesn't start within 3 minutes, the updater goes back to the old one.

A **contract** release (its notes say so) changes the database in a way the old version can't use. The only way back past it is to restore the before-update backup.

### 1.9 Elsewhere than Docker

- **Azure SQL Database** backs itself up, and can be put back to any moment of the last days from the Azure portal.
- **A Windows server** uses a scheduled task in place of the `backup` service: the whole database nightly and the changes every hour, copied to another machine.
- **On both,** the portal's **Backup** tab says where the host keeps its backups, instead of listing a folder.

---

## 2. Settings, tab by tab

**Settings** is at the foot of the portal's sidebar, and only **server admins** can open it.
- Each tab may have **sub-tabs**, the small boxes under the tab row.
- On a phone the tabs become a dropdown.
- Every change here is written to the audit log.

| Tab | Sub-tabs | In one line |
|---|---|---|
| **General** | General · Licence | Units, default currency, time zone, and how long things wait in the Bin; and the server's licence: its state, renewal and activation. |
| **Notifications** | Emails · Reminder emails | The mail account the server sends from, and members' reminder emails. |
| **Connections** | Server links · Storage · Database · Google Maps | Other servers, where pictures are kept, the database, and the map key. |
| **Backup** | Back up now · Nightly · Every hour | The backups, to look at and save. |
| **Variables** | Colours · Strains · Eye colours | Picker values every club offers its members. |
| **Default club settings** | Hours and dates · Policy · Rules | What a new club starts with, and the texts for clubs without their own. |
| **System info** | Health · Build and system · Sample data | Is it all working, which version is running, and updates. |

### 2.1 General → Licence

**One licence covers the whole server and every club on it.** It comes from the PigeonRacers licence server.

**What it shows:**
- the installation number, to quote when you ask about the licence;
- the licence server's address;
- the plan, which decides what the server can do (server links, for example);
- when the licence was issued, when it ends, when it last renewed, and why a renewal failed, if one did.

**How renewal works:**
- The server renews **every 14 days**, and **every day while the licence needs attention**.
- Renewing sends only the program's version and the server's own login. **Nothing about clubs or members leaves the server.**
- **Renew now** renews straight away, for example after the server was offline for a while.
- **If renewal keeps failing,** everything keeps working for **14 days after the licence ends**. Then every club becomes **read-only** until it renews. **Nothing is deleted.**

**When the server becomes read-only** (looking, signing in and exporting still work; nothing is deleted):

| Situation | When |
|---|---|
| The licence couldn't be renewed | 14 days after it ended |
| A payment is overdue | 14 days after it was due |
| The trial ended unpaid | At once |
| The licence was cancelled | At once |
| The server's clock is behind (earlier than its licence allows) | At once, until the clock is set right and the licence renewed |

A newly activated server starts with a trial: 7 days unless its plan says otherwise. A trial isn't given again to an address that has already had one.

**Activation code:** given with the licence, when a server is set up or after an old backup is restored (1.7). Each code works once. Activating gives the server a new login and a fresh licence; the clubs and their records stay as they are.

### 2.2 General → General

These settings change only how things are shown and what a new club starts with. Races are always stored in metric.
- **Distance, velocity and coefficient** (per 100 or per 1,000 birds) as shown on the server's club pages and boards. Every club follows them until its officials choose the club's own, under the club's **Settings → General**.
- **Default currency:** the currency a new club starts with.
- **The server's time zone:**
  - licence notices to admins go out from 09:00 in it (every other email goes when it is due);
  - the logs show their times in it, beside UTC;
  - a new club starts with it.
- **Days things stay in the Bin:**
  - how long a club's cancelled meetings, removed special dates and bulletin posts wait in the Bin before they are removed for good;
  - normally 60 days, at least 7;
  - races, birds, lofts and members stay in the Bin for good.

### 2.3 Notifications

**Emails** is the mail account the server sends everything from:
- **accounts:** the code that confirms a new email address, password links, and notices that a password or two-step sign-in changed;
- **clubs:** invitations, being added to a club, suspensions and reinstatements, a membership ended, an official appointed or removed;
- **news:** meetings and bulletin posts (each member chooses, in the app), and members' reminders;
- **account moves**, and to server admins, **licence notices** and **security alerts**.

**Without a working mail account, new members can't sign in:** a member who made their own account must confirm its email address first. (The 6-digit sign-in code comes from the authenticator app, never by email.)

- **The fields:** mail server, encryption and port, username, password, From address, From name, and Reply-to (optional).
- **Mail is always encrypted:** SSL/TLS on port 465, or STARTTLS on 587 or 2525.
- **The password** is encrypted before it is saved, and never shown again.
- **Send a test email** after saving. **Nothing is emailed until one gets through.**
- **Spam:** the From address's domain must publish SPF, DKIM and DMARC records, or notices may land in spam.
- **Emails that couldn't be sent** are listed with the mail server's reason.

**Reminder emails** sets how long before a reminder is due its email goes out.
- **Who gets them:** only members who said yes in the app (3.6). The app asks each member once, and they can stop at any time.
- **What the server keeps:** only each reminder's words and time, removed 2 days after it was due.
- **Sending:** reminders due at the same time go together in one email, and only to confirmed addresses.
- This needs **Emails** set up first.

### 2.4 Connections

**Server links:** link this server with other PigeonRacers servers, as equals.
- **What members get:** each side's members see the other's races and results live, and can ask to enter its races. The hosting club approves every outside entry by hand. Only the bird and the race are ever copied.
- **Adding a server:** its address, the name members see, and its admin's email address (for notices; logins are never emailed).
  - Adding it makes a login for the other server, **shown once**. Give it to their admin by phone or message, never by email.
  - An IP address, or a certificate that isn't publicly trusted, has its certificate's fingerprint compared with the other admin by phone first.
- **Each link's state:** *Connected*, *Offline* (their server didn't answer) or *Waiting for their login*.
- The licence's plan must include server links.

**Storage:** where new pictures are kept. Every picture is first checked and made into a new small file (a JPEG; a club logo a PNG), with nothing kept from the uploaded file.
- **Standard (recommended):** inside the database. One backup then holds everything; a thousand members take about 50 MB.
- **Azure Blob Storage:** in a private Azure container you control.
  - For very large clubs, or a host that limits the database's size.
  - The server signs in with its managed identity, which needs the **Storage Blob Data Contributor** role on the container.
  - Pictures are always served through the server, never straight from Azure.
- **Switching** moves only new pictures; those already stored stay where they are and keep showing.

**Database:** where the database is, how the server signs in to it (never the login or its password), whether the connection is encrypted, the database's version, and how full it is (against Express's 50 GB, or Azure SQL's own limit).
- **It can't be changed here, on purpose.**
  - A wrong address would stop the server, and with it this page.
  - A stolen admin sign-in could point the whole server at someone else's database.
- It is set where the server is installed: on Docker, in the `secrets` folder.
- **Separate logins:** the program (`pr_api`), the migration job (`pr_migrate`) and the backup job (`pr_backup`) each have their own; the updater uses the migration and backup logins.

**Google Maps:** the key for the map on a liberation point's form, where an official searches for a place or moves the pin onto the liberation point. Without a key, latitude and longitude are typed.
- **Saving the key:**
  - It is a browser key with **Maps JavaScript API** and **Places API (New)** turned on, kept to this server's address.
  - Once saved it is **locked**: shown only in part, with **Edit** and **Remove**, each asking first.
- **How to make the key** (the popup beside the heading) links to Google's own pages, each opening in a new tab:
  - Google Maps Platform;
  - billing;
  - turning on each of the two APIs;
  - Keys and credentials;
  - Google's advice on keeping a key safe;
  - its whole guide.
- **The preview** shows the map as a liberation point's form will, loaded in your browser, so you see whether Google takes the key.
- Google's script loads **only on pages with a map**, and only while a key is saved. Every other page keeps the strict security header.

### 2.5 Backup

The backups described in section 1, in three sub-tabs: **Back up now**, **Nightly** (the before-update backups are listed here too) and **Every hour**.
- **Back up now:** a whole copy straight away, without changing the nightly or hourly ones.
  - It needs the `updater` service. If that isn't running, the page says so and how to start it.
  - The page follows the backup until it appears, usually within a minute or two.
- **View:** what a backup holds, how long it is kept, and the steps to put it back, with the file names it needs.
- **Save:** downloads a backup to keep away from the server.
  - Server admins only, with the authenticator code typed again however recently they signed in, because a backup holds everything on the server.
  - The file is picked from the folder's own listing, and every Save is written to the audit log.
- **Warnings:** the page warns when there is no nightly backup yet, when the newest is more than 26 hours old (the backup job has stopped), or when the program can't read the folder.
- **Elsewhere than Docker,** the tab says where the host keeps its backups (1.9).
- **No Restore button** (1.7).

### 2.6 Variables

**Colours, Strains and Eye colours** that every club on the server offers its members, on top of each club's own.
- **In the app:** members' apps download them with their club's values, so they appear in the bird forms' lists (3.5).
- **Removing one** stops it going to members' apps. An app that has it already keeps it in its list, and birds that have it keep it.
- **Who removes them:** a club's officials can't take a server value off their club's list; only server admins remove it, here.

### 2.7 Default club settings

**Hours and dates:** the opening hours and special dates every **new** club starts with, in its own time zone.
- Public holidays kept in most countries are listed to start with; add your country's own and remove any it doesn't keep.
- A new club gets the dates still to come.
- **Changing these never changes a club that's already here.** Each club changes its own under its Settings, **About the club**.

**Policy:** the membership terms and privacy policy for clubs that don't write their own.
- Empty means the basic built-in policy, a starting point and not legal advice.
- **Changing it publishes a new version in every club that uses it, and all their members are asked to agree again**, in the app before club pages load.

**Rules:** the rules for clubs that don't write their own. A change applies at once, and nobody is asked to agree again.

### 2.8 System info

- **Health:** one line each for the database, email, the licence, picture storage and server links, each saying whether it is working, and what to see to.
  - **Picture storage** says where pictures are kept; it doesn't test an Azure container.
  - **Backups aren't on it:** a stopped backup job shows on the **Backup** tab (2.5).
- **Build and system:** what support asks for when something goes wrong.
  - It shows the version, commit, build date, machine, server address, installation number, runtime, database version, time zone, and running since.
  - **Copy system info** copies it all; it holds no passwords, keys or personal data.
  - **Check for updates** asks the licence server about a newer version straight away.
  - If you opened the page at another address than the one club addresses and email links use, it says to set `PUBLIC_URL`.
- **Sample data:** a regional union, two clubs, officials and members with lofts, birds and races, for trying the server out.
  - It shows only on a server started with `SAMPLE_DATA=true`. Leave that off on a live server.
  - The sample accounts use your own email address with a tag, so what they're sent reaches only you.
  - Removing them removes nothing else.
- **Update now:**
  - **What it shows:** a banner when the licence server names a newer version, with its notes.
  - **What it does:** a backup, the database changes while the server keeps running, then a restart (1.8).
  - **Downtime:** nobody can use the server for up to 5 minutes, usually under one, and the apps carry on by themselves afterwards.
  - **Races under way:** the banner warns when races are basketed, liberated or being clocked, as updating would stop clocking for a few minutes.
  - **By hand (a Windows server):**
    1. back up;
    2. download and check the package;
    3. run its migrations with the migration login;
    4. replace the program folder;
    5. start the server again.

---

## 3. The app and the server

### 3.1 The idea

- **The app talks only to the server's API** (`/api/v1`), over HTTPS, and never to its database. A database password inside an installed app could be pulled out by anyone.
- **The server decides everything.** It checks every request: membership, role, race state, licence. What the app remembers about a member's role only changes what its menu shows.
- **Club pages are live.** They are fetched from the server each time they open, and are never stored on the computer, so nothing goes stale.
- **A few things are kept** on the computer: the connection itself, the picker values, each club's logo, and an official's offline race day (3.3).
- **The loft records stay on the computer.** Birds, breeding, health, training tosses and money are never sent to a club, except what the member chooses to share: a loft they register (with its position, which race distances need), a bird they register, an entry, a number of birds booked for a training flight, or their reminders (3.6).

### 3.2 Connecting to a club and signing in

1. **The club's address:** the member pastes it, such as `https://clubs.example.org/c/midlands-fc`, from **Club → My clubs → Add your first club**. The app shows the club's name. A server's address alone is refused, with what to ask the club for.
2. **The account:** they sign in, or create an account on that server. An account belongs to the server, so one sign-in covers every club the member has there.
3. **The terms:** they read and agree to the club's terms. The app shows exactly which bird details the club will get.
4. **Approval:** an official approves the request, in the app or the portal. Until then only the club's public pages show.

**Signing in:**
- **Email and password** go only over HTTPS. The app never keeps the password.
- **A 6-digit code from an authenticator app** comes next, once two-step sign-in is set up.
  - **Server admins** can't sign in anywhere without it.
  - **Officials** can't sign in to the **portal** without it. The app doesn't insist on it for an official today, though the design says it should (raised with the owner, 17 Nov 2026).
  - Recommended for everyone.
- **Don't ask for a code on this computer** (on by default) remembers the computer for 30 days for a server admin or an official, and 90 for everyone else.
- **Remember me** (off by default) keeps the member signed in for 30 days from signing in. Without it, the sign-in ends when the app closes (at most 12 hours).
- **What the computer keeps:** the long-lived token, and the key that says the computer is remembered, only in Windows' protected store, never in the database, a backup or a log.

### 3.3 What the app keeps on the computer

| Kept | What it is | Direction |
|---|---|---|
| The club connection | The club, its server, the membership's status and role (for the menu only), when the sign-in ends | Four membership facts come from the server |
| Picker values | The club's and its server's Colours, Strains and Eye colours | From the server only; nothing local is ever sent |
| Club logos | A PNG per club, asked about at most once a day (only a changed one is downloaded) | From the server only |
| Offline race day (officials) | One race downloaded for clocking without signal | Sent back on **Sync**, then cleared |
| Reminders made from the club | Meetings and training flights the member is going to, as reminders under the bell | Made on the computer from what the server says |

Everything else (profile, registered birds, races, results, entries, the bulletin board) is shown live and not kept.

### 3.4 The connection check, every 5 minutes

The connection button in the top bar (the signal icon) runs a check straight away when the app starts, then every 5 minutes. It also runs when the member signs in or out, adds a club, or the network comes back. For each server, it:

1. **Asks the server whether it is there** (`/api/meta`). The button then says *Signed in to your club*, *Signed out of your club* or *Can't reach your club's server*.
2. **Picks up a Remember me sign-in** if the member is signed out but the server answers.
3. **Checks each club's logo** at most once a day, or at once with **Check now**.
4. **Brings meetings and training flights in as reminders:**
   - meetings the member didn't say no to;
   - training flights they booked, as a reminder at 18:00 the evening before.

   A moved or cancelled one follows.
5. **Puts new bulletin posts under the bell,** each once.
6. **Sends the member's reminders** to the one server they said yes to, if the list changed (3.6).
7. **Tells clubs about birds handed over:** a bird sold, given, traded, lost or stolen in **Distribution** is retired in each club still to be told.

A server that can't be reached is skipped and tried again next time; nothing stops working offline.

### 3.5 A club's pages in the app

Opening a club shrinks the sidebar to a strip of icons and shows the club's own menu, in this order (owner's request, 19 Nov 2026).

| Page | What the member does there |
|---|---|
| **Overview** | Where the membership stands. |
| **Lofts and birds** | The member's loft and the birds registered with the club; register more. Birds that differ from the member's own records are shown side by side, to send to the club, keep the club's, or decide later. |
| **Races** | Tabs: **Racing** (the club's races, their entries and results; enter birds, withdraw them), **Offline racing** (race days on this computer), **Standings**, **Other servers** (races on servers this club links with, 2.4: ask to enter one of their verified birds, then report arrival times, which the club's server forwards) and, for officials, **Settings**. |
| **Training** | The club's training flights; book how many birds are going, change it or withdraw. After liberation, the time and how far the liberation point is from the member's own loft (worked out on the computer). **Add to my training log** copies it into the member's own tosses. |
| **Past results** | The club's finished races, and a bird's races. |
| **Bulletin board** | News from the club, and from its union or national body. **Club → Bulletin board** gathers every club's posts in one place. |
| **Meetings** | The meetings the member is invited to; **Are you going?** |
| **About the club** | Contact details, officials, opening hours and special dates, rules and policy. |
| **Your account** | Name and details, password, signed-in devices (end any of them), and moving records to another account. |

**Officials** also get:
- **Members** (between Meetings and About the club): join requests, adding someone with an account, suspending, the club's address, its terms, its logo and **Export the club's data**; its **Kept by the club** tab holds the profiles the club keeps for racers, with a **?** saying who they are.
- On a race's page: **Run the race** (its status), outside entries from other servers, clock variations, and **Offline race day** (3.7).
- Officials can also do all of this, and more, on the portal.

**Bird forms:** the club's and its server's values from **Variables** (2.6) appear in the Colour, Strain and Eye colour lists, beside the member's own (**Settings → Variables** in the app).

### 3.6 What goes from the app to the server

Only what the member does or agrees to:

| What | When | What is sent |
|---|---|---|
| Joining | Adding a club | Account details, agreement to the terms |
| Registering a loft | **Lofts and birds** | Its name, its position (latitude and longitude, to 6 decimal places) and its federation loft number. Never its address or notes. |
| Registering a bird | **Lofts and birds** | Ring number, ring year, sex and colour, plus the bird's own id from the computer, which keeps the link if the ring is corrected. Never notes or money. |
| Race entries | **Races** (with its **Other servers** tab) | Which registered birds, withdrawals, and arrival times for races on linked servers |
| Training | **Training** | Only the number of birds booked |
| Meetings | **Are you going?** | Yes or no |
| Reminders | With the member's yes, asked once after the first sign-in (changed under the app's **Settings → General**) | The reminders due in the next 30 days, at most 200: each one's words, area and time. Never notes, loft location, money or other records. Saying no makes the server forget them. |
| Birds handed over | A sale, gift, trade, loss or theft saved in **Distribution**, with the member's yes | That the bird is retired in each club (as transferred, or lost) |
| An official's race day | **Sync** after offline clocking | Each arrival with its timing details and a tamper check (3.7) |
| Account | **Your account** | Changes the member makes: details, password, picture, ending a sign-in |

### 3.7 Offline race day (officials)

For clocking where there is no signal:

1. **Download** one race to the computer. The app measures the computer's clock against the server's (`/time`).
2. **Clock arrivals** with no network. Each one records the computer's time and a steady timer that Windows' time changes can't move.
3. **Clocking complete** makes the entries read-only; **Reopen clocking** is possible until it is synced.
4. **Sync** once back online and signed in.
   - The app offers to save a backup first, measures the clock again, and sends every arrival.
   - The server corrects each one for the clock's drift.
   - Each arrival comes back **Accepted**, **Unchanged**, **Needs review** (with a reason) or **Rejected** (with a reason).
   - Sending twice changes nothing, and older data never overwrites newer.
5. **Finish and clear** removes the race from the computer.

**Tampering:** each arrival carries a check made with a key the server issued for this race only, so an edited file or backup is found. **Losing the computer:** an official ends its sign-ins and releases its race on the server, after which its syncs are refused.

### 3.8 How the Settings tabs reach the app

| Tab | What a member sees in the app |
|---|---|
| **Licence** | While the server is read-only: a banner that it is read-only until its licence is active again. Signing in, looking and exporting still work; races already under way finish (clocking, sync, results) for 7 days. The member's own loft records are never affected. |
| **General** | The coefficient (per 100 or per 1,000) on the app's race pages, for a club without its own setting. A new club also starts with the server's units, currency and time zone. |
| **Notifications** | Emails: until this works, nobody gets the code to confirm a new account, so new members can't sign in; password links, invitations and notices wait too. Reminder emails: the reminders a member said yes to arrive by email. |
| **Server links** | **Races**' **Other servers** tab, and other servers' entries on an official's race page. |
| **Storage** | Profile pictures, club logos and bulletin pictures, wherever they are kept; the app never notices the difference. |
| **Database** | Nothing. |
| **Google Maps** | Nothing: the map is on the portal's liberation point form only. |
| **Backup** | Nothing, until a backup is put back: then everyone signs in again, and anything since the backup is gone. |
| **Variables** | The bird forms' lists (2.6). |
| **Default club settings** | A new club's **About the club** (hours and special dates); a changed Policy asks members to agree again before club pages load. |
| **System info** | During **Update now**, club pages can't be reached for a minute or so; the app carries on by itself afterwards. |

### 3.9 When the server can't be used

| Situation | In the app |
|---|---|
| The computer is offline | Club pages say so, with when membership was last checked. Everything else in the app works as normal, offline race day included. |
| Signed out | One **Sign in** button. Offline race day keeps working; only its sync waits for the sign-in. |
| The server can't be reached | The connection button says so, and keeps trying every 5 minutes. |
| Membership suspended or lapsed | A banner with the club's contact details; the server decides what is still allowed. |
| The server's licence is read-only | A banner (3.8). |
| A server older than the app (for example, training flights need server 1.0.2) | That page says the club's server needs updating; the rest carries on. |

### 3.10 Security, in short

- **Connections:** HTTPS only, with certificate checks always on. The app never follows a redirect, so a password or token can't be carried to an address the member didn't choose.
- **Replies:** server replies are treated as untrusted. Each is limited to 1 MB and 30 seconds; the two files a member asks for (their data, a club's export) to 100 MB and 10 minutes.
- **Server text** is shown as plain text, never as code.
- **Bulletin posts:** a post's formatting is read through a short allow-list, and its links work only as plain `http` or `https` addresses that open in the web browser. The app's window never opens a remote page.
- **The app's logs** never hold tokens, member names or arrival times.
- **On the server,** row-level security keeps every club's records apart, and every change an official or admin makes is written to the audit log.
- **The full lists:** `docs\PigeonRacers_Security_Checklist.md` has the full list of security checks (L- for the app, S- for the server).
