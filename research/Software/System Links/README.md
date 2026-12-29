# System links: research

How a server can link to other servers running the same software and exchange data (races, entries, results), checked against PigeonRacers' design. In the design documents this feature is called **Server links**.

- **Researched:** 30 November 2026, with Tavily (search and extract). The IETF RFCs were downloaded straight from rfc-editor.org.
- **Sources:** every URL is in [../SOURCES.md](../../SOURCES.md), section **System links** (S160–S180). Some earlier sources are reused (S11, S26, S37, S48, S114–S116).
- **The design it's compared with:**
  - `docs/PigeonRacers_ClubServer_DB_Design.md`: **Server links** (lines 1780–1990) and **The API** (around line 2227).
  - `docs/PigeonRacers_Server_Racing_System.md`: §7.5.
  - `docs/PigeonRacers_Club_DB_Design_v2.md`: **Races on linked servers**.
  - `docs/PigeonRacers_Security_Checklist.md`: §2.11 (checklist S-52 – S-56).
- "Checklist S-5x" means the security checklist; research claims here are **SL-xx**.
- The labels are the same as the rest of the research: **Verified / Secondary / Not found**, and **Match / Differs / Gap / Check / n/a**. "Fits your decisions?" in the features file works as before.

> **Reference designs, not recommendations.** ActivityPub, Matrix, NodeInfo and Mastodon are here to show how others solve each problem. Adopting one would break your first-party rule, the "live, not copied" rule, and "only the bird and the race are copied". The rows compare; they don't say "switch".

## Files

| File | What's in it | IDs |
|---|---|---|
| [how-it-works.md](how-it-works.md) | Ways servers link (pairs, open federation, a central hub), push vs pull, server identity, how trust starts and ends | SL-01 – SL-06 |
| [security.md](security.md) | Server-to-server sign-in (secret, mutual TLS, signed requests), replay, rotating logins, certificate pinning and shorter certificate lifetimes, SSRF and redirects, OWASP API risks | SL-20 – SL-28 |
| [data-exchange.md](data-exchange.md) | Versioning, idempotency, cheaper polling (ETags), back-off with jitter, an outbox for sending, who owns which data, error format | SL-40 – SL-47 |
| [privacy-and-governance.md](privacy-and-governance.md) | Sharing members' data between two operators, cross-border transfers (POPIA s72, UK GDPR), passing on corrections and erasures, disconnecting | SL-60 – SL-65 |
| [additional-features.md](additional-features.md) | Signed result sheets, push notices, a directory of servers, cross-server standings, planned login rotation with overlap, signed requests as a later version | SL-80 – SL-89 |

## The main findings

1. **Your design is a careful "closed federation".**
   - Pairs of servers link only when both admins agree, with credentials passed by phone.
   - Boards are live, the copies are minimal, the host owns the result, and erasure is passed on.
   - That's stricter than the open models (ActivityPub, Matrix), which let any server talk to any other unless blocked (**SL-01, SL-04**).
2. **Security checks to make:**
   - **Redirects:** .NET's HTTP client **follows redirects by default**, and OWASP says don't. The app already refuses them (`Club_DB_Design_v2.md:387`), but the server-link section doesn't say so. Check in code (**SL-25**).
   - **Pinning:** the design says "certificate's fingerprint" in one place and "certificate **key**" in another. OWASP prefers pinning the **key**, plus a backup pin. Public certificates drop to a **47-day** maximum by March 2029, so say what happens when a pinned peer renews (**SL-23**).
   - **Your other defences already match OWASP API10:2023:** HTTPS only, every request treated as untrusted, timeouts, size limits and the DNS-rebinding check (**SL-26**).
3. **Rotating a link login:** today the old login stops at once. That's right for a leaked secret, but a planned change could overlap the old and new logins, as webhook standards do. It's the same planned-versus-compromise split as for licence keys (**SL-22**).
4. **Cheaper, kinder polling:**
   - Use **ETags** (304 when nothing changed), as your club logos already do.
   - Honour `Retry-After` and **back off with jitter** when a peer is struggling.
   - Send every outgoing call through an **outbox** (**SL-42 – SL-44**).
5. **A stable server ID:** `/links/v1/meta` returns a name and version but no ID, and links are keyed by address. Publish a stable ID there so a peer that moves can be recognised, and a different server at the same address noticed (**SL-03**). Sending the server's hosting **country** in `meta` would help with point 6 (**SL-62**).
6. **Privacy across borders, in both directions:**
   - **POPIA s72** allows a transfer abroad with the person's **consent**. Your "member agrees" step provides that for **entries**.
   - **Board reads** also send the host's own members' names abroad, on the club officials' opt-in rather than those members' consent, so they need another route (such as an agreement between the operators).
   - **UK GDPR:** South Africa **isn't** on the UK adequacy list, so a UK server sending to a South African one needs safeguards or an exception.
   - **Article 19:** corrections, not only erasures, must be passed on.

   Not legal advice (**SL-61 – SL-63**).
