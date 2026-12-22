# ShimCache (Application Compatibility Cache)

**Question it answers:** which executables Windows saw on this machine, with the file's
own last-modified time as it was when Windows saw it.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What ShimCache is

Windows keeps an Application Compatibility Infrastructure — the "Shim
Infrastructure" — that redirects an API call from Windows itself to alternative code
so a specific application can be fixed without changing Windows. [1] To decide
whether an executable needs such a fix, Windows caches metadata about the
executables it encounters. That cache is the artifact.

It lives in the `SYSTEM` hive, in one value: [2]

| Windows version | Key |
|---|---|
| 2000, XP | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatibility` |
| 2003 and later | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatCache` |

The value is named `AppCompatCache` and holds one binary blob: a header followed by
an array of entries. [2]

**Entries are written to the registry only at shutdown.** Everything recorded since
the last boot exists only in memory, so a hive collected from a running machine does
not contain the current session. [4]

### 1.2 What an entry holds — it changes with the Windows version

The format is identified by a signature, and which fields exist depends on it: [2]

| Format | Signature | Path | File last modified | File size | Insertion / exec flag | Cache last update |
|---|---|---|---|---|---|---|
| XP | `0xdeadbeef` | ✓ | ✓ | ✓ | — | ✓ |
| Vista, Server 2003 | `0xbadc0ffe` | ✓ | ✓ | — | ✓ | — |
| 7, Server 2008 R2 | `0xbadc0fee` | ✓ | ✓ | — | ✓ | — |
| 8.0 | entry tag `00ts` | ✓ | ✓ | — | — | — |
| 8.1, 10, 11 | entry tag `10ts` | ✓ | ✓ | — | — | — |

The "file last modified" value is the file's own `$STANDARD_INFORMATION` last-modified
time on NTFS [2] — a property of the file at the moment Windows cached it, not a time
of execution. Only the XP format carries a separate cache-update time, and only the
XP, Vista and 7 formats carry a file size or a flag. [2]

Capacity is bounded: a maximum of 96 entries on XP and Server 2003, and up to 1024
from Vista and Server 2008 onward. [4]

### 1.3 What an entry proves — and what it does not

Mandiant's guidance is the reference here, and it is explicit: [3]

> "It is important to understand there may be entries in the Shimcache that were not
> actually executed."

- The cache behaves as a **top-down, least-recently-used queue**: the most recent
  entries are at the top, and an older entry that is re-executed moves back up.
  Adjacent entries therefore tend to belong to the same timeframe. [3]
- On Vista, 7, Server 2008 and Server 2012 an entry carries a **process execution
  flag**, set by CSRSS when a process actually executed; when it is false the entry
  was added by something else, such as a directory being browsed interactively. [3]
- That flag is gone from Windows 10 onward, so on a modern host **a ShimCache entry
  does not indicate execution at all** — only that Windows encountered the file. [4]

### 1.4 How Tyto handles it

| | |
|---|---|
| On the host | the `SYSTEM` hive |
| Collector | `registry` (category `registry`) |
| In the run | `registry/SYSTEM` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `shimcache_parser` (offline-capable) |
| Output | `Analyzer/shimcache_parser/shimcache_entries.csv` |

The collected hive is **parsed from the file**, not mounted into the analyst's
registry, so no privilege is needed and no live registry is touched.

There is no fallback from the collected hive to the live registry. If the run holds
`registry/SYSTEM` and it cannot be read, that is the answer; the live registry is read
only when the `registry` collector was not part of the run at all.

A hive normally contains more than one control set (`ControlSet001`,
`ControlSet002`, …). Tyto reads the `AppCompatCache` value from **every** control set
it finds, records which one each row came from, and drops rows that are identical
across them.

---

## 2. Tyto results

One file, one row per cache entry: `shimcache_entries.csv`.

| # | Column | Meaning | Blank or `N/A` when |
|---|---|---|---|
| 1 | `LastModifiedUTC` | the file's own `$STANDARD_INFORMATION` last-modified time as cached by Windows [2] | blank — the format does not carry it, or the entry has no value |
| 2 | `LastUpdateUTC` | when the cache entry itself was updated | always blank — only the XP format carries this field (1.2), and Tyto does not parse that format |
| 3 | `Path` | the path Windows cached, with the `\??\` device prefix removed | `N/A` if the entry carried none |
| 4 | `FileSize` | file size recorded in the entry | `N/A` — reported only for a Vista/2003-format cache whose entries hold sizes |
| 5 | `ExecFlag` | the insertion flag that Mandiant describes as the process execution flag: `True` when the bit is set, `False` otherwise | `N/A` — the format has no such field (Windows 10 and later) |
| 6 | `ControlSet` | which control set in the hive this entry came from, e.g. `ControlSet001` | `N/A` if unknown |
| 7 | `Format` | the format that was detected: `Windows10+`, `Windows10`, `Windows8.1`, `Windows8`, `Windows7-32`, `Windows7-64`, `Vista/2003-32`, `Vista/2003-64` | `N/A` if undetected |
| 8 | `EntryPosition` | index of the entry inside the cache, `0` at the top | never |

### Reading it

1. **`EntryPosition` is the evidence, not just a row number.** The cache is an
   LRU queue with the most recent activity at the top [3], so position `0` is the most
   recently touched entry and neighbouring positions were touched in the same
   timeframe. Sorting the file by anything else discards that.
2. **`LastModifiedUTC` is not a time of execution.** It is the file's own modification
   time, copied into the cache when Windows encountered the file [2]. A row therefore
   dates the *file*, not the event.
3. **On a Windows 10 or 11 host, treat a row as "Windows saw this file", not "this
   file ran".** The flag that suggested execution does not exist in these formats
   [4] — `ExecFlag` is `N/A` for every row, and that is the format, not a gap in
   parsing.
4. **`N/A` and a blank cell mean the same thing for different reasons.** `N/A` marks a
   field the detected format does not carry. Timestamp columns stay **blank** in the
   same situation, because a consumer that types a date column rejects the whole file
   over one cell reading `N/A`.
5. **An entry can name a packaged application instead of a file path.** *Measured on
   real artifacts, not documented:* on Windows 10 some entries carry a Store/UWP
   package moniker with leading numeric fields rather than a drive-anchored path, and
   those entries have no `LastModifiedUTC` — there is no single file for the value to
   describe.
6. **The same entry can appear once per control set.** Identical rows are dropped, but
   an entry that genuinely differs between `ControlSet001` and `ControlSet002` is kept
   twice, distinguished by column 6.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `Path` | `amcache_parser`, `prefetch_parser` (as `ExecutableName` plus the path in `prefetch_references.csv`), `mft_parser` — ShimCache is the weakest of these as evidence of execution, and the most complete as evidence of presence |
| `LastModifiedUTC` | `mft_parser`'s `SI_ModifiedUTC` for the same file — they should agree if the file has not been replaced since Windows cached it |

## 4. Timestamps

Both timestamp columns are RFC3339 in **UTC**, taken from the artifact without
conversion — the values are FILETIMEs [2], which are UTC where Windows stores them. A
blank cell means the value was absent or the format does not carry it.

Note what is *not* here: ShimCache has no per-entry write time of its own, and the
hive key's own last-write time describes the whole cache, not a row.

## 5. Verification status

The Windows 10 and later format is the one verified against real collected hives, from
Windows 10 and Windows 11 hosts. The Vista,
Server 2003, 7, 8.0 and 8.1 formats are implemented from the published structure
descriptions [2] and are not confirmed against real artifacts of those versions.

**The XP format is not supported.** A cache with the `0xdeadbeef` signature is
reported as a parse error rather than parsed, so an XP hive yields no rows.

**A damaged cache is reported as short.** Entries follow each other without an index, so
one that will not decode ends the list. The rows before it are kept and the run warns how
much was left unread.

- **Transaction logs are collected but not replayed.** When the hive was copied with
  changes still pending in its `.LOG1`/`.LOG2`, the run warns that the newest entries may
  be missing.

For the Vista/2003 and Windows 7 formats, 32-bit and 64-bit entry layouts differ and
nothing in the blob states which applies [2]; Tyto parses both and keeps whichever
yields more readable paths. The chosen layout is reported in column 7.

## 6. References

1. Microsoft, [*Understanding Shims*](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-7/dd837644(v=ws.10)) — the Application Compatibility (Shim) Infrastructure and why Windows keeps compatibility data.

2. libyal, [*Application compatibility cache*](https://github.com/libyal/winreg-kb/blob/main/docs/sources/system-keys/Application-compatibility-cache.md) — winreg-kb documentation. Registry keys, per-version signatures, header sizes, entry fields and entry maxima.

3. Mandiant, [*Caching Out: The Value of Shimcache for Investigators*](https://cloud.google.com/blog/topics/threat-intelligence/caching-out-the-val/) — LRU ordering, the process execution flag, and the limits of ShimCache as evidence of execution.

4. [*Shimcache*](https://notes.qazeer.io/dfir/windows/_artefacts_overview/shimcache) — InfoSec Notes. Serialization to the registry at shutdown, entry maxima per version, and the absence of the insert flag from Windows 10 onward.
