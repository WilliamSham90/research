# PigeonRacers — Club Features on the Device

**Current design (version 2).** What the Windows app stores and does for club features: the club connection, signing in, the picker values, and offline race day for officials. The server side is in `PigeonRacers_ClubServer_DB_Design.md`, and the free local loft database in `PigeonRacers_DB_Design_v2.md`. Every change is recorded in the **Change log** at the end.

**The main decision:** club pages are shown live from the club server and are not stored on the device. The one exception is each club's logo, kept as a picture so it isn't fetched again and again (owner's request, 12 November 2026; see **Club logos on this computer**).

---

## The idea in one minute

- **Club pages are live.** Membership details, bird registration, the race board, results and your own entries are fetched from the club server each time you open them. Nothing to keep in sync, nothing stale.
- **Two small local tables** make that possible: the connection itself, and the colour/strain picker values the bird editor needs offline.
- **Signing in** to a club uses email and password plus a code from an authenticator app. **Remember me** keeps you signed in for at most 30 days.
- **Offline race day** is a deliberate exception for officials: download one race, clock arrivals with no signal, then sync back. It is safe against mistakes, clock drift and tampering.

## What lives where

| Place | Holds |
|---|---|
| This device: SQLite database | `ClubConnections`, `PigeonAttributeOptions`, `OfflineRaceSessions`, `OfflineRaceDayEntries`, plus the shared clock catalogue (`ClockModels`, in the local design) |
| This device: secure store (DPAPI on Windows/WPF, `SecureStorage` on MAUI) | The refresh token (only with **Remember me**), and each offline checkout's signing key. **Never** in SQLite, backups or logs. |
| This device: memory only | The short-lived access token, and the refresh token when **Remember me** is off |
| Wherever the user saves them | Offline race-day backup files (`.json`) |
| Club server | Everything else: members, sign-in sessions, registered birds, races, official results, leaderboards, audit log. Linked servers' bulletin boards are fetched through it, live. |

## When the Club menu shows

The Club menu **explains** instead of disappearing or showing greyed-out controls:

| Situation | What the user sees |
|---|---|
| Never connected to a club | **Club** opens **My clubs**, with **Add your first club**, which asks for the club's address. |
| Connected (owner's design, 5 Nov 2026) | **Club** holds **My clubs**, **Bulletin board** (owner's request, 9 Nov 2026), **Upcoming races** (owner's request, 18 Nov 2026: every race still to fly in the person's clubs, from every server they're signed in to, soonest first: taking entries, closed, being basketed or postponed; each with its club, who organises it, its status, when entries close and the person's entry, opening on its club's race page; with **Export**) and **Public** (owner's request, 20 Dec 2026: what the clubs on the person's server share with everyone signed in, read-only; see **Public in the app**). **My clubs** shows a card per club in a grid, every card the same height, as the bulletin board's (owner's request, 12 Nov 2026): the club's logo on top, or its initials when it has none (the logo is kept on this computer, so it shows at once and offline too; see **Club logos on this computer**), and the picture opens the club as **View club** does; then its name and server, its membership, role, **New terms to read**, **Signed in** or **Not signed in** and as whom, joining date and last check, with **Sign out** and **View club**, or the bin (Remove from this computer), **View club** and **Sign in**. Signing in comes back here. **View club** opens the club's own page: its pages, join requests for officials, your picture, two-step verification, new terms and **Sign out**. |
| Inside a club (owner's sketch, 9 Nov 2026) | The sidebar shrinks to a strip of its icons, and the club's own menu comes over the rest: a back arrow to **My clubs**, the club's name, then, in the members' order (owner's request, 19 Nov 2026), Overview, Lofts and birds, Races (its tabs Racing, Offline racing, Standings, Other servers, and Settings for officials), Training, Past results, Bulletin board, Meetings, Members for officials (its tabs ending with **Kept by the club** and The club), About the club and Your account. The page open is marked. Any icon in the strip, or the back arrow, leaves the club; Bin, Logs and Settings stay at the foot. The top bar names the club. In a phone-sized window the club's overview lists the same pages. |
| Asked to join, waiting for approval | "Waiting for Midlands Flying Club to approve your request." Only public pages until then. **Public** in the Club group isn't one of them: it says "Public opens as soon as a club's officials approve your request to join." |
| Invited by another club while signed in | A banner: "Severn Valley RPC invited you. Accept or decline." |
| Connected and online | All live club pages. |
| Connected but offline | The Club menu stays. Live pages show "You're offline. Club pages need a connection. Membership last checked 2 Nov, 08:14." **Offline race day** and **Backups** work normally. |
| Signed out (the app was closed without **Remember me**, or 30 days have passed since signing in) | "Sign in to Midlands Flying Club" with one button. Offline race day keeps working; only syncing needs the sign-in. |
| Membership suspended or lapsed | A banner with the club's contact details. The server decides what is still allowed. |
| The club server's licence isn't active (its payment lapsed, or renewal failed for 30 days and then 14 days' grace) | A banner: "This club server is read-only until its licence is active again. Your own loft records are unaffected." Everyone can still sign in, view and export. Races already under way finish normally (clocking, offline sync, results) for 7 days. Licensing is per server, so licence emails go only to the server's admins. |

Officials' items (Offline race day) are shown using the cached `Role`, but that is only a convenience. The server refuses the download or sync if the user is not an official.

---

## Signing in

The same rules as the server's **Sign-in, two-step verification and sessions** section, seen from the app.

1. **Email and password**, sent only over HTTPS to the club server. The app never stores the password.
2. **Two-step verification:** after the password, a **6-digit code from an authenticator app**.
   - **Apps:** Microsoft Authenticator, Google Authenticator, Authy, 1Password or any app that follows the TOTP standard (RFC 6238).
   - **Who needs it:** it is **required** for ClubOfficials and server admins, and can be switched on by any member, which is recommended.
   - **Setting it up:** the server gives a secret key, which the app shows as text to type into the authenticator, and as a QR code made by the server (QRCoder, the approved exception to the first-party rule). The user confirms by entering one code.
   - **Recovery codes:** the server also gives **10 single-use recovery codes**. The app shows them once and asks the user to save them.
   - **Lost phone:** the user signs in with a recovery code, or asks the club's official, who passes it to the server's admin to reset two-step verification. Every reset is logged.
3. **Remember me** (a tick box, off by default):
   - **Off:** the sign-in lasts until the app is closed (at most 12 hours). Nothing about the sign-in is saved on the computer.
   - **On:** the app keeps a refresh token in the secure store, and you stay signed in for **30 days from the moment you signed in**. Using the app doesn't extend it. After 30 days you sign in again with your password and a code. Club settings shows "Signed in until 2 Dec".
   - **Two-step codes:** the code is asked for in its own popup, once the password is right. The popup offers **Don't ask for a code on this computer**, on by default: the server then remembers the computer from that code for 30 days for a server admin or a club official and 90 for everyone else, and the popup says which (server design, **Remembered computers**), so signing in there needs the password only. **Adding a club asks for the code again**, even on a remembered computer: joining with a code, or agreeing to an invitation. A new password, signing out everywhere or a two-step reset forgets every remembered computer.
4. **Signing out** on the device ends the session on the server too. The server's **Signed-in devices** page lists every session and can end any or all of them. Changing the password or two-step settings ends all other sessions.
5. **Offline:** an expired sign-in never blocks offline race day. Clocking keeps working, and only the sync waits for the user to sign in again.

---

## 1. ClubConnections (`ClubConnections`)

**Not soft-deletable.** `DisconnectedAtUtc` already says whether the connection is active.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | From `BaseEntity`. |
| `ClubName` | `TEXT` | | No | From the server. |
| `ClubServerUrl` | `TEXT` | Unique with `OrganizationId` while connected | No | Stored normalised: `https://` only, lower-case host, no trailing `/`, no query string. For example `https://api.midlandsfc.org.uk`. One server can host several clubs. |
| `OrganizationId` | `TEXT` (GUID) | | No | The club's `Organizations.Id` on that server. A racer in two clubs on the same server has two connections. |
| `RacerIdOnClub` | `TEXT` (GUID) | | No | Per-club identity, never shared with other clubs. |
| `MembershipNumber` | `TEXT` | | Yes | Club-controlled. |
| `ClubJoinDate` | `TEXT` (Date) | | Yes | Club-controlled. |
| `MembershipStatus` | `TEXT` | | No, default `Active` | `Pending` (waiting for approval) / `Invited` / `Active` / `Suspended` / `Lapsed` / `Declined`. Club-controlled, **display only**. |
| `Role` | `TEXT` | | No, default `Member` | `Member` / `ClubOfficial`, as the server last said (an older connection may still hold `Admin`, which reads as an official until it next signs in). Club-controlled, **display only**. Never used to allow or refuse anything. |
| `ConnectedAtUtc` | `TEXT` (DateTime) | | No | |
| `ConsentGrantedAtUtc` | `TEXT` (DateTime) | | No | |
| `ConsentVersion` | `TEXT` | | No | Version of the club's data-sharing terms the user accepted. When the server reports a newer version, the user is asked again before club pages load. |
| `SessionExpiresAtUtc` | `TEXT` (DateTime) | | Yes | When a **Remember me** sign-in ends (30 days after signing in). `NULL` when signed out, or signed in without **Remember me**. Only a date, never a token. Connections to the same server share one sign-in, so they always hold the same value. |
| `DisconnectedAtUtc` | `TEXT` (DateTime) | | Yes | `NULL` = connected. |
| `MembershipRefreshedAtUtc` | `TEXT` (DateTime) | | Yes | When the four club-controlled fields were last fetched. |

**Rules**

- *Database enforces:* unique `(ClubServerUrl, OrganizationId) WHERE DisconnectedAtUtc IS NULL`, `CHECK (ClubServerUrl LIKE 'https://%')`, `CHECK (DisconnectedAtUtc IS NULL OR DisconnectedAtUtc >= ConnectedAtUtc)` and `CHECK (SessionExpiresAtUtc IS NULL OR SessionExpiresAtUtc > ConnectedAtUtc)`.
- *One sign-in per server:* the account belongs to the server, not to the club, so every connection to the same server shares one sign-in.
  - The refresh token is kept once per server in the secure store, under `club-server:{ClubServerUrl}`.
  - `SessionExpiresAtUtc` is updated on all of that server's connections in one transaction.
  - Signing out signs out of every club on that server.
- *Connecting:* the user pastes the club's own address, such as `https://clubs.example.org/c/midlands-fc`, and the app shows the club's name. They sign in or create an account, agree to the club's terms, and an official approves them. A server's address alone is refused, with what to ask for. Someone whose profile the club keeps creates an account with that email, and the emailed code makes the profile theirs. See **Joining with the club's address** in the server design. Before consenting, the app shows the club's name, the server address and exactly which bird fields will be shared.
- *Refreshing membership:* on connect, when the app starts online, and after any "403 Forbidden" reply (the user's role may have changed on the server).
- *Removing a club from this computer* (owner's request, 5 Nov 2026): **Remove**, in red, on a club's card or page, only while signed out of it. It sets `DisconnectedAtUtc`; nothing is sent to the club, whose own records of the membership stay as its rules keep them. The club then waits in the **Bin** for the Bin's days: **Restore** clears `DisconnectedAtUtc` (refused if the club was added again since); removed for good, the row is deleted and its club values become your own (`Origin = Local`).
- *Disconnecting:* blocked while this club has an offline session that is not fully synced. The user can **Sync now**, or **Export backup and discard**, which needs a typed confirmation. On disconnect, delete that club's checkout keys from the secure store. If it was the last connection to that server, also sign out on the server and delete the refresh token.

---

## 2. PigeonAttributeOptions (`PigeonAttributeOptions`)

**Not soft-deletable.** Pull only: nothing local is ever sent to a club.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | |
| `AttributeType` | `TEXT` | | No | `Color` / `Strain` / `EyeColor`, which a club may send; and the device's own lists, which it never does: `Breeder` / `Treatment` / `Medicine` / `IncomeCategory` / `ExpenseCategory` / `NestCondition` (see the local design, **Settings, Variables**). |
| `Value` | `TEXT` | | No | Display text, saved trimmed with single spaces and Unicode-normalised (NFC). |
| `ValueKey` | `TEXT` | **Unique with `AttributeType`** | No | `Value` case-folded with the invariant culture (`ToUpperInvariant()`). It carries the unique rule, because SQLite's `COLLATE NOCASE` only folds A–Z. |
| `ClubConnectionId` | `TEXT` (GUID) | **FK → ClubConnections.Id** | Yes | `NULL` = your own value: one the person added as new in the bird form, kept when the bird is saved (owner's request, 11 Nov 2026). |
| `Origin` | `TEXT` | | No | `Local` / `Club`. |
| `LastRefreshedAtUtc` | `TEXT` (DateTime) | | Yes | Club rows only. |

**Rules**

- *Database enforces:* unique `(AttributeType, ValueKey)` and `CHECK ((Origin = 'Local' AND ClubConnectionId IS NULL) OR (Origin = 'Club' AND ClubConnectionId IS NOT NULL))`.
- *Merge on refresh:* a matching `ValueKey` is updated to `Origin = Club`, otherwise the value is inserted. A racer connected to two clubs sees one merged row, which is fine for a picker.
- *Treat club data as untrusted:* each value must be 1–50 characters with no control characters, of a type a club may send (`Color`, `Strain`, `EyeColor`), and each type may have at most 500 values. If the server's reply breaks these limits, ignore the **whole** refresh and keep the current list. *Unknown* (what a deleted value leaves on a record) is left out of a reply, never kept.
- *The club's server's own values* (owner's answer, 14 Nov 2026) come in the same reply after the club's, marked `fromServer`, under the same limits; they are stored as the club's. An official can't take one off the club's list: only the server's admins remove it, under the server's Settings, Variables. A value the club or its server stops sending stays on the device, as below.
- *Disconnecting:* club values **stay**. They're harmless and still useful. When the connection itself is removed for good from the Bin, they become your own (`Origin = Local`, no `ClubConnectionId`).
- *Picker:* shows the list's stored values (the built-in suggestions are stored once as local values, owner's request, 12 Nov 2026), club values, and values already on records, de-duplicated by `ValueKey`; *Unknown* only in the form of a record that has it. **Settings, Variables** lists them, your own to change or delete, a club's only to see.

---

## 3. OfflineRaceSessions (`OfflineRaceSessions`)

**Not soft-deletable.** A temporary working copy, including its clock settings.

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | Same as the server's `Races.Id`. |
| `ClubConnectionId` | `TEXT` (GUID) | **FK → ClubConnections.Id** | No | |
| `CheckoutId` | `TEXT` (GUID) | | No | Issued by the server at download. Proves this device holds the race's offline checkout for this club, and is sent with every sync. |
| `RaceName` | `TEXT` | | Yes | Snapshot. |
| `RaceDate` | `TEXT` (Date) | | No | |
| `StationName` | `TEXT` | | No | |
| `StationLatitude` | `REAL` | | No | |
| `StationLongitude` | `REAL` | | No | |
| `LiberationAtUtc` | `TEXT` (DateTime, UTC) | | Yes | Downloaded if already known. If the birds are released after download, the official can type it in, and it goes to the server with the sync for confirmation. |
| `ActivatedByDisplayName` | `TEXT` | | Yes | Display only. The audit identity is the connection's `RacerIdOnClub`. |
| `DownloadedAtUtc` | `TEXT` (DateTime) | | No | Device clock at download. |
| `DeviceClockOffsetAtDownloadMs` | `INTEGER` | | No | Server time minus device time, **measured automatically** during the download. |
| `DownloadMonotonicMs` | `INTEGER` | | No | The monotonic timer at the moment the download offset was measured. See **Clock accuracy**. |
| `DownloadClockEpochId` | `TEXT` (GUID) | | No | Which unbroken run of the timer that was. |
| `DeviceClockOffsetAtSyncMs` | `INTEGER` | | Yes | Measured again when back online, just before syncing. |
| `SyncCheckedAtUtc` | `TEXT` (DateTime) | | Yes | The device clock when the sync offset was measured. |
| `SyncMonotonicMs` | `INTEGER` | | Yes | The monotonic timer at that moment. |
| `SyncClockEpochId` | `TEXT` (GUID) | | Yes | Which run of the timer that was. |
| `ManualClockOffsetMs` | `INTEGER` | | Yes | An official's override, used only when the measured offsets are known to be wrong. |
| `TimingMethod` | `TEXT` | | No, default `ManualEntry` | `ManualEntry` / `ElectronicSystem`. |
| `ClockModelId` | `TEXT` (GUID) | **FK → ClockModels.Id** (optional link) | Yes | The club unit or clock used, from the clock catalogue in the local design. Clock detection fills it in when the unit is plugged in. |
| `TimingDeviceSerialNumber` | `TEXT` | | Yes | Electronic systems only. Federations often require it for certified timing. |
| `ClockNotes` | `TEXT` | | Yes | The app also adds automatic notes here, such as "Device clock changed by +63 s at 11:02". |
| `ClockingCompletedAtUtc` | `TEXT` (DateTime) | | Yes | Set by the official when clocking is done. |
| `LastBackedUpAtUtc` | `TEXT` (DateTime) | | Yes | |
| `SyncedBackAtUtc` | `TEXT` (DateTime) | | Yes | Set once **every** entry has been delivered. |

**Rules**

- *Database enforces:*
  - `CHECK (ClockingCompletedAtUtc IS NULL OR ClockingCompletedAtUtc >= DownloadedAtUtc)`.
  - `CHECK (SyncedBackAtUtc IS NULL OR ClockingCompletedAtUtc IS NOT NULL)`.
  - `CHECK (TimingMethod = 'ElectronicSystem' OR (ClockModelId IS NULL AND TimingDeviceSerialNumber IS NULL))`.
  - `CHECK (StationLatitude BETWEEN -90 AND 90 AND StationLongitude BETWEEN -180 AND 180)`.
  - The sync measurement is all or nothing: `CHECK ((DeviceClockOffsetAtSyncMs IS NULL AND SyncCheckedAtUtc IS NULL AND SyncMonotonicMs IS NULL AND SyncClockEpochId IS NULL) OR (DeviceClockOffsetAtSyncMs IS NOT NULL AND SyncCheckedAtUtc IS NOT NULL AND SyncMonotonicMs IS NOT NULL AND SyncClockEpochId IS NOT NULL))`.
- *Who can create one:* a `ClubOfficial` with an active connection, **as checked by the server** at download time. The download contains only this race and this club's registered, verified entries.
- *Several sessions at once:* supported. The clocking screen always shows a fixed banner with the race name, station and date, so a bird can't be clocked into the wrong race.

### Offline race day, step by step

The state is worked out from the timestamps, not stored:

1. **Ready.** Downloaded and nothing clocked yet. The device's clock offset was measured during the download.
2. **Clocking.** At least one arrival recorded. Officials can clock, correct and undo.
3. **Clocking complete.** The official pressed **Clocking complete**. Entries are now read-only. **Reopen clocking** is available (with confirmation) until the session is synced.
4. **Syncing.** Back online and signed in, the official presses **Sync**. The app offers a backup first ("Save a backup of this race first?"), measures the clock offset again and sends the results.
5. **Synced.** Every entry was delivered. The summary shows, for example, "112 accepted, 2 need review by the club". Corrections are still possible and are re-sent.
6. **Finished.** **Finish and clear** deletes the working rows and the checkout key, and the server releases the checkout. The backup file stays wherever the official saved it.

---

## 4. OfflineRaceDayEntries (`OfflineRaceDayEntries`)

**Not soft-deletable.**

| Column | Type | Key | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `TEXT` (GUID) | **PK** | No | Same as the server's `RaceEntries.Id`. |
| `OfflineRaceSessionId` | `TEXT` (GUID) | **FK → OfflineRaceSessions.Id** | No | |
| `RegisteredPigeonId` | `TEXT` (GUID) | Unique with session | No | Server reference, not a local FK. |
| `RingNumber` | `TEXT` | Indexed with session | No | How the official finds the bird. |
| `PigeonName` | `TEXT` | | Yes | |
| `OwnerDisplayName` | `TEXT` | | Yes | Another member's personal data. See **Security and privacy**. |
| `ArrivalAtDeviceUtc` | `TEXT` (DateTime, UTC) | | Yes | The **raw, uncorrected** device time. `NULL` = not clocked. |
| `ArrivalMonotonicMs` | `INTEGER` | | Yes | The monotonic timer at the arrival. Windows' time sync can't change it. |
| `ArrivalClockEpochId` | `TEXT` (GUID) | | Yes | Which unbroken run of the timer it belongs to. |
| `RecordedAtUtc` | `TEXT` (DateTime, UTC) | | Yes | Device time when this arrival was entered or last changed. Used for audit and for "newer wins" on the server. |
| `EntryMac` | `TEXT` | | Yes | HMAC-SHA256 of `Id`, `ArrivalAtDeviceUtc`, `ArrivalMonotonicMs`, `ArrivalClockEpochId` and `RecordedAtUtc`, made with this checkout's key from the secure store at the moment of clocking. The server checks it. |
| `SyncedAtUtc` | `TEXT` (DateTime) | | Yes | `NULL` = not yet delivered. |

**Rules**

- *Database enforces:*
  - Unique `(OfflineRaceSessionId, RegisteredPigeonId)` and an index on `(OfflineRaceSessionId, RingNumber)` for fast look-up while clocking.
  - All or nothing: `CHECK ((ArrivalAtDeviceUtc IS NULL AND ArrivalMonotonicMs IS NULL AND ArrivalClockEpochId IS NULL AND RecordedAtUtc IS NULL AND EntryMac IS NULL) OR (ArrivalAtDeviceUtc IS NOT NULL AND ArrivalMonotonicMs IS NOT NULL AND ArrivalClockEpochId IS NOT NULL AND RecordedAtUtc IS NOT NULL AND EntryMac IS NOT NULL))`.
- *Re-sending:* any change to an arrival, including undo, clears that entry's `SyncedAtUtc` and the session's `SyncedBackAtUtc`. Changing `ManualClockOffsetMs` clears `SyncedAtUtc` on **every** entry in the session.
- *Clocking screen:* clocking an already-clocked bird asks "Already clocked at 10:21:07. Replace?". **Undo last** is always one tap away. An arrival before the liberation time, when it's known, gets a warning.
- *Where the time ends up:* the server's `RaceEntries.OfficialArrivalTime`, separate from a racer's own `ArrivalTimeReportedByRacer`.

---

## Clock accuracy

The whole point of offline race day is to record exact arrival times with no network to check the device clock against. This copies what clubs have long done with mechanical pigeon clocks: **set** the clock against a master before the race, **check** it again afterwards, and share any difference out across the race.

**Why the wall clock alone isn't enough.** When the laptop gets a network connection again, Windows quietly corrects its own clock. The offset measured at sync then looks like zero, although every time recorded during the day carried the drift. Sharing out "+2 s at download, 0 s at sync" would then move birds by seconds in the wrong direction.

**So every time is also taken from a monotonic timer.** `Stopwatch.GetTimestamp()` counts steadily, and Windows' time sync, time-zone changes or anyone editing the clock never change it.
- **Anchors:** at download and again at sync, the app measures the server's time (`GET /time`, taken halfway through the round trip), and notes the monotonic timer at that moment.
- **Each arrival** records the raw wall-clock time, the monotonic time (`ArrivalMonotonicMs`), and which unbroken run of the timer it belongs to (`ArrivalClockEpochId`).
- **A new run starts** whenever the app starts and whenever the computer wakes from sleep, because the timer may restart or pause then.

**How the server corrects each arrival** (stored in `RaceEntries.ClockCorrectionMethod`):

| Case | Official time | Method |
|---|---|---|
| `ManualClockOffsetMs` is set | Raw wall time + the manual offset | `Manual` |
| Download, arrival and sync are all in the same run | Download server time + (arrival timer − download timer) × (sync server time − download server time) ÷ (sync timer − download timer) | `Monotonic` |
| Arrival and sync are in the same run (the app was restarted after download) | Sync server time − (sync timer − arrival timer) | `MonotonicFromSync` |
| Download and arrival are in the same run (restarted before sync) | Download server time + (arrival timer − download timer) | `MonotonicFromDownload` |
| No anchor in the arrival's run | The wall-clock method below, and the entry goes to review | `DeviceClock` |

- **Measured rate:** in the first case the timer's own small drift is measured between the two anchors and shared out, like setting and checking a race clock.
- **One-anchor cases** use the timer's nominal rate. PC clocks usually drift by less than 0.4 s an hour, so arrivals more than 2 hours from their anchor also go to review, for an official to compare with the clock's own record.
- **Wall-clock method** (the fallback): `offset = server time − device time`, where a positive offset means the device clock is behind. The offset is interpolated in a straight line between the download and sync measurements, according to where the arrival falls, or the download offset is used alone if there is no sync measurement.
- **Worked example: Windows corrected the clock on reconnecting.**
  - At download (06:00:00 server time) the laptop is 2.0 s slow. Its clock is poor and loses 0.5 s an hour.
  - A bird arriving at exactly 12:00:00 is recorded at **11:59:55.0** on the wall clock (2.0 s + 6 × 0.5 s slow).
  - At 17:59 the laptop reconnects, and Windows corrects its clock. At sync (18:00:00) the measured offset is 0.
  - **Wall-clock method:** halfway between +2.0 s and 0 s is +1.0 s, giving 11:59:56.0, which is **4 s wrong**.
  - **Monotonic method:** the timer ran slow by the same proportion over the 6 hours to the arrival as over the 12 hours to sync, so the rate cancels out, giving exactly **12:00:00.000**.
- **The server does the correction,** and keeps the raw values and the anchors (`OfflineCheckouts`), so a correction can be redone later without losing evidence.
- **On screen:** "Sync before restarting this laptop, for the most accurate times."
- **Clock-change watch:** while the app runs, it compares the wall clock with the monotonic timer. If they disagree by more than 2 seconds, someone or something changed the device clock. The official is warned and a note goes into `ClockNotes`. The arrival times themselves are safe, because they come from the timer.

---

## Backup files (JSON, never `.sql`)

**When:** offered when **Sync** is pressed, and from the session menu at any time. Declining never blocks a sync.

**Format:** one `.json` file per session:

```json
{
  "format": "pigeonracers.offline-race",
  "formatVersion": 3,
  "exportedAtUtc": "2026-05-16T17:42:10Z",
  "appVersion": "1.4.0",
  "club": { "serverUrl": "https://api.midlandsfc.org.uk", "organizationId": "0193…", "racerIdOnClub": "0193…", "clubName": "Midlands Flying Club" },
  "session": { "id": "0193…", "checkoutId": "0193…", "raceName": "Club Race 3", "...": "every OfflineRaceSessions column" },
  "entries": [ { "id": "0193…", "ringNumber": "GB-2026-N10457", "arrivalAtDeviceUtc": "…", "arrivalMonotonicMs": 21600123, "arrivalClockEpochId": "0193…", "recordedAtUtc": "…", "entryMac": "…" } ],
  "sha256": "hash of everything above, to spot damaged files"
}
```

- **Why never `.sql`:** a `.sql` backup has to be **executed** to restore it, which runs whatever SQL the file contains against the whole database. JSON is parsed as data and cannot run anything, and the JSON serializer escapes text correctly.
- The file **never** contains tokens or the checkout key. It identifies the club by `serverUrl` + `racerIdOnClub`, not by a local row ID.
- **File name:** `2026-05-16 Club Race 3 (a1b2c3).json`. Characters Windows forbids (`\ / : * ? " < > |`), control characters, trailing dots and spaces, and reserved names such as `CON` are removed, and the name is capped at 100 characters.
- **Safe writing:** write to a temporary file in the same folder, then rename it over the target, so a crash never leaves a half-written backup.
- **Privacy warning in the Save dialog:** "This file contains other members' names and race times. Keep it somewhere private and delete it once the results are final."

## History and recovery

- Lists backup files in the default folder (`Documents\PigeonRacers\Club Offline Racing\`) plus **Browse for a file…**, and can **delete** a backup file after confirmation.
- **Import checks, in order:**
  1. The file is at most 5 MB and is valid JSON.
  2. `format` and `formatVersion` are known.
  3. `sha256` matches. If not: "This file is damaged or was edited, so it can't be imported." The file is left untouched.
  4. Every field passes the same validation as typed input.
  5. The club is matched to the **active** connection with the same `serverUrl` + `racerIdOnClub`. If there is none: "Connect to Midlands Flying Club first."
- **If the session is already on this device:** show both versions side by side (number clocked, latest change) and let the official choose **Keep this device's copy** or **Replace with the file**. Never merge silently.
- **An import never syncs by itself.**

## Syncing results back

**Sent:** `CheckoutId`, the measured and manual offsets, timing method and clock model, `LiberationAtUtc` if it was typed in, and for each entry `Id`, `RegisteredPigeonId`, `ArrivalAtDeviceUtc` (or "cleared"), `RecordedAtUtc` and `EntryMac`.

**Answered, per entry:** `Accepted`, `Unchanged`, `NeedsReview` (with a reason) or `Rejected` (with a reason).

- `Accepted`, `Unchanged` and `NeedsReview` count as delivered and set `SyncedAtUtc`. `NeedsReview` is listed in the summary so the official knows the club will look at it.
- `Rejected` stays unsynced and shows the reason in plain words, for example "This race's results were finalised on 17 May. Contact the race secretary."
- **Repeat-safe and stale-safe:** sending the same data twice changes nothing. Older data (an earlier `RecordedAtUtc` than the server holds) never overwrites newer data. It goes to review instead.

---

## Linking your birds to the club register

A bird in the owner's own loft records (`Pigeons`, in the local design) is linked to its club registration (`RegisteredPigeons` on the server) by the bird's own ID, never by its ring number, which can be corrected.

- **Submitting from the app** sends the local `Pigeons.Id`, which the server keeps as `RegisteredPigeons.DevicePigeonId`. Editing the ring number later doesn't break the link: when online, the app sends the change, and the club re-verifies the bird (`Reverify`).
- **Birds the club registered for you** before you used the app have no link yet. After connecting, the app offers to match them with your birds by ring number, **one at a time and only with your confirmation**. A match it isn't sure of is never made silently.
- **A correction made while offline** isn't queued. On the next connection, the app compares each linked bird's ring number, ring year and sex with its club registration, matched by `DevicePigeonId`. Where they differ, it shows both versions and asks the owner:
  - **send mine to the club,** which starts re-verification;
  - **keep the club's,** which corrects the local record;
  - **later,** which stores nothing: the difference is simply found again at the next connection.
- **Nothing is stored on the device for a correction,** not even a pending change. The link lives on the server, and local IDs never change, so it survives a reinstall or a restored backup.
- **A bird deleted and re-created locally** gets a new ID, and the app offers to link it again by ring number, with confirmation.
- **A bird sold, given, traded, lost or stolen** (a transfer recorded in Distribution, see **Handing a bird over** in the local design) is retired in each of the owner's clubs by their app, with the owner's yes in the handover popup (owner's decision, 12 November 2026): as `Transferred`, or `Lost` for a loss or theft. What each club still has to be told is the one thing kept on the device for this (a setting, never sent anywhere else), so it is told at once when signed in, or with the connection check when the app next reaches the club; a registration found by `DevicePigeonId`, or by ring number for one without it, is retired, and one not there needs nothing. A club that refuses (an older server) isn't asked again: the owner is told under the bell to ask its officials. The new owner registers the bird in their own app, and an official checks it again.
- **A bird an official moves to another member** instead loses its link (the server clears `DevicePigeonId`), and the new owner links it in their own app.

## Races on linked servers

If the club's server is linked to other PigeonRacers servers (see **Server links** in `PigeonRacers_ClubServer_DB_Design.md`), **Races** shows them on its **Other servers** tab.

- **Their bulletin boards are live pages,** fetched through the member's own club server like every other club page. Nothing is stored on the device.
- **Asking to enter** one of those races uses one of the member's verified birds. Before the member agrees, the app shows exactly what will be sent: the ring number and bird details, the member's name and the club's name.
- **The request's progress** (waiting, approved, or declined with the reason), and later the result, appear on the bird's club history page.
- **Arrival times** for those races are reported in the app, and the club server forwards them to the hosting server.

No device tables are needed: everything is either live or held on the club server.

## Reminder emails

The club server emails members their reminders before each is due (owner's decision, 5 November 2026), so the app needs no mail account of its own and every member of every club can have them.

- **Asked once.** After the first sign-in to a club, the app asks: *Email you your reminders?* Nothing goes to the server until the member says yes. **Settings → General** changes the answer at any time, and picks the server when the member's clubs are on more than one. Only one server emails them.
- **What the app sends:** its reminders not done that are due in the next 30 days, at most 200: each one's words, area, time as written on the computer, and time in UTC. Never notes, loft location, money or other records. The list replaces what that computer sent before, so a reminder done or moved in the app changes on the server too.
- **When:** whenever the list changes, and with the connection check every 5 minutes, while signed in to that server. Only a changed list is sent.
- **Saying no** (or picking another server) makes the old server forget this computer's list, at once, or at the next sign-in there.
- **The server's side** (timing, one email for reminders due together, confirmed addresses only, removal 2 days after each was due) is in `PigeonRacers_ClubServer_DB_Design.md`, **Members' reminders**.
- **On the computer itself,** each reminder also pops up as a notification, 10 minutes before unless changed (see `PigeonRacers_DB_Design_v2.md`, **Reminders on the computer and by email**).

No device tables are needed: the answer and the chosen server are `AppSettings` keys.

## Club logos on this computer

A club's logo is the one thing from its server the app keeps (owner's request, 12 November 2026), so it isn't fetched again each time a page shows it: the connection icon's list, **My clubs**, the club's own page, **About the club** and an official's **Members** page.

- **Fetched once,** then asked about at most once a day, or at once with **Check now**: the app sends the kept logo's ETag (`If-None-Match`), and the server answers **304 Not modified**, which carries no picture, or the new logo, which replaces the kept one. A logo taken off on the server goes here too, and the initials show.
- **Only a definite answer changes it:** offline, a refusal, a server fault or anything that isn't a PNG leaves the kept logo as it is. A kept ETag is sent only with the picture it belongs to, so a lost picture is fetched whole again.
- **After an official changes it** in the app, it is fetched again from the server at once, since the server makes its own PNG of what was sent.
- **Where:** files under the app's folder (`club-logos`), named by the app from the server's address and the club, never by the server; a PNG of at most 1 MB (a server makes them far smaller), written whole. Never in a backup, since it can always be fetched again; a club removed from the computer loses its logo at the next check, and a factory reset removes them all.

No device tables are needed.

## About the club

Each club's page leads to **About the club** (owner's request, 9 November 2026): its logo, name and slogan, how to contact it, its officials, when it's open, its special dates, its rules and its policy. It is read live from the club's server and not kept on the device (`GET /api/v1/clubs/{id}/about`). Officials change it on the server's pages.

**Before joining,** the step that asks the member to agree shows the club's policy and rules, and an invitation has **Read the policy and rules**. When a club's terms change, the same link is beside **I agree**. If the club wrote neither, these are the server's standard or a basic built-in text (see `PigeonRacers_ClubServer_DB_Design.md`, **A club's pages**).

## Meetings in the app

**Meetings** on a club's page lists what the member is invited to, read live from the server (`GET /api/v1/clubs/{id}/meetings`). Officials book and change them on the server's pages, and the page links there.

- **Are you going?** A popup asks about each meeting coming up that the member hasn't answered: **Yes, I'm going**, **No, I can't make it**, or **Ask me later**, which asks again the next time the app opens. The Meetings page shows the answer and can change it.
- **Reminders:** with the connection check, each meeting coming up that they didn't say no to becomes a reminder on this computer (`NotificationType = ClubMeeting`), titled with the meeting and the club, with its location as the note. So it comes under the bell when due, pops up as a notification on the computer, and goes in the member's reminder emails if they said yes (see **Reminder emails**).
- **Following changes:** a moved meeting moves its reminder, and a cancelled one or one the member was taken off goes. One marked done stays done, unless the meeting moves. A club that can't be reached keeps what it had. No new tables: reminders are the local database's `Notifications`, with a key made from the connection, the meeting and its time.

## Training flights in the app

**Training** on a club's page (after Races; training design, 15 Nov 2026) lists the club's training flights from 30 days back, read live from the server (`GET /api/v1/clubs/{id}/training`). Officials plan them on the server's pages, and the page links there.

- **Booking:** while booking is open, the member books how many birds they're sending, changes it or withdraws (`PUT` / `DELETE …/training/{flight}/basket`). That number is the only thing about training that leaves the computer (L-46). Once basketed, only the officials change it.
- **After liberation:** the time, and how far the liberation point is from this loft and which way, worked out on the computer; the server isn't asked where the loft is. An official also sees each member's basket.
- **Add to my training log** copies a basketed flight into the member's own records as a toss, keyed by the connection and the flight, so doing it again updates the same toss. Nothing about their birds goes back.
- **Reminders:** with the connection check, each coming flight the member booked becomes a reminder (`NotificationType = ClubTraining`) at 18:00 the evening before, and once liberated a line under the bell with the time; a moved or cancelled flight, or a withdrawn booking, follows, as meetings do. No new tables.
- **A server before 1.0.2** has no training and answers 404: the page says the club's server needs updating, and the sync goes on quietly.

## The bulletin board in the app

**Club → Bulletin board** lists the posts that reached the member's clubs, from every server they're signed in to, newest first (owner's request, 9 November 2026); a club's own **Bulletin board** (`club/{id}/bulletin`) lists only that club's. Posts are notes on a board, as many across as fit (owner's request, 10 November 2026): each shows who it's from and when, its first picture and its first lines (plain words), and **Read it** opens the whole post in a popup (owner's request, 12 November 2026): the club's mark, the subtitle as a lead, the formatted words (`RichText`'s allow-list of basic elements and the CSS that changes only how words look, cleaned again by the app and shown element by element), its **Links** (owner's request, 12 November 2026: each the words to show and the site's name as the address has it, opening in the web browser; only an absolute `http` or `https` address with no name or password in it, checked again by the app with `RichText.WebAddress`), and its pictures in a grid: one whole, two side by side, more in rows of three. A picture opens in a **lightbox** at the size of the window: how many there are, **Previous** and **Next** (and the arrow keys) going round, **Close** (and Escape, which closes only the lightbox); everything behind it is out of reach while it is open, and closing it gives the keyboard back to that picture. When the club ticked **Members can download the pictures**, each picture, and the lightbox beside **Close**, has **Download**, which saves it through Windows' Save dialog under a name of the app's own (`Bulletin picture {date} {n}.jpg`), never one from the post. A post from an older server shows its plain words, with no download and no links. Pictures load after the words; a post someone was told about opens by itself; **Show older posts** fetches more. Read live and never kept on the device, so it works only online.

- **Told under the bell:** with the connection check, new posts become lines under the bell (`NotificationType = ClubBulletin`), each once, leading to the post. Nothing pops up on the computer for them. The time of the last look is kept per server (`AppSettings` key `Bulletin.SeenUntil.{server}`), so a line cleared stays cleared.
- **Settings → General → Club notifications:** for each server, **Email me about club meetings** and **Tell me about new bulletin board posts**. Kept on the server, so they follow the member.

## Public in the app

**Club → Public** (owner's request, 20 December 2026) is the Club group's fourth page, after Upcoming races, shown once a club is connected like the other two. It is the read-only, server-wide side of the clubs, apart from **My clubs**: the races, results, clubs and news that the clubs on the person's server share with everyone signed in. The server decides what is in each list (`PigeonRacers_ClubServer_DB_Design.md`, **Public**); the app only shows it. Nothing there can be changed, and the only action is downloading a result.

- **One page, four tabs,** each its own address: **Races** (`club/public`), **Results** (`club/public/results`), **Find a club** (`club/public/clubs`) and **Bulletin board** (`club/public/bulletin`). Its heading is **Public**, over "Races, results, clubs and news that the clubs on your club's server share with everyone signed in. You can read and download results; nothing here can be changed."
- **Who:** the server lets in an active member of an active club, an official or a server admin, and checks on every request. Someone no club has approved yet reads "Public opens as soon as a club's officials approve your request to join." A server the person is signed out of shows the usual **Sign in to …** line.
- **One server at a time:** someone with clubs on more than one server chooses with a **Server of** select in the filter card, each choice the person's clubs there joined by "and" ("Midlands FC and Border RPC"). It shows only then; otherwise there is no such control.
- **Races:** the races to come that clubs share, soonest first, under **Races to come**: Date, Race, Club, Liberation point, Status, Entries, Tags and, for a race the person's own club may enter, a white **Open the race** ("Opens this race in your club's pages, where you enter your birds"), with a search, **Club** and **Status**. A race's name opens its club's own race page when the organiser is one of the person's active clubs on that server, or the race is open to every club on the server; otherwise it is plain text, with no button. There is no second way to enter a race. Nothing shared yet reads "No races shared yet": "A race shows here once its club shares it with the other clubs on this server." No **Export**.
- **Results:** Past results for the whole server, searched, filtered and listed as a club's Past results. An opened result has **Export** (CSV or JSON) and **Download PDF**, the page printed as My races has it (`IPdfPrinter`). Its coefficients read at the scale Past results uses, the board's scale of the person's own club on that server (the first of their active clubs by name), so a result reads the same in both places.
- **Find a club:** under **Clubs**, with its count: Club, Kind, Country, Contact, Tags and a button, **Ask to join**, which starts My clubs' **Add a club** with the club's address filled in; joining still waits for an official's approval. A club the person belongs to is tagged **Your club**, one they have asked to join **Waiting for approval**, and neither has the button. Contact reads "Not shared" unless the club's officials ticked it on the portal. No **Export**.
- **Bulletin board:** the posts clubs ticked **Also show under Public**, as notes with **Read it**, like the Bulletin board page: the title, subtitle, club, date, the formatted words (through `RichText`, as any post) and the links. Never pictures: a post that has some says "This post has pictures for the club's own members." While a search is on, a muted line under the list says "Search looks through the 500 newest shared posts." Nothing shared yet reads "No posts shared yet": "A post shows here once its club shares it with the other clubs on this server." No **Export**.
- **More of a list:** each list comes a page at a time: **Show later races**, **Show older races** (Results, and a club's own Past results), **Show more clubs**, **Show older posts**, and **Show more birds** for an opened result's next lines, offered only when the lines just read were a full page (1,000). While there is more, a list's count is the rows shown so far. A reply that a newer search, filter or server choice has overtaken is dropped, and choosing another server clears the tab at once.
- **What the app asks, and when:** `GET /api/v1/public/races`, `/results`, `/results/{raceId}`, `/clubs` and `/bulletin` (`ClubClient.PublicRacesAsync`, `PublicResultsAsync`, `PublicResultAsync`, `PublicClubsAsync`, `PublicBulletinAsync`). It asks once per server address, however many clubs the person has there, and only on the person's own action: opening a tab, a filter, or asking for more. Nothing is added to the 5-minute connection check, and a server without an active, signed-in connection is never asked, since refusals there would feed the server's permission alert.
- **Nothing is stored:** no table, no column and no setting. The lists are read live.
- **When it can't:**
  - **Offline:** the page opens and says so, in the page's usual notice; nothing fails.
  - **An older server** has no Public and answers 404 to a list: "Public isn't on this club's server yet: it needs a newer version. Ask the club's officials to have the server updated. Your club's own pages work as before." A 404 for one result means it isn't published, never an older server.
  - **Refused** (403): "Public opens as soon as a club's officials approve your request to join."
- **A result's export** is the house `ExportPopup` with `ExportService.Table`, kind `publicResults`: "Export the result", "One row for each bird on the result.", and a file named by the race, the club, the date and "result", such as `Bloemfontein Rand Flyers 2026-03-14 result.csv`.
  - **Every line:** the file holds the whole result, read from the server a page at a time until a page comes back empty, up to 50 requests (49,000 birds); past that it stops as a failed page does.
  - **All or nothing:** if any page fails (offline, too many requests, anything), it stops with a notice and writes no file, never a short one that looks whole.
  - **Download PDF** prints every line too, read the same way.
  - **Import refuses the kind** with a club's other lists (`ImportService.ClubLists`): the result is kept on the club's server.
- **The two ticks** (a post's **Also show under Public**, a club's **Show the email, phone and website under Public**) are set on the portal. The app sets neither.

No device tables are needed.

## Members: erase and move

On the Members page each person has **Move** and **Erase**. Only a server admin can do either, so an official's asks one; a server admin's opens it on the server's pages.

## Security and privacy

1. **Transport.** HTTPS only (database check, and one check that every request passes, so nothing is sent to any other kind of address). Certificate checks are always on, with no "ignore certificate errors" switch in shipped builds. A redirect is never followed: a club server's API has none, and one could carry a password or a token to an address the member didn't choose.
2. **Signing in.** Two-step verification is required for ClubOfficials and server admins, and **Remember me** is capped at 30 days (see **Signing in**).
   - **Tokens:** a short-lived access token in memory. A refresh token, kept in the secure store only with **Remember me**, otherwise in memory.
   - **Never stored:** tokens never go in SQLite, backup files or logs.
   - **Ended:** tokens are deleted on sign-out and disconnect, and the server can revoke them.
3. **The server decides.** Every request is authorised on the server (membership active, role, race state, checkout, licence). The local `Role` and `MembershipStatus` only change what the menu shows. Editing them in the SQLite file unlocks nothing.
4. **Blazor Hybrid WebView.** Live pages are the app's own Razor components, filled with JSON from the club API.
   - **No remote pages:** the WebView never navigates to the club server or any other remote page.
   - **External links:** they keep the default behaviour of opening in the system browser. `UrlLoadingStrategy.OpenInWebView` is never set for remote addresses.
   - **Server text** is shown as plain text, never through `MarkupString`. A bulletin post's formatting is the one exception to plain text, not to the rule: the app reads it with `RichText` into its allow-list and shows it element by element (`RichTextView`), whatever the server sent, with its cleaned styling (the app's own header allows inline styles); its words hold no links. A post's **Links** become links only when each is an absolute `http` or `https` address with no name or password in it, and open in the browser (L-17).
5. **Club data is untrusted input.** Size, format and count limits, request timeouts, and friendly errors instead of crashes.
   - **Replies** are held to 1 MB and 30 seconds. The two files a member asks for (**Download my data**, a club's export) are read as they arrive, up to 100 MB and ten minutes.
   - **Logos:** the one thing kept from a club's server, and only as a PNG of at most 1 MB under a name of the app's own (see **Club logos on this computer**; L-45).
   - **Links:** a club's website or a meeting's online link becomes a link only if it is a whole `http` or `https` address, an email address only if it is a plain address, and a phone number only if it is digits with the usual spaces, brackets and dashes. Windows opens whatever a link names, so anything else is shown as text.
6. **Offline results are tamper-evident.** Raw device times, `RecordedAtUtc`, a per-entry `EntryMac` keyed by a server-issued checkout key, plausibility checks on the server and a server-side audit log. This doesn't stop a dishonest official who holds the key, but it detects anyone else editing the file or a backup.
7. **Backups are data, not code.** JSON with a hash, never executed, written atomically, with safe file names.
8. **Privacy.**
   - **Registering a bird** sends only the fields the club needs (ring number, sex, colour, ring year and any federation loft number). Never notes, money, or the loft address unless the club requires it for distances.
   - **Consent** is versioned.
   - **Other members' names** on an official's device are limited to the race being clocked, and are deleted by **Finish and clear**.
   - **Reminders** go to a club server only after the member says yes, and only their words and times (see **Reminder emails**).
9. **Lost device.** A club official can end the device's sign-in sessions and release its checkout from the server, after which syncs from that device are refused.
10. **Logs** never contain tokens, member names or arrival times.

The full, tickable list is in `PigeonRacers_Security_Checklist.md`.

---

## Sync direction, at a glance

| Table / data | Direction |
|---|---|
| `ClubConnections` | Connection facts stay local. Four membership fields and the session end date come from the club. |
| `PigeonAttributeOptions` | Pull only, club → device. |
| `OfflineRaceSessions` / `OfflineRaceDayEntries` | Local while offline. Pushed on a manual **Sync** (repeat-safe and stale-safe), then cleared by **Finish and clear**. |
| Backup `.json` files | Written when the official chooses, read only by **Import**. |
| Upcoming reminders | Push only, device → the one server the member said yes to, whenever they change (see **Reminder emails**). |
| Club logos | Pull only, club → device, kept as pictures; asked about at most once a day (see **Club logos on this computer**). |
| Training flights | Read live, never stored, except as the member's own reminders and the tosses they add to their log. One number pushed: the birds they book. |
| Public (shared races, results, clubs and posts) | Read live, on the person's own action, never stored. Nothing pushed. |
| Everything else (profile, registration, races, results, own entries) | Not stored. Shown live. |

---

## Open decisions

1. **Registering a new bird offline on race day.** It needs its own verification story.
2. **Several devices clocking for one club in one race** (for example a big marking station). The server allows one checkout per race for each club. Allowing more needs server-side conflict review per entry.
3. **How long backups are kept.** Suggestion: remind the official to delete the file 30 days after the results are finalised.
4. **Club values the club later removes.** They are kept locally (harmless). Revisit only if it causes confusion.

---

## Change log

Newest first.

### 2026-12-22 — Public's words and Open the race, a club result's figures (21 Dec 2026, decided for William while he was away; batch A5)
- **Public:** Races' **Open the race**; the bulletin search's line on the 500 newest posts; the words for waiting for approval, an older server, the **Server of** choice and the empty Races and Bulletin board (C/F5); a result's state reads Final or Provisional everywhere.
- **A club result's speed** shows to three decimals on the app's club pages fed by a server and in their CSV, JSON and PDF, and its distance is rounded once, in decimal, a half away from zero (`Units.DistanceForFile`, `VelocityForFile`), so a page and its file agree (256 004.50 m is 256.005 km on both; the page had 256.005 and the file 256.004). The app's own races keep two decimals.

### 2026-12-21 — After the reviews of Public
- **A club result's coefficient** reads the same on its page as in its file, on a club's race page, Past results, Other servers and Public: two decimals, a half rounded up as the server's own pages do (first of 65 birds is 15.39 per 1,000 in both). A figure no server can keep can't stop an export.
- **A CSV cell:** the wide (full-width) forms of the four signs (`=`, `+`, `-`, `@`), which a spreadsheet on East Asian settings reads as the signs themselves, are guarded as the plain signs are (the entry below). Every export of the app.
- No table or column changes.

### 2026-12-20 — Public in the app (owner's request)
- **Club → Public** joins the app's **Club** group, after **Upcoming races**: one read-only page with four tabs (Races, Results, Find a club, Bulletin board) for what the clubs on the person's server share with everyone signed in (**Public in the app**). Decided by the product and architecture deciders at the owner's request.
- **Read live** from `/api/v1/public/...`, once per server address and only on the person's own action; nothing is stored on the device, and nothing is added to the connection check. Someone with clubs on more than one server sees one server at a time.
- **A result can be exported** there (kind `publicResults`, every line or no file) or saved as a PDF; Import refuses the kind. **Ask to join** starts Add a club with the club's address filled in.
- **A club's Past results** come a page at a time (50 races, **Show older races**).
- **A result over 1,000 birds** is read a page at a time wherever one shows (a club's race page, Past results, Other servers and Public), with **Show more birds** on screen. Its export, its PDF and a race's import of placings read every line, or stop with a notice and change nothing; until now they held only the first 1,000 while looking whole.
- **A CSV cell on a computer whose list separator is ";"** (South Africa's): the apostrophe that keeps a cell from running as a formula also goes before a `=`, `+`, `-` or `@` that comes straight after a `;`, a tab, a line break or a quote inside a value, since a spreadsheet there starts a new cell at those. Only a negative figure, such as a southern latitude (`-26.2041`), is left alone: a phone number kept as `+27115550199` gets the apostrophe, or a spreadsheet would drop its plus and show it as a rounded number. Every export of the app.
- No table or column changes.

### 2026-12-20 — A page's word (the documents checked against the code, owner's request)
- **Training in a club:** the page says how far the **liberation point** is, as every page has since a fancier's feedback of 8 December 2026 (app `139fadf`); this document said release point. A word only: nothing in the design changed.

### 2026-11-19 — The members' menu order, Races and Members tabs, finding a bird by its ring (owner's request)
- **A club's menu** in the app, the members' view: Overview, Lofts and birds, Races, Training, Past results, Bulletin board, Meetings, Members (officials), About the club, Your account. The portal's officials' menu is unchanged.
- **Races** has tabs Racing, Offline racing (race days on this computer, signed out or offline too), Standings, Other servers (was its own menu entry) and Settings (officials). **Members** has **Kept by the club** (was The club's racers) just before The club, with a ? explaining it.
- **Lofts and birds, To verify:** Birds to verify and Lofts to verify are sub-tabs, each with a search and filters as Bird Data's.
- **Choosing a bird** anywhere in the app is a box that finds it by its ring number or name as you type (`BirdPicker`); on the portal, entering a member's bird finds it by ring, with its owner, colour and sex beside it.

### 2026-11-18 — Tabs on a club's pages, and Upcoming races (owner's request)
- **A club's pages with parts are tabs** (each its own address, the page loaded once): **Your account** (Your details, Password, Signed-in devices, Move your records), **Members** for officials (Everyone, Asking to join, Club officials, Suspended, Invited, as the portal's lists, then **The club**: its address, terms, logo and data export), **About the club** (Contact and hours, Rules, Policy, as the portal's) and **Lofts and birds** (Your loft, Your birds, Register birds, and **To verify** for officials). The portal's own **Your account** (Details, What you're told about, Signed-in devices), a club's **Members** and its **Birds** have the same kind of tabs.
- **Upcoming races** joins the app's **Club** group, after **Bulletin board**.

### 2026-11-17 — Remembered computers, as decided on 9 Nov 2026
- **Signing in:** a computer is remembered for 30 days for a server admin or a club official and 90 for everyone else, as the server design and the server have said since the owner's decision of 9 November 2026 (officials got the club admin's tools); this document still said 60 for an official. No table or column changes.

### 2026-11-16 — Training flights in the app (training design; the advisor's choices at the owner's request)
- A club's menu gains **Training** after Races: the club's training flights, a number of birds booked, the liberation with the distance from this loft, **Add to my training log**, and reminders (`ClubTraining`). See **Training flights in the app**. No new tables.

### 2026-11-12 — A bird handed over is retired in your clubs (owner's decision)
- **Linking your birds to the club register:** a bird sold, given, traded, lost or stolen is retired in each club by the owner's app, now or at the next connection; the new owner registers it again. No change to any table.

### 2026-11-12 — The forms' lists under Settings, Variables (owner's request)
- **Table 2:** `AttributeType` takes the device's own lists too (never sent by a club; a reply with one is refused); the built-in suggestions are stored once; *Unknown* is never kept from a club (see **Rules**).

### 2026-11-12 — Club logos kept on this computer (owner's request)
- **Club logos** show in the connection icon's list, and are the one thing from a club's server kept on the device: fetched once, then asked about at most once a day with their ETag, so an unchanged logo costs a short "not modified" (see **Club logos on this computer**, **Security and privacy 5**, and the sync table). The main decision says so. No device tables.

### 2026-11-12 — A post's CSS and its Links (owner's requests)
- **The bulletin board:** a post's words keep the CSS that changes only how words look, and no links; its **Links** show under the words, each checked again and opening in the web browser (see **The bulletin board** and **Security and privacy**). Nothing changes on the device.

### 2026-11-12 — My clubs as a grid, and a post's formatting, pictures and lightbox (owner's requests)
- **My clubs:** a grid of cards with the club's logo or initials on top (table 1's screen). **The bulletin board:** the post's formatting, its pictures in a grid, the lightbox and downloading when the club allows it (see **The bulletin board in the app**; Security and privacy 4). No change to any table.

### 2026-11-12 — The app's audit: the connection to a club (owner's request)
- **Security and privacy 1 and 5:** one check that every request passes sends nothing except over https; redirects are never followed; a club's export and Download my data come down up to 100 MB (they failed past 1 MB); signing out while a call waits is an answer, not an error; what a club sends becomes a link only when it is a plain web address, email address or phone number (L-26, L-27). No change to any table.

### 2026-11-11 — The rest of the club pages' forms as popups (owner's request)
- **A club race's page:** entering birds, liberating, correcting the liberation time, reopening final results, night hours, entries from other servers, declining a request, an arrival and a clock's variation are popups, each showing its own problem. **The club's register:** correcting, a new owner, retiring and adding to a pick list. **Other servers' races:** asking to enter and reporting an arrival. No change to any table.

### 2026-11-11 — Your own picker values, and eye colour as free text (owner's request)
- **Table 2:** a colour, strain or eye colour typed in the bird form is offered as "Add … as a new colour"; once the bird is saved it is kept as your own value (`Origin = Local`). The lists offer the suggestions, then clubs' values, your own and those already on birds. Eye colour is free text like the others (local design table 1). No change to any table.

### 2026-11-10 — The club pages in the new look (owner's requests)
- **Every club page** has a title with what the page is for, and uses the whole width. **New race, Add a station, New standing, Add a member and Add a racer** are popups, each showing its own problem.
- **Export** (CSV or JSON): the club's races, its members (email addresses, phone numbers and addresses only when ticked in, L-06) and the result sheet that is shown.
- **The bulletin board** shows posts as notes on a board, each opening to read in full (see **The bulletin board in the app**). No change to any table.

### 2026-11-09 — My clubs, and a club's own menu (owner's sketch)
- **Club** in the sidebar holds **My clubs** (was Your clubs), **Bulletin board** and **Upcoming races**, without an entry for each club. Inside a club, its own menu comes over the sidebar, which shrinks to its icons (see the Club menu table). A club's bulletin board has its own address, `club/{id}/bulletin`.

### 2026-11-09 — The bulletin board, Are you going?, and erase and move (owner's requests)
- **The bulletin board** in the app, and its posts under the bell. New `AppSettings` key `Bulletin.SeenUntil.{server}`; no new tables.
- **Are you going?** in a popup and on the Meetings page; someone who said no isn't reminded.
- **Club notifications** in Settings → General: meeting emails and bulletin board posts, per server.
- **Move** and **Erase** on the Members page.

### 2026-11-09 — About the club, and meetings (owner's requests)
- **About the club** and **Meetings** on each club's page, and the club's logo and slogan at its top.
- **Joining shows the club's policy and rules** before agreeing, and terms that changed link to them.
- **Meetings become reminders** on the computer, following a move or a cancellation.

### 2026-11-09 — Club officials and suspending (owner's decisions)
- **A club's roles are `Member` and `ClubOfficial`:** officials have what club admins had, and only a server admin chooses them, so the app no longer sets roles.
- **Suspending** asks for a reason in a popup; a suspended member sees the notice and **Download my data**. **Your account** has an address.

### 2026-11-05 — Reminder emails from the club server (owner's decision)
- **Reminder emails:** asked once after the first sign-in to a club; with a yes the app sends its upcoming reminders to that one server, which emails them before each is due. Changed in **Settings → General**. See **Reminder emails**.

### 2026-11-05 — Removing a club from this computer (owner's request)
- **Remove**, only while signed out: the club goes to the Bin and can be restored; removed for good, its connection row goes and its picker values stay as your own. See *Removing a club from this computer* under table 1.

### 2026-11-05 — Your clubs, and a page for each club (owner's design)
- **Your clubs** follows `PigeonRacers Your clubs.pdf`: a card per club with where it stands, and **View club**. Signing in comes back to the list. Each club has its own page (`club/{id}`), which the side menu's entry for it opens.
- **Adding a club** asks for the code only when the sign-in's own code is more than 10 minutes old.

### 2026-11-05 — Connecting with the club's address (owner's decision)
- **One box, the club's address,** replaces **I have a join code** and **I was invited**. The app splits it into the server (`ClubServerUrl`) and the club's part. Confirming an email signs straight in. Officials see the address under **Members**, in place of making a new join code.
- **The sign-in screens** fill the window with the panel centred.

### 2026-11-05 — New sign-in screens, and clock variation (owner's decisions)
- **The screens** follow `PigeonRacers Sign-in.pdf`: the Club page's steps are white cards over a random photo, with the address shown and **Change**, the eye and live password checks.
- **Help opens as a popup** everywhere: the top bar's, **Help with your code**, and **Where do I find the server address?**
- **Remembered computers:** 30, 60 or 90 days by role.
- **Clock variation:** officials list the members in a club race and record each one's clock (server design, table 42).

### 2026-11-04 — The code in a popup, remembered computers, and race options (owner's decisions)
- **Signing in:** the authenticator code is asked for in its own popup. It replaces the earlier rule of a code at every sign-in with no "trust this device": a computer is remembered for 90 days from a code, and adding a club asks for the code again.
- **Coefficients:** a club's officials choose per 100 or per 1,000 birds beside the board setting; the club's pages show the club's choice.
- **Night hours:** an official sets them on a race until the results are final (server design, `Races.RulesJson`). Closes the open decision on night neutralisation.
- **Add to my race records** on a club race's page copies the race and your birds into your own races (local design, **Linking the race log to club races**).

### 2026-11-04 — Added to a club, moving an account, and the connection button after signing in
- **A club that added you** (the server design's **Putting someone straight into a club**) shows on the Club page with its terms, **Agree** or **I'm not a member**, like an invitation; also before any club on that server is saved here, since signing in while connecting shows such clubs first. A club's admin adds someone with an account under **Members**.
- **Your account, Move your records to another account:** the other address and this account's password, then the code sent to that address; open and recent moves both ways, with **Cancel** (the server design's **Moving an account**).
- **The connection button** checks a club's server as soon as you sign in or out, or connect a club, not only every 5 minutes; before, it stayed offline after signing in until the next check.

### 2026-11-04 — The connection button
- **The connection icon** in the top bar shows each connected club as **What the user sees** describes, each with its logo, or its initials when it has none (owner's request, 12 Nov 2026): signed in (until when, with Remember me), signed out with **Sign in to …**, or the club's server out of reach. It checks at start-up in the background, every 5 minutes, when the network comes or goes, and with **Check now**, and picks up a Remember me sign-in from the start. Each check asks about the logos of the clubs signed in to, at most once a day; **Check now** asks anyway.
- **Signing in 3 and 5:** a Remember me sign-in is forgotten only when the server refuses it, never because the server couldn't be reached, so starting the app offline keeps it. A refresh token is never sent twice: two pages refreshing at once would look like a stolen token to the server.

### 2026-11-04 — The club screens built
- **Connecting:** **I have a join code** and **I was invited** (email, emailed code, the club's terms, a password of the racer's own). **Forgotten your password?** on signing in.
- **The Club page** shows invitations from other clubs on the same server, to accept (agreeing to that club's terms) or decline, and a club's changed terms, with **I agree**.
- **Your account:** names, display name, phone, password, and **Signed-in devices** (sign out any other one).
- **A suspended member** sees why, the date their membership ends, what happens then and who to contact, with **Download my data**, and nothing else of that club (the server design's **Suspending a member**).
- **Your account** holds an address too. Their club's officials can change it and the phone number, on the server's pages, and the member is emailed.
- **For officials:** **Members** (join requests, including approving someone as a racer the club keeps; numbers; adding someone as a member; suspend with a reason, lift it, remove, join code, terms, logo and the club's data export; nothing about another official, which is for the server's admin), **Kept by the club**, a tab of Members (owner's request, 19 Nov 2026; was The club's racers, with a ? saying in full who they are and how a racer takes the profile over: their profile, invitation, lofts, birds and race entries), and **The club's register** (correct, new owner, retire, restore, and the club's pick lists). Owners report their own bird dead or lost under **Lofts and birds**.

### 2026-11-03 — QR code decided
- **Signing in:** the authenticator key is shown as text and as a QR code made by the server with QRCoder, the approved exception (William, 3 Nov 2026). Open decision 6 is closed.

### 2026-11-02 — Per-server licence banner, and offline ring corrections
- **Club menu:** the club-level payment rows were removed, because licensing is per server. One row covers a server whose licence isn't active, whatever the reason.
- **Linking birds:** a ring correction made offline is found by comparing on the next connection, and the owner chooses what to keep. Nothing is stored on the device.

### 2026-11-02 — Clubs on a shared server, monotonic clocking and bird links
- **`ClubConnections`:** `OrganizationId` added, and the unique key is now server address + club, because one server can host several clubs. Connections to the same server share one sign-in and one refresh token.
- **Clock accuracy:** each arrival also records a monotonic timer, and each session its anchors. Windows correcting its clock on reconnecting can no longer skew the corrected times. Backup files move to format version 3; version 2 files still import, and their arrivals use the wall-clock method and go to review.
- **Linking birds:** the server keeps the local `Pigeons.Id`, so a corrected ring number no longer breaks the link.
- **Join and invite states:** the Club menu shows a pending request and invitations.

### 2026-11-02 — Linked servers and the server licence
- **Races on linked servers:** live pages for other servers' races, entry requests, and outside results on the bird's history. No device tables changed.
- **Club menu:** a read-only banner when the club server's own licence has lapsed.
- **Lost phone:** two-step resets go to the server's admin, because clubs may now host their own server.

### 2026-11-02 — Two-step sign-in, Remember me and clock models
- **New section, Signing in:** email and password plus a 6-digit authenticator code (TOTP). Required for Admins, ClubOfficials and staff, optional for members, with 10 recovery codes.
- **Remember me:** keeps you signed in for at most **30 days from signing in**, then you sign in again. Without it, the sign-in ends when the app closes. New column `ClubConnections.SessionExpiresAtUtc`.
- **Clock catalogue:** `OfflineRaceSessions.ClockModelId` (from the local design's clock catalogue) replaces the free-text device model, and clock detection fills it in.

### 2026-11-02 — Licence banners
- New rows in **When the Club menu shows** for "payment overdue" and "subscription lapsed (read-only)".

### 2026-11-02 — Server design written
- `PigeonRacers_ClubServer_DB_Design.md` now holds the server side.
- Offline checkouts are one per race **for each club**, so in a federation race every member club clocks its own birds.

### 2026-11-02 — Review of the first design (v1 → v2)
The first design document has since been removed. These 25 findings are what the review changed.

| # | Area | Problem in the first design | Fix in this design | Severity |
|---|---|---|---|---|
| C-01 | Security | Restoring a `.sql` backup means **running SQL from a file the user picked**. An edited or crafted file could run any statement against the whole local database, personal pigeon records included. | Backups are **JSON data files**: parsed, checked and inserted with parameters, never executed. | Critical |
| C-02 | Logic | The Club menu is hidden while offline, but offline race day and backup recovery are club features needed exactly when there is no connection. | New visibility rules. The menu stays when a club is connected, and offline features always work. | High |
| C-03 | Logic | Correcting a clocked time after a sync never sent the correction (`SyncedAtUtc` stayed set). Changing the clock offset after a partial sync left the server with uncorrected times. | Any change clears the synced marker. Offset changes re-send the whole session. | High |
| C-04 | Logic | "Upsert by `Id`" makes a repeated sync safe, but re-importing an **old** backup could overwrite newer results on the server. | Each time carries `RecordedAtUtc`. The server keeps the newer value and flags conflicts for review. | High |
| C-05 | Logic | Two officials could take the same race offline on two devices. Their syncs would silently overwrite each other. | The server issues one **checkout** per race for each club (`CheckoutId`). | High |
| C-06 | Security | Offline times sit in an ordinary SQLite file until sync and then become official immediately. Anyone with the file could change them unnoticed. | Raw times, a per-entry signature (`EntryMac`), server-side plausibility checks and an audit trail. | High |
| C-07 | Function | The clock correction's sign (+/−) was undefined. Only a manually typed offset existed. A single device reading at the start can't measure drift. | The offset is **measured** against the server at download and again at sync, with a defined sign. The server spreads the drift across the session. | Medium |
| C-08 | Function | A backup restored on a new device, or after reconnecting (a new `ClubConnections` row), fails because its `ClubConnectionId` doesn't exist there. | The backup identifies the club by server address + racer ID and is matched to the current connection on import. | Medium |
| C-09 | Security | The locally cached `Role` decides who sees official features, and it's just a value in a local file. | Role is a display hint only. The server checks every action. | Medium |
| C-10 | Security | No HTTPS rule and no address normalisation (`/` at the end, upper-case host) for `ClubServerUrl`. | HTTPS only, normalised, enforced by a database check. | Medium |
| C-11 | Security | "Rendered live" didn't say how. Loading club web pages into the Blazor WebView would give remote content a path to the app's native code. | Live pages are the app's own components fed by JSON. The WebView never navigates to remote pages. | Medium |
| C-12 | Privacy | Backup files hold other members' names and race times and "stay on disk permanently". | A warning when saving, deletion from the History page, and a reminder once results are final. | Medium |
| C-13 | Logic | Disconnecting from a club with unsynced official results was allowed. | Blocked until the results are synced, or exported and deliberately discarded. | Medium |
| C-14 | Simplicity | `OfflineRaceClockSettings` is a mandatory one-to-one table, so it was always created together with its session. | Its columns are merged into `OfflineRaceSessions`. | Low |
| C-15 | Function | `StationName/Latitude/Longitude` had no types. Snapshot fields were combined in one row. `RingNumber` was optional, though it's how officials find a bird. | Typed, split, and `RingNumber` required. | Low |
| C-16 | Function | `COLLATE NOCASE` folds only the ASCII letters A–Z, so `Müller` and `MÜLLER` count as different values. | New `ValueKey` (normalised, case-folded) carries the unique rule. | Low |
| C-17 | Security | Values pulled from a club were not validated. | Length, character and count limits. | Low |
| C-18 | Privacy | Consent recorded a time but not **what** was agreed to. | New `ConsentVersion`. Re-consent when the club's terms change. | Low |
| C-19 | Logic | Open question: what happens to club-origin attribute values after disconnecting. | Decided: keep them. | Low |
| C-20 | Logic | Nothing stopped the same bird appearing twice in one offline session. | Unique `(OfflineRaceSessionId, RegisteredPigeonId)`. | Low |
| C-21 | Friendliness | The session lifecycle was spread across five timestamps with no written states. | A named state flow, "Finish and clear", reopening clocking, a race banner on the clocking screen and a friendly sync summary. | Low |
| C-22 | Function | `LiberationTime` was a time of day only. | `LiberationAtUtc`, matching the local design. | Low |
| C-23 | Function | Backup file names came from race names (which can contain `/`, `:` and so on), and files were written in place. | Safe file names and atomic writes. | Low |
| C-24 | Friendliness | `LastSyncedAtUtc` didn't say what was synced. `ArrivalTimeClocked` didn't say it was uncorrected. `DeactivatedAtUtc` duplicated "the row exists". | Renamed: `MembershipRefreshedAtUtc`, `ArrivalAtDeviceUtc`. Removed: `DeactivatedAtUtc`. | Low |
| C-25 | Consistency | Whether the entry and clock tables were soft-deletable was not stated. | Stated: none of the offline tables are. | Low |
