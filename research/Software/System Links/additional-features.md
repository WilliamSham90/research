# System links: additional features

Features other federated systems use, and whether each fits PigeonRacers.

**IDs** are SL-80 – SL-89. **Sources** are listed in [../SOURCES.md](../../SOURCES.md). Accessed 30 November 2026.

**"Fits your decisions?"**
- **Yes:** fits what's already decided.
- **Already have:** the design does it.
- **Conflicts:** would undo a decision you've made.

| ID | Feature | What the sources say | Sources | Confidence | Fits your decisions? | Notes |
|---|---|---|---|---|---|---|
| SL-80 | **Signed result sheets** (the host signs its final sheet; the copy stays checkable later) | Matrix signs JSON objects with server keys, and other servers verify them with those keys. | S160 | Verified | **Yes** | A frozen copy after disconnecting (`ClubServer_DB_Design.md:1840`) could still be **proved** to be the host's. Uses .NET's built-in `ECDsa` (first-party) |
| SL-81 | **"Result changed" notices** (push), with polling kept | Standard Webhooks: `webhook-id`, timestamp, signatures, retries; ActivityPub: asynchronous delivery with retries. | S171, S162 | Verified | **Yes** | Tells the home server at once when a sheet is published, corrected or reopened. Keep the 5-minute pull as the backstop |
| SL-82 | **A directory of servers that accept links** | NodeInfo publishes a server's software and version for discovery at a well-known address. | S163 | Verified | **Yes, opt-in only** | A list on pigeonracers.org of servers whose admins choose to appear (name, region, contact). No member data. Boards stay opt-in per club (`ClubServer_DB_Design.md:1815`) |
| SL-83 | **A link health view** (last contact, last error, versions) | NodeInfo publishes a server's software and version, so other servers can check what they're talking to. | S163 | Verified | **Already have** | `LastContactAtUtc`, `LastError`, and the `meta` test (`ClubServer_DB_Design.md:1798, 1876-1877`) |
| SL-84 | **Passing data on through a chain** (A shares with C through B) | Open federation spreads data across many servers. | S162 | Verified | **Conflicts** | "Only two things are ever copied", and each pair is agreed by its own admins (`ClubServer_DB_Design.md:1785-1787`) |
| SL-85 | **Standings across linked servers** (ace pigeon or World Best Pigeon figures that count outside races) | FCI World Best Pigeon results are gathered from many federations by a deadline (S11). | S11 | Verified | **Yes** | The design already lets outside birds count "only when a standing's rules say so" (`PROJECT_BRIEF.md:198`). An export in the FCI's shape would help federations |
| SL-86 | **Per-link rate limits** | OWASP API4:2023 Unrestricted Resource Consumption. | S116 | Verified | **Already have** | "size and rate limits for each link" (`ClubServer_DB_Design.md:1855`) |
| SL-87 | **A hub mode for a federation** (one federation server linked to all its clubs' servers) | A central hub is a common shape (SL-01; NPO's plan, S26). | S26 | Verified | **Yes, as many pairs** | Works today as pairs, with no new design: the federation's server links to each club server |
| SL-88 | **Planned login rotation with an overlap** | Multiple signatures "to support zero downtime secret rotation" (Standard Webhooks). | S171 | Verified | **Yes** | See SL-22. Keep "stop at once" for a leak |
| SL-89 | **Signed requests (RFC 9421) as `/links/v2`** | RFC 9421 is the current standard; Mastodon "strongly suggest[s]" it; Matrix signs every request. Benefits: no shared secret stored at the receiver, and replay limits through `created`, `expires` and `nonce`. | S165, S161, S160 | Verified | **Yes, later** | Each server publishes its public key through `meta` (checked against the pinned or trusted certificate), and signs with first-party ECDSA. Only worth doing if links grow in number; the current secret is sound (SL-20) |
