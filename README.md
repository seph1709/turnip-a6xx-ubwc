# Turnip a6xx UBWC

Mesa Turnip (the open-source Vulkan driver for Adreno GPUs) for **Adreno 6xx**, packaged for
Switch emulators and other apps that load custom drivers (adrenotools zip: `meta.json` + `libvulkan_freedreno.so`).

## v3 (latest)

Everything in v2, plus two changes that cut GPU and CPU time without changing the picture:

- **Early depth rejection (LRZ) is kept across render passes** (`TU_LRZ_KEEP=0` turns it off). In system-memory rendering, stock Turnip turns LRZ
  off for every later pass once a pass loses its depth-direction state; v3 counts direction writes correctly and, where the LRZ buffer can be
  reset cheaply, starts the next pass with an empty LRZ instead of none. About 1.3 ms less GPU time per frame in one game on a 642L.
- **Binds that repeat the bound state are skipped** (`TU_SAMESTATE=0` turns it off): the same descriptor sets, vertex buffers or push constant
  bytes no longer rebuild the next draw's state groups.

Tested on an Adreno 642L (Android 12): no picture changes seen in the games tested. Not tested on Adreno 7xx or 8xx.
Source: `turnip-a6xx-ubwc-v3.patch` (against Mesa main `fe24cba`).

## v2

For **Android 9 and later** (v1 needed Android 11: it used the C library's C11 thread functions, [#1](../../issues/1)). Everything from v1, plus:

- **Zero clears of compressed images clear only the compression flags** (`TU_ZERO_FC=0` turns it off).
- **Pipelines without a fragment shader drop unused vertex outputs** (`TU_DEPTHONLY_STRIP=0` turns it off): about 1 ms less GPU time per frame in shadow-heavy scenes.
- **Opt-in, per game** (environment lines):
  - `TU_SWAPCHAIN_UBWC=1`: compressed swapchain images (Qualcomm gralloc's private usage bit).
  - `TU_FBL_NOFLUSH=2`: in games whose draws sample the render target they draw into, one cache flush before each such draw
    instead of a flush per overlapping primitive. Large gains where it applies (13.8 to about 22.5 fps in one game on a 642L),
    but a few games show brief flashes with it, so it is off by default: turn it on for one game and watch the picture.

Source: `turnip-a6xx-ubwc-v2.patch` (against Mesa main `fe24cba`).

## v1

Stock Turnip turns off UBWC (Adreno's framebuffer compression) on every image that a shader can also write as a storage image,
on a6xx. Some Switch games render their main scene into such an image, so it ran uncompressed. v1 keeps UBWC on for them:
about **+10-15% fps** in some Switch games on an Adreno 642L. `TU_UAV_UBWC=0` turns it off. The change alone is in
`mesa-turnip-a6xx-storage-ubwc-optin.patch`.

Download the zip from [Releases](../../releases), or pick **seph1709 Turnip UBWC** in Peanuts Optimized's driver list.

License: Mesa's (MIT), see `MESA-LICENSE.rst`.
