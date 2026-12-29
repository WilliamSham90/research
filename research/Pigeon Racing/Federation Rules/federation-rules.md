# Federation and Compliance: research

Loft positions, basketing and marking, duplicate entries, results, objections and disqualification, liberation sites and records.

**How to read this file:** the same as [bird-management.md](../Bird%20Management/bird-management.md#the-bird-research-for-bird-management).
- **IDs** are F-xx.
- **Sources** are listed in [../SOURCES.md](../../SOURCES.md).
- **Confidence:** Verified, Secondary or Not found.
- **Design check:** Match, Differs, Gap, Check or n/a.
- Accessed 30 November 2026.

**Federations covered:**
- **RPRA**, UK: the 2026 rule book (S01), read in full.
- **FCI**, international: race rules (S10).
- **KBDB**, Belgium: national sport regulation, 2020 edition (S20).
- **AU**, USA: the 2012 rules copy (S31); the 2025 file returned 404.
- **CRPU**, Canada: race rules (S35).

---

## 1. Registering a loft's position

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| F-01 | **RPRA:**<br>• **Three accepted methods:** an Ordnance Survey map pin-prick, a Google Earth print, or a DEFRA Magic Map print. "Prints from any other websites … are not acceptable."<br>• The pin-prick is circled on the back of the map, dated and signed by the club secretary, with a second official signing when it's the secretary's own loft.<br>• Google Earth positions can't be used until **RPRA HQ has converted them to Ordnance Survey**.<br>(Rule 187, Appendix J, Secretary's Guide; the RPRA's "Distances and Loft Locations" page describes the same methods) | S01, S03, S06 | Verified (S01, S03) | A loft is **verified** by an official of the club or federation, with who and when recorded; verified coordinates can't be changed (`ClubServer_DB_Design.md:348-354`) | Match (who and when). **Gap:** no record of *how* (OS map, Google Earth, Magic Map, surveyor) or of the RPRA's converted figures; see R-08 on datums |
| F-02 | **RPRA:** members applying for distances themselves need their loft position **countersigned by the club chairman or secretary** (Rule 187). In newly built-up areas, a surveyor or planning officer may give a 6-digit easting and northing grid reference. | S01, S03 | Verified | Verification by an official | Match |
| F-03 | **KBDB:**<br>• Coordinates are those of the **loft entrance**, given to **tenths of a second**, set by a **sworn land surveyor**, a KBDB-recognised body or a KBDB official.<br>• New members include a copy with their first loft list.<br>• **Several entrances:** the one closest to the release point counts.<br>• **Several lofts in one building:** the loft closest to the release point counts.<br>• In a dispute, whoever was wrong pays the cost of checking.<br>(Art. 80) | S20 | Verified (2020 edition) | One position per loft | Match (one position). Gap (small): a note of which entrance and who measured |
| F-04 | **AU:**<br>• Surveyor or **WAAS GPS** measurements are taken by a **two-member committee, neither flying from that loft**.<br>• Taken **at the trapping pad** (electronic clocks) or as close to the trap as possible.<br>• A **new survey** is needed if the loft moves **30 feet** or more.<br>• Surveyor, Bowen and GPS measurements are never mixed within a club or race.<br>(6.01–6.06) | S31 | Secondary (2012 edition) | — | n/a: the verifying official stands for the committee |
| F-05 | **CRPU:** WAAS GPS in degrees, minutes and seconds to 0.1″; **two members present**; re-measured if the loft moves 30 feet; measured **from the midpoint of the loft or lofts** (Rule 54). | S35 | Verified | — | n/a. Note that the federations measure different points: the **entrance** (KBDB), the **trap pad** (AU) or the **midpoint** (CRPU) |
| F-06 | **FCI:**<br>• A new loft must be reported **at least 2 months before the first race**, so the organiser can check it and measure the distance.<br>• Lofts of the same owner must be **within 100 metres** of each other.<br>(§4.6) | S10 | Verified | Entry needs a verified loft (`PROJECT_BRIEF.md:195`) | Gap (small): a "registered on" date, to warn when a loft is newer than the federation's notice period |

## 2. Basketing (marking) and entries

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| F-10 | **No one marks, clocks or checks their own birds:**<br>• **RPRA:** "NO MEMBER SHALL BE ALLOWED TO MARK OR RACE RING HIS/HER OWN BIRDS OR TAKE ANY ACTIVE PART IN THE PROCEDURE" (Rule 188), and the same at ETS entry and arrival (Rule 239).<br>• **FCI:** no one takes part in the clock work, ringing, basketing or clock-opening of their own pigeons (§3.6).<br>• **CRPU:** the same (Rules 55, 61). | S01, S10, S35 | Verified | Officials tick birds in at basketing (`Server_Racing_System.md:404`). **By the owner's decision (Q12)**, an official may pay and approve **their own entry**, marked **Self** wherever it shows (`Server_Racing_System.md:16, 316`). Basketing their own birds isn't mentioned. | **Check:** basketing is the step the rules name. Extend the **Self** mark to basketing ticks, or need a second official there |
| F-11 | **RPRA entry form must show:** written in ink; full ring numbers; inside and outside rubber numbers; fancier's name; club; date; race point; sex; signature. Double rubbers must have **different serial numbers**, and counterfoils are **sealed in envelopes** (Rule 188). | S01 | Verified | The printed basket list has spaces for signatures (`Server_Racing_System.md:406`) | Match (partly): add sex and race point if the print stands in for the entry form |
| F-12 | **Name-and-address ring or wing stamp (RPRA):** every bird raced or trained carries a ring, or a stamp on **at least three flights**, showing the owner's name and address or a phone number; otherwise "will not be accepted for racing" (Rule 121). | S01 | Verified | Nothing | Gap (small): a tick at basketing, or a loft-level setting |
| F-13 | **FCI basketing:** officials read the ring, fit the control ring and record it. With ETS, they set the time from a radio or GPS clock and read the chip, and a **second official confirms the ring matches the display**. Only birds entered for that race go in the basket (§6.2). | S10 | Verified | Tick per bird; only approved entries can be ticked | Match |
| F-14 | **Basket space:**<br>• **RPRA** sets a minimum floor area per bird by nights in the basket: **44 sq in** for 0–1 night, **52 sq in** for 2 nights, more beyond (Rule 127b).<br>• **FCI:** baskets at least **24 cm high**, **280 cm²** per bird up to 24 hours, **350 cm²** beyond (§5.2). | S01, S10 | Verified (the "over 2 nights" RPRA figure didn't come through in the text) | Basket numbers given as birds are ticked (`Server_Racing_System.md:924`) | Gap (small): a basket capacity, so the list stops at the legal number |
| F-15 | **Duplicate entries:**<br>• **RPRA:** where birds are entered through more than one organisation, only the times and velocities from **the secretary where the clock was set** count (Rule 190).<br>• **FCI:** "Only at the same time, from the same place released pigeons must be on the Collective race list" (§3). | S01, S10 | Verified | "The same ring can't be entered twice in one race, even through two clubs" (`PROJECT_BRIEF.md:141`) | Match |
| F-16 | **Fees first (RPRA):** no birds are accepted unless the member's fees and subscriptions are fully paid (Rule 161a). | S01 | Verified | Unpaid entries become "Not approved – unpaid" (`Server_Racing_System.md:231, 331`) | Match |
| F-17 | **Minimum size of an official race:**<br>• **AU:** 5 members with surveyed lofts at 3 separate locations (4.01).<br>• **FCI World Best Pigeon:** at least 20 fanciers and 150 birds. | S31, S11 | Secondary (AU); Verified (FCI) | — | n/a: rules data for standings |

## 3. Results, weather, objections and disqualification

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| F-20 | **RPRA results:**<br>• Posted indelibly at headquarters, or given or posted to every member.<br>• Must show the **full ring details** of birds winning prizes, pools or trophies, with **actual flying times and velocities**.<br>• **Open races and specialist clubs** must also show the actual flying distances.<br>(Rule 189) | S01 | Verified | Results list: position, owner, club, ring, bird, colour/sex/strain, **distance**, clock time, Var, velocity, status (`Server_Racing_System.md:455-473`) | Match |
| F-21 | **FCI race list:**<br>• Organiser, **place, date and time of release**.<br>• **Weather during the race**.<br>• Statistics on participants, and placings and speed in m/min (§5.6).<br>A separate data report records clock starts and openings, participants, birds, teams, clock data and calibration (§5.5). | S10 | Verified | Liberation records time, liberator, and weather at the station (wind, cloud, rain) (`Server_Racing_System.md:408-413`) | Match (partly): FCI asks for weather **during** the race, not only at release |
| F-22 | **Objections, FCI:** an objection may be made **orally before the result sheet is signed**, then **in writing within 10 days** of the list being published, to the sport commission (§11). | S10 | Verified | Corrections need a reason, make a new version and stay provisional until published again (`Server_Racing_System.md:475-477`). The EULA says disputes "are decided by your club or federation under its own rules" (`PigeonRacers_EULA.md:116`). | **Gap (small):** no objection window or "under objection" state on a result to support that |
| F-23 | **Disputes, RPRA:**<br>• A member's grievance goes to the club **in writing within 28 days**, and the meeting needs **7 days' notice** (Rule 168).<br>• Disciplinary meetings follow the same 28-day and 7-day rule (Rule 169).<br>• Appeals go to the **Region within 21 days** (Rule 82), then to Council (Rule 83).<br>• **Prize and pool money is withheld** while an appeal is pending. | S01, S03 | Verified | Audit log; result versions | Gap (same as F-22) and R-46 (withheld pool money) |
| F-24 | **FCI disqualification:**<br>• **Without a sporting penalty, for faults:** clock failure during the race, a broken paper band, unreadable race rings, a faulty or unreadable record sheet, an unsigned correction, lost race documents.<br>• **Heavy fouls:** a clock altered to give false times, racing birds from an unregistered loft, false data, doping.<br>(§12) | S10 | Verified | Status `Disqualified`, with the official's reason (`Server_Racing_System.md:469, 476`) | Match. A pick-list of these reasons would help |
| F-25 | **Keeping records:**<br>• **RPRA:** no organisation may destroy books, maps, results, dials, ring lists, distance sheets or other important documents without the members' permission at an AGM (Rule 177).<br>• Clubs keep race records for at least 2 years (Rule 120).<br>• Vaccination certificates are kept 2 years (Code). | S01 | Verified | Official records are never deleted; temporal history (`PROJECT_BRIEF.md:140`) | Match |

## 4. Liberation sites and race programmes

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| F-30 | **RPRA:**<br>• Liberations only from **RPRA-approved liberation sites** (Appendix C, item 21).<br>• Race programmes go to the RPRA **before 1 March** (Rule 129a), or before 1 April for one-loft races (Rule 129b).<br>• Changes go to Racing Support **by 10:00 on the Friday**; a site changed on the day is reported as soon as possible. | S01, S03 | Verified | Stations (release points) with coordinates; a Google map on a station's form (`PROJECT_BRIEF.md`, change log 14 Nov) | Gap (small): mark a station as federation-approved, with its site code |
| F-31 | **RPRA** distance requests use the **liberation-site code** and **loft number**, e.g. `4021,EM2345`, one per line. | S03 | Verified | A federation-issued distance per loft and station (`LoftStationDistances`, `Server_Racing_System.md:756`) | Match. Storing the RPRA site code and loft number would let a club paste RPRA's reply straight in |
| F-32 | **FCI:** "As every 100 km far is a race, as many hours must be given to rest for pigeons at the place of release" (§7.4, quoted as written). | S10 | Verified (the wording is unclear) | — | n/a |
| F-33 | **RPRA convoyers:**<br>• Need a licence for the current year.<br>• Carry an **animal transport certificate for journeys over 50 km**.<br>• Inspect the birds at each stop, at least **every 8 hours**.<br>• Fit fire equipment when carrying over **500 birds**.<br>(Appendix C) | S01 | Verified | — | n/a (transport) |

---

## What wasn't found
- The current AU rules (the 2025 PDF returned 404).
- The RPRA basket-space figure for more than 2 nights, which didn't come through when the PDF was converted to text.
- A newer KBDB regulation than the 2020 edition; check kbdb.be before relying on S20.
