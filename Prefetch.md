# Prefetch

**Question it answers:** what executables ran on this machine, when, how often, and
which files each run pulled in.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What Prefetch is

Prefetch is a **performance** feature, not a logging feature. Since Windows XP the
SysMain service has watched "up to the first 10 seconds of application startup" and
written what the application loaded to a per-application file in
`%SystemRoot%\Prefetch`, so the next launch can read those pages in one efficient
batch. [1]

Each file is named `<executable filename>-<prefetch hash>.pf`, where the hash covers
the **full path** the program ran from, not just its name. [1] [2] The same executable
launched from two directories therefore leaves two separate records, each accounting
only for the runs from its own path. [2] [3]

### 1.2 What a record holds

1. the executable name (maximum 29 characters) and the prefetch hash;
2. a **run count**;
3. **last run times** — one FILETIME in versions 17 and 23, **eight** from version 26
   onward, most recent first, "or 0 if not set";
4. **volume information** per volume the run touched: device path, volume serial
   number, volume creation time;
5. the **files and directories** referenced during the traced launch window — on NTFS,
   a file reference is an MFT entry index plus a sequence number. [2]

| Format version | Windows release [2] |
|---|---|
| 17 | XP, Server 2003 |
| 23 | Vista, 7 |
| 26 | 8.0, 8.1 |
| 30 | 10 |
| 31 | 11 |

Two Windows 10 changes matter when reading the output: the file on disk became a
compressed container (`MAM` header plus Microsoft XPRESS Huffman data), and a volume
inside the record is named `\VOLUME{…}` instead of `\DEVICE\HARDDISKVOLUME#`. [2]

**A run time in the record is the launch time.** Published advice to subtract ten seconds
[3] is about the `.pf` *file's* own timestamps, because the file is written when the trace
ends. *Measured:* of 19 run times that could be matched against
[UserAssist](UserAssist.md) for the same launch, 15 agree to the second. Of 241 `.pf`
files, 92 were last written 9 to 10 seconds after the run time inside them.

### 1.3 Why a record can be missing

Prefetch is enabled by default on Windows [3], but it can be turned off and it is
capped, so **absence is not proof that a program never ran**:

- `EnablePrefetcher` under
  `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\PrefetchParameters`
  controls the feature [4] — `0` disabled, `1` application prefetching, `2` boot
  prefetching (the default on Windows Server 2003 only), `3` both, which is the default
  on desktop Windows [5]. For SSD drives Prefetch is disabled by default. [4]
- The folder holds at most "1,024 prefetch files [on Windows 8 and newer] while
  Windows 7 and older can hold a total of 128" [3], and older records make way for new
  ones once it is full.

The folder also contains files that are not records, such as `Layout.ini` [1] [4].
Tyto collects only `*.pf`.

### 1.4 How Tyto handles it

| | |
|---|---|
| On the host | `%SystemRoot%\Prefetch\*.pf` |
| Collector | `prefetch` (category `execution`) |
| In the run | `execution/prefetch/` — the `.pf` files, copied byte-for-byte |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `prefetch_parser` (offline-capable) |
| Output | `Analyzer/prefetch_parser/` — four CSVs |

The analyzer decompresses the container and reads the record's contents, so every
value in the output comes from inside the file and survives being copied.

`prefetch_parser` reads the run's own collected copies and never falls back to the
live host. If the run does not hold `execution/prefetch/` the module reports
*skipped*, rather than parsing the analyst's machine into a CSV filed under the
subject's hostname.

---

## 2. Tyto results

| File | One row per | Contents |
|---|---|---|
| `prefetch_files.csv` | `.pf` file | inventory — what has run, last run time, run count |
| `prefetch_run_times.csv` | execution | every recorded execution, newest first |
| `prefetch_volumes.csv` | volume referenced by a record | device path, serial number, creation time |
| `prefetch_references.csv` | file or directory a run loaded | the paths a traced launch touched |

`prefetch_files.csv` and `prefetch_run_times.csv` carry the same run times in two
shapes: one row per program with eight timestamp columns, and one row per execution.

### 2.1 `prefetch_files.csv`

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `SourceFile` | `.pf` file name as collected, e.g. `7ZFM.EXE-56DE4F9A.pf` | never |
| 2 | `ExecutableName` | program name stored **inside** the record (max 29 characters) | the record did not parse |
| 3 | `PrefetchHash` | 8 hex digits: the path hash stored inside the record | the record did not parse |
| 4 | `HashMatchesFileName` | `true` if that hash equals the one in the file name. The format description states the two "should correspond" [2] | the record did not parse |
| 5 | `Version` | format version — see the table in 1.2 | the record did not parse |
| 6 | `FieldLayout` | which shape the record was read as. The name is the version plus the variant where a version has more than one: `30v2` and `31v2` are the 212-byte variant 2 of the published version-30 file information structure, `30v1` the 220-byte variant 1, which keeps its run count 8 bytes further in [2]. The record states which by declaring its block size, so this column reports rather than guesses. A value naming a different version than column 5 means the record declared a shape that version is not known to have, and was read through the layout that matches it | the record did not parse |
| 7 | `Compressed` | `true` if the file was a `MAM` / XPRESS Huffman container, which is the normal case from Windows 10 (1.2) | the record did not parse |
| 8 | `DeclaredRecordSize` | the file size field in the record's own header [2] | the record did not parse |
| 9 | `ParsedRecordSize` | bytes actually decompressed and read. A mismatch with column 8 means the record's declared size disagrees with the bytes present | the record did not parse |
| 10 | `RunCount` | total executions the record counts for this program | the record did not parse |
| 11 | `RunTimeCount` | how many run-time slots are populated (1–8) | the record did not parse |
| 12 | `LastRunUTC` | most recent execution | the record did not parse |
| 13–19 | `PreviousRun1UTC` … `PreviousRun7UTC` | the older executions, newest first | the slot is 0 — a program run fewer than 8 times, or a version that stores one run time |
| 20 | `VolumeCount` | volumes this record references | the record did not parse |
| 21 | `DirectoryCount` | directories listed across those volumes | the record did not parse |
| 22 | `LoadedFileCount` | file paths the traced runs loaded | the record did not parse |
| 23 | `ParseError` | why this record could not be read | the record parsed — the normal case |

#### Reading it

1. **Use the run times as they are.** They are launch times; nothing needs subtracting
   (1.2).
2. **`RunCount` and `RunTimeCount` are not the same number, and the gap is
   expected.** From version 26 a record keeps at most eight run times while counting
   every execution, so a run count in the hundreds beside eight populated slots is
   normal: the history before `PreviousRun7UTC` is gone from the artifact, not missing
   from the output. Versions 17 and 23 store one run time by design [2], so
   `RunTimeCount: 1` there says nothing about how often the program ran.
3. **`HashMatchesFileName: false` means the record's own hash no longer agrees with
   its file name**, which the format description says should correspond [2] — the file
   was renamed after Windows created it.
4. **A row with `ParseError` set and everything else empty is a finding, not a tool
   failure.** The file was collected at its correct size and its contents could not be
   read — for example a binary an endpoint security product blocked, whose bytes copied
   as all zeroes; `manifest.json` flags those as `zero_filled`. A record silently
   dropped from the CSV would be indistinguishable from a program that never ran, so
   it gets a row instead.
5. **There are no `Created` / `Modified` / `Accessed` columns for the `.pf` file, and
   this is a deliberate departure.** A widely used technique reads the `.pf` file's own
   timestamps as first and last execution [3]. That works on a live file system and not
   on a collected artifact: nothing in Tyto preserves file times on a copy, so the
   columns would record when Tyto copied the file, and the same run analyzed twice
   would differ in them. The `.pf` file's timestamps as seen at collection time are
   recorded in `manifest.json`; last execution is `LastRunUTC`, which comes from inside
   the record.

### 2.2 `prefetch_run_times.csv`

| # | Column | Meaning |
|---|---|---|
| 1 | `RunUTC` | one execution |
| 2 | `ExecutableName` | program that ran |
| 3 | `SourceFile` | `.pf` the run time came from |
| 4 | `RunIndex` | slot inside the record — `0` is the most recent, `7` the oldest |
| 5 | `TotalRunCount` | the record's run count, repeated on every row for context |

Sorted newest first. No column here is ever blank: a record that did not parse
contributes no rows.

### 2.3 `prefetch_volumes.csv`

| # | Column | Meaning |
|---|---|---|
| 1 | `SourceFile` | `.pf` this volume block came from |
| 2 | `ExecutableName` | program that referenced the volume |
| 3 | `VolumeIndex` | position in the record, `0` upward |
| 4 | `DevicePath` | volume as the record names it — `\VOLUME{…}` from Windows 10, `\DEVICE\HARDDISKVOLUME#` before it (1.2) |
| 5 | `SerialNumber` | volume serial number, 8 hex digits |
| 6 | `VolumeCreatedUTC` | volume creation time |
| 7 | `DirectoryCount` | directories the record lists on this volume |
| 8 | `FileReferenceCount` | how many file references the record declares for this volume — on NTFS, MFT entry index plus sequence number [2] |

Columns 5 and 6 come from the volume information structure's own serial number and
creation time fields [2]. *Measured on collected artifacts, not documented:* in the
`\VOLUME{…}` form the two halves of the identifier are those same two values — the
creation time as a FILETIME in hex, then the serial number — so columns 4, 5 and 6 are
one fact rather than three independent ones.

A volume serial that no drive on the subject carries points at removable or network
storage that was attached when the program ran. Two volumes on one record usually
means the program was installed on one drive and loaded system files from another.

### 2.4 `prefetch_references.csv`

| # | Column | Meaning |
|---|---|---|
| 1 | `SourceFile` | `.pf` the path came from |
| 2 | `ExecutableName` | program whose traced run loaded it |
| 3 | `ReferenceType` | `File` or `Directory` |
| 4 | `Path` | the path as recorded, in device form |

Paths are recorded in device form, not with a drive letter:
`\VOLUME{01dba229d99d89c4-aad9ac0d}\WINDOWS\SYSTEM32\NTDLL.DLL`. The leading component
is the same value as `DevicePath` in `prefetch_volumes.csv`.

This is the largest file the module writes, because it scales with how much software
the machine runs rather than with anything bounded.

The list is what the **traced launch window** loaded — the ten seconds described in
1.1 — not everything the program ever touched. SANS ISC notes it is where "potentially
malicious directory paths or binaries" surface. [3] A path here means the program
referenced it during a monitored startup; a path missing here does not mean it never
did.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `SourceFile` | every other Prefetch CSV — the four files are one record split four ways |
| `SerialNumber`, and the path tail of `Path` | `mft_parser`, `usnjrnl_parser` |
| `ExecutableName` and the full path | `amcache_parser`, `shimcache_parser` — three independent execution artifacts, so agreement between them is much stronger than any one alone |
| `RunUTC` | `eventlog_parser` process creation events (4688, Sysmon 1) |

## 4. Timestamps

Every timestamp column is RFC3339 in **UTC**, taken from the artifact without
conversion — the run times and volume creation time a record holds are FILETIMEs,
which are UTC where Windows stores them [2]. A blank cell means the artifact did not
carry the value; it never means zero and never holds a placeholder such as `N/A`.

What the subject's own clock read is recorded once, in `manifest.json` under
`timezone`. Run metadata — `manifest.json`'s `start_time` / `end_time`, `summary.txt`'s
Started / Finished, the run directory name — is the operator's local time, because it
describes the run rather than the evidence.

## 5. Verification status

**Format versions 30 and 31 have been verified against real artifacts.** 241 files
from a Windows 10 host all read as variant 2, and 441 from a Windows 11 host read the
same way with the record's own hash matching the one in the file name on all 441 —
which is an independent check on the header parse, since the two values are produced
separately.

**Versions 17, 23 and 26 are implemented from the published format description [2] and
covered only by synthetic test fixtures**, which is a weaker guarantee: if your output
reports one of those versions, treat the field-level values as unconfirmed. Every shape
the specification describes now has a field layout, including the 220-byte variant 1 of
version 30, but only the two above have been read off a real disk.

A record whose shape cannot be identified at all comes back as a `ParseError` row
carrying its file name and the reason, never as a row of plausible-looking values.

## 6. References

1. Microsoft, [*What is Application Launch Prefetching?*](https://learn.microsoft.com/en-us/archive/blogs/chadduffey/what-is-application-launch-prefetching) — Microsoft Learn archive. The mechanism, the 10-second trace window, `.pf` naming, `Layout.ini`.

2. J.B. Metz et al., [*Windows Prefetch File (PF) format*](https://github.com/libyal/libscca/blob/main/documentation/Windows%20Prefetch%20File%20(PF)%20format.asciidoc) — libscca documentation. The reference description of the on-disk structures, format versions, hash functions and the `MAM` container.

3. Logan Flook, [*Forensic Value of Prefetch*](https://isc.sans.edu/diary/29168) — SANS Internet Storm Center diary 29168. The eight execution timestamps, the ten-second correction, the 128 / 1,024 retention caps, and the referenced-file list.

4. [*Prefetch*](https://forensics.wiki/prefetch/) — Forensics Wiki. File naming, `PrefetchParameters`, SSD default, other files in the Prefetch directory.

5. [*Prefetcher*](https://en.wikipedia.org/wiki/Prefetcher) — Wikipedia. The documented `EnablePrefetcher` settings 0–3 and their defaults.
