# How licence servers work

**IDs** are LA-01 – LA-09. **Sources** are listed in [../../SOURCES.md](../../SOURCES.md). Accessed 30 November 2026.

## The common models

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| LA-01 | **Three common models:**<br>• **Node-locked:** one licence for one machine.<br>• **Floating (leased):** a pool of seats, each leased for a time and freed when the lease runs out or the app stops checking in.<br>• **Signed licence files:** checked offline against a public key.<br>Vendors combine them. | S100, S109, S110 | Verified (S100); Secondary (S109, S110) | One signed licence per **installation**, covering every club on it (`ClubServer_DB_Design.md:687-698`) | Match: node-locked to the installation, with a lease-like lifetime |
| LA-02 | **A licence file is "a snapshot … at the time of checkout"** with a lifetime (TTL). Keygen's default is 1 month, the minimum 1 hour. A TTL of none is "not recommended, as then its perpetual and irrevocable". "Setting a TTL allows changes … e.g. expiry, suspension … to *eventually* propagate to all offline installations." | S102 | Verified | A 30-day signed licence, renewed every 14 days (`ClubServer_DB_Design.md:692-695`) | Match |
| LA-03 | **The TTL is an "offline time limit".** Keygen's maintainer: "the actual license may expire after 1 year, but if the license file expires after 2 weeks, then end-user must go online every 2 weeks to check out a new license file". | S103 | Verified | Renewal every 14 days; daily while on trial, overdue, read-only or under 14 days left | Match: almost the same numbers |
| LA-04 | **Heartbeats:** with a heartbeat monitor running, a machine "must send a heartbeat ping within this timeframe to remain activated". Dead machines fail validation and are deactivated, culled every 2 minutes. | S102 | Verified | No heartbeat. A copied server is caught because the **installation login changes at every renewal** (checklist S-65) | Match (a different method for the same goal). Heartbeats suit seat-based licences, which you don't sell |

## Activation

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| LA-05 | **Online activation:**<br>1. The user enters a key.<br>2. The client fingerprints the machine.<br>3. The server validates the key and activates the machine.<br>4. The server returns a signed licence file. | S107, S108 | Verified | A one-time `PR-` code, valid 7 days, exchanged for an installation login and the first licence (`ClubServer_DB_Design.md` licence server; Portal §5) | Match. You use the installation ID instead of a hardware fingerprint, which suits Docker and cloud hosts |
| LA-06 | **Offline (air-gapped) activation:**<br>• **Cryptlex:** the app writes a **request file**; the user uploads it to the portal from any connected device; the portal returns a signed **response file** "valid for a limited period".<br>• **Keygen's example:** a **QR code** of the key and fingerprint is scanned by a phone, which activates on the machine's behalf. | S108, S107 | Verified | Activation and renewal need the server to reach the licence server | n/a: see LA-52. Club servers serve members online, so they're rarely air-gapped |

## Signing and checking

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| LA-07 | **Clock tampering** "can't really [be] prevent[ed] … what the offline device says is the time … *is the time*". The defence is to make it harder: refuse when the licence's `issued` date is after the current UTC time (a clock set back), or its `expiry` has passed. "The more defenses you add, the more complexity you add as well." | S104 | Verified | The time may never be earlier than the signed issue time; the highest time seen is remembered, and over a day back counts as expired; the limits are stated plainly (`ClubServer_DB_Design.md:699-709`) | Match (goes slightly further, and is honest about the limits) |
| LA-08 | **Vendors sign licences** with Ed25519, ECDSA P-256 or RSA (PKCS1-PSS or PKCS1), and offer JWT licence keys. | S100 | Verified | `ES256` (ECDSA P-256) | Match: ES256 is one of the usual algorithms |
| LA-09 | **Offline checking uses the vendor's public key** inside the application to verify the licence's signature ("utilize your account's public key to validate various cryptographic license key schemes"). Where that key is kept is left to the application. | S100 | Verified | Public keys are built into the program, never read from settings or the database (checklist S-49) | Match |

---

## Your design against the usual pattern

| Step | The usual pattern | PigeonRacers |
|---|---|---|
| Buy | A key from a store or portal | The customer portal: trial or 1/3/6/12 months, a `PR-` code |
| Activate | Key + machine fingerprint → signed licence | Code → installation login + 30-day ES256 licence |
| Check | Verify the signature offline on start-up and use | Checked every time the licence is loaded (checklist S-49) |
| Stay current | Short TTL; check in before it ends | Renew every 14 days (daily when in trouble); `latestServerVersion` returned |
| Copies | Heartbeats or a seat count | The login changes at every renewal (checklist S-65) |
| Server down | A grace period | 30-day licence + 14 days' grace, then read-only, never deleted |
| Clock games | Compare with `issued` and `expiry` | The same, plus the highest time seen |
