# RecentDocs

**Question it answers:** which documents and folders a specific user opened through
the shell, and in what order.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What RecentDocs is

`RecentDocs` is one of Explorer's most-recently-used lists, in each user's own hive: [1]

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs
```

It has subkeys per file extension — `RecentDocs\.docx`, `RecentDocs\.rar`,
`RecentDocs\Folder` and so on — so the root key holds the combined list and each
subkey the list for one type. [1]

### 1.2 How an MRU list is stored

Explorer stores these lists in two shapes, and RecentDocs uses both across Windows
versions: [1]

| Ordering value | Value names | Where used |
|---|---|---|
| `MRUList` | single letters, `a`–`z` | Windows 2000 and XP |
| `MRUListEx` | decimal numbers, `0`, `1`, `2`, … | Vista and later |

`MRUList` is an array of UTF-16 characters and `MRUListEx` an array of 4-byte
little-endian numbers; in both, **the first element is the most recently used item**,
and the list ends with a terminator — `0x0000` for `MRUList`, `0xffffffff` for
`MRUListEx`. [1]

The ordering value is the artifact's real content. The value names themselves are just
slots — slot `27` says nothing about recency; its position inside `MRUListEx` does.

On Vista and later each entry's data is a **"String and Shell Item"**: the file name as
a UTF-16 little-endian string with a terminator, followed by the same file name stored
as a shell item, which may be empty. [1]

### 1.3 How Tyto handles it

| | |
|---|---|
| On the host | each user's `NTUSER.DAT` |
| Collector | `registry` (category `registry`) |
| In the run | `registry/users/<user>/NTUSER.DAT` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `recentdocs_parser` (offline-capable) |
| Output | `Analyzer/recentdocs_parser/recentdocs_entries.csv` |

Every collected `NTUSER.DAT` is parsed, one per user profile. Tyto walks the
`RecentDocs` key **and all its subkeys recursively**, so the per-extension lists come
out in the same file as the root list, distinguished by columns 3 and 4.

Hives are parsed from the file, never mounted. The live registry is read only when the
`registry` collector was not part of the run at all.

---

## 2. Tyto results

One file, one row per MRU entry.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `Username` | the profile directory the hive came from | never |
| 2 | `HiveSource` | `NTUSER.DAT` for a collected hive, `LiveNTUSER` when read from the running registry | never |
| 3 | `KeyPath` | full key path inside the hive, e.g. `…\Explorer\RecentDocs\.docx` | never |
| 4 | `Extension` | the last component of column 3: `RecentDocs` for the root list, otherwise the extension or `Folder` | never |
| 5 | `ValueName` | the value's own name — a slot number, not a rank | never |
| 6 | `MRUPosition` | the entry's position in `MRUListEx`: `0` is most recently used | blank when the ordering value does not list this slot |
| 7 | `EntryName` | the file or folder name from the entry's string part | row is omitted entirely if this cannot be read |
| 8 | `KeyLastWriteTimestamp` | last write time of the key the entry lives in | never |

Rows are sorted by user, then key path, then `MRUPosition`.

### Reading it

1. **Sort by `MRUPosition`, not by `ValueName`.** Position `0` in a given key is the
   most recent thing the user opened of that type (1.2). A row whose `MRUPosition` is
   blank is a leftover slot that the current ordering value no longer references —
   still evidence the entry existed, but with no place in the order.
2. **`KeyLastWriteTimestamp` dates the key, so it dates only position `0` usefully.**
   Every row from one key carries the same value. Combined with `MRUPosition: 0` it
   gives you *when* the most recent item was opened; for the other positions it says
   only "before this".
3. **`EntryName` is the file name, not a path.** RecentDocs stores a display name;
   the full location lives in the entry's shell item, which Tyto does not decode.
   Cross-reference [Recent Files](Recent-Files.md) or
   [Jump Lists](Jump-Lists.md) for the resolved target path of the same document.
4. **The root list and the per-extension lists overlap.** A document normally appears
   once under `RecentDocs` and once under `RecentDocs\<its extension>`; both rows are
   real registry entries with their own slot and position, so a count of rows is not a
   count of documents.
5. **`Extension: Folder` is a folder the user browsed to**, not a file.
6. **An entry survives the file.** RecentDocs records that a name was opened; the file
   may have been deleted, moved or never have existed on this machine (a document
   opened from a share leaves the same kind of row).

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `EntryName` | `recentfiles_parser` and `jumplist_parser`, which carry the same documents **with** their resolved target paths |
| `Username` | every other per-user artifact: `userassist_parser`, `runmru_parser`, `recentfiles_parser`, `jumplist_parser`, the browser parsers |
| `EntryName` as a file name | `mft_parser`, `usnjrnl_parser` — for whether the file is still on the volume |

## 4. Timestamps

`KeyLastWriteTimestamp` is RFC3339 in **UTC**, from the hive's own key node. It is the
only timestamp this artifact carries: individual MRU entries hold no time of their own.

## 5. Verification status

Verified against real collected `NTUSER.DAT` hives from Windows 10 and Windows 11 hosts, which use
`MRUListEx` with the String-and-Shell-Item entry data.

Two deliberate limits: **the shell item half of each entry is not decoded**, so
`EntryName` is the string half only; and **`MRUList`-style ordering (Windows 2000/XP)
is not used for the position column** — those keys still yield rows, with `MRUPosition`
left blank.

A user's hive that cannot be read is named in the run's warnings.

- **Transaction logs are collected but not replayed.** When the hive was copied with
  changes still pending in its `.LOG1`/`.LOG2`, the run warns that the newest entries may
  be missing.

## 6. References

1. libyal, [*Most recently used keys*](https://github.com/libyal/winreg-kb/blob/main/docs/sources/explorer-keys/Most-recently-used.md) — winreg-kb documentation. `MRUList` and `MRUListEx` structure and ordering, which Explorer keys use which, the per-extension `RecentDocs` subkeys, and the String-and-Shell-Item entry format used from Vista.
