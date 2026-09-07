# Browsers

**Question it answers:** where a user went on the web, what they downloaded, what
sites hold their session cookies, what credentials the browser stored, and what
extensions were installed.

Every statement in section 1 is sourced — the numbers in brackets refer to
[section 6, References](#6-references). Anything established by measuring real
artifacts rather than by documentation is labelled as such.

## 1. Introduction

### 1.1 Two families, one set of analyzers

Tyto covers two browser families, both storing their data in **SQLite** databases
inside a per-user profile directory:

| Family | Browsers | Profile location |
|---|---|---|
| Chromium | Chrome, Edge | `%LocalAppData%\<vendor>\User Data\<Profile>` |
| Gecko | Firefox | `%AppData%\Mozilla\Firefox\Profiles\<profile>` |

A user can have several profiles per browser, and each is collected and parsed
separately. **Every output file is named `<user>_<browser>_<profile>_<artifact>.csv`**,
so a row's provenance is in its filename before you open it.

The two families do not share a schema. Chromium's history is `History`, Firefox's is
`places.sqlite`; the column sets differ, and Tyto reports each family's own columns
rather than forcing them into a common shape. Where a value means the same thing in
both, the column name matches.

### 1.2 Chromium secrets are encrypted, and how they are encrypted matters

**Tyto does not decrypt browser secrets.** Cookie values and stored passwords are
exported as hex beside the scheme that wrapped them, and the encrypted stores are
collected intact so another tool can take them.

The scheme is identifiable from the blob's first three bytes, and the distinction is
worth understanding because it decides whether the data can be recovered at all:

| Prefix | Reported as | What it means |
|---|---|---|
| `v10` / `v11` | `Encrypted (v10, AES-GCM via DPAPI key)` | AES-GCM with a key wrapped by **DPAPI** — recoverable by anything running as that user on that machine |
| `v20` | `Encrypted (v20, App-Bound; host-locked)` | **App-Bound Encryption** — see below |
| — | `Plaintext` | the value is not wrapped at all |

App-Bound Encryption is Google's own change, in Chrome 127: [3]

> "Rather than allowing any app running as the logged in user to access this data,
> Chrome can now encrypt data tied to app identity… During encryption, the App-Bound
> Encryption service encodes the app's identity into the encrypted data, and then
> verifies this is valid when decryption is attempted. **If another app on the system
> tries to decrypt the same data, it will fail.**" [3]

And critically for an investigator: "App-Bound Encryption **strongly binds the
encryption key to the machine**, so will not function correctly in environments where
Chrome profiles roam between multiple machines." [3]

So a `v20` value is **host-locked**: it cannot be decrypted on the analyst's machine at
all, only on the subject host with the App-Bound service. The migration is incremental
— Google began "with cookies in Chrome 127" and intended to "expand this protection to
passwords, payment data, and other persistent authentication tokens" in later
releases [3]. *Measured on a real Edge profile:* every cookie value was `v20` while
stored passwords were a mix of `v10` and `v20`, which is exactly that migration
part-way through.

**Firefox is different.** *Measured on a real profile:* Firefox cookie values are
stored **in plaintext** and appear readable in the CSV. Firefox passwords are a
separate matter — they live in `logins.json` protected by NSS, which this analyzer does
not read.

### 1.3 Chromium transition types

Chromium records *how* the user arrived at each page, as a `PageTransition` value: a
core type in the low bits plus qualifier flags. The core types: [1]

| Value | Type | Meaning [1] |
|---|---|---|
| 0 | `LINK` | the user clicked a link on another page |
| 1 | `TYPED` | "user got this page by typing the URL in the URL bar… We also use this for other 'explicit' navigation actions" |
| 2 | `AUTO_BOOKMARK` | navigated via a UI suggestion |
| 3 | `AUTO_SUBFRAME` | content loaded automatically in a subframe |
| 4 | `MANUAL_SUBFRAME` | a subframe navigation the user requested |
| 5 | `GENERATED` | the user chose an omnibox suggestion that did not look like a URL |
| 6 | `AUTO_TOPLEVEL` | automatic top-level content — new tab page, devtools |
| 7 | `FORM_SUBMIT` | the user submitted a form |
| 8 | `RELOAD` | the user reloaded |
| 9 | `KEYWORD` | a non-default search keyword |
| 10 | `KEYWORD_GENERATED` | a visit generated for keyword navigation |

Qualifier bits ride on top, including `FORWARD_BACK` (0x01000000), `FROM_ADDRESS_BAR`
(0x02000000), `CLIENT_REDIRECT` (0x40000000) and `SERVER_REDIRECT`
(0x80000000). [1]

This is the artifact's most useful discriminator — see note 2.

### 1.4 How Tyto handles it

| | |
|---|---|
| On the host | the profile directories in 1.1 |
| Collector | `browser` (category `browser`) |
| In the run | `browser/<user>/<browser>/<profile>/` |
| Privilege | Administrator to collect; parsing a collected run needs none |
| Analyzers | `browser_history_parser`, `browser_cookies_parser`, `browser_credentials_parser`, `browser_profile_parser` (all offline-capable) |
| Output | `Analyzer/<parser>/<user>_<browser>_<profile>_<artifact>.csv` |

Which profiles to collect can be chosen in the interactive run configuration.

**Columns are read from the database's own schema, not from a fixed list.** Chromium
changes its schemas between releases; a column a version does not have simply does not
appear, and one it adds is carried through rather than dropped. That is why the exact
column set of a given file can differ from the tables below.

---

## 2. Tyto results

| Analyzer | Files |
|---|---|
| `browser_history_parser` | `*_history.csv`, `*_downloads.csv` |
| `browser_cookies_parser` | `*_cookies.csv`, `*_cookies_legacy.csv`, `*_extension_cookies.csv` |
| `browser_credentials_parser` | `*_logins.csv`, `*_logins_account.csv`, `*_autofill.csv`, `*_autofill_profiles.csv`, `*_form_history.csv` |
| `browser_profile_parser` | `*_bookmarks.csv`, `*_extensions.csv`, `*_preferences.csv`, `*_omnibox_shortcuts.csv`, `*_dips_bounces.csv`, `*_media_history.csv` |

**A file only exists if its database did.** A profile that never saved a password has
no `*_logins.csv`; Firefox has no `*_downloads.csv` because it keeps downloads in
`places.sqlite` rather than a separate store. *Measured on real profiles:* most
profiles produce a subset of this list.

### 2.1 `*_history.csv`

The same 13 columns for both families — this is the one artifact given a common shape,
because a browsing timeline is only useful if the browsers can be merged.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `Username` | the profile's owner | never |
| 2 | `Browser` | `Chrome`, `Edge`, `Firefox` | never |
| 3 | `Profile` | the profile directory name, e.g. `Default` | never |
| 4 | `Family` | `Chromium` or `Gecko` | never |
| 5 | `SourceDB` | the database the row came from, e.g. `History`, `places.sqlite` | never |
| 6 | `VisitTimeUTC` | **when this individual visit happened** | the visit row carries no time |
| 7 | `URL` | the address visited | never |
| 8 | `Title` | the page title as the browser recorded it | the browser stored none |
| 9 | `VisitCount` | total visits to this URL, across all time | not recorded |
| 10 | `TypedCount` | how many of those were typed rather than followed — see note 2 | not recorded |
| 11 | `Transition` | the raw transition value | Gecko, which records this differently |
| 12 | `VisitType` | that value decoded (1.3), e.g. `LINK`, `TYPED` | not resolvable |
| 13 | `LastVisitUTC` | the most recent visit to this URL | not recorded |

### 2.2 `*_downloads.csv` (Chromium)

29 columns, one row per download. The ones that answer the usual questions:

| Column | Meaning |
|---|---|
| `target_path`, `current_path` | where the file was saved, and where it is now |
| `StartTimeUTC`, `EndTimeUTC`, `LastAccessTimeUTC` | when the download began, finished, and was last opened |
| `received_bytes`, `total_bytes` | how much arrived, and how much was expected — a mismatch is an interrupted download |
| `state`, `StateResolved` | completion state, raw and decoded |
| `danger_type`, `DangerTypeResolved` | what Chromium's Safe Browsing thought of it |
| `interrupt_reason`, `InterruptReasonResolved` | why it stopped, if it did |
| `Opened` | whether the user opened the file after downloading |
| `referrer`, `tab_url`, `tab_referrer_url`, `site_url` | **where the download came from** — the page and tab it was started from |
| `UrlChain` | the full redirect chain the download followed |
| `mime_type`, `original_mime_type`, `http_method`, `etag`, `last_modified` | HTTP metadata |
| `by_ext_id`, `by_ext_name` | the extension that initiated it, if any |
| `hash` | the file hash Chromium recorded |
| `id`, `guid` | Chromium's own identifiers |

`UrlChain` and the three referrer columns are what separate "the user downloaded this"
from "a page redirected them into downloading this".

### 2.3 `*_cookies.csv`

**Chromium** (23 columns): `host_key`, `top_frame_site_key`, `name`, `path`;
`CreationUTC`, `ExpiresUTC`, `LastAccessUTC`, `LastUpdateUTC`; the flags `IsSecure`,
`IsHttpOnly`, `HasExpires`, `IsPersistent`, `is_same_party`; `samesite` /
`SameSiteResolved`, `priority` / `PriorityResolved`, `source_scheme` /
`SourceSchemeResolved`, `source_port`; then `value`, `encrypted_value` and
**`ValueEncryption`** (1.2).

**Firefox** (12 columns): `host`, `name`, `path`, **`value`** (plaintext), `CreationUTC`,
`LastAccessedUTC`, `ExpiresUTC`, `IsSecure`, `IsHttpOnly`, `sameSite` /
`SameSiteResolved`, `originAttributes`.

Chromium keeps cookies in up to three databases, and each gets its own file with the
same columns:

| File | Database | Holds |
|---|---|---|
| `*_cookies.csv` | `Network/Cookies` | the current cookie store |
| `*_cookies_legacy.csv` | `Cookies` | the pre-network-service location, which older profiles still carry |
| `*_extension_cookies.csv` | `Extension Cookies` | cookies belonging to extension origins |

`*_cookies_legacy.csv` is worth opening when it exists: it can hold cookies from before
the profile migrated, which the current store no longer has.

### 2.4 `*_logins.csv` and `*_autofill.csv` (Chromium)

`*_logins.csv` (20 columns) — the stored password store:

| Column | Meaning |
|---|---|
| `origin_url`, `action_url`, `signon_realm` | the site the credential belongs to |
| `username_element`, `username_value` | the form field and **the stored username, in clear** |
| `password_element`, `password_value` | the form field and the password blob, hex-encoded |
| `PasswordEncryption` | the scheme wrapping it (1.2) |
| `DateCreatedUTC`, `DateLastUsedUTC`, `DatePasswordModifiedUTC`, `DateSyncedUTC` | when it was saved, last used, last changed, last synced |
| `times_used` | how often it was used |
| `BlacklistedByUser` | the user told the browser never to save for this site |
| `scheme`, `display_name`, `federation_url`, `skip_zero_click`, `generation_upload_status`, `id` | store metadata |

`*_logins_account.csv` has the same shape for credentials held in the signed-in
account store rather than the local profile.

`*_autofill.csv` (6 columns): `name`, `value`, `value_lower`, `count`,
`DateCreatedUTC`, `DateLastUsedUTC` — form values the user typed. Not credentials, but
often revealing: names, addresses, account numbers.

`*_autofill_profiles.csv` (Chromium) is the structured address book behind autofill:
`guid`, `company_name`, `street_address`, `dependent_locality`, `city`, `state`,
`zipcode`, `country_code`, `UseDateUTC`, `use_count`, `DateModifiedUTC`. This is
identity data the user entered once and the browser kept.

`*_form_history.csv` is Firefox's equivalent of `*_autofill.csv`: `fieldname`, `value`,
`timesUsed`, `FirstUsedUTC`, `LastUsedUTC`, `guid`. Note it carries a **first** used
time, which the Chromium table does not.

### 2.5 `browser_profile_parser` files

**`*_bookmarks.csv`** — Chromium: `Type`, `Name`, `URL`, `FolderPath`, `DateAddedUTC`,
`DateModifiedUTC`. Firefox adds `TypeResolved`, `Position` and `Guid`. `FolderPath` is
the bookmark's place in the tree.

**`*_extensions.csv`** (14 columns) — `ExtensionId`, `Version`, `Name`, `ShortName`,
`Description`, `ManifestVersion`, `UpdateURL`, `Permissions`, `HostPermissions`,
`ContentScriptMatches`, `ContentScriptFiles`, `BackgroundServiceWorker`,
`BackgroundScripts`, `ManifestPath`. Read from each extension's own manifest.

**`*_preferences.csv`** (3 columns) — `SourceFile`, `Key`, `Value`. Selected settings
flattened to one row per key.

**`*_omnibox_shortcuts.csv`** (11 columns) — `id`, `text`, `fill_into_edit`, `url`,
`contents`, `description`, `transition`, `type`, `keyword`, `LastAccessTimeUTC`,
`number_of_hits`. What the address bar learned to suggest, and **`text` is what the
user actually typed**.

**`*_media_history.csv`** (Chromium) — `id`, `url`, `watch_time_s`, `has_video`,
`has_audio`, `LastUpdatedUTC`. Per URL, how long media was actually **watched**. A
history row says a page was opened; this says a video on it played, and for how many
seconds.

**`*_dips_bounces.csv`** (13 columns) — Chromium's Bounce Tracking Mitigation database:
per site, the first and last time of a bounce, site storage, stateful bounce, user
interaction, user activation and WebAuthn assertion. `FirstUserInteractionUTC` and
`LastUserInteractionUTC` are the useful pair: they date **real user interaction with a
site**, independently of the history database.

### Reading it

1. **Read the filename first.** `<user>_<browser>_<profile>_<artifact>` — a finding is
   attributed to a person and a browser profile by the file it is in, not by a column.
2. **`VisitType: TYPED` and `TypedCount` are the intent signal.** Chromium's own
   definition is that the user "got this page by typing the URL in the URL bar" [1] —
   as opposed to `LINK`, which is a click, or a redirect qualifier, which is not the
   user at all. A visit to a suspicious host with `TYPED` and a non-zero `TypedCount`
   means somebody entered that address deliberately.
3. **`VisitTimeUTC` and `LastVisitUTC` are different facts.** Column 6 is *this* visit;
   column 13 is the most recent visit to that URL, repeated on every row for it. Build
   timelines from column 6.
4. **A `v20` secret cannot be decrypted off-host** (1.2), by any tool. `v10`/`v11` can
   be, given the user's DPAPI material. The `ValueEncryption` and `PasswordEncryption`
   columns tell you which case you are in before you spend effort on it.
5. **The encrypted blob is still evidence.** It is hex-encoded rather than dropped:
   the presence of a session cookie for a given host, its creation and last-access
   times, and its expiry are all readable without the value.
6. **`username_value` is stored in clear** even when the password is not (2.4). The
   account names a browser has saved are readable in every case.
7. **Firefox cookie values are readable** (1.2). Do not assume the Chromium behaviour
   applies to the Gecko files.
8. **An extension's `HostPermissions` and `Permissions` are where a malicious extension
   shows itself** — `<all_urls>`, `webRequest`, `cookies`. `UpdateURL` pointing
   somewhere other than the official store is worth noticing.
9. **`*_dips_bounces.csv` dates user interaction independently of history.** If history
   has been cleared, this database may not have been.
10. **A missing file means the browser had no such database, or the profile was not
    collected.** *Measured on a real host:* profiles legitimately lack files for
    features never used — no downloads, no saved logins.

---

## 3. Relationship to other artifacts

| Shared value | Also appears in |
|---|---|
| `target_path`, `current_path` from downloads | `mft_parser`, `usnjrnl_parser`, `recentfiles_parser`, `jumplist_parser` — whether a downloaded file was then opened, and whether it is still on disk |
| `Username` | every other per-user artifact: `userassist_parser`, `recentdocs_parser`, `runmru_parser`, `jumplist_parser` |
| `VisitTimeUTC` | every timeline artifact; browsing usually gives the densest user-activity trail |
| the browser executable | `prefetch_parser`, `amcache_parser`, `srum_parser` — SRUM adds the bytes each browser moved |
| `host_key` / `host` from cookies | network telemetry, for a host the browser held a session with |

The download-to-execution chain is the common pivot: `*_downloads.csv` gives the file
and the page it came from, `mft_parser` says whether it is still there, and
`prefetch_parser`/`amcache_parser` say whether it ran.

## 4. Timestamps

Every timestamp column is RFC3339 in **UTC**.

The two families store time differently — Chromium as microseconds since 1601 (a WebKit
epoch), Firefox as microseconds since 1970 — and both are decoded to the same
rendering, which is what allows a merged timeline across browsers. A value outside a
plausible range yields an empty cell rather than a six-digit year.

## 5. Verification status

Verified against real collected profiles from Windows 10 hosts, for Chrome, Edge and
Firefox.

Limits worth stating:

- **No secret is decrypted** (1.2). Cookie values and passwords are hex beside their
  scheme; the encrypted stores are collected intact for another tool.
- **Firefox stored passwords are not parsed.** They live in `logins.json` protected by
  NSS, which is a different mechanism from the SQLite databases these analyzers read.
- **Columns follow the database's own schema** (1.4), so the exact column set varies
  with browser version.
- **Only Chrome, Edge and Firefox are covered.** Other Chromium browsers store data in
  the same shape but their profile locations are not searched.
- **Cache and session-restore files are not parsed.** The history, cookie, credential
  and profile databases are.

## 6. References

1. Chromium, [*page_transition_types.h*](https://chromium.googlesource.com/chromium/src/+/main/ui/base/page_transition_types.h) — the source of truth for transition core types and qualifier masks, including the definition of `TYPED`.

2. Chromium, [*The Chromium Projects*](https://www.chromium.org/developers/design-documents/) — design documents for the profile data stores.

3. Will Harris, [*Improving the security of Chrome cookies on Windows*](https://security.googleblog.com/2024/07/improving-security-of-chrome-cookies-on.html) — Google Online Security Blog, 30 July 2024. App-Bound Encryption in Chrome 127, how it binds to app identity and to the machine, and the migration starting with cookies.

4. Mozilla, [*Places database*](https://web.archive.org/web/2023/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/Places/Database) — the `places.sqlite` schema behind the Firefox history and bookmark output.
