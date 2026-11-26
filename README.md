# Beckhoff ADS static-library builds

Manual GitHub Actions builds of the official [Beckhoff/ADS](https://github.com/Beckhoff/ADS) standalone client. No TwinCAT installation or TcAdsDll is used. The libraries are compiled from upstream source, not downloaded as binaries.

## Workflows

| Workflow | Runner | Artifact |
| --- | --- | --- |
| ADS Windows static | windows-2022 / VS2022 x64 | beckhoff-ads-x64-windows-static |
| ADS Linux static | ubuntu-24.04 x64 | beckhoff-ads-x64-linux-static |

Each artifact includes Release under `lib/`, Debug under `debug/lib/`, headers under `include/ads/` (including subdirectories), upstream `LICENSE`, and `build-info.txt` with the resolved source commit. Windows archives are `AdsLib.lib`; Linux archives are `libAdsLib.a`. Windows uses /MT for Release and /MTd for Debug. Linux archives use PIC; this does not make the final executable or system runtime fully static.

## Run

Copy this README and `.github/` to a dedicated GitHub repository. Open Actions, choose a workflow, and select Run workflow. `ads_ref` defaults to upstream `master`; use a tag or full commit SHA to pin a build. Download the resulting artifact. This project does not publish releases or modify any PLC/application project.

The workflows use upstream CMake with `STANDALONE_ONLY=ON`, `BUILD_SHARED_LIBS=OFF`, `WITH_EXAMPLES=OFF`, and `WITH_TESTS=OFF`, building only `AdsLib`. Upstream primarily tests Meson; its CMake support is community maintained. A changed upstream ref may require workflow adaptation. CI build success is not a real-PLC connectivity test.

## Application integration

Add `include/ads` to include directories, include `AdsLib.h`, and link the matching `AdsLib.lib` plus Windows SDK `ws2_32.lib` and `wsock32.lib`. Match x64, MSVC runtime and configuration; do not mix Debug and Release archives. Use a plain self-contained Visual Studio application project with explicit settings/file declarations as required by local AGENTS.md. Do not define `USE_TWINCAT_ROUTER`, `BHF_ADS_EXPORT_C`, or `BHF_ADS_USE_TWINCAT_ORDER` for the standalone static variant.

On Linux, link the matching archive after object files and use `-pthread`. No ADS DLL or TwinCAT router installation is required on the client. Normal OS libraries remain dependencies.

The headers include upstream's alternative TwinCAT headers for completeness; their presence does not enable that variant. Use the top-level `AdsLib.h` entry point with the standalone configuration.

Later aucpo integration will need a separate ADS adapter, symbol/type browsing, typed conversion, acquisition, writes, reconnect/handle management and GUI support. Building this archive does not implement those features. IP-based AMS Net ID discovery (`bhf::ads::GetRemoteAddress`) and credential-based remote route creation (`AddRemoteRoute`) are available in AdsLib, subject to target support and permissions. Existing authorized routes should be reused; do not create routes automatically without an explicit user action.

## Validation and licensing

Workflows are prepared locally; GitHub-hosted runs are required to verify both platforms. Preserve upstream MIT copyright and license notices in distributed packages. See the included LICENSE and [upstream build definitions](https://github.com/Beckhoff/ADS/blob/master/AdsLib/CMakeLists.txt).
