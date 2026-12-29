# ASP.NET: additional features

New or useful platform features, and whether each fits PigeonRacers.

**IDs** are DN-93 – DN-99. **Sources** are listed in [../SOURCES.md](../../SOURCES.md). Accessed 30 November 2026.

**"Fits your decisions?"**
- **Yes:** fits what's already decided.
- **Option:** sits beside a decision rather than replacing it.
- **Conflicts:** would undo a decision you've made.

| ID | Feature | What the sources say | Sources | Confidence | Fits your decisions? | Notes |
|---|---|---|---|---|---|---|
| DN-93 | **Passkeys in ASP.NET Core Identity** | ".NET 10 … ASP.NET Core Identity now supports passkey authentication based on WebAuthn and FIDO2 standards". Built into the Blazor Web App template; "deliberately scoped to authentication scenarios". | S182, S211 | Verified | **Option** | First-party. A phishing-resistant sign-in for server admins and officials on the portal, beside the TOTP two-step you've decided on (`PROJECT_BRIEF.md:165-169`), not instead of it |
| DN-94 | **OpenAPI 3.1 documents, built in** | "ASP.NET Core has added support for generating OpenAPI version 3.1 documents in .NET 10". | S182 | Verified | **Yes** | First-party (`Microsoft.AspNetCore.OpenApi`). A generated description of `/api/v1` and `/links/v1` helps keep the two servers' contract and the app in step. A UI package such as Swagger UI would be third-party: **Conflicts** |
| DN-95 | **`[PersistentState]`** | Persists properties during prerendering, so data isn't fetched twice. | S182 | Verified | **Yes** | See DN-41 |
| DN-96 | **Temporal history retention** | `HISTORY_RETENTION_PERIOD` per table, cleaned up by the engine in the background. | S210 | Verified | **Option** | The built-in answer once you decide "how long temporal history is kept" (`PROJECT_BRIEF.md:481`) |
| DN-97 | **Inno Setup 7** | 7.1.1 released 28 Oct 2026. | S225 | Verified | **Yes** | See DN-89 (and the licence question) |
| DN-98 | **CPM transitive pinning** | Override a transitive package version centrally. | S198 | Verified | **Yes** | See DN-04 |
| DN-99 | **`dotnet package update --vulnerable`** | New with NuGet 7.0 / the .NET 10 SDK. | S197 | Verified | **Yes** | Adds a fix step to your monthly check (DN-03) |

**Popular advice not listed** because it needs third-party packages, against your first-party rule: Polly (resilience), Serilog (logging), FluentValidation, MudBlazor/Radzen (components), Testcontainers (tests), Swagger UI. Each is **Conflicts**. The design already uses first-party equivalents: `HttpClient` timeouts with its own retries, `ILogger`, `AddValidation`, its own components, LocalDB/SQL Server in tests, and (DN-94) the built-in OpenAPI document. Check a Microsoft-named package's own dependencies before adding it, as some build on third-party libraries.
