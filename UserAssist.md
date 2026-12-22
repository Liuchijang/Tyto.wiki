# UserAssist

**Question it answers:** what a specific user launched through Windows Explorer, how
many times, and when they last did it.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What UserAssist is

UserAssist "contains settings and data of programs that were launched via Windows
Explorer (explorer.exe)" [1], in each user's own hive:

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist
```

Under it, one subkey per **GUID**, and under each GUID a `Count` subkey holding the
entries. [1] The GUID groups entries by how the program was started.

The scope is the point and the limit: it records interactive launches through the
shell. Programs run from a command line, a service or a scheduled task are not
recorded here. [2]

Logging is a setting — `Settings\NoLog` disables it, and `Settings\NoEncrypt` disables
the name obfuscation described below — and the `Settings` subkey does not exist by
default. [1]

### 1.2 Names are ROT-13 obfuscated

Entry names are stored **ROT-13** encoded, applied only to characters in the ASCII
`[A-Za-z]` range; digits and anything at or above 0x80 are left alone. [1] So
`HRZR_PGYFRFFVBA` in the hive is `UEME_CTLSESSION`.

Beside real program names, a set of `UEME_*` names appears, each meaning a category
rather than a program: [1]

| Name | Meaning |
|---|---|
| `UEME_CTLSESSION` | session identifier — not a program entry |
| `UEME_RUNPATH` | executed programs |
| `UEME_RUNPIDL` | programs started via a shell item list, e.g. a shortcut |
| `UEME_RUNCPL` | executed control panel applets |
| `UEME_RUNWMCMD` | programs started via a Run command |
| `UEME_UISCUT` | started via a Desktop shortcut |
| `UEME_UIQCUT` | started via a Quick Launch shortcut |
| `UEME_UIHOTKEY` | started via a hotkey |
| `UEME_UITOOLBAR` | started via an Explorer toolbar button |

### 1.3 Two record formats, and which fields are actually known

The record layout depends on the `Version` value of the GUID subkey: version 3 on
Windows 2000 through Vista, version 5 from Server 2008 / Windows 7 onward. [1]

| | Version 3 (16 bytes) | Version 5 (72 bytes) |
|---|---|---|
| Number of executions | offset 4 | offset 4 |
| Last execution time (FILETIME) | offset 8 | offset 60 |
| "focus count" | — | offset 8 |
| "focus time" | — | offset 12 |

The quotation marks are deliberate. The reference description records offsets 8 and 12
of the version 5 record as **unknown**, "sometimes referred to as number of
application focuses" and "sometimes referred to as application focus time", and asks
whether the meaning differs per GUID. [1] Treat those two columns as a widely used
interpretation, not as a documented fact.

**On version 3 the execution counter is offset by 5** — the stored value includes a +5
that must be subtracted to get the real count, and a stored 0 means the program was
removed from the Start Menu list. [2] Tyto subtracts it.

### 1.4 Known GUIDs

The reference description lists these, with the two most common annotated as
assumptions rather than documented facts: [1]

| GUID | Windows | Description |
|---|---|---|
| `{CEBFF5CD-ACE2-4F4F-9178-9926F41749EA}` | 7, 8, 10, Server 2008 R2 | *assumed:* executable file execution |
| `{F4E57C4B-2036-45F0-A9AB-443BCFE33D9F}` | 7, 8, 10, Server 2008 R2 | *assumed:* shortcut file execution |
| `{9E04CAB2-CC14-11DF-BB8C-A2F1DED72085}` | 8, 10 | — |
| `{A3D53349-6E61-4557-8FC7-0028EDCEEBF6}` | 8, 10 | — |
| `{F2A1CB5A-E3CC-4A2E-AF9D-505A7009D442}` | 8, 10 | — |
| `{FA99DFC7-6AC2-453A-A5E2-5E2AFF4507BD}` | 8, 10 | — |
| `{BCB48336-4DDD-48FF-BB0B-D3190DACB3E2}` | 8.1 | — |
| `{B267E3AD-A825-4A09-82B9-EEC22AA3B847}`, `{CAA59E3C-4792-41A5-9909-6A6A8D32490E}` | 8 | — |
| `{5E6AB780-7743-11CF-A12B-00AA004AE837}` | 2000–Vista | Microsoft Internet Toolbar |
| `{75048700-EF1F-11D0-9888-006097DEACF9}` | 2000–Vista | ActiveDesktop |
| `{0D6D4F41-2994-4BA0-8FEF-620E43CD2812}` | XP, Vista | *assumed:* IE7 |

*Measured on real hives:* on a Windows 10 host the overwhelming majority of entries
sit under the two annotated GUIDs, and the remaining GUIDs each hold a single
`UEME_CTLSESSION` value or nothing.

### 1.5 How Tyto handles it

| | |
|---|---|
| On the host | each user's `NTUSER.DAT` |
| Collector | `registry` (category `registry`) |
| In the run | `registry/users/<user>/NTUSER.DAT` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `userassist_parser` (offline-capable) |
| Output | `Analyzer/userassist_parser/userassist_entries.csv` |

Every collected `NTUSER.DAT` is parsed, one directory per user profile, so a run
covers all profiles that were collected rather than only the operator's. The hives are
parsed from the file, never mounted. The live registry is read only when the
`registry` collector was not part of the run at all.

---

## 2. Tyto results

One file, one row per value under a GUID's `Count` key.

| # | Column | Meaning | Blank or `N/A` when |
|---|---|---|---|
| 1 | `Username` | the profile directory the hive came from | never |
| 2 | `HiveSource` | `NTUSER.DAT` for a collected hive, `LiveNTUSER` when read from the running registry | never |
| 3 | `GUID` | the GUID subkey the entry belongs to, i.e. how the program was started (1.4) | never |
| 4 | `ValueName` | the value name **as stored** — ROT-13 obfuscated | never |
| 5 | `DecodedValue` | column 4 with ROT-13 reversed: the program name, path or `UEME_*` category | never |
| 6 | `RunCount` | number of executions; on the version 3 format the stored +5 offset has been subtracted (1.3) | blank for a `Session` or `Unknown` row |
| 7 | `FocusCount` | version 5 offset 8 — the field commonly read as a focus count (1.3) | blank on version 3, which has no such field, and as above |
| 8 | `FocusTimeMS` | version 5 offset 12 — the field commonly read as focus time, in milliseconds | as above |
| 9 | `LastExecutedUTC` | last execution time from the record | blank when the record's FILETIME is 0 — a real and common case |
| 10 | `KeyLastWriteTimestamp` | last write time of the `Count` key, shared by every row from that key | never |
| 11 | `Format` | `Vista+` for a record of 68 bytes or more, `XP` for 16 bytes or more, `Session` for `UEME_CTLSESSION`, `Unknown(<n>)` otherwise | never |

Rows are sorted by user, then GUID, then decoded value.

### Reading it

1. **`DecodedValue` is not always a path.** *Measured on real hives:* it can be a
   drive-anchored path, a bare program name, an AUMID for a packaged application, or a
   path prefixed by a **known folder GUID** such as
   `{1AC14E77-02E7-4E5D-B744-2EB1AE5198B7}\CredentialUIBroker.exe`. Tyto does not
   resolve those GUIDs; the reference list is libfwsi's known folder identifiers [1].
   A third of the rows on a normal desktop carry such a prefix, so filtering on a
   literal `C:\` misses them.
2. **A `UEME_*` row is a category marker, not a program.** In particular
   `UEME_CTLSESSION` is a session identifier whose record has a different structure
   entirely [1]; it still gets a row, with `Format: Session` and no counts.
3. **`LastExecutedUTC` is blank for a substantial share of rows**, because the
   record's FILETIME is 0. That is the artifact, not a parse failure — and the reason
   the cell is empty rather than `N/A` is that one unconvertible cell makes an importer
   reject the whole file.
4. **`KeyLastWriteTimestamp` is per-key, not per-row.** Every entry under one GUID's
   `Count` key carries the same value, and it dates the last change to any of them.
   `LastExecutedUTC` is the per-entry fact.
5. **`RunCount` counts Explorer launches only.** A program with a high count that
   never appears in Prefetch is unusual; a program in Prefetch with no UserAssist row
   is ordinary — it was started by something other than the shell. [2]
6. **`FocusCount` and `FocusTimeMS` rest on an undocumented reading of two fields**
   (1.3). They are useful as a relative signal — a program with a large focus time was
   in the foreground a long time — and should not be quoted as a measurement.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `DecodedValue` as a path or program name | `prefetch_parser`, `amcache_parser`, `shimcache_parser` — UserAssist is the only one of the four that attributes the launch to a **user** |
| `Username` | every other per-user artifact: `recentdocs_parser`, `runmru_parser`, `recentfiles_parser`, `jumplist_parser`, the browser parsers |
| `LastExecutedUTC` | `prefetch_parser`'s `RunUTC`, `eventlog_parser` process creation events |

## 4. Timestamps

Both timestamp columns are RFC3339 in **UTC**, taken from the artifact without
conversion — the values are FILETIMEs [1]. A blank `LastExecutedUTC` means the record
held 0.

## 5. Verification status

Verified against real collected `NTUSER.DAT` hives from Windows 10 and Windows 11 hosts, which use
the version 5 record — reported as `Format: Vista+`.

The version 3 record, including the −5 counter adjustment, is implemented from the
published description [1] [2] and not confirmed against a real XP-era hive.

Two deliberate gaps: **the GUID is reported, not translated**, because the reference
description marks the two common meanings as assumptions; and **the `Version` value of
the GUID subkey is not read** — the record shape is chosen by data length instead,
which is why `Format` can report `Unknown(<n>)` for a record of unexpected size rather
than guessing at its fields.

A user's hive that cannot be read is named in the run's warnings.

- **Transaction logs are collected but not replayed.** When the hive was copied with
  changes still pending in its `.LOG1`/`.LOG2`, the run warns that the newest entries may
  be missing.

## 6. References

1. libyal, [*User Assist key*](https://github.com/libyal/winreg-kb/blob/main/docs/sources/explorer-keys/User-assist.md) — winreg-kb documentation. The key path, the GUID table, ROT-13 obfuscation, the `UEME_*` names, the version 3 and version 5 record structures, and the `Settings` values.

2. Didier Stevens, [*UserAssist*](https://blog.didierstevens.com/programs/userassist/) — the +5 counter offset and what a stored 0 means, the Explorer-only scope, and the format change in Windows 7.
