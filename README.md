# AseApi

## About this fork

This is a maintained fork of [ArkServerApi/AseApi](https://github.com/ArkServerApi/AseApi), the server API for **ARK: Survival Evolved**, kept working on the **current Aquatica build** of the ASE dedicated server. Its headers were checked against the Aquatica server's PDB. Releases are on this fork's [Releases](https://github.com/bushome/AseApi-Aquatica/releases) page and are labelled `3.56-bb.<n>`. The API version stays 3.56, so plugins' `MinApiVersion` checks work as before, and the startup log shows the fork build on the line after `ARK: Server Api V3.56`.

Older (pre-Aquatica) server builds: the API looks up functions by name in the running server's PDB, so a function missing from an older build is logged and its hook is not installed; features that rely on it will not work there. Aquatica is the only build this fork is tested on.

### Changes from upstream 3.56

- Declarations, symbol lookups, plugin lifetime and runtime fixes from upstream [PR #5](https://github.com/ArkServerApi/AseApi/pull/5) (by DGStudiosProduction), in use on our ASE cluster.
- Header fixes on top of #5 from a check against the Aquatica server PDB.
- OpenSSL 4.1.1 (the 3.6 line went out of support on 1 Nov 2026), POCO 1.15.4 and Detours from vcpkg in manifest mode, as AsaApi does, instead of bundled prebuilt libraries.
- nlohmann/json 3.12.0.
- Console log lines are written on a background thread instead of the thread that logs (offered upstream in [#8](https://github.com/ArkServerApi/AseApi/pull/8)). Measured per plugin log line: average 60-163 µs down to 9-25 µs (1.9-4.6 µs with `FlushLogsImmediately: false`). No plugin rebuild needed. `"AsyncConsoleLog": false` under `settings` restores the old behaviour.

### Crash diagnostics

When the ASE server runs its native crash reporter, AseApi appends exception details, active plugin callbacks, and any registered plugin detours found on the exception stack to `ShooterGame/Binaries/Win64/logs/AseApiCrashContext.log`. Treat a matching callback or detour as a lead for investigation. Set `"CrashDiagnostics": false` under `settings` in `config.json` to disable the extra report.

### Outstanding: logging library update needs every plugin rebuilt

The API bundles spdlog 0.16.2 and fmt 4.1.0 (both from 2017) in `Core/Public/Logger`. Neither this fork nor upstream can update them on their own: the API hands its spdlog log sinks to every plugin's logger (`GetLogSinks()`), so the spdlog version is part of the interface between the API and plugins. A plugin built against different spdlog headers than the API it runs on would break. Updating means a new API version and every plugin rebuilt against the new headers at the same time, including closed-source plugins whose authors would have to ship new builds.

Discussion, with measurements: [ArkServerApi/AseApi#7](https://github.com/ArkServerApi/AseApi/issues/7) (and [AsaApi#105](https://github.com/ArkServerApi/AsaApi/issues/105)). If you run servers or maintain plugins, comment there or raise it on the ArkServerApi Discord.

### Testing

How this fork is tested: the test procedure, the game and API builds, every plugin on the test and live servers with its version, the results for each change, and what is not covered. See [TESTING.md](TESTING.md). The standalone crash diagnostics regression test runs from x64 Developer PowerShell with `./tests/Run-CrashDiagnostics.ps1`.

### Install

Releases unzip into `ShooterGame\Binaries\Win64`, like the upstream API zip: `version.dll` (with its `.pdb`), `config.json`, and `ArkApi\Plugins\Permissions`. Keep your own config files. `msdia140.dll` is required (the API reads the server's PDB at every start) but not included: keep the one in `Win64` current yourself, from Visual Studio's DIA SDK or https://github.com/bushome/ASEBinaries.

### Building

Visual Studio 2026 (v145 toolset), configuration `Ark|x64`, with vcpkg in manifest mode. OpenSSL 4.1.1 comes from the overlay port in `version/vcpkg_overlay_ports/openssl`.
