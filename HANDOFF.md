# Handoff

## 2026-12-19 beta publication decision

Published beta: https://github.com/opensagetv-vibe/opensagetv-vibe-Xmltv-Plugin/releases/tag/v3.6.0
SageTV catalog PR146 is merged and its generated catalog contains the release.
Exact-head checks, independently downloaded assets, and stock-JAR lifecycle
evidence are in `../../workspace/opensagetv-vibe-Xmltv-Plugin/output/results/XMLTV-RELEASE-360/RESULT.md`.

The user explicitly approved publication despite the unavailable native
Windows `.185` physical test. Version 3.6.0 is therefore a beta release, not
an XMLTV-PLUGIN-004 pass. The exact release package passed the importer suite,
host contracts, and a fresh isolated stock-JAR manager install/restart/disable/
re-enable/uninstall cycle with the protected Sage.jar hash unchanged. The
remaining native Windows installer/filesystem, stock/SageMC physical Configure
presentation, and all-provider feed qualification stay open. No production
lineup or existing user feed was modified for this publication decision.

## 2026-12-17 isolated stock Docker XMLTV import correction

The stock `.185` AMD/WSL Docker lab exposed a reused-static-logger failure:
an XMLTV provider import could succeed internally but its temporary log was
absent and the caller reported failure. The plugin closes old loggers before
redirecting the target and does not copy an absent optional temporary log.
Java regression plus `dev.cmd all` passed. The normal SageTV manager installed
development `3.6.0.20261217.2` in that exact stock lab. Its 21.5 MB verified
feed imported with one successful configuration/feed, zero failures and 107
viewable channels. That earlier development build was not a public release or
an all-provider/physical Windows STV qualification. The lab provider now has `.232`-matching
`logos=true`, but its post-change logo generation is not yet verified. Source
and playback evidence is owned by the stock Docker result
`../../workspace/sagetvopen-sagetv-server-java11-gpu/output/results/STOCK-020/AMD185_LIVE_GUIDE_20261217.md`.

## Current local storage

Run this project's `python workspace.py` from any directory to recreate
`../../workspace/opensagetv-vibe-Xmltv-Plugin/tmp`, `output` and `persistent`.
Build/test/run entrypoints use these external folders; source stays here.
`tmp` holds caches/staging/active captures; `output` holds packages, fixtures
and compact results; `persistent` holds local settings, credentials and keys.
Do not delete the whole workspace without backing up persistent data and
private email. Missing folders are recreated; missing unique contents are not.
Retire obsolete owned data to `workspace/_deleteme/opensagetv-vibe-Xmltv-Plugin/` with its
original relative path. Never empty it automatically. Emails belong only in
`workspace/_EMAIL/` and never in Git/packages. Older artifact paths below are
historical; see `workspace/shared/output/STOCK-CLEANUP-001/LAYOUT_MOVES.jsonl`
for the hash-verified relocation map. Shared scripts now live in
`projects/shared/scripts/`, but this project's initializer is self-contained.

## Stock-only cleanup and central raw storage (2026-12-09)

Raw captures/logs formerly under this project now resolve through workspace
`artifacts/results/STOCK-CLEANUP-001/CAPTURE_RELOCATIONS.jsonl` plus `PROJECT_FIRST_RELOCATIONS.jsonl`, or exact
retirement receipts. Ongoing evidence is under workspace
`artifacts/opensagetv-vibe-Xmltv-Plugin/active/`; retired data is in root `deleteme/`.
Written task/results retain their original build, device, settings and scope;
relocation does not establish a new PASS. Source/settings/current interfaces
and canonical fixtures remain. Follow workspace `artifacts/README.md` and use
`scripts/workspace-artifacts.py`; older project-local capture paths below are
historical. Mesa/WSL investigations remain paused; no publication in cleanup.


## Current2026-11-24 - XMLTV-WIN-001 Windows185 setup complete

User requests the same XMLTV setup as232 while MIM-WIN-001 qualifies Windows
playback. Normal stock plugin manager installs XMLTV3.6.0 successfully (Done-OK)
without a JAR/Core copy. Configure/provider/source selection, Finish Source
Setup and actual Windows LocalSystem import are complete.
Reference232 is FTA_60177/id2/Generic/logos=true/TMDB=false, using the current
shared XMLTV feed. Windows originally has no importer/provider or guide.

User explicitly approves a guide-only read-only share and temporarily borrowing
tuner3 while232 is idle;175's0/1/2 stay untouched. Persistent VibeXmltvGuide
share points only at the guide directory, read-only/nobody/no symlink traversal;
scripts/cache/configuration are vetoed. Existing Samba-extra configuration is
preserved in /boot/config/smb-extra.conf.vibe-xmltv-original, configuration-only
reload, no SMB/service restart. Windows reads the21,743,169-byte current XML;
script visibility is denied. The UNC source uses the guide-only share and the
same current XMLTV feed, not a copied stale snapshot. Exact private paths stay
in the ignored commissioning evidence, not the public source.
Actual LocalSystem import12:24:27-12:25:02 Chicago reports success=true,
configurations1/1/feeds1/1/failures0. Datasource21397/provider2 is complete,
all107logos exist, and666current4h guide entries return. Network input3 is
temporarily bound to2; original Windows input0 preserved. MIM-WIN-001 owns
temporary tuner3 use/release, system-awake request and remaining playback
gates. No175 SageTV change or232 setup change; no server/SMB restart.37stock
files/INI unchanged. A transient LAN outage was bypassed only for the final
wizard display with an owned loopback SSH browser route, not a plugin/Core
patch. Compact RESULT.md/share/readback/summary evidence under
artifacts/results/XMLTV-WIN-001. No publication/all-parser release claim.

## Current2026-11-17 - XMLTV-PLUGIN-006 CLOSED / stock232 setup

Configured through the existing plugin Configure UI and ordinary stock source
wizard; reused exact HDHR10703705-0 input, no removal/rescan/direct config edit.
Provider FTA_60177/id2/shared feed/Generic/logostrue saved. Normal Finish Source
Setup confirms one source/new lineup. Two actual imports success=true/1feed/
0failures, datasource29245/download_complete=true;107channels/107PNG logos and
647initial4h programmes. Old placeholder retired by stock setup.175 read-only,
Core hashes unchanged. Web079 owns its independent stale sagex logo URL fix;
the XMLTV JAR did not need replacement. Windows/publication remain deferred.

Original diagnosis:

Read-only audit proves XMLTV3.6 enabled/registered but no provider properties;
selected placeholder XMLTV Lineup867507149 repeatedly fails missing default
epgdata.xml.175 read-only provider FTA_60177/id2/shared XMLTV feed is valid,
107channels/29742programmes Nov17..26, accessible via existing232/unraid mount.
Complete setup through plugin Configure/public APIs and normal lineup setup,
no direct live property/Core/native edits. Root standing stock policy supersedes
historical non-stock232 exceptions in this repository. Web079 grid/080actions
continue locally; no phone connected and no175 mutations/restart/publication.

## Canonical repository casing (2026-10-21)

PLUGIN-RENAME-001 uses opensagetv-vibe-Xmltv-Plugin on GitHub and disk.
Metadata, future release URLs and package tests follow that name; installed
plugin/importer IDs, JAR, profiles and settings remain unchanged. Seven host
contracts and metadata validation pass; regenerate/check the source manifest
before commit. Existing physical-release gates and publication approval remain
open. A repository rename does not authorize a binary/catalog release.

## XMLTV Standard-plugin conversion complete (2026-10-18)

GitHub/local root renamed to opensagetv-vibe-xmltv-Plugin; origin points at the
new name, history retained.3.6.0 packages a real Standard wrapper with guarded
public stock-property registration, Config screen and explicit managed-provider
Save/Reload. Legacy xmltv.XMLTVImportPlugin and XMLTVImportPlugin.jar remain
unchanged names; profiles/IDs/third-party importers are preserved. Missing
profiles/examples seed from credential-free JAR resources; examples are not
active providers. See README migration/disable/uninstall semantics.

Default compilation explicitly uses JDK11/Java8 against unmodified stock
Sage.jar d76ded98, not the Vibe Core artifact. Final JAR SHA256
fb01c879efec0d05f9945bebb8a8c0d79a7a72c44a04b71f50acfa5c54ce6df7;
installableZIP43bc63b3207f1b63e062f47b947c30af438dff47a6f6dadafa07ac0cd277f8f0.
Full existing importer suite,30new lifecycle checks,7host contracts and
actual isolated stock plugin-manager install/settings/provider/restart/
disable/re-enable/conflict/uninstall pass. Retain meaningful compact results
and package, retire corrected raw. Native runtime comes from local Linux build;
this is not a Windows/physical-STV/private-corpus replay or a changed175/232.

Two integration assertions were corrected from observed stock behavior:
plugin identifiers are lowercase; initial Core EPG setup may create an empty
property before this plugin owns it. No production behavior was changed to
conceal those harness failures. The user explicitly approved a beta binary/
catalog release with XMLTV-PLUGIN-004 still open (PUBLISH_APPROVED=true).
Build-env/container references follow the rename; internal mount unchanged.
Legacy Vibe Core auto-discovery/container upsert are not removed by this
conversion. Their separately qualified migration/retirement is005; the new
Standard wrapper does not depend on them and preserves legacy ownership.
Earlier3.5/container-owned registration descriptions below are historical.

## Standard takeover

Read `AGENTS.md`, `README.md`, `TASKS.md`, and `WORKFLOW.md`, then use the common
root commands. Changed-files packages live in `artifacts/downloads`; the tested
JAR is installed only by the container staging/release workflow.

## Build and artifact

Run `opensagetv-vibe-dev.sh xmltv` from the sibling
`opensagetv-vibe-build-env`
repository. On Windows run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\opensagetv-vibe-dev.ps1 xmltv
```

The unified Ubuntu 26/OpenJDK 11 environment consumes the locally built Core
`Sage.jar`, targets Java 8 bytecode, runs the complete suite, and writes
`output/packages/XMLTVImportPlugin.jar`. The current plugin is version 3.5.
The supported build never starts/stops SageTV and never removes `Wiz.*`, logs,
properties, or user data.

## Runtime behavior

Provider discovery needs no legacy EPG license. With no configuration,
`getLocalMarkets()` returns placeholder provider `867507149 / XMLTV Lineup`, so
the setup UI can offer XMLTV before a provider file exists. The container owns
the safe `Sage.properties` upsert; the JAR does not mutate it.

Version 3.4 reports guide completion truthfully. A required feed, parser,
`run.before`, or SageTV database error makes `updateGuide()` return `false`, and
the plugin does not call `setLineup()` after a partial failure. Feed downloads
are bounded, status checked, gzip aware, conditionally cached, and atomically
replaced. SAX readers accept the common XMLTV DTD declaration without loading
the external DTD and reject inline/external entity expansion. Configuration
secrets and URL credentials/queries are redacted from logs.

The new boundaries are `XmltvConfiguration`, `FeedDownloader`,
`SecureXmlReader`/`XmltvParser`, `XmltvDateParser`, `ExternalCommandRunner`,
`ChannelMapper`, `ProgrammeMapper`, `SageGuideWriter`, `ImportResult`, and
`ShowIdAudit`. See `docs/XMLTV_MODERNIZATION.md` for design and regression
coverage. The build currently emits no unchecked raw-collection warnings.

An optional, disabled-by-default `TmdbEnricher` now fills only missing
programme metadata through the public facade of the standalone
`opensagetv-vibe-tmdb` plugin. It owns no credential, HTTP, or SQLite behavior.
The importer creates the legacy/v2 Show ID before enrichment, deduplicates and
bounds requests, and treats missing service, no match, ambiguity, rate limit,
offline state, and request failure as non-fatal. Unit tests and an end-to-end
TMDB-off/on import prove that source values win, both synthetic programmes are
enriched only when enabled, and their exact Show IDs do not change.

Version 3.5 adds optional configuration profiles without changing legacy
resolution when `xmltv.profile` is absent. Profiles and `common.properties`
live beside `Sage.properties`. Resolution order is built-in defaults, ordinary
includes/common, selected profile, then the active `.xmltv.properties` file.
`xmltv.profile=auto` atomically creates a provider-named profile and changes
only the selection line; the existing provider settings remain authoritative.
The container seeds missing shipped profiles but never overwrites a user's
existing root-level profile.

For read-only commissioning against a server directory, run the compiled test
helper from that directory with the plugin and Sage JARs on the classpath:
`xmltv.ProfileRuntimeProbe CONFIG_FILE PROVIDER_ID PROVIDER_NAME`. It verifies
provider discovery and prints the resolved channel/profile fields.

## Show identities

`legacy` remains the default Show-ID strategy and is protected by exact-output
tests. Opt-in `v2` uses provider-scoped SHA-256 identities and atomically
persists show/series mappings to `xmltv-show-id-v2.properties`. Preserve that
file during backup/restore, and never silently switch an established lineup.
`xmltv.show_id.display=description|bonus` exposes final IDs temporarily.

Before migration, run:

```bash
./scripts/show-id-audit.sh --provider-id 999 /path/to/guide.xml > audit.tsv
```

It is read-only unless `--write-map` is supplied. A detected v2 collision exits
with status 2. See `docs/SHOW_ID_AUDIT.md` for the identity policy.

## Channel logos

Both `sagetv.channel.IconDownload` and the historical
`xmltv.channel.IconDownload` key work. Images are downloaded with time/size
limits, decoded independent of extension, normalized to PNG, aspect-preserving,
and bounded to 256x256 by default. Failures do not abort the guide import.

Historical Unraid commissioning on 2026-08-26 used plugin 3.2 and a 107-channel
private feed: 107/107 logos normalized successfully. This is historical
evidence, not a claim that private data was rerun for version 3.5.

## Validation status

The version 3.5 local suite passes secure acquisition/parser tests, provider
reload, failure injection, metadata mapping, multi-source imports, Show-ID
audit/identity tests, profile compatibility/precedence/auto generation, channel
logos, and a generated 500-channel stress lineup.
The same suite also passes the optional TMDB adapter unit and full-import
identity/fail-open gates. A live credentialed programme-facade smoke test is
owned and passed by the standalone TMDB project; no private credential enters
this repository or its artifacts.
Private corpus files are not retained. Their earlier results are documented in
`docs/PRIVATE_CORPUS_TEST_REPORT.md` and must not be presented as a 3.5 replay.

## Unraid commissioning result

Version 3.5 previously passed a private 107-channel commissioning run. The
private provider name, paths, feed, logs, credentials, and appdata are not part
of this repository. The compatibility cases learned from that run—standard DTD
declarations, offset-free timestamps, and duplicate displayed channel
numbers—are represented by committed synthetic regression fixtures.

Use `docs/UNRAID_PROFILE_COMMISSIONING.md` for a clean deployment. Component
updates and rollback are appdata-based and do not require rebuilding the
container image.
