# BIMja Creative Studio

Original BIM tutorial production workflow plus a complete pinned OpenKatana dependency. The plugin supplies skills and a local bridge; it does not run a hosted editor or deploy MCP automatically. Private source footage and reference-study logs are excluded from this public repository.

## Setup

1. Initialize `creative-studio/vendor/openkatana` with `git submodule update --init --recursive`. Pinned upstream: b9282bf0740a7df5b5a8862b5e289ef4cd642641, OpenKatana 0.1.3.
2. Inspect upstream `docs/SETUP.md`, `pyproject.toml` and licensing notices. Use Python 3.11+ in an isolated environment and install the upstream declared dependencies. Configure FFmpeg and an actually runnable Chromium browser. Optional MCP/Comfy/Blender/model workflows need their own runtimes; no automatic model or paid-service downloads are included.
3. Invoke `plugin/skills/openkatana-editing/scripts/openkatana_bridge.py` with explicit `--engine`, `--python`, `--workspace` paths and `catalog`, `doctor` or `call TOOL --arguments FILE`. Keep project workspaces outside the engine checkout. Catalog lists all 75 upstream operations. JSON arguments must be an object.
4. Export a short local fixture before relying on a render workflow. Run all production and privacy checks before release.

## Verification scope

The actual pinned catalog returned 75 tools. Bridge catalog and `create_project` executed; 19 selected upstream contract/API/JSON tests and 5 bridge tests passed. Existing BIMja render-manifest helper: 14 tests passed. A real render attempt was blocked because the available Chromium wrapper lacked its executable and the browser download was unavailable. A separate real FFmpeg/HDR trim-overlay-fade fixture exported 24 frames at 320×180/24fps, verified by ffprobe. Studio UI, MCP transport, Comfy, Blender and Canvas/3D render parity remain unverified. Source preservation is not runtime parity.

## Reuse

The complete upstream engine remains an attributed submodule. Preserve upstream Apache-2.0 LICENSE, NOTICE, THIRD_PARTY_NOTICES.md and historical MIT/font notices. This repository's MIT license covers its original glue, not a relicensing of upstream, third-party binaries, models or media. No upstream branding is replaced.

The private plugin has an additional reference inventory. User footage, project identifiers and private creative notes must remain in private storage. The public package contains only reusable production instructions and adapter source. Creating media does not authorize posting it.
