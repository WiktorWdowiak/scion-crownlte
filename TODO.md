# TODO — Galaxy Note9 (`crownlte`, iOS 16.5)

## 1. Kernel & FairPlay (`FairPlayIOKit` + `fairplayd.H2`)
- [ ] Rebuild `boot_crownlte_fairplay.img` using the full `crownlte` driver configuration (`mali`, `exynos_tmu`, `exynos_cpufreq`, `w9018`, `exynos_abox`, `max77705_haptic`, `exynos_camera`, etc.) and `-s 0` (no 120s return timeout), instead of the minimal `defconfig` test build.
- [ ] Flash the rebuilt `boot_crownlte_fairplay.img` and deploy `fairplayd.H2` + `com.apple.fairplayd.H2.plist` (extracted from the iOS 16.5 `20F66` IPSW on `F:\fairplay\`).
- [ ] Verify `com_apple_driver_FairPlayIOKit` / `FairPlayIOKitUserClient` and `fairplayd.H2` startup at boot.
- [ ] Test whether `FairPlayIOKit` + `fairplayd.H2` unblocks `AMSFairPlayContext`, `kbsync`, `AAAbsintheContext`, and launching FairPlay-encrypted (`cryptid=1`) App Store apps (`Chess`, `Developer`).
- [ ] If `cryptid=1` App Store apps still require SEP FairPlay keys at launch, use the iPhone 8 (iOS 16.7.2) + `fairplay-decrypt` / `TrollDecrypt` workflow and install decrypted IPAs on-device via **TrollStore Lite**.

## 2. Reboot Persistence (`/var/local/sapd/`)
- [ ] Wire `bsd/dev/hakios.exec.c` (buffer already bumped to 1024 bytes) or rootfs `/redwood/etc/inject.conf` to read `/var/local/sapd/inject.conf` automatically at boot, so `AnisetteClient.dylib`, `clone_shim.dylib`, and `libakd_live.dylib` persist without manually running `/var/local/sapd/start_store.sh`.

## 3. Settings → iCloud (`setup.icloud.com`)
- [ ] Re-test **Settings → Start using iCloud** after `FairPlayIOKit` + `fairplayd.H2` is live (`AAAbsintheContext` currently fails locally with `AAAbsintheError=-44302`, causing `x-apple-reason-code=3005`).
- [ ] If `AAAbsintheContext` still fails locally, add an `/absinthe` (`AAAbsintheSigner`) endpoint to `store/anisette.m` + `store/server.py` on the macOS VM and hook `AAAbsintheSigner` in `store/prefs_anisette.m`.

## 4. Hardware & iOSOnAnd Tracker Verification
- [ ] **Thermals under load (`thermal`)**: Run a sustained CPU/GPU load while monitoring `kern.hakios.thermal_sensors` and `kern.hakios.thermal_max_mc` (`exynos_tmu` + `exynos_cpufreq` + `mali_gov`) and update `thermal` on the tracker.
- [ ] **GPU compositing (`gpu`)**: Test `metal=3` / `metal=4` for `WebKit.GPU` and `backboardd` compositing stability.
- [ ] **OpenGL ES (`gles`)**: Investigate why `[[EAGLContext alloc] initWithAPI:kEAGLRenderingAPIOpenGLES2]` returns `nil` (`kern.hakios.mali_gl=0`) on `crownlte`.
- [ ] **Remaining areas**: Rear camera sensors (`camera`), HEVC audio stutter (`video-encode`), `torch`, and USB gadget/serial.
