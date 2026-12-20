# GPU Compositing & `backboardd` Optimization Notes (`crownlte`, Mali-G72 / PanVK)

**Date:** 2026-12-20  
**Target:** Samsung Galaxy Note9 (`crownlte`, Exynos 9810, Mali-G72 MP18 `gpu_id=0x6221`, iOS 16.5 `20F66`)

## 1. Live Baseline Observations on Note9

Testing `backboardd` on Metal (`/redwood/lib/libvulkan_panfrost.dylib` + `metal2vulkan-720ef1ce9ae2-d76bce91a907d446`) by removing `-backboardd` from `/private/var/db/HakiosMetal.clients` produced the following measurements in `/tmp/HakiosMetal.log` and `sysctl kern.hakios.*`:

- **GPU frequency & framebuffer wait:**
  - `kern.hakios.mali_gov_frame = 572` (already at Samsung's max stock clock `G3D_SAMSUNG_MAX_MHZ = 572` in `drivers/gpu/mali/hakios.mali.c`).
  - `kern.hakios.fb_swapwait = 1` initially added noticeable swipe input lag because `SwapWait` blocks until the previous surface reaches the panel (up to 1–2 refreshes / 16.7–33 ms). Setting `sysctl -w kern.hakios.fb_swapwait=0` removed the input-lag feel immediately, confirming the bottleneck was frame-rate throughput rather than touch latency.
- **`backboardd` Metal frame timings & CPU:**
  - `commits 2 to 100`: `5528 µs` average GPU commit-to-completion (`65 ms` max).
  - `commits 101 to 1000`: **`13305 µs` (13.3 ms) average** GPU commit-to-completion (**`111 ms` slowest**), with `backboardd` at **`40.9%` CPU**.
  - Combined with CoreAnimation CPU work and `fb_dpp`/`DECON` scanout, `13.3 ms` GPU commits regularly exceed the `16.7 ms` (60 Hz) budget, dropping interactive animations to ~1/3 FPS (~20 FPS).
- **Shadow & transparency behavior (Safari pop-up menu):**
  - **With `-backboardd` (CPU CoreAnimation compositor, `kern.hakios.mali_gl=0`)**: UI scrolls smoothly, but translucent/blurred UI (such as Safari pop-up menu shadows/backdrops) renders opaque.
  - **With `backboardd` on Metal (`PanVK`)**: `/tmp/HakiosMetal.log` records repeated failures:
    - `backboardd`: `newTextureWithBytesNoCopy:length:descriptor:deallocator: is not implemented`
    - `PosterBoard`: `newTextureLayoutWithDescriptor:isHeapOrBufferBacked: is not implemented`
    - Result: `nil` textures for CoreAnimation/RenderBox 9-slice shadows and masks, leaving **no shadow at all**.

## 2. Gap Analysis vs. `cooblg-scion-kernel`, `ios-redfin`, `OneiOS`, and `Jesvi-iOS`

`cooblg-scion-kernel` (`tools/metal/mk-metal2vulkan.sh`) and `ios-redfin` (`phone/metal2/`, `OneiOS`/`AdrenoMetal` lineage) both pin `metal2vulkan` at commit `720ef1ce9ae2a2068999a8675717418b9416283e`.

### What `cooblg-scion-kernel` already has
- `AdrenoMetal ce5e19e` base + its 16 upstream patches (`0001`–`0016`, including `0007` `_RB4` two-plane RGB surfaces, `0010`–`0014` draw allocation/rebind/KeyHasher cuts).
- Scion's Mali-G72 / PanVK patches (`tools/metal/m2v/0001`–`0012` + `tools/mesa/panvk/`):
  - `0011-converted-texels-kept-while-surface-unchanged.patch` (avoids re-running the 9.4 ms `ycbcr_convert` compute pass on unchanged wallpaper planes).
  - `HakiosMali` queue/lock split and seed-based cache cleans (`mali_flush`).
  - `Jesvi-iOS` `panfrost-disk-cache-darwin.patch` (for OpenGL ES shader caching on Mach-O).
  - `askAnswer` device-query memoization in `NativeBridgeMetalFrontend.mm`.

### What is missing in `cooblg-scion-kernel` (and ready to port)
1. **Staged & compile-verified right now (`gpu/`):**
   - [`gpu/frontend-nocopy-and-cpufast.patch`](../gpu/frontend-nocopy-and-cpufast.patch) (tested cleanly with `xnu-clang++` against iOS 16.5 SDK -> `544 KB` `NativeBridgeMetalFrontend.o`, no `libmetal2vulkan.dylib` ABI break):
     - Ports `newTextureWithBytesNoCopy:length:descriptor:deallocator:`, `newTextureLayoutWithDescriptor:isHeapOrBufferBacked:`, `SweetTextureLayout`, and `SweetMemoryOwner` from `ios-redfin` to fix `nil` shadow/mask textures.
     - Adds `minimumTextureBufferAlignmentForPixelFormat:` returning `64` (`SWEET_LINEAR_ALIGN`) to match PanVK linear row alignment.
     - Adds `CPUFAST_VIEWPORT` (`setViewport:` / `setScissorRect:` deduplication in `NBRenderEncoder`).
   - [`gpu/m2v-patches/0105-sweet-runtime-threads-user-interactive-ios.patch`](../gpu/m2v-patches/0105-sweet-runtime-threads-user-interactive-ios.patch) (verified `patch --dry-run` clean on `metal2vulkan/src`): raises `metal2vulkan` queue waiter / completion handler threads on iOS from default QoS to `QOS_CLASS_USER_INTERACTIVE`.
   - [`gpu/m2v-patches/0109-sweet-color-writes-device.patch`](../gpu/m2v-patches/0109-sweet-color-writes-device.patch) (verified `patch --dry-run` clean on `metal2vulkan/src`): opt-in `SWEET_M2V_COLOR_WRITES=device` to avoid software rounding in fragment shaders.

2. **Remaining optimizations to port/rebase when building the next full userland image (`METAL=vk`):**
   - **`SWEET_PREWARM` (`mode 1` / `mode 2` idle shader priming)**: `HakiosMetalVKOpen.mm` explicitly notes *"Scion does not prime yet"*. Porting `ios-redfin`'s pipeline recording + idle prewarm directly targets the `65 ms`–`111 ms` first-use pipeline compilation spikes seen mid-swipe.
   - **`SWEET_ENCTHREAD` (dedicated Metal encode thread)**: moves `NBRenderEncoder` recording + `nmb_*` / Vulkan submission off `backboardd`'s display thread.
   - **`SWEET_DEADFILL` (`mode 2`)**: folds CoreAnimation's full-target opaque constant-color quad fills (`draw.PBGRAXm_A2Xhf`) into a fast render-pass clear or drops overwritten fills.
   - **Rebase `ios-redfin` bridge patches `0106`–`0108`, `0110`–`0111`, `0160`–`0162` onto Scion's `m2v/0001`–`0012`**: descriptor set memoization (`sweet_memo`), renderpass/framebuffer cache (`SweetKept`), `SWEET_SHADOW_SEED` surface-seed shadow-copy skip, `SWEET_M2V_COLOR_WRITES=plain` (`1/0` blend bypass), and `SWEET_M2V_SCRATCH` trim.
   - **PanVK Wall 3 (`cooblg-scion-kernel/docs/metal.md`)**: stop requesting `VK_IMAGE_USAGE_STORAGE_BIT` (`0x1f`) on read-only buffer-backed textures in `metal2vulkan`, allowing `panvk-host-memory.patch` to use 16-byte alignment instead of 64-byte alignment and eliminate the remaining 8–18 small `RGBA8`/`A8` shadow copies per frame.
   - **`backboardd` `supportsExtendedXR10Formats = NO` & `supportsRenderTargetRotation = NO`**: ensure `backboardd` avoids XR10 (`w30r`) and rotated target stalls while apps/SpringBoard retain XR10.
