# ASP.NET best practices: research

Current best practice for the whole PigeonRacers tech stack, checked against the design:
- .NET 10.
- Blazor Hybrid in WPF with WebView2.
- Razor components shared by the app, the browser preview and the server portal.
- EF Core with SQLite and SQL Server.
- The ASP.NET Core club server, and its hosting on Docker, IIS and Azure.
- Testing and tooling.
- The PHP / MariaDB / Inno Setup / GSAP parts.

- **Researched:** 30 November 2026.
- **How:**
  - About 45 Microsoft Learn pages fetched in full with Tavily; about 35 are cited.
  - .NET support dates from Microsoft's machine-readable release feed (downloaded directly).
  - php.net, jrsoftware.org, mariadb.org, gsap.com, nuget.org and SkiaSharp's own release notes for the rest.
- **Sources:** every URL is in [../SOURCES.md](../../SOURCES.md), section **ASP.NET best practices** (S181–S234).
- **The design it's compared with:**
  - `docs/PROJECT_BRIEF.md`: tech stack, version rules, the "already solved" gotchas.
  - `docs/PigeonRacers_DB_Design_v2.md` and `docs/PigeonRacers_ClubServer_DB_Design.md`: hosting.
  - `docs/PigeonRacers_Security_Checklist.md`, written as "checklist L-xx / S-xx".
- **The code isn't on this computer.** Rows marked **check in code** are things the design doesn't say; they may already be done.
- **Labels:** **Verified / Secondary / Not found**, and **Match / Differs / Gap / Check / n/a**, as in the rest of the research.

> **Your fixed decisions are scored against, not argued with:**
> - first-party packages only;
> - offline-first, with fonts bundled;
> - light theme only;
> - a plain `ServiceCollection`;
> - the "already solved, don't relitigate" gotchas.
>
> Popular advice that needs a third-party package (Polly, Serilog, FluentValidation, Testcontainers, a component library) is marked **Conflicts**.

## Files

| File | What's in it | IDs |
|---|---|---|
| [platform-and-tooling.md](platform-and-tooling.md) | .NET 10/11 support, `global.json`, NuGet Audit (new default), Central Package Management, .NET 10 breaking changes, code analysis, MSTest | DN-01 – DN-08 |
| [blazor-hybrid-wpf.md](blazor-hybrid-wpf.md) | BlazorWebView in WPF, the .NET 10 target-framework fix, developer tools, external links, keeping WebView2 current, WebView2 security settings | DN-20 – DN-26 |
| [blazor-components.md](blazor-components.md) | Rendering performance, render modes and prerendering, `[PersistentState]`, the reconnection UI and CSP, .NET 10 form validation | DN-40 – DN-44 |
| [data-ef-core.md](data-ef-core.md) | DbContext per operation, named query filters, SQLite types, pooling and backups, migrations, SQL Server 2025 Express limits, temporal retention, Data Protection keys | DN-50 – DN-60 |
| [web-api-and-security.md](web-api-and-security.md) | `HttpClient` lifetime, forwarded headers, Data Protection key lifetime, rate-limit status code, HTTPS/HSTS, cookie-auth API changes | DN-65 – DN-70 |
| [hosting.md](hosting.md) | Docker images (port 8080, non-root `app`, Ubuntu by default, chiseled images), pinning | DN-80 – DN-85 |
| [rest-of-stack.md](rest-of-stack.md) | The approved exceptions SkiaSharp and QRCoder, then PHP 8.5, Inno Setup 7, MariaDB and GSAP | DN-86 – DN-91 |
| [additional-features.md](additional-features.md) | Passkeys, OpenAPI 3.1, `[PersistentState]`, temporal retention, transitive pinning, `dotnet package update --vulnerable` | DN-93 – DN-99 |

## The main findings

1. **Your stack and dates are right:**
   - .NET 10 (LTS) and .NET 11 (STS, out 10 November 2026) **both end on 14 November 2028**, exactly as the brief says.
   - Microsoft's own WPF tutorial confirms your two hardest-won fixes: the Razor SDK, and `net10.0-windows10.0.17763.0` because of the .NET 10 `WebView2CompositionControl`.
   - Microsoft also confirms: developer tools only in Debug; external links left to the default ("We don't recommend overriding"); per-user installs at standard integrity; a DbContext per operation; migration bundles rather than start-up migrations on the server; SQL Server Express's 50 GB cap and x86-64-only containers; the non-root `app` user (**DN-01 – DN-58**).
2. **Things to check in code, from Microsoft's docs:**
   - **Rate limiter:** it rejects with **503 by default**, and your checklist expects **429** (**DN-68**).
   - **SQLite pooling:** pooling is **on by default**, so the database file stays open after `Close`. Your restore already "closes all connections"; make sure that includes `SqliteConnection.ClearAllPools()`, in factory reset too (**DN-54**).
   - **Docker user:** the non-root `app` user is opt-in, so make sure the Dockerfile has `USER app` (**DN-81**).
   - **Link `HttpClient`:** it resolves DNS only when it opens a connection. Set `PooledConnectionLifetime` so address checks re-run (**DN-65**).
   - **WebView2:** switch off host objects and script dialogs if unused (**DN-24**), and check the installed WebView2 **version** at start-up, not only that it exists (**DN-23**).
3. **New in .NET 10 and worth using:**
   - NuGet Audit now checks **transitive** packages by default (**DN-03**).
   - `[PersistentState]` avoids loading data twice when prerendering (**DN-41**).
   - The `ReconnectModal` component keeps a strict CSP (**DN-42**).
   - Named query filters (already in your design) (**DN-51**).
   - Passkeys and OpenAPI 3.1 as options (**DN-93, DN-94**).
4. **The rest of the stack:**
   - **SkiaSharp**, which decodes uploaded pictures, is now on **v4** (breaking changes) and once shipped the critical libwebp flaw (CVE-2023-4863). Keep it current every month. **QRCoder 1.9.0** is out (**DN-86, DN-87**).
   - **PHP 8.5** has security support to 31 December 2029 (8.6 is out) (**DN-88**).
   - **Inno Setup 7.1.1** is out (you're on 6.7.3), and its site asks commercial users to **buy a licence**, so check how that applies (**DN-89**).
   - MariaDB keeps community LTS releases for 3 years, and **10.6 has just been retired**, so check the host's version (**DN-90**).
   - **GSAP is now free for everyone** (**DN-91**).
