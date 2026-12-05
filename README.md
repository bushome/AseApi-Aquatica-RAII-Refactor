# AseApi

## About this fork

This is a maintained fork of [ArkServerApi/AseApi](https://github.com/ArkServerApi/AseApi), the server API for **ARK: Survival Evolved**, kept working on the **current Aquatica build** of the ASE dedicated server. Its headers were checked against the Aquatica server's PDB. Releases are on this fork's [Releases](https://github.com/bushome/AseApi-Aquatica/releases) page and are labelled `3.56-bb.<n>`. The API version stays 3.56, so plugins' `MinApiVersion` checks work as before, and the startup log shows the fork build on the line after `ARK: Server Api V3.56`.

Startup checks the running server executable's PDB GUID and age before using symbols or a PDB cache. Aquatica Steam build `21241282` (358.24) is the verified SDK reference. Startup warns when a matching executable/PDB pair is from another build and requires all core hook targets before enabling plugin loading.

### Changes from upstream 3.56

- Declarations, symbol lookups, plugin lifetime and runtime fixes from upstream [PR #5](https://github.com/ArkServerApi/AseApi/pull/5) (by DGStudiosProduction), in use on our ASE cluster.
- Header fixes on top of #5 from a check against the Aquatica server PDB.
- OpenSSL 4.1.1 (the 3.6 line went out of support on 1 Nov 2026), POCO 1.15.4 and Detours from vcpkg in manifest mode, as AsaApi does, instead of bundled prebuilt libraries.
- nlohmann/json 3.12.0.
- Console log lines are written on a background thread instead of the thread that logs (offered upstream in [#8](https://github.com/ArkServerApi/AseApi/pull/8)). Measured per plugin log line: average 60-163 µs down to 9-25 µs (1.9-4.6 µs with `FlushLogsImmediately: false`). No plugin rebuild needed. `"AsyncConsoleLog": false` under `settings` restores the old behaviour.

### Crash diagnostics

When the ASE server runs its native crash reporter, AseApi appends exception details, active plugin callbacks, and any registered plugin detours found on the exception stack to `ShooterGame/Binaries/Win64/logs/AseApiCrashContext.log`. Treat a matching callback or detour as a lead for investigation. Set `"CrashDiagnostics": false` under `settings` in `config.json` to disable the extra report.

### Plugin compatibility

| SDK | Logging ABI | Server reference |
| --- | --- | --- |
| Legacy 3.56 | Generation 1, `GetLogSinks` | Depends on the SDK and game build used to build the plugin |
| Aquatica V2 | Generation 2, `GetLogSinksV2` | Steam build `21241282`, PDB GUID `1EA687D3-DE66-46B6-9539-7C3A51EB5A46`, age 1 |

Plugins that import the legacy logging export need a V2 rebuild with matching headers and `ArkApi.lib`. Rebuild plugins that embed changed values from `EServerOctreeGroup::Type`, `EListSessionDLCType::Type`, `EPrimalEquipmentType::Type` or `EClassFlags`, even if they already use logging V2. In particular, `DINOIMPRINTCONTAINER` is 17, `TREESAPTAPS` is 18, the map list includes Lost Island, Fjordur and Aquatica, `Augment` is 11, and the class all-flags mask is `0xffffffff`. Treat opaque SDK wrappers such as `ACustomActorList`, `APrimalStructureExplosive` and `APrimalStructureItemContainer_HordeCrate` as native-object views, with engine-owned construction and storage. Use `HasNativeSymbol` before using deprecated mesh, turret or supply-crate accessors whose native fields may be absent.

A plugin can declare `"ApiAbiGeneration": 2` in `PluginInfo.json` for a compatibility check before DLL loading. Plugins without the field still use Windows import resolution. `API/BuildIdentity.h` exposes the verified Steam build and ABI generation for compile-time checks using `ASEAPI_EXPECTED_STEAM_BUILD_ID` and `ASEAPI_EXPECTED_PLUGIN_ABI_GENERATION`.

### Plugin lifecycle

- Place each plugin at `ArkApi/Plugins/<name>/<name>.dll`. Optional `PluginInfo.json` fields are `FullName`, `Description`, `Version`, `MinApiVersion`, `ApiAbiGeneration`, `Dependencies` and `PreventUnloading`.
- Export `Plugin_Init` and `Plugin_Unload` for initialization and cleanup on the game thread. A DLL whose initialization throws is unavailable to dependencies. `UnloadPluginOnInitFailure` can request cleanup and deferred unmap. A DLL whose cleanup throws stays mapped with its framework registrations removed and requires a restart.
- Use an original-function slot in the same DLL as its detour, as provided by `DECLARE_HOOK`. Removing a hook keeps its published original relay callable for the server process lifetime and redirects it to the native function. Stop plugin-owned workers and revoke external callbacks in `Plugin_Unload` before deferred DLL release.
- With automatic reload enabled, publish a finished replacement as `<name>.dll.ArkApi`. Keep the recovery files until reload finishes. The API claims the update, stages it beside the active DLL, and keeps the prior DLL until the replacement initializes. A failed update can leave `.ArkApi.failed` for inspection or `.ArkApi.pending` and `.ArkApi.bak` for recovery after the DLL unmaps or the server restarts. `PreventUnloading` keeps that plugin out of live reload.

### Testing

How this fork is tested: the test procedure, the game and API builds, every plugin on the test and live servers with its version, the results for each change, and what is not covered. See [TESTING.md](TESTING.md). The standalone crash diagnostics regression test runs from x64 Developer PowerShell with `./tests/Run-CrashDiagnostics.ps1`.

### Install

Releases unzip into `ShooterGame\Binaries\Win64`, like the upstream API zip: `version.dll` (with its `.pdb`), `config.json`, and `ArkApi\Plugins\Permissions`. Keep your own config files. `msdia140.dll` is required (the API reads the server's PDB at every start) but not included: keep the one in `Win64` current yourself, from Visual Studio's DIA SDK or https://github.com/bushome/ASEBinaries.

### Building

Visual Studio 2026 (v145 toolset), configuration `Ark|x64`, with vcpkg in manifest mode. OpenSSL 4.1.1 comes from the overlay port in `version/vcpkg_overlay_ports/openssl`.
