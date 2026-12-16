# OpenSageTV Vibe XMLTV Plugin contributor rules

## Task fix and server-boundary policy

Apply this policy to every task workflow, including dependency fixes across
Vibe repositories. Fix and test necessary plugins and update the test-server
plugin without asking again solely for repository-boundary approval.

Prefer client fixes, then the owning stock-compatible plugin. All commissioned
servers, including `.232`, preserve stock Sage.jar, bundled Core natives and
stock FFmpeg. Missing interfaces use supported plugin/container options or stay
documented unavailable; never patch Core as a production or testing fallback.

Stock `.175` installation changes are limited to plugin installation/update.
Do not modify its stock Sage.jar, stock FFmpeg, Core binaries, or server
installation/configuration files. Preserve user settings, recordings and
unrelated clients; reversible supported SageTV playback APIs remain allowed.

Stock `.232` restarts are authorized for task updates without asking
again; coordinate them with active test guards and preserve data/settings.
  Always ask the user before restarting stock `.175`, even when it appears idle,
  unless an explicit user-granted bounded restart window is active. Record
  its UTC expiry in the task/handoff, and check expiry and revocation before
  every restart. After expiry or revocation, ask again; stock files stay protected.

Update owning TASKS.md, linked dependencies and the workspace suggested order
as work changes; move completed checkoffs into the checklist change ledger.
Test only affected gates, preserve unrelated completed matrices, and do not
stop independent authorized work for a status question or a dependency-only
permission request. Unrelated work, publication, destructive actions and
interruption of recordings/other users still require their own authority.

Read `README.md`, `HANDOFF.md`, `TASKS.md`, `WORKFLOW.md`, and
`docs/XMLTV_MODERNIZATION.md` first. `TASKS.md` is the sole local backlog;
move completed work to its checklist change ledger and update
`CHANGELOG.md`/`HANDOFF.md` immediately.

Preserve license-free provider discovery, existing `xmltv.properties`
compatibility, profile precedence, stable ShowID mappings, secure XML parsing,
bounded/normalized logo handling, and graceful failure without server crashes.
Never package feed credentials, downloaded schedules, SageTV appdata, or logs.
Do not create per-version/prompt/review documentation.

Release validation is impact-based: rerun only compile, unit, contract,
packaging, integration, and physical gates that the release changes could
affect. Do not repeat unrelated completed gates. Run the full gate suite only
when the user explicitly requests it or a broad dependency/architecture change
requires it, and document that reason plus the selected gates.


## Stock-server test-control policy

- For any new testing, commissioning, diagnostic, or automation control, first
  implement or extend the stock-compatible `opensagetv-vibe-core-MCP-Plugin`
  using supported `sage.SageTV.api`/`apiUI` calls and verify it against an
  unmodified stock SageTV server.
- Do not patch `Sage.jar`, add private MiniClient events, or change Core merely
  to make a test easier. Existing public APIs, the bounded MCP bridge, and
  external test tooling are the required first option.
- A missing plugin/API capability does not authorize Core changes. Document
  the limitation; use only stock-compatible client/container/plugin options.

## Pre-commit task-list maintenance

Immediately before every repository commit, clean `TASKS.md`: move every
completed `[x]` item out of the active task sections and into
`## Checklist change ledger`. Preserve stable IDs, acceptance evidence, order,
and enough source/parent context to understand the result. Never delete
completion history. Active task sections must contain unchecked work only;
checked boxes may appear only inside the checklist change ledger. Regenerate
the project manifest when the repository tracks one.

## External working storage (user 2026-12-09; supersedes older artifact paths)

This repository contains source, documentation and maintained assets only.
Run this project's `python workspace.py` to recreate its own missing folders;
no shared initializer is required. Build/test/run entrypoints must initialize
these paths before writing. Native layout: `../../workspace/opensagetv-vibe-Xmltv-Plugin/`:

- `tmp/`: caches, staging, build intermediates and active task captures.
- `output/`: builds, release packages, fixtures and compact test results.
- `persistent/`: local settings, credentials, pairing/signing keys and databases.

Never regenerate missing secrets silently or treat the whole workspace as trash.
Use `workspace/_deleteme/opensagetv-vibe-Xmltv-Plugin/<original-relative-path>` for recoverable
retirement after verifying ownership/closure; never empty it automatically.
Private correspondence belongs only in `workspace/_EMAIL`, never in this repo,
Git, build contexts or release packages. No host junctions back into projects.
If an AI receives setup information again, restore it to `persistent/`, not to
source folders, and never log the values. Keep open-failure evidence until closed.
