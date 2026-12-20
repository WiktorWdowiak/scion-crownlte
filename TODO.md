# TODO — Galaxy Note9 (`crownlte`, iOS 16.5)

## 1. Kernel & FairPlay (`FairPlayIOKit` + `fairplayd.H2`)
- [x] Rebuild `boot_crownlte_fairplay.img` using the full `crownlte` driver configuration (`mali`, `exynos_tmu`, `exynos_cpufreq`, `w9018`, `exynos_abox`, `max77705_haptic`, `exynos_camera`, etc.) and `-s 0` (no 120s return timeout).
- [x] Flash the rebuilt `boot_crownlte_fairplay.img` (`Darwin 22.5.0`, `Sun Dec 20 09:03:03 CET 2026`) and deploy `fairplayd.H2` + `com.apple.fairplayd.H2.plist` to `/var/local/sapd/` / `/var/jb/Library/LaunchDaemons/`.
- [x] Investigated `com_apple_driver_FairPlayIOKit`: `fp_mod_init_0` / `fp_mod_init_1` initialize cleanly, but `FairPlayIOKit::start()` calls `0xfffffff007bd6660` (`0x1b59` / `7001`, Apple SEP / `ProvInfoIOKit` check), which returns non-zero without SEP so `start()` aborts.
- [ ] Use the iPhone 8 (iOS 16.7.2) + `EthanArbuckle/fairplay-decrypt` (16-byte `credential.bin` for on-device decryption) / `TrollDecrypt` workflow and install decrypted IPAs on-device via **TrollStore Lite** (`DrWhax/unfairplay` on Intel Mac VM failed with `authenticated SINF accepted no class precursor`).

## 2. Reboot Persistence (`/var/local/sapd/`)
- [x] Installed `/var/jb/Library/LaunchDaemons/com.scion.store.plist` (`RunAtLoad=true`, `/var/jb/bin/sh /var/local/sapd/start_store.sh`) so `AnisetteClient.dylib`, `clone_shim.dylib`, `libakd_live.dylib`, `udplog`, and `kexec` apply automatically on every boot without reflashing.

## 3. Settings → iCloud (`setup.icloud.com`)
- [ ] Re-test **Settings → Start using iCloud** after `FairPlayIOKit` + `fairplayd.H2` is live (`AAAbsintheContext` currently fails locally with `AAAbsintheError=-44302`, causing `x-apple-reason-code=3005`).
- [ ] If `AAAbsintheContext` still fails locally, add an `/absinthe` (`AAAbsintheSigner`) endpoint to `store/anisette.m` + `store/server.py` on the macOS VM and hook `AAAbsintheSigner` in `store/prefs_anisette.m`.

## 4. Hardware & iOSOnAnd Tracker Verification
- [x] **Thermals under load (`thermal`)**: Verified under sustained 6-thread CPU load (`kern.hakios.thermal_max_mc` rose from `46724` / 46.7 °C to `62241` / 62.2 °C peak across `big1..6`, `little5`, `g3d1`, `isp2`, `battery=34`, `gov_policy=1`, `thermal_reads=6369`, zero panics/trips).
- [ ] **GPU compositing (`gpu`)**: Apply and test `gpu/` optimization patches (`frontend-nocopy-and-cpufast.patch` for `newTextureWithBytesNoCopy:`/`SweetTextureLayout` shadows + `CPUFAST_VIEWPORT`, `m2v-patches/0105` `USER_INTERACTIVE` QoS, `0109`), then port `SWEET_PREWARM`, `SWEET_ENCTHREAD`, `SWEET_DEADFILL`, `0106`–`0111` (`SWEET_SHADOW_SEED`, `SweetKept`), and PanVK `STORAGE_BIT` Wall 3 fix — see [docs/gpu-compositing-optimization.md](docs/gpu-compositing-optimization.md).
  - Baseline measured on Note9: `backboardd` Metal commits averaged `13.3 ms` (`111 ms` max), `40.9%` CPU, `mali_gov_frame=572`; `fb_swapwait=0` removed swipe lag; missing `newTextureWithBytesNoCopy:` caused missing UI shadows. `-backboardd` restored in `/private/var/db/HakiosMetal.clients` until optimized build is deployed.
- [ ] **OpenGL ES (`gles`)**: Investigate why `[[EAGLContext alloc] initWithAPI:kEAGLRenderingAPIOpenGLES2]` returns `nil` (`kern.hakios.mali_gl=0`) on `crownlte`.
- [ ] **Flashlight (`torch`)**: Control Center button appears with `torch=3`, but `/dev/hakios-torch` is missing (`s2mpb02_torch` `get(REG_ID)` or `configure()` failed on Note9); test `torch=1` to inspect S2MPB02 I2C/GPIO state.
- [ ] **Remaining areas**: Rear camera sensors (`camera`), HEVC audio stutter (`video-encode`), and USB gadget/serial.

## 5. Cellular Modem (`hakios.shannon.c` + `scion-celld`)
- [ ] **Enable `CONFIG_HAKIOS_SHANNON=y` on `crownlte`**: Already implemented for Exynos 9810 in `drivers/modem/hakios.shannon.c` (enabled in `starlte.config`, omitted in `crownlte.config`). Reads `RADIO` + `/nv_data.bin` from `EFS` read-only (`cp=7 cp_nv=2 cp_if=1 cp_apn=...`), brings up `pdp_ip0` data context, and exposes `kern.hakios.cp.info` / `kern.hakios.cp.addr` (data only — no calls or SMS yet).
- [ ] **Build & deploy `scion-celld` + `c.dylib` (`tools/ios27/modem/`)**: Instead of Apple's `CommCenter` (which expects an Intel XMM / Qualcomm baseband over PCIe/ARI and is stripped from the rootfs), use `scion-celld` (`com.scion.celld`) to publish `pdp_ip0` IPv4/DNS to `configd` and `c.dylib` (`SpringBoard` injection) for cellular status bar / carrier name.
- [ ] **Backup `EFS` before testing**: `hakios.shannon.c` never mounts or writes `EFS` (`cp_nv=2` is read-only into RAM), but keep a full `EFS` backup beforehand.
