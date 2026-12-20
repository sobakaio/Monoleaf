# Monoleaf custom agent guide

## Purpose and current state

- `monoleaf-custom` is the local device source of truth.
- Last device-tested commit: `79d8bd1` (2026-12-20). Revalidate before relying on this state.
- Upstream base: `origin/feat/atelier-1.0`.
- Fork: `sobakaio/Monoleaf`.
- PR #9 is the comprehensive upstream PR. Its artwork reverts were pushed at `5ab4ed6`, but they have not been device-verified.

## Repository layout

- Monoleaf changes are in `overlay/`.
- Vendor firmware is in `../Metalio-E-INK4-Plus` by default. Override it with `MONOLEAF_VENDOR_FW`.
- Build and flash guide: `docs/local-build-and-flash.md`.
- Stability guide: `docs/STABILITY.md`.

## Build and test

- Use a clean vendor checkout and Docker/OrbStack.
- Set `MONOLEAF_BUILD_ROOT` to your build workspace.
- Use the pinned upstream commit in the build command, or update it intentionally.
- Run `./tools/build_local.sh`.
- Run the host tests:

```sh
python3 tools/test_core_153.py
python3 tools/test_hyphenation.py
python3 tools/test_font_fallback.py
python3 tools/test_library_groups.py
python3 tools/test_reader_regressions.py
python3 tools/test_external_move_and_shutdown.py
python3 tools/test_kosync_reconnect.py
python3 tools/test_quick_controls.py
sh tools/run_opds_tests.sh
```

- Record the output image path and SHA256.

## Device and flash

- Device: Metalio E-Ink 4 Plus, ESP32-S31, 16 MB flash.
- Recheck `/dev/cu.usbmodem*` and confirm chip identity before every flash.
- Do not create routine backups unless asked. Keep a known-good fallback image.
- Flash only after host tests and the intended combined build pass.
- Wait for `Hash of data verified`.

## Preferences and limits

- `monoleaf-custom` intentionally removes artwork for the local custom build. Do not revert those deletions there.
- Upstream PRs must not include artwork deletions, local build/flash tooling, or absolute local paths.
- Ask before history rewrites or force-pushes.
- Work sequentially; the inference engine is one lane.
- The initial-preview Backward limitation is accepted for now.
- RU manual hyphenation testing remains pending.
- PR #9 artwork reverts are pushed but not device-verified.

## Continuation

- Start in the repository root so this file is loaded.
- Read the build/flash and stability guides before changing device state.
- Revalidate branch heads, remotes, and the current device image before relying on old notes.
- Do not store secrets in this file.
