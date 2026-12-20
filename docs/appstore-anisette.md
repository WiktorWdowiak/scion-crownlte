# App Store Sign-In, Purchasing, and App Installation (iOS 16.5, Galaxy Note9 / crownlte)

**Date:** 2026-12-20  
**Target:** Samsung Galaxy Note9 (`crownlte`, SM-N960F/N, Exynos 9810, iOS 16.5 `20F66`)

## Summary

End-to-end **App Store sign-in, free app purchasing (`STDQ`), re-downloading (`STDRDL`), version selection (`volumeStoreDownloadProduct`), and app installation (`installd` / `InstallCoordination`)** are working on the Note9 over Wi-Fi, backed by a macOS Anisette/SP server over SSH reverse tunnel (`127.0.0.1:6969`) and local FairPlay SAP signing (`sapd-ios` at `127.0.0.1:8099`).

Two areas remain in progress:
- **Launching FairPlay-encrypted App Store binaries (`cryptid = 1`)**: downloaded apps stage and install onto the Home Screen with `SC_Info/*.sinf`, but exit with `137` (`SIGKILL`) on launch without `FairPlayIOKit` / `fairplayd.H2` and SEP FairPlay keys. Decrypted IPAs can be installed directly on-device via **TrollStore Lite** (`com.opa334.trollstorelite` + `ldid`).
- **Settings → iCloud (`setup.icloud.com/setup/signin/v2/login`)**: `AAAbsintheContext` (`TgBfoO2wtF5L:error:`) fails locally with `com.apple.AppleAccount.Error Code=-4403` (`AAAbsintheError=-44302`), causing `400` (`x-apple-reason-code = 3005`) unless `FairPlayIOKit` / `fairplayd.H2` is present or `AAAbsintheSigner` is bridged to macOS.

## Key Fixes Implemented

1. **macOS Anisette + `SP` (`StartProvisioning` / `finishMachineProvisioning`) Bridge** ([`store/anisette.m`](../store/anisette.m), [`store/server.py`](../store/server.py), [`store/prefs_anisette.m`](../store/prefs_anisette.m)):
   - Synced the macOS VM clock (`sntp`) so `X-Apple-I-Client-Time` matches Apple servers (`GsService2` returns `200 ec=0`).
   - Added `--sp-daemon` mode (`/sp_start`, `/sp_finish`, and `type=2&dsid=...` querying `+[AMSAnisette _headersForRequest:account:type:]` on macOS).
   - Hooked `AMSAnisette` + `AMSAnisetteProvisionTask` in `accountsd`, `amsaccountsd`, `itunesstored`, `appstored`, `AppStore`, and `Preferences` (`AnisetteClient.dylib`).
   - Forwarded `X-Apple-AMD` and `X-Apple-AMD-M` whenever a `dsid` is present, while omitting `X-Apple-MD` / `X-Apple-MD-M` on `buyProduct` (which otherwise triggered `MD-Action:buyProduct:RP`).

2. **`StoreServices` `-42184` & `AMSFairPlayContext` `505` Stubs** ([`store/prefs_anisette.m`](../store/prefs_anisette.m)):
   - Hooked `-[SSDevice _getDeviceType:error:]` to return `0` with `*outType = 1` (eliminating `-42184` across Store daemons).
   - Stubbed `-[AMSFairPlayContext fairplayContextIDWithError:]` (`1`) and `AMSKeybag` (`importKeybag*` / `keybagSyncData*`) to prevent `AMSErrorDomain Code=505 ("Failed to initialize global context due to hardware info")` during `buyProduct`.
   - Guarded `-[NSFileManager fileSystemRepresentationWithPath:]` in `appstored` against `nil`/empty paths in `InstallCoordination`.

3. **`akd` Live Anisette + `GsService2` `ReAuth` Fix**:
   - Switched `akd` injection in `kern.exec_inject` from the older `/redwood/lib/a.dylib` to `/var/local/sapd/libakd_live.dylib`, resolving `HTTP 503` on `GsService2` Step 2 (`M1`) during `ReAuth` (`failureType = 2072` password confirmation on `STDQ` purchases).

4. **`installd` / `MobileInstallationHelperService` `clonefile` Fallback** ([`store/clone_shim.m`](../store/clone_shim.m)):
   - `installd` staging failed with `NSPOSIXErrorDomain Code=45 ("Operation not supported")` because `MIFileManager` uses `stagingMode = 2` (`clonefile`), which is unsupported on non-APFS filesystems.
   - Hooked `MIFileManager` (`_stageURLByCopying:...`, `stageURL:...`, `alwaysClone:`) to switch `stagingMode 2 -> 1` (copy) and `alwaysClone = NO`, allowing App Store `.ipa` staging and installation to succeed.

5. **On-Device Persistence & Sideloading** ([`store/start_store.sh`](../store/start_store.sh), [`store/kexec.c`](../store/kexec.c)):
   - Moved `AnisetteClient.dylib`, `clone_shim.dylib`, `libakd_live.dylib`, `kexec`, `udplog`, and `inject.conf` under writable `/var/local/sapd/` with a one-command `/var/local/sapd/start_store.sh` restore script.
   - Installed `TrollStore Lite` (`com.opa334.trollstorelite`) + `ldid` on-device for direct `.ipa` installation without a computer.

6. **Kernel `FairPlayIOKit` Preparation (untested — ready to flash)**:
   - Built `boot_crownlte_fairplay.img` (`xnu-8796.121.2`) linking `com.apple.driver.FairPlayIOKit` (`71.1.0`, from iOS 16.5 `20F66` `iPhone10,1` kernelcache) as a relocatable Mach-O object + `hakios_fairplay_init()` in `IOStartIOKit.cpp`, and bumped `exec_inject_conf` to 1024 bytes.
