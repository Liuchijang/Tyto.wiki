# WMI (Event Subscriptions and Repository)

**Question it answers:** what code has WMI been configured to run automatically, on
what trigger — including subscriptions that were deleted but whose records still sit in
the repository file.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 Permanent event subscriptions, and why they matter

WMI has an event infrastructure that "produces notifications about changes in WMI data
and services" [1]. Two kinds of consumer exist, and only one is persistent:

> "A **permanent consumer** is a COM object that can receive a WMI event at all times…
> Because a permanent consumer is implemented in the WMI repository and is an
> executable file that is registered in WMI, the permanent event consumer operates and
> receives events after it is created and **even after a reboot of the operating
> system** as long as WMI is running." — Microsoft [1]

A permanent subscription is three objects working together:

| Class | Role |
|---|---|
| `__EventFilter` | **when** — a WQL query naming the event to watch for |
| `__EventConsumer` | **what** — the action to take; one of the standard consumer classes below |
| `__FilterToConsumerBinding` | **the link** — ties one filter to one consumer |

Microsoft recommends they be "compiled into the `\root\subscription` namespace" [1].

Standard consumer classes let an attacker act without writing any provider code [1].
The ones worth recognising:

| Consumer class | Action |
|---|---|
| `CommandLineEventConsumer` | runs a command line |
| `ActiveScriptEventConsumer` | runs a VBScript or JScript |
| `NTEventLogEventConsumer` | writes an event log entry |
| `LogFileEventConsumer` | writes to a text file |
| `SMTPEventConsumer` | sends mail |

This is MITRE ATT&CK **T1546.003**: "adversaries may establish persistence and elevate
privileges by executing malicious content triggered by a Windows Management
Instrumentation (WMI) event subscription", and because "WMI subscription execution is
proxied by the WMI Provider Host process (`WmiPrvSe.exe`)", it "may result in elevated
SYSTEM privileges". [2]

**A clean Windows host has very few of these** — see note 1.

### 1.2 Two independent sources, and why both exist

`wmi_parser` reads two things that answer the same question differently.

**The live CIM query** asks `root\subscription` what WMI answers *now*. It is
authoritative for the running system and impossible offline.

**The repository carve** reads `OBJECTS.DATA`, the WMI object store, and pulls
`__FilterToConsumerBinding`, `__EventFilter` and the consumer instances out of its
bytes. This is the approach `PyWMIPersistenceFinder` and `woanware/wmi-parser`
established, and its advantage is decisive: **it finds records in pages the repository
has already released — a subscription an intruder deleted is still there**, which no
live query can show.

The reader **scans bytes rather than walking the repository structure**. A structural
reader needs `MAPPING*.MAP` to translate logical pages, `INDEX.BTR` to find objects by
a hashed name, and the whole class-definition chain before an instance's packed
properties mean anything. Scanning needs one file. The cost is that **a carve cannot
prove a record is live**.

The two cannot describe different machines: the CIM query is disabled in the only mode
where the store could come from somewhere else. Output file names keep them apart —
`wmi_repository_*` for the carve, `wmi_event_*` / `wmi_filter_*` / `wmi_namespaces` for
the query.

### 1.3 How Tyto handles it

| | |
|---|---|
| On the host | `%SystemRoot%\System32\wbem\Repository\OBJECTS.DATA` (plus `MAPPING*.MAP`, `INDEX.BTR`) |
| Collector | `wmi` (category `system`) |
| In the run | `system/wmi/` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `wmi_parser` (offline-capable) |
| Output | `Analyzer/wmi_parser/` — up to seven CSVs |

Winmgmt holds the repository open for the service's lifetime, so the collector
escalates: plain copy, then backup semantics, then a raw NTFS read.

---

## 2. Tyto results

| File | Source | One row per |
|---|---|---|
| `wmi_repository_bindings.csv` | carve | a binding carved from `OBJECTS.DATA` |
| `wmi_repository_filters.csv` | carve | a filter carved from the store |
| `wmi_repository_consumers.csv` | carve | a consumer a binding refers to |
| `wmi_filter_bindings.csv` | live query | a binding WMI currently holds |
| `wmi_event_filters.csv` | live query | a filter WMI currently holds |
| `wmi_event_consumers.csv` | live query | a consumer WMI currently holds |
| `wmi_namespaces.csv` | live query | a WMI namespace on the machine |

The `wmi_repository_*` set is present in every mode. The rest appear only when the
analyzer is allowed to read the live host.

### 2.1 `wmi_repository_bindings.csv` — start here

A binding is what makes a filter and a consumer into a working subscription, so this
is the file that says whether a persistence mechanism exists.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `ConsumerType` | the consumer class the binding names, e.g. `CommandLineEventConsumer` (1.1) | the reference carried none, or the class name does not end in `EventConsumer`. A custom consumer class is possible, so check `StoreOffset` by hand |
| 2 | `ConsumerName` | the consumer instance's name | as above |
| 3 | `FilterName` | the filter instance's name | the binding names no filter |
| 4 | `FilterQuery` | the filter's WQL query, joined in from the carved filter — **what triggers this** | the filter record was not found in the store |
| 5 | `FilterRecordFound` | whether a filter record matching column 3 was actually carved | never |
| 6 | `BothReferencesPresent` | whether the binding named both a filter and a consumer | never |
| 7 | `StoreOffset` | byte offset in `OBJECTS.DATA` where this record was found | never |

### 2.2 `wmi_repository_filters.csv`

| # | Column | Meaning |
|---|---|---|
| 1 | `Name` | the filter's name |
| 2 | `EventNamespace` | the namespace the query runs in, e.g. `root\cimv2` |
| 3 | `Query` | the WQL query — the trigger condition |
| 4 | `QueryLanguage` | normally `WQL` |
| 5 | `StoreOffset` | where in the store this record was found |

### 2.3 `wmi_repository_consumers.csv`

| # | Column | Meaning |
|---|---|---|
| 1 | `ConsumerType` | the consumer class |
| 2 | `Name` | the consumer instance name |
| 3 | `CarvedFields` | the printable strings recovered from the instance, `\|`-separated — for a `CommandLineEventConsumer` this is where the command line appears |
| 4 | `StoreOffset` | where in the store this record was found |

**Consumers are kept only if a binding names one.** Carving consumer instances on their
own is far too noisy: the class name also appears in provider registrations, class
definitions and localised amendment blocks. Binding references are exact, so they are
used as the filter.

### 2.4 The live-query files

Present only when the analyzer may read the live host.

`wmi_filter_bindings.csv` — `Filter`, `Consumer`, `DeliverSynchronously`,
`MaintainSecurityContext`, `SlowDownProviders`. The first two are the object
references as WMI renders them, e.g. `__EventFilter (Name = "…")`.

`wmi_event_filters.csv` — `Name`, `EventNamespace`, `QueryLanguage`, `Query`,
`CreatorSID`.

`wmi_event_consumers.csv` — 14 columns covering every standard consumer class, so most
are empty on any given row: `ClassName`, `Name`, then `ExecutablePath` and
`CommandLineTemplate` (command-line consumer), `ScriptFileName`, `ScriptingEngine` and
`ScriptText` (script consumer), `Filename` and `Text` (log-file consumer), `Category`
and `EventID` (event-log consumer), `Subject`, `SMTPServer` and `ToLine` (mail
consumer).

`wmi_namespaces.csv` — one column, `Namespace`. An inventory; a namespace outside the
usual set is worth noticing because subscriptions can be placed anywhere.

### Reading it

1. **A clean Windows 10 host yields exactly one binding, one filter and one
   consumer** — the built-in SCM subscription (`SCM Event Log Filter` bound to
   `SCM Event Log Consumer`, an `NTEventLogEventConsumer` querying
   `MSFT_SCMEventLogEvent`). *Measured on a real store, with no false positives across
   the whole file.* **Anything beyond that baseline warrants investigation.** Management
   software can add its own: a host run by Configuration Manager (SCCM) has more than
   one, so compare with a known-good machine of the same kind.
2. **`ConsumerType` tells you the severity immediately.** `NTEventLogEventConsumer`
   writes a log entry. `CommandLineEventConsumer` and `ActiveScriptEventConsumer`
   **run code**, as SYSTEM, whenever the filter matches [2].
3. **`FilterQuery` is the trigger, and its shape is informative.** A query on
   `__InstanceModificationEvent` with a `Win32_PerfFormattedData` class and a
   `TargetInstance` time comparison is the classic scheduling idiom used to fire a
   payload at intervals.
4. **A carved row does not prove the subscription is live** (1.2). Cross-check against
   `wmi_filter_bindings.csv` where the live query ran: **present in the carve but
   absent from the live query is the interesting case** — a subscription that was
   deleted, whose record the repository has not yet overwritten.
5. **`FilterRecordFound: false` means the binding refers to a filter the carve could
   not recover.** The binding is still evidence that a subscription existed; the
   trigger condition is simply not available.
6. **`StoreOffset` is how you verify a row.** It is the byte offset in the collected
   `OBJECTS.DATA`, so any finding here can be confirmed by hand against the artifact
   the manifest hashed.
7. **`CarvedFields` is where a command line surfaces** (2.3). It is the printable
   strings from the instance rather than a parsed property set, so read it as recovered
   text, not as a schema.
8. **`wmi_event_consumers.csv` is sparse by design.** Its 14 columns cover five
   different consumer classes; a row fills only the ones its class defines.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| a command line in `CarvedFields` or `CommandLineTemplate` | `prefetch_parser`, `amcache_parser`, `shimcache_parser` — for whether the payload actually ran |
| `ScriptFileName`, `Filename` | `mft_parser`, `usnjrnl_parser` — for whether the file is still on the volume |
| `CreatorSID` | `eventlog_parser`'s `UserId`, [$Secure:$SDS](Secure-SDS.md)'s `OwnerSID` |
| — | `eventlog_parser`: Sysmon event IDs 19, 20 and 21 record `WmiFilter`, `WmiConsumer` and `WmiBinding` creation [2], which dates what this artifact only shows the state of |

That last row is the important pairing: WMI's repository says a subscription exists but
not when it was created. Sysmon 19/20/21 in the event log dates it.

## 4. Timestamps

**These files carry no timestamps.** The repository records state, not events —
neither the carve nor the live query recovers when a subscription was created.

For that, see Sysmon 19/20/21 in [`eventlog_records.csv`](Event-Log.md), or the
`$MFT`/USN journal timestamps of the repository files themselves.

## 5. Verification status

Verified against a real ~26 MB `OBJECTS.DATA` and a synthetic fixture. Four behaviours
were measured wrong first and each is a bug a fixture alone would have hidden:

| | Why it is done that way |
|---|---|
| An instance's strings do **not** start at the class name | `__EventFilter\0` is followed by a length-prefixed `CreatorSID` before `root\cimv2`. A reader that stops at the first non-printable byte found **zero** filters on a host that plainly had one |
| The class-definition check reads only the first four fields | Checking all twelve ran past the instance into the next record's property table and rejected a valid instance as a definition |
| Fields shorter than two bytes end the heap | Binary regions are single printable bytes separated by NULs; reading them as values produced consumer rows named `"C"` with nonsense payloads |
| Consumers are kept only if a binding names one (2.3) | Carving consumers alone gave 26 candidates for one real consumer |

**Name patterns are `[^"]*`, deliberately wider than the reference implementations'
`[\w\s]*`.** `\w\s` excludes the dots and dashes in a name chosen to blend in with the
system's own — so the narrow form drops exactly the subscriptions most worth finding
while still reporting the built-in SCM one.

Limits worth stating:

- **A carve cannot prove a record is live** (1.2, note 4).
- **The reader does not walk the repository structure** (1.2), so it does not resolve
  class definitions or decode packed property values; `CarvedFields` is recovered text.
- **`MAPPING*.MAP` and `INDEX.BTR` are collected but not parsed.**
- **The live-query files require a live host.** Offline, only the `wmi_repository_*`
  set is produced — which is the set that can show deleted subscriptions anyway.

## 6. References

1. Microsoft, [*Receiving a WMI Event*](https://learn.microsoft.com/en-us/windows/win32/wmisdk/receiving-a-wmi-event) — temporary versus permanent consumers, the persistence of a permanent consumer across reboot, standard consumer classes, and the `\root\subscription` recommendation.

2. MITRE ATT&CK, [*T1546.003: Windows Management Instrumentation Event Subscription*](https://attack.mitre.org/techniques/T1546/003/) — the technique, the three-class structure, execution as SYSTEM via `WmiPrvSe.exe`, and the Sysmon 19/20/21 detection events.

3. Microsoft, [*Standard Consumer Classes*](https://learn.microsoft.com/en-us/windows/win32/wmisdk/standard-consumer-classes) — the properties of each consumer class, which are the columns of `wmi_event_consumers.csv`.

4. David Pany, [*PyWMIPersistenceFinder*](https://github.com/fireeye/PyWMIPersistenceFinder) — the string-scanning approach to carving subscriptions out of `OBJECTS.DATA` that this reader follows.
