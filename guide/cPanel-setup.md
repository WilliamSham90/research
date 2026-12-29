# Putting PigeonRacers on your cPanel hosting

A step-by-step guide for **pigeonracers.org** (the website), **downloads.pigeonracers.org** (installers, server packages and the signed release feeds) and **licence.pigeonracers.org** (the licence server). The design behind it is `..\docs\PigeonRacers_Domain_Plan.md`.

Work through it in order. Every step says how to check it worked. Nothing here was done for you: Claude doesn't log in to cPanel, change DNS or upload files.

---

## 0. Before you start

- [ ] **Turn on two-step sign-in for cPanel itself:** cPanel → **Security** → **Two-Factor Authentication**. Whoever takes over this account could sign licences, so this matters most of all.
- [ ] **Point the domain at your hosting:** at the company you bought `pigeonracers.org` from, set its name servers to the ones your host gives you (or an `A` record to your hosting's IP address). It can take a few hours to reach everyone.
- [ ] **Check your plan's limits:** cPanel's home page shows **Disk usage** and **Bandwidth**. One release (two installers and a server package) is about 220 MB, and every old version stays. Ask your host about the **largest file you can upload** (the server package is about 100 MB) and whether your account's outgoing IP address is fixed.
- [ ] **Back up the release key now, if you haven't:** on this computer, in `downloads.pigeonracers.org\tools`:
  ```
  dotnet run release.cs -- backup-key --out E:\pigeonracers-release-key.pem
  ```
  (`E:` being a USB stick). Choose a passphrase you'll remember, then put the stick in a drawer. Without the key or this copy, **no update can ever be published again**.

## 1. The addresses

cPanel → **Domains** → **Domains** → **Create A New Domain**, once for each (if `pigeonracers.org` is your account's main domain, it's already there):

| Domain | Document root (the folder the address serves) | Untick |
|---|---|---|
| `pigeonracers.org` | `pigeonracers.org/site` | Share document root |
| `downloads.pigeonracers.org` | `downloads.pigeonracers.org/site` | Share document root |
| `licence.pigeonracers.org` | `licence.pigeonracers.org/public` | Share document root |
| `portal.pigeonracers.org` | `portal.pigeonracers.org/public` | Share document root |

Each folder is in your home folder (`/home/ACCOUNT/...`), **beside** `public_html`, never inside it. The licence server's code then sits in `licence.pigeonracers.org/private`, which no web address can reach.

**If `pigeonracers.org` is your account's main domain**, cPanel serves it from `public_html` and won't let you change that: then upload the website into `public_html` instead of `pigeonracers.org/site` (step 4). The two subdomains still get their own folders as above, outside `public_html`.

**Check:** **Domains** lists them all with those document roots. (The customer portal's, `portal.`, can wait until section 10.)

## 2. HTTPS certificates

cPanel → **Security** → **SSL/TLS Status** → tick all the names (`pigeonracers.org`, `www.pigeonracers.org`, `downloads.`, `licence.`, and `portal.` once it exists) → **Run AutoSSL**.

**Check:** each shows a green padlock, and `https://pigeonracers.org` opens without a warning. (Each folder's `.htaccess` already sends `http://` to `https://`.)

While you're there, note which company issued the certificates (Let's Encrypt or Sectigo): it's needed later for CAA records.

## 3. PHP for the licence server

The licence server needs **PHP 8.5** with **openssl**, **curl**, **mbstring** and PHP's MySQL driver. The website needs it only for its contact form (4b), with the same PHP 8.5 and **openssl**; the downloads need none.

**Your hosting has CloudLinux** (cPanel → **Software** → **Select PHP Version**, the page with the extension ticks). Use that page, and keep MultiPHP Manager out of the way:

1. cPanel → **Software** → **MultiPHP Manager**: `licence.pigeonracers.org`, `pigeonracers.org` and `portal.pigeonracers.org` must all say **inherit**. If one names a version, tick it, choose **inherit** → **Apply**. A version chosen there overrides Select PHP Version and all its ticks.
2. cPanel → **Software** → **Select PHP Version** → **PHP version 8.5** (yours already says *8.5 (current)*). Make sure it is **8.5.14 or newer** (the newest 8.5 in December 2026; **Server info** warns below it): 8.5.12 (21 October 2026) fixed two critical flaws that let anyone run code on the server. To see the exact version now, in cPanel's **Terminal**: `/opt/alt/php85/usr/bin/php -v`; once the licence server is up, its **Server info** page shows it too. If it is older, ask your host to update their PHP 8.5.
3. On its **Extensions** tab, tick **nd_pdo_mysql** and **mysqlnd**, and leave **pdo_mysql** unticked. They are the same MySQL driver built two ways, and only one can be on: that is what *"pdo_mysql skipped as conflicting"* meant. Nothing in the licence server changes: it works with either.
4. On the same tab, make sure **mbstring**, **curl** and **openssl** are ticked (a pale tick means it's built in, which is fine).

**Check** (once the program is uploaded, 6b–6c): `https://licence.pigeonracers.org/licence/v1/meta` answers with the server's name. If something is still missing, it says exactly what, for example *"needs pdo_mysql (nd_pdo_mysql on CloudLinux)"*: tick that and reload.

**Hosting without Select PHP Version:** MultiPHP Manager → tick `licence.pigeonracers.org` → **PHP 8.5** → **Apply**. cPanel writes that as a few lines in `licence.pigeonracers.org/public/.htaccess`: after uploading a new `.htaccess` there, choose PHP 8.5 again.

## 4. The website

1. On this computer, zip the **contents** of `pigeonracers.org\site` (select everything inside `site`, including the `.htaccess` and `.well-known` items, then Send to → Compressed folder). Windows hides names starting with a dot: in File Explorer, **View** → **Show** → **Hidden items** first.
2. cPanel → **File Manager** → open `pigeonracers.org/site` (or `public_html`, if it's the main domain) → **Upload** the zip → select it → **Extract** → delete the zip.

**Check:** `https://pigeonracers.org` shows the home page; `https://pigeonracers.org/download` and `/clubs` open; `https://www.pigeonracers.org` moves to `https://pigeonracers.org`; `https://pigeonracers.org/.well-known/security.txt` shows your email.

**The site in folders (15 November 2026):** the pages now live in `pages`, `Documentation` and `Blogs`, and the addresses stay plain (`/download`, `/faq`, `/docs/desktopapp/...`, `/blogs/...`). **First, keep a way back:** in File Manager select everything in the site folder → **Compress** → a zip named `site-before-2026-11-15.zip`, and download it. Your hosting runs **LiteSpeed**; the new `.htaccess` was proved on Apache, whose rules LiteSpeed follows, so the checks below are what decide it. If a page shows **500** or the checks fail, extract that zip back over the folder and tell Claude what happened. Then upload the new zip as in step 1, then in File Manager **delete the four old pages** left at the top of the site folder: `download.html`, `clubs.html`, `contact.html` and `privacy.html` (their new copies are in `pages`). Nothing serves the old ones any more, but they shouldn't linger. Keep the folder names exactly as they are, capitals included: the hosting tells `Blogs` from `blogs`.

**Check the new pages:** `/faq`, `/docs`, `/docs/desktopapp/getting-started/installing`, `/blogs` and `/blogs/welcome-to-pigeonracers` open; `/download.html` moves to `/download`; `/nothing-here` shows the "This page has flown" page. The menu has Home, Downloads, Blogs, FAQ, Docs, Contact and Portal (coming soon); on a phone it folds into **Menu**.

**Changing a page later:** edit its file, then in `pigeonracers.org\tools` run `dotnet run site.cs -- build` (it puts the shared header, footer, the docs' menus, the blog's lists and the sitemap into every page) and `dotnet run site.cs -- check`, then upload. A new docs page or blog post is a copy of one of its kind with new words; the README in `pigeonracers.org` says how.

**The contact form, the phone menu and the home page (15 November 2026):** the Contact page is now a form that emails each message to you; on a phone the menu slides in as a full screen; the home page is more even. **Do 4b first**, so the form works from the moment the new pages are up. Then keep a way back as before (a zip named `site-before-2026-11-15b.zip`, downloaded), and upload the new zip as in step 1. It adds `send-message.php` at the top of the site folder (the website's one PHP file) and `message-sent.html` and `message-not-sent.html` in `pages`.

**Check:** on your phone, **Menu** slides in a full-screen menu from the right, and its **X** closes it; the footer has no trademark line; `/contact` shows the form; then 4b's check.

**The docs begin at their first page (17 November 2026):** `/docs/desktopapp` and `/docs/clubserver` have no page of their own any more; they lead straight to each product's first page, where the menu beside it lists the rest. Upload as in step 1 (the whole of `site`), then delete `Documentation/DesktopApp/index.html` and `Documentation/ClubServer/index.html` from the hosting: nothing links to them.

**Check:** `https://pigeonracers.org/docs/desktopapp` opens *Installing PigeonRacers*, and `/docs/clubserver` opens *What a club server does*; *Backups and restoring* has a part *If the computer is lost or stolen*.

**The app's docs and two safety fixes (8 December 2026):** four files changed: `site/.htaccess` (PHP's own `error_log` file is never served), `site/Documentation/DesktopApp/birds/adding-a-bird.html` and `bird-data.html` (Breeding stock, Borrowed and On loan, rings written number first), and `site-private/contact.php` (two messages at the same moment no longer trip over each other). Upload the whole of `site` as in step 1, and `site-private` as in 4b, keeping your `config.php`. While you're in cPanel: **Software** → **Select PHP Version** → **Options** → **display_errors** unticked (Off), so a PHP fault never shows its details to a visitor (they still go to the `error_log` file). It covers the licence server and the portal too, as all three inherit it (step 3).

**The new menu, footer and links (9 December 2026):** on a computer the menu follows your design (a line drawn under each link as you point at it, Downloads' list fading in), every page has the new footer, links draw their line on hover, and there is a new docs page, *Seeing a list as a calendar*. The menu and footer are part of every page, so upload the whole of `site` as in step 1, overwriting. `site-private` is unchanged. Upload it together with the app's 1.0.1 (step 5), which the new docs page describes. **Check:** on a computer, point at **Blogs**: a line draws in under it from the left and leaves to the right; **Downloads** opens its list; the footer shows The app, Clubs and Learn; on a phone the menu is as before.

**Check:** `https://pigeonracers.org/error_log` shows **Forbidden** (or "This page has flown"), never the file; `/docs/desktopapp/birds/adding-a-bird` mentions Breeding stock; 4b's check still sends.

### 4b. The contact form

The Contact page's form emails each message to you. Its one PHP file is in the site; its code and settings go in a folder called `site-private`, **beside** the website's folder, where no web address reaches it. Until its settings are filled in, every message says "not sent" and points people to your email address instead, so nobody is left wondering.

1. **A mailbox for it:** cPanel → **Email** → **Email Accounts** → **+ Create**: `website@pigeonracers.org`, with a long random password (keep it in your password manager). The form sends from it; your **Reply** goes to whoever wrote.
2. **Its mail server:** beside that mailbox → **Connect Devices** → under **Secure SSL/TLS Settings**, note the **Outgoing Server** and its **SMTP Port** (465). Use that name exactly: it's the one whose certificate is valid.
3. **So it isn't spam:** cPanel → **Email** → **Email Deliverability** → `pigeonracers.org` should show **DKIM** and **SPF** as valid; if not, **Repair**.
4. **Upload the folder:** on this computer, right-click the **folder** `pigeonracers.org\site-private` → **Send to** → **Compressed folder** (it holds a hidden `.htaccess`; keep it). In File Manager open your home folder, `/home/created4` (the very top, **above** `public_html`), **Upload** the zip, **Extract**, then delete the zip. You now have `/home/created4/site-private/contact.php`. (If the website ever moves to `pigeonracers.org/site`, `site-private` goes beside it, in `pigeonracers.org`.)
   **Yours (8 December 2026):** the website is in `public_html/pigeonracers.org`, and `send-message.php` looks one folder up from it, so `site-private` belongs in `public_html/site-private`, where you put it. Everything in `public_html` can also be asked for through your main domain's address, so the folder's own `.htaccess` (*Require all denied*) is what keeps `config.php` and its mail password private. Check it: `https://<your main domain>/site-private/contact.php` must show **Forbidden** (403). Anything else, a blank page included, means the lock isn't working: tell Claude. **Checked 8 December 2026** through `createdbywilliam.co.za`: `site-private`, the licence server's `private` and the portal's `private` all answer 403, and `licence.pigeonracers.org` serves its `public` folder.
5. **The settings:** in `site-private`, right-click `config.example.php` → **Copy** → name the copy `config.php` → **Edit** it:

   | Setting | Value |
   |---|---|
   | `to` | where the messages should arrive: your own address |
   | `smtp` → `host` | the Outgoing Server from step 2 |
   | `smtp` → `security` and `port` | `SslTls` and `465` (or `StartTls` and `587`) |
   | `smtp` → `user` and `from` | `website@pigeonracers.org` |
   | `smtp` → `password` | the mailbox's password |

   Leave `site` and `limits` as they are. **Permissions** (right-click → **Change Permissions**): `site-private` 700, `config.php` 600.
6. **Try it** in cPanel's **Terminal**:
   ```
   /opt/alt/php85/usr/bin/php ~/site-private/bin/test-send.php
   ```
   It says **Sent to …** (look in that inbox, and in its spam folder), or what was wrong, in plain words: the password, the server's name or the port.

**Check** (once the website is uploaded): send yourself a message from `https://pigeonracers.org/contact`. You see **Message sent**, the email arrives from *PigeonRacers website*, and **Reply** goes to the address typed in the form. `https://pigeonracers.org/send-message.php` shows "This page has flown". If sending the form shows **Forbidden** instead of either page, the hosting's LiteSpeed didn't take the rule that lets the form's one file run: the rest of the site is fine, so tell Claude what you saw. If a message says **not sent**, the reason is on a line starting `Contact form:` in the `error_log` file PHP writes in `public_html` (File Manager), or in cPanel → **Metrics** → **Errors**. On this computer, `dotnet run site.cs -- test-live --base https://pigeonracers.org` (in `pigeonracers.org\tools`) checks every address, the form's included, and never sends anything.

**Changing the settings later:** edit `config.php` again; nothing else needs uploading. **A new version of the form's code:** upload `site-private` again the same way, keeping your `config.php` (the zip doesn't contain one).

## 5. The downloads

The installers and packages to upload are published and signed in `downloads.pigeonracers.org\site` on this computer (on 9 December 2026: the app **1.0.0** and **1.0.1**, the club server 1.0.1 to **1.0.3**; the club server's 1.1.0 is built but not published, below). Before uploading, check it:

```
cd downloads.pigeonracers.org\tools
dotnet run release.cs -- verify
```

It must end with **Everything matches.**

**Upload in this order**, so nobody is ever offered a file that isn't there yet:
1. The version folders: every folder in `site/app/` and `site/server/` (on 9 December 2026 `site/app/1.0.0/` and `1.0.1/`, and `site/server/1.0.1/` to `1.0.3/`; big files: an FTP program such as FileZilla is easiest, with the FTP account from cPanel → **Files** → **FTP Accounts**; or zip them and extract in File Manager).
2. Then `site/.htaccess`, `site/robots.txt`, `site/app/.htaccess`.
3. **Last**, the feeds: `site/app/releases.json`, `releases.json.sig`, `site/server/releases.json`, `releases.json.sig`.

**Already uploaded 1.0.2?** Then for 1.0.3 upload only `site/app/1.0.3/`, then `site/app/.htaccess`, and last `site/app/releases.json` and `site/app/releases.json.sig`. (Also upload the website's `download.html` again: it describes 1.0.3's update buttons.)

**Already uploaded 1.0.3?** For 1.0.4 upload `site/app/1.0.4/`, then `site/app/.htaccess`, and last `site/app/releases.json` and `site/app/releases.json.sig` (the feed also now says which database changes each version knows, its *schema*, so going back can warn first). And upload the website's pages again: every `.html` (including `404.html`), `css/site.css`, `js/site.js` and `img/icons.svg`. The menu is now Home, Download (Desktop app, Club server) and Contact.

**Starting afresh at 1.0.0 (16 November 2026):** the app's feed now holds only **1.0.0**, its first standard release; the test versions 1.0.1 to 1.0.6 are out of it (their installers moved to `downloads.pigeonracers.org\retired` on this computer, which is never uploaded). The club server's feed is unchanged. Run `verify` as above, then upload in this order:
1. `site/app/1.0.0/` (both installers).
2. `site/app/.htaccess` (the newest installers are now 1.0.0's).
3. **Last**, `site/app/releases.json` and `site/app/releases.json.sig`.
4. Then, if you like, delete `app/1.0.1` to `app/1.0.6` from the hosting: nothing lists them any more. Leave `server/` as it is.

Check: `https://downloads.pigeonracers.org/app/releases.json` lists only 1.0.0, and `https://downloads.pigeonracers.org/app/latest/win-x64` downloads `PigeonRacers-Setup-1.0.0-x64.exe`. **A copy already on 1.0.6** (yours) never updates to a lower version by itself, and **Check now** says it is up to date. Move it with **?** → **Updates** → **Go back** → **Choose a version…** → **1.0.0** (it backs up first, and turns automatic checks off: turn them on again afterwards), or run the 1.0.0 installer, which asks before putting an older version back. Your records are kept either way; Settings → Updates then says they were also used by 1.0.6, until a version above 1.0.6 comes.

**App 1.0.1 (signed 9 December 2026):** the calendar view (*List or Calendar*) with Rene's changes, in the app's feed on this computer (`verify`: **Everything matches.**). Upload into `public_html/downloads.pigeonracers.org` in this order:
1. `site/app/1.0.1/` (both installers; the hosting has no `app/1.0.1/` today, so nothing is overwritten).
2. `site/app/.htaccess` (the download buttons now give 1.0.1's installers).
3. **Last**, `site/app/releases.json` and `site/app/releases.json.sig`.

Check: `https://downloads.pigeonracers.org/app/releases.json` has 1.0.1 at the top; `https://downloads.pigeonracers.org/app/latest/win-x64` downloads `PigeonRacers-Setup-1.0.1-x64.exe`; the website's download page shows 1.0.1; your installed app (1.0.0) → **?** → **Updates** → **Check now** offers 1.0.1. This is a real release: every installed copy is offered it within a day. Upload the website's 9 December pages (step 4) at the same time.

**App 1.0.1 rebuilt (later on 9 December 2026, your word: "rebuild the new application to v1.0.1"):** the same version with tidier pages and the code review's fixes, signed into the feed over the build you uploaded that morning (`verify`: **Everything matches.**). Upload into `public_html/downloads.pigeonracers.org` in this order:
1. `site/app/1.0.1/`, overwriting both installers there.
2. **Last**, `site/app/releases.json` and `site/app/releases.json.sig`. (`site/app/.htaccess` is unchanged.)

Check: `https://downloads.pigeonracers.org/app/releases.json` lists 1.0.1 with seven notes, the last starting *Tidier pages*. **A copy already on 1.0.1** (installed from this morning's upload) is never offered this build, as it has the same number: reinstall it from the new installer. Your own copy (1.0.0) is offered it as usual. The installers are served to be kept by browsers for a year, so if a download still gives this morning's file, clear the browser's cache or use a private window; the updater itself checks each file against the signed feed, so it never installs the wrong one.

**The downloads site's own files (22 December 2026):** no installer and no feed changed. Upload into `public_html/downloads.pigeonracers.org`:
1. The new folder `site/.well-known/` with its `security.txt` (a hidden folder: in File Manager, **Settings** → **Show Hidden Files**).
2. `site/.htaccess` over the old one. Installers and packages are now asked for again at every download (a quick "nothing changed" answer when they are the same), so an installer rebuilt under its own number is never served stale from a browser's cache; and `.txt` files are sent as text.

Then compare the hosting with this computer. It only reads the live site and changes nothing:

```
cd downloads.pigeonracers.org\tools
dotnet run release.cs -- verify --live
```

It downloads both feeds, their signatures and every file they list, and must end with **Everything matches.** Run it after every upload of the downloads from now on.

**The club server 1.1.0:** built, not published. Its package is `Builds\server\PigeonRacers.Server-1.1.0-linux-x64.zip` (rebuilt 9 December 2026 with the Meetings calendar's new look). When you choose to release it, publish it as in step 9, run `verify`, then upload `site/server/1.1.0/` and, last, `site/server/releases.json` and `site/server/releases.json.sig`.

**Check, after any upload of the downloads:**
- `https://downloads.pigeonracers.org/app/releases.json` shows the feed, with the newest version at the top.
- **The update itself:** on a copy of PigeonRacers older than the newest, open it → **?** → **Updates** → **Check now**: it says *PigeonRacers 1.0.1 is available*, with the download's size and **Download now**; then **Restart and apply** (it backs up your records first). After the restart, Settings → Updates → **History** lists the old version → the new one with **View**.
- **Going back:** **Go back** → **Choose a version…** → pick the one before → **Go back to …**. It warns first only when the newer version knows kinds of information the older one doesn't. It backs up, keeps a copy in *Documents\PigeonRacers\Backups\Kept before going back*, and turns automatic checks off. To come back: **?** → **Updates** → **Check now**.
- `https://downloads.pigeonracers.org/app/latest/win-x64` starts the 64-bit installer's download.
- `https://downloads.pigeonracers.org/` takes you to the website's download page.
- The website's download page now shows the version, sizes and SHA-256.
- **The protective headers** (they only apply where the hosting has Apache's headers module, and only a live reply shows it): in a Command Prompt on this computer, `curl -sI https://downloads.pigeonracers.org/app/releases.json` must list `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy` and `Cache-Control: no-cache`; and `curl -sI https://downloads.pigeonracers.org/robots.txt` the first three. If they're missing, ask your host to turn on **mod_headers**.

## 6. The licence server

### 6a. Its two databases

cPanel → **Databases** → **Manage My Databases** (cPanel adds your account name in front of every name):
1. **Create** two databases: `licence` and `licence_events` (they become `ACCOUNT_licence` and `ACCOUNT_licence_events`).
2. **Add** two users, each with a long random password from the **Password Generator** (keep both in your password manager):
   - `licapp`: the program's own login;
   - `licadmin`: the one that changes tables, used only for setting up and updates.
3. **Add User To Database**, four times:

| User | Database | Privileges to tick |
|---|---|---|
| `licapp` | `licence` | SELECT, INSERT, UPDATE, DELETE |
| `licapp` | `licence_events` | **SELECT, INSERT only** |
| `licadmin` | `licence` | ALL PRIVILEGES |
| `licadmin` | `licence_events` | ALL PRIVILEGES |

The program's login can't change or delete anything in `licence_events`: the record of every licence change is kept for good.

Leave cPanel's **Remote MySQL** empty: the databases are reachable only from your hosting.

**Done (13 Nov 2026):** your account name is `created4`, so you have `created4_licence` and `created4_licence_events`, each with `created4_licadmin` and `created4_licapp`. **Check two things:**
- **The events login's rights:** under **Current Databases**, click `created4_licapp` beside `created4_licence_events`. Only **SELECT** and **INSERT** may be ticked; if anything else is, untick it → **Make Changes**. (Beside `created4_licence` it should have SELECT, INSERT, UPDATE and DELETE; `created4_licadmin` has ALL PRIVILEGES on both.)
- **Both databases are empty** (each shows about 4 KB, which is an empty database). Then the tables come next, in 6d, and its *"Only if you made the tables before…"* note doesn't apply to you.

### 6b. Upload the program

**First, where the folder is.** Yours is `public_html/licence.pigeonracers.org`. Everything under `public_html` can be reached through your main website's address, so the licence server's `private` folder (its key and settings) would be one wrong setting away from the internet. Move it out:

1. cPanel → **Domains** → **Domains** → `licence.pigeonracers.org` → **Manage** → **Document Root**: change it to `licence.pigeonracers.org/public` (cPanel puts it in your home folder, `/home/created4/licence.pigeonracers.org/public`) → **Update**.
2. File Manager → your home folder (`/home/created4`, the top, above `public_html`) → **+ Folder** → `licence.pigeonracers.org`. Upload into it below.
3. Once it works (6f's checks), delete `public_html/licence.pigeonracers.org` and what is in it.

**If cPanel refuses** a document root outside `public_html` (some hosts lock it), keep `public_html/licence.pigeonracers.org` and make it safe instead:
- Set the document root to `public_html/licence.pigeonracers.org/public`, never the folder itself, and upload into `public_html/licence.pigeonracers.org` below.
- After uploading, check that both of these say **Forbidden**, using the domain that serves `public_html` itself (your account's main domain, not `pigeonracers.org`, which has its own folder `public_html/pigeonracers.org`; corrected 8 December 2026): `https://<your main domain>/licence.pigeonracers.org/private/sql/main/001-licences.sql` and `https://<your main domain>/portal.pigeonracers.org/private/sql/001-portal.sql`. The `private/.htaccess` file refuses them; it is a hidden file, so in File Manager turn on **Settings** → **Show Hidden Files (dotfiles)** and check it is there.
- Then wherever this guide says `licence.pigeonracers.org/…` on the hosting (the Terminal's `cd`, the cron job), it is `public_html/licence.pigeonracers.org/…` for you.

**Then upload.** Zip `licence.pigeonracers.org\public` and `licence.pigeonracers.org\private` (not `tests`, `README.md` or `.git`), upload into the folder above in File Manager and extract, so you have `licence.pigeonracers.org/public/index.php`, `licence.pigeonracers.org/public/.user.ini`, `licence.pigeonracers.org/private/src/...` and `licence.pigeonracers.org/private/.htaccess`. The two dot-files are hidden: in File Manager turn on **Settings** → **Show Hidden Files (dotfiles)** and check both are there.

**Don't upload** `private/config.old-test-server.php` or `private/data`: they belong to the old test server. (A ready-made zip without them, and without `config.php` and `keys`, is in `Builds\licence\`.)

### 6c. The key and the settings

**Which key?** Club servers today trust only the **test key** (`pr-licence-test-2026-11`). So:
- **For now (testing):** copy this computer's `licence.pigeonracers.org\private\keys` folder (the test key) into `private/keys` on the hosting, and use the test names in the settings below. Your test club servers then work with the new licence server straight away.
- **Before the first real club:** make the real key **on the hosting** (Terminal, below: `php private/bin/setup.php` makes one when `keys` is empty), and the same day its next key (6j), give Claude both public keys (setup and `key.php make` print them) so the next club server release trusts both, then switch the settings to the real names. Every club server is activated again then, and never again for a new key.

**With cPanel's Terminal** (cPanel → **Advanced** → **Terminal**; not every host has it):
```
cd ~/licence.pigeonracers.org
/opt/alt/php85/usr/bin/php private/bin/setup.php
```
That long name is CloudLinux's PHP 8.5 (plain `php` in the Terminal may be another version). Check it first: `/opt/alt/php85/usr/bin/php -v` should say **PHP 8.5**. (On hosting without CloudLinux it is `/opt/cpanel/ea-php85/root/usr/bin/php`: use whichever answers 8.5, here, in 6d and in 6f.)
It makes `private/config.php` with its random values filled in (and a key if `private/keys` is empty). **Without a Terminal**, run the same command on this computer with XAMPP's PHP (set `OPENSSL_CONF=E:\Xampp\php\extras\ssl\openssl.cnf` first) and upload the `config.php` it makes.

Then edit `private/config.php` in File Manager (**Edit**); `ACCOUNT` below is yours, `created4`:

| Setting | Value |
|---|---|
| `issuer`, `key_id` | For now `pigeonracers-licence-test` and `pr-licence-test-2026-11`; later the real key's |
| `dsn` | `mysql:host=localhost;dbname=ACCOUNT_licence;charset=utf8mb4` |
| `events_database` | `ACCOUNT_licence_events` |
| `user`, `password` | `ACCOUNT_licapp` and its password |
| `feeds` → `server` | `https://downloads.pigeonracers.org/server/releases.json` (or the file itself, `/home/ACCOUNT/…/site/server/releases.json`, wherever you put the downloads site) |
| `feeds` → `app` | `https://downloads.pigeonracers.org/app/releases.json` (or the file, as above) |
| `allow_http` | `false` |
| `lock_check_url` | Only if `private` stays inside `public_html` (6b, *If cPanel refuses*): `https://<your main domain>/licence.pigeonracers.org/private/lock-check.txt`, a harmless file **Server info** asks for and expects refused. Otherwise empty |
| `next_key_id`, `next_public_key` | Empty until you make the next key (6j). An older `config.php` has no such lines: add them as `config.example.php` shows |

**Permissions** (File Manager → right-click → **Change Permissions**): `private` 700, `private/keys` 700, `config.php` and every `.pem` file in `private/keys` 600. **Server info**'s **File permissions** line checks `config.php` and the signing key.

### 6d. The tables

**With the Terminal:**
```
cd ~/licence.pigeonracers.org
LICENCE_MIGRATE_USER=created4_licadmin LICENCE_MIGRATE_PASSWORD='its password' /opt/alt/php85/usr/bin/php private/bin/migrate.php
```
It ends with **Up to date.** Run the same after every licence server update. If it answers *"needs …"* instead, tick that extension in **Select PHP Version** (step 3) and run it again.

**Without a Terminal:** cPanel → **phpMyAdmin**: select `created4_licence` → **Import** each of `private/sql/main/001-licences.sql`, `002-installation-notes.sql` and `003-staff-sessions.sql`, in that order; select `created4_licence_events` → **Import** `private/sql/events/001-events.sql`, then `002-staff-events.sql`. Then record what was imported, so `migrate.php` never runs it twice. Select `created4_licence` → **SQL** tab → run:
```sql
CREATE TABLE IF NOT EXISTS schema_migrations (name VARCHAR(200) NOT NULL PRIMARY KEY, applied_at DATETIME(3) NOT NULL) ENGINE = InnoDB;
INSERT IGNORE INTO schema_migrations VALUES ('001-licences.sql', UTC_TIMESTAMP(3)), ('002-installation-notes.sql', UTC_TIMESTAMP(3)), ('003-staff-sessions.sql', UTC_TIMESTAMP(3));
```
Select `created4_licence_events` → **SQL** tab → run:
```sql
CREATE TABLE IF NOT EXISTS schema_migrations (name VARCHAR(200) NOT NULL PRIMARY KEY, applied_at DATETIME(3) NOT NULL) ENGINE = InnoDB;
INSERT IGNORE INTO schema_migrations VALUES ('001-events.sql', UTC_TIMESTAMP(3)), ('002-staff-events.sql', UTC_TIMESTAMP(3));
```
(Import only the files not already in `schema_migrations`: on a licence server set up before 15 November 2026, that is the three `002`/`003` files.)

**Only if you made the tables before the PHP 8.5 change** (13 November 2026): the table file changed before its first real use, so start both databases again. You'd know: on MariaDB the import stopped with error **1901**; on MySQL, phpMyAdmin's **Structure** of `organization_licences` shows `current_installation_id` as **STORED GENERATED**. While no real club is on it: phpMyAdmin → select `ACCOUNT_licence` → **Structure** → **Check all** → **With selected: Drop** → untick **Enable foreign key checks** → **Yes**. Do the same for `ACCOUNT_licence_events`, then 6d again. The logins and their rights stay as they are.

### 6e. Your staff account

1. Open `https://licence.pigeonracers.org/staff/setup`. Enter the `setup_token` from `config.php`, your name, email and a password of at least 12 characters.
2. Sign in at `https://licence.pigeonracers.org/staff/sign-in`. The first time, it shows a QR code: in your authenticator app (Microsoft or Google Authenticator) add an account and scan it (or choose **Enter a setup key** and type the key shown under it), then enter the 6-digit code.
3. **Empty `setup_token`** in `config.php` (`'setup_token' => ''`). The setup page then refuses for good.

### 6f. The hourly job

cPanel → **Advanced** → **Cron Jobs** → **Once Per Hour**, command:
```
/opt/alt/php85/usr/bin/php /home/created4/licence.pigeonracers.org/private/bin/cron.php
```
**Yours has the site inside `public_html`** (6b), so there it is `/home/created4/public_html/licence.pigeonracers.org/private/bin/cron.php`. With the wrong folder cron runs nothing: **Server info**'s **Hourly job** never turns **Fine**, and `/health` stays `failing`.

(The PHP 8.5 you checked in 6c. Plain `php` or `/usr/local/bin/php` may be another version; if the one used is too old or misses an extension, the job refuses and cron's email says what is missing.) It ends trials, starts grace and suspends on time, and clears old staff sign-ins. It prints nothing when all is well, so cron emails you only when something is wrong: keep **Cron Email** (top of the Cron Jobs page) set to an address you read.

**Check the licence server:**
- `https://licence.pigeonracers.org/licence/v1/meta` shows `{"name":"PigeonRacers licence server","keyId":...}`.
- `https://licence.pigeonracers.org/private/config.php` is **Not found** (the code can't be reached from the web).
- `https://licence.pigeonracers.org/health` says `{"status":"fine"}` (from the hourly job's first run). Point an outside uptime checker at it, every 5 to 15 minutes, alerting you on anything else: it says **failing** when a database, the key, the hourly job or a feed is wrong, and **Server info** says which.
- On `/staff`, **New installation** gives an activation code.
- **Server info** (in the staff pages' menu): every line should say **Fine**. Two can lag just after an upload: **Hourly job** until the job's next run (within the hour), and **Session upload progress** for a few minutes while PHP reads `.user.ini` again. Any other line says what to do.
- Anyone else who signs in: add them under **Staff** (it asks for your authenticator code and shows their password once). They scan their own QR code at their first sign-in.
- **A second way in:** you are the only staff member and there are no recovery codes, so a lost phone would lock you out. Add a second staff account now: someone you trust, or a backup of your own (`you+backup@…`) with its authenticator on another device, kept for emergencies, as an **Admin** (**Server info** warns while only one admin can sign in). See *If something goes wrong*.

### 6g. Updating the licence server later

1. Upload the newest zip from `Builds\licence\` into the licence server's folder (the one holding `public` and `private`) in File Manager and **Extract** it there, over the old files. It never holds `private/config.php`, `private/keys`, `private/data` or `private/sessions`, so yours stay as they are. **Don't zip the folders on this computer yourself:** they hold this computer's own key, settings and data, which would replace the live ones.
2. Run the database changes: 6d's Terminal command (it applies only what is new and ends with **Up to date.**), or, without a Terminal, import the new files 6d names.
3. Extracting can loosen the permissions, so set them again (Terminal, in the licence server's folder): `chmod 700 private private/keys && chmod 600 private/config.php private/keys/*.pem`
4. Open **Server info** (your name, top right): **Database changes** must say **All applied**. Until they are, every page still opens and signing in works; what needs the change says so.

**Admins, blocked addresses and Logs (26 December 2026):** two new database changes, `private/sql/main/007-staff-roles-and-blocked-addresses.sql` and `private/sql/events/004-logs.sql`. Do 1 to 4 above. Every account you have becomes an **Admin**; anyone you add from now on is **Staff** unless you choose Admin.
- **Staff** look after the installations, their licences and the logs. An **Admin** also adds, blocks and removes people, resets a password or two-step, blocks internet addresses and removes installations. Each asks for the admin's own authenticator code. Everyone can see the blocked addresses and all the logs.
- **Someone got in who shouldn't have:** find their address in **Logs** → **Sign-ins**; block it in **Staff** → **Blocked addresses**; then open the account they used under **Staff** and **Block** or **Remove** it, or give it a **New password** and **Reset two-step**. If it was your own account, change your password and end your other sessions in **Your account**. Blocked addresses reach only the staff pages: club servers and the customer portal are never held up.
- **Removing installations:** make a backup first (6i). Then **Installations** → tick them → **Remove ticked** → read the list, tick the box, enter your code. A club server still using one is refused at its next renewal.
- **Check:** your name is at the top right, with **Server info**, **Your account** and **Sign out** under it; **Staff** shows you as **Admin**; **Logs** lists your sign-in.

**Its fonts (17 November 2026):** the staff pages now carry their own Saira and Barlow. Upload `public/fonts` (four `.ttf` files and two licences), `public/staff.css`, `public/.htaccess` and `public/index.php` as in 1. **Check:** the sign-in page shows its headings in Saira, and `https://licence.pigeonracers.org/fonts/Barlow-Bold.ttf` downloads a font.

**Two fixes (8 December 2026):** upload `private/src/staff.php` (an authenticator code works once even if two sign-ins send it at the same moment) and `private/src/licences.php` (if the downloads site stops answering, activations and renewals no longer each wait 5 seconds) over the old ones. No database changes. **Check:** sign in to the staff pages with your code; **Server info** still says **All applied**.

**The logo and requests at once (20 December 2026):** one new database change, `private/sql/main/005-trial-account.sql`. **Run it first** (step 2: 6d's Terminal command, or import that one file into `created4_licence` in phpMyAdmin and add its name to `schema_migrations` as 6d shows), and only then upload the new files (step 1): `public/logo.svg`, `public/staff.css`, `public/.htaccess`, `public/index.php`, `private/src/pages.php`, `private/src/licences.php` and `private/src/customer_portal.php`. In the other order the customer portal can't make a new key until the change has run; renewals and sign-in are not affected either way. **Check:** **Server info** says **All applied**; the pigeon logo shows beside "PigeonRacers licences" on the sign-in page and every staff page; `https://licence.pigeonracers.org/logo.svg` shows the logo; in the customer portal, **Get a free trial key** on a new test account gives a key, and a second try says the account has had its free trial key.

**Health, staff passwords, the next key and backups (22 December 2026):** one new database change, `private/sql/main/006-staff-first-password.sql`. Upload the whole `public` and `private` folders as in 1 (new: `public/.well-known/security.txt`, in a hidden folder, and `private/lock-check.txt`; `private/bin` has `key.php`, `backup.php`, `restore.php` and `staff-reset.php`), then at once run 6d's Terminal command (step 2; without a Terminal, import that file into `created4_licence` and add its name to `schema_migrations` as 6d shows). Either order is safe: until it has run, every staff page opens, **Server info** names the change waiting, and adding a staff member or making a new password says to run it first. Add `lock_check_url`, `next_key_id` and `next_public_key` to `config.php` (6c's table). **Check:** **Server info** says **All applied**, and any line not **Fine** says what to do (**Next key** stays so until 6j); `https://licence.pigeonracers.org/health` says `{"status":"fine"}` after the hourly job's next run; `https://licence.pigeonracers.org/.well-known/security.txt` shows the contact. Then set up 6i and 6j.

**Links (9 December 2026):** upload `public/staff.css` over the old one. **Check:** sign in to the staff pages and point at a link: a line draws in under it from the left; the menu's links stay white.

### 6h. The customer portal's key (15 November 2026)

The customer portal (section 10) asks the licence server to make keys and add paid time, over a private API that answers only with a key of its own. Do this before section 10.

1. Upload the new licence server as in 6g, and run its database changes (6d): two new files, `004-customer-portal.sql` and `events/003-portal-source.sql`. Without a Terminal, import those two in phpMyAdmin and add their names to each database's `schema_migrations`, as 6d shows.
2. Make the key, in cPanel's **Terminal**:
   ```
   cd ~/licence.pigeonracers.org
   /opt/alt/php85/usr/bin/php private/bin/portal-key.php
   ```
   It prints two lines. Put the **second** (64 letters and digits) into the licence server's `private/config.php` as `'portal_key_hash' => '…'`. Keep the **first** for the customer portal's settings (10e), and nowhere else: whoever has it can make keys for any portal account.

**Check:** **Server info** still says **Fine** throughout. Servers made from the customer portal later show **From the customer portal** on their **Overview**.

### 6i. Backups (22 December 2026)

cPanel → **Advanced** → **Cron Jobs** → **Once Per Day** (set the hour to a quiet one, such as 3), command:
```
/opt/alt/php85/usr/bin/php /home/created4/licence.pigeonracers.org/private/bin/backup.php /home/created4/licence-backups
```
Each night it writes a dated folder, `licence-backups/licence-backup-<date and time>`, holding both databases as they stood at one moment, readable by your account only, in your home folder beside `public_html`, never inside it (it refuses any folder in `public_html` or in the site's own folder, except under `private`). It needs no `mysqldump`, and emails you only if it fails.

- **Weekly:** File Manager → `licence-backups` → the newest folder → **Compress** → **Download**, onto this computer's BitLocker drive or the offline stick, then delete the zip from the hosting. Delete copies older than two weeks from `licence-backups` now and then. **A copy holds every customer's details:** never in a web folder, a repository, an email, a chat or a synced cloud folder, and never as the only copy on the hosting.
- **The signing key, once** (and again after every switch, 6j), in the Terminal: `cd ~/licence.pigeonracers.org` then `/opt/alt/php85/usr/bin/php private/bin/backup.php ~/licence-backups --key`. Type a passphrase twice (12 characters or more). Download the `.private.pem` it names onto the offline stick, beside the next key, delete it from the hosting, and keep the passphrase on paper, apart from the stick. **Keep `config.php`'s `data_key` with it** (copy that one line from `private/config.php` onto the stick): a database copy never holds it, and a copy can't be put back without it (the staff authenticators and the trial addresses are kept under it).
- **If you ever need a copy back** (after a wrong change, or a hosting lost): in the Terminal, `cd ~/licence.pigeonracers.org` then `LICENCE_MIGRATE_USER=created4_licadmin LICENCE_MIGRATE_PASSWORD='its password' /opt/alt/php85/usr/bin/php private/bin/restore.php ~/licence-backups/licence-backup-<date and time> --replace-everything` (on a new hosting account, put the kept `data_key` into `config.php` first: a restore refuses a copy that `config.php`'s `data_key` can't read). The data from before stays parked beside the copy until you choose, by the same command with `--undo` or `--finish` in place of the folder and `--replace-everything`: `--undo` puts it back if the copy was the wrong one; once the copy looks right, `--finish` drops it for good (that can't be undone), then 6d's command. If a restore, `--undo` or `--finish` is stopped part-way (the Terminal closed, a time-out), run the one it names. Every server that renewed after the copy was made shows under **Needs attention** and needs a new activation code. A copy that won't load changes nothing and says why. A restore signs every staff member out and puts staff accounts back as the copy had them: do again any block, new password or two-step reset made since (it names the accounts). Time added through the customer portal since the copy isn't in it: send those orders again from the customer portal's folder, `cd ~/portal.pigeonracers.org` then `/opt/alt/php85/usr/bin/php private/bin/resend-orders.php --since "<the copy's time, as restore.php names it, e.g. 2026-12-22T03:00:00Z>"`. It prints one line per order (added again, or already there) and lists any the licence server refuses, for you to put right on its staff pages; running it twice adds nothing twice. A lost key: `/opt/alt/php85/usr/bin/php private/bin/restore.php --key <its .private.pem>` puts it back, then switch to the next key soon (6j).

### 6j. The next key (22 December 2026)

A second key, made ahead and trusted by club servers before it is needed: if the signing key is lost or stolen, you switch to it and no club server needs activating again. Make it the day you make the real key (6c), so one club server release carries both.

1. On this computer, with the stick in (here `F:`), in a Command Prompt: `set OPENSSL_CONF=E:\Xampp\php\extras\ssl\openssl.cnf`, then `E:\Xampp\php\php.exe C:\Users\William\Downloads\PigeonRacers\licence.pigeonracers.org\private\bin\key.php make F:\pigeonracers-licence-keys pr-licence-2027-01` (the last word is the key's ID). Type a passphrase twice. It writes `pr-licence-2027-01.private.pem` (encrypted with the passphrase) and `pr-licence-2027-01.public.pem` onto the stick, never over a file already there, and prints the public key and its fingerprint.
2. Upload only `pr-licence-2027-01.public.pem` to the hosting's `private/keys/`. Then, in the Terminal (this renames it and puts both settings into `config.php`):
   ```
   cd ~/public_html/licence.pigeonracers.org
   cp -p private/config.php ~/licence-config-before-next-key.php
   mv private/keys/pr-licence-2027-01.public.pem private/keys/licence-next-public-key.pem
   chmod 600 private/keys/licence-next-public-key.pem
   sed -i -e "/^ *'next_key_id'/d" -e "/^ *'next_public_key'/d" -e "s|^ *'setup_token' *=>.*|&\n    'next_key_id' => 'pr-licence-2027-01',\n    'next_public_key' => __DIR__ . '/keys/licence-next-public-key.pem',|" private/config.php
   /opt/alt/php85/usr/bin/php -l private/config.php
   ```
3. **Check:** **Server info**'s **Next key** says **Fine** with the fingerprint from 1; `https://licence.pigeonracers.org/licence/v1/keys` lists two keys.
4. Give Claude the public key and its ID: the next club server release trusts both keys. The stick goes back in the drawer.

**Switching to it**, only once club servers run a release that trusts it (a planned change, or at once if the signing key is lost or stolen):
1. Upload `pr-licence-2027-01.private.pem` from the stick to `private/keys/`.
2. Terminal: `cd ~/licence.pigeonracers.org` then `/opt/alt/php85/usr/bin/php private/bin/key.php switch private/keys/pr-licence-2027-01.private.pem`, and type its passphrase. It checks the file is the published next key, writes it as `private/keys/pr-licence-2027-01.pem` (600) and changes `config.php` in one step; anything wrong, and nothing changes.
3. **Check:** within a minute **Server info**'s **Signing key** shows `pr-licence-2027-01` and **Fine**, and `/health` says fine.
4. Delete the uploaded `.private.pem` and the old key file from `private/keys` (the command names it). If the old key was stolen, tell Claude, so the next club server release stops trusting it. Then make a new next key (1 to 4, a new ID) and copy the new signing key (6i).

## 7. A club server

On a club server's portal: **Settings** → **Licence** → enter the activation code, and in **Licence server** type `https://licence.pigeonracers.org` → **Activate**. (Its box still suggests the old test address; the next club server release suggests the new one.)

Club servers on the Docker setup then offer updates under **Settings**, **System info** (**Update now**) whenever you publish a newer version: see `docker\README.md`, **Updating from the portal**.

**Running a club server (22 December 2026):** `docker\README.md` is its guide, and that day it gained, each under the heading named here:
- **First time** (the settings table) and **Rules this setup keeps**: how many requests a person and an address may make in a minute, with their settings, and one program per database, never scaled.
- **Watching the server from outside**: point any monitor at `https://<the server>/health/watch`. It says only `ok` or `attention`. The same three things (no new backup, a timed job that stopped, a nearly full database) also reach the server's admins by email and under the bell.
- **Backups** and **Restoring for real, step by step**: every copy is compared with what it copied, an encrypted copy elsewhere is there to switch on, and after restoring an older copy one more step keeps the people erased since then erased.
- **Updating from the portal**: update when no race is being closed.
- **First time**, its part **The address the server sees**: check once which address the server counts for its limits. Sign in from another computer or a phone, then open **Logs**, **Sign-in log** on the portal and read the address beside that try. If every try shows the same address (the Docker network's gateway; Docker Desktop always does this), one person's wrong tries can hold up everyone. The ways out are there: a reverse proxy listed in `REVERSE_PROXY`, or on Linux IPv6 for the server's network. The server's log warns of it once at each start.

**Your old test server** at `pigeonracers.createdbywilliam.co.za` can stay until every test club server is activated against `licence.pigeonracers.org`; its installations don't carry over. Then delete that subdomain.

## 8. Keeping it safe

- [ ] **Back up the licence databases off the hosting, daily:** the nightly copy (6i) runs, and its newest copy is downloaded weekly; the signing key's copy and the next key are on the offline stick. They hold every club server's login.
- [ ] **Nothing else beside the licence server and the website's contact form:** no WordPress or other PHP apps on this cPanel account. If your plan allows a second cPanel account, `licence.` is safest there alone.
- [ ] **Email records** (cPanel → **Domains** → **Zone Editor**): add `TXT` `v=spf1 -all` for `downloads` and `licence` (they never send email). Once you have a `@pigeonracers.org` mailbox: SPF, DKIM and DMARC for it (cPanel → **Email Deliverability** sets them up).
- [ ] **CAA records only after** step 2 told you the certificate company: `0 issue "letsencrypt.org"` (or `"sectigo.com"`). A wrong one silently stops certificate renewals.
- [ ] **security.txt** expires on **12 November 2027**, on all four sites since 22 December 2026: a calendar reminder for October 2027. Change `Expires:` in each and upload them together: `pigeonracers.org\site\.well-known\security.txt`, `downloads.pigeonracers.org\site\.well-known\security.txt`, `licence.pigeonracers.org\public\.well-known\security.txt` and `portal.pigeonracers.org\public\.well-known\security.txt`.
- [ ] **Code signing:** once you buy a certificate, the installers are signed too, and Windows stops saying "Unknown publisher".

## 9. Publishing a new version later

1. **App:** raise `<Version>` in `Pigeon Racers Local\Directory.Build.props`, then in `Pigeon Racers Local\installer`:
   `powershell -ExecutionPolicy Bypass -File build-installers.ps1 -OutputDir <a folder>`
2. **Club server:** raise `<Version>` in `Pigeon Racers Club\Directory.Build.props`, then in `Pigeon Racers Club\tools`:
   `powershell -ExecutionPolicy Bypass -File build-server-package.ps1`
3. In `downloads.pigeonracers.org\tools`:
   ```
   dotnet run release.cs -- publish --product app --version 1.0.2 --file win-x64=<x64 installer> --file win-x86=<x86 installer> --note "What changed"
   dotnet run release.cs -- publish --product server --version 1.0.2 --file linux-x64=<the zip> --note "What changed"
   dotnet run release.cs -- verify
   ```
4. Upload as in step 5: the new version folders first (each now has a `SHA256SUMS.txt` beside its files, written by `publish`: upload it with them), then `app/.htaccess`, then the feeds. Then `dotnet run release.cs -- verify --live` must end with **Everything matches.**

Since 22 December 2026 `publish` refuses what it can see is wrong before anything moves: a file whose own version or platform doesn't fit what you typed, and a file built before the release it follows (so an old test build can't go out by mistake; `--allow-older-build` when it is meant). After changing `release.cs` itself, `dotnet run release.cs -- self-test` proves its rules on a scratch site with throwaway keys.

Apps update themselves within a day; club servers offer **Update now** at their next licence renewal, or straight away with **Check for updates**. A bad version: `dotnet run release.cs -- withdraw --product app --version 1.0.2 --reason "..."`, then upload the feed again.

## 10. The customer portal

**portal.pigeonracers.org** (15 November 2026): where the people who run club servers make an account, get a free trial key, buy time, copy their keys and see their billing. The design is `..\docs\PigeonRacers_Customer_Portal_Design.md`. While you test it, it sits behind a username and password of its own (10g), and its payments are pretend: **Pay (test)** adds real time on the licence server but takes no money.

### 10a. The address and PHP

cPanel → **Domains** → **Create A New Domain**: `portal.pigeonracers.org`, document root `portal.pigeonracers.org/public` (in your home folder, beside `licence.pigeonracers.org`, **not** in `public_html`), **Share document root** unticked. Then **SSL/TLS Status** → tick `portal.pigeonracers.org` → **Run AutoSSL**, and check **MultiPHP Manager** says **inherit** for it (step 3: the same PHP 8.5 and extensions as the licence server).

### 10b. Its database

cPanel → **MySQL Databases**:
1. **Create New Database:** `portal` (cPanel names it `created4_portal`).
2. **Add New User** twice, each with a long random password from the password generator: `portalapp` (the program's own) and `portaladmin` (only for database changes).
3. **Add User To Database:** `created4_portalapp` → `created4_portal` → tick only **SELECT**, **INSERT**, **UPDATE**, **DELETE**. Then `created4_portaladmin` → `created4_portal` → **ALL PRIVILEGES**.

### 10c. Upload the program

Zip `portal.pigeonracers.org\public` and `portal.pigeonracers.org\private` (not `tests`, `README.md` or `.git`), upload into `/home/created4/portal.pigeonracers.org` in File Manager and extract, so you have `portal.pigeonracers.org/public/index.php` and `portal.pigeonracers.org/private/src/...`. With **Settings** → **Show Hidden Files (dotfiles)** on, check `public/.htaccess`, `public/.user.ini` and `private/.htaccess` are there.

### 10d. A mailbox for it

cPanel → **Email Accounts** → **+ Create**: `portal@pigeonracers.org` with a long random password. Note its **Outgoing Server** and port from **Connect Devices** (as in 4b). It sends the sign-up links, password resets, receipts and Help messages.

### 10e. Its settings

In cPanel's **Terminal**:
```
cd ~/portal.pigeonracers.org
/opt/alt/php85/usr/bin/php private/bin/setup.php
```
It makes `private/config.php` with its data key, and `private/data`, where PHP's error log goes (`private/data/php-errors.log`, never in `public`). **Edit** it in File Manager:

| Setting | Value |
|---|---|
| `db` → `dsn` | `mysql:host=localhost;dbname=created4_portal;charset=utf8mb4` |
| `db` → `user`, `password` | `created4_portalapp` and its password |
| `licence` → `url` | `https://licence.pigeonracers.org` |
| `licence` → `key` | the **first** line 6h printed |
| `mail` → `from` | `portal@pigeonracers.org` |
| `mail` → `help_to` | where Help messages should go: your own address |
| `mail` → `smtp` | the mailbox's server, `SslTls`, `465`, `portal@pigeonracers.org` and its password |
| `contact` → `email` | the address customers see on Help |

Leave `require_front_lock` **true**, `payments` **'emulated'** and `allow_http` **false**. The prices are test prices in rand (cents: `15000` is R 150.00); change them there when you decide real ones. **Permissions:** `private` 700, `private/config.php` 600.

### 10f. The tables, the hourly job, the mail

```
PORTAL_MIGRATE_USER=created4_portaladmin PORTAL_MIGRATE_PASSWORD='its password' /opt/alt/php85/usr/bin/php private/bin/migrate.php
/opt/alt/php85/usr/bin/php private/bin/test-send.php
```
The first ends with **Up to date.** (without a Terminal: phpMyAdmin → `created4_portal` → **Import** each file in `private/sql/`, in order, `001-portal.sql` to `007-billing-details.sql`, then in its **SQL** tab `CREATE TABLE IF NOT EXISTS schema_migrations (name VARCHAR(200) NOT NULL PRIMARY KEY, applied_at DATETIME(3) NOT NULL) ENGINE = InnoDB; INSERT IGNORE INTO schema_migrations VALUES ('001-portal.sql', UTC_TIMESTAMP(3)), ('002-order-held-up.sql', UTC_TIMESTAMP(3)), ('003-health.sql', UTC_TIMESTAMP(3)), ('004-recovery-code-hash.sql', UTC_TIMESTAMP(3)), ('005-licence-reminders.sql', UTC_TIMESTAMP(3)), ('006-close-account.sql', UTC_TIMESTAMP(3)), ('007-billing-details.sql', UTC_TIMESTAMP(3));`). The second says **Sent to …**: look in that inbox.

cPanel → **Cron Jobs** → **Once Per Hour**: `/opt/alt/php85/usr/bin/php /home/created4/portal.pigeonracers.org/private/bin/cron.php` (it clears what has run out, sends any paid time the licence server missed, emails customers before a server's licence ends, and erases accounts 14 days after they asked to close). It prints nothing when all is well, so cron emails you only when something is wrong: one line per problem, and a paid order whose time still hasn't reached the licence server after a day, once (again only if the licence server's answer changes). One it says was refused for good (its order ID used with other contents): put it right on the licence server's staff pages, then in the Terminal `cd ~/portal.pigeonracers.org` and `/opt/alt/php85/usr/bin/php private/bin/retry-order.php PR-000123` (the order's number) sends it again at once and prints what the licence server said. Keep **Cron Email** (top of the Cron Jobs page) set to an address you read.

### 10g. The lock in front of it

cPanel → **Files** → **Directory Privacy** → go to `portal.pigeonracers.org/public` → tick **Password protect this directory**, name it `Customer portal` → **Save** → under **Create User**, a username and a long password (your password manager) → **Save**. Anyone who opens the portal is asked for these by the browser before anything of it runs.

**Uploading a new `public/.htaccess` removes the lock** (cPanel keeps it in that file). The portal then refuses every page (**Not open yet**) rather than opening, and test payments stop. After any upload of `public`, open the portal: if it says **Not open yet** without asking for the lock's password, switch Directory Privacy on again (untick, **Save**, tick, **Save**).

**Watching it from outside:** point an uptime checker at `https://portal.pigeonracers.org/health`, every 5 to 15 minutes, alerting you on anything but `200`. It says `{"status":"fine"}` only when the database answers, the hourly job ran in the last two hours and the licence server answers; **failing** says no more (the hourly job's email says which). While the lock is on, give the checker the lock's username and password (most uptime services have a box for Basic authentication), or it only ever sees 401. Never open a hole in the lock for it.

### 10h. Check it

1. `https://portal.pigeonracers.org` asks for the lock's username and password, then shows the sign-in card over a photo. **If it says "Not open yet" even after the lock's password**, the hosting's LiteSpeed didn't tell PHP the lock was passed (proved on Apache only): tell Claude. **If every page is Forbidden or an error 500**, LiteSpeed may not read `.htaccess`'s rule that lets only `index.php` run: tell Claude too.
2. `https://portal.pigeonracers.org/private/config.php` is **Not found** (the code can't be reached from the web).
3. **Make an account** with an address you can read, open the link it emails, sign in.
4. **Servers and keys** → **Get a free trial key**. On a test club server (your own, or `docker\` on this computer): **Settings**, **Licence** → enter the key → it activates with a 7-day trial. The portal then shows it as **Free trial**, and the licence server's staff pages as **From the customer portal**. **A second trial key from the same computer is refused, by design** (one trial per internet address). To test it again: buy time for that key instead, or in phpMyAdmin → `created4_licence` → **SQL**: `UPDATE installations SET trial_address_hash = NULL WHERE name = 'the first server''s name';`
5. **Buy time** → a new server, 1 month → **Pay (test)**: a receipt by email and in **Billing**; the new key waits under **Servers and keys**.
6. Turn on two-step under **Your account**, sign out and in again, and try **Don't ask for a code on this computer**.

### 10i. Updating it later

Upload the new `public` and `private` contents over the old (the zip has no `config.php` or `data`, so yours stay), run 10f's `migrate.php` line, then check the lock still asks (10g).

**Three fixes (8 December 2026), if the portal is already up:** upload `private/src/accounts.php` (five wrong passwords lock signing in even when sent all at once) and `private/src/shop.php` (a double-clicked **Get a free trial key** keeps its key, and a trial noted from the licence server's list counts as the trial) over the old ones. No database changes. **Check:** sign in, and **Servers** opens.

**A removed server (26 December 2026):** no database change. Upload `customer-portal-2026-12-26.zip` from `Builds\portal\` into the customer portal's folder and **Extract** it there (it holds no `config.php` or `data`, so yours stay). The zip carries `public/.htaccess`, so switch the lock on again afterwards (10g). Buy time then no longer offers a server you have removed on the licence server. It holds everything from 22 December as well: if you haven't uploaded that yet, do its steps below too.

**Health, your data, closing an account and billing details (22 December 2026):** six new database changes, `private/sql/002-order-held-up.sql` to `007-billing-details.sql`, each safe before the new files are there. **Run them first** (10f's `migrate.php` line; without a Terminal, import those six files in order into `created4_portal` and add their names to `schema_migrations` as 10f shows), then upload the whole `public` and `private` folders as above (new: `public/.well-known/security.txt`, in a hidden folder), run 10e's `setup.php` line once more (it keeps your `config.php` and makes `private/data` if it isn't there), and switch the lock on again (10g: the new `public/.htaccess` removes it; it now also refuses any `error_log`, `.log`, backup or editor file left in `public`). Then set up 10g's outside check of `/health`. Recovery codes made before this upload stop working: if two-step is on, make new ones under **Your account** → **Sign-in and security** → **Make new codes**. **Check:** the lock asks; with its password, `https://portal.pigeonracers.org/health` says `{"status":"fine"}` after the hourly job's next run, `/.well-known/security.txt` shows the contact and `/privacy` the privacy notice; **Your account** shows **Billing details**, **Your data** and **Close your account**.

**Held-up orders, reminders and limits (22 December 2026, later):** four more database changes, `private/sql/008-job-failures.sql` to `011-reminder-tries.sql`, each safe before the new files are there. **Run them first** (10f's `migrate.php` line; without a Terminal, import them in order and add their names to `schema_migrations`), then upload the whole `public` and `private` folders and switch the lock on again (10g). New: `private/bin/retry-order.php` (10f's cron paragraph says when to use it). **Check:** the lock asks; the Dashboard's **Newest payments** stay inside their card.

**Links (9 December 2026):** upload `public/css/portal.css`, `public/css/parts.css` and `public/css/forms.css` over the old ones (parts.css also carries the calendar's styles, unused here; forms.css and parts.css were updated again later that day so a link button and a table cell's buttons sit on their row's middle line). **Check:** sign in and point at a link in a sentence: a thicker line draws in over its thin one.

## If something goes wrong

- **A page shows "500 Internal Server Error":** cPanel → **Metrics** → **Errors** shows why. Often an `.htaccess` line your host doesn't allow (`Header ...` needs `mod_headers`; ask your host to enable it).
- **The licence server shows "Something went wrong":** the reason is in **Logs** → **Errors** on the staff pages, or in `licence.pigeonracers.org/private/data/php-errors.log` (before 26 December 2026, `public/error_log`). Usually a database name, user or password in `config.php`.
- **Lost your phone, or forgot your licence password:** another admin opens **Staff** → you → **Reset two-step** (you scan a new QR code at your next sign-in) or **New password**. If there's nobody else, in cPanel's **Terminal**: `cd ~/licence.pigeonracers.org`, then `/opt/alt/php85/usr/bin/php private/bin/staff-add.php you+backup@example.com "Your Name (backup)"` makes a second admin and prints its password once. Sign in with it, set up its authenticator, and reset your own account from **Staff**. Or, for an account whose password made for it ran out unused (**That password has run out**), `/opt/alt/php85/usr/bin/php private/bin/staff-reset.php you@example.com` prints a new one once: it works for 3 days, only to sign in and choose your own, and ends that account's sessions.
- **Your own internet address is blocked** ("Not available" on every staff page): in cPanel's **Terminal**, in the licence server's folder, `/opt/alt/php85/usr/bin/php private/bin/blocked-addresses.php` lists what is blocked, and the same command with ` --unblock <the address as listed>` lets it back in.
- **Server info says database changes aren't applied:** run 6d's command (or import the files it names, without a Terminal).
- **An installer won't download:** check the file is in its version folder with exactly the name in the feed, and that the upload finished (its size matches the feed's).
- **Ask Claude:** paste the error, never a password or key.
