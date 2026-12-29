# PigeonRacers research

Research on pigeon-racing rules, calculations, bird care and federations, checked against the PigeonRacers design documents in `../docs/`. It's written so a person, or Claude Code, can check every claim against its source.

- **Researched:** 30 November 2026. Four more Software papers were researched on 21 Dec 2026 and closed on 22 Dec 2026; each says at its top how it was done.
- **How** (30 November 2026):
  - Tavily web search, map and extract: about 35 calls for the first round, and about 30 more for the Licensing API and Payments folders.
  - Five rule-book PDFs downloaded straight from the federations' own sites (RPRA, FCI ×2, KBDB ×2) when Tavily couldn't read them, then converted to text and read.
  - Every claim marked Verified was checked against the full page or PDF text, not a search snippet.
- **Scope:** the four areas asked for, plus server-side points and national, international and world races.
- **Not advice:** this isn't legal or veterinary advice. Rules change every year, so check again each season.

## Files

The research is in two groups: **Pigeon Racing** (the sport: its birds, rules, calculations and races) and **Software** (how the system is built and run). [SOURCES.md](SOURCES.md) beside this file serves both.

| Folder / file | What's in it | IDs |
|---|---|---|
| [SOURCES.md](SOURCES.md) | **Every URL used** by the research of 30 November 2026, with publisher, type and where it is cited, plus the sources rejected as wrong. The four papers of December 2026 list their own sources at their end; SOURCES.md says where | S01–S99, S100–S234, X01–X03 |

### Pigeon Racing

| Folder / file | What's in it | IDs |
|---|---|---|
| [Pigeon Racing/Bird Management/bird-management.md](Pigeon%20Racing/Bird%20Management/bird-management.md) | Ring and band formats, chip rings, Wright's inbreeding coefficient, breeding dates, loft statuses | B-01 – B-44 |
| [Pigeon Racing/Race Calculations/race-calculations.md](Pigeon%20Racing/Race%20Calculations/race-calculations.md) | Distance, velocity and rounding, clock variation, night neutralisation, race close, coefficients, averages, pools, ETS data | R-01 – R-55 |
| [Pigeon Racing/Medical and Health/medical-health.md](Pigeon%20Racing/Medical%20and%20Health/medical-health.md) | PMV-1 vaccination law and rules, doping and clearance, quarantine, bird flu, routine treatments | M-01 – M-34 |
| [Pigeon Racing/Federation Rules/federation-rules.md](Pigeon%20Racing/Federation%20Rules/federation-rules.md) | Loft positions, basketing and marking, results, objections, disqualification, liberation sites | F-01 – F-33 |
| [Pigeon Racing/National and International Races/races.md](Pigeon%20Racing/National%20and%20International%20Races/races.md) | FCI world events, international races (Barcelona and others), national races (UK, Belgium, USA), one-loft races | X-01 – X-32 |

### Software

| Folder / file | What's in it | IDs |
|---|---|---|
| [Software/Server Side/server-side.md](Software/Server%20Side/server-side.md) | Federation rule settings side by side, geodesy and datums, sunrise and sunset, official time, personal data, scale, NPO digitalisation | S-01 – S-62 |
| [Software/Licensing API/](Software/Licensing%20API/README.md) | How licence servers work, best practices (JWT, keys, rotation, API security), additional features | LA-01 – LA-58 |
| [Software/Payments Server and Website/](Software/Payments%20Server%20and%20Website/README.md) | Providers for a South African seller, security, tax and law, a user-friendly checkout, automations, additional features | PY-01 – PY-87 |
| [Software/System Links/](Software/System%20Links/README.md) | Linking servers that run the same software (the design's "Server links"): how it works, security, data exchange, privacy across borders, additional features | SL-01 – SL-89 |
| [Software/ASP.NET Best Practices/](Software/ASP.NET%20Best%20Practices/README.md) | The whole tech stack against Microsoft's current guidance: .NET 10/11, Blazor Hybrid and WebView2, components, EF Core with SQLite and SQL Server, the API, hosting, PHP, MariaDB, Inno Setup, GSAP | DN-01 – DN-99 |
| [Software/Licensing Portal and Downloads/licensing-portal-downloads.md](Software/Licensing%20Portal%20and%20Downloads/licensing-portal-downloads.md) | The licence server, the customer portal and the downloads site against current practice (OWASP ASVS 5, NIST 800-63B-4, The Update Framework): keys, accounts, renewals, signed feeds, headers and passwords; a ranked list for each site | LPD-01 – LPD-74 |
| [Software/Lists Cards and Forms/lists-cards-forms.md](Software/Lists%20Cards%20and%20Forms/lists-cards-forms.md) | Card view against list view, the switch between them, cards that stay usable, adding and editing in a popup, finding your way round, for older fanciers; the switch as built on 22 Dec 2026 and what else to check | UX-01 – UX-55 |
| [Software/Products Like This/products-like-this.md](Software/Products%20Like%20This/products-like-this.md) | Rival loft and pedigree programs and club and federation systems in December 2026: what they offer, what they cost and how their screens are organised; a ranked list for the app, the club server and the website. Four planned sections were not written | PL-01 – PL-45 |
| [Software/Running In Production/running-in-production.md](Software/Running%20In%20Production/running-in-production.md) | The club server as a program and under Docker Compose against Microsoft's and Docker's guidance: stopping, health addresses, time limits, headers, request limits, secrets, memory limits; a ranked list. Two planned sections were not written | RP-01 – RP-49 |

The last four rows are the papers of December 2026. They differ from the rest in three ways:
- **Sources:** each lists its own at its end, under its own ids (U.., plain numbers, W..). These are not the S-numbers of SOURCES.md, and W01 in one paper is not W01 in another.
- **Marks:** three of them write **Not confirmed** for what could not be opened or settled (Lists Cards and Forms keeps Not found). Two (Licensing Portal and Downloads, Running In Production) head a column "Today" for what the design or the code said on 21 Dec 2026.
- **Endings:** each closes with a ranked "What this means for PigeonRacers" (in Lists Cards and Forms, its two last sections), each item with a size (Small, Medium or Large) and the findings it rests on, then what was not confirmed. Their id ranges have gaps: a number left out was never used.

The review of the project itself is in [../Feedback and reviews/PROJECT_REVIEW.md](../Feedback%20and%20reviews/PROJECT_REVIEW.md).

The folders were grouped this way on 20 December 2026. Only the folders and the links between files changed: every file kept its name and its words.

## How each claim is marked

Every research file uses one table layout: **ID · Claim · Sources · Confidence · Your design says · Design check**.

**Confidence**

| Mark | Meaning |
|---|---|
| **Verified** | Read in full in a primary source: a rule book, law, government page or peer-reviewed text. Quotes are given where the wording matters. |
| **Secondary** | Only in secondary sources (press, blogs, results sites, makers), **or** only seen as a search snippet of an official page, **or** the primary source couldn't be read (a scanned PDF, a 404). |
| **Not found** | Searched for; no reliable source found. Nothing was filled in from memory. |

**Design check**

| Mark | Meaning |
|---|---|
| **Match** | The design already does what the source says. |
| **Differs** | The design does something different. |
| **Gap** | The design doesn't cover it. |
| **Check** | Worth a closer look before deciding. |
| **n/a** | For information only. |

"Your design says" cites the design document and line, e.g. `Server_Racing_System.md:448`, so it can be checked quickly.

## How to review

1. Pick a row, find its source IDs in [SOURCES.md](SOURCES.md) and open the URL.
2. For PDFs, the rule or section number is in the claim (e.g. "Rule 192", "§10.3", "Art. 81").
3. Rows marked **Secondary** are the ones to check first.

**Needs a person to check:**
- **B-20:** Wright's 1922 paper is a scanned image. The formula comes from three secondary sources that agree.
- **R-21:** the RPRA Secretary's Guide prints a clock variation of 28.31721069 s; exact arithmetic gives 28.3172534 s. The velocity is unchanged to 2 decimals.
- **AU:** the official 2025 race rules PDF returned 404. The 2012 edition, from a member club's site, was used and marked Secondary.
- **KBDB:** the national sport regulation used is the edition valid from 19 June 2020. Check kbdb.be for a newer one.
- **R-42:** the design says the RPRA uses a coefficient per 1,000. The RPRA rule book has no coefficient rule. The KBDB's per 100 **was** confirmed, in its 2026 bulletin.
- **Dutch quotes:** the KBDB quotes (R-04, R-12, R-42) are translated from Dutch.

**Sources rejected** (in SOURCES.md, "Rejected"):
- **X01:** a blog with a wrong velocity formula.
- **X02:** fci.be, which is the **dog** federation. The pigeon FCI is pigeonsfci.net.

## The main findings

1. **The federations disagree:**
   - **Rounding:** the RPRA allows none; the KBDB rounds to 4 decimals.
   - **Ties:** the FCI gives each of one fancier's same-second birds its own place; CRPU gives them the same place.
   - **Night:** a fixed window (FCI), sunrise/sunset (KBDB, AU, CRPU) or per-night darkness hours (NFC).
   - **Race close:** by time, minimum speed (RPRA, NFC) or day limits (KBDB).

   These need to be per-federation settings. See [server-side S-01](Software/Server%20Side/server-side.md).
2. **Where the rules are clear, the design is right:**
   - Distance on the ellipsoid, with an issued distance winning.
   - Full-precision velocity (matches RPRA "no rounding").
   - Proportional clock variation.
   - Night-clocked birds timed at the end of the night (FCI).
3. **Specific gaps:**
   - Average velocity isn't defined (RPRA: Σ distance ÷ Σ time, never the mean).
   - The FCI coefficient caps birds basketed at 5,000.
   - No penalty for a clock running more than 4–5 s/hour off.
   - Basketing your own birds isn't addressed. Self-approval of entries is allowed and marked **Self**, by decision.
   - UK coordinates may be on the OSGB36 datum, not WGS-84.
4. **Health:**
   - PMV-1 vaccination is required by law for races in England (art. 12) and Northern Ireland.
   - The RPRA certificate needs the vaccine's make and batch number (the design has both) plus two witnesses (the design hasn't).
   - **No official medicine withdrawal times exist for pigeons.**
5. **ETS:** the RPRA requires the **UNIVES 1.7** protocol. No public file format exists for any clock maker, so the design's "wait for sample files" approach is right.
