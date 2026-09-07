# $UsnJrnl:$J (USN Change Journal)

**Question it answers:** what changed on this volume, to which file, when, and in what
way — including files that no longer exist.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What the change journal is

Microsoft's own description:

> "To avoid these disadvantages, the NTFS file system maintains an update sequence
> number (USN) change journal. When any change is made to a file or directory in a
> volume, the USN change journal for that volume is updated with a description of the
> change and the name of the file or directory." [1]

It exists so that backup and indexing software need not rescan a volume [1]. For an
investigation it is the closest thing NTFS has to a **file system activity log**: it
records the change, not just the resulting state, so it shows files that were created
and then deleted — events the [$MFT](MFT.md) alone cannot show once the entry is
reused.

The journal is the `$J` data stream of `$Extend\$UsnJrnl`.

### 1.2 What one record holds

A version 2 record is `USN_RECORD_V2` [2]:

| Field | Microsoft's definition [2] |
|---|---|
| `RecordLength` | "The total length of a record, in bytes" — records are variable size |
| `MajorVersion` / `MinorVersion` | the change journal software version; 2, 3 and 4 exist, and each is parsed with its own layout |
| `FileReferenceNumber` | "The ordinal number of the file or directory for which this record notes changes" |
| `ParentFileReferenceNumber` | "The ordinal number of the directory where the file or directory … is located" |
| `Usn` | "The USN of this record" |
| `TimeStamp` | "The standard UTC time stamp (FILETIME) of this record" |
| `Reason` | see 1.3 |
| `SourceInfo` | "Additional information about the source of the change" — see 1.4 |
| `SecurityId` | "The unique security identifier assigned to the file or directory" |
| `FileAttributes` | the file's attributes "as returned by the GetFileAttributes function. Attributes of streams associated with the file or directory are excluded" |
| `FileName` | the name, Unicode, its length given by `FileNameLength` |

The file references are the same 8-byte MFT entry + sequence pairs used everywhere in
NTFS, which is what makes the journal joinable to `$MFT`.

### 1.3 `Reason` accumulates, and this changes how you read it

This is the single most misread part of the artifact. Microsoft:

> "The flags that identify reasons for changes that have **accumulated** in this file
> or directory journal record **since the file or directory opened**. When a file or
> directory closes, then a final USN record is generated with the `USN_REASON_CLOSE`
> flag set. The next change (for example, after the next open operation or deletion)
> starts a new record with a new set of reason flags." [2]

So a record with `DataExtend|DataOverwrite|Close` is **one** record describing
everything that happened between an open and a close — not three events. And:

> "A rename or move operation generates two USN records, one that records the old
> parent directory for the item, and one that records a new parent." [2]

The flags are: [2]

| Flag | Value | Meaning |
|---|---|---|
| `DataOverwrite` | 0x00000001 | data overwritten |
| `DataExtend` | 0x00000002 | file extended (added to) |
| `DataTruncation` | 0x00000004 | file truncated |
| `NamedDataOverwrite` / `Extend` / `Truncation` | 0x10 / 0x20 / 0x40 | the same, for a named data stream |
| `FileCreate` | 0x00000100 | "created for the first time" |
| `FileDelete` | 0x00000200 | deleted |
| `EAChange` | 0x00000400 | extended attributes changed |
| `SecurityChange` | 0x00000800 | "a change is made in the access rights" |
| `RenameOldName` | 0x00001000 | renamed; the name in this record is the **previous** name |
| `RenameNewName` | 0x00002000 | renamed; the name in this record is the **new** name |
| `IndexableChange` | 0x00004000 | content-indexing attribute changed |
| `BasicInfoChange` | 0x00008000 | attributes or timestamps changed |
| `HardLinkChange` | 0x00010000 | a hard link added or removed |
| `CompressionChange` | 0x00020000 | compression state changed |
| `EncryptionChange` | 0x00040000 | encrypted or decrypted |
| `ObjectIDChange` | 0x00080000 | object identifier changed |
| `ReparsePointChange` | 0x00100000 | reparse point changed, added or removed |
| `StreamChange` | 0x00200000 | a named stream added, removed or renamed |
| `TransactedChange` | 0x00400000 | modified through a TxF transaction |
| `IntegrityChange` | 0x00800000 | integrity-stream attribute changed |
| `Close` | 0x80000000 | the file or directory closed |

### 1.4 `SourceInfo` marks changes the OS made, not the user

`SourceInfo` is set by a filter through `FSCTL_MARK_HANDLE`, and it exists precisely so
that a consumer can tell system-generated churn from real user activity: [2]

| Flag | Meaning [2] |
|---|---|
| `DataManagement` (0x1) | "a change to the file or directory made by the operating system" — the example given is hierarchical storage moving data, which adds `DataOverwrite` "however, the data has not changed from the user's point of view" |
| `AuxiliaryData` (0x2) | "the operation adds a private data stream" — the example given is "a virus detector adding checksum information"; "the modifications did not change the application data" |
| `ReplicationManagement` (0x4) | modifying a file to match a replica |
| `ClientReplicationManagement` (0x8) | modifying a file to match cloud contents |

A non-zero `SourceInfo` therefore says: something wrote to this file, and it was not a
user editing it.

### 1.5 How Tyto handles it

| | |
|---|---|
| On the host | `$Extend\$UsnJrnl:$J` on every fixed volume |
| Collector | `usnjrnl` (category `ntfs`) |
| In the run | `ntfs/<drive>/$UsnJrnl_$J` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `usnjrnl_parser` (offline-capable) |
| Output | `Analyzer/usnjrnl_parser/usnjrnl_mft_enriched.csv` **or** `usnjrnl_records.csv` — see below |

The stream is read from the raw volume, like `$MFT`, and every fixed drive is
collected.

`$J` is a **sparse** file: its unwritten head reads back as zeros, and Windows trims
old records from the front as it grows. Tyto treats the first all-zero record header
as the end of the data rather than as a corrupt record.

**Enrichment, and the filename tells you whether it happened.** When the `mft`
collector is also part of the run, each journal row is joined to the matching MFT
record and gains 16 extra columns — the file's current name, resolved path, sizes and
eight timestamps — and the output is named **`usnjrnl_mft_enriched.csv`**. Without
`mft` in the run there is no join, the file holds only the first 19 columns, and it is
named **`usnjrnl_records.csv`** instead. Check which name you have before looking for
the `FullPath` column.

---

## 2. Tyto results

One file, one row per journal record — `usnjrnl_mft_enriched.csv` when the MFT join
happened, `usnjrnl_records.csv` when it did not (1.5).

### 2.1 The record's own columns

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `Drive` | the volume the journal came from | never |
| 2 | `RecordOffset` | byte offset of the record within `$J` | never |
| 3 | `RecordLength` | the record's declared length [2] | never |
| 4 | `MajorVersion` | 2, 3 or 4 (1.2) | never |
| 5 | `MinorVersion` | minor version of the journal software | never |
| 6 | `TimestampUTC` | "the standard UTC time stamp of this record" [2] — when the change was journalled | the field is zero |
| 7 | `USN` | the record's own update sequence number, monotonically increasing | never |
| 8 | `FileReferenceNumber` | MFT entry number of the file this record is about | see note 5 |
| 9 | `FileSequenceNumber` | sequence number of that entry — pair with column 8 | see note 5 |
| 10 | `ParentReferenceNumber` | MFT entry number of the containing directory | see note 5 |
| 11 | `ParentSequenceNumber` | sequence number of that parent | see note 5 |
| 12 | `FileName` | the name in this record — for a rename, either the old or the new name depending on the reason flag (1.3) | the record carries none |
| 13 | `Reason` | the reason flags decoded and `\|`-separated, e.g. `DataExtend\|DataOverwrite\|Close` | never |
| 14 | `ReasonHex` | the same value as stored, so an unrecognised bit is never lost | never |
| 15 | `SourceInfo` | the source flags decoded (1.4) | the field is zero, which is the normal case |
| 16 | `SourceInfoHex` | the same value as stored | never |
| 17 | `SecurityId` | the security identifier of the file [2] — joins to `SecurityId` in [$Secure:$SDS](Secure-SDS.md) | never |
| 18 | `FileAttributes` | file attributes decoded, `\|`-separated | no attributes set |
| 19 | `FileAttributesHex` | the same value as stored | never |

### 2.2 The enrichment columns

Present only when the `mft` collector was part of the run (1.5). Every one describes
the file **as the MFT records it now**, not as it was when the journal entry was
written.

| # | Column | Meaning |
|---|---|---|
| 20 | `ParentPath` | resolved path of the parent directory |
| 21 | `FullPath` | `ParentPath` joined with `FileName` — the record's file in full |
| 22 | `MFTName` | the name the MFT entry currently carries |
| 23 | `MFTExtension` | extension of that name |
| 24 | `MFTIsInUse` | `false` if the MFT entry is now deleted |
| 25 | `MFTIsDirectory` | the entry is a directory |
| 26 | `MFTAllocatedSize` | allocated size from the MFT |
| 27 | `MFTRealSize` | real size from the MFT |
| 28–31 | `MFT_SI_CreatedUTC`, `MFT_SI_ModifiedUTC`, `MFT_SI_MFTModifiedUTC`, `MFT_SI_AccessedUTC` | the `$STANDARD_INFORMATION` times |
| 32–35 | `MFT_FN_*` | the `$FILE_NAME` times |

See [$MFT](MFT.md) for what each of those means.

### Reading it

1. **One row is an open-to-close window, not one event** (1.3). Counting rows counts
   journal records, not file operations.
2. **A rename is two rows.** One carries `RenameOldName` with the previous name, one
   `RenameNewName` with the new one [2]; they share the same `FileReferenceNumber` and
   sit adjacent in USN order. A file that appears to change name between two rows is
   this, not a parse error.
3. **`FileCreate` followed later by `FileDelete` for the same reference is the
   artifact's headline finding**: a file that existed and no longer does. Its name is
   in column 12 even though nothing on the volume carries that name now.
4. **Check `SourceInfo` before treating a write as user activity** (1.4). A non-zero
   value marks a change made by the operating system or a filter — an antivirus product
   attaching a checksum stream shows up as a data change that changed nothing.
5. **A version 3 or 4 record does not join to the MFT.** Those layouts carry 128-bit
   file references rather than the 8-byte entry-plus-sequence form, so columns 8–11 and
   every enrichment column are padded empty for such a row. The record's own reason,
   timestamp and name are still reported.
6. **Trust `ReasonHex` over `Reason` when they seem to disagree.** The decoded column
   names the bits Tyto recognises; the hex column is the value as stored, so a bit
   Microsoft adds later is visible rather than silently dropped. The same applies to
   `SourceInfoHex` and `FileAttributesHex`.
7. **The journal has a head, and it moves.** Windows trims old records as the file
   grows (1.5), so the earliest `TimestampUTC` in the file is where the surviving
   history begins — not when the volume was created. Absence of a record before that
   point means nothing.
8. **Enrichment describes the present, not the moment of the record** (2.2). A row
   whose `MFTIsInUse` is `false` is a file whose entry has since been deleted; a row
   whose `MFTName` differs from `FileName` has been renamed since.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `FileReferenceNumber` + `FileSequenceNumber` | `mft_parser` (`RecordNumber`, `SequenceNumber`), `jumplist_parser` and `recentfiles_parser` (`TargetMFTEntryNumber`, `TargetMFTSequenceNumber`) |
| `SecurityId` | [$Secure:$SDS](Secure-SDS.md) — the actual owner, group and DACL for that identifier |
| `USN` | `amcache_parser`'s `Usn` column for the same file |
| `FullPath` | `prefetch_references.csv`, `shimcache_parser`, `amcache_parser`, `recentfiles_parser` |
| `TimestampUTC` | every other timeline artifact; the journal is usually the densest of them |

## 4. Timestamps

`TimestampUTC` and every enrichment timestamp are RFC3339 in **UTC**. The record's
timestamp is specified as "the standard UTC time stamp (FILETIME) of this record" [2],
so no conversion is applied.

## 5. Verification status

Verified against `$UsnJrnl:$J` streams collected from real Windows 10 NTFS volumes,
including the MFT enrichment path across multiple drives.

Limits worth stating:

- **Version 3 and 4 records are parsed but not enriched** (note 5).
- **`$UsnJrnl:$Max` is not collected or parsed.** That stream holds the journal's
  configured maximum size and allocation delta, not records.
- **The journal is read from the collected copy only.** There is no fallback to the
  live volume: if the run does not hold the artifact, the module reports *skipped*.
- **Enrichment depends on the run.** `usnjrnl_parser` joins against `$MFT` only when
  `mft` or `mft_parser` was selected; otherwise the file legitimately has 19 columns
  rather than 35.

## 6. References

1. Microsoft, [*Change Journals*](https://learn.microsoft.com/en-us/windows/win32/fileio/change-journals) — what the USN change journal is and why NTFS maintains it.

2. Microsoft, [*USN_RECORD_V2 structure*](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-usn_record_v2) — the record layout, every field definition, the complete reason-flag and source-info tables, and the accumulation and rename semantics.

3. libyal, [*New Technologies File System (NTFS)*](https://github.com/libyal/libfsntfs/blob/main/documentation/New%20Technologies%20File%20System%20(NTFS).asciidoc) — libfsntfs documentation, for the file reference structure the journal shares with the MFT and the `$Extend` metadata directory.
