# Tyto — Artifact and Output Reference

This wiki explains **what Tyto collects and what every column of its CSV output
means**, so a run can be read without reading the source.

One page per artifact. Each page follows the same structure:

| Section | Contents |
|---|---|
| **1. Introduction** | what the artifact is, per Microsoft and the published format descriptions; what it can and cannot prove; how Tyto collects and parses it |
| **2. Tyto results** | every output file, every column, what it means, and **when it is blank** |
| **3. Relationship to other artifacts** | the values this output shares with the rest of a run |
| **4. Timestamps** | how time is recorded in that artifact |
| **5. Verification status** | which format versions have been verified against real artifacts, and what the known limits are |
| **6. References** | the sources every statement in section 1 rests on |

Statements in section 1 are sourced and numbered to that page's references. Anything
established by measuring real artifacts rather than by documentation says so.

---

## Analyzers

An **analyzer** parses a collected artifact into CSV. All 18 run offline —
`tyto analyze --input <run>` produces the same output on an investigator's machine as
on the subject host, and never falls back to reading the live system.

### Execution

| Artifact | Analyzer | Output |
|---|---|---|
| [Prefetch](Prefetch.md) | `prefetch_parser` | `prefetch_files`, `prefetch_run_times`, `prefetch_volumes`, `prefetch_references` |
| [Amcache](Amcache.md) | `amcache_parser` | `amcache_unassociated_file_entries`, `amcache_associated_file_entries`, `amcache_programs`, `amcache_drive_binaries`, `amcache_driver_packages`, `amcache_device_containers`, `amcache_device_pnps`, `amcache_shortcuts` |
| [Jump Lists](Jump-Lists.md) | `jumplist_parser` | `jumplist_files`, `jumplist_automatic`, `jumplist_custom` |
| [Recent Files](Recent-Files.md) | `recentfiles_parser` | `recent_files` |

### Registry

| Artifact | Analyzer | Output |
|---|---|---|
| [ShimCache](ShimCache.md) | `shimcache_parser` | `shimcache_entries` |
| [UserAssist](UserAssist.md) | `userassist_parser` | `userassist_entries` |
| [RecentDocs](RecentDocs.md) | `recentdocs_parser` | `recentdocs_entries` |
| [RunMRU](RunMRU.md) | `runmru_parser` | `runmru_entries` |

### NTFS

| Artifact | Analyzer | Output |
|---|---|---|
| [$MFT](MFT.md) | `mft_parser` | `mft_records` |
| [$UsnJrnl:$J](USN-Journal.md) | `usnjrnl_parser` | `usnjrnl_mft_enriched` or `usnjrnl_records` |
| [$Secure:$SDS](Secure-SDS.md) | `secure_sds_parser` | `secure_sds_entries` |

### System

| Artifact | Analyzer | Output |
|---|---|---|
| [Event Log](Event-Log.md) | `eventlog_parser` | `eventlog_records` |
| [SRUM](SRUM.md) | `srum_parser` | one CSV per provider table |
| [WMI](WMI.md) | `wmi_parser` | `wmi_repository_*` (carved), `wmi_event_*` / `wmi_filter_*` / `wmi_namespaces` (live) |

### Browsers

| Artifact | Analyzers | Output |
|---|---|---|
| [Browsers](Browsers.md) | `browser_history_parser`, `browser_cookies_parser`, `browser_credentials_parser`, `browser_profile_parser` | per user and profile: history, downloads, cookies, logins, autofill, bookmarks, extensions, preferences, omnibox shortcuts, DIPS bounces, media history |

### Shared reference

[**Shell link columns**](Shell-Link-Columns.md) — the 25 columns describing an embedded
shell link, identical in `jumplist_automatic.csv`, `jumplist_custom.csv` and
`recent_files.csv`. Documented once, referenced from both pages.

## Collectors that write CSV directly

Two modules acquire live state and produce CSV with no artifact in between. They are
collectors, not analyzers, because mode decides which side of the run's barrier a
module executes on — and order of volatility puts these first, not last.

| Artifact | Collector | Output |
|---|---|---|
| [Autoruns](Autoruns.md) | `autoruns` | `run_keys`, `startup_folder`, `services`, `scheduled_tasks` |
| [Process Explorer](Process-Explorer.md) | `process_explorer` | `processes`, `process_modules`, `process_connections` |

Neither runs offline: they read live state, so `analyze --input` excludes them.

---

## Conventions that hold across every output file

### A timestamp column holds an RFC3339 instant in UTC, or nothing

Every column named after a time is RFC3339 in **UTC**. There is no local time anywhere
in the analyzer output, and no placeholder: a value that cannot be resolved leaves the
cell **empty**.

That matters more than it looks. A consumer binds such a column to a date type and
rejects the *whole file* on the first cell that will not convert — one raw integer
passed through has cost an entire artifact its 20 columns and every row. A blank cell
costs one value.

**A blank timestamp always means something specific**, and each page's column table
says which: the artifact stored zero, the field was absent, or the format does not carry
it at all.

Almost every value is taken from the artifact without conversion, because a FILETIME, a
WebKit microsecond count and a PE `TimeDateStamp` are all UTC where they are stored.
The exceptions are the three PowerShell- and C#-hosted modules — [Event Log](Event-Log.md),
[Autoruns](Autoruns.md), [Process Explorer](Process-Explorer.md) — where .NET hands back
a local `DateTime`, so those do convert. Their pages say so.

### Run time is separate from evidence time

`manifest.json`'s `start_time` / `end_time`, `summary.txt`'s Started / Finished, and
the run directory name are the **operator's local clock**, because they describe the
run rather than the evidence.

What the **subject's** clock read is recorded once, in `manifest.json` under
`timezone` — Windows' own `TimeZoneKeyName`, the abbreviation, and the offset in
seconds. An offline analysis carries the subject's zone, not the analyst's; where a run
was collected before that field existed the block is absent rather than filled in from
the wrong machine.

### `N/A` versus empty

Some pages have both. `N/A` marks a field the detected **format** does not carry —
[ShimCache](ShimCache.md) uses it, because which fields exist depends on the format
version. Timestamp columns stay empty in the same situation, for the reason above.

### Missing is not the same as failed

| Result | Meaning |
|---|---|
| **Skipped** | the run does not hold the artifact this analyzer reads. A fact about the input |
| **Error** | the artifact is present and could not be parsed |
| **Success with a warning** | something came through, and something did not — the warning says what |

A module fails only if it produced **nothing**. If it produced files *and* an error, the
error is surfaced as a warning rather than discarding the output. **Read the warnings
before concluding that something is absent**: they name every log, hive, drive or record
that could not be read.

### There is no fallback from a collected artifact to the live host

If a run holds an artifact and it cannot be read, that is the answer. The live host is
read only when the collector was not part of the run at all.

The absent fourth case is the point: falling back would parse the *investigator's*
registry, prefetch or event logs into a CSV filed under the subject's hostname, with
nothing saying so. Offline it would be a different machine; live it is the same machine
at a different moment — which is still not the artifact the manifest describes.

### A record that will not parse still gets a row

Where an artifact is a collection of records, one unreadable record does not remove it
from the output. It gets a row carrying its identity and the reason it could not be
read, because a record silently missing from a CSV cannot be told apart from one that
never existed.

This is also how a real finding surfaces: a file collected at its correct size whose
bytes are all zero — an image an endpoint security product blocked — appears as such a
row, and `manifest.json` flags it `zero_filled`.

That flag is set by the ordinary file copy. Three routes are **not** covered by the
check: the NTFS artifacts (`$MFT`, `$UsnJrnl:$J`, `$Secure:$SDS`), registry hives saved
through the Windows registry API, and any locked file that had to be read straight off
the volume. An absent `zero_filled` on one of those means the question was not asked, not that the answer was no.

### A user's name is their profile directory

`Username` is the name of the profile directory, which can differ from the account name.
Profiles kept outside the usual `Users` folder are collected too. When two share a name,
the one elsewhere carries its drive: `alice (D)`.

### Every artifact is hashed on the way out

`manifest.json` records a SHA-256 per collected file, taken from the bytes as they are
written where Tyto does the copying. A file written by a Windows API, by PowerShell or
by the raw volume read is read back once to hash it. `analyze --input` re-hashes the artifacts
the selected analyzers will read and records the result; a mismatch warns and
continues.

### An analyzer does not modify what it reads

Where reading an artifact would change it, the analyzer copies it first and parses the
copy. This is not hypothetical — see [Event Log](Event-Log.md) section 1.4 for the
measurement that made it necessary.

## Reading a run

```
HOSTNAME_YYYYMMDD_HHMMSS/
  manifest.json      per-file SHA-256, sizes, source timestamps, the subject's timezone,
                     the resource limits used, and the analyzed run's identity offline
  summary.txt        per-module outcome, with warnings
  collector.log      what happened, in order
  <category>/        the collected artifacts
  Analyzer/<name>/   the CSVs these pages describe
```

An offline analysis is named `<SUBJECT>_<collection timestamp>_analysis`, after the
run it parsed rather than the machine that parsed it.
