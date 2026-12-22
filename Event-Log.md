# Windows Event Log

**Question it answers:** what Windows itself recorded happening — logons, process
creation, service installs, errors — with a timestamp, a provider and a record number
per event.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What the event log is

Windows writes events to channels, each stored as an `.evtx` file under
`%SystemRoot%\System32\winevt\Logs`. A modern host has hundreds of them: the three
classic logs (`System`, `Application`, `Security`) plus one per component, named
`Microsoft-Windows-<Component>/<Channel>`.

Each event carries an identifier, a severity level, the provider that published it,
the time it was created, and a record number within its log. [1]

### 1.2 What a record holds

Tyto reads events through the Windows Event Log API's own reader, so every column is
an `EventRecord` property with a documented meaning: [1]

| Property | Microsoft's definition [1] |
|---|---|
| `Id` | "the identifier for this event. All events with this identifier value represent the same type of event" |
| `Level` | "the level of the event. The level signifies the severity" |
| `LogName` | "the name of the event log where this event is logged" |
| `MachineName` | "the name of the computer on which this event was logged" |
| `ProviderName` | "the name of the event provider that published this event" |
| `RecordId` | "the event record identifier of the event in the log" |
| `ProcessId` | "the process identifier **for the event provider that logged this event**" |
| `ThreadId` | "the thread identifier for the thread **that the event provider is running in**" |
| `TimeCreated` | "the time … that the event was created" |
| `UserId` | "the security descriptor of the user whose context is used to publish the event" |

The emphasis on `ProcessId` and `ThreadId` is Microsoft's own wording and it matters —
see note 2.

### 1.3 Level values

Levels are defined in the event manifest schema. The predefined values are: [2]

| Value | Name | Meaning [2] |
|---|---|---|
| 0 | `LogAlways` | logged regardless of level filtering |
| 1 | `Critical` | "an abnormal exit or termination event" |
| 2 | `Error` | "a severe error event" |
| 3 | `Warning` | "a warning event such as an allocation failure" |
| 4 | `Information` | "a non-error event such as an entry or exit event" |
| 5 | `Verbose` | "a detailed trace event" |

A provider may also define **its own** levels: "you can specify values in the range 16
to 255". [2] Such a level has no standard name, so Tyto renders it as `Level<n>` —
`Level16`, and so on. *Measured on a real host:* these do occur.

### 1.4 Reading an `.evtx` can modify it — so Tyto copies first

This is the reason `eventlog_parser` works the way it does.

An `.evtx` copied out of a running system is marked **dirty** in its header. Opening a
dirty log through the Event Log API makes the Event Log service recover it and write
the repaired header back — so parsing a collected log **in place** changes the file
after the collector has already hashed it, and every later integrity check on that run
reports the artifact as not matching. That reads as tampering.

*Measured on a real `collect --artifact all --analyze` run:* of 382 EVTX files just
collected, 113 were rewritten 37 seconds after the collector finished. The two
modification-time windows did not overlap, which is what proved the parser was the
cause. Only the large active logs changed; an idle log is not dirty, which is why
testing with a clean log leads to the conclusion that there is no bug.

So the parser **copies each log into a staging directory under the run's own output,
parses the copy, and deletes it** — one log at a time, so the extra disk cost is one
file rather than the whole `winevt\Logs`. Staging also protects the live path: without
it, analyzing a running host would write to that host's own event logs during an
operation meant only to read.

**A log that cannot be staged is skipped and named, never parsed in place.** Losing one
log's events is recoverable by re-running; silently altering evidence is not. Those
failures are surfaced as a warning in the run summary.

### 1.5 How Tyto handles it

| | |
|---|---|
| On the host | `%SystemRoot%\System32\winevt\Logs\*.evtx` |
| Collector | `eventlog` (category `eventlog`) |
| In the run | `eventlog/` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `eventlog_parser` (offline-capable) |
| Output | `Analyzer/eventlog_parser/eventlog_records.csv` |

Which logs to parse can be selected in the interactive run configuration; by default
the collector takes them all.

**Long paths.** The staged copies are numbered (`0.evtx`, `1.evtx`) rather than named
after their channel. Channel names reach 90 characters, and the staging copy runs
inside .NET Framework code where `File.Copy` still enforces `MAX_PATH` — *measured:*
analyzing the same run into a deep output directory lost 4 logs and 2,463 events, with
11 logs reporting that the fully qualified file name must be less than 260 characters.
Numbering the staged copies restored the output byte-for-byte. Nothing downstream sees
the number, because `SourceFile` is written from the original name.

Since 2026-10-16 the parser no longer goes through .NET's path APIs at all: the source,
the staged copy and the CSV are opened through Win32 with extended-length (`\\?\`)
paths, so the output directory's depth does not matter. *Measured:* before, an `-o`
197 characters deep failed the analyzer outright, because the CSV's own path passed
260; with a 314-character `-o` all 18 analyzers succeed and their 51 CSVs are
byte-for-byte identical to a short `-o`.

---

## 2. Tyto results

One file, one row per event: `eventlog_records.csv`.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `SourceFile` | the `.evtx` file the event came from, e.g. `Security.evtx` | never |
| 2 | `LogName` | the channel the event was logged to [1] | the record carries none |
| 3 | `ProviderName` | the provider that published the event [1] | the record carries none |
| 4 | `Id` | the event identifier — the same value for every event of that type [1] | never |
| 5 | `Level` | severity name from the table in 1.3, or `Level<n>` for a provider-defined level | never |
| 6 | `TimeCreatedUTC` | when the event was created [1], rendered as RFC3339 in UTC | the record carries no time |
| 7 | `RecordId` | the event's record number within its log [1] | the record carries none |
| 8 | `ProcessId` | process id **of the provider that logged the event** [1] — see note 2 | the record carries none |
| 9 | `ThreadId` | thread id within that provider [1] | the record carries none |
| 10 | `MachineName` | the computer the event was logged on [1] | the record carries none |
| 11 | `UserId` | SID of the account whose context published the event [1] | the record carries none — common |
| 12 | `Message` | the event's own data fields as `Name=Value` pairs separated by a pipe — **not** the sentence Event Viewer shows; see note 6 | the event carries no EventData or UserData |

### Reading it

1. **`Id` is only unique within a provider.** Event ID 4624 means a logon only when
   `ProviderName` is `Microsoft-Windows-Security-Auditing`; the same number means
   something else elsewhere. Always filter on columns 3 and 4 together.
2. **`ProcessId` is the provider's process, not the event's subject.** Microsoft
   defines it as "the process identifier for the event provider that logged this
   event" [1]. For a process-creation event the process being described is in the
   event's own data, not in this column — it is in `Message` (note 6). *Measured:* a
   4624 with `ProcessId` 1408 here carried `ProcessId=0x564 |
   ProcessName=C:\Windows\System32\services.exe` in `Message` — the process that
   requested the logon, which is not the provider. Do not join column 8 to a process
   list expecting the subject.
3. **`UserId` is often empty, and that is not an error.** It is "the security
   descriptor of the user whose context is used to publish the event" [1] — many
   providers publish as a service account or record no context at all. *Measured on a
   real host:* roughly two thirds of rows carry a SID.
4. **`Level: LogAlways` is not an error level.** Level 0 means the event is logged
   regardless of level filtering. *Measured:* Security auditing events commonly carry
   it, so filtering for "errors" by level excludes most of the Security log.
5. **`Level<n>` is a provider-defined level** (1.3), not a parse failure. The number is
   the raw level value.
6. **`Message` is the event's data, not its description.** It holds the fields the
   record itself stores — its `EventData` or `UserData` — as `Name=Value` pairs
   separated by ` | `, e.g. for a 4624:
   `SubjectUserSid=S-1-5-18 | ... | TargetUserName=SYSTEM | ... | LogonType=5 | ...`.
   - Fields appear in the order the event stores them, with every value exactly as
     logged: `-` and empty values stay, and multi-line values (a 4672's
     `PrivilegeList`, a PowerShell 4104's script block) keep their line breaks, so a
     cell can span lines.
   - Classic events whose fields have no name are numbered by position: `Data[0]`,
     `Data[1]`, …
   - For `UserData`, each field is named after its XML element.
   - Values may themselves contain ` | ` or `=`; split on the field names you expect,
     not blindly on the separator.
   - Empty when the event carries no data fields — *measured:* 18,875 of 361,508 rows
     on a real host.
   - `(event data unreadable: <reason>)` when the record could not be rendered — the
     row is kept.

   The human-readable sentence Event Viewer shows is **not** produced. It is that
   provider's message template filled with these same fields, and rendering it
   resolves the template from the provider's message-table resources per event —
   slow, and resolved against the providers installed **on the machine doing the
   parsing**, so an offline analysis would produce different text, or none, from a
   live one for the same event. The fields here come only from the `.evtx`, so live
   and offline output are identical.
7. **`RecordId` is per log, and gaps are meaningful.** Record numbers increase within
   a channel; a gap where none should be is worth noticing, though normal rollover
   also produces one.
8. **`MachineName` should be constant across a run.** A row naming a different machine
   is an event forwarded or copied from elsewhere.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `TimeCreatedUTC` | every timeline artifact — `prefetch_run_times.csv`, `usnjrnl_parser`'s `TimestampUTC`, `userassist_parser`'s `LastExecutedUTC` |
| `UserId` (SID) | [$Secure:$SDS](Secure-SDS.md)'s `OwnerSID`, and the per-user registry artifacts |
| `MachineName` | `manifest.json`'s hostname; the shell link `MachineID` columns |
| `ProviderName` | the `services` output of the `autoruns` collector, for a service that both runs and logs |

## 4. Timestamps

`TimeCreatedUTC` is RFC3339 in **UTC**.

This column needs a note the other analyzers do not. It is produced inside embedded
C#, where .NET hands the reader a `DateTime` in **local** time — so a conversion is
applied here, unlike every artifact whose value is stored as a UTC FILETIME. It is
rendered with the round-trip `"o"` format and the **invariant culture**. Both choices
are deliberate: an earlier version used the session's culture, which made the column
whatever the operator's regional settings said — one format on one host, another
elsewhere, and neither joinable against the RFC3339 the rest of the run writes.

## 5. Verification status

Verified against real `.evtx` files collected from Windows 10 and Windows 11 hosts, across
hundreds of channels in one run. The row counts match the event counts in the files.

Limits worth stating:

- **`Message` is the event's data fields, not Event Viewer's rendered sentence**
  (note 6). *Measured* on 361,508 events from 386 logs: 342,633 carry fields, the rest
  have none, 0 unreadable.
- **Parsing goes through the Windows Event Log API, not a standalone EVTX reader.** So
  this analyzer runs on Windows only, and a log the API refuses is skipped and named
  rather than parsed another way.
- **A log that is missing or short is named in the run summary**: one that could not be
  collected, could not be staged (1.4), would not open, or stopped partway.

## 6. References

1. Microsoft, [*EventRecord Class*](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader.eventrecord) — the definition of every property this CSV reports, including the wording that `ProcessId` and `ThreadId` belong to the provider, `ToXml()`, the source of `Message`, and `FormatDescription()`, the rendered text this CSV does not produce.

2. Microsoft, [*LevelType Complex Type*](https://learn.microsoft.com/en-us/windows/win32/wes/eventmanifestschema-leveltype-complextype) — the predefined level values and their meanings, and the 16–255 range reserved for provider-defined levels.

3. Microsoft, [*[MS-EVEN6]: EventLog Remoting Protocol Version 6.0*](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-even6/18000371-ae6d-45f7-95f3-249cbe2be39b) — the protocol specification behind the Windows Event Log API.
