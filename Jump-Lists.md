# Jump Lists

**Question it answers:** which files each application recorded a user opening, in what
order, and what tasks each application offered.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What a jump list is

Jump lists are "a Windows Taskbar feature, introduced in Windows 7, that gives the
user quick access to recently accessed application files and actions", stored per
user in: [1]

```
C:\Users\%USERNAME%\AppData\Roaming\Microsoft\Windows\Recent\
```

with two subdirectories: [1]

| Kind | Directory | Extension | Written by |
|---|---|---|---|
| **automatic** | `AutomaticDestinations` | `.automaticDestinations-ms` | Windows, as the user opens files in an application |
| **custom** | `CustomDestinations` | `.customDestinations-ms` | the application itself, declaring tasks and its own lists |

Both are containers around **shell links**, so every entry carries a full LNK body —
see [Shell link columns](Shell-Link-Columns.md).

The file name is an **application identifier**: a hash that identifies the
application, not the user or the file.

### 1.2 The automatic kind: an OLE compound file with a DestList

An automatic destinations file uses the **OLE Compound File** format [1] [3] and
contains: [1]

- a `DestList` stream — a 32-byte header followed by an array of entries;
- one stream per entry, named with a lowercase hexadecimal number.

The `DestList` header records the format version, the number of entries, the number of
pinned entries, and a last-entry number. [1] Documented format versions are **1**
(Windows 7), **3** and **4** (Windows 10). [1] *Measured:* a Windows 11 host wrote version
**6**, with the same entry layout.

Each version-2-or-later entry holds, at these offsets: [1]

| Offset | Field |
|---|---|
| 8, 24, 40, 56 | droid volume / file / birth-volume / birth-file identifiers, each a GUID containing an NTFS object identifier |
| 72 | hostname or NetBIOS name, ASCII padded with zero bytes |
| 88 | entry number |
| 100 | last modification time, a FILETIME |
| 108 | **pin status** — `-1` (`0xffffffff`) unpinned, `0` or greater pinned |
| 128 | path size, in characters, then the path as UTF-16 little-endian |

Note the entry number at offset 88: it is what ties an entry to its LNK stream, since
the streams are named by that number in hexadecimal. [1]

### 1.3 The custom kind: categories and shell objects

A custom destinations file has a small header (format version, number of categories),
then zero or more categories, each ending with the footer signature
`0xbabffbab`. [1] A category is one of three types: [1]

| Type | Meaning |
|---|---|
| 0 | custom category — carries a name string, then its entries |
| 1 | known category — carries a category identifier: `1` = `KDC_FREQUENT`, `2` = `KDC_RECENT` |
| 2 | user tasks |

Entries are **shell object entries**: a 16-byte class identifier followed by the
object's data. Where that identifier is `00021401-0000-0000-c000-000000000046` the
object is a shell link. [1] The specification also warns that "the file size in the
Windows Shortcut (LNK) file is not reliable for indicating the size of the shell object
data" [1] — which is why the entries are carved rather than trusted to declare their
own length.

### 1.4 How Tyto handles it

| | |
|---|---|
| On the host | `%AppData%\Microsoft\Windows\Recent\{AutomaticDestinations,CustomDestinations}` |
| Collector | `jumplist` (category `execution`) |
| In the run | `execution/jumplist/users/<user>/{AutomaticDestinations,CustomDestinations}/` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `jumplist_parser` (offline-capable) |
| Output | `Analyzer/jumplist_parser/` — three CSVs |

Collection is per profile, so a run covers every user profile it could read.

**Three deliberate departures from JLECmd**, which is otherwise the reference this
follows:

| | Why |
|---|---|
| A custom destinations file with no footer at the end is parsed, not rejected | JLECmd reports an invalid signature. Windows writes these files through a `.temp` beside them and those linger; *measured on a real Recent folder*, the leftover `.temp` files held more embedded links than the finished files did |
| There is no `Rank` column | JLECmd reads one from every category. Those bytes are the category count in the file header, which occurs once, so for later categories it reads unrelated data. `CategoryType` reports what the category header does hold |
| No `SourceCreated` / `SourceModified` / `SourceAccessed` columns | Those are the jump list *file's* own MAC times, which on a collected artifact record when Tyto copied it. The DestList already carries a per-entry `LastModifiedUTC`, which is the sharper fact |

---

## 2. Tyto results

| File | One row per | Use |
|---|---|---|
| `jumplist_files.csv` | jump list file | inventory: which applications have a jump list, how many entries, and whether the file parsed |
| `jumplist_automatic.csv` | DestList entry | what the user opened in that application, with the MRU order |
| `jumplist_custom.csv` | embedded link | what tasks and lists the application declared |

The last **25 columns of `jumplist_automatic.csv` and `jumplist_custom.csv` are the
shared shell link block** — see [Shell link columns](Shell-Link-Columns.md). Only the
columns before them are described here.

### 2.1 `jumplist_files.csv`

One row per file found, **including files that hold no entries**. That is the point of
this file: an application that was launched but opened nothing still has a jump list,
and an empty one is a real answer rather than a gap.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `User` | profile the file came from | never |
| 2 | `SourceFile` | file name as collected | never |
| 3 | `Kind` | `automatic` or `custom` | never |
| 4 | `AppId` | the application identifier from the file name (1.1) | never |
| 5 | `AppIdDescription` | the application that identifier is known to belong to | the identifier is not in the lookup table — see note 2 |
| 6 | `DestListVersion` | DestList format version: `1`, `3`, `4` or `6` (1.2); `0` when the file has no DestList | a custom destinations file, or an unreadable file |
| 7 | `EntryCount` | number of entries read from the DestList | as above |
| 8 | `PinnedCount` | number of pinned entries the header declares | as above |
| 9 | `LastUsedEntryNumber` | the header's last-entry number | as above |
| 10 | `LnkCount` | how many link bodies were read from the file | an unreadable file |
| 11 | `OrphanStreams` | how many entry streams no DestList entry references. Streams that are not named by an entry number are listed in `Notes` instead | a custom destinations file, or an unreadable file |
| 12 | `Notes` | anything worth saying about this file — a category with no footer, fewer links than declared, an extra stream, or why the file could not be read | nothing to say |

### 2.2 `jumplist_automatic.csv`

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `User` | profile the file came from | never |
| 2 | `SourceFile` | file name as collected | never |
| 3 | `AppId` | application identifier | never |
| 4 | `AppIdDescription` | resolved application name | not in the lookup table |
| 5 | `DestListVersion` | DestList format version | never |
| 6 | `MRU` | the entry's position in the DestList order, `0` first | never |
| 7 | `EntryNumber` | the entry's own number in lowercase hex, which is the name of its LNK stream (1.2) | never |
| 8 | `Path` | the path recorded in the DestList entry itself | the entry carried none |
| 9 | `LastModifiedUTC` | the entry's last modification time (offset 100) — **when this application last recorded this file being opened** | the field is zero |
| 10 | `DroidCreatedUTC` | the timestamp inside the entry's file droid | no droid, or not a version 1 UUID |
| 11 | `Hostname` | the hostname the entry records (offset 72) | the field is empty |
| 12 | `MacAddress` | MAC address from the entry's file droid | no droid, or a randomly generated node (see [Shell link columns](Shell-Link-Columns.md), note 5) |
| 13 | `InteractionCount` | the entry field at offset 116, which the format description marks as unknown; `0` on version 1, which has no such field | never |
| 14 | `AccessCount` | the entry field at offset 96, a 32-bit float: a score Windows keeps, not a whole number of opens | never |
| 15 | `PinStatus` | `-1` unpinned, `0` or greater pinned [1] | never |
| 16 | `HasPropertyStore` | whether the entry carried a serialized property store after the record (see note 3) | never |
| 17–20 | `FileDroid`, `FileBirthDroid`, `VolumeDroid`, `VolumeBirthDroid` | the four droid GUIDs (1.2) | the entry has none |
| 21 | `LnkBytes` | size of the link body read for this entry | never |
| 22 | `Notes` | anything worth saying about this entry | nothing to say |
| 23–47 | — | the [shell link columns](Shell-Link-Columns.md) |

### 2.3 `jumplist_custom.csv`

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `User` | profile the file came from | never |
| 2 | `SourceFile` | file name as collected | never |
| 3 | `AppId` | application identifier | never |
| 4 | `AppIdDescription` | resolved application name | not in the lookup table |
| 5 | `CategoryIndex` | position of the category in the file, `0` upward. Categories without links are counted, so numbers can be skipped | never |
| 6 | `CategoryName` | the name string of a type-0 custom category (1.3) | the category is a known category or user tasks, which carry no name |
| 7 | `CategoryType` | `Custom`, `Tasks`, or for a known category `Frequent`, `Recent` or `Known(<n>)` (1.3) | the bytes there are not a category header and the links were only carved |
| 8 | `FooterTerminated` | whether this category ended with the `0xbabffbab` footer | never |
| 9 | `LnkIndex` | position of the link inside its category | never |
| 10 | `LnkBytes` | size of the link body | never |
| 11–35 | — | the [shell link columns](Shell-Link-Columns.md) |

### Reading it

1. **`LastModifiedUTC` in the automatic file is the artifact's core fact**: the moment
   an application recorded that file being opened. Ordering by it across all
   applications gives a per-user document timeline, and it does not depend on the
   `.lnk` bodies parsing.
2. **An unresolved `AppIdDescription` is reported as nothing, never guessed.** The
   lookup table is generated from Eric Zimmerman's `AppIDs.txt` [4]; an identifier the
   table does not carry leaves the column blank, and the raw `AppId` is always
   present. Roughly half the applications on a normal desktop resolve.
3. **`HasPropertyStore: true` is a departure from the published format, and a
   measured one.** From DestList version 3 the four bytes after a record are described
   as alignment padding [1]. *Measured on real artifacts:* they are a 32-bit length,
   and where it is non-zero that many bytes of serialized property store follow. On an
   ordinary desktop the length is zero everywhere — which is why a parser that
   hardcodes a fixed `+4` stride passes against real data, and then loses every record
   after the first entry that does carry a store. The column tells you when that
   happened.
4. **Two invariants hold exactly on real data, and are worth checking.** The number of
   entries walked equals the count in the header, and every entry's LNK stream is
   named by its `EntryNumber` in lowercase hex. `OrphanStreams` above zero in
   `jumplist_files.csv` means the container held link bodies that no entry claims.
5. **`Hostname` is per entry, not per file.** *Measured:* an entry naming a different
   machine from the rest of the file does occur — a document opened through a path that
   another host had recorded.
6. **A custom destinations row describes what the application offered, not what the
   user did.** User tasks are menu items the application declared; `Title` in the shell
   link block is the text the menu showed.
7. **A row in `jumplist_files.csv` with a blank `DestListVersion` is a custom
   destinations file**, not a failed parse. Columns 6–9 and 11 exist only for the
   automatic kind.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `TargetIDAbsolutePath`, `LocalPath` | `recentfiles_parser` — the same documents from the shell's and Office's own Recent folders |
| `VolumeSerialNumber`, `TargetMFTEntryNumber` | `mft_parser`, `usnjrnl_parser`, `prefetch_volumes.csv` |
| `User` | every other per-user artifact: `userassist_parser`, `recentdocs_parser`, `runmru_parser`, the browser parsers |

## 4. Timestamps

Every timestamp column is RFC3339 in **UTC**. `LastModifiedUTC` and the target times
are FILETIMEs [1] [2]; `DroidCreatedUTC` and `TrackerCreatedUTC` are decoded from
version 1 UUIDs [5].

There are deliberately no columns for the jump list file's own creation or modification
time (1.4).

## 5. Verification status

**DestList versions 4 and 6 have been verified against real artifacts**, version 6 on one
Windows 11 host (33 files, 10,857 entries). Versions 1 and 3 are implemented as JLECmd has
them and are covered only by synthetic fixtures. The custom kind was checked on one
Windows 10 host: all 28 finished files parse to their last byte.

Two format details were measured wrong first and are worth knowing as limits:

- **A real file does not end on a sector boundary.** Refusing the short final sector of
  the OLE compound file costs the tail of a large DestList, which then reads as a
  truncated artifact. The short final sector is read.
- **`PinStatus` is at offset 108, as the format description states** [1]. Reading it at
  112 also yields a plausible-looking run of `-1` with a few non-negative values; the
  DestList header's own pinned count is what separates the two, and it agrees with 108.

Columns 13 and 14 (`InteractionCount`, `AccessCount`) rest on fields the format
description marks as **unknown** [1]. Treat them as relative signals, not measurements.

## 6. References

1. libyal, [*Jump lists format*](https://github.com/libyal/dtformats/blob/main/documentation/Jump%20lists%20format.asciidoc) — dtformats documentation. Directory layout, the DestList header and entry structures with offsets and versions, and the custom destinations header, category types and shell object entries.

2. Microsoft, [*[MS-SHLLINK]: Shell Link (.LNK) Binary File Format*](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-shllink/16cb4ca1-9339-4d0c-a68d-bf1d6cc0f943) — the official specification for the link bodies both kinds wrap.

3. Microsoft, [*[MS-CFB]: Compound File Binary File Format*](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-cfb/53989ce4-7b05-4f8d-829b-d08d6148375b) — the container format of an automatic destinations file.

4. Eric Zimmerman, [*JLECmd and AppIDs.txt*](https://github.com/EricZimmerman/JLECmd) — the reference jump list tool, and the MIT-licensed application identifier list the `AppIdDescription` table is generated from.

5. [RFC 4122](https://www.rfc-editor.org/rfc/rfc4122) — UUID version 1 layout, for the droid timestamps and node fields.
