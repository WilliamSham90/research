# PigeonRacers website: "Found a pigeon?" (pigeon recovery)

**What this is:** a plan for adding pigeon recovery to pigeonracers.org: someone who finds a racing pigeon reads its ring, and the website helps get it back to its owner, or at least gets the owner a message. It covers how this works today, what the website should do in three stages, the privacy law, keeping finders and owners safe, and a to-do list.

**Researched 17 November 2026.** Every fact about federations and the law has its source at the end. Things marked **Confirm** came from older articles or forum answers: check them before the page goes live. The federations' own pages couldn't be opened from this session (its network blocked them), so their current wording still needs a look.

**The short version:**
- The federations already hold the register of who owns which ring. PigeonRacers shouldn't copy it.
- **Stage 1 (recommended first):** a "Found a pigeon?" page. It helps the finder care for the bird, read the ring, and reach the right federation. It needs no personal data at all, so it fits the website as it is.
- **Stage 2:** members who opt in can be **messaged through PigeonRacers** by a finder, without either side seeing the other's details until the owner replies.
- **Stage 3:** owners can mark a bird **lost** in the app, so a finder's report reaches them at once.

---

## Contents

1. [How a lost pigeon gets home today](#1-how-a-lost-pigeon-gets-home-today)
2. [Reading a ring](#2-reading-a-ring)
3. [What the website should do](#3-what-the-website-should-do)
4. [Privacy and the law (POPIA)](#4-privacy-and-the-law-popia)
5. [Keeping finders, owners and birds safe](#5-keeping-finders-owners-and-birds-safe)
6. [How it fits the website you have](#6-how-it-fits-the-website-you-have)
7. [Draft wording for the "Found a pigeon?" page](#7-draft-wording-for-the-found-a-pigeon-page)
8. [To do](#8-to-do)
9. [Sources](#9-sources)

---

## 1. How a lost pigeon gets home today

**The ring is the key.** A racing pigeon carries a ring with its organisation, year and number, and that organisation can find the owner. A pigeon with **no ring is almost certainly a wild or feral bird**, not a lost racer.

| Where | What a finder does |
|---|---|
| **South Africa** | Read the ring. A seasoned racer may also have an **electronic ring on the other leg, with a sticker giving the phone number of the ring steward** of the owner's union or federation. Rings can be reported to the union on the ring, or to **SANPO** (South African National Pigeon Organisation). SANPO's website has a public **Lost Pigeons** page where finders log ring numbers and contact details. **Confirm:** the phone numbers in the sources are from 2018. |
| **UK (GB rings)** | First check for an **ink stamp on the wing** or a **phone number on a second leg ring**. If there's neither, report it to the RPRA: by its online stray-reporting wizard, by email, or by text message. The finder gets an **automated reply with the owner's information**. The RPRA aims to contact the finder **within two working days**, and not at weekends. The bird must be **contained and held for collection** before the owner is told. The RPRA covers GB rings only. |
| **USA (AU rings)** | The American Racing Pigeon Union needs the **complete** band number. "AU" alone only says the owner is one of its members. |
| **Belgium** | The KBDB registers Belgian rings, and the owner's contact details can be found through the KBDB's website. **Confirm** how it works today. |
| **Netherlands** | The NPO (Duivensportbond) registers Dutch birds. **Confirm** its procedure for a found bird. |

**What this means for PigeonRacers:** the website shouldn't try to be the register. It should send each finder to the right organisation fast, and add what they don't have: a way to message a PigeonRacers member directly (stage 2).

---

## 2. Reading a ring

The usual pattern is **organisation or country code, year, then the bird's number**, sometimes with a club or organisation code before the number. A ring is only identified by all three parts together.

| Ring | Example | Parts |
|---|---|---|
| South Africa | `GPU ZA17 13309` | the union (GPU, Gauteng Pigeon Union), the country and year (ZA, 2017), the number |
| UK | `GB22T12345` | GB (RPRA), 22 (bred 2022), T12345 (the bird) |
| USA | `AU 2003 XYZ 3234534` | AU (American Racing Pigeon Union), the year, the club code, the bird's number |
| Others | `NL…`, `BELG…`, `IF…` | Netherlands, Belgium, and IF (another US organisation); formats vary |

**Confirm:** the exact formats for each South African union, and for NL, BE and IF, with the organisations themselves. The sources are informal guides.

**Ring numbers can be forged.** A widely reported pigeon in Australia carried a counterfeit AU band that couldn't be traced. So the website never says a ring "proves" anything; it only says where to report it.

---

## 3. What the website should do

### Stage 1: "Found a pigeon?" (recommended first)
A page, plus a small ring helper. **No personal data is collected**, so it adds no privacy work.
- [ ] **What to do right now:** contain the bird somewhere quiet and safe, give water first, and don't let it go before the owner is reached (7).
- [ ] **Read the ring:** pictures showing where to look (both legs, the sticker on an electronic ring, the wing stamp), and how to write the number in full.
- [ ] **Who to tell:**
  - The finder types the ring, and the page works out the organisation from its letters (`ZA` or a South African union, `GB`, `AU`, `BELG`, `NL`, …) and shows **that organisation's reporting page and contact**.
  - This runs in the browser, with no ring sent anywhere.
  - Rings it doesn't recognise get a general answer: "Report it to the national organisation of the country in the ring."
- [ ] **No ring?** "It is most likely a wild or feral pigeon," with a pointer to a local wildlife rescue.
- [ ] **Safety notes** (5): never pay a stranger to get a bird back or to ship one.

### Stage 2: message the owner through PigeonRacers (members who opt in)
For birds whose owners use PigeonRacers and **choose** to be reachable.
- [ ] **Owners opt in:** in the app or on their club server, a member turns on "Let finders message me about my birds". Off by default.
- [ ] **The finder** types the ring and a message, with how to reach them (an email address, or a phone number if they choose), plus the town or area (never an exact address), and optionally a photo.
- [ ] **PigeonRacers passes the message on** to the owner by email. **The finder never sees the owner's name, address or loft,** and the owner sees only what the finder chose to send. The owner replies if they want the bird back.
- [ ] **Same answer for every ring:** the website says "If the owner uses PigeonRacers and can be reached, they have been sent your message. Please also report the ring to [the organisation]." It **never confirms whether a ring belongs to a member**, so nobody can use the form to find out who owns a valuable bird.
- [ ] **Federation first:** the page always gives the federation's route as well. PigeonRacers adds to it; it doesn't replace it.

### Stage 3: owners mark birds lost
- [ ] In the app, an owner marks a bird **lost** after a race or toss (the app already knows when a bird didn't come home).
- [ ] A finder's message about that ring is then shown to the owner straight away, in the app as well as by email.
- [ ] When the bird is home, the owner marks it **found**, and its record is cleared.

---

## 4. Privacy and the law (POPIA)

The website is run from South Africa, so POPIA applies. Visitors from the EU bring the GDPR in too, but stage 1 collects nothing, and stage 2 collects only what a finder chooses to send.

- [ ] **Information Officer:** every South African responsible party must have one **registered with the Information Regulator**, through its registration portal. If PigeonRacers isn't registered yet, do this before stage 2 collects anything.
- [ ] **A privacy notice** (POPIA section 18), linked from the form. It should say:
  - who runs the service;
  - why the details are collected (to pass the message to the owner);
  - who receives them (the owner only);
  - that giving them is voluntary;
  - how long they're kept;
  - how to complain to the Information Regulator.
  A privacy notice is separate from the website's terms of use.
- [ ] **Only what's needed:** ring, message, a way to reply, and a rough area. No exact address, no ID number.
- [ ] **Keep it briefly:** delete a message and its contact details after a set time, for example 90 days, or sooner when the owner marks the bird found (**decide**). Keep only a count for statistics.
- [ ] **Owners consent:** stage 2 reaches only owners who turned it on. Turning it off stops it at once.
- [ ] **Photos:** remove the location and camera details (EXIF) from every uploaded picture before it's stored. A phone photo can carry the exact place it was taken, often the finder's home.
- [ ] **Where it's stored:** if the hosting is outside South Africa, POPIA's rules on sending personal information abroad apply (section 72). **Confirm** where your hosting is.

**This isn't legal advice.** It's what the sources say. Have someone who knows POPIA read the privacy notice before stage 2 goes live.

---

## 5. Keeping finders, owners and birds safe

- [ ] **Scams:**
  - A finder should **never pay a stranger** "shipping" or a "fee" to send a bird.
  - An owner should **never pay a finder upfront** to a stranger's account.
  - There are reported cases of fake bird sellers taking shipping money, and of "only charge you shipping" offers worth being careful of.
  - The page says this plainly. PigeonRacers never handles money between them.
- [ ] **Theft:** valuable birds are stolen. Belgium's national news reported a wave of thefts from fanciers in January 2025. That's why stage 2 never shows owners, lofts or places, and never confirms whether a ring is known (3).
- [ ] **Abuse of the form:**
  - limit how many messages one connection can send in an hour;
  - a hidden field that bots fill in and people don't;
  - a short wait before the form can be sent.
  If that isn't enough, add a check that runs on your own server (for example ALTCHA, which can be self-hosted; **confirm** its licence). Your rule is that the site loads nothing from elsewhere apart from GSAP and the portal's map, and a self-hosted check keeps to it.
- [ ] **The bird's welfare:** the page says to keep it contained and give it water, and not to release a tired bird before the owner is reached.

---

## 6. How it fits the website you have

- **Stage 1 fits as it is:**
  - one page in the docs or a top-level "Found a pigeon?" link;
  - the ring helper is a small script served from your own site;
  - no database, no forms, no third parties.
- **Stage 2 needs a small server part.** The licence server already runs PHP on your hosting, so the same hosting can take a form, a small table and outgoing email. Two ways to find the owner:
  - **A. A central list (simplest):** members who opt in have their club server send the website just their **ring numbers and which club server holds them**, never names or addresses. The website forwards each finder's message to that club server, and the club server emails its member. The website never holds an owner's details.
  - **B. Ask the club servers:** the website asks each club server it knows (the licence server has the list) whether it holds the ring. That needs no list, but every club server must be online and answering.
  - **Recommended: A.** It works when a club server is briefly offline, and still keeps owners' details on their own club server.
- **The app (stage 3):** a **Lost** button on a bird, and a setting for "Let finders message me". Both sync to the club server.

---

## 7. Draft wording for the "Found a pigeon?" page

> **Found a racing pigeon?**
>
> Thank you for helping. A racing pigeon that lands in a garden is usually tired or lost, and its owner will want to know.
>
> **1. Keep it safe.** Put it in a ventilated box or a quiet shed, away from pets. Give it water in a deep dish.
>
> **2. Read its ring.** Look at both legs. Write down **every letter and number** on the ring, for example `GPU ZA17 13309`. If there's a second ring with a sticker or a phone number, or a stamp on the wing, write that down too.
>
> **3. Tell the owner's organisation.** Type the ring below and we'll show you who to contact. *(ring helper)*
>
> **No ring?** It's most likely a wild pigeon, not a lost racer. A local wildlife rescue can help if it's hurt.
>
> **Please never pay anyone** to get a bird back or to ship it. Genuine owners and pigeon organisations don't ask finders for money.

**Confirm before publishing:**
- each contact and phone number shown by the ring helper, with the organisation itself;
- the feeding advice: the sources agree on water first, but your federation may want to add what to feed.

---

## 8. To do

**Stage 1**
- [ ] Confirm each organisation's current reporting page and contact (SANPO and the South African unions first, then RPRA, ARPU, KBDB and NPO).
- [ ] Ask SANPO whether they're happy to be linked, and whether they'd want stage 2's message route for their own lost-pigeon page.
- [ ] Write the page (7), with pictures of where to find the ring.
- [ ] Build the ring helper: letters to organisation, in the browser. Test with one example of each format in 2.
- [ ] Add a "Found a pigeon?" link to the website's menu or footer.

**Stage 2**
- [ ] Register the Information Officer, if not done.
- [ ] Write the privacy notice for the form.
- [ ] The form, with its limits and checks (5).
- [ ] The opt-in setting for members, in the app and on the club server.
- [ ] The ring list on the website (6, way A), and the forwarding to club servers.
- [ ] The automatic deletion after the period you choose.
- [ ] **Test:**
  - a known ring and an unknown one get the same answer;
  - a photo's location data is gone after upload;
  - the 11th message from one connection in an hour is refused.

**Stage 3**
- [ ] The **Lost** and **Found** buttons in the app, and the faster delivery.

---

## 9. Sources

- South Africa: rings, electronic-ring stickers, reporting to unions and SANPO, water first: [Citizen: How to help lost or injured racing pigeons get home (2018)](https://www.citizen.co.za/germiston-city-news/sports-news/2018/05/11/you-can-help-lost-racing-pigeons-get-home/); [Rekord: Helping lost pigeons get home in Pretoria (2018)](https://www.citizen.co.za/rekord/news-headlines/2018/05/13/helping-lost-pigeons-get-home-in-pretoria/)
- SANPO's public lost-pigeons page: [SANPO Lost Pigeons](https://www.sanpo.co.za/Public/pubLost.aspx)
- UK: wing stamp and phone ring, reporting by wizard, email or text, automated owner details, two working days, GB rings only, contain the bird: [RPRA stray reporting](https://www.rpra.org/stray-reporting/); [RPRA foreign strays (PDF)](https://www.rpra.org/wp-content/uploads/2024/04/strays-foreign.pdf); [RPRA: verify a ring number](https://www.rpra.org/racing-handbook/verify-ring-no/)
- UK ring format GB22T12345: [RPRA rings](https://rpra.org/racing-handbook/rings)
- A bird without a ring is almost certainly feral: [Citizen (2018)](https://www.citizen.co.za/germiston-city-news/sports-news/2018/05/11/you-can-help-lost-racing-pigeons-get-home/) and the RPRA page above. Finder advice: [Help Wildlife: racing pigeons](https://www.helpwildlife.co.uk/advice/racing-pigeons/); [National Pigeon Association: lost pigeons, what to do](https://www.nationalpigeonassociation.org/lost-pigeons-what-to-do)
- USA: AU bands, the full number needed: [Penn State Extension: homing pigeon, lost pigeon](https://extension.psu.edu/homing-pigeon-lost-pigeon); [UNC Charlotte: city pigeon found a new home](https://ui.charlotte.edu/story/city-pigeon-found-new-home-countryside/); AU band layout: [pigeon.org lost bird info](https://pigeon.org/pages/lostbirdinfo.html)
- Forged bands: [Fake US leg band gets pigeon a reprieve in Australia](https://komonews.com/news/nation-world/fake-us-leg-band-gets-pigeon-a-reprieve-in-australia)
- Belgium (KBDB registers rings; owner details through its website): [Immaterieel erfgoed: duivensport in Vlaanderen](https://immaterieelerfgoed.be/nl/erfgoederen/duivensport-in-vlaanderen/pdf)
- Netherlands (NPO): [Duivensportbond: duiven op naam zetten](https://www.duivensportbond.nl/uploads/files/Duiven%20op%20naam%20zetten.pdf)
- Thefts from fanciers: [VRT NWS, 2 January 2025](https://www.vrt.be/vrtnws/nl/2025/01/02/diefstallenplaag-bij-duivenmelkers-waarom-criminelen-het-op-pri/)
- Shipping scams: [BBB Scam Tracker](https://www.bbb.org/scamtracker/lookupscam/708016); [Backyard Chickens: I just found a homing pigeon](https://www.backyardchickens.com/threads/i-just-found-a-homing-pigeon.84013/latest)
- POPIA section 18 notice, Information Officer registration: [Information Regulator privacy notice](https://inforegulator.org.za/privacy-notice/); [Michalsons: Information Officer](https://www.michalsons.com/blog/information-officer/12231); [MJK: privacy notices](https://mjkinc.co.za/popia/privacy-notices)
- General ring format: [Pigeon banding explained](https://pigeonpedia.com/pigeon-banding); [USGS: identifying unusual bands](https://www.usgs.gov/centers/pwrc/science/identifying-unusual-bands)
