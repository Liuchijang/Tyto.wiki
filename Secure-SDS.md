# $Secure:$SDS (Security Descriptors)

**Question it answers:** who owned each object on the volume and who was allowed to do
what to it — the permissions themselves, deduplicated into one table.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What $Secure is

NTFS does not store a security descriptor inside each file's MFT entry. Instead every
distinct descriptor is stored **once** in the `$Secure` metadata file (MFT entry 9)
[1], and each file's `$STANDARD_INFORMATION` attribute holds only a **security
descriptor identifier** — documented as "the entry number in the security ID index
(`$Secure:$SII`)". [1]

`$Secure` has three relevant streams: [1]

| Stream | Kind | Contents |
|---|---|---|
| `$SDS` | data | the security descriptors themselves |
| `$SII` | index | maps a security descriptor identifier to its offset and size in `$SDS` |
| `$SDH` | index | maps a descriptor hash to the same |

Tyto parses `$SDS`, the stream that holds the actual descriptors.

The consequence for reading the output: **one row here describes every file that shares
that identifier**, which on a normal volume is thousands of files. This is a table of
distinct permission sets, not a per-file listing.

### 1.2 What an $SDS entry holds

Each entry begins with a 20-byte header, then the descriptor: [1]

| Offset | Field |
|---|---|
| 0 | security descriptor hash |
| 4 | security descriptor identifier |
| 8 | the entry's own offset within `$SDS`, 8 bytes |
| 16 | the entry's size, header included |
| 20 | the security descriptor data |

padded to a 16-byte boundary. (Offsets as *measured* on real streams.)

The header carrying the entry's *own* offset is what makes the stream walkable and
self-checking. Tyto accepts an entry only when that offset is right and the hash matches
the descriptor. Blocks are not cleared before reuse, so the space after the last entry
holds fragments that look like headers.

**The stream holds everything twice.** Each 256 KiB of entries is followed by a 256 KiB
copy of them. Tyto reports each descriptor once and uses the copy only when the primary is
damaged.

### 1.3 What a security descriptor holds

The descriptor itself is Microsoft's `SECURITY_DESCRIPTOR` structure [2] [3]:

- a **control** field of flags saying which parts are present and how they were
  derived;
- the **owner** SID and the **group** SID;
- a **DACL** — the discretionary access control list, the permissions;
- a **SACL** — the system access control list, which governs auditing.

The control flags Tyto decodes are the documented `SECURITY_DESCRIPTOR_CONTROL`
values [3]:

| Flag | Meaning [3] |
|---|---|
| `OWNER_DEFAULTED`, `GROUP_DEFAULTED` | the owner or group was defaulted rather than set explicitly |
| `DACL_PRESENT`, `SACL_PRESENT` | the descriptor carries that list |
| `DACL_DEFAULTED`, `SACL_DEFAULTED` | that list was defaulted |
| `DACL_AUTO_INHERIT_REQ`, `SACL_AUTO_INHERIT_REQ` | automatic propagation of inheritable ACEs is requested |
| `DACL_AUTO_INHERITED`, `SACL_AUTO_INHERITED` | that list was inherited |
| `DACL_PROTECTED`, `SACL_PROTECTED` | **that list is protected from inheritance** |
| `RM_CONTROL_VALID` | the resource manager control bits are meaningful |
| `SELF_RELATIVE` | the descriptor is in self-relative form — contiguous, with offsets rather than pointers |

`DACL_PROTECTED` is the flag worth knowing: it means inheritance from the parent
directory was deliberately broken for these objects.

### 1.4 How Tyto handles it

| | |
|---|---|
| On the host | `$Secure:$SDS` on every fixed volume |
| Collector | `secure_sds` (category `ntfs`) |
| In the run | `ntfs/$Secure_SDS_<drive>` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `secure_sds_parser` (offline-capable) |
| Output | `Analyzer/secure_sds_parser/secure_sds_entries.csv` |

The stream is read from the raw volume, like `$MFT` and `$UsnJrnl`, and every fixed
drive is collected.

---

## 2. Tyto results

One file, one row per descriptor: `secure_sds_entries.csv`.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `Drive` | the volume the stream came from | never |
| 2 | `StreamOffset` | where in `$SDS` this entry was read | never |
| 3 | `HeaderOffsetValue` | the offset the entry's own header records (1.2) | never |
| 4 | `EntryLength` | the entry's size from its header | never |
| 5 | `SecurityId` | the security descriptor identifier — **the join key to every file** (1.1) | never |
| 6 | `Hash` | the descriptor hash from the header, in hex | never |
| 7 | `DescriptorBytes` | size of the descriptor data itself | never |
| 8 | `ControlFlags` | the control flags decoded and `\|`-separated (1.3) | no flags set |
| 9 | `OwnerSID` | the owner, e.g. `S-1-5-18` (Local System) or `S-1-5-32-544` (Administrators) | the descriptor carries no owner |
| 10 | `GroupSID` | the primary group | the descriptor carries no group |
| 11 | `DACLPresent` | whether a DACL is present | never |
| 12 | `DACLSize` | size of the DACL in bytes | never — `0` with no DACL |
| 13 | `DACLEntryCount` | number of ACEs in the DACL | never — `0` with no DACL |
| 14 | `SACLPresent` | whether a SACL is present | never |
| 15 | `SACLSize` | size of the SACL in bytes | never — `0` with no SACL |
| 16 | `SACLEntryCount` | number of ACEs in the SACL | never — `0` with no SACL |

### Reading it

1. **`SecurityId` is why this file exists.** On its own the table is an inventory of
   permission sets. Joined to `SecurityId` in
   [$MFT](MFT.md), on the same drive, it tells you the owner and the DACL shape of
   every file. *Measured on two C: volumes:* every identifier in use was found here.
2. **A row is not a file, and the counts are not file counts** (1.1). One row can
   describe thousands of objects; a volume's whole descriptor table is a few thousand
   rows.
3. **`DACLPresent: false` is not "no permissions".** A descriptor with no DACL grants
   full access to everyone, which is the opposite of a descriptor with an empty DACL —
   `DACLPresent: true` with `DACLEntryCount: 0` — which grants nothing. The two are
   distinguished by columns 11 and 13 together.
4. **`ControlFlags` containing `DACL_PROTECTED` marks broken inheritance** (1.3), which
   is how permissions get set that do not match the surrounding directory tree.
5. **Columns 2 and 3 are normally equal.** Column 2 is exactly 262,144 higher when the
   primary entry was damaged and the row came from the copy (1.2). A descriptor damaged in
   both places gets no row, and the run reports how many there were.
6. **`OwnerSID` is a raw SID and is not resolved to a name.** Well-known SIDs are
   recognisable by sight (`S-1-5-18` Local System, `S-1-5-32-544` Administrators); a
   user SID needs the `SAM` hive or the profile list to resolve, which this analyzer
   does not do.
7. **A user SID as `OwnerSID` on a system path is worth a look** — as is any
   descriptor whose DACL is unusually small, meaning few ACEs govern whatever objects
   carry it.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `SecurityId` + `Drive` | `mft_parser`'s `SecurityId` — the direct join to files. The column of the same name in `usnjrnl_parser` is always `0` |
| `OwnerSID` | the `Username`/SID columns of the per-user registry artifacts, and the profile list |
| `Drive` | `mft_parser`, `usnjrnl_parser` |

## 4. Timestamps

**This artifact carries no timestamps.** A security descriptor records state, not
events. When a file's permissions changed is in the [USN journal](USN-Journal.md), as a
record with the `SECURITY_CHANGE` reason flag.

## 5. Verification status

Verified against `$Secure:$SDS` streams collected from real Windows 10 and Windows 11 NTFS volumes
across multiple drives; all 33,064 entries examined pass the hash check.

Limits worth stating:

- **ACEs are counted and sized, not enumerated.** Columns 12–13 and 15–16 say how large
  each list is and how many entries it holds; the individual access control entries —
  who is granted what — are not written to the CSV.
- **`$SII` and `$SDH` are not parsed.** They are indexes into `$SDS`, and `$SDS`
  carries the identifier in its own entry header (1.2), so the identifier-to-descriptor
  mapping is available without them.
- **Where the stream is read from.** With `--input`, or when the collector is part of the run, only the collected copy is
  read and a missing one is reported as *skipped*. When the analyzer is selected on a live
  host without its collector, it reads the live volume.

## 6. References

1. libyal, [*New Technologies File System (NTFS)*](https://github.com/libyal/libfsntfs/blob/main/documentation/New%20Technologies%20File%20System%20(NTFS).asciidoc) — libfsntfs documentation. `$Secure` as MFT entry 9, its `$SDS`/`$SII`/`$SDH` streams, the `$SDS` entry header layout, and the security descriptor identifier in `$STANDARD_INFORMATION`.

2. libyal, [*Security Descriptor*](https://github.com/libyal/libfwnt/blob/main/documentation/Security%20Descriptor.asciidoc) — libfwnt documentation for the descriptor, ACL and ACE structures, referenced by [1] for the `$SDS` descriptor data.

3. Microsoft, [*SECURITY_DESCRIPTOR_CONTROL*](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptor-control) — the official definitions of the control flags decoded in column 8.
