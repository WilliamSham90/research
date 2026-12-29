# Medical and Loft Health: research

Compulsory vaccination, doping and medicine clearance, quarantine and bird flu, routine treatments, and dosing.

**How to read this file:** the same as [bird-management.md](../Bird%20Management/bird-management.md#the-bird-research-for-bird-management).
- **IDs** are M-xx.
- **Sources** are listed in [../SOURCES.md](../../SOURCES.md).
- **Confidence:** Verified, Secondary or Not found.
- **Design check:** Match, Differs, Gap, Check or n/a.
- Accessed 30 November 2026.

> **Not veterinary advice.** These are what the sources say, collected for building the app. Doses and schedules belong to the fancier's vet. The app should record them, not prescribe them.

---

## 1. Compulsory vaccination (paramyxovirus, PMV-1)

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| M-01 | **England (law):** "An organiser of a show or race which takes place wholly or partly in England shall ensure that all racing pigeons entered … have been **vaccinated against paramyxovirus 1** in pigeons." Also, "Every person who owns or keeps racing pigeons shall **keep a record of every race or show**" they enter (Diseases of Poultry (England) Order 2003, art. 12; the heading reads "E+W+S"). An earlier Racing Pigeons (Vaccination) Order 1994 said the same; GOV.UK has a "how to spot and report" page for the disease. | S40; S41, S42 (snippets) | Verified (S40) | Treatment type "Paramyxovirus (PMV) Vaccination"; a `RaceEntries` row per bird per race (`DB_Design_v2.md:1185`) | Match (records). **Gap (server):** nothing checks vaccination at entry or basketing |
| M-02 | **Northern Ireland:**<br>• "Pigeons are required to be vaccinated **every 12 months**."<br>• Owners "must show proof at the start of the racing year that the correct vaccination has been administered within the last 12 months".<br>• Organisers must allow only vaccinated birds.<br>• Owners must keep a record of vaccinations and of every race or show. | S43 | Verified | `NextDueDate` makes a treatment recur (`DB_Design_v2.md`, `MedicationRecords`) | Match (recurring reminder); Gap (no "vaccinated within 12 months" check for races) |
| M-03 | **RPRA Vaccination Code of Practice:**<br>• Annual vaccination with an authorised vaccine.<br>• A vaccination certificate, **witnessed by two independent members or a vet**, who sign the front and after the last bird on the back.<br>• The certificate records the **make of vaccine and batch number**.<br>• The club keeps the original, other clubs a certified copy, for **2 years**.<br>• Members certify vaccination on the entry form; secretaries certify to the convoyer; the transporter's driver gets a certificate. | S01, S03 | Verified | `MedicationName` (product), **`BatchNumber`** (added for exactly this reason), `VeterinarianName` (`DB_Design_v2.md:359`) | Match (make and batch). **Gap:** no witness names, no printable certificate, no "vaccinated" declaration on a race entry |
| M-04 | **RPRA:** the VMD has approved **two** PMV vaccines, **Colombovac PMV** and **Nobilis Paramyxo P201**. "The use of any other vaccine will mean you will not be able to take part in inland or channel racing." | S05 | Verified (official page) | `MedicationName` is free text | Gap (small): suggest these two names for UK users; warn on another product |
| M-05 | **Colombovac PMV/Pox data sheet:** racing pigeons are vaccinated annually "from the early New Year **not less than 21 days before the beginning of the racing season**", from **6 weeks** of age, at 0.2 ml under the skin of the neck. | S45 | Secondary (snippet of the official data sheet) | Recurring treatments | Gap (small): a reminder 21 days before the first race, read from the race calendar |
| M-06 | **FCI:** "Pigeons can participate only with valid, updated veterinary vaccination. Vaccination proofs must be attached to the documentations of the pigeon-shipment" (§4.4). | S10 | Verified | — | Gap (same as M-01, for international races) |
| M-07 | **Belgium and Luxembourg:** PMV-1 vaccination is compulsory for racing pigeons. | S95 (Belgium), S46 (Luxembourg) | Secondary (snippets) | "required for racing in some countries" (`DB_Design_v2.md:359`) | Match |

## 2. Doping, medicines and clearance before a race

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| M-10 | **RPRA Appendix G:** strictly forbidden:<br>• anabolic steroids, beta agonists, corticosteroids, non-steroidal anti-inflammatories;<br>• opiates, analgesics, performance-enhancing stimulants, synthetic hormones;<br>• any performance-enhancing drug, and anything used to mask these.<br>For a product whose contents aren't stated, ask your pharmacist or vet for a written statement. The RPRA may sample "before, during or after the race, from the lofts or pigeons". | S01 | Verified | Treatment types include `Antibiotic` and `Other` (`DB_Design_v2.md:1185`) | n/a. A warning on banned classes would need a product database, so leave it out |
| M-11 | **Belgium:** a Royal Decree of 14 February 1995 lists banned performance-enhancing products. The **KBDB list is broader**: bronchodilators, narcotics, substances acting on the nervous system (**including caffeine**), growth stimulators and mucolytics. Refusing a sample counts as a doping offence. | S51 | Verified (peer-reviewed review) | — | n/a |
| M-12 | **No official withdrawal (clearance) times exist for pigeons:** "There are only a limited number of pharmacological studies performed on pigeons… [which] does not afford the definition of withdrawal time (i.e., the time before racing after…" a treatment). | S51 | Verified | Nothing | **Check:** don't show any fixed "clear to race" period as official. If added, let the fancier enter the date their vet gives. |
| M-13 | **Detection times in droppings:** boldenone up to **49 days**; prednisolone **2 days**; clenbuterol **1 day**. | S52, S53 | Secondary (abstracts) | — | n/a: shows why clearance varies so much |
| M-14 | **FCI:** "stimulation of pigeons with Dopings" is a heavy foul; the list "is published and modified by the Veterinary Commission of FCI" (§12.2d). The list itself wasn't found. *Beware: fci.be is the dog federation, not pigeons (rejected source X02).* | S10 | Verified (rule); Not found (list) | — | n/a |

## 3. Quarantine, bird flu and biosecurity

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| M-20 | **Quarantine new birds 14 days.** "Always quarantine new or returning birds for 14 days" (University of Minnesota). The AU says "isolating new stock for at least 14 days"; Queensland says at least 14 days, watched daily. | S54, S33, S47 | Verified (S54); Secondary (S33, S47) | Nothing | **Gap:** no isolation status or "in quarantine until" date on a bird or purchase |
| M-21 | **Birds back from a race:** the University of Minnesota gives **two possible approaches**. One is to "treat birds within a club or combine as a single loft", so race birds "can be put back into the loft right away". | S54 | Verified | — | n/a: a quarantine date is most needed for bought or borrowed birds |
| M-22 | **Bird flu, Great Britain** (page last updated 23 November 2026):<br>• In a disease control zone **and** in an Avian Influenza Prevention Zone (AIPZ), racing pigeons may fly from their home loft **for up to one hour, once a day, as a single loft**; lofts must not be left open.<br>• In an AIPZ only, birds of the same loft may be taken to a point outside any control zone for **training or an event**, and must return home "as soon as possible".<br>• Baskets, boxes and vehicles must be disinfected with a **Defra-approved disinfectant**.<br>• **Bird gatherings are not allowed in disease control zones**; in an AIPZ the gathering licence rules apply. | S44 | Verified | Races can be **Postponed** for weather (`Server_Racing_System.md:237`) | **Gap:** a race may be stopped or limited by disease-control rules. Add a reason such as "Disease control", and let officials note which licence applies. |
| M-23 | The RPRA passes on Defra's bird-gathering licence service (notifying APHA of a gathering under the general licence). | S08 | Secondary (snippet) | — | n/a |
| M-24 | **RPRA convoyer code:** a bird suspected of an infectious disease is removed and isolated at once. Birds that die in transit are recorded and double-bagged, then disposed of as APHA recommends (Appendix C). | S01 | Verified | — | n/a (transporter's duty) |
| M-25 | **Hygiene basics:** isolate the flock from other birds; clean and disinfect vehicles, equipment and clothing; limit visitors. | S54 | Verified | — | n/a |

## 4. Routine treatments and dosing

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| M-30 | **Canker (trichomoniasis) in pigeons:**<br>• carnidazole **10 mg per bird**, by mouth, once;<br>• metronidazole **60 mg/kg** by mouth;<br>• dimetridazole **15–60 mg per bird** by mouth for **5 days**.<br>Metronidazole and dimetridazole aren't approved for birds in the US, but a vet may use them off-label. | S50 | Verified (Merck Veterinary Manual) | `Dosage` free text, `AdministrationRoute`, `CourseDays` (`DB_Design_v2.md`, `MedicationRecords`) | Match: free text handles per-bird, per-kg and per-course doses |
| M-31 | **Dosing one bird vs the whole loft:** a loft-wide "¼ tablet" field method is "practical… but not as accurate as veterinary weight-based dosing". | S69 | Secondary (vet clinic snippet) | `PigeonId` empty = whole-loft treatment in the water; set = one bird | Match |
| M-32 | **Coccidiosis** (*Eimeria*) is common in pigeons; toltrazuril is the drug studied as the treatment. | S55 | Secondary (title and abstract) | Treatment type `Coccidiosis` | Match (type) |
| M-33 | **Worms:** time from swallowing eggs to the first eggs in droppings (the prepatent period) is **5–6 weeks for roundworms, 3–4 weeks for hairworms, about 2 weeks for tapeworms**. | S56 | Secondary (medicine maker) | Treatment type `Deworming` | n/a: useful if the app ever suggests when to re-test droppings |
| M-34 | **A yearly health calendar:** no vet body or federation publishes one. Fanciers' and suppliers' calendars differ (before pairing, before the season, during racing). | — | Not found (authoritative) | Treatment types: Deworming, Canker, Coccidiosis, Respiratory, PMV, Pox, Salmonella, External parasite, Vitamin, Antibiotic, Other (`DB_Design_v2.md:1185`) | Match (types). Keep the calendar the fancier's own, as now |

---

## What wasn't found
- The FCI's own doping list.
- Any official withdrawal or clearance period for pigeon medicines (M-12 says why).
- An authoritative yearly health calendar.
- The full text of the GOV.UK PMV page (only the search snippet was read).
