# OpenSageTV Vibe XMLTV Import tasks

Version 3.6.0 beta publication was explicitly authorized on 2026-12-19 with
the native Windows and all-provider physical STV gate still open. Do not
interpret release approval as a PASS for XMLTV-PLUGIN-004.

> **Pre-commit task maintenance:** Immediately before every repository commit, move
> completed `[x]` items out of active sections and into
> `## Checklist change ledger`. Preserve IDs, evidence, and context; never
> discard completion history. Active sections contain unchecked work only.

This is the only active XMLTV backlog. Completed work moves to the checklist
change ledger; release evidence is also recorded in `CHANGELOG.md` and
`HANDOFF.md`.

- [ ] **XMLTV-PLUGIN-004 - Physical release qualification.** After the
  explicitly approved beta release, qualify the native Windows installer/
  filesystem and actual stock/SageMC STV Configure presentation with generated
  data before calling this generally qualified. Isolated Linux stock-JAR/API
  evidence is not Windows or physical STV proof. No private feed or existing
  lineup mutation.
- [ ] **XMLTV-PLUGIN-005 - Retire legacy Core/container registration policy.**
  Original parent: replace Vibe Core's automatic importer discovery/property
  repair with the stock-compatible Standard wrapper. The alternative now works
  on stock Core; this task still owns removing the old optional Vibe Core and
  container upsert after their deployment/migration lane is qualified. Do not
  infer removal from the new plugin or silently change existing container
  settings. Preserve valid third-party importers, restart/disable/uninstall
  rollback, and stock/older-client fallback; no simultaneous multi-importers.
- [ ] Perform final clean-server provider/profile commissioning with all
  supported sample feeds and record lineup/logo/ShowID results.
- [ ] Add any newly encountered provider-specific parsing behavior only with a
  redacted committed fixture and regression test.

## Checklist change ledger

- [x] **XMLTV-RELEASE-360 (2026-12-19).** Published beta `v3.6.0` from
  exact-head green CI; independently downloaded ZIP/JAR checksums match.
  Fresh isolated stock-JAR manager lifecycle passed without changing Core.
  SageTV catalog PR146 merged and generated catalog contains the package.
  User explicitly waived the missing physical gate for this beta publication;
  XMLTV-PLUGIN-004 remains open, not PASS. Evidence:
  `../../workspace/opensagetv-vibe-Xmltv-Plugin/output/results/XMLTV-RELEASE-360/RESULT.md`.

- [x] **XMLTV-PLUGIN-007 - Reused-logger import correction (2026-12-17).**
  A retained static logger prevented the temporary import log from being
  created on an isolated stock `.185` Docker lab. Close the old loggers before
  selecting the temporary target and tolerate an absent optional temp log.
  The Java regression and plugin build pass; manager-installed development
  `3.6.0.20261217.2` imported the verified 21.5 MB feed with one successful
  configuration/feed and zero failures, yielding 107 viewable channels.
  This is not XMLTV-PLUGIN-004's all-provider/physical release qualification.
  Evidence: stock owner
  `../../workspace/sagetvopen-sagetv-server-java11-gpu/output/results/STOCK-020/AMD185_LIVE_GUIDE_20261217.md`.

- [x] **XMLTV-WIN-001 - Configure stock Windows185 like stock232 (2026-11-24).**
  Normal manager installs3.6/JARfb01c879; stock-STV Configure saves
  FTA_60177/provider2/Generic/logos=true/TMDB=false. Approved read-only
  VibeXmltvGuide share exposes the same updated feed, no stale copy or appdata
  export; scripts/cache/configuration are vetoed, symlink traversal disabled.
  Actual Windows LocalSystem import success=true/1feed/0failures, datasource
  21397 complete,107logos and666current4h guide entries. Ordinary source wizard
  finishes existing network tuner3 setup; original tuner0 preserved. User
  explicitly allows temporary3 use while232 idle; release/restoration stays
  MIM-WIN-001's responsibility. Stock37/INI unchanged. Compact RESULT.md under
  artifacts/results/XMLTV-WIN-001. No publication/all-provider certification;
  XMLTV-PLUGIN-004's independent release scope remains open.

- [x] **XMLTV-PLUGIN-006 - Restore stock232 guide provider setup (2026-11-17).**
  Proven missing provider/default epgdata.xml, not an importer binary defect.
  Read-only175 FTA_60177/id2/shared XMLTV feed selected as the same source.
  Existing XMLTV3.6 Configure UI saved managed name/id/feed/Generic/logos=true;
  normal stock source wizard reconfigured the SAME HDHR10703705-0 input, no
  source removal, scan or direct property edit. Finish Source Setup shows one
  input/FTA_60177. New datasource29245/provider2/download_complete=true; old
  placeholder is retired by stock setup. Actual imports finish00:19:14Z and
  00:22:59Z success=true/configurations1/1/feeds1/1/failures0.107channels and
  107PNG logo files,647current4h programmes initially (moving-window count
  naturally changes). Shared feed29742programmes Nov17..26;175 unchanged.
  Compact artifacts/results/XMLTV-PLUGIN-006/RESULT.md owns setup evidence.
  Web079 separately fixes its pre-existing invalid logo delivery URL; provider
  setup is complete, not a Windows/binary release or all-parser certification.

- [x] **PLUGIN-RENAME-001 (2026-10-21):** Canonical Xmltv-Plugin casing on
  GitHub/disk, package/manifest URLs and source metadata; installed/importer
  IDs/JAR/profiles unchanged. Seven host contracts, metadata and regenerated
  source-manifest checks pass. Source push uses exact-HEAD CI; physical release
  qualification/approval and legacy-policy retirement remain separate open work.

- [x] **XMLTV-PLUGIN-001 - Standard plugin lifecycle and settings (2026-10-18).**
  Implemented stock SageTVPlugin wrapper, public Get/Set/RemoveServerProperty,
  empty-only registration, journalled ownership/restore, administrator/legacy
  XMLTV preservation and missing-only resource seeding. Ten Configure entries
  provide explicit managed-provider Save/Reload/profile/logos/optional TMDB;
  no implicit import/lineup selection.30stock-JAR checks plus actual public
  manager lifecycle pass. Original generic policy-retirement work remains
  separately005: no speculative obsolete-class replacement, third-party
  override, Core mutation or simultaneous multi-importer claim.
- [x] **XMLTV-PLUGIN-002 - Rename and packaging (2026-10-18).** GitHub/local
  project renamed to opensagetv-vibe-xmltv-Plugin, origin corrected and active
  build/container/registry/handoff URLs updated. Retain established importer
  class/JAR/internal container mount names. Deterministic Java8 JAR/one-JAR ZIP,
  Standard-plugin public/dev descriptors, checksums, source manifest and host
  contracts. JDK11 explicit and compile-only stockCore d76ded98, no Sage/test
  classes packaged. Build-env contracts/twelve-repo handoff self-test pass;
  named caches/persistent ADB identity retained, no image rebuild.
- [x] **XMLTV-PLUGIN-003 - Qualification/migration (2026-10-18).** Complete
  importer suite including failure/parser/metadata/profile/logo/legacy-v2 IDs,
  TMDB and generated500channels;30new lifecycle checks and7host contracts pass.
  Isolated actual stock SageTV plugin manager discovers/installs/enables the
  final JAR, exposes settings, registers XMLTV, discovers saved provider,
  survives a real server restart, disables/re-enables, preserves a third-party
  importer and uninstalls while retaining provider/profiles. StockCore d76ded98
  before/after. Final JARfb01c879/ZIP43bc63b3. Corrected two test oracles only:
  stock IDs are lowercase and Core may materialize an empty importer default.
  No parser/runtime change to hide those measurements. Compact results under
  artifacts/results/XMLTV-PLUGIN-003; no running test/production server touched.
  Windows/physical STV/private-feed replay/publication remain distinct004 gates.

- 2026-10-08 pre-commit source-sync review: workflow policy only, no importer,
  profile, guide, Show-ID or server changes. Existing migration/commissioning
  tasks remain unchecked; completed entries ledger-only. Common workflow and
  source-layout checks apply; workspace execution order reviewed305.
