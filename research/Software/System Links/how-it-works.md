# How servers link and exchange data

**IDs** are SL-01 – SL-06. **Sources** are listed in [../SOURCES.md](../../SOURCES.md). Accessed 30 November 2026.

## 1. Three ways to connect servers

```
 Pairs (PigeonRacers)        Open federation (ActivityPub, Matrix)     Central hub (a national database)
   A ──login── B                 A ─── B                                   A ─┐
   │                             │ ╲ ╱ │   any server can reach             B ─┼──► Hub ──► results, awards
   └──login── C                  C ─── D   any other, unless blocked       C ─┘
 each pair agreed by both admins
```

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| SL-01 | **Open federation:**<br>• **ActivityPub:** servers deliver activities to other servers' inboxes; "delivery SHOULD be performed asynchronously, and SHOULD additionally retry delivery to recipients if it fails due to network error".<br>• **Matrix:** homeservers push "Transactions" to each other over HTTPS (`PUT /_matrix/federation/v1/send/{txnId}`).<br>• **A central hub** is the other common shape: NPO's planned digital chain from registration to results (S26), and the AU's national database of results and awards (S37). | S162, S160, S26, S37 | Verified (S162, S160, S26); Secondary (S37) | **Pairs of equals:** "Club servers can connect to each other **as equals**", one login per direction, any number of pairs (`ClubServer_DB_Design.md:1782-1785`) | Match: a deliberate choice. Pairs give each admin control; a hub would suit a federation running one server for all its clubs |
| SL-02 | **Push or pull:** ActivityPub and Matrix **push** each change as it happens. In Matrix, "The sending server must wait and retry for a 200 OK response before sending a transaction with a different `txnId`". | S162, S160 | Verified | **Pull for reading:** boards fetched live, results every 5 minutes, request status every 15 minutes. **Push** only for entry requests, withdrawals, arrival reports and erasures (`ClubServer_DB_Design.md:1813, 1826, 1833, 1861`) | Match. Pulling suits a small number of links and keeps the host in charge. See SL-42 – SL-44 for making it cheaper |

## 2. Identity and trust

| ID | Claim | Sources | Confidence | Your design says | Design check |
|---|---|---|---|---|---|
| SL-03 | **Every server and object has a stable identity:**<br>• **ActivityPub:** objects "MUST have unique global identifiers".<br>• **Matrix:** names a server by its DNS name, and its keys by an ID ("`ed25519` being the algorithm and `0ldK3y` being the version").<br>• **NodeInfo** publishes a server's software and version at `/.well-known/nodeinfo`. | S162, S160, S163 | Verified | `GET /links/v1/meta` "returns the other server's name, version and supported link versions" (`ClubServer_DB_Design.md:1798`). Links are keyed by `PeerBaseUrl`, and copied rows by the peer's own IDs within the link (`RemoteRaceId`, `RemoteRequestId`) | **Check:** `meta` has no **server ID**. Publish a stable server ID there; which ID to use is open. Then a peer that moves to a new address can be recognised, and a different server answering at the old address is noticed instead of trusted |
| SL-04 | **How trust starts:**<br>• **Matrix:** any server may federate. Requests are signed with keys the server publishes; "Server ACLs" can deny a server access to a room.<br>• **Mastodon:** admins **block** whole domains, with severities such as "Suspend". | S160, S164 | Verified (S160); Secondary (S164) | **Opt-in pairs only:** an admin adds the peer; a random 256-bit login is shown once, kept as a hash, and passed "by a separate channel, such as a phone call"; certificates are pinned for IP addresses (`ClubServer_DB_Design.md:1792-1800`) | Match: stricter than open federation. Nothing links without both admins |
| SL-05 | **How trust ends:** Matrix ACLs deny a server, and Mastodon admins defederate (SL-04). | S160, S164 | Verified (S160); Secondary (S164) | **Disconnect:** both logins revoked, live access ends at once, copies frozen. **Regenerate:** the old login stops at once (`ClubServer_DB_Design.md:1802-1807, 1837-1842`) | Match |
| SL-06 | **Check an object against its origin:** a receiving server "should dereference the `id` both to ensure that it exists and is a valid object, and that it is not misrepresenting the object" (ActivityPub). | S162 | Verified | "**The host owns the result.** The bird's home server pulls it back" (`ClubServer_DB_Design.md:1789, 1833`) | Match: the copy always comes from the owner |
