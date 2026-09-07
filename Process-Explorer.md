# Process Explorer (Running State)

**Question it answers:** what was running on this machine at the moment of collection,
under which account, with what command line, which DLLs each process had loaded, and
what network connections it held.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What this collects

Three views of the running system, each a CSV:

| File | View |
|---|---|
| `processes.csv` | every process, with its parent, command line, owner and creation time |
| `process_modules.csv` | every module (DLL) each process had loaded |
| `process_connections.csv` | every TCP connection and UDP endpoint, tied to the process holding it |

**This is the most volatile artifact in a run and the only one that cannot be
recovered later.** A process that exits, a connection that closes, an injected module
that unloads — none of it leaves a record here once gone. Everything else Tyto collects
sits on disk and can be re-collected; this cannot.

That is why `process_explorer` is a **collector rather than an analyzer**. In Tyto's
pipeline every collector finishes before any analyzer starts, so registering this as an
analyzer would have captured the running state *after* a full `$MFT` sweep of every
drive and, when selected, a memory image — minutes on a real host. Order of volatility
puts it first.

### 1.2 Where the data comes from

| Data | Source |
|---|---|
| processes | `Win32_Process` [1] |
| the owning account | `Win32_Process.GetOwner` [2] |
| loaded modules | the .NET process object's module list |
| TCP connections | `Get-NetTCPConnection` [3] |
| UDP endpoints | `Get-NetUDPEndpoint` [4] |
| connections, fallback | `netstat -ano`, where those cmdlets are unavailable |

The fallback matters for what a row can contain: `netstat` yields no connection
creation time, so `CreationTimeUTC` is empty for every row on a host that took that
path.

### 1.3 How Tyto handles it

| | |
|---|---|
| Source | the live machine |
| Collector | `process_explorer` (category `live`) |
| In the run | `live/process_explorer/` — three CSVs |
| Privilege | Administrator |
| Analyzer | none; the collector writes CSV directly |

**This module cannot run offline.** It reads live state, so `analyze --input` drops it
structurally rather than by a runtime check.

---

## 2. Tyto results

### 2.1 `processes.csv`

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `ProcessId` | the PID | never |
| 2 | `ParentProcessId` | the PID that created it — see note 2 | never |
| 3 | `Name` | the image name, e.g. `svchost.exe` | never |
| 4 | `ExecutablePath` | the full path to the image | the caller could not read it — see note 3 |
| 5 | `CommandLine` | the full command line, arguments included | as above |
| 6 | `CreationDateUTC` | when the process started | not recorded |
| 7 | `SessionId` | the terminal session; `0` is the services session | never |
| 8 | `ThreadCount` | threads at the moment of collection | never |
| 9 | `HandleCount` | open handles | never |
| 10 | `WorkingSetSize` | resident memory in bytes | never |
| 11 | `Owner` | the account the process runs as, `DOMAIN\User` | `GetOwner` returned nothing — see note 3 |

### 2.2 `process_modules.csv`

One row per module per process, so this is by far the largest of the three.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `ProcessId` | the process that had the module loaded | never |
| 2 | `ProcessName` | its image name | never |
| 3 | `ModuleName` | the module's file name, e.g. `ntdll.dll` | never |
| 4 | `FileName` | the module's full path on disk — see note 5 | not recorded |
| 5 | `BaseAddress` | where it was mapped in the process | never |
| 6 | `ModuleMemoryMB` | its mapped size | never |
| 7 | `FileVersion` | version from the module's resources | the module has none |
| 8 | `ProductName` | product name from its resources | as above |
| 9 | `CompanyName` | company from its resources | as above |

### 2.3 `process_connections.csv`

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `Protocol` | `TCP` or `UDP` | never |
| 2 | `ProcessId` | the process owning the endpoint | never |
| 3 | `ProcessName` | its image name, joined in from the process list | the PID no longer exists |
| 4 | `ExecutablePath` | its image path, joined in | as note 3 |
| 5 | `CommandLine` | its command line, joined in | as note 3 |
| 6 | `LocalAddress` | the local address | never |
| 7 | `LocalPort` | the local port | never |
| 8 | `RemoteAddress` | the peer's address | **UDP** — see note 6 |
| 9 | `RemotePort` | the peer's port | **UDP** |
| 10 | `State` | TCP state, e.g. `Established`, `Listen` | **UDP**, which has no state |
| 11 | `CreationTimeUTC` | when the connection was created | **UDP**, and every row on a host that fell back to `netstat` (1.2) |

### Reading it

1. **`CommandLine` is the highest-value column in the three files.** It carries
   arguments, encoded payloads, script paths and connection strings that no other
   artifact in a run records. If you read one column here, read this one.
2. **`ParentProcessId` can point at a PID that no longer exists, or has been reused.**
   Windows does not keep a dead parent's PID reserved, so a parent chain built from
   this column is only reliable for processes whose parents are still alive. Compare
   `CreationDateUTC` of child and parent: a child older than its supposed parent means
   the PID was recycled. For a durable parent-child record, use process-creation events
   in the [event log](Event-Log.md).
3. **Blank `ExecutablePath`, `CommandLine` and `Owner` are normal for protected
   processes.** *Measured on a real host:* a substantial number of rows have no path or
   command line — `System`, `System Idle Process`, `Secure System`, `Registry`, and
   processes the collector cannot open even as Administrator. A blank here means the
   query was refused, not that the process has no image.
4. **`SessionId: 0` is the services session.** An interactive user's processes sit in
   session 1 or higher. A process with a user's `Owner` running in session 0, or a
   GUI-looking image in session 0, is worth a look.
5. **`process_modules.csv` is where a DLL injected into a legitimate process shows
   up.** Sort by `FileName` and look for modules loaded from a user profile, a temp
   directory or an unexpected path, and for rows where `CompanyName` is empty in a
   process whose other modules are all Microsoft-signed. A module with no `FileName`
   at all is one whose backing file the collector could not resolve.
6. **UDP rows are endpoints, not connections.** UDP is connectionless, so
   `RemoteAddress`, `RemotePort`, `State` and `CreationTimeUTC` are empty by nature —
   the row says a process had a UDP socket bound to a local address and port. *Measured
   on a real host:* UDP is roughly half the rows in this file, so filtering for
   "connections with a remote address" excludes all of it.
7. **`State: Listen` with an unexpected port is a service exposure.** Combined with
   column 5, it says which command line opened the listener.
8. **A join to `processes.csv` on `ProcessId` is valid only within this run.** PIDs are
   reused; the pairing is meaningful because both files were captured at the same
   moment, and it is not meaningful across runs.
9. **This is a snapshot, and its coverage ends at collection.** A process that exited
   before the collector ran leaves nothing here — for execution evidence that survives,
   see [Prefetch](Prefetch.md), [Amcache](Amcache.md) and [SRUM](SRUM.md).

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `ProcessId` | `services.csv` from the [Autoruns](Autoruns.md) collector, in the same run — which service a running process is serving |
| `ExecutablePath`, `CommandLine` | `prefetch_parser`, `amcache_parser`, `shimcache_parser`, [Autoruns](Autoruns.md)'s `Command`/`PathName`/`Actions` — whether a running process is one something was configured to start |
| `FileName` (modules) | `mft_parser`, `usnjrnl_parser` — when an injected DLL arrived on the volume |
| `Owner` | `eventlog_parser`'s `UserId`, `srum_parser`'s `UserIdResolved` |
| `CreationDateUTC` | process-creation events in the [event log](Event-Log.md), which are the durable record of the same fact |
| `RemoteAddress` | the browser cookie and history hosts, and network telemetry |

The pairing worth planning for: this collector says **what is running now**;
[Autoruns](Autoruns.md) says **what is configured to run**; Prefetch, Amcache and SRUM
say **what has run before**. A process here with no configured mechanism and no prior
execution record is unusual in both directions.

## 4. Timestamps

Every timestamp column is RFC3339 in **UTC**.

As with [Autoruns](Autoruns.md) and the [event log](Event-Log.md), these are produced
in PowerShell, where .NET hands back a `DateTime` in **local** time — so a conversion
is applied here, unlike artifacts whose values are stored as UTC FILETIMEs. Every
date-bearing property goes through the run's shared UTC helper, and an automated test
runs the module against the live machine and checks the cells are RFC3339.

## 5. Verification status

Verified against real Windows 10 hosts.

Limits worth stating:

- **This is not Sysinternals Process Explorer**, despite the module name. No handle
  table, no thread stacks, no signature verification, no VirusTotal lookup, no
  per-process token or privilege listing.
- **No signature or hash column.** Nothing here says whether an image or a module is
  signed, or gives its hash. For a hash of a binary that has run, see
  [Amcache](Amcache.md)'s `SHA1`.
- **Blank fields for protected processes are expected** (note 3), not a collection
  failure.
- **`CreationTimeUTC` depends on the connection source** (1.2) — empty for every row
  where the collector fell back to `netstat`.
- **Live-only** (1.3). An offline analysis run produces none of these files.
- **Order within the collector batch is "early", not "first".** Tyto's collectors fan
  out over a worker pool with no intra-batch ordering, so this module starts in the
  first wave alongside the raw-volume readers rather than strictly before them.

## 6. References

1. Microsoft, [*Win32_Process class*](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process) — the definition of every process property reported in `processes.csv`, including `CommandLine`, `ParentProcessId`, `SessionId` and the memory counters.

2. Microsoft, [*GetOwner method of the Win32_Process class*](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/getowner-method-in-class-win32-process) — the source of the `Owner` column.

3. Microsoft, [*Get-NetTCPConnection*](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection) — the TCP connection properties, including `OwningProcess`, `State` and `CreationTime`.

4. Microsoft, [*Get-NetUDPEndpoint*](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netudpendpoint) — the UDP endpoint properties, and why a UDP row has no remote address or state.

5. Microsoft, [*Process.Modules property*](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.modules) — the module list behind `process_modules.csv`.
