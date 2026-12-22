# SRUM (System Resource Usage Monitor)

**Question it answers:** which application ran, under which account, for how long, how
much CPU and disk it used, and how many bytes it sent and received over which network
— in hourly buckets going back weeks.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What SRUM is

SRUM is a Windows performance-telemetry database, "used to monitor desktop application
programs, services, Windows applications and network connections" [1]. It lives at:

```
C:\Windows\System32\sru\SRUDB.dat
```

and is an **Extensible Storage Engine (ESE)** database [1] — the engine Exchange and Active Directory also use —
not a registry hive.

Two properties make it unusually valuable in an investigation:

- **It is written by Windows for its own purposes**, not as an audit trail, so it is
  not something an intruder thinks to clear.
- **It quantifies.** Every other execution artifact says *that* a program ran; SRUM
  says how long it held the foreground, how many bytes it read and wrote, and how much
  it sent over the network — per application, per user, per hour.

### 1.2 How the data gets there, and how far back it goes

Records are cached in the registry first and flushed to the database periodically:
"the data written to the SRUM ESE database is first cached in the registry and then
flushed to the database periodically" [3], with writes reported as happening "hourly
and at system shutdown" [4]. In the interim "information not yet captured to the
database is stored in the registry" [4].

Two consequences:

1. **The most recent activity may not be in the file yet.** A `SRUDB.dat` collected
   from a running machine can be up to an hour behind, with the newest records still
   in the registry.
2. **The history is long.** "In practice we often see upwards of 60 days of evidence
   within the ESE database" [3], with older entries rolling off as new ones arrive.

### 1.3 One table per provider, named by GUID

SRUM stores one ESE table per data provider, and the table is named after the
provider's GUID. The providers Tyto names:

| GUID | Table |
|---|---|
| `{D10CA2FE-6FCF-4F6D-848E-B2E99266FA89}` | application resource usage |
| `{5C8CF1C7-7257-4F13-B223-970EF5939312}` | application timeline |
| `{973F5D5C-1D90-4944-BE8E-24B94231A174}` | network data usage |
| `{DD6636C4-8929-4683-974E-22C046A43763}` | network connectivity usage |
| `{FEE4E14F-02A9-4550-B5CE-5FA2DA202E37}` | energy usage (and `…}LT` long term) |
| `{D10CA2FE-6FCF-4F6D-848E-B2E99266FA86}` | push notification data |

Windows registers its own providers under
`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SRUM\Extensions`, and Tyto reads
names from there rather than from a fixed list, so a provider added in a later Windows
release is still named correctly.

**A provider Tyto cannot name is still exported**, under a filename derived from its
GUID. Dropping an unrecognised table would silently discard the one artifact an
analyst came for.

### 1.4 `SruDbIdMapTable` is what makes the rest readable

Every provider row identifies its subject by a small integer in `AppId` and `UserId`.
Those integers mean nothing on their own — `SruDbIdMapTable` is the only place they are
defined. Without it, SRUM output is a table of numbers.

Each map entry has an `IdType` that selects how its blob is encoded: **type 3 is a
binary SID**, and everything else is a UTF-16 application identity string. The
application form looks like a path — `\device\harddiskvolume3\…\msedge.exe` — or a
packaged-application identity, or a service moniker.

Tyto resolves both and reports the raw integer **and** the resolved value side by side,
so a row is still usable when the map does not define an id.

### 1.5 How Tyto handles it

| | |
|---|---|
| On the host | `%SystemRoot%\System32\sru\SRUDB.dat` |
| Collector | `srum` (category `system`) |
| In the run | `system/srum/` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `srum_parser` (offline-capable) |
| Output | `Analyzer/srum_parser/` — one CSV per provider table |

The database is locked while Windows runs, so the collector escalates as it does for
registry hives.

The ID map is held in memory — it is bounded by the number of distinct applications and
accounts the machine has seen — which is precisely what lets the provider tables be
streamed rather than materialised.

**Registry enrichment.** Where a provider's name can be resolved from the live
`SOFTWARE` hive or the run's collected copy, the CSV is named after the provider rather
than its GUID (1.3).

---

## 2. Tyto results

One CSV per provider table. Sizes differ by orders of magnitude: application resource
usage and application timeline are the large ones, push notification data is often a
handful of rows.

| File | Records |
|---|---|
| `srum_application_resource_usage.csv` | foreground/background CPU, disk and I/O per application |
| `srum_application_timeline.csv` | in-focus, user-input and render timelines per application |
| `srum_network_data_usage.csv` | bytes sent and received per application per interface |
| `srum_network_connectivity_usage.csv` | when the machine was connected to which network |
| `srum_energy_usage.csv`, `srum_energy_usage_long_term.csv` | battery and energy counters |
| `srum_push_notification_data.csv` | notification type, payload size, network type |
| `srum_vfuprov.csv`, `srum_energy_estimation_provider.csv`, `srum_tagged_energy_provider.csv` | providers whose main value Tyto does not decode (2.6) |
| `srum_<guid>.csv` | any provider the run could not name (1.3) |

### 2.1 The columns every table shares

The first six columns are the same in every provider table, which is what makes them
joinable to each other:

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `SrumEntryId` | the row's identity within its table (the ESE `AutoIncId`) | never |
| 2 | `SrumEntryCreationUTC` | when SRUM wrote this record — the hourly bucket (1.2) | the record carries no timestamp |
| 3 | `AppId` | the raw application id integer (1.4) | never |
| 4 | `AppIdResolved` | that id resolved through `SruDbIdMapTable` — a path, a packaged identity or a service moniker | the map does not define the id |
| 5 | `UserId` | the raw user id integer | never |
| 6 | `UserIdResolved` | that id resolved to a SID | the map does not define the id |

### 2.2 `srum_application_resource_usage.csv`

The table most SRUM analysis starts from: 21 columns, one row per application per user
per bucket.

| # | Column | Meaning |
|---|---|---|
| 1–6 | — | the shared columns (2.1) |
| 7 | `ForegroundCycleTime` | CPU **cycles** consumed while in the foreground — see note 3 |
| 8 | `BackgroundCycleTime` | CPU cycles consumed in the background |
| 9 | `FaceTime` | time the application was in the foreground |
| 10 | `ForegroundContextSwitches` | context switches while in the foreground |
| 11 | `BackgroundContextSwitches` | context switches in the background |
| 12–16 | `ForegroundBytesRead`, `ForegroundBytesWritten`, `ForegroundNumReadOperations`, `ForegroundNumWriteOperations`, `ForegroundNumberOfFlushes` | foreground disk activity |
| 17–21 | the same five `Background*` columns | background disk activity |

### 2.3 `srum_network_data_usage.csv`

| # | Column | Meaning |
|---|---|---|
| 1–6 | — | the shared columns |
| 7 | `InterfaceLuid` | the adapter's locally unique identifier |
| 8 | `InterfaceType` | the adapter type decoded from that LUID, e.g. `IF_TYPE_ETHERNET_CSMACD` — see note 4 |
| 9 | `L2ProfileId` | the network profile id |
| 10 | `L2ProfileName` | the profile name, where it can be resolved — for Wi-Fi, the SSID |
| 11 | `L2ProfileFlags` | profile flags |
| 12 | `BytesSent` | bytes this application sent in this bucket |
| 13 | `BytesReceived` | bytes it received |
| 14 | `TotalBytes` | the sum of columns 12 and 13 |

### 2.4 `srum_network_connectivity_usage.csv`

| # | Column | Meaning |
|---|---|---|
| 1–6 | — | the shared columns |
| 7–10 | `InterfaceLuid`, `InterfaceType`, `L2ProfileId`, `L2ProfileName` | as in 2.3 |
| 11 | `ConnectedTime` | the raw connected-time value |
| 12 | `ConnectedTimeDuration` | that value rendered as a duration |
| 13 | `ConnectStartTimeUTC` | when the connection began |
| 14 | `L2ProfileFlags` | profile flags |
| 15 | `ConnectStopTimeUTC` | derived: the start plus the duration |

This is the table that answers "was this machine on that network, and when".

### 2.5 `srum_application_timeline.csv`

46 columns, one row per application per period. Column names are Windows' own; Microsoft
does not document them, so the meanings below are read from the names and the values.

| # | Column | Meaning |
|---|---|---|
| 1–6 | — | the shared columns |
| 7 | `Flags` | raw flags |
| 8 | `EndTimeUTC` | when the period ended |
| 9–10 | `DurationMS`, `SpanMS` | two lengths Windows records for the period, in milliseconds. Either can be the larger one, and Tyto reports them as stored |
| 11 | `TimelineEnd` | the end of the period as a raw counter |
| 12–22, 43, 44 | `InFocusTimeline`, `UserInputTimeline`, `CompRenderedTimeline`, `CompDirtiedTimeline`, `CompPropagatedTimeline`, `AudioInTimeline`, `AudioOutTimeline`, `CpuTimeline`, `DiskTimeline`, `NetworkTimeline`, `MBBTimeline`, `DisplayRequiredTimeline`, `KeyboardInputTimeline` | bitmaps of activity across the period, as the raw integer. Tyto does not decode the bits |
| 23–30, 42, 45, 46 | `InFocusS`, `PSMForegroundS`, `UserInputS`, `CompRenderedS`, `CompDirtiedS`, `CompPropagatedS`, `AudioInS`, `AudioOutS`, `DisplayRequiredS`, `KeyboardInputS`, `MouseInputS` | the same activities as **seconds**. `InFocusS`, `UserInputS`, `KeyboardInputS` and `MouseInputS` are the ones that show a person at the machine; `AudioInS` shows a microphone in use |
| 31–36 | `Cycles`, `CyclesBreakdown`, `CyclesAttr`, `CyclesAttrBreakdown`, `CyclesWOB`, `CyclesWOBBreakdown` | CPU cycles, raw |
| 37–41 | `DiskRaw`, `NetworkTailRaw`, `NetworkBytesRaw`, `MBBTailRaw`, `MBBBytesRaw` | disk, network and mobile-broadband counters, raw |

**A blank cell means Windows recorded none of that activity for the period.** That is
the usual case: *measured on two real databases*, `InFocusS` is filled on about 1% of
rows.

### 2.6 The remaining tables

All begin with the six shared columns.

**`srum_energy_usage.csv`** — battery state: `EventTimestampUTC`, `StateTransition`,
`DesignedCapacity`, `FullChargedCapacity`, `BatteryChargeLevel`, `CycleCount`,
`ConfigurationHash`, `BatteryCount`, `BatteryChargeLimited`.

**`srum_energy_usage_long_term.csv`** — time on mains and on battery: `ActiveAcTime`,
`CsAcTime`, `ActiveDcTime`, `CsDcTime`, `ActiveDischargeTime`, `CsDischargeTime` in
seconds, each followed by a readable copy (`ActiveAcTimeDuration`,
`CsAcTimeDuration`, `ActiveDcTimeDuration`, `CsDcTimeDuration`,
`ActiveDischargeTimeDuration`, `CsDischargeTimeDuration`); then `ActiveEnergy`,
`CsEnergy`, `DesignedCapacity`, `FullChargedCapacity`, `CycleCount`,
`ConfigurationHash`. All zero on a machine without a battery.

**`srum_push_notification_data.csv`** — `NotificationType`, `PayloadSize`, `NetworkType`.

**`srum_vfuprov.csv`** — `Flags`, `StartTimeUTC`, `EndTimeUTC` and `Usage`, an undecoded
value in hex. The start and end times are what it offers: a period per application.

**`srum_energy_estimation_provider.csv`** (`BinaryData`) and
**`srum_tagged_energy_provider.csv`** (`Metadata`, `Energy Data`, `Tag`) — undecoded
values.

**Windows 11 adds columns** to some tables: `WakeCount` in `srum_network_data_usage.csv`,
`ConnectionType` in the notification table, `BatteryCount` and `BatteryChargeLimited` in
the long-term energy table.

### Reading it

1. **`SrumEntryCreationUTC` is a bucket, not an event time.** SRUM aggregates: a row
   says *this much happened in this window*, not that something happened at that
   instant. Rows sharing a timestamp to the second were written by the same flush.
2. **The last hour may be missing** (1.2). Activity since the most recent flush is
   still in the registry, not in the collected `SRUDB.dat`.
3. **`ForegroundCycleTime` counts CPU cycles, not time.** Some tools relabel it as
   "CPU time", which invites reading it as milliseconds; it is not. Compare values
   between rows rather than converting them to a duration.
4. **`InterfaceType` is derived, not stored.** A LUID is not an index — its top 16 bits
   are the NDIS interface type, so an opaque 16-digit `InterfaceLuid` yields
   `IF_TYPE_ETHERNET_CSMACD` or `IF_TYPE_IEEE80211`. This is what separates a wired
   session from a Wi-Fi one. A type outside the IANA registry is rendered numerically
   rather than guessed at.
5. **`AppIdResolved` is not always an executable path.** *Measured on a real database:*
   it can be a device-form path (`\device\harddiskvolume3\…`), a packaged-application
   identity, or a service moniker of the form `svc.<name>.…`. A filter expecting `C:\`
   misses most rows.
6. **A blank `AppIdResolved` or `UserIdResolved` means the ID map did not define that
   integer** (1.4), not that the row is corrupt. Columns 3 and 5 still carry the raw
   ids, and the same id in another table refers to the same subject.
7. **`UserIdResolved` is a SID, and `S-1-5-…` service accounts are common.** SRUM
   attributes activity to whatever context ran it, which for a service is not a person.
8. **`BytesSent` and `BytesReceived` are per application per interface per bucket.**
   Summing them per application over a time range is the question this table is for —
   a large transfer by an unexpected process is exactly what it surfaces.
9. **A CSV named `srum_<guid>.csv` is a provider Windows did not register a name for**
   (1.3). Its shared columns still work; the rest need the provider's own schema.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `AppIdResolved` as a path | `prefetch_parser`, `amcache_parser`, `shimcache_parser`, `mft_parser` |
| `UserIdResolved` (SID) | `eventlog_parser`'s `UserId`, [$Secure:$SDS](Secure-SDS.md)'s `OwnerSID` |
| `SrumEntryCreationUTC` | every timeline artifact — though as a bucket, not an instant (note 1) |
| `L2ProfileName` | the network profile registry keys, for the SSID a machine joined |

SRUM is the artifact to reach for when the others establish *that* a program ran and
the question is *what it did* — how long, and how much it moved over the network.

## 4. Timestamps

Every timestamp column is RFC3339 in **UTC**.

Two encodings appear in the same database and are handled differently: the `TimeStamp`
column (reported as `SrumEntryCreationUTC`) is an ESE `DateTime`, which the reader hands
back rounded to the millisecond, while several other columns hold a Windows FILETIME as a 64-bit
integer and are decoded as such. Getting that distinction wrong yields either an epoch
date or a six-digit year, so the two sets are listed explicitly in the code rather than
inferred.

`ConnectStopTimeUTC` (2.4) is **derived**, not stored: it is the connection's start plus
its duration.

## 5. Verification status

Verified against real `SRUDB.dat` databases from Windows 10 and Windows 11 hosts. The two
store their pages differently, and versions of Tyto before 2.3 could not read the Windows
11 form at all: `srum_parser` failed there. They also reported `SrumEntryCreationUTC` one
second early on most rows.

 The provider names
in 1.3 were each confirmed against a real database by their column sets rather than
taken on trust, because a wrong provider label on a CSV is worse for an analyst than a
raw GUID.

Limits worth stating:

- **Only the six named providers are labelled.** Others are exported under their GUID
  (note 9).
- **`SruDbIdMapTable` is not exported as a CSV.** Every provider row already carries
  its resolved values, so the map would be redundant.
- **A damaged page or record is skipped and counted.** The table's CSV holds the rest and
  the run warns how much was lost.
- **Rows deleted but not yet erased are included.** ESE marks a record deleted and clears
  it later; one that is still readable is reported like any other.
- **`L2ProfileName` can be `profile <n>`** when the run holds no matching Wi-Fi profile.
- **ESE internal tables are skipped** — `MSysObjects` and the rest are database
  bookkeeping.
- **Column meanings beyond the shared six come from the column names Windows itself
  uses.** SRUM's per-provider schemas are not publicly documented in full [3]; where a
  column's meaning is not evident from its name, this page does not invent one.

## 6. References

1. [*System Resource Usage Monitor (SRUM)*](https://artifacts-kb.readthedocs.io/en/latest/sources/windows/SystemResourceUsageMonitor.html) — Digital Forensics Artifact knowledge base. The database path, the ESE format, and what SRUM monitors.

2. Yogesh Khatri, *Forensic Implications of System Resource Usage Monitor (SRUM) Data in Windows 8* (2015) — the paper that established SRUM's forensic significance.

3. Mike Cohen, [*Digging into the System Resource Usage Monitor (SRUM)*](https://docs.velociraptor.app/blog/2019/2019-12-31_digging-into-the-system-resource-usage-monitor-srum-afbadb1a375/) — Velociraptor. Registry caching and periodic flush, the observed 60-day depth, and the note that some provider tables are not publicly documented.

4. Magnet Forensics, [*SRUM: Forensic Analysis of Windows System Resource Utilization Monitor*](https://www.magnetforensics.com/blog/srum-forensic-analysis-of-windows-system-resource-utilization-monitor/) — hourly writes and writes at shutdown, with interim data held in the registry.
