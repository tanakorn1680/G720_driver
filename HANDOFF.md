# HANDOFF — PanVK G720: GTA V crashes at swapchain creation (Xiaomi 15T)

Last updated: 2026-12-13. Read this file first; §0b is newer than everything below it.

## 0b. Update 2026-12-13: performance work
- Goal now: make the driver better (user asked to actually develop, in Thai).
- Builds #6/#7 succeeded (the CI failures described in §6/§9 are resolved). Previous session relayed user benchmarks: two drivers gave equal fps, 15-75 fps with VSync off, lows 9.3 / 7.2 in run 1. Which two drivers: not recorded.
- Added `patches/0003`: per-submit and per-dma-buf-BO `mesa_logi` -> `mesa_logd` (release default level is INFO; `logger_android` writes logcat + stderr). Expected gain small; **not measured**.
- Next candidate (unmeasured, riskier): `panvk_queue_submit_ioctl_kbase()` blocks the CPU in `vk_sync_wait_many` for imported sync_file (Android acquire) waits. Time it first; only if significant, move the wait to a KCPU fence-wait -> CQS signal that the GPU waits on.
- Checked, no action: build already uses -O3 with NDEBUG (`buildtype=release`, `b_ndebug=if-release`).
- Benchmarks (user, 1662x768, 60 Hz, VSync off, one run each). Passes 1-5 avg/min/max/%>=30.
  - 00:18 on 2026-12-13, average 38.5: 43.3/6.9/75.8/98, 35.7/25.9/62.0/99, 34.9/19.5/63.8/88, 38.4/21.3/68.6/90, 40.3/19.4/79.0/95. User says he downloaded and tested this build (in reply to the run8 link). Another note said the same report had also been pasted as the original driver; the separate 21:54 report below is what he gave as the normal driver.
  - Normal driver, 2026-12-12 21:54, average 38.4: 44.4/9.3/70.0/98, 35.7/16.6/58.0/98, 35.5/24.5/61.2/91, 37.3/20.9/75.1/92, 39.0/18.4/73.5/92.
  - Verdict: no measurable fps difference from patch 0003. Do not guess which driver a run used from GitHub download counts.
Repo: `tanakorn1680/G720_driver` · connector **A** · account **tanakorn1680** · user speaks **Thai** (reply in Thai).

## 0. TL;DR (ไทย)
- เกม GTA V ไม่ได้เด้งเพราะ GPU พัง แต่เพราะ `vkCreateSwapchainKHR` ล้มเหลว (`VK_ERROR_INVALID_EXTERNAL_HANDLE`, -1000072003) แล้วเกม abort เอง
- สาเหตุ (ยืนยันในโค้ดแล้ว): เส้นทาง swapchain ใช้ `anb->handle->data[0]` เป็น dma-buf fd เสมอ → `lseek(SEEK_END)` ล้มเหลว → `invalid dmabuf size`
- แพตช์แก้อยู่ที่ `patches/0002-...patch` — ตรวจว่า apply ได้ แต่ **ยังไม่ได้ build เต็ม และยังไม่ได้ทดสอบบนเครื่อง**
- CI build ยังพัง ที่ขั้น "Generate host tools" (หา SPIRV-Tools ไม่เจอ) → งานถัดไปคือแก้ขั้นนี้ ดู §6 และ §9

## 1. Goal
Ship a rebuilt `libvulkan_panfrost.so` (Mesa 26.3.0-devel PanVK, Kbase/CSF backend) that lets **GTA V (Fuzzy)** start on the user's phone.
- Game: `com.thegwchr.fuzzy` 1.73.0 (process `:game`), thread `GameMain`.
- Device: Xiaomi 25069PTEBG "goya" (Xiaomi 15T), MediaTek MT6899, Mali-G720, Android 16 (API 36), build `OS3.0.304.0.WOEMIDC`.
- Driver in use: `PanVK_G720-Mesa_26.3.0-devel_PanVK_G720_0.1.0-beta.2` (upstream `wonderkast02/panvk-g720-kbase-csf`, Beta 2), loaded by an adrenotools-style hook (`hook_impl`) that redirects `vulkan.mali.so` to `/data/user/0/com.thegwchr.fuzzy/files/drivers/<name>/libvulkan_panfrost.so`.

## 2. Evidence (crash report `GameCrash-20261212-184509.txt`, not stored in repo)
Two identical crashes (18:44:54 and 18:45:09 +0700), SIGTRAP (code 1, TRAP_BRKPT) in `GameMain`:
```
Abort message: Fatal Error: grcDevice: vkCreateSwapchainKHR(...) failed (VkResult -1000072003)
backtrace: libg161.so rage::CreateSwapchain()+1448
```
Log sequence just before the abort (2nd crash, `MESA` tags):
```
[P0A-V19-FULLPLANE] init how=BINDER_PASSTHROUGH mapper version=5
[P0A-V19-FULLPLANE] plane=0 fd_index=0 offset=0 stride=6656 total=5191680 samples=1664x768
[P0A-V19-FULLPLANE] fourcc=0x34324241 modifier=0x0800000000000072 alloc=5191680 ... accepted
vk_gralloc_to_drm_explicit_layout @ 189: VK_SUCCESS, info.modifier=0x800000000000072
E MESA: invalid dmabuf size
D vulkan: vkCreateImage w/ native buffer failed: 3294895293      (= -1000072003 as unsigned)
F GTAV: ... vkCreateSwapchainKHR ... failed (VkResult -1000072003)
```
Facts: -1000072003 = `VK_ERROR_INVALID_EXTERNAL_HANDLE`. Swapchain image 1664x768 (display is 2772x1280, game renders scaled). fourcc `AB24` (ABGR8888). Modifier is ARM AFBC (`0x08` vendor; flag decode from memory, **unverified**). 5191680 = body 6656*768 (5111808) + AFBC header 4992 blocks*16 (79872).
Noise, NOT related: `Access denied finding property "vendor.mesa.*"`, `Gralloc doesn't support lock_ycbcr`, `RegisterNatives failed shvTick` (game-side), HWUI/Miui logs.

## 3. Root cause
Call chain (all verified in upstream `g720-development` @ `ca163891`, file:line):
1. `src/vulkan/runtime/vk_android.c:201` `vk_android_import_anb_memory()`: `int dma_buf_fd = anb->handle->data[0];` (hard-coded).
2. same fn → `GetMemoryFdPropertiesKHR(fd)` → `src/panfrost/vulkan/panvk_device_memory.c:482` `pan_kmod_bo_import(fd)`.
3. `src/panfrost/lib/kmod/pan_kmod.c:201-206`: `size = lseek(fd,0,SEEK_END); if (size==0 || size==(size_t)-1) { mesa_loge("invalid dmabuf size"); fail }`.
4. → `VK_ERROR_INVALID_EXTERNAL_HANDLE` → `vk_android_import_anb` fails → `panvk_android_create_gralloc_image` fails → loader prints "vkCreateImage w/ native buffer failed" → swapchain fails.

The AHB paths already scan `handle->data[]` for a seekable fd (`panvk_android.c: get_valid_dma_buf_fd()`, `vk_android.c:1100-1112`); the ANB/swapchain path was never updated.
Confidence: chain = high (code-verified). "data[0] is not the pixel dma-buf on MT6899 gralloc" = **medium, inferred** (numFds / fd types never observed; the patch logs them).
Correction history: an early hypothesis (PanVK AFBC layout size > gralloc size) was **wrong for this error**; it may still show up as the *next* failure once the fd is right (compare `mem_reqs.size` vs dmabuf size 5191680).
Also note `u_gralloc_fallback.c:226-257` assumes plane0 → `raw->data[0]`; harmless for the ANB path (only layout is used) but same assumption.

## 4. Fix (written, unverified on device)
`patches/0002-vk-android-anb-select-seekable-dmabuf-fd.patch` (touches only `src/vulkan/runtime/vk_android.c`):
- new `vk_android_select_dma_buf_fd(handle)`: first fd with `lseek(SEEK_END) > 0`, falls back to `data[0]`; `mesa_logi` per candidate: `vk_android_select_dma_buf_fd: fd[i]=N numFds=K size=S`.
- `vk_android_import_anb_memory()` uses it instead of `data[0]`.
Verified: applies cleanly to upstream `ca163891` (`vk_android.c` blob `703648d`); helper compiled+run standalone with gcc. **Not** built inside Mesa, **not** run on the phone.
`0001-panvk-kbase-g720-register-count.patch` is already in upstream — do not re-apply.

## 5. Repo / branch state
| Where | What |
|---|---|
| `main` | small repo: docs, includes, `patches/`, the 2-file `mesa-snapshot/`, CI workflow, this file |
| `g720-development` | same + user's full upload of upstream tree in subfolder `panvk-g720-kbase-csf-g720-development/` (13465 files, ~370 MB, head `1013bb4`). **Pristine: patch 0002 NOT applied** (`vk_android.c:201` still original). Contains upstream author's `CLAUDE.md`, `setup.sh`, `compile.sh`, `push.sh` (local NDK 27.0.12077973 flow) |
| upstream | `wonderkast02/panvk-g720-kbase-csf` branches `main`, `ci`, `g720-development`, `android-candidate-beta-1.9.4`; pinned `ca163891e8d3367c4b65ecaf7dcb7452545f4172` |

Applying 0002 to the nested copy: `git apply --directory=panvk-g720-kbase-csf-g720-development patches/0002-*.patch` (untested) or edit the file directly.
Upstream layout facts worth knowing: `CLAUDE.md` in the nested tree explains the kbase backend (read before touching `kbase_kmod.c`); `docs/` here has `KBASE_CSF.md`, `STATUS.md`; project rule: **never turn `DRM_FORMAT_MOD_INVALID` into LINEAR by assumption**; no Vulkan-conformance claims; correctness before performance.

## 6. CI status — `.github/workflows/build-panvk.yml`
Triggers: `workflow_dispatch` (input `base_ref`, default pinned SHA) and push touching `patches/*.patch` or the workflow. It checks out *upstream* (`wonderkast02/...` @ `UPSTREAM_REF`) into `mesa/`, this repo into `driver/`, applies `driver/patches/[0-9][0-9][0-9][0-9]-*.patch` except `0001-*`, then replicates upstream `build.yml` (host tools → meson cross build with NDK, `-Dvulkan-drivers=panfrost -Dpanfrost-kmds=kbase,panthor`, release), sanity-greps the `.so` for the patch marker, uploads artifact `PanVK-G720-anbfd-<run>` (`libvulkan_panfrost.so` + `SHA256SUMS.txt`).
Run history (each ~6 min to fail):
| Run | Commit | Result / fix |
|---|---|---|
| #1 `48974759179` | `ab6d324` | "no patches found": my glob `00[2-9]*` never matched `0002-*` → fixed in `054ca00` |
| #2 `48974847628` | `054ca00` | patch step OK; `LLVMSPIRVLib` 20.1 vs required 22.1 (runner's default `llvm-config` is 22; Mesa needs SPIRV-LLVM-Translator == selected LLVM major.minor) → pinned `llvm-config-20` via `--native-file` + `LLVM_CONFIG` in `54d8cc7` |
| #3 `48975412199` | `54d8cc7` | LLVM pin worked; **now failing**: `meson.build:2098 Dependency "SPIRV-Tools" not found (pkg-config and cmake)`, needs `>= 2024.1` |

## 7. Test procedure (user side, after a green build)
1. Download artifact `.so`; put it into the Beta 2 driver zip replacing `libvulkan_panfrost.so` (keep `meta.json`; adjust name/version if the app lists it), import in the game's driver manager (or copy into `files/drivers/<name>/`).
2. Start GTA V, save the crash report / `logcat`. Grep: `vk_android_select_dma_buf_fd`, `invalid dmabuf size`, `vkCreateImage w/ native buffer`, `kbase:`.
Outcome → next step:
- all candidates `size<0`/0 or `numFds=1` with `size<0` → fd isn't a dma-buf: log `readlink /proc/self/fd/N`, `numInts`; consider using the mapper-imported handle's fds (`u_gralloc_fallback.c` `importBuffer`) instead of the raw handle.
- fd chosen but `No compatible mem type` / `KBASE_IOCTL_MEM_IMPORT failed` → study `kbase_kmod_import_dmabuf` (`kbase_kmod.c` ~1423: import flags, UMM import of MediaTek heap buffers, `bo_size = va_pages*4096`).
- passes the fd but fails on size/layout → compare PanVK AFBC layout (header+body alignment, modifier flags) with gralloc's explicit layout (`vk_gralloc_to_drm_explicit_layout`, `info.offsets/strides`).
- swapchain OK → next crash is a new problem; fresh analysis.

## 8. Working agreements / constraints
- Reply in Thai. User wants **minimal-scope changes**, expects exact execution of what was asked, **ask before changes beyond the request**, prefers collaborative design before implementation, and complete corrected code blocks (not partial diffs). For code fixes sent in chat: only changed files, zipped with repo-relative paths.
- Connector A quirks: `search_code` on the nested tree needs a narrow `path` (13k files; `max_files` up to 600); every `write_files` = one commit = one push (CI triggers only on `patches/*.patch` / workflow changes); avoid repo-wide operations on `g720-development` (370 MB).
- Claude sandbox: can reach `github.com`/`raw.githubusercontent.com`/pypi/npm; **cannot** fetch the Android NDK or apt.llvm.org → cannot build Mesa locally; gcc works for isolated checks. All real builds go through GitHub Actions.
- Do not claim the fix works until the user confirms on device.

## 9. Next actions (priority order)
1. **Fix CI "Generate host tools"**: add a diagnostics step (`lsb_release -a`, `apt-cache policy libspirv-tools-dev spirv-tools`, `pkg-config --modversion SPIRV-Tools`) then either install the dev package that ships `SPIRV-Tools.pc` (>= 2024.1) or build KhronosGroup/SPIRV-Tools from a pinned tag and export `PKG_CONFIG_PATH`. Consider pinning `runs-on: ubuntu-24.04`.
2. Expect further CI failures in the cross step: pin the NDK to the author's `27.0.12077973` (`sdkmanager "ndk;27.0.12077973"`; `android.toml` hardcodes `clang/18` lib path); author's `setup.sh` also symlinks `panfrost_compile`→`panfrost-compile` and creates `shims/librt.a` (upstream CI doesn't) — add if the build can't find them.
3. Get a green artifact → hand to user (§7).
4. Apply 0002 to the nested tree on `g720-development` and decide: build from this repo's copy (drop dependency on upstream, keep 370 MB) or delete the copy and keep the patch-on-upstream flow.
5. After device confirmation: report to upstream (`wonderkast02`, Beta 2 was validated on MC8; the 15T is a different variant) with the log.

## 10. Commit log (this work)
| Commit | Branch | What |
|---|---|---|
| `582a4fd` | main | add `patches/0002` |
| `ab6d324` | main | add build workflow |
| `054ca00` | main | fix patch glob |
| `54d8cc7` | main | pin LLVM 20 for host tools; `g720-development` created from here |
| `1013bb4` | g720-development | user's upload of the full upstream tree |
