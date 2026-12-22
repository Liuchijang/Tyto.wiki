# Recent Files

**Question it answers:** which documents a specific user opened, from where, and when
they first and last touched each one.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What the Recent folders are

When a user opens a document, Windows leaves a **shell link** in the shell's Recent
folder. Office keeps a second, independent list of its own. Tyto collects both:

| Source label | Folder |
|---|---|
| `Recent` | `%AppData%\Microsoft\Windows\Recent` |
| `OfficeRecent` | `%AppData%\Microsoft\Office\Recent` |

Both hold `.lnk` files — shell links in Microsoft's own format [1] — so every row
carries the full link body. See [Shell link columns](Shell-Link-Columns.md).

Collecting both matters. Office maintains its own MRU rather than using the shell's, so
a document appears in one, the other, or both depending on how it was opened — and
**only the Office list survives a user clearing the shell's Recent list**. *Measured on
a real profile:* the two folders hold comparable numbers of links, with the shell
folder the larger.

The shell's Recent folder is the same directory that holds the
[Jump Lists](Jump-Lists.md) subdirectories [2]; the `.lnk` files sit beside them.

### 1.2 The `.lnk` file's own timestamps are the artifact here

For most artifacts a collected file's own MAC times are worthless, because copying does
not preserve them. For the Recent folder they are the point:

- the `.lnk` is **created** the first time a document is opened,
- and **rewritten** every time after.

So `LinkCreatedUTC` and `LinkModifiedUTC` bracket a user's contact with that document —
first touch and last touch — which is a fact neither the link body nor
`recentdocs_parser` carries.

Getting them out of a *collected* run needs the collector to have recorded them at
acquisition time, because the copy in the run directory is stamped with when Tyto wrote
it. Tyto records the source file's own creation and modification times in
`manifest.json` as it copies, and the analyzer reads them back from there; when the
analyzer runs against a live host it reads them from the file itself. Both routes render
identically, so a row does not say which was used.

*Measured on real profiles:* both columns fill on every link, and they land
milliseconds after the link body's own `TargetModifiedUTC` — Windows writing the link
immediately after touching the file.

### 1.3 How Tyto handles it

| | |
|---|---|
| On the host | the two folders in 1.1 |
| Collector | `recentfiles` (category `execution`) |
| In the run | `execution/recentfiles/users/<user>/{Recent,OfficeRecent}/` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `recentfiles_parser` (offline-capable) |
| Output | `Analyzer/recentfiles_parser/recent_files.csv` |

The extension is matched **case-insensitively**, which is not pedantry: *measured on
real profiles*, the shell folder spells it `.lnk` and Office spells it `.LNK`, so
matching one spelling silently drops every link from the other folder. `desktop.ini`
and Office's other MRU files sit in these folders and are not taken.

---

## 2. Tyto results

One file, one row per shell link.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `User` | profile the link came from | never |
| 2 | `Source` | `Recent` or `OfficeRecent` (1.1) | never |
| 3 | `SourceFile` | the `.lnk` file name, which is the document name plus the extension | never |
| 4 | `LinkCreatedUTC` | when the `.lnk` was created — **first time this document was opened** (1.2) | the run was collected before Tyto recorded source timestamps |
| 5 | `LinkModifiedUTC` | when the `.lnk` was last written — **last time this document was opened** | as above |
| 6–30 | — | the [shell link columns](Shell-Link-Columns.md) |

### Reading it

1. **Columns 4 and 5 are what this artifact adds.** Every other column describes the
   *target*; these two describe the user's contact with it. Equal values mean the
   document was opened once. A link created *after* it was modified (72 of 5,527 on one
   host) was copied here from somewhere else, so its creation time dates the copy.
2. **A row is evidence a document was opened, not that it still exists.** The link
   survives the file. Check `TargetIDAbsolutePath` against `mft_parser` for whether the
   file is still on the volume.
3. **`Source: OfficeRecent` with no matching `Recent` row is worth noticing.** It can
   mean the document was opened from inside an Office application rather than through
   the shell — or that the shell's Recent list was cleared and Office's was not (1.1).
4. **`DriveType` and `VolumeSerialNumber` answer "opened from where".** A document
   opened from removable media or a share leaves the same kind of row as a local one,
   distinguished only by those columns and `NetworkShare`.
5. **Compare `TargetIDAbsolutePath` with `LocalPath`.** They come from two independent
   structures in the link, so agreement is a real check on the path
   ([Shell link columns](Shell-Link-Columns.md), 1.1). *Measured on real profiles:*
   where both resolve to a drive-anchored path they agree on every link.
6. **A blank cell in columns 4 and 5 means the run predates the feature**, not that the
   link had no timestamps. Both fields are omitted from `manifest.json` when unset,
   so "not recorded" cannot be mistaken for "recorded as nothing".

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `TargetIDAbsolutePath`, `LocalPath`, `VolumeSerialNumber`, `TargetMFTEntryNumber` | `jumplist_parser` — the same documents as recorded by applications, joinable without reformatting either, because both use the same column block |
| `SourceFile` as a document name | `recentdocs_parser`, which has the shell's MRU *order* but not the resolved path |
| `TargetIDAbsolutePath` | `mft_parser`, `usnjrnl_parser` |
| `User` | every other per-user artifact |

## 4. Timestamps

Every timestamp column is RFC3339 in **UTC**. Columns 4 and 5 come from the file
system, recorded at collection time (1.2); the target times inside the link are
FILETIMEs specified as UTC [1].

**The access time is deliberately not recorded.** Windows updates it inconsistently and
disables it outright for many operations, so a column for it would look like a
measurement without being one.

## 5. Verification status

Verified against real collected profiles from Windows 10 hosts: every link parsed,
and where the two independent path routes both resolve they agree
(note 5).

One limit worth stating: **the copy does not preserve file times**, and this is
deliberate rather than an oversight. Collected files carrying *collection* times is
what made it possible to prove that an earlier version of `eventlog_parser` was
rewriting artifacts after the collector had hashed them, by showing the two
modification-time windows did not overlap. Columns 4 and 5 exist because the collector
records the source's own times separately, not because the copy preserves them.

## 6. References

1. Microsoft, [*[MS-SHLLINK]: Shell Link (.LNK) Binary File Format*](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-shllink/16cb4ca1-9339-4d0c-a68d-bf1d6cc0f943) — the official specification for the link bodies.

2. libyal, [*Jump lists format*](https://github.com/libyal/dtformats/blob/main/documentation/Jump%20lists%20format.asciidoc) — dtformats documentation, for the layout of the shell's Recent directory and the LNK files it holds alongside the jump list subdirectories.
