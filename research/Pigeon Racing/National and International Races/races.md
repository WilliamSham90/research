# National, International and World Races: research

The main races and competitions, who runs them, and what they mean for the app.

**How to read this file:** the same as [bird-management.md](../Bird%20Management/bird-management.md#the-bird-research-for-bird-management).
- **IDs** are X-xx.
- **Sources** are listed in [../SOURCES.md](../../SOURCES.md).
- Accessed 30 November 2026.

**Scope:**
- Organisers' own pages come first.
- Press figures (entries, winners) are marked Secondary.
- Future dates are only listed where the organiser itself publishes them. Check them again before using them in the app.

---

## 1. World level: the FCI

| ID | Claim | Sources | Confidence |
|---|---|---|---|
| X-01 | The **Fédération Colombophile Internationale (FCI)** runs the world events: the Racing Pigeon Olympiad, World Best Pigeon, World Championship, Grand Prix, European Championship, World Cup and Intercontinental Cup. Its site is **pigeonsfci.net**; fci.be is the dog federation. | S14, X02 | Verified |
| X-02 | In 2022 the FCI had **68 member national federations**, with 11 more applying. | S51 | Verified (as of 2022) |
| X-03 | The **40th FCI Racing Pigeon Olympiad** will be at the Parquexpo Exhibition Centre, **Aveiro, Portugal, 21–23 January 2028**. | S13 | Verified |
| X-04 | **World Best Pigeon 2026:**<br>• Categories: Speed, Middle distance, Long distance, Youngster, Yearling, All-round, Marathon, Super Marathon and FCI Grand Prix.<br>• Coefficient: position × 1000 ÷ birds basketed, capped at 5,000.<br>• Results are due by **5 January 2027**.<br>See R-41 and R-43 in [race-calculations.md](../Race%20Calculations/race-calculations.md). | S11 | Verified |
| X-05 | The **FCI Grand Prix** category is for **one-loft races** ("all OLRs participating in the Grand Prix in 2026"). One of its four races must be a final FCI race; it needs at least 50 fanciers and 350 birds. | S11 | Verified |
| X-06 | FCI news in late 2026 includes "Taiwan's Offshore Pigeon Racing: The North Sea and South Sea Systems" and an "Official Announcement of the Saudi Grand Prix 2027". Only the titles were read. | S13 (recent posts) | Secondary (titles only) |

## 2. International races (Europe)

| ID | Claim | Sources | Confidence |
|---|---|---|---|
| X-10 | **KBDB's list of (inter)national race points:**<br>• **Grote fond:** Agen, Barcelona, Dax, Marseille, Narbonne, Pau, Perpignan.<br>• **Fond:** Aurillac, Bergerac, Cahors, Limoges, Montélimar, Souillac, Tulle, Valence.<br>• **Grote halve-fond:** Argenton, Bourges, Châteauroux, La Souterraine, Poitiers, Sancoins, Vierzon. | S21 | Secondary (snippet of the KBDB bulletin, 2024) |
| X-11 | **International Barcelona 2026:** **16,278** old birds basketed (Belgium 5,945, the Netherlands 5,075, France 3,…), against 15,598 the year before. | S92 | Secondary |
| X-12 | **British International Championship Club (BICC), 2027 programme:**<br>• **Internationals:** Pau 18 June, Agen 25 June, Barcelona 2 July, Dax 9 July, Perpignan 30 July (£12 a bird).<br>• **Nationals:** Alençon 8 May, St Philbert 22 May, St Maixent 5 June, Bordeaux 23 July.<br>• **Young birds:** Guernsey 11 September.<br>It publishes its own results **and** the international results separately, and separate "Hours of Darkness" pages for national and international races. | S91 | Verified (organiser) |
| X-13 | **British Barcelona Club 2026:** 352 birds sent; 45 verified home by the Tuesday evening. | S93 | Secondary (press) |
| X-14 | **KBDB:** races last at most 4 flying days under 650 km and 6 over (measured from Brussels town hall); **Spanish races are exempt** (Art. 82). | S20 | Verified (2020 edition) |

## 3. National races

| ID | Claim | Sources | Confidence |
|---|---|---|---|
| X-20 | **UK, National Flying Club (NFC):**<br>• 2026 races included Saintes, Messac and Isigny-sur-Mer; Tarbes is its Grand National.<br>• For each race it publishes the liberation time ("UK time"), the wind, the **hours of darkness for each night**, and the close ("Race closes at 220 ypm velocity"), with links to verify first arrivals and to provisional results. | S90 | Verified (organiser) |
| X-21 | **Belgium, KBDB nationals** run to thousands of birds, e.g. a national from Vierzon with **5,780** birds. The 2026 bulletin lists young-bird nationals (Bourges II on 1 August 2026). | S99, S22 | Secondary |
| X-22 | **USA, AU:**<br>• The **2026 AU Convention & Race** is in **Tampa, Florida, 2–6 December 2026**, hosted by the Greater Tampa Bay Racing Pigeon Combine.<br>• The AU's **national database** keeps Ace Pigeon, Hall of Fame, Champion Loft and President's Cup awards. | S34, S37 | Verified (S34); Secondary (S37) |
| X-23 | **Netherlands, NPO:** publishes a national flying programme ("Vliegprogramma") and yearly neutralisation times. Not read in detail. | S23, S26 | Not found (details) |

## 4. One-loft races

| ID | Claim | Sources | Confidence |
|---|---|---|---|
| X-30 | One-loft races (OLRs): birds from many owners are raised and raced from one loft. The FCI counts them in its Grand Prix (X-05). | S11 | Verified |
| X-31 | **South Africa:** the SA International Pigeon Race final was flown on **18 August 2026** from Colesberg; the winner took R750,000. | S94 | Secondary (press) |
| X-32 | One-loft results can show a second race number beside the life ring (`GB-2026-N09601 (GB-2026-F1121-01)`). | S98 | Secondary |

---

## What this means for the app

These are the design points the race research raises. Each one points back to a claim.

| Point | Evidence | Your design | Check |
|---|---|---|---|
| One flight appears on several results (club, federation, national, international), each with its own rules | X-12, R-41 | "One flight can appear on several `ResultSheets`" (`PROJECT_BRIEF.md:141`) | Match |
| International races cross time zones; UK organisers give times "UK time" | X-20 | Each race keeps its own time zone (`DB_Design_v2.md:548`) | Match |
| Night hours differ by night and by federation | X-12, X-20, R-26–R-29 | One fixed night window per race | Differs (see R-29) |
| Big races: about 16,000 birds from one release | X-11 | Capacity tested with 5,000 birds a race (`PROJECT_BRIEF.md:201-205`) | **Check:** test one race of 20,000 birds |
| Races close at a minimum speed | X-20 | Close by time only | Gap (see R-31) |
| FCI coefficient cap of 5,000 | X-04 | No cap | Differs (see R-41) |
