# Licence server: additional features

What licensing platforms commonly offer, and whether each fits PigeonRacers.

**IDs** are LA-50 – LA-58. **Sources** are listed in [../../SOURCES.md](../../SOURCES.md). Accessed 30 November 2026.

**"Fits your decisions?"**
- **Yes:** fits what's already decided.
- **Already have:** the design does it.
- **Conflicts:** would undo a decision you've made, so it's listed for completeness, not recommended.

| ID | Feature | What the source says | Sources | Confidence | Fits your decisions? | Notes |
|---|---|---|---|---|---|---|
| LA-50 | **Entitlements (feature flags in the licence)** | "Entitlements can be attached to policies and to licenses to grant named 'permissions' for things such as application features." | S106 | Verified | **Already have** | Plan flags in the signed licence, and optional `Features` / `PlanEntitlements` on the licence server (`PROJECT_BRIEF.md:210-211`) |
| LA-51 | **Webhooks from the licence server** (events such as a licence expiring soon) | Keygen sends events such as `license.expiring-soon`. Endpoints must answer `2xx`, redirects count as failures, there are 15 retries over about 3 days, and events are signed. "We **DO NOT** recommend relying on webhooks for events that are time-sensitive." | S105 | Verified | **Yes** | The licence server has **no email** (`Domain_Plan.md:142`), and the portal only polls `servers/list`. A signed call from the licence server to the portal (renewal failing, server activated, licence expiring, suspected copy) would let the portal **email the customer**. Make it retry, and keep polling as the backstop |
| LA-52 | **Offline (air-gapped) activation** | A request file exchanged for a signed response file "valid for a limited period" (Cryptlex); or a QR code read by a phone that activates for the machine (Keygen). | S108, S107 | Verified | Yes, but **low value** | Club servers serve members over the internet, so few are cut off. It may help one behind a firewall that blocks outbound calls to `licence.` |
| LA-53 | **A downloadable licence file** for manual renewal | Machine files "can be distributed using email or USB drives to air-gapped devices", each with its own TTL. | S102 | Verified | **Yes** | A staff-page or portal button "Download a 30-day licence" for a server that can't reach the licence server for a while, uploaded under **Settings → Licence**. Same signature, same checks |
| LA-54 | **Floating or seat licences, counted per machine or user** | Seats leased for a time and freed when not renewed (Cryptlex lease; LicenseSpring "floating timeout"). | S109, S110 | Secondary | **Conflicts** | You decided on one licence per server, covering every club, with no per-club licences or limits (`PROJECT_BRIEF.md:207`) |
| LA-55 | **Usage telemetry** (counting clubs, members or races to price by use) | Platforms offer "consumption-based" licensing. | S122 | Secondary (snippet) | **Conflicts** | Renewal deliberately sends only the program version (`ClubServer_DB_Design.md:694`) |
| LA-56 | **Self-service deactivation or transfer** | Platforms let customers free a seat or move a licence. | S102 | Verified | **Already have** | Portal **New code**: stops the current login, then re-activate (Portal §5) |
| LA-57 | **Heartbeat-based "dead machine" clean-up** | Dead machines are deactivated automatically. | S102 | Verified | n/a | The rotating login already catches copies (checklist S-65), and the staff page lists "no renewal for three weeks" (`Domain_Plan.md:140`) |
| LA-58 | **A planned key-rotation drill** | NIST: a signing key's maximum life is about 1–3 years (LA-26). | S120 | Verified | **Yes** | Rehearse the two-key change (checklist R-09) on the test licence server once, so the real rotation is routine |
