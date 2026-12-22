# Amcache

**Question it answers:** which executables, drivers, driver packages, devices and Start
Menu shortcuts existed on this machine, with a SHA-1 per binary.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 What Amcache is

Amcache belongs to the same Application Compatibility (Shim) Infrastructure as
[ShimCache](ShimCache.md) [1] [2]. It is a standalone registry hive,
`%SystemRoot%\AppCompat\Programs\Amcache.hve`, holding "metadata related to PE
execution and program installation on Windows 7 and Server 2008 R2 and above". [2]

Two things make it unlike other registry artifacts:

- **The format follows the library version, not the Windows version.** The `ae*.dll`
  libraries in `%WinDir%\System32` that fill the cache are repackaged by Microsoft and
  delivered through Windows Update, "which means that the artifact has the same format
  on a Windows 10 and on a Windows 7, provided that both systems are up-to-date". [2]
  So the Windows build alone does not tell you which shape to expect.
- **Its contents are written by scheduled tasks, not by the program that ran.** Two
  tasks matter: `ProgramDataUpdater` and `Microsoft Compatibility Appraiser`. [2] That
  is what decouples the timestamps from execution — see 1.3.

### 1.2 What each key holds

Amcache is organised under `Root`. The keys Tyto reports, and the ANSSI reference's
description of each: [2]

| Key | Holds | Subkey named after |
|---|---|---|
| `InventoryApplicationFile` | EXE files — full path, size, `FileId` (SHA-1), binary type, `LinkDate` | `filename\|hash` in current versions; the SHA-1 of the lowercase full path in earlier ones |
| `InventoryApplication` | installed applications; also applications installed as an AppX package | `ProgramId` |
| `InventoryDriverBinary` | installed drivers, recorded by Microsoft Compatibility Appraiser | the driver's full path in current versions; the driver SHA-1 in earlier ones |
| `InventoryDriverPackage` | driver packages / INF files | the INF package strong name |
| `InventoryDeviceContainer` | devices that were plugged into the system | a container GUID |
| `InventoryDevicePnp` | the PnP view of those devices, with the driver bound to each | the PnP instance path |
| `InventoryApplicationShortcut` | LNK files found in the Start Menu directory — "the only information contained in each subkey is the full path of the LNK" | `lnkname\|hash` |

The older keys `File`, `Programs`, `Generic` and `Orphan` are empty in current
versions; their content moved to `InventoryApplicationFile`, `InventoryApplication`
and `InventoryDriverBinary`. [2]

`FileId` is the **SHA-1 of the binary**, stored with a leading `0000` [2] — reported as
the SHA-1 of the first 30 MB where the file is larger than that [3]. That is
the field that makes Amcache worth collecting: it survives the file being deleted, and
it can be matched against threat intelligence without the file itself.

### 1.3 What a timestamp means here — and why it is not an execution time

This is the part of Amcache that is most often misread. Per ANSSI: [2]

| Key | What its last write time coincides with |
|---|---|
| `File` (legacy) | execution of an orphaned PE; for a PE belonging to a program, the program's installation or the first shimmed execution |
| `InventoryApplicationFile` (current) | **"an execution of Microsoft Compatibility Appraiser"** — not an execution of the binary |
| `Programs` (legacy) | an execution of `ProgramDataUpdater` |
| `InventoryApplication` | in earlier versions the installation time; in current versions an Appraiser run, with the real date in the `InstallDate` value, precise only to the day |

So on a modern host, **a row in Amcache establishes that the file was present on the
system, not that it ran, and its key timestamp dates the appraiser sweep rather than
any activity by the file**. [2] [3] The dates that do belong to the file itself are
inside the values: `LinkDate` (the PE compilation date) and, for drivers,
`DriverTimeStamp` and `DriverLastWriteTime`.

A further consequence: entries for uninstalled programs are removed, so what is listed
was installed as of the last appraiser run. [2]

### 1.4 How Tyto handles it

| | |
|---|---|
| On the host | `%SystemRoot%\AppCompat\Programs\Amcache.hve` |
| Collector | `amcache` (category `execution`) |
| In the run | `execution/Amcache.hve`, with `Amcache.hve.LOG1` and `.LOG2` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzer | `amcache_parser` (offline-capable) |
| Output | `Analyzer/amcache_parser/` — eight CSVs |

The hive is locked on a running system, so the collector escalates: plain copy, then
backup semantics, then a raw NTFS read. The two transaction logs are collected
alongside the hive because a hive whose pending transactions were never collected can
never be reconciled later.

The collected hive is **parsed from the file**, not mounted, so offline analysis needs
no privilege and never touches a live registry. There is no fallback from the collected
hive to the live one: the live hive is read only when the `amcache` collector was not
part of the run at all.

---

## 2. Tyto results

| File | One row per | Source key |
|---|---|---|
| `amcache_unassociated_file_entries.csv` | executable | `InventoryApplicationFile`, entries whose `ProgramId` matches no installed application |
| `amcache_associated_file_entries.csv` | executable | `InventoryApplicationFile`, the rest |
| `amcache_programs.csv` | installed application | `InventoryApplication` |
| `amcache_drive_binaries.csv` | driver | `InventoryDriverBinary` |
| `amcache_driver_packages.csv` | driver package | `InventoryDriverPackage` |
| `amcache_device_containers.csv` | device | `InventoryDeviceContainer` |
| `amcache_device_pnps.csv` | PnP device instance | `InventoryDevicePnp` |
| `amcache_shortcuts.csv` | Start Menu shortcut | `InventoryApplicationShortcut` / `InventoryShortcut` |

Every file carries the source key's subkey name in `KeyName` and its last write time, so a
row can always be traced back to the hive.

### 2.1 `amcache_unassociated_file_entries.csv` and `amcache_associated_file_entries.csv`

Executables that are **not** attributable to an installed application: Tyto reads
`InventoryApplicationFile` and keeps the entries whose `ProgramId` does not appear as a
subkey of `InventoryApplication`. These are the rows worth reading first — a binary
that ran from a temp directory, a download folder or a user profile has no parent
application to belong to.

The other entries are in `amcache_associated_file_entries.csv`, with the same columns.
Check both when looking for a particular hash or name.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `ApplicationName` | the literal `Unassociated`, or the name of the application the entry belongs to | the application has no name |
| 2 | `ProgramId` | the program identifier the entry carries, which joins to `amcache_programs.csv` | the entry has none |
| 3 | `FileKeyLastWriteTimestamp` | last write time of the entry's key — **an appraiser run, not an execution** (1.3) | never |
| 4 | `SHA1` | the entry's `FileId`, the SHA-1 of the binary, normalised from its `0000` form [2] | the entry has none |
| 5 | `IsOsComponent` | whether Windows considers the file part of the OS | the hive does not say |
| 6 | `FullPath` | from `LowerCaseLongPath`, so it is lowercase | the entry has none — common on Windows 11, see note 7 |
| 7 | `Name` | file name; derived from `FullPath`, then from `KeyName`, when the value is absent | none is present |
| 8 | `FileExtension` | derived from the name in the value or path when absent | as above, or only `KeyName` is present |
| 9 | `LinkDate` | the PE compilation date from the file's own header [2] | absent or unparseable |
| 10 | `ProductName` | from the PE version resource | the binary has none |
| 11 | `Size` | file size in bytes | absent |
| 12 | `Version` | file version string | absent |
| 13 | `ProductVersion` | product version string | absent |
| 14 | `LongPathHash` | the hive's own `LongPathHash` value | absent |
| 15 | `BinaryType` | e.g. `pe64_amd64`, `pe32_clr_il` — 32-bit vs 64-bit and managed vs native [3] | absent |
| 16 | `IsPeFile` | whether the appraiser identified the file as a PE | the hive has no such value, which is every current one measured |
| 17 | `BinFileVersion` | binary file version | absent |
| 18 | `BinProductVersion` | binary product version | absent |
| 19 | `Usn` | the USN journal update sequence number recorded for the file | absent |
| 20 | `Language` | language identifier from the version resource | absent |
| 21 | `Description` | file description | absent — commonly empty across a whole hive |
| 22 | `OriginalFileName` | the name compiled into the version resource — a mismatch with `Name` means the file was renamed | absent |
| 23 | `Publisher` | company name from the version resource | absent |
| 24 | `KeyName` | subkey name, `name\|hash`, with the name cut to 16 characters | never |

### 2.1.1 `amcache_programs.csv`

One row per installed application, from `InventoryApplication`.

| # | Column | Meaning |
|---|---|---|
| 1 | `ProgramId` | joins to `ProgramId` in both file CSVs and to `ShortcutProgramId` |
| 2 | `KeyLastWriteTimestamp` | last write time of the key; see 1.3 |
| 3–5 | `Name`, `Version`, `Publisher` | as the application registered itself |
| 6 | `InstallDate` | the installation date, precise only to the day (1.3) |
| 7 | `MsiInstallDate` | the date Windows Installer recorded |
| 8 | `Source` | where the entry came from, e.g. an uninstall key, an MSI or an AppX package |
| 9 | `RootDirPath` | installation directory |
| 10–11 | `RegistryKeyPath`, `UninstallString` | the uninstall key and its command |
| 12–13 | `HiddenArp`, `InboxModernApp` | hidden from the installed programs list; shipped with Windows |
| 14–16 | `StoreAppType`, `PackageFullName`, `ManifestPath` | for a packaged application |
| 17–18 | `MsiPackageCode`, `MsiProductCode` | Windows Installer identifiers |
| 19 | `ProgramInstanceId` | identifier of this installation |
| 20 | `UserSid` | the user a per-user installation belongs to |
| 21 | `OSVersionAtInstallTime` | Windows version at the time |
| 22 | `Language` | language identifier, decimal |
| 23 | `KeyName` | subkey name |

A blank cell means the hive does not carry the value. Which ones it carries differs
between Windows builds.

### 2.2 `amcache_drive_binaries.csv`

One row per driver from `InventoryDriverBinary`.

| # | Column | Meaning |
|---|---|---|
| 1 | `KeyName` | subkey name — the driver's full path in current versions (1.2) |
| 2 | `KeyLastWriteTimestamp` | last write time of the key; this key is written by Microsoft Compatibility Appraiser [2] |
| 3 | `DriverTimeStamp` | the driver's compilation date [2] |
| 4 | `DriverLastWriteTime` | the driver file's own last write time |
| 5 | `DriverName` | file name of the `.sys` |
| 6 | `DriverInBox` | whether the driver shipped with Windows |
| 7 | `DriverIsKernelMode` | kernel-mode driver |
| 8 | `DriverSigned` | signature present |
| 9 | `DriverCheckSum` | PE checksum, decimal |
| 10 | `DriverCompany` | company from the version resource |
| 11 | `DriverId` | the driver's SHA-1 — the field that survived the key rename [2] |
| 12 | `DriverPackageStrongName` | the INF package this driver belongs to; joins to `amcache_driver_packages.csv` |
| 13 | `DriverType` | driver type bitmask, decimal |
| 14 | `DriverVersion` | version string |
| 15 | `ImageSize` | image size in bytes |
| 16 | `Inf` | INF file name |
| 17 | `Product` | product name |
| 18 | `ProductVersion` | product version |
| 19 | `Service` | service name the driver is registered as; joins to the `services` output of `autoruns` |
| 20 | `WdfVersion` | Windows Driver Framework version, where the driver uses it |

*Measured on real hives, not documented:* several of these string values are stored by
Windows as the literal word `Missing` — commonly `DriverCompany`, `DriverVersion`,
`Product` and `ProductVersion` for in-box drivers. That is the recorded value, not a
Tyto placeholder; a blank cell means the value was absent altogether.

### 2.3 `amcache_driver_packages.csv`

One row per driver package (INF) from `InventoryDriverPackage`.

| # | Column | Meaning |
|---|---|---|
| 1 | `KeyName` | the package strong name |
| 2 | `KeyLastWriteTimestamp` | last write time of the key |
| 3 | `Date` | the package date from the INF `DriverVer` directive — a vendor-authored calendar date with no time |
| 4 | `Class` | device class, e.g. `system`, `net` |
| 5 | `Directory` | the DriverStore directory holding the package |
| 6 | `DriverInBox` | whether the package shipped with Windows |
| 7 | `Hwids` | hardware IDs the package matches, comma-separated |
| 8 | `Inf` | INF file name, e.g. `oem11.inf` |
| 9 | `Provider` | package provider |
| 10 | `SubmissionId` | Microsoft submission identifier for the package |
| 11 | `SYSFILE` | the driver binary the package installs |
| 12 | `Version` | package version |

### 2.4 `amcache_device_containers.csv`

One row per device container from `InventoryDeviceContainer` — the device as a user
would recognise it, rather than as a PnP node.

| # | Column | Meaning |
|---|---|---|
| 1 | `KeyName` | container GUID |
| 2 | `KeyLastWriteTimestamp` | last write time of the key |
| 3 | `Categories` | device categories, comma-separated |
| 4 | `DiscoveryMethod` | how the device was discovered |
| 5 | `FriendlyName` | the name shown to the user |
| 6 | `Icon` | icon resource |
| 7 | `IsActive` | device is active |
| 8 | `IsConnected` | device is connected |
| 9 | `IsMachineContainer` | the container represents the machine itself |
| 10 | `IsNetworked` | reached over the network |
| 11 | `IsPaired` | paired device |
| 12 | `Manufacturer` | manufacturer |
| 13 | `ModelId` | model GUID |
| 14 | `ModelName` | model name |
| 15 | `ModelNumber` | model number |
| 16 | `PrimaryCategory` | primary category |
| 17 | `State` | container state, decimal |

### 2.5 `amcache_device_pnps.csv`

One row per PnP device instance from `InventoryDevicePnp`. This is where a device is
tied to the driver that served it.

| # | Column | Meaning |
|---|---|---|
| 1 | `KeyName` | PnP instance path, e.g. `acpi/acpi000c/2&daba3ff&0` |
| 2 | `KeyLastWriteTimestamp` | last write time of the key |
| 3 | `BusReportedDescription` | description the bus reported for the device |
| 4 | `Class` | device class |
| 5 | `ClassGuid` | device class GUID |
| 6 | `Compid` | compatible IDs |
| 7 | `ContainerId` | joins to `KeyName` in `amcache_device_containers.csv` |
| 8 | `Description` | device description |
| 9 | `DriverId` | driver SHA-1; joins to `DriverId` in `amcache_drive_binaries.csv` |
| 10 | `DriverPackageStrongName` | joins to `KeyName` in `amcache_driver_packages.csv` |
| 11 | `DriverName` | driver file name |
| 12 | `DriverVerDate` | the driver's INF `DriverVer` date |
| 13 | `DriverVerVersion` | the driver's INF `DriverVer` version |
| 14 | `Enumerator` | the enumerator that reported the device, e.g. `acpi`, `usb` |
| 15 | `HWID` | hardware IDs, comma-separated |
| 16 | `Inf` | INF file name |
| 17 | `InstallState` | install state, decimal |
| 18 | `Manufacturer` | manufacturer |
| 19 | `MatchingId` | the ID that matched the driver to the device |
| 20 | `Model` | model |
| 21 | `ParentId` | parent PnP instance |
| 22 | `ProblemCode` | PnP problem code, decimal; non-zero means the device was not working |
| 23 | `Provider` | driver provider |
| 24 | `Service` | service the driver runs as |
| 25 | `Stackid` | the driver stack serving the device, comma-separated |

`Enumerator`, `HWID` and the device container rows are what a USB-history question is
answered from: a removable device that was attached leaves a PnP instance even after
it is unplugged.

### 2.6 `amcache_shortcuts.csv`

One row per Start Menu shortcut. The reference describes the key as holding only the LNK
path [2]; current hives also record the target.

| # | Column | Meaning |
|---|---|---|
| 1 | `KeyName` | subkey name, in `name\|hash` form — the name part is truncated |
| 2 | `LnkName` | full path of the `.lnk` |
| 3 | `KeyLastWriteTimestamp` | last write time of the key |
| 4 | `ShortcutTargetPath` | what the shortcut points at |
| 5 | `ShortcutAumid` | application user model ID, for a packaged application |
| 6 | `ShortcutProgramId` | joins to `ProgramId` in `amcache_programs.csv` |

This is an inventory of shortcuts, not of what a user opened. For that,
see [Jump Lists](Jump-Lists.md) and [Recent Files](Recent-Files.md).

### Reading it

1. **Do not read `KeyLastWriteTimestamp` or `FileKeyLastWriteTimestamp` as an
   execution or installation time.** On current library versions these coincide with a
   run of Microsoft Compatibility Appraiser [2]. Rows sharing a timestamp to the second
   were swept together, which is a property of the sweep, not of the files.
2. **`SHA1` is the reason to read this artifact.** It identifies a binary that may no
   longer exist on disk, and it needs no access to the file.
3. **The unassociated file entries are the interesting subset**, precisely because
   nothing installed claims them.
4. **An implausible `Date` or `DriverVerDate` is what the vendor wrote.** Both come
   from an INF `DriverVer` directive, which is a calendar date typed by whoever
   authored the package. *Measured on real hives:* values decades in the past do occur
   for third-party packages. They are not parse errors, and they say nothing about when
   the package was installed.
5. **A date-bearing cell is either a valid instant or empty.** Amcache stores dates in
   several conventions in the same hive — `MM/DD/YYYY HH:MM:SS`, INF-style
   `MM-DD-YYYY`, `YYYY-M-D`, and `DriverTimeStamp` as a Unix epoch integer. Anything
   that cannot be resolved to an instant is written as an empty cell rather than passed
   through as raw text, because one unconvertible cell makes an importer reject the
   whole file.
6. **A blank boolean means the hive does not say.** It is not `False`.
7. **On Windows 11 many entries hold an identifier and nothing else.** *Measured on one
   host:* 890 of 2,079. Their only description is the key name, so `Name` holds up to 16
   characters of the file name and `FullPath` is blank. The SHA-1 is still there.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `FullPath`, `Name` | `shimcache_parser`, `prefetch_parser`, `mft_parser` — Amcache adds the SHA-1 that none of the others carry |
| `SHA1` | nothing else in a Tyto run; this is the join to external intelligence |
| `Usn` | `usnjrnl_parser` — the same update sequence number, which places the file in the journal |
| `DriverId`, `DriverPackageStrongName`, `ContainerId` | the other Amcache CSVs (2.5) |
| `Service` | the `services` output of the `autoruns` collector |

## 4. Timestamps

Every timestamp column is RFC3339 in **UTC**. Key last-write times come from the hive
itself; the value-borne dates are normalised from whichever convention the hive used
(see note 5 above).

Amcache's zoneless string dates are treated as UTC. This was verified rather than
assumed, by joining `DriverLastWriteTime` against the same driver file's modified time
in the run's own `$MFT`, and `LinkDate` against the PE `TimeDateStamp` read from the
identical binary — on a host whose local time was UTC+7, where a local-time reading
would have shown a flat seven-hour skew. The residual differences were files replaced
after Amcache recorded them, not offsets.

`DriverVerDate` and the driver package `Date` are the exception that proves the rule:
they are vendor-authored calendar dates with no time at all, so they are all midnight,
and shifting them by any offset would move them to the previous day.

## 5. Verification status

Verified against real collected hives from Windows 10 and Windows 11 hosts running current
`ae*.dll` libraries — the `filename|hash` key naming and the full-path
`InventoryDriverBinary` keys described in 1.2.

Earlier library versions are read through the same value lookups, which fall back
across the historical value names (for example `FileId` then `SHA1`, `LowerCaseLongPath`
then `LongPath` then `Path`), but they are not confirmed against real artifacts of
those versions. When a hive has none of the `Inventory*` keys, the legacy `File` and
`Programs` keys are read instead. That path follows published descriptions of the numbered
values and **has never been checked against a real hive**. `Generic` and `Orphan` are not
parsed.

- **Transaction logs are collected but not replayed.** When the hive was copied with
  changes still pending in its `.LOG1`/`.LOG2`, the run warns that the newest entries may
  be missing.

## 6. References

1. Microsoft, [*Understanding Shims*](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-7/dd837644(v=ws.10)) — the Application Compatibility (Shim) Infrastructure that Amcache belongs to.

2. Blanche Lagny, [*Analysis of the AmCache, V2*](https://cyber.gouv.fr/documents/632/anssi-coriin_2019-analysis_amcache-v2.pdf) (ANSSI, 25/07/2019) — the reference study: which task writes what, the meaning of each `Root` key, key naming across library versions, and what each last write time actually coincides with.

3. [*Amcache*](https://notes.qazeer.io/dfir/windows/_artefacts_overview/amcache) — InfoSec Notes. `FileId` as the SHA-1 of the executable, `ProgramId` as the link to the installed application, `BinaryType`, and a summary of the ANSSI findings.
