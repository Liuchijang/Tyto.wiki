# Shell link columns

**What this page is:** the 25 columns that describe an embedded shell link. They are
identical, in the same order, in [`jumplist_automatic.csv`](Jump-Lists.md),
[`jumplist_custom.csv`](Jump-Lists.md) and
[`recent_files.csv`](Recent-Files.md), because all three wrap the same structure — so
they are documented once here and referenced from those pages.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 4, References](#4-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. What a shell link is

A shell link is Microsoft's own file format, specified in **[MS-SHLLINK]**: a structure
"used to store a reference to a location in a link target namespace, which is referred
to as a link target", most commonly stored in a file with the `.LNK`
extension. [1]

The parts that matter for these columns: [1]

| Structure | Holds |
|---|---|
| `ShellLinkHeader` | the target's creation, access and write times, its size, its file attributes, and flags saying which optional parts follow |
| `LinkTargetIDList` | the target as an **item ID list** — a walk through the shell namespace, which [MS-SHLLINK] calls "the most important component of a link target namespace" |
| `LinkInfo` | the target as a **file system path**, with the volume it sat on: drive type, drive serial number, volume label, and for a network target the share name |
| `StringData` | the optional name, relative path, working directory, arguments and icon location |
| `ExtraData` | optional blocks, including `TrackerDataBlock` (machine name and link-tracking droids) and `PropertyStoreDataBlock` |

### 1.1 A link records its target twice, by two unrelated routes

This is the single most useful thing to know about these columns. The item ID list and
`LinkInfo` are separate structures, filled in independently, and Tyto reports both:
`TargetIDAbsolutePath` from the first, `LocalPath` from the second.

Neither one subsumes the other:

- A link to a known folder reached through the shell namespace can name its target
  only through the namespace, with no drive-anchored path in `LinkInfo` at all.
- A link written for a target on a share may carry `LinkInfo` and little useful item
  data.

*Measured on real artifacts:* where both are present in file-system form they agree in
the overwhelming majority of cases, and the residue is a path component renamed since
the link was written — a real difference rather than a parse error. Because the two are
produced by different code paths, **agreement between the two columns is the strongest
available check that a row's target path is right**, and a disagreement is worth
looking at rather than ignoring.

### 1.2 The target timestamps belong to the target, and they are UTC

[MS-SHLLINK] is explicit: `CreationTime`, `AccessTime` and `WriteTime` each specify
that time "of the link target in UTC (Coordinated Universal Time)", and **"if the value
is zero, there is no … time set on the link target"**. [1]

So these three columns describe the *file the link points at*, as it was when the link
was written — not the `.lnk` file, and not the moment of analysis. A blank cell is the
spec's zero.

### 1.3 Paths in LinkInfo may be in an unrecorded code page

`LocalBasePath` and `CommonPathSuffix` are specified as strings "defined by the system
default code page" [1] — and which code page that was is not recorded anywhere in the
file. Unicode variants of both fields exist and are used when present. [1]

*Measured on real artifacts:* where only the single-byte form is present, a non-ASCII
file name cannot be rendered faithfully; the item ID list carries the same name in
UTF-16 and is the column to trust in that case. Tyto maps each byte to the code point
of the same value, which is lossless and correct for every byte the common code pages
share with Latin-1, and says so in `LnkNotes`.

## 2. The columns

| # | Column | From | Meaning | Blank when |
|---|---|---|---|---|
| 1 | `TargetCreatedUTC` | header | the target file's creation time, UTC [1] | the field is zero — "no creation time set on the link target" |
| 2 | `TargetModifiedUTC` | header | the target file's write time, UTC | the field is zero |
| 3 | `TargetAccessedUTC` | header | the target file's access time, UTC | the field is zero |
| 4 | `TargetSize` | header | target size in bytes; for a target over 4 GiB this is the low 32 bits only [1] | never — `0` when unset |
| 5 | `TargetIDAbsolutePath` | item ID list | the target as resolved through the shell namespace (1.1) | the link carries no item ID list, or none of its items resolve to a path |
| 6 | `LocalPath` | LinkInfo | the target as a file system path, `LocalBasePath` joined to `CommonPathSuffix` [1]; for a target on a share, the share joined to the suffix | the link has no LinkInfo, or LinkInfo has no path |
| 7 | `CommonPath` | LinkInfo | the `CommonPathSuffix` on its own — the part appended to the base path [1] | empty in the link, which is the normal case for a local target |
| 8 | `RelativePath` | StringData | path to the target relative to the link file | the optional string is absent |
| 9 | `WorkingDirectory` | StringData | working directory the link sets | the optional string is absent |
| 10 | `Arguments` | StringData | command-line arguments the link passes | the optional string is absent |
| 11 | `LinkName` | StringData | the link's description string | the optional string is absent |
| 12 | `Title` | PropertyStoreDataBlock | `PKEY_Title` from the property store — the text a jump list menu showed | the link has no property store, or it carries no title |
| 13 | `FileAttributes` | header | target file attributes, `\|`-separated, e.g. `Archive\|ReparsePoint` | no attributes are set |
| 14 | `HeaderFlags` | header | the `LinkFlags` that say which optional structures are present, e.g. `HasTargetIDList\|HasLinkInfo\|IsUnicode` | never for a link that parsed — see note 4 |
| 15 | `DriveType` | LinkInfo `VolumeID` | one of `Unknown`, `NoRootDirectory`, `Removable`, `Fixed`, `Remote`, `CDROM`, `RAMDisk` [1], or `Unrecognized(<n>)` | the link has no `VolumeID` |
| 16 | `VolumeSerialNumber` | LinkInfo `VolumeID` | the volume's serial number, 8 hex digits [1] | the link has no `VolumeID` |
| 17 | `VolumeLabel` | LinkInfo `VolumeID` | the volume label [1] | the volume had none, or there is no `VolumeID` |
| 18 | `NetworkShare` | LinkInfo `CommonNetworkRelativeLink` | the share the target lived on, e.g. `\\SERVER\SHARE` | the target was not on a share |
| 19 | `TargetMFTEntryNumber` | item ID list | the target's MFT entry number, where a shell item recorded a file reference | the items carry no file reference |
| 20 | `TargetMFTSequenceNumber` | item ID list | the sequence number of that MFT entry | as above |
| 21 | `MachineID` | TrackerDataBlock | "the NetBIOS name of the machine where the link target was last known to reside" [1] | the link has no tracker block |
| 22 | `MachineMACAddress` | TrackerDataBlock | the MAC address carried in the file droid, a version 1 UUID | no tracker block, or the droid's node is not an IEEE address — see note 5 |
| 23 | `TrackerCreatedUTC` | TrackerDataBlock | the timestamp inside the file droid | no tracker block, or the droid is not a version 1 UUID |
| 24 | `ExtraBlocksPresent` | ExtraData | which optional blocks the link carried, `\|`-separated, e.g. `Tracker\|PropertyStore` | the link carried none |
| 25 | `LnkNotes` | — | anything worth saying about this link: a caveat, a shell item that was not decoded, or where a parse stopped | nothing to say, which is the normal case |

### Reading it

1. **Compare columns 5 and 6.** They are two independent recordings of the same target
   (1.1). Both filled and equal is the strong case; both filled and different means a
   path component was renamed after the link was written; only one filled tells you
   which route the link recorded its target by.
2. **`TargetMFTEntryNumber` belongs to the target file and to nothing else.** Shell
   items walk down a tree, and the item before the last one is the *directory* holding
   the target. *Measured on real artifacts:* carrying a reference forward from an
   earlier item gives a row the folder's entry number while it names the file, which
   then joins to the wrong object in `mft_parser` with nothing saying so. Only the
   target's own reference is reported, and the column is blank when the target's item
   carried none.
3. **Columns 15–18 describe where the target lived, and that is often the finding.**
   `DriveType: Removable` with a `VolumeSerialNumber` no fixed disk on the host
   carries means the file was opened from removable media; `NetworkShare` names a
   server the user reached.
4. **`LnkNotes` carries two different things, and `HeaderFlags` separates them.** A
   note plus a full row of values is a *caveat* — for example the code page caveat in
   1.3, or a shell item of a kind Tyto does not decode, which leaves
   `TargetIDAbsolutePath` one component short. A note with every other column empty is a link that would not parse at all;
   in that case `HeaderFlags` is empty too. A filter that treats any note as a failure
   is wrong.
5. **A blank `MachineMACAddress` beside a populated `MachineID` is deliberate.** The
   MAC is derived from a version 1 UUID's node field, and RFC 4122 sets the multicast
   bit on a node that was generated at random precisely so it can never be mistaken
   for a hardware address [4]. Windows uses a random node when it has no adapter to
   read, so such a droid yields no MAC rather than a plausible-looking fake. A locally
   administered address is kept — a randomised Wi-Fi MAC is still the address that
   machine was using.
6. **`TrackerCreatedUTC` dates the identifier, not the file.** It is the timestamp
   embedded in a version 1 UUID generated for link tracking; published testing found
   it tracking the machine's boot time. It is not a creation time for the target, which
   is why the column is not named like one.
7. **A partially parsed link keeps what was read.** Where a link is truncated —
   common for bodies carved out of a leftover temporary file — the columns that were
   read are populated and `LnkNotes` names the field that ran out of bytes.

## 3. Cross-tool comparison

These columns have been compared value-by-value against **JLECmd** on the same host,
joining on source file and entry number. Of the 35 fields the two tools share, 27
matched on every row. The differences, and what causes them, are worth knowing if you
work with both tools:

| Difference | Cause |
|---|---|
| `MRU` ordering | a *use* order: reopening an old document reorders it, so two runs minutes apart legitimately differ |
| `FileAttributes`, `DriveType`, `TargetMFT*` | only the spelling of "nothing": JLECmd writes `0`, `(None)`, `0x0` where these columns are left empty |
| `TargetIDAbsolutePath` | mostly the label of a namespace folder; a substantial group are JLECmd leaving an unresolved MUI resource string — a path that does not exist — where this resolves the real one and agrees with `LinkInfo` |
| `Path` | JLECmd appends ` ==> resolved name` to a `::{GUID}` path |
| `LocalPath` | for targets on a share, JLECmd puts the joined path in a different column |
| `TargetMFTEntryNumber` | every row where the two disagreed was note 2 above, confirmed against the live file system; JLECmd correctly wrote `0` for those |

## 4. References

1. Microsoft, [*[MS-SHLLINK]: Shell Link (.LNK) Binary File Format*](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-shllink/16cb4ca1-9339-4d0c-a68d-bf1d6cc0f943) — the official specification: `ShellLinkHeader` timestamps and their UTC/zero semantics, `LinkTargetIDList`, `LinkInfo` and `VolumeID` including the `DriveType` values, `StringData`, and the `TrackerDataBlock`.

2. libyal, [*Windows Shortcut File (LNK) format*](https://github.com/libyal/liblnk/blob/main/documentation/Windows%20Shortcut%20File%20(LNK)%20format.asciidoc) — liblnk documentation, covering the extension blocks and details left open by the specification.

3. libyal, [*Windows Shell Item format*](https://github.com/libyal/libfwsi/blob/main/documentation/Windows%20Shell%20Item%20format.asciidoc) — libfwsi documentation for the item ID list: shell item classes, the file entry extension block, and known folder identifiers.

4. [RFC 4122](https://www.rfc-editor.org/rfc/rfc4122) — UUID version 1 layout: the embedded timestamp and node field, and the multicast bit that marks a randomly generated node (note 5).
