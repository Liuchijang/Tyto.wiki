# Autoruns (Persistence Mechanisms)

**Question it answers:** what has been configured to run automatically on this
machine — at boot, at logon, or on a schedule.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What this collects, and why it is a collector

Four independent persistence mechanisms, each a separate CSV:

| Mechanism | ATT&CK technique |
|---|---|
| registry Run / RunOnce keys | T1547.001 [2] |
| Startup folders | T1547.001 [2] |
| Windows services | T1543.003 [3] |
| scheduled tasks | T1053.005 [4] |

These three are among the most used persistence techniques there are — Registry Run
Keys / Startup Folder is linked to 54 threat actor groups, Scheduled Task/Job to 53 and
Windows Service to 26. [2] [3] [4]

**`autoruns` is a collector, not an analyzer, and the distinction is not cosmetic.**
It acquires state that exists only while the machine runs and writes CSV directly, with
no intermediate artifact. In Tyto's pipeline every collector finishes before any
analyzer starts, so registering this as an analyzer would have meant capturing the most
volatile data in a run *after* a full `$MFT` sweep of every drive and, when selected, a
memory image — minutes on a real host. Order of volatility puts it first.

### 1.2 Run and RunOnce, per Microsoft

> "Use `Run` or `RunOnce` registry keys to make a program run when a user logs on. The
> `Run` key makes the program run every time the user logs on, while the `RunOnce` key
> makes the program run one time, **and then the key is deleted**." [1]

Details that change how a row reads: [1]

- **"If more than one program is registered under any particular key, the order in
  which those programs run is indeterminate."**
- `HKLM\…\RunOnce` "only executes when members of the Administrators group log on after
  the reboot".
- "By default, the value of a `RunOnce` key is **deleted before the command line is
  run**. You can prefix a `RunOnce` value name with an exclamation point (`!`) to defer
  deletion of the value until after the command runs."
- "By default, these keys are **ignored when the computer is started in Safe Mode**.
  The value name of `RunOnce` keys can be prefixed with an asterisk (`*`) to force the
  program to run even in Safe Mode."
- The data value "is a command line no longer than 260 characters".

So an `!` or `*` at the start of an `EntryName` is a deliberate choice by whoever wrote
it — deferred deletion, or Safe Mode execution.

**Tyto reads more locations than the four Microsoft documents**, because persistence
uses all of them. Per machine: `Run`, `RunOnce`, `Policies\Explorer\Run`,
`Explorer\StartupApproved\Run`, `Run32` and `StartupFolder`, plus the `Wow6432Node` variants of `Run`
and `RunOnce` for 32-bit entries on a 64-bit host. Per user, the same list in
every hive loaded under `HKEY_USERS`: local, domain and Entra ID accounts, and the service
accounts. **A user who is not logged on has no loaded hive** and no rows here; their
`NTUSER.DAT` is collected by the `registry` module.

### 1.3 Startup folders

Three scopes are read: the all-users Startup folder, the current user's, and one per
user profile.

The per-profile scan resolves the profile root from `ProfileList`'s own
`ProfilesDirectory` rather than assuming `%SystemDrive%\Users` — which is only the
default. On a host that relocated profiles, assuming the default matches nothing and
reports "no user profiles", which is indistinguishable from a machine that has none.

### 1.4 How Tyto handles it

| | |
|---|---|
| Source | the live machine — registry, service database, task scheduler, file system |
| Collector | `autoruns` (category `live`) |
| In the run | `live/autoruns/` — four CSVs |
| Privilege | Administrator |
| Analyzer | none; the collector writes CSV directly |

**This module cannot run offline.** It reads live state, so `analyze --input` drops it
structurally — the refusal is in the pipeline, not a runtime check.

---

## 2. Tyto results

### 2.1 `run_keys.csv`

| # | Column | Meaning |
|---|---|---|
| 1 | `Location` | the full registry key the entry was found in — machine or per-SID (1.2) |
| 2 | `EntryName` | the value name, or `(default)`; an `!` or `*` prefix is meaningful (1.2) |
| 3 | `Command` | the command line the entry runs, as stored — variables such as `%APPDATA%` are not expanded. For `StartupApproved` keys, the raw bytes in decimal |

### 2.2 `startup_folder.csv`

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `Scope` | `AllUsers`, `CurrentUser`, or a profile name (1.3) | never |
| 2 | `StartupPath` | the folder scanned | never |
| 3 | `Name` | the item's file name | never |
| 4 | `FullName` | its full path | never |
| 5 | `Length` | size in bytes | it is a directory |
| 6 | `LastWriteTimeUTC` | when the item was last written — **this dates the persistence** | never |
| 7 | `IsDirectory` | the item is a folder rather than a file | never |

### 2.3 `services.csv`

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `Name` | the service's short name | never |
| 2 | `DisplayName` | its display name | not set |
| 3 | `State` | `Running`, `Stopped`, … | never |
| 4 | `StartMode` | `Auto`, `Manual`, `Disabled`, `Boot`, `System` | never |
| 5 | `StartName` | the account the service runs as, e.g. `LocalSystem` | not set |
| 6 | `ProcessId` | the process serving it now — joins to `processes.csv` | the service is not running (`0`) |
| 7 | `PathName` | the image path **and its arguments** — see note 3 | not set |
| 8 | `ServiceType` | e.g. `Own Process`, `Share Process`, `Kernel Driver` | not set |

### 2.4 `scheduled_tasks.csv`

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `TaskName` | the task's name | never |
| 2 | `TaskPath` | its folder in the scheduler namespace, e.g. `\Microsoft\Windows\…` | never |
| 3 | `State` | `Ready`, `Running`, `Disabled` | never |
| 4 | `LastRunTimeUTC` | when it last ran | it has never run |
| 5 | `NextRunTimeUTC` | when it is due next | disabled, or no future trigger |
| 6 | `LastTaskResult` | the exit code of the last run; `0` is success | it has never run |
| 7 | `Author` | who registered the task, as the task itself claims | not recorded |
| 8 | `RunAs` | the user or group the task runs as | not recorded |
| 9 | `RunLevel` | `Highest` means it runs elevated | not recorded |
| 10 | `Description` | the task's description | not set |
| 11 | `Actions` | what the task does, `\|`-separated: the command and arguments, or `COM {<class id>} <data>` for a task that runs a COM class (note 11) | no actions defined |
| 12 | `Triggers` | the **class names** of its triggers, e.g. `MSFT_TaskLogonTrigger`, `\|`-separated — see note 5 | no triggers defined |

### Reading it

1. **`Location` is the finding as much as `Command` is.** A per-SID `Run` key names the
   user the persistence belongs to; `Policies\Explorer\Run` is a policy-driven path
   that ordinary software does not use; a `Wow6432Node` entry is a 32-bit program on a
   64-bit host.
2. **The `StartupApproved` keys are not Run keys.** It records the *enabled or disabled*
   state Windows keeps for Startup entries, so a row from that location is metadata
   about another entry rather than a command in its own right.
3. **`PathName` in `services.csv` includes arguments.** A service pointing at
   `svchost.exe -k <group>` is normal; the group name is the thing to check. A service
   whose image sits outside `%SystemRoot%` or in a user profile is worth immediate
   attention.
4. **`StartName` says what privilege the persistence gets.** `LocalSystem` is SYSTEM.
   That is why service creation is the technique "preferred for SYSTEM-level
   persistence" [3].
5. **`Triggers` gives the trigger *kind*, not its parameters.** It is the CIM class
   name of each trigger, so `MSFT_TaskLogonTrigger` tells you the task fires at logon
   but not for which user; `MSFT_TaskTimeTrigger` tells you it is time-based but not
   at what interval. For the parameters, read the task's XML — which the run holds if
   the registry and file system were collected.
6. **`LastRunTimeUTC` with `LastTaskResult` is the pair that matters.** A task that has
   run, and returned 0, has executed its action successfully. A blank
   `LastRunTimeUTC` means it never has.
7. **`RunLevel: Highest` is elevation.** A scheduled task is attractive to an attacker
   precisely because it "requires only standard privileges, survives reboots, and
   blends with legitimate administrative tasks" [4] — and this column says whether it
   also runs elevated.
8. **`LastWriteTimeUTC` in `startup_folder.csv` dates the persistence.** It is the one
   timestamp in these four files that says *when* something was placed, rather than
   what it is.
9. **A machine has hundreds of legitimate rows in all four files.** *Measured on a real
   host:* several hundred services and a couple of hundred scheduled tasks are normal.
   Triage by what is unusual — an unsigned image, a path in a user profile, an author
   that is not Microsoft, a task in a folder nothing else uses — not by row count.
10. **This is live state, so it is what the machine looks like now.** A mechanism
    removed before collection leaves no row here. The registry hives the run collects
    hold the same Run keys as they were at collection time, and the
    [USN journal](USN-Journal.md) can show a Startup folder file that has since been
    deleted.
11. **A COM action hides its program.** The class ID names a DLL registered under
    `HKCR\CLSID\{…}\InprocServer32`. About half the tasks on a stock Windows install are
    like this, which is why it is a good place to hide one.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `Command`, `PathName`, `Actions`, `FullName` | `prefetch_parser`, `amcache_parser`, `shimcache_parser` — whether the configured program actually ran |
| `ProcessId` | `processes.csv` and `process_connections.csv` from the [Process Explorer](Process-Explorer.md) collector, in the same run |
| `Name` (service) | `amcache_drive_binaries.csv`'s `Service` column, for the driver behind a service |
| `Location` (per-SID) | the per-user registry artifacts, which carry the same SID's other activity |
| the startup item's path | `mft_parser`, `usnjrnl_parser` — when the file was created, by whom, and whether it still exists |
| — | [WMI](WMI.md) event subscriptions are a fifth persistence mechanism, in a separate artifact |

## 4. Timestamps

Every timestamp column is RFC3339 in **UTC**.

These columns need the same note as the event log: they are produced by
PowerShell, where .NET hands back a `DateTime` in **local** time, so a conversion is
applied — unlike artifacts whose values are stored as UTC FILETIMEs. Every date-bearing
property is wrapped in the run's shared UTC helper for exactly that reason.

## 5. Verification status

Verified against real Windows 10 hosts, with the timestamp columns checked to be
RFC3339 by an automated test that runs the module against the live machine.

Limits worth stating:

- **This is not Sysinternals Autoruns.** That tool checks well over a hundred autostart
  locations; this collects four mechanisms. Notably absent: COM hijacks, AppInit DLLs,
  image file execution options, Winlogon and LSA providers, print monitors, shell
  extensions, browser helper objects.
- **`Triggers` carries class names only** (note 5).
- **No signature verification.** No column says whether an image is signed or who
  signed it.
- **A section that fails is named in the run's warnings.** An empty CSV without a warning
  means there was nothing to list.
- **Live-only** (1.4). An offline analysis run produces none of these files.

## 6. References

1. Microsoft, [*Run and RunOnce Registry Keys*](https://learn.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys) — the four documented keys, `Run` versus `RunOnce` semantics including deletion before execution, the `!` and `*` prefixes, the Safe Mode default, the Administrators-only `HKLM\RunOnce` behaviour, and the indeterminate execution order.

2. MITRE ATT&CK, [*T1547.001: Registry Run Keys / Startup Folder*](https://attack.mitre.org/techniques/T1547/001/) — the technique behind `run_keys.csv` and `startup_folder.csv`.

3. MITRE ATT&CK, [*T1543.003: Windows Service*](https://attack.mitre.org/techniques/T1543/003/) — the technique behind `services.csv`, and service creation as the route to SYSTEM-level persistence.

4. MITRE ATT&CK, [*T1053.005: Scheduled Task*](https://attack.mitre.org/techniques/T1053/005/) — the technique behind `scheduled_tasks.csv`.

5. Microsoft, [*Win32_Service class*](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service) — the definition of each property reported in `services.csv`.

6. Microsoft, [*Get-ScheduledTask*](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/get-scheduledtask) and [*Get-ScheduledTaskInfo*](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/get-scheduledtaskinfo) — the sources of the task columns, including `LastRunTime`, `NextRunTime` and `LastTaskResult`.
