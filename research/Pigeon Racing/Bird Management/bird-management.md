# The Bird: research for bird management

Ring and band formats, electronic (chip) rings, pedigree and inbreeding, breeding dates, and the loft's inventory.

**How to read this file**
- Each claim has an ID (B-xx), its source IDs (listed with URLs in [../SOURCES.md](../../SOURCES.md)), a confidence level, and a comparison with your current design.
- **Confidence:**
  - **Verified:** read in full in a primary source (rulebook, law, government or peer-reviewed text).
  - **Secondary:** seen only in secondary sources, or only as a search snippet of a primary source.
  - **Not found:** searched for, with no reliable source found.
- **Design check:**
  - **Match:** the design already does this.
  - **Differs:** the design does something else.
  - **Gap:** the design doesn't cover it.
  - **Check:** worth a closer look.
  - **n/a:** for information only.
- "Design" means the documents in `docs/`, cited by file and line.
- Accessed 30 November 2026.

---

## 1. Ring and band formats

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| B-01 | **UK (RPRA):** a life ring reads country, two-digit year, series letter(s), serial number, for example `GB22T12345`. | S04 | Verified | Normalised to one form, e.g. `GB26N12345` → `GB-26-N12345` (`PigeonRacers_DB_Design_v2.md:296`) | Match |
| B-02 | RPRA rings with the serial letters **`SR`** may only be shown, never raced (Rule 97). | S01 | Verified | Nothing about `SR` rings | Gap (small): warn when an `SR` ring is entered in a race |
| B-03 | Every bird must carry at least one intact RPRA life ring, a ring from a recognised union, or a foreign ring with proof of ownership. **A bird with two life rings:** both from the same year, registered to the same loft, from the country of origin (Rule 96). | S01 | Verified | One `RingNumber` per bird | Gap (small): no second life ring |
| B-04 | RPRA destroys ring-ownership records once rings are 10 years old. Owners must **re-register a 10-year-old bird's ring before 30 June** that year, or it can't compete (Rule 101). | S01 | Verified | Nothing | Gap (small): a reminder for birds turning 10 |
| B-05 | **Transfers:** the old owner signs a transfer form or agrees an electronic transfer, then has **7 days to object** (Rule 102). A bird wins nothing unless its ring has been **registered to the owner for 14 days** before the race (Rule 103). | S01 | Verified | The handover popup creates a file and a certificate for the new owner (`PigeonRacers_DB_Design_v2.md:243-255`) | Gap: the server could warn when an entered bird was transferred under 14 days ago |
| B-06 | **USA (AU):** `AU 2003 AVI 3234534` = union, year banded, **club code** (letters), serial. Bands are also written with a two-digit year (`AU 99 ABC 1234`). | S30 | Secondary: the official page was seen only as a search snippet, and returned 404 when fetched | Normaliser example `au 2024 12345` → `AU-2024-12345` (`DB_Design_v2.md:296`) | Match. The rule handles club letters (`AU-2003-AVI3234534`), but the design's own example leaves the club code out, so update the example. |
| B-07 | **Netherlands (NPO):** `NL` + year + a 7-digit number, e.g. `NL 2021-1234567`. | S25 (read in part), S27 | Secondary | Covered by the general rule | Match |
| B-08 | **Belgium:** the same ring appears as **`BELG:19/3119219`** on older results and as **`BE 22-6034008`** / `BE24-1234567` on newer ones. | S97, S96 | Secondary | The normaliser keeps the letters, so `BELG-19-3119219` and `BE-19-3119219` would count as **two different rings** | **Check:** treat `BELG` and `BE` as the same country code when comparing rings |
| B-09 | **AU:** electronic clocks accept only the first **4 characters** of a vanity band; phone numbers aren't part of the band number. | S31 (2012 edition) | Secondary | Nothing | n/a (only if AU vanity bands are supported) |
| B-10 | Only pigeons with an **official FCI ring** may take part in FCI competitions such as World Best Pigeon. | S11, S12 | Verified (S11) | Nothing | n/a |
| B-11 | One-loft races may show a second race number beside the life ring, e.g. `GB-2026-N09601 (GB-2026-F1121-01)`. | S98 | Secondary | Nothing | n/a (one-loft races only) |

### Electronic (chip) rings

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| B-12 | Electronic rings must be **paired with the bird's ring number at least 7 days before the ETS is used**. Pairing on marking night is allowed only to replace a faulty or lost chip (RPRA Rule 235a). | S01 | Verified | `Pigeons.ETSChipNumber`, no date (`DB_Design_v2.md:313`) | Gap: no "paired on" date, so the 7-day rule can't be checked |
| B-13 | If a chip shows **another member's loft details**, proof of ownership is needed before it is paired again (Rule 235b). | S01 | Verified | One chip on one live bird (partial unique, `DB_Design_v2.md:276`) | Match (same idea) |
| B-14 | **Leading zeroes added by ETS systems are acceptable** (Rule 235c). | S01 | Verified | The normaliser doesn't mention leading zeroes | **Check:** a ring from an ETS file (`N009601`) and one typed by hand (`N9601`) should match |
| B-15 | After each pairing, a list is printed in duplicate and signed by an official and the member; the data is backed up (Rule 236). | S01 | Verified | The server stores no chip numbers, by decision (Q15, `Server_Racing_System.md:19`) | n/a: the clock system's printout stays the official record |
| B-16 | At basketing, officials check that the **life ring on the leg matches the ring the ETS shows** when the chip is read (RPRA Rule 239; FCI §6.2, where a second official checks the match). | S01, S10 | Verified | Basketing is a tick per bird (`Server_Racing_System.md:404`) | Match: the tick stands for that check |
| B-17 | The FCI publishes a list of approved ETS systems and chip rings. Benzing's Pro² chip ring is "fully approved by the FCI", and its chip ID prefix changed from `DA` to `DB`. | S12, S84 | Secondary | Clock catalogue (`ClockModels`) | n/a |

## 2. Pedigree and inbreeding (Wright's coefficient)

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| B-20 | **Wright's coefficient of inbreeding:** F<sub>X</sub> = Σ (½)<sup>n₁+n₂+1</sup> × (1 + F<sub>A</sub>), summed over **every** line linking sire and dam through a common ancestor A.<br>• n₁ = generations from the sire to A.<br>• n₂ = generations from the dam to A.<br>• F<sub>A</sub> = A's own coefficient. | S61 (original), S62, S63 | Secondary: the original paper is a scanned image, so a person should check it against the formula; three secondary sources agree | **No COI anywhere in the design** | **Gap** |
| B-21 | Each line goes "from the sire to a common ancestor and thence forward to the dam, **passing through no individual more than once**. The same ancestors may of course be involved in more than one line" (Wright 1921, as quoted). Counting **only the shortest line** to each ancestor gives a **too-low** figure. | S62, S64 | Secondary | — | Build note: enumerate every path, not shortest paths |
| B-22 | Done by hand it's practical to about 5 generations. Past about 10, it needs an efficient algorithm. | S62 | Secondary | Pedigree up through `SireId`/`DamId` is a query (`DB_Design_v2.md:319`) | Match: the links COI needs are already there, with a loop check (`:332`) |
| B-23 | **Worked check:**<br>• Half-siblings (one shared parent, F = 0): n₁ = n₂ = 1, so F = (½)³ = **0.125**.<br>• Full siblings (two shared parents): 2 × 0.125 = **0.25**. | Arithmetic from B-20; S63 gives the half-sibling example | Secondary | — | Use as unit-test cases |

**Not from a source; a suggestion for the design.** The usual "pairing compatibility" figure is the COI the pair's young would have. Showing it when choosing a pair in the Breeding System would use B-20 directly. Ancestors missing from the records count as unrelated, so the figure is a minimum; say how many generations were used.

## 3. Breeding and pairing dates

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| B-30 | Eggs are laid **8–12 days after mating**. A clutch is normally 1–2 eggs (up to 4), and they **hatch after 16–21 days** of incubation. | S57 | Secondary (snippet of a scientific compendium) | `ExpectedHatchDate = LaidDate + 18 days`, per egg (`DB_Design_v2.md:424`) | Match: 18 is inside the range |
| B-31 | The second egg follows the first by roughly **40–48 hours**, and steady sitting usually starts once the second egg is laid. If the first egg is sat on at once, it hatches **36–48 hours** earlier. | S65, S66; no primary source found | Secondary | Each egg counts 18 days from its own laid date; one reminder per clutch on the earliest hatch (`DB_Design_v2.md:765`) | **Check:** the first egg's date may come a day or two early. Consider counting from the second egg, or showing a range. |
| B-32 | Squabs are **weaned or leave the nest at about 26–30 days**. Two 2025 pigeon studies used **28 days** as the weaning age. A general encyclopedia gives 22–28 days for racing youngsters. | S59, S58, S60, S68 | Verified (S58); Secondary (S59, S60, S68) | No weaning date or reminder | **Gap (small):** a `WeanedDate`, or a reminder at hatch + 25–28 days |
| B-33 | Life rings go on at roughly **5–10 days old**; fanciers commonly say 5–7. No federation rule naming an age was found. | S67; no rulebook | Secondary | "fitted at 5–10 days old" (`DB_Design_v2.md:17`) | Match |
| B-34 | **Pairing compatibility logs:** no federation or scientific standard found for what a pairing log must hold. | — | Not found | `Pairs` table with season, nest box and rounds | n/a: see the COI suggestion above |

## 4. Loft inventory and status

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| B-40 | **Strays (RPRA):**<br>• If the finder is a member, the owner **must** communicate with them (Rule 111).<br>• If the owner can't be traced, or is suspended for not replying, the ring can be **transferred to the finder** (Rules 115, 119). | S01 | Verified | Status `Lost`; a stray-recovery page on the website (`PigeonRacers_Website_Pigeon_Recovery.md`) | Match (partly) |
| B-41 | A club must keep, for **at least two years**, every raced bird's full ring number, colour, sex and owner (Rule 120). | S01 | Verified | Official records are never deleted on the server (`PROJECT_BRIEF.md:140`) | Match (goes further) |
| B-42 | **England, Wales and Scotland:** "Every person who owns or keeps racing pigeons shall keep a record of every race or show for which he enters his pigeons" (art. 12(2)). Northern Ireland says the same. | S40, S43 | Verified | A `RaceEntries` row per bird per race | Match |
| B-43 | **FCI:** "One pigeon can [be] raced by only one owner in the same year" (§4.5). | S10 | Verified | Nothing | Gap (small, server): warn when a bird changes owner mid-season |
| B-44 | No federation defines a standard list of **loft statuses** (racer, stock or breeder, lost, transferred, deceased). | — | Not found | `Active / Deceased / Sold / Transferred / Lost / Retired / PedigreeOnly / StandIn` (`DB_Design_v2.md:309`). No **stock (breeder) vs racer** distinction; breeding value is recorded separately in `BreederEvaluations` (`DB_Design_v2.md:664`). | **Gap:** your list asks for "active racer" vs "stock/breeder"; the design has one `Active` |

---

## What wasn't found
- A machine-readable copy of Wright (1922); a person should check B-20 against the original.
- Any federation rule on ringing age, weaning age or pairing logs.
- The full NPO ring rule text: only part of the page was read.
