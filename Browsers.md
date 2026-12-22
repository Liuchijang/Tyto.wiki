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
| Chromium | Chrome, Edge, Brave, Vivaldi | `%LocalAppData%\<vendor>\User Data\<Profile>` |
| Chromium | Opera, Opera GX | `%AppData%\Opera Software\Opera Stable`, `…\Opera GX Stable` |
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
collected intact so another tool can take them. The hex is the exact bytes of the
database cell: *checked on 4,317 cookies from four real profiles*, all identical.

The scheme is identifiable from the blob's first bytes, and the distinction is
worth understanding because it decides whether the data can be recovered at all:

| Prefix | Reported as | What it means |
|---|---|---|
| `v10` / `v11` | `Encrypted (v10, AES-GCM via DPAPI key)` | AES-GCM with a key wrapped by **DPAPI** — recoverable by anything running as that user on that machine |
| `v20` | `Encrypted (v20, App-Bound; host-locked)` | **App-Bound Encryption** — see below |
| a DPAPI blob header | `Encrypted (DPAPI)` | saved before Chrome 80: protected directly by the user's DPAPI key |
| anything else | `Unknown` | not a wrapper Tyto recognizes. The bytes are still in the row |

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
separate matter — they live in `logins.json` protected by NSS.
`browser_credentials_parser` exports their metadata and the still-encrypted values
(2.4).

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

**Columns are read from the database's own schema, not from a fixed list.** The CSV
header is always the one in the tables below. Chromium changes its schemas between
releases: a column a version does not have is blank, and one Tyto does not know is not
exported. The database itself is in the run.

**The files that hold a database's latest writes are collected with it** (`-wal`,
`-shm`, `-journal`), because without them a copy can lack recent rows or show ones that
were never committed. Runs collected by a version before 2.3 lack them for Chromium.

---

## 2. Tyto results

| Analyzer | Files |
|---|---|
| `browser_history_parser` | `*_history.csv`, `*_downloads.csv` |
| `browser_cookies_parser` | `*_cookies.csv`, `*_cookies_legacy.csv`, `*_extension_cookies.csv` |
| `browser_credentials_parser` | `*_logins.csv`, `*_logins_account.csv`, `*_autofill.csv`, `*_autofill_profiles.csv`, `*_autofill_addresses.csv`, `*_autofill_address_parts.csv`, `*_autofill_edge_values.csv`, `*_autofill_edge_fields.csv`, `*_form_history.csv` |
| `browser_profile_parser` | `*_bookmarks.csv`, `*_extensions.csv`, `*_preferences.csv`, `*_omnibox_shortcuts.csv`, `*_dips_bounces.csv`, `*_media_history.csv` |

**A file only exists if its database did.** A profile that never saved a password has
no `*_logins.csv`. A database that is there and cannot be read is named in the run's
warnings, and so is a history database with no visits in it. *Measured on real profiles:* most
profiles produce a subset of this list.

### 2.1 `*_history.csv`

The same 13 columns for both families — this is the one artifact given a common shape,
because a browsing timeline is only useful if the browsers can be merged.

| # | Column | Meaning | Blank when |
|---|---|---|---|
| 1 | `Username` | the profile's owner | never |
| 2 | `Browser` | `Chrome`, `Edge`, `Firefox` | never |
| 3 | `Profile` | the profile directory name, e.g. `Default` | never |
| 4 | `Family` | `chromium` or `firefox` | never |
| 5 | `SourceDB` | the database the row came from, e.g. `History`, `places.sqlite` | never |
| 6 | `VisitTimeUTC` | **when this individual visit happened** | the visit row carries no time |
| 7 | `URL` | the address visited | never |
| 8 | `Title` | the page title as the browser recorded it | the browser stored none |
| 9 | `VisitCount` | total visits to this URL, across all time | not recorded |
| 10 | `TypedCount` | how many of those were typed rather than followed — see note 2 | always for Firefox |
| 11 | `Transition` | Chromium's raw transition value (1.3) as a signed number, so a server redirect makes it negative. The core type is `Transition & 0xFF` | always for Firefox |
| 12 | `VisitType` | Firefox's own visit type number. `1` is a followed link, `2` a typed address, `3` a bookmark, `5` and `6` redirects, `7` a download | always for Chromium |
| 13 | `LastVisitUTC` | the most recent visit to this URL | not recorded |

One row per visit. An address the browser remembers without any visit, such as an old
typed URL whose visits have expired, has no row here; it is in the collected database.
*Measured:* 72, 2 and 4 such addresses in three real profiles.

### 2.2 `*_downloads.csv`

**Firefox** (6 columns) keeps downloads as annotations in `places.sqlite`: `URL`,
`Title`, `DestinationFileURI`, `MetaData` (state, end time and size as JSON),
`DateAddedUTC`, `LastModifiedUTC`.

**Chromium**: 29 columns, one row per download. The ones that answer the usual questions:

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
| `hash` | Chromium's hash column. *Empty on every download measured* |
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
`SameSiteResolved`, `originAttributes`. `Unset` means the site did not send the
attribute.

Chromium keeps cookies in up to three databases, and each gets its own file with the
same columns:

| File | Database | Holds |
|---|---|---|
| `*_cookies.csv` | `Network/Cookies` | the current cookie store |
| `*_cookies_legacy.csv` | `Cookies` | the pre-network-service location, which older profiles still carry |
| `*_extension_cookies.csv` | `Extension Cookies` | cookies belonging to extension origins |

`*_cookies_legacy.csv` is worth opening when it exists: it can hold cookies from before
the profile migrated, which the current store no longer has.

### 2.4 Logins, autofill and form history

`*_logins.csv` for Chromium (20 columns) — the stored password store:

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
`zipcode`, `country_code`, `UseDateUTC`, `use_count`, `DateModifiedUTC`,
`language_code`, `label`. This is identity data the user entered once and the browser
kept. **Current Chrome and Edge no longer have this table**; they use the next two.

`*_autofill_addresses.csv` — one row per saved address: `guid`, `label`,
`language_code`, `use_count`, `UseDateUTC`, `DateModifiedUTC`, `record_type`,
`initial_creator_id`.

`*_autofill_address_parts.csv` — one row per part of an address, joined on `guid`:
`guid`, `type`, `TypeResolved`, `value`, `verification_status`. `TypeResolved` names the
common parts (`FullName`, `Email`, `Phone`, `StreetAddress`, `City`, …) and is blank for
the rest, which are pieces derived from them.

`*_autofill_edge_values.csv` (Edge) — form values Edge keeps in a table of its own:
`field_id`, `value`, `count`, `DateCreatedUTC`, `DateLastUsedUTC`, `IsMasked`,
`submission_source`. *Measured on one real profile:* 3,979 rows, with 756 distinct
values that are not in `*_autofill.csv`. **Read both.**

`*_autofill_edge_fields.csv` (Edge) — what each `field_id` is: `field_id`,
`domain_value` (the site), `label`, `DateCreatedUTC`.

`*_form_history.csv` is Firefox's equivalent of `*_autofill.csv`: `fieldname`, `value`,
`timesUsed`, `FirstUsedUTC`, `LastUsedUTC`, `guid`. `FirstUsedUTC` corresponds to
Chromium's `DateCreatedUTC`.

`*_logins.csv` for Firefox (15 columns), from `logins.json`: `Origin`, `HttpRealm`,
`FormActionOrigin`, `UsernameField`, `PasswordField`, `EncryptedUsername`,
`EncryptedPassword`, `EncryptionType`, `TimeCreatedUTC`, `TimeLastUsedUTC`,
`TimePasswordChangedUTC`, `TimesUsed`, `PotentiallyVulnerable`, `BreachAlertDismissed`,
`Guid`. Here the **username is encrypted too**.

### 2.5 `browser_profile_parser` files

**`*_bookmarks.csv`** — Chromium: `Type`, `Name`, `URL`, `FolderPath`, `DateAddedUTC`,
`DateModifiedUTC`. Firefox: `Type`, `TypeResolved`, `Title`, `URL`, `FolderPath`,
`Position`, `DateAddedUTC`, `LastModifiedUTC`, `Guid`. `FolderPath` is the bookmark's place in the tree.

**`*_extensions.csv`** (15 columns) — `ExtensionId`, `Version`, `Name`, `ShortName`,
`Description`, `ManifestVersion`, `UpdateURL`, `Permissions`, `HostPermissions`,
`ContentScriptMatches`, `ContentScriptFiles`, `BackgroundServiceWorker`,
`BackgroundScripts`, `ManifestPath`, `ParseError`. Read from each extension's own
manifest. A manifest that cannot be read still gets a row, with the reason in
`ParseError` and only the ID and path filled. A permission that is an object rather than
a name is shown as JSON.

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
per `site`, a `First…UTC` and `Last…UTC` pair for each of `SiteStorage`,
`UserInteraction`, `StatefulBounce`, `Bounce`, `WebAuthnAssertion` and `UserActivation`. `FirstUserActivationUTC` and
`LastUserActivationUTC` are the useful pair (*the UserInteraction columns were blank in
all 102 rows measured*, on current versions): they date **real user interaction with a
site**, independently of the history database.

### Reading it

1. **Read the filename first.** `<user>_<browser>_<profile>_<artifact>` — a finding is
   attributed to a person and a browser profile by the file it is in, not by a column.
2. **A transition of `TYPED` (`Transition & 0xFF` = 1) and `TypedCount` are the intent
   signal.** Chromium's own
   definition is that the user "got this page by typing the URL in the URL bar" [1] —
   as opposed to `LINK`, which is a click, or a redirect qualifier, which is not the
   user at all. A visit to a suspicious host with that core type and a non-zero `TypedCount`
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
6. **`username_value` is stored in clear** even when the password is not (2.4). That is
   Chromium only: Firefox encrypts the username as well.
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
epoch), Firefox as microseconds since 1970, except that `logins.json` uses milliseconds
and cookie expiry uses seconds, or milliseconds from cookie schema 16 — and both are decoded to the same
rendering, which is what allows a merged timeline across browsers. A value outside a
plausible range yields an empty cell rather than a six-digit year.

## 5. Verification status

Verified against real collected profiles from Windows 10 and Windows 11 hosts, for
Chrome, Edge and Firefox.

Limits worth stating:

- **No secret is decrypted** (1.2). Cookie values and passwords are hex beside their
  scheme; the encrypted stores are collected intact for another tool.
- **Firefox logins are not decrypted.** `*_logins.csv` carries the metadata and the
  encrypted values.
- **Which columns are filled varies with the browser version** (1.4); the header does
  not.
- **Brave, Vivaldi, Opera and Opera GX are collected but have not been verified against
  real profiles**, nor have `*_media_history.csv` and passwords saved before Chrome 80.
- **Cache and session-restore files are not parsed.** The history, cookie, credential
  and profile databases are.

## 6. References

1. Chromium, [*page_transition_types.h*](https://chromium.googlesource.com/chromium/src/+/main/ui/base/page_transition_types.h) — the source of truth for transition core types and qualifier masks, including the definition of `TYPED`.

2. Chromium, [*The Chromium Projects*](https://www.chromium.org/developers/design-documents/) — design documents for the profile data stores.

3. Will Harris, [*Improving the security of Chrome cookies on Windows*](https://security.googleblog.com/2024/07/improving-security-of-chrome-cookies-on.html) — Google Online Security Blog, 30 July 2024. App-Bound Encryption in Chrome 127, how it binds to app identity and to the machine, and the migration starting with cookies.

4. Mozilla, [*Places database*](https://web.archive.org/web/2023/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/Places/Database) — the `places.sqlite` schema behind the Firefox history and bookmark output.
