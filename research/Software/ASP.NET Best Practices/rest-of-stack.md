# The rest of the stack: approved packages, PHP, MariaDB, Inno Setup, GSAP

**IDs** are DN-86 – DN-91. **Sources** are listed in [../SOURCES.md](../../SOURCES.md). Accessed 30 November 2026.

## The two approved third-party packages on the club server

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| DN-86 | **SkiaSharp (an approved exception):**<br>• **Version 4** has been stable since **4.148.0 (22 June 2026)**, with breaking changes ("SKPaint text/font members … are now error-obsolete") and new Linux baselines ("glibc native assets target 2.27 for x86/x64/arm64").<br>• The newest stable shown on nuget.org as fetched is **4.152.1** (17 Sep 2026); libraries.io lists **4.156.x** in November 2026.<br>• **It has had a critical image-decoder flaw:** it bundled a libwebp "vulnerable to CVE-2023-4863" (affected "SkiaSharp >= 2.0.0 < 2.88.6").<br>• **On Linux/Docker:** `SkiaSharp.NativeAssets.Linux` needs fontconfig; with `NativeAssets.Linux.NoDependencies` "Fonts must be loaded explicitly", which doesn't matter if you only decode, resize and encode. | S228, S229, S230, S231, S232, S233 | Verified (S228, S229, S231); Secondary (S230, S232, S233) | SkiaSharp decodes and re-encodes **uploaded** profile pictures to a 512 px JPEG with metadata removed (`PROJECT_BRIEF.md:12, 178`) | Match (re-encoding untrusted images is the right defence). **Check:** keep SkiaSharp on the newest stable every month, because it parses untrusted files (NuGet Audit flags advisories, DN-03). On Docker, the `NoDependencies` native assets suit decode-and-resize only. Moving to v4 needs a pass over any text drawing |
| DN-87 | **QRCoder (an approved exception):** the newest release is **1.9.0 (19 Nov 2026)**; 1.8.1 came out on 13 Oct 2026. | S234 | Verified | QRCoder draws the authenticator QR codes on the club server (`PROJECT_BRIEF.md:12`) | n/a: low risk, since it only encodes text you supply. Update with the monthly check |

## PHP, MariaDB, Inno Setup, GSAP

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| DN-88 | **PHP 8.5:**<br>• Released **20 Nov 2025**; active support to **31 Dec 2027**; security fixes to **31 Dec 2029**.<br>• **PHP 8.6** was released **19 Nov 2026**.<br>• PHP 8.4's active support ends 31 Dec 2026. | S224 | Verified | PHP 8.5 or newer for the licence server, portal and contact form; 8.5.12 or newer advised (`Domain_Plan.md:132`) | Match. Plan the move to 8.6 before 8.5's active support ends (end of 2027) |
| DN-89 | **Inno Setup:**<br>• **7.1.1** was released **28 Oct 2026**; it "can still build 32-bit installers".<br>• The site says: "Using Inno Setup commercially? Please purchase a license", and "Commercial licenses include at least two years of updates". | S225 | Verified | Inno Setup **6.7.3** (`PROJECT_BRIEF.md:59`) | **Check:** read Inno Setup's licence terms to see whether a free app from a business that sells club-server licences counts as commercial use. Plan the move to 7.x with your own installer tests |
| DN-90 | **MariaDB:** "Community LTS binaries are released for 3 years after the GA date". The maintained releases are 12.3, 11.8, 11.4 and 10.11 ("Goodbye 10.6"). | S226 | Verified | Tests run on MySQL 8.4 and MariaDB 11.4 (Portal design §10) | Match. **Check** which version the cPanel host actually runs, and that it isn't 10.6 |
| DN-91 | **GSAP licence:** "GSAP is now 100% free for all users". | S227 | Verified | GSAP 3 with ScrollTrigger, served from the site at a pinned version (`PROJECT_BRIEF.md:58`) | Match: no licence concern |
