# Server Side: research

What the club server needs to get right, based on the rules and sources in the other files: federation rule settings, geodesy, sunrise and sunset, official time, personal data, scale, and where federations are heading.

**How to read this file:** the same as [bird-management.md](../../Pigeon%20Racing/Bird%20Management/bird-management.md#the-bird-research-for-bird-management).
- **IDs** are S-xx. Don't confuse them with the source IDs; sources are always in **[S..]** brackets.
- **Sources** are listed in [../SOURCES.md](../../SOURCES.md).
- **Confidence:** Verified, Secondary or Not found.
- **Design check:** Match, Differs, Gap, Check or n/a.
- Accessed 30 November 2026.

**Also in this folder:**
- [Licensing API/](../Licensing%20API/README.md): how licence servers work, best practices and additional features (LA-xx).
- [Payments Server and Website/](../Payments%20Server%20and%20Website/README.md): providers, security, tax and law, a user-friendly checkout, automations and additional features (PY-xx).

---

## 1. Federation rules as settings

The server design already copies each club's rules onto a race (`Races.RulesJson`, `ClubServer_DB_Design.md:451`) and leaves "other federation rule keys" as an open decision (`PROJECT_BRIEF.md:480`; `ClubServer_DB_Design.md:2311`). The research gives the values for those keys:

| Setting | RPRA (UK) | FCI | KBDB (Belgium) | AU (USA) | CRPU (Canada) | Evidence |
|---|---|---|---|---|---|---|
| Unit shown | yd/min, **≥ 2 decimals** | m/min, **2 decimals** | m/min, **4 decimals** | yd/min | m/min, **3 decimals** | R-10, R-13, R-12, R-15, R-14 |
| Rounding before ranking | **None anywhere** | Not stated | Time to **0.1 s**; speed to **4 decimals** | Not stated | Not stated | R-10, R-12 |
| Distance rounding | Not stated (issued by the RPRA) | Metres | **Whole metres** | Not stated | Not stated | R-01, R-03, R-04 |
| Same-second ties | Not stated | Same fancier: **ETS order, unique coefficient** | Not stated | Not stated | **Same speed, same place** | R-13, R-14 |
| Night | Hours of darkness per race (NFC publishes **each night**) | **Fixed** neutral period; birds clocked in it get **its end time** | Flying day = **sunrise − 30 min to sunset + 60 min** | **Sunset + 30 to sunrise − 30**; before midnight → start time | Same as AU | R-26–R-29 |
| Race close | **Minimum velocity** or a fixed hour | Not stated | **4 or 6 flying days** | Set by the organisation | Club decides | R-31 |
| Clock rate penalty | Over **5 s/h**: fast = correct, slow = double | Not stated | Not read | Over **5 s/h** penalised | Over **4 s/h** | R-22 |
| Coefficient | **None in the rule book** | **× 1000 ÷ basketed (max 5,000), 3 decimals** | **× 100 ÷ participating, 4 decimals** (1st + 2nd nominated) | — | — | R-41, R-42, R-49 |
| Average | **Σ distance ÷ Σ time** | — | — | Every average race must be clocked | — | R-40 |

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| S-01 | The rules in the table differ enough that ranking can change between them; e.g. two birds equal to 4 decimals tie under the KBDB but not under the RPRA. | S01, S10, S20, S35 | Verified | Rules copied per race; ranking at full precision only | **Gap:** add keys for rounding, ties, night method, close method and coefficient cap; keep "full precision" as the RPRA default |

## 2. Geodesy

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| S-10 | Every federation found uses an **ellipsoid**: RPRA "Ellipsoidal System", FCI "WGS-84 … Gauss method", CRPU "WGS84 formula". | S01, S10, S35 | Verified | Vincenty on WGS-84 (`Server_Racing_System.md:434-438`) | Match |
| S-11 | **Karney (2013)** is accurate to under 15 nm and doesn't fail where Vincenty can (nearly antipodal points). | S71, S72 | Verified (S71) | Vincenty, with Karney named | Match: cap Vincenty's loop and report "no distance" instead of hanging |
| S-12 | **UK datum:** OS grid references are on **OSGB36** (Airy 1830); the RPRA converts loft positions to OS. A Helmert transform to WGS-84 is good to **about 3 m**, OSTN15 better. The datums differ by roughly **100 m**. | S49, S70, S01 | Verified (3 m); Secondary (100 m) | Coordinates treated as WGS-84 | **Check:** record which datum a loft's coordinates are in, or for RPRA clubs use RPRA-issued distances only |
| S-13 | **What point is measured:** the loft **entrance** (KBDB), the **trap pad** (AU) or the **midpoint** (CRPU); with several entrances or lofts, the one **closest to the release point** (KBDB, AU). | S20, S31, S35 | Verified (KBDB, CRPU); Secondary (AU) | One position per loft | n/a: a note on the loft is enough |

## 3. Sunrise and sunset (for night rules)

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| S-20 | The KBDB, AU and CRPU night rules depend on **local sunrise and sunset**, so the server must work these out per place and per day. The AU lets a spread-out organisation use **one central point**. | S20, S31, S35 | Verified (KBDB, CRPU) | Officials type night hours per race | **Gap:** a sunrise/sunset method |
| S-21 | The public **NOAA** sunrise/sunset method (from Jean Meeus) is accurate to about **1–2 minutes** between 0° and 60° latitude, and worse further north. | S73 | Secondary | — | n/a: a few dozen lines of first-party C#, so no package is needed, which fits the "first-party only" rule. Show the computed times to the official to confirm. |

## 4. Official time and clock data

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| S-30 | **RPRA:**<br>• Master time is Greenwich time from the BBC pips or "TIM" (Rule 210).<br>• ETS masters are synced by **GPS or radio time with printed evidence**, and manual setting is banned (Rule 238).<br>• Reports must be printed **from the ETS printer**, not a PC (Rule 239).<br>• "Times retrieved from the cloud" are not permitted (February 2026 minutes). | S01, S07 | Verified (S01); Secondary (S07) | Arrival CSV import plus typed times; the server keeps its own receive time (`Server_Racing_System.md:420-433`) | **Check:** for RPRA clubs the server result must match the signed strike report. Store the master's sync method and time. |
| S-31 | **ETS data:** the RPRA requires the **UNIVES 1.7** protocol (Rule 242). No public specification of it, or of any maker's export file, was found. | S01, S36, S80 | Verified (rule); Not found (spec) | No maker formats until sample files arrive | Match |
| S-32 | **Offline times:** the server design keeps the device's own monotonic timer, so Windows correcting its clock can't skew arrival times. | — (design) | — | `PROJECT_BRIEF.md:196` | n/a: good practice, nothing in the sources against it |

## 5. Personal data

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| S-40 | **UK GDPR:** personal data includes anything that identifies a person "directly or indirectly, in particular by reference to an identifier such as a name, an identification number, **location data**…". A loft's exact position is personal data. | S48 | Verified | Loft location is personal and left out of exports by default; linked servers get only a 0.1° area (`PROJECT_BRIEF.md:171, 198`) | Match (strong) |
| S-41 | The **RPRA no longer produces a ring list** "under the General Data Protection Regulation 2018". Its data-protection statement: members' details may go to other RPRA members, **not to third parties except for stray reports**, and members can opt out (Appendix L). | S02, S01 | Verified | Boards are opt-in; public pages show names as the club sets (`Server_Racing_System.md:460`) | Match |
| S-42 | The RPRA offers an online **"Verify a Ring Number"** check (ring → loft number). | S38 | Secondary (snippet) | Stray recovery on the website | n/a: could be linked from a found-bird page |

## 6. Scale

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| S-50 | **One release can be very large:**<br>• International Barcelona 2026: **16,278** birds basketed.<br>• A KBDB national from Vierzon: **5,780** birds. | S92, S99 | Secondary | Tested at 5,000 birds × 200 races; ranking 11 sheets in 0.3–0.5 s (`PROJECT_BRIEF.md:201-205`) | **Check:** add one 20,000-bird race to the capacity test |

## 7. Where federations are heading

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| S-60 | **NPO (Netherlands)** is designing a **digital flow from racing-pigeon registration and basketing checks to arrival data, results and championships**, sharing data "securely between systems" to cut repeated manual entry. The board has agreed the direction, but parts "still need to be developed, tested and evaluated" before introduction. | S26 | Verified | Arrival file, linked servers, results versions | n/a: **watch for an NPO data standard**; it may become the first public format to support |
| S-61 | **AU** results feed a **national database** (Ace Pigeon, Champion Loft and other awards); race secretaries use the AU's WinSpeed program. | S37, S31 | Secondary | Standings per server | n/a: an AU export would be needed for US clubs |
| S-62 | **FCI World Best Pigeon** results are submitted by each federation, by a deadline (5 January 2027). | S11 | Verified | Standings | n/a: a standings export in the FCI's layout would help federations |

---

## What wasn't found
- Any public ETS or UNIVES data specification.
- An NPO data standard (it's still being designed).
- Official sunrise/sunset tables used by the KBDB or AU, and whether they use a central point or each loft.
