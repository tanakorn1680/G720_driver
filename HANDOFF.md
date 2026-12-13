# HANDOFF — PanVK G720 (Xiaomi 15T, MT6899, Android 16)

Last updated: 2026-12-13. Repo `tanakorn1680/G720_driver`, connector **A**, account **tanakorn1680**.

## User
Speaks Thai; answer in Thai, short. Do what is asked, smallest change. Do not guess (e.g. which driver a run used) and do not claim an improvement without his device results.

## State
- 12-13: `anbfd-run-16` built (`0fa52f8`) = 0002-0005 + NEW 0006 (`0006-panvk-kbase-gpu-wait-acquire-fence.patch`, GPU waits for the Android acquire fence; unrelated to the removed stats 0006). User benchmark 12-13 11:11, 1662x768 (driver presumed run16, not confirmed): avg 42.2 (47.5/38.5/38.3/41.8/44.7; min 5.2/14.5/24.3/26.4/12.6) vs run11 41.5: +0.7, one run, no clear gain from 0006. Fallback: `anbfd-run-14`. Off switch: `PANVK_KBASE_GPU_ACQUIRE_WAIT=false`.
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
- 12-13 10:17 pass 4 (1662x768, uploaded FrameTimes file, driver presumed run13 = 0005+0006, not confirmed): avg 43.2 fps, min 26.2, 98.6% >= 30, no frame > 50 ms (normal 37.3, run8 38.4, run10 38.1, run11 40.9 on pass 4). One pass only. The stats txt was never found even with all-files access; user is angry about repeated asks: do NOT ask him to re-test or collect logs again.
- 12-13 patch 0006 (stats timer) REMOVED from main: it gave no speedup and its stats file never appeared on his phone (even with all-files access). Do not re-add it and do not ask him to collect logs. Final driver = 0002+0003+0004+0005 (build after commit 'remove 0006'). Old notes: `kbase-stats:` line was logged every 5 s; the open lead is still the acquire wait in `panvk_queue_submit_ioctl_kbase()` (CPU block in vk_sync_wait_many), unmeasured; only touch it for a concrete reason, 1662x768 is mainly GPU bound.
- 12-13: patch 0005 (CQS waiters no longer queue on `kcpu.lock` behind a sleeping waiter; up to 20 ms stall by code reading, frequency and fps effect unmeasured). Device result 12-13 09:04 (assumed `anbfd-run-11`, 1662x768): avg 41.5 vs run10 38.2, all 5 passes higher (46.6/38.2/37.5/40.9/44.4); one run, not yet repeated. At 924x426 (09:11): 59.3, so 1662x768 is mainly GPU bound.
- 12-13: user asked for a real speedup. Next step: his GTA V run at the lowest resolution (or DXVK_HUD=gpuload) to tell CPU-bound from GPU-bound, before any porting.
- zenithblue v12 candidate: kbase incremental rendering (jm-v7-wip 0161 + 0174). Their gains are microbenchmarks; README reports FL fps within noise on v12. wonderkast02 has only docs commits since 2026-09.
- Unmeasured lead: `panvk_queue_submit_ioctl_kbase()` (`csf/panvk_vX_gpu_queue.c`) CPU-blocks in `vk_sync_wait_many` for non-internal waits such as the Android acquire sync_file. Time it first; change only if significant.
- Already checked: build uses -O3 + NDEBUG.
- LTO tried (run 9, `63e98ad`): Mesa `meson.build` rejects it ("random issues", needs `allow-broken-lto`). Reverted; do not force it.

Full crash analysis and CI history: this file at commit `defd526`.
