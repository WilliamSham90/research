# Running the club server in production

**Status: closed on 22 Dec 2026.** Sections 1 and 4 hold the findings. Section 5 says what they mean for PigeonRacers; then what was not confirmed, and the sources. **Sections 2 and 3 were never written:** their numbers, and RP-13 to RP-39, are kept free so that no id moves.

What "stable and production-ready" asks of the club server as it is built today: one ASP.NET Core 10 program on SQL Server 2025 Express, run by Docker Compose on a club's own machine.

- **Researched:** 21 December 2026.
- **IDs** are RP-xx. **Sources** are W-xx, listed at the end of this paper (they are not in `SOURCES.md`).
- **Confidence:** **Verified** (read in the source's own page), **Secondary** (a practitioner, or only part of the page read), **Not confirmed** (could not be opened or proved; nothing filled in from memory).
- **"Today"** in the tables is the code as it was read on 21 Dec 2026. The club server was changed on 22 Dec 2026: section 5 says where.
- **Builds on** the papers of 30 November 2026 (DN-xx in `ASP.NET Best Practices`, S-xx in `Server Side`) and does not repeat them. Faults already listed in `Suggestions-2026-12-20.txt` (C1 to C12, F14, F21) are named, not repeated.

## 1. The program

| ID | Claim | Sources | Confidence | Today | Check |
|---|---|---|---|---|---|
| RP-01 | **Stop signals in .NET 10** (closes DN-85, which read only the title): "the .NET runtime no longer provides a default SIGTERM signal handler", so a plain console program is ended at once. "No action is necessary for typical ASP.NET applications or applications that use higher-level APIs such as `UseConsoleLifetime`"; others register `PosixSignalRegistration` themselves. | W01 | Verified | The web program uses the host. The updater and the launcher register their own handlers. | Match |
| RP-02 | **The host gives itself 30 seconds to stop** ("Default: 30 seconds"). In that time the server "waits for requests on existing connections to complete", then hosted services are stopped; "If the timeout period expires before all hosted services stop, any remaining active services stop when the app shuts down. The services stop even if they're still processing." | W02 | Verified | No `HostOptions` anywhere in the server. | See section 4 for Docker's own, shorter, time |
| RP-03 | **Hosted services stop one after another**, "in the reverse order that they're registered", unless `ServicesStopConcurrently` is set. All of them share the one shutdown time. | W03 | Verified | Twelve hosted services, stopped in turn. | Check |
| RP-04 | **Alive against ready:** "*Readiness* indicates if the app is running normally but isn't ready to receive requests. *Liveness* indicates if an app has crashed and must be restarted." A liveness address runs no checks (`Predicate = _ => false`); a readiness address runs the tagged ones. | W04 | Verified | One address, `/health`, with the database check, used for both. | Gap |
| RP-05 | **Every call runs every check:** "Health checks don't run on a timer by default. They run each time the health endpoint is requested". The database check "calls EF Core's `CanConnectAsync`". To run on a schedule, "use a health check publisher" (first run after 5 seconds, then every 30 seconds, by default). | W04 | Verified | `/health` is open to anyone and opens a database connection per call. | Gap |
| RP-06 | **Three words, two status codes:** Healthy and Degraded both answer 200, Unhealthy answers 503; the body is the one word. So "a load balancer or orchestrator that only checks the status code still treats the app as available" when Degraded. | W04 | Verified | Only Healthy or Unhealthy can happen today. | Option |
| RP-07 | **No request has a time limit unless the app sets one:** "ASP.NET Core servers don't do this by default". With the request timeouts middleware, the request's cancellation token is set, but "`Abort()` isn't automatically called on the request"; an app that ignores the token carries on. Unanswered, the reply is 504. It does not trigger with a debugger attached. | W05 | Verified | No timeout middleware. | Gap |
| RP-08 | **Kestrel's connection limits** "default to `null` (unlimited)", and Microsoft now says: "Don't set a connection cap solely because an app is internet-facing. Monitor active and rejected connections". | W06 | Verified | Defaults kept; only the body size is set. | Match |
| RP-09 | **The Host header is not checked:** Kestrel's "`Host` headers aren't validated", and "Host-filtering middleware is disabled by default". Setting `AllowedHosts` "is appropriate when Kestrel is used as a public-facing edge server". | W07 | Verified | `AllowedHosts` is `*`. | Gap |
| RP-10 | **The error handler wipes headers set before it.** ASP.NET Core 10's exception handler calls `context.Response.Clear()`, and `Clear()` runs `response.Headers.Clear()`; a callback registered with `Response.OnStarting` is kept. **Seen on the throwaway race-test stack, 21 Dec 2026:** `/sign-in` carried all five security headers, `/reset-password?user=abc` (the program's own `Response.Clear()`, a 404) carried none. The 500 page goes the same way by the framework's source; not triggered. | W08, W09 | Verified (source and a try) | `SecurityHeaders.cs` sets five headers directly, before the error handlers; only the map page's change is in `OnStarting`. | **Differs** from "headers on every reply" (S-01, S-64) |
| RP-11 | **Forwarded headers:** "Use `KnownNetworks` only for a narrowly scoped range you've verified contains only trusted proxies. Don't guess addresses". "Only allow trusted proxies and networks to forward headers. Otherwise, IP spoofing attacks are possible." (Builds on DN-66; the code already uses .NET 10's `KnownIPNetworks`.) | W10 | Verified | The README's example is a whole Docker range, `172.18.0.0/16`. | See RP-45 |
| RP-12 | **Rate limits by address:** "if you create partitions by using client IP addresses, your app becomes vulnerable to Denial of Service attacks that use IP Source Address Spoofing". Counters live "in memory in each app instance". (C4 covers the shared clubhouse address; DN-68's 429 is done.) | W11 | Verified | Every policy but pictures and links is keyed by `RemoteIpAddress`. | See RP-45 |

## 4. Docker Compose as the runtime

| ID | Claim | Sources | Confidence | Today | Check |
|---|---|---|---|---|---|
| RP-40 | **Compose on one server is a supported way to run:** "The easiest way to deploy an application is to run it on a single server, similar to how you would run your development environment." Docker's list for production: no code bind-mounts, a restart policy, quieter logging, a second file for what differs. No orchestrator is asked for. | W20 | Verified | One `compose.yaml` for development and a real server alike. | Match |
| RP-41 | **Docker waits 10 seconds, then kills:** "Default value is 10 seconds for the container to exit before sending SIGKILL." The host believes it has 30 (RP-02). C8 names SQL Server; the same holds for the program, the updater and the backup job. | W21, W02 | Verified | No `stop_grace_period` on any service. | Gap (extends C8) |
| RP-42 | **A restart policy starts a stopped container; it does nothing for a hung one.** It "only takes effect after a container starts successfully", meaning "up for at least 10 seconds". Restarts are delayed "double the previous delay, starting at 100 milliseconds" up to "the maximum delay of 1 minute". A health check only gives the container a status: after "consecutive failures, it becomes `unhealthy`". | W22, W23, W24 | Verified | `restart: unless-stopped`; the health check marks, nothing acts on it (C2). | Known (C2) |
| RP-43 | **Start-up order holds only for `docker compose up`.** `depends_on` with `restart: true` restarts a dependant "after it updates the dependency service. This applies to an explicit restart controlled by a Compose operation, and excludes automated restart by the container runtime after the container dies." After a machine reboot the daemon restarts each container by its own policy, in no order. | W25 | Verified | The program waits for `migrate` at `up`; after a reboot it starts beside the database. | Check: the program must start cleanly while the database is still coming up |
| RP-44 | **New in Compose (2026):** `pre_start` init containers ("Requires: Docker Compose 5.3.0 and later"): "the service container only starts once every step has exited `0`", and a step "is not re-run ... when the service container restarts under its `restart` policy". A top-level `jobs` element for "database migrations and backups", on a cron schedule, is **experimental**, off by default, and needs Docker Engine 29.10.0. | W26, W27, W28 | Verified | `db-init`, `migrate` and `backup` are ordinary services. | n/a: watch `jobs`; do not build on an experimental part |
| RP-45 | **On Docker Desktop the program sees one caller.** Tried on this computer (Docker Desktop on WSL 2, Engine 29.10.2), 21 Dec 2026: a throwaway container asked through its published port saw the bridge's own address, `172.17.0.1`, as the caller, by `127.0.0.1` and by the computer's network address alike. Only this computer was tried, not a second one on the network. | Own test | Verified here; **Not confirmed** for a second computer | Sign-in is limited to 10 a minute for that one address, everything else to 300; the sign-in log records it. | **Gap:** on a club's Windows computer the limits may be one bucket for everyone, and a `REVERSE_PROXY` range that holds the bridge address would believe any caller's `X-Forwarded-For` |
| RP-46 | **Secrets from files keep the host file's own permissions:** "When the source is a `file`, Compose uses a bind-mount under the hood which doesn't allow `uid` remapping, and these attributes are silently ignored." | W29 | Verified | `new-secrets.cs` writes the files with no mode set; on Linux that is the account's default, usually readable by every local user. | Check on Linux: the folder closed to others, the files still readable inside the containers |
| RP-47 | **Logs:** "By default, no log-rotation is performed" with `json-file`; "the `local` logging driver is recommended as it performs log-rotation by default". | W30 | Verified | `json-file` with `max-size` 10m and `max-file` 5 on every service. | Match |
| RP-48 | **Limits:** "By default, a container has no resource constraints", and when the machine runs out of memory "Any process is subject to killing". Compose takes `deploy.resources.limits` (`cpus`, `memory`, `pids`) or `mem_limit` and `pids_limit`. | W31, W32 | Verified | No limit on any service; `tmpfs: [/tmp]` has no size. | Gap |
| RP-49 | **Pin by digest** (answers DN-84, which found nothing): "Image tags are mutable"; "By pinning your images to a digest, you're guaranteed to always use the same image version". The cost: "you're opting out of automated security fixes", so the digest must be moved on a schedule. | W33 | Verified | Exact version tags, no digests; `# syntax=docker/dockerfile:1` floats. | Option |

## 5. What this means for PigeonRacers

Each item: what exists today; what the practice asks; the size; the findings behind it. Ranked, most useful first, part by part.

- **"Today"** is given in two steps: what this paper found in the code on 21 Dec 2026, then what the decisions board says was built on 22 Dec 2026. The code was not read again. Where the board is silent, the item says **not checked since**.
- **Every try belongs on a throwaway stack,** never on the owner's own `pigeonracers-club` stack or his data, and `checked\README.txt` is read first (`CLAUDE.md`).
- **The three that matter most:** security headers on error pages (the program, 1); knowing who is calling when every caller looks the same (the program, 2); proving the new stop times (Docker, 1).

### The program

1. **Security headers on every reply, error pages too.** On 21 Dec `/sign-in` carried all five headers, and a 404 that came through the program's own `Response.Clear()` carried none (tried on the throwaway stack). By the framework's source the 500 page loses them the same way; that was not triggered. Not checked since. Practice: the error handler clears every header set before it and keeps a callback registered with `Response.OnStarting`; the checklist asks for the headers on every reply (S-01, S-64). **Small** (set them in `OnStarting`, as the map page's change already is, with a test that asks an error page for its headers). (RP-10)
2. **Know who is calling.** On 21 Dec, on Docker Desktop for Windows, the program saw one address, the bridge's own, for every call made from this computer. A second computer on the network was not tried. Since 22 Dec (board) a signed-in person is counted per person (600 a minute), so one member can no longer use up another's allowance. Sign-in is still counted per address ("as before": 10 a minute on 21 Dec), people not signed in share 300 per address, and a ceiling of 3000 per address sits over it all. So if a second computer is also seen as the bridge, a whole club shares one sign-in allowance, and the sign-in log shows one address for everyone. Practice: limits by address are open to forged addresses, and only proxies that are known and trusted may pass a caller's address on. **Small** to try from a second computer. After that, **Small** if the true address arrives and **Medium** if it does not: how a club on Windows should then run the server is the architecture decider's to settle. (RP-45, RP-12, RP-11)
3. **A narrow example for the proxy setting.** On 21 Dec the Docker README's example was a whole Docker range, `172.18.0.0/16`. A `REVERSE_PROXY` range that holds the bridge's address would make the program believe any caller's `X-Forwarded-For`. Not checked since. Practice: "Don't guess addresses"; a range only when it is proved to hold trusted proxies and nothing else. **Small** (the README's words and its example). (RP-11, RP-45)
4. **A cheap "alive" address and a separate "ready" one.** On 21 Dec there was one address, `/health`, open to anyone and used for both, and every call opened a database connection. Not checked since: the `/health` addresses the board records for 22 Dec are the licence server's and the customer portal's. Practice: "alive" runs no checks; "ready" runs the database check; checks run on every call unless a publisher runs them on a timer. **Small.** (RP-04, RP-05)
5. **A time limit on a request.** On 21 Dec there was none. Not checked since. Practice: the server sets no limit unless the program does. With the timeouts middleware a late request is told to stop and is answered 504, but code that ignores the signal carries on. **Small** to add; **Medium** to prove that the long requests (an export, an upload, a whole result) stop when told. (RP-07)
6. **Name the server's own address in `AllowedHosts`.** On 21 Dec it was `*`. Not checked since. Practice: Kestrel does not check the Host header and host filtering is off by default; naming the hosts is right when Kestrel itself faces the public. **Small** (a setting; whether set-up already knows the server's public name: not checked). (RP-09)

Already right, nothing to do: stop signals in .NET 10 (RP-01); Kestrel's connection limits left open and watched (RP-08).

### Docker and the machine

1. **Prove the new stop times, and give the other jobs theirs.** On 21 Dec no service had a stop time, so Docker would wait its usual 10 seconds and then kill, while the program believed it had 30. Since 22 Dec (board) SQL Server gets 60 seconds and the program 45; the ten timed jobs run in one shared loop that only shutting down ends; and the outbox saves "Sent" even as the program stops. The board says the stop times were not tried on a running stack. Not checked: the updater and the backup job, and whether the program's own 30 seconds was changed. Practice: all of a program's background jobs share one stop time, and after it they are stopped "even if they're still processing". **Small** (stop the throwaway stack in the middle of a job and of a backup, and read the logs). (RP-41, RP-02, RP-03; C8)
2. **A ceiling on memory and processes for each container.** On 21 Dec no service had a limit, and `/tmp` had no size. Not checked since. Practice: a container has no limits unless it is given them, and when the machine runs out of memory "Any process is subject to killing", the database included. **Small** in the file. The numbers must come from a measured run (the load checks are in `checked\`; they were not read for this paper). (RP-48)
3. **Start cleanly after the machine restarts.** The start order holds only for `docker compose up`. After a reboot Docker starts each container by its own restart policy, in no order, so the program starts beside a database that is still coming up. Whether it rides that out: not checked. **Small** to try (restart Docker under the throwaway stack and read the program's log). (RP-43)
4. **Close the secrets folder on Linux.** On 21 Dec `new-secrets.cs` wrote the files with no mode set; on Linux that is usually readable by every local user. Not checked since, and never tried on Linux. Practice: Compose mounts a file secret with the host file's own permissions, and the settings that would change them are "silently ignored". **Small** (close the folder to other users, then one try that the containers still read the files). (RP-46)

Already right, nothing to do: Compose on one server is a supported way to run (RP-40); the logs rotate (RP-47).

Listed elsewhere (as C2), so not ranked or sized here: something must act when the program hangs. On 21 Dec the restart policy was `unless-stopped` and the health check only marked the container: nothing acted on the mark. Since 22 Dec (board) a failed job run is counted as a server error for the alerts. What was built for a program that hangs: not checked. Practice: a restart policy starts a container that stopped, and does nothing for one that hangs. (RP-42)

### For the owner to decide (reported, not to-dos)

- **Pinning images by digest.** Today the images are pinned to exact version tags (`CLAUDE.md`; RP-49), and tags can be moved by their publisher. A digest always gives the same image. The cost: security fixes no longer arrive by themselves, so someone must move the digest on a schedule. (RP-49)
- **The word "Degraded".** It answers 200, like Healthy, so a checker that reads only the status code sees no difference. On 21 Dec only Healthy or Unhealthy could happen. It matters only once a check can half-fail. (RP-06)
- **Compose's new parts.** `pre_start` needs Docker Compose 5.3.0 or later. The top-level `jobs` element is experimental, off by default, and needs Docker Engine 29.10.0. Building on either raises the Docker a club must have. This paper's advice stands: watch `jobs`; do not build on an experimental part. (RP-44)

### Left out: needs something from outside

- **A second computer on the same network** (RP-45) and **a real Linux host** (RP-46): only this computer's Docker Desktop was used.
- **Whatever sections 2 and 3 were to cover:** see Not confirmed.

## Not confirmed

- **Marked in the findings (1, and one part not tried):** RP-45 holds for calls made from this computer only; a second computer was not tried. In RP-10 the 404 was tried; the 500 page loses its headers by the framework's source and was not triggered.
- **Never written:** sections 2 and 3. What they were to hold is not recorded. So this paper has no finding on the database itself, on backups and restores, on watching the server, or on updating it. (SQL Server 2025 Express's own limits are in the November research: source S208 in `SOURCES.md`.)
- **"Today" after 21 Dec 2026:** only the decisions board's lines of 22 Dec were read, never the code. Not checked since: RP-04, RP-05, RP-07, RP-09, RP-10, RP-11, RP-42, RP-43, RP-46 and RP-48.
- **`Suggestions-2026-12-20.txt`** (C1 to C12, F14, F21) is named at the top of this paper. It is not in the Research folder and was not read for section 5, which names C2 and C8 only as the findings do.
- **Not done on 22 Dec 2026:** no source was opened again and no search was made. The version numbers in RP-44 and the pages' "updated" dates are as read on 21 Dec 2026.
- **The source check** (22 Dec 2026): every source id in a finding is in the list below, and every source in the list is used by a finding. RP-45 rests on the researcher's own test, not on an outside source.

## Sources

All opened 21 Dec 2026. "Own test" (RP-10, RP-45) is a try on this computer's throwaway stack that day, not an outside source.

| ID | Source | Address |
|---|---|---|
| W01 | Microsoft Learn, breaking change: .NET runtime no longer provides default termination signal handler (updated 30 Mar 2026) | https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/10.0/sigterm-signal-handler |
| W02 | Microsoft Learn, .NET Generic Host in ASP.NET Core (updated 3 Dec 2026) | https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-10.0 |
| W03 | Microsoft Learn, Background tasks with hosted services in ASP.NET Core (updated 3 Dec 2026) | https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services?view=aspnetcore-10.0 |
| W04 | Microsoft Learn, Health checks in ASP.NET Core (updated 3 Dec 2026) | https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks?view=aspnetcore-10.0 |
| W05 | Microsoft Learn, Request timeouts middleware in ASP.NET Core (updated 3 Dec 2026) | https://learn.microsoft.com/en-us/aspnet/core/performance/timeouts?view=aspnetcore-10.0 |
| W06 | Microsoft Learn, Configure options for the ASP.NET Core Kestrel web server (updated 3 Dec 2026) | https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/options?view=aspnetcore-10.0 |
| W07 | Microsoft Learn, Host filtering with ASP.NET Core Kestrel web server (updated 3 Dec 2026) | https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/host-filtering?view=aspnetcore-10.0 |
| W08 | ASP.NET Core 10 source, `ExceptionHandlerMiddlewareImpl.cs` (`ClearHttpContext`) | https://github.com/dotnet/aspnetcore/blob/release/10.0/src/Middleware/Diagnostics/src/ExceptionHandler/ExceptionHandlerMiddlewareImpl.cs |
| W09 | ASP.NET Core 10 source, `ResponseExtensions.cs` (`Clear`) | https://github.com/dotnet/aspnetcore/blob/release/10.0/src/Http/Http.Extensions/src/ResponseExtensions.cs |
| W10 | Microsoft Learn, Configure ASP.NET Core to work with proxy servers and load balancers | https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/proxy-load-balancer?view=aspnetcore-10.0 |
| W11 | Microsoft Learn, Rate limiting middleware in ASP.NET Core | https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit?view=aspnetcore-10.0 |
| W20 | Docker Docs, Use Compose in production | https://docs.docker.com/compose/how-tos/production/ |
| W21 | Docker Docs, Compose file reference: container specification (`stop_grace_period`, `secrets`, `tmpfs`, `mem_limit`, `pids_limit`, `init`) | https://docs.docker.com/reference/compose-file/container-spec/ |
| W22 | Docker Docs, Start containers automatically | https://docs.docker.com/engine/containers/start-containers-automatically/ |
| W23 | Docker Docs, `docker container run` reference (restart policies) | https://docs.docker.com/reference/cli/docker/container/run/#restart |
| W24 | Docker Docs, Dockerfile reference (`HEALTHCHECK`) | https://docs.docker.com/reference/dockerfile/#healthcheck |
| W25 | Docker Docs, Compose file reference: workload specification (`depends_on`, `healthcheck`) | https://docs.docker.com/reference/compose-file/workload-spec/ |
| W26 | Docker Docs, Compose file reference: services (`restart`, `pre_start`, `pre_stop`) | https://docs.docker.com/reference/compose-file/services/ |
| W27 | Docker Docs, Compose file reference: jobs | https://docs.docker.com/reference/compose-file/jobs/ |
| W28 | Docker Docs, Manage jobs in Docker Engine | https://docs.docker.com/engine/daemon/jobs/ |
| W29 | Docker Docs, Compose file reference: container specification, `secrets` long syntax | https://docs.docker.com/reference/compose-file/container-spec/#secrets |
| W30 | Docker Docs, Configure logging drivers | https://docs.docker.com/engine/logging/configure/ |
| W31 | Docker Docs, Resource constraints | https://docs.docker.com/engine/containers/resource_constraints/ |
| W32 | Docker Docs, Compose Deploy Specification (`resources`) | https://docs.docker.com/reference/compose-file/deploy/#resources |
| W33 | Docker Docs, Building best practices: Pin base image versions | https://docs.docker.com/build/building/best-practices/#pin-base-image-versions |
