# Packaging: registration, LeapC, the runtime range, signing

Status of everything on this page: **written, not run on Windows hardware.** The NSIS
script compiles (CI, placeholder payload); no installer has been built from a real
provider DLL, installed, or uninstalled. Items marked *to verify* need the Windows box
with the Ultraleap hardware.

Windows is the only supported platform. Linux and macOS build files are kept and
exercised in CI against a stand-in, but nothing is released for them.

## What gets registered (Windows)

| Registration | Written by |
|---|---|
| `HKLM\Software\DisplayXR\InputProviders\ultraleap` (64-bit view): `Binary`, `DisplayName`, `Vendor`, `ProbeOrder` = 50, `UninstallString`, `Version` (written last) | `installer/DisplayXRUltraleapInstaller.nsi` |
| `HKLM\Software\DisplayXR\Trust\Allowlist\<sha256 of the DLL>` | generated at packaging time by `installer/gen_allowlist_nsh.cmake`; removed by the uninstaller |
| `HKLM\Software\DisplayXR\Plugins\Ultraleap`: `InstallPath`, `Version`, `RuntimePin`, `RuntimeMin`, `RuntimeVerifiedMax`, `AllowlistDigest`, `UltraleapSoftware` | the installer's own bookkeeping |

ProbeOrder 50 is the value the runtime's documentation gives for this provider
(gamepad 150, sim-stylus 190, sim-input 200). The registry subkey is `ultraleap`, the
provider's declared `iface->id` — the id the CLI's `input set / use / enable` take.

Files install to `C:\Program Files\DisplayXR\Plugins\Ultraleap\`, a sibling of
`Runtime\`, never inside it. The installer ships exactly one binary,
`DisplayXR-Ultraleap.dll`, has no install-order requirement, and owns only the rows
above.

The provider imports `u_log` / `u_var` from the runtime's `DisplayXRClient.dll`. From
its own directory it could not find that DLL; it does not have to, because the
runtime's loader pins `DisplayXRClient.dll` into the hosting process by absolute path
before loading any component (`target_plugin_preload_runtime_core_dll`). CI checks
this with exactly this layout — runtime in one tree, provider in another
(`scripts/ci-load-check.ps1`).

## LeapC: bound at run time, never shipped

The provider does not link LeapC. It is compiled against `LeapC.h` and binds the six
entry points it calls when it starts (`src/ultraleap/ultraleap_leapc.c`):

1. the `LEAPC_PATH` setting, if set — the library, or the directory holding it;
2. otherwise `%ProgramW6432%\Ultraleap\LeapSDK\lib\x64\LeapC.dll` (*to verify*: that
   this is where the current Ultraleap installer puts it).

It opens the library by **absolute path** with `LOAD_WITH_ALTERED_SEARCH_PATH` and
never by bare name.

| Question | Answer |
|---|---|
| What of Ultraleap's does DisplayXR ship, copy or stage? | Nothing. No redistribution question arises. |
| #933 — the LeiaSR Platform puts its own `LeapC.dll` on `PATH`; could the provider bind that one? | No. Nothing is resolved through `PATH`: the provider has no import of `LeapC.dll` (CI asserts it with `dumpbin /dependents`) and only ever opens the one absolute path. |
| Which LeapC version runs? | The one the user's Ultraleap tracking service came with. It cannot go stale relative to the service. |
| The Ultraleap software is not installed | Not an error. The provider loads, logs `Ultraleap tracking software NOT FOUND (no LeapC library at: …)`, creates its devices, and reports its hardware **absent**, so the runtime keeps its keyboard/mouse controllers. It looks again every 5 s: installing the Ultraleap software later needs no reinstall and no restart of DisplayXR. |
| A LeapC that cannot be used (does not load, lacks an entry point) | Same behaviour, with `found but NOT USABLE` and the reason in the log. |
| The Ultraleap software is in a non-default place | `displayxr-cli input set ultraleap LEAPC_PATH <folder holding LeapC.dll>` (per user), or `DXR_INPUT_ULTRALEAP_LEAPC_PATH` in the hosting process. |

How "not found" is reported: the input-provider contract has no platform-state slot
(the display-processor contract does), so the state reaches the runtime as
`get_presence()` = `ABSENT`, the user as the log line above, and a debugger as the
`leapc_state` variable of the "Ultraleap Input Hub" `u_var` root. A platform-state slot
on the input iface would let `displayxr-cli` say "Ultraleap software not installed"
instead of "hardware absent"; that is a runtime change, noted in
`docs/trunk-removal-plan.md`.

The installer **looks** for `LeapC.dll` in the default place only to tell the user
(a note in the log, a dialog when interactive, `UltraleapSoftware` in its registry
key). It installs either way.

*How this was tested:* against the in-repo stand-in library only, on macOS and in CI
on Linux, macOS and Windows — the loader's found / not-found / refused paths
(`tests/tests_ultraleap_leapc.c`), the provider running through the pinned runtime in
the not-found state and with the stand-in bound, and the stand-in appearing while the
provider was already running. Never against a real LeapC.

## Stopping and restarting the service (v0.1.1)

`DisplayXR-Ultraleap.dll` is loaded by every runtime host: `displayxr-service.exe`
for its whole life, and every in-process OpenXR app (the DisplayXR Browser, engine
players, the demos) for the life of the process. A loaded DLL cannot be replaced or
deleted, and a service that keeps running keeps the old one. The v0.1.0 installer
asked Restart Manager to release the file; on hardware it neither stopped nor
restarted the service. From v0.1.1 the installer and the uninstaller do what the
runtime's own installer does (`installer/DisplayXRInstaller.nsi` there,
`CloseRuntimeClients`, #1268 / #2713), with no helper binary:

| Case | What happens |
|---|---|
| Service running, no app has the DLL | `taskkill /f /im displayxr-service.exe` (exit 0 = it was running, remembered; 128 = it was not); the DLL is replaced / deleted; the service is started again through `explorer.exe`, so at the user's medium integrity, never elevated from the installer. |
| Service not running | Nothing is stopped and nothing is started. |
| A fresh install (no DLL yet) | The same: a running service is stopped and started again, so it loads the provider now rather than at the next logon. |
| An app still has the DLL loaded | Never killed: apps are the user's. The installer waits up to ~10 s for the service's image to unmap, then names the holders (64-bit `tasklist /m`) and asks **Retry / Cancel**. Retry stops the service again (in case something restarted it) and checks again. Cancel ends the run with exit code **6** and nothing changed; the service is started again. |
| The same under `/S` | No prompt: after the ~10 s wait, exit code **6**, nothing changed, the service started again. The holders are written to `LastInstallBlockers` under `HKLM\Software\DisplayXR\Plugins\Ultraleap` for a bundle to show (cleared by the next successful install). |
| `/NOSTART` | After a successful install or uninstall the service is left stopped (a bundle restarts it once at the end of its chain). The switch name is the runtime's and the Leia SR plug-in's. An **aborted** run still restarts a service it stopped, as the runtime's installer does (#2713): an abort leaves the machine as it was. |
| The uninstaller | The same steps, before anything is removed: with the DLL in use it exits 6 and removes nothing. If an app maps the DLL between the check and the delete, the DLL is removed at the next reboot. |

The lock test is opening the DLL for append, which a mapped image never allows: the
exact operation the install or delete is about to need. Any later failure of the run
(`.onInstFailed` / `un.onUninstFailed`) also restarts a service the run stopped.

*To verify* on the hardware box: every row above (`docs/windows-validation.md`
section 6). CI only compiles the script; the `test-installer` job builds a runnable
installer from the v0.1.0 release's signed DLL and this script, for that run.

## The runtime range in the installer

One provider binary is valid for the runtime releases whose shared headers are
identical to the one it was built at (`docs/trunk-dependencies.md`, "The rule"). The
installer is given `RUNTIME_MIN` and `RUNTIME_MAX` (the catalog's `runtime_range.min`
and `verified_max`) and, **when a runtime is installed**
(`HKLM\Software\DisplayXR\Runtime\Version` present):

- older than `RUNTIME_MIN` → stops, exit code 3 (`/FORCE` overrides);
- newer than `RUNTIME_MAX` → says the build was not verified for it, and installs.
  "Newer than verified" is not "known bad", and the installer's maximum is frozen at
  build time while the catalog's is not.

With no runtime installed it proceeds.

*To verify:* the exact format of the runtime's `Version` value (the comparison takes
the first three dot-separated components).

## The Ultraleap implicit OpenXR layer

The installer checks `HKLM\SOFTWARE\Khronos\OpenXR\1\ApiLayers\Implicit` for an
enabled `UltraleapHandTracking` manifest (DWORD 0). If it finds one (#9):

- interactive: it asks whether to turn the layer off (default Yes);
- `/LAYER=off` / `/LAYER=keep`: decided without asking;
- `/S` without `/LAYER`: off only when `HKLM\SOFTWARE\Khronos\OpenXR\1` `ActiveRuntime`
  names DisplayXR, otherwise kept.

Off = that value's DWORD set to 1, with the value name recorded as
`DisabledUltraleapLayer` under `HKLM\Software\DisplayXR\Plugins\Ultraleap`. The
uninstaller sets it back to 0 only if it is still 1, so a change the user made since
is left alone. It never touches anyone's environment. The provider still logs the
advice once per process while the layer is enabled (`ultraleap_layer.c`).

Verified on 8k-box (Ultraleap 6.2.0): the value name is
`C:\Program Files\Ultraleap\OpenXR\UltraleapHandTracking.json`, in HKLM. *To verify:*
whether a per-user registration ever occurs (the runtime's lookup reads both hives;
the installer reads HKLM only, because an elevated installer's HKCU is not reliably
the user's).

## Signing

The runtime's convention (`docs/specs/runtime/release-signing.md` there):

- CI builds are unsigned. The installer carries the allowlist row, so an unsigned
  provider still passes the enforcing provenance gate.
- A signed release is produced by a **signing provider**: a repository named by the
  `DXR_SIGN_REPO` environment variable on the release machine. It rebuilds the tag on
  its own runner with a runner-local `SIGN_CMD` and the unsigned asset is replaced.
  This repository names no provider.
- Signing never gates publishing.

What this repository provides for it:

- `SIGN_CMD` in the environment makes `scripts\build-windows.bat all` a full signed
  build: the provider DLL is signed in the install tree first, the allowlist digest is
  taken from the signed bytes, then NSIS signs the installer (`!finalize`) and the
  uninstaller. The uninstaller is signed in a two-pass build (an INNER makensis pass
  writes it to `%TEMP%`, it is signed there and `File`-included by the real pass),
  not with `!uninstfinalize`, which leaves a dangling certificate table on a small
  uninstaller. `build.yml`'s `nsis-signed` job runs that path with a no-op signer.
- `scripts/sign-release.sh <tag>` dispatches `$DXR_SIGN_REPO`'s
  `build-signed-release.yml` with `component=ultraleap`, follows the run it
  dispatched (never "the newest"), re-dispatches once if displaced, checks that the
  artifact is exactly `DisplayXRUltraleapSetup-<version>*.exe`, and replaces the
  release asset. Every failure leaves the unsigned asset in place.
- `release.yml` runs that script only when a repository **variable** `DXR_SIGN_REPO`
  is set.

The signing provider knows the `ultraleap` component: its runner has the Ultraleap SDK
header (`LEAPSDK_DIR`, the header only) because the signed build compiles the DLL, and
it fails closed unless the DLL, the uninstaller and the installer are validly signed.
Its build stamps no run number, so the signed installer is
`DisplayXRUltraleapSetup-<version>.0.exe`. No self-hosted `ultraleap-sdk` runner exists,
so `release.yml`'s unsigned `windows` job is skipped (repository variable
`ULTRALEAP_SDK_RUNNER`), the release is created without an installer, and
`/dxr-release ultraleap <tag>` in displayxr-runtime attaches the signed one.

## Linux and macOS (experimental)

`cmake --install` writes `<prefix>/share/DisplayXR/DisplayProcessors/050-ultraleap-input-provider.json`
(from `manifest/050-ultraleap-input-provider.json.in`) and `scripts/package_posix.sh`
can make a user-level tarball. Neither is released or supported. Known obstacles to a
standalone package: on macOS the provider depends on `@rpath/openxr_displayxr.dylib`
and on a cJSON dylib (`docs/trunk-dependencies.md`); on both, the default LeapC
locations are guesses.
