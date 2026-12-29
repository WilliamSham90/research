# Licensing API: research

How licence servers work, what good practice says, and what else they often offer, checked against the PigeonRacers licence server design.

- **Researched:** 30 November 2026, with Tavily (search and extract). The IETF RFCs and the NIST PDF were downloaded straight from rfc-editor.org and nist.gov.
- **Sources:** every URL is in [../../SOURCES.md](../../SOURCES.md), section **Licensing API** (S100–S121).
- **The design it's compared with:**
  - `docs/PigeonRacers_ClubServer_DB_Design.md`: **Signed licences** (lines 685–711) and **The licence server** (about line 2010).
  - `docs/PigeonRacers_Domain_Plan.md`: **The licence server** (lines 126–145).
  - `docs/PigeonRacers_Customer_Portal_Design.md`: **The licence server's private API** (section 7).
  - `docs/PigeonRacers_Security_Checklist.md`: S-49, S-50, S-51, S-65 and R-09.

## Files

| File | What's in it | IDs |
|---|---|---|
| [how-it-works.md](how-it-works.md) | Licence models, signed licence files with a lifetime (TTL), heartbeats, activation, offline activation, clocks, and how your design maps onto them | LA-01 – LA-09 |
| [best-practices.md](best-practices.md) | JWT rules (RFC 8725), the ES256 signature format, key IDs and rotation, key lifetime (NIST), Key Vault signing, OWASP API risks, idempotency, error format | LA-20 – LA-32 |
| [additional-features.md](additional-features.md) | Entitlements, webhooks to the portal, offline activation, a licence file for manual renewal, and the features that **conflict** with decisions you've already made | LA-50 – LA-58 |

The labels are the same as the rest of the research: **Verified / Secondary / Not found**, and **Match / Differs / Gap / Check / n/a** (see [../../README.md](../../README.md)).

## The main findings

1. **Your design follows the standard pattern.** The pattern is a signed, short-lived licence that the server checks offline with a built-in public key, renewed online well before it runs out. Keygen's own example of a licence file expiring every 2 weeks, so the user must go online every 2 weeks, is almost exactly your 14/30-day scheme (**LA-02, LA-03**). Your clock-rollback checks match the vendor's advice and are honest about the limits (**LA-07**).
2. **Check in code, because RFC 8725 requires it:**
   - Accept **only ES256** (in .NET, `ValidAlgorithms` defaults to *any*).
   - Give the licence its own `typ`.
   - Check the issuer (**LA-20 – LA-22**).
3. **Check the PHP signer's output:** an ES256 signature must be the **raw 64-byte R‖S**, while PHP's `openssl_sign` returns DER. When signing moves to Key Vault, Key Vault signs a **digest** you compute yourself (**LA-23, LA-24**).
4. **The documents describe two key-change procedures without saying which is which:**
   - **Planned:** the server design and checklist R-09 ship a new key ID one release early, so nothing breaks.
   - **After the key is taken:** the Domain Plan's "The risk, honestly" (line 144) says every server must be **activated again**.

   Name them as the planned and compromised-key procedures.

   NIST suggests a signing key lasts at most about **1–3 years**, so plan the rotation (**LA-25, LA-26**).
5. **The private API already does what OWASP's top API risk asks:** an object-level check on every call, with `accountId` and `404` (**LA-28**). It's also already idempotent through `orderId` (**LA-30**).
6. **Worth adding:** licence events pushed to the customer portal, so it can email customers about expiring or failing licences, since the licence server has no email (**LA-51**).
7. **Leave out:** seats and floating licences, usage telemetry and per-club licences all conflict with decisions you've made (**LA-54, LA-55**).
