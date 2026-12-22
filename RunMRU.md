# RunMRU

**Question it answers:** what a specific user typed into the Run dialog, and in what
order.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What RunMRU is

`RunMRU` holds the "most recently used Run commands" [1] — the history of the
Win+R dialog — in each user's own hive:

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU
```

It is a small artifact with an outsized value in an investigation, because it records
**what a person typed**, in their own words: a UNC path to a share, an FTP URL, `cmd`,
a shell folder shortcut. Unlike execution artifacts it captures intent and
destinations, including hosts and paths that may exist nowhere else on the machine.

### 1.2 How it is stored

RunMRU is an `MRUList`-style list: each entry is a value named with a single letter
`a`–`z`, and the `MRUList` value is an array of UTF-16 characters giving the order,
with **the first character the most recently used entry** and a `0x0000`
terminator. [1]

So the letters are slots, not ranks. A five-entry history with `MRUList` of `cabed`
means slot `c` was typed most recently.

*Measured on real hives, not documented:* each command value ends with a trailing
`\1`. Tyto keeps the stored value verbatim, so `cmd` appears as `cmd\1`. Strip the
last two characters to get what the user typed.

### 1.3 How Tyto handles it

| | |
|---|---|
| On the host | each user's `NTUSER.DAT` |
| Collector | `registry` (category `registry`) |
| In the run | `registry/users/<user>/NTUSER.DAT` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `runmru_parser` (offline-capable) |
| Output | `Analyzer/runmru_parser/runmru_entries.csv` |

Every collected `NTUSER.DAT` is parsed, one per user profile. Hives are parsed from
the file, never mounted; the live registry is read only when the `registry` collector
was not part of the run at all.

---

## 2. Tyto results

One file, one row per Run history entry.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `Username` | the profile directory the hive came from | never |
| 2 | `HiveSource` | `NTUSER.DAT` for a collected hive, `LiveNTUSER` when read from the running registry | never |
| 3 | `KeyPath` | full key path inside the hive | never |
| 4 | `ValueName` | the entry's slot letter, `a`–`z` | never |
| 5 | `MRUPosition` | position in `MRUList`: `0` is most recently typed | blank when `MRUList` does not reference this slot |
| 6 | `Command` | the stored command string, including its trailing `\1` (1.2) | never — an entry with no string yields no row |
| 7 | `MRUList` | the whole ordering string, repeated on every row, e.g. `hgfedcba` | blank if the key has no `MRUList` value |
| 8 | `KeyLastWriteTimestamp` | last write time of the `RunMRU` key | never |

Rows are sorted so that entries with a known position come first, in order.

### Reading it

1. **`MRUPosition: 0` plus `KeyLastWriteTimestamp` is the one dated fact here.** The
   key's write time is when the most recent entry was typed; every other row carries
   the same timestamp and is only known to be older.
2. **Read `Command` for intent, not for execution.** The entry proves the string was
   entered into the Run dialog. It does not prove the target existed, was reachable, or
   that anything ran — correlate with `prefetch_parser`, `amcache_parser` or process
   creation events for that.
3. **A remote host or share in `Command` is worth extracting on sight.** UNC paths,
   FTP and HTTP URLs typed here name systems the user reached for, and those names may
   appear in no other artifact on the host.
4. **`shell:` and similar shortcuts are real entries** — `shell:startup`, for example,
   opens the per-user Startup folder, which is where a persistence mechanism would be
   placed by hand.
5. **The list is short and it rolls.** RunMRU keeps a limited number of slots, so a
   command typed long ago is gone; absence means nothing.
6. **Strip the trailing `\1`** before matching `Command` against anything else (1.2).

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `Command` as a program name or path | `prefetch_parser`, `amcache_parser`, `shimcache_parser` — for whether what was typed actually ran |
| `Command` as a UNC path | the `startup_folder` and `run_keys` output of the `autoruns` collector, and `recentfiles_parser` for documents opened from the same share |
| `Username` | every other per-user artifact: `userassist_parser`, `recentdocs_parser`, `recentfiles_parser`, `jumplist_parser`, the browser parsers |

## 4. Timestamps

`KeyLastWriteTimestamp` is RFC3339 in **UTC**, from the hive's own key node. Individual
entries carry no timestamp, which is why only the most recent one can be dated (note 1
above).

## 5. Verification status

Verified against real collected `NTUSER.DAT` hives from Windows 10 and Windows 11 hosts. A
user's hive that cannot be read is named in the run's warnings.

- **Transaction logs are collected but not replayed.** When the hive was copied with
  changes still pending in its `.LOG1`/`.LOG2`, the run warns that the newest entries may
  be missing.

## 6. References

1. libyal, [*Most recently used keys*](https://github.com/libyal/winreg-kb/blob/main/docs/sources/explorer-keys/Most-recently-used.md) — winreg-kb documentation. `RunMRU` as the most recently used Run commands, and the `MRUList` ordering structure.
