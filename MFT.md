# $MFT (Master File Table)

**Question it answers:** every file and directory the volume has a record for — its
name, its path, its size, and eight timestamps — including files that have been
deleted.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What the MFT is

NTFS "uses the Master File Table (MFT) to store information about files and
directories" [1]. Every file and directory on the volume has at least one MFT entry,
and the entry is a container of **attributes** rather than a fixed record.

The MFT is itself a file — entry 0, `$MFT` — alongside other metadata files at fixed
entry numbers: [1]

| Entry | File |
|---|---|
| 0 | `$MFT` |
| 1 | `$MFTMirr` — backup of the first 4 entries |
| 2 | `$LogFile` — metadata transaction journal |
| 5 | `.` — the root directory |
| 6 | `$Bitmap` — cluster allocation |
| 9 | `$Secure` — see [$Secure:$SDS](Secure-SDS.md) |
| 11 | `$Extend` — directory holding `$UsnJrnl`, `$ObjId` and others |

### 1.2 Two attributes, eight timestamps

Two attributes supply almost every column here.

**`$STANDARD_INFORMATION`** holds "the basic file entry metadata" [1] and four
FILETIMEs at offsets 0, 8, 16 and 24: creation, last modification, **MFT entry** last
modification, and last access. [1] It also holds the security descriptor identifier,
which "contains the entry number in the security ID index (`$Secure:$SII`)" [1] —
the link to [$Secure:$SDS](Secure-SDS.md).

**`$FILE_NAME`** holds "the parent file entry, MAC times and filename" [1] — its own
four FILETIMEs at offsets 8, 16, 24 and 32, plus the parent file reference, the
allocated and real sizes, and the name with its namespace. [1]

So each entry carries **two independent sets of four timestamps**, `SI_*` and `FN_*`.
This is the artifact's most useful property, and section 2's note 1 explains why.

Neither attribute is guaranteed to be there. An entry with no `$FILE_NAME` has no name,
no namespace and no `FN_*` times; and the specification notes that "MFT entries without
a `$STANDARD_INFORMATION` attribute but with other attributes, such as `$FILE_NAME`,
and an `$I30` index have been observed" [1] — so the `SI_*` columns can be empty while
the `FN_*` columns beside them are filled.

**A file can span several entries.** When its attributes outgrow one record, some move
to *extension records*, each pointing back at the base entry, and what moves is often the
long name or the data. Tyto folds them into the base row, so a file is one row however
many records it uses. *Measured on two C: volumes:* 23,090 and 55,987 extension records.
An extension record whose base no longer exists keeps its own row, marked by
`BaseRecordNumber`.

A caveat the specification states directly: the allocated and real file sizes "do not
always contain accurate values when stored in a MFT attribute" [1] — see note 6.

### 1.3 Names, namespaces and hard links

An MFT entry can hold **several** `$FILE_NAME` attributes — a long name and a short
8.3 name, and "in case of a hard link the MFT entry will contain additional file name
attributes with the parent file reference of each hard link". [1]

The namespace field says which character set a name belongs to: [1]

| Value | Namespace | Meaning |
|---|---|---|
| 0 | POSIX | case sensitive; all Unicode except `\0` and `/` |
| 1 | Win32 | case insensitive subset of POSIX |
| 2 | DOS | 8.3 format, upper case |
| 3 | Win32+DOS | the long and short names are identical |

### 1.4 A file reference is two numbers

A file reference is 8 bytes: a **6-byte MFT entry index** followed by a **2-byte
sequence number**. [1] The sequence number changes when an entry is freed, so an
entry number alone does not identify a file over time — the pair does. That is why
every reference in Tyto's output is reported as two columns.

Tyto follows a reference only when the entry still holds that sequence number, or is free
and holds the next one, which is the same file after deletion. Anything else is a
different file in a reused entry.

### 1.5 Deleted files stay in the table

An MFT entry carries flags, of which two matter here: [1]

| Flag | Meaning |
|---|---|
| `0x0001` `FILE_RECORD_SEGMENT_IN_USE` | the entry is in use |
| `0x0002` `FILE_NAME_INDEX_PRESENT` | the entry is a directory |

When a file is deleted its entry is marked not in use, but the record — name, parent,
timestamps, sizes — remains until the entry is reallocated. **Those entries are kept in
the output**, flagged by `IsInUse: false`. *Measured on a real volume:* they are a
substantial fraction of all rows.

### 1.6 How Tyto handles it

| | |
|---|---|
| On the host | `$MFT`, entry 0 of every fixed volume |
| Collector | `mft` (category `ntfs`) |
| In the run | `ntfs/$MFT_<drive>` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `mft_parser` (offline-capable) |
| Output | `Analyzer/mft_parser/mft_records.csv` |

The file cannot be copied by ordinary means — it is open for the volume's lifetime — so
the collector reads its data runs directly from the raw volume. **Every fixed drive** is
collected, and the `Drive` column distinguishes them.

A `$MFT` is routinely gigabytes. The analyzer reads it in batches and streams rows out
rather than materialising them, but path resolution needs the complete name-and-parent
table in memory before any row can be emitted, so this is the most memory-hungry
analyzer in a run.

---

## 2. Tyto results

One file, one row per file (1.2): `mft_records.csv`.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `Drive` | the volume the entry came from | never |
| 2 | `RecordNumber` | the entry's index in the table (1.4) | never |
| 3 | `SequenceNumber` | the entry's sequence number — pair it with column 2 to identify a file (1.4) | never |
| 4 | `HardLinkCount` | number of hard links the entry declares | never |
| 5 | `IsInUse` | `false` for a deleted-but-not-reallocated entry (1.5) | never |
| 6 | `IsDirectory` | the entry has a file name index [1] | never |
| 7 | `ParentRecordNumber` | entry number of the directory holding this file, from `$FILE_NAME` | never — `0` when the entry has no `$FILE_NAME` |
| 8 | `ParentSequenceNumber` | sequence number of that parent | never — `0` as above |
| 9 | `FileName` | the long name | never — `record_<number>` when the entry has no name |
| 10 | `ShortFileName` | the 8.3 name, where the entry carries one separately | the entry has only one name, or its namespace is Win32+DOS |
| 11 | `NameNamespace` | `POSIX`, `Win32`, `DOS` or `Win32+DOS` (1.3) | no name attribute |
| 12 | `Extension` | the extension derived from column 9 | the name has none |
| 13 | `FullPath` | path resolved by walking parent references to the root | never — an entry whose chain cannot be walked gets `\record_<number>` in place of the part that is missing, see note 4 |
| 14 | `SI_CreatedUTC` | `$STANDARD_INFORMATION` creation time | the attribute is absent, or the field is zero or before 1970 |
| 15 | `SI_ModifiedUTC` | `$STANDARD_INFORMATION` last modification (last written) time | as above |
| 16 | `SI_MFTModifiedUTC` | `$STANDARD_INFORMATION` **MFT entry** last modification time [1] | as above |
| 17 | `SI_AccessedUTC` | `$STANDARD_INFORMATION` last access time | as above |
| 18–21 | `FN_CreatedUTC`, `FN_ModifiedUTC`, `FN_MFTModifiedUTC`, `FN_AccessedUTC` | the same four times from `$FILE_NAME` (1.2) | the entry has no `$FILE_NAME`, or as above |
| 22 | `AllocatedSize` | allocated (reserved) size in bytes — see note 6 | never |
| 23 | `RealSize` | file size in bytes — see note 6 | never |
| 24 | `ResidentData` | the file's data is stored inside the MFT entry rather than in clusters | never |
| 25 | `HasUnnamedData` | the entry has an unnamed `$DATA` attribute — the file's main content | never |
| 26 | `HasAlternateDataStreams` | the entry has one or more **named** `$DATA` attributes | never |
| 27 | `SecurityId` | the security descriptor identifier from `$STANDARD_INFORMATION` — joins to `SecurityId` in [$Secure:$SDS](Secure-SDS.md) on the same drive | the attribute is absent or too old to have the field |
| 28 | `BaseRecordNumber` | set only on an orphaned extension record: the entry it belonged to (1.2) | normally |
| 29 | `ParseError` | why the row is incomplete: a record that failed its integrity check, or an attribute with an impossible length | normally |

### Reading it

1. **Compare the `SI_*` and `FN_*` timestamps.** They are written by different
   operations, and ordinary file activity keeps them broadly consistent. `SI_*` values
   are the ones a program can set through documented API calls; `FN_*` values are
   updated by the file system. A file whose `SI_CreatedUTC` is older than its
   `FN_CreatedUTC`, or whose `SI_*` times are suspiciously round or identical while the
   `FN_*` times are not, is worth looking at. This comparison only exists because both
   sets are reported.
2. **`SI_MFTModifiedUTC` is not a file content time.** It is when the *MFT entry* was
   last modified [1] — a rename, an attribute change or a size change moves it while
   the file's data is untouched.
3. **An empty timestamp block means the attribute was absent, not that the file has no
   times** (1.2). Blank `FN_*` columns come with a blank `NameNamespace`, because both
   live in `$FILE_NAME`; blank `SI_*` columns beside filled `FN_*` ones are the
   documented case of an entry with no `$STANDARD_INFORMATION`.
4. **`\record_<number>` at the start of `FullPath` marks a parent that is gone.**
   The path is built by walking parent references to the root. Where an ancestor's entry
   has been given to another file (1.4), its number stands in for everything above it and
   the names below it follow: `\record_4711\Temp\a.exe`. This is common for deleted
   files, because a deleted folder's entry is reused like any other. Tyto does not
   substitute the entry's current owner: that would place the file in a folder it was
   never in.
5. **`IsInUse: false` rows are deleted files, and they are the reason to read this
   artifact** (1.5). The name, parent, sizes and all eight timestamps survive
   deletion until the entry is reused.
6. **Treat `AllocatedSize` and `RealSize` as indicative.** The NTFS documentation
   states these values "do not always contain accurate values when stored in a MFT
   attribute" [1]. When the entry has no unnamed
   `$DATA`, the figures come from `$FILE_NAME`, which NTFS does not keep current. For a
   resident file (`ResidentData: true`) the content is inside the
   entry and small by definition.
7. **`HasAlternateDataStreams: true` deserves attention.** A named `$DATA` attribute is
   content attached to a file that ordinary directory listings do not show; the column
   flags which entries have one, though the stream names and contents are not extracted.
8. **`HardLinkCount` above 1 means the same content is reachable by several paths.**
   Not necessarily two places: the 8.3 name counts as a link too, so an ordinary file
   with a long and a short name shows `2`. `FullPath` reports one of the paths.
9. **Metadata files appear as ordinary rows.** `$MFT`, `$LogFile`, `$Bitmap` and the
   rest occupy the first entries (1.1) and are recognisable by name and by a
   `ParentRecordNumber` of 5, the root.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `RecordNumber` + `SequenceNumber` | `usnjrnl_parser` (`FileReferenceNumber`, `FileSequenceNumber`), `jumplist_parser` and `recentfiles_parser` (`TargetMFTEntryNumber`, `TargetMFTSequenceNumber`) |
| `FullPath` | `prefetch_references.csv`, `shimcache_parser`, `amcache_parser`, `recentfiles_parser` |
| `SI_ModifiedUTC` | `amcache_parser`'s `DriverLastWriteTime` for the same driver file |
| `Drive` + the volume serial | `prefetch_volumes.csv`, the shell link `VolumeSerialNumber` columns |

`usnjrnl_parser` joins to this file directly: when the `mft` collector is part of the
run, the journal's rows are enriched with the matching MFT record's name, path,
sizes and timestamps — where the entry still belongs to the same file.

## 4. Timestamps

All eight timestamp columns are RFC3339 in **UTC**, taken from the artifact without
conversion — every one is a FILETIME [1], which is UTC where NTFS stores it. A blank
cell means the field was zero, before 1970, or the attribute was absent.

## 5. Verification status

Verified against `$MFT` files collected from real Windows 10 and Windows 11 NTFS volumes,
across multiple drives in one run: 1,256,853 and 1,083,873 rows. Volumes with 4096-byte
records (4 KiB-sector disks) are supported but have not been tested on a real one.

Limits worth stating:

- **Only the first `$FILE_NAME` pair is reported.** An entry with more than one long
  name — a hard-linked file — yields one row with one `FullPath`; `HardLinkCount` says
  how many links exist but the other paths are not enumerated.
- **Alternate data streams are flagged, not extracted.** Column 26 says a named
  `$DATA` attribute exists; its name and content are not in the output.
- **Where `$MFT` is read from.** With `--input`, or when the collector is part of the run, only the collected copy is
  read and a missing one is reported as *skipped*. When the analyzer is selected on a live
  host without its collector, it reads the live volume.

## 6. References

1. libyal, [*New Technologies File System (NTFS)*](https://github.com/libyal/libfsntfs/blob/main/documentation/New%20Technologies%20File%20System%20(NTFS).asciidoc) — libfsntfs documentation. The metadata file table, MFT entry structure and flags, the file reference, `$STANDARD_INFORMATION` and `$FILE_NAME` attribute layouts, name namespaces, and the caveat on attribute-stored file sizes.

2. Brian Carrier, *File System Forensic Analysis* (Addison-Wesley, 2005) — the reference cited by [1] for the behaviour of file size values stored in MFT attributes.
