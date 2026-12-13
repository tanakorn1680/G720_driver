# HANDOFF — PanVK G720 (Xiaomi 15T, MT6899, Android 16)

Last updated: 2026-12-13. Repo `tanakorn1680/G720_driver`, connector **A**, account **tanakorn1680**.

## STANDING TASK — READ FIRST (from the user, final)
เป้าหมายชัดเจนแล้ว ไม่ต้องถามซ้ำ: optimize ไดรเวอร์นี้ขั้นสุด ใช้ทุกเทคนิคขั้นสูง ศึกษาจาก repo คนอื่นและจากอินเทอร์เน็ตทุกที่ (ไม่จำกัดแค่ repo นี้หรือ zenithblue) แล้วพลิกแพลงประยุกต์ใช้ ให้ประสิทธิภาพและเสถียรที่สุดเท่าที่เป็นไปได้
- Goal is final and already stated. Do NOT ask him to restate it, do NOT ask clarifying questions about it, do NOT answer with a 'nothing left to change' summary or re-report what this file already says. Start working: search the wider internet (Mesa MRs/release notes, Collabora blog, other Mali/PanVK Android driver repos, Winlator/emulator driver projects, Arm docs), pick techniques that apply to G720 (v12, kbase CSF) and GPU-bound 1662x768, port them as patches/NNNN-*.patch, verify with `git apply --check`, push to main so CI builds.
- He only sends benchmarks when a new build exists; he is not there to direct each step.
- Keep the rules below: correctness before performance, no claims of speedup without his device numbers, no asking him for logs or retests, Thai and short in replies.
- He gets very angry at: repeated questions, going back over the same repo, stopping to report instead of working.

## User
Speaks Thai; answer in Thai, short. Do what is asked, smallest change. Do not claim an improvement without his device results. Every benchmark he posts is for the driver build he says (or the latest build): treat run numbers as confirmed, never write 'presumed/assumed/not confirmed', never ask him to confirm. He gets angry about this; if a run were wrong he would say so himself.

## State
- 12-13 (night) code review on `g720-development`, do NOT redo: (a) FPK is already enabled for v12 in `csf/panvk_vX_cmd_draw.c` (~2884, conditions same as upstream); (b) the clean+invalidate L2/LSC flush before every CALL in `kbase_subqueue_emit_job()` (`panvk_vX_gpu_queue.c` ~629) is the same 0x233 flush the panthor kernel does per job, so it is not a defect and must not be removed blind; (c) end-of-render-pass FLUSH_CACHES only runs when an occlusion-query chain exists; (d) the old `pan_desc.c` already contains full CRC/ETE code (`pan_get_crc_info`, `pan_crc_enable_zeroed`, `pan_crc_clear_color`) but panvk only uses the new `pan_fb.c` path (CRC = `TODO`), so 0011 would be new code in `pan_fb.c` + image layout + meta invalidation, checkable only by CI compile and his device. Expected gain for GTA V (full 3D redraw each frame, DXVK back buffer cleared each frame) is small. 0011 NOT started.
- 12-13 (late) FB CRC/ETE: the earlier note here saying it was dropped because CRC cannot apply to AFBC was WRONG (`pan_fb_color_attachment_should_crc()` in `pan_desc.c` allows non-sparse AFBC whose superblock fits the tile). Facts: panvk never sets `props.crc` (layout support exists in `pan_layout.c`), `pan_fb.c` has only `TODO CRC`, all non-FB image writers go through `panvk_vX_cmd_meta.c` (copy to image, copy image, blit, resolve, clear colour, CopyMemoryToImageIndirect). Plan: patch 0011, env `PANVK_FB_CRC=1` (default off), record-time `valid` state per image (one-time-submit cmdbufs only), invalidate in the meta paths, force clean tile writes when invalid. Also checked, nothing to change: tilebuffer size for G720 is already 64 KB colour / 32 KB Z (`pan_model.c`); AFBC already on for v9+ incl. mutable formats; `allow_hsr_prepass` is v13+ only. CORRECTION 12-13 night: `PANVK_KBASE_DVFS` does NOT exist in our tree (grep on g720-development: 0 matches) and was not found in zenithblue patches/csf-v11 either; do not tell the user to set it.
- 12-13 research (internet, other repos) — do NOT redo: the only GPU-side lever found for G720 (v12) is FB CRC (Transaction Elimination) + ETE (Empty Tile Elimination). Mesa 26.3.0 final (2026-11-09) enables it on v10-v14; our base `ca163891` does not (comment in `panvk_vX_cmd_frame_shaders.c`: 'Until we decide to support FB CRC'). It is NOT a standalone patch: upstream series touches `pan_fb` lib (`pan_fb_get_crc_rt_info`, per-RT `crc_header_addr`), image CRC header + invalidation hooks (`cmd_invalidate_crc`), `panvk_vX_cmd_draw.c` (`patch_crc_init` at execution time), and the tiler-OOM handler in `panvk_vX_exception_handler.c` (bumps `crc_init` on incremental rendering). Reference implementation: `JimVulkan/mali-panvk` (full Mesa 27.0.0-devel tree @ 58f2c55, kbase, tested on Immortalis-G720 MC12). Porting it blind onto our base = high risk (GPU hang/stale tiles), no local compile. Kraid compiler (default in Mesa 27) = Collabora says app fps ~same/few % better, needs Rust: skipped. Mesa mirror `mesa3d/mesa` is not reachable from connector A or bash.
- Our patches vs JimVulkan's Mesa 27 tree (`git apply --check`): only 0008 applies; 0001-0007, 0009, 0010 fail (different kbase backend). That tree has no equivalent of our heap-renewal/CQS/acquire-wait patches. Realistic upgrade path = rebase onto a Mesa 27 tree, not cherry-pick.
- DONE, do NOT repeat: JimVulkan `mali-panvk-27.0.0-devel-r10` (58f2c55) on device 12-13 13:33, 1662x768: 19.6 fps (min 1.2, max 74.5) vs run17 41.8. Crash log 15:00:44 with the same driver: Android low-memory kill about 44 s after start (RSS 7246 MB, device RAM 11366 MB); no Mesa/Vulkan error in the log, cause of the memory use unknown. Rebase onto that tree is DROPPED. This does not measure CRC/ETE alone.
- 12-13 (later): user asked to continue and make the driver as efficient and stable as possible, studying other repos. Commit `8136e13` = patches 0007-0010, CI run #17 (release `anbfd-run-17`, benchmarked 12-13 12:27, see below; fallback `anbfd-run-14`/`16`). All were checked with `git apply` on pristine upstream + 0002-0006 (no compile possible locally). Sources: zenithblue csf-v11 171, 170, 192, 056, 222(log only).
  - 0007 (171): Android property lookups cached per name (a miss = 3 lookups, about 1 ms with denied-access logs). Per submit the driver read `PANVK_KBASE_GPU_INTERNAL_WAITS` through this path.
  - 0008 (170): Mesa shader disk cache ON by default on Android (stock turns it off). Inert without a writable `MESA_SHADER_CACHE_DIR`/`XDG_CACHE_HOME`/`$HOME/.cache`; `MESA_SHADER_CACHE_DISABLE=true` turns it off. Cache is keyed by driver BuildID.
  - 0009 (192): `CS_TILER_HEAP_TERM` of retired heaps runs on the `panvk_heap` worker instead of the submit thread (zenithblue measured 1.5 ms p50 / 23 ms max). `PANVK_KBASE_ASYNC_HEAP_TERM=0` = old inline behaviour. Applies on top of our 0004.
  - 0010: `PANVK_KBASE_GPU_INTERNAL_WAITS` read once; memory-budget query cached 100 ms (056); `kbase_queue_wait_current` info log -> debug.
  - Reviewed, no change needed: 0005 (waiter_active released on every path via `out:`; caller loop is time-based so the 0.5 ms nap cannot trip the watchdog).
  - Skipped on purpose: 058 (drops texture-cache invalidate for storage texel buffers too, correctness risk), 224 (smaller heaps = more OOM growth events), 186 (MTK SLC layout, G1-Ultra only), RA/NIR compile patches (152-164, 163: compile time, large).
  - DVFS: no driver knob exists (see correction above). zenithblue CHANGELOG only notes that synchronous kbase submission leaves the GPU idle between jobs so the MTK governor stays at low clocks. Queue group priority is already HIGH (`kbase_kmod.c`, priority = 0).
- 12-13 12:27 benchmark, 1662x768 (driver run17 = 0002-0010): avg 41.8 (47.3/38.0/37.7/41.0/44.7; min 9.1/22.9/21.9/9.6/24.7). Run16 42.2, run11 41.5, normal 38.4: no measurable difference vs run16 (one run, within noise; mins are noisy, pass 4 min 9.6 vs 26.4 in run16). Expected: 0007-0010 are CPU-side and the game is GPU bound here. No change made; do not tune further on CPU-side without a concrete symptom.
- 12-13: `anbfd-run-16` built (`0fa52f8`) = 0002-0005 + NEW 0006 (`0006-panvk-kbase-gpu-wait-acquire-fence.patch`, GPU waits for the Android acquire fence; unrelated to the removed stats 0006). User benchmark 12-13 11:11, 1662x768 (driver run16, confirmed): avg 42.2 (47.5/38.5/38.3/41.8/44.7; min 5.2/14.5/24.3/26.4/12.6) vs run11 41.5: +0.7, one run, no clear gain from 0006. Fallback: `anbfd-run-14`. Off switch: `PANVK_KBASE_GPU_ACQUIRE_WAIT=false`.
- `main` @ patches 0002 + 0003 is built: release `anbfd-run-8` (zip = importable driver). User downloaded, tested, and ran the full benchmark.
- 0002: ANB swapchain picks a seekable dma-buf fd (fixes GTA V `vkCreateSwapchainKHR` -1000072003). 0003: two hot-path info logs -> debug. 0001 is already upstream.
- **Performance: no measurable difference vs the normal driver.** Exact name/version of the "normal driver" is not recorded.
- **`anbfd-run-10` tested by the user: no measurable fps difference vs run8 (table below). User saw no freezes, crashes or artifacts. Open: keep or delete 0004; memory growth not measured.** (patch 0004: tiler heap renewal without CPU graphics drain; ported from `zenithblue-oss/panvk-kbase-android` csf-v11 102/104/107). If bad, delete 0004 (run8 is the fallback).
- Other leads in that repo if asked: 192/224/0103 heap follow-ups. Their 0117/0118 (Android present) do not apply: our tree has no `panvk_android_swapchain`.
- Do not change code speculatively; act on a concrete symptom or an explicit request.

## Benchmarks (1662x768, 60 Hz, VSync off, one run each; avg/min/%>=30)
| Pass | Normal, 12-12 21:54 (avg 38.4) | Run8, 12-13 00:18 (avg 38.5) | Run10 (avg 38.2) |
|---|---|---|---|
| 1 | 44.4/9.3/98 | 43.3/6.9/98 | 42.3/9.3/97 |
| 2 | 35.7/16.6/98 | 35.7/25.9/99 | 35.2/21.2/98 |
| 3 | 35.5/24.5/91 | 34.9/19.5/88 | 35.2/23.3/88 |
| 4 | 37.3/20.9/92 | 38.4/21.3/90 | 38.1/22.9/90 |
| 5 | 39.0/18.4/92 | 40.3/19.4/95 | 40.3/18.3/95 |

## How to work
- Add `patches/NNNN-*.patch` (paths relative to upstream root) on `main`. Push triggers `.github/workflows/build-panvk.yml` (about 6+ min), which applies them to `wonderkast02/panvk-g720-kbase-csf` @ `ca163891` and publishes a prerelease.
- Read source on branch `g720-development`, folder `panvk-g720-kbase-csf-g720-development/` (unpatched upstream copy; keep it that way). Narrow `path` when searching. Read its `CLAUDE.md` before touching `kbase_kmod.c`.
- Project rules: correctness before performance; never assume `DRM_FORMAT_MOD_INVALID` is LINEAR.
- No local Mesa build (no NDK); CI only.

## Only if performance is reopened
- 12-13 10:17 pass 4 (1662x768, uploaded FrameTimes file, driver run13 = 0005+0006): avg 43.2 fps, min 26.2, 98.6% >= 30, no frame > 50 ms (normal 37.3, run8 38.4, run10 38.1, run11 40.9 on pass 4). One pass only. The stats txt was never found even with all-files access; user is angry about repeated asks: do NOT ask him to re-test or collect logs again.
- 12-13 patch 0006 (stats timer) REMOVED from main: it gave no speedup and its stats file never appeared on his phone (even with all-files access). Do not re-add it and do not ask him to collect logs. Final driver = 0002+0003+0004+0005 (build after commit 'remove 0006'). Old notes: `kbase-stats:` line was logged every 5 s; the open lead is still the acquire wait in `panvk_queue_submit_ioctl_kbase()` (CPU block in vk_sync_wait_many), unmeasured; only touch it for a concrete reason, 1662x768 is mainly GPU bound.
- 12-13: patch 0005 (CQS waiters no longer queue on `kcpu.lock` behind a sleeping waiter; up to 20 ms stall by code reading, frequency and fps effect unmeasured). Device result 12-13 09:04 (run11, 1662x768): avg 41.5 vs run10 38.2, all 5 passes higher (46.6/38.2/37.5/40.9/44.4); one run, not yet repeated. At 924x426 (09:11): 59.3, so 1662x768 is mainly GPU bound.
- 12-13: user asked for a real speedup. Next step: his GTA V run at the lowest resolution (or DXVK_HUD=gpuload) to tell CPU-bound from GPU-bound, before any porting.
- zenithblue v12 candidate: kbase incremental rendering (jm-v7-wip 0161 + 0174). Their gains are microbenchmarks; README reports FL fps within noise on v12. wonderkast02 has only docs commits since 2026-09.
- Unmeasured lead: `panvk_queue_submit_ioctl_kbase()` (`csf/panvk_vX_gpu_queue.c`) CPU-blocks in `vk_sync_wait_many` for non-internal waits such as the Android acquire sync_file. Time it first; change only if significant.
- Already checked: build uses -O3 + NDEBUG.
- LTO tried (run 9, `63e98ad`): Mesa `meson.build` rejects it ("random issues", needs `allow-broken-lto`). Reverted; do not force it.

Full crash analysis and CI history: this file at commit `defd526`.
