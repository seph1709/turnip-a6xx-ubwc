# Turnip a6xx UBWC

Mesa Turnip (the open-source Vulkan driver for Adreno GPUs) for **Adreno 6xx**, packaged for
Switch emulators and other apps that load custom drivers (adrenotools zip: `meta.json` + `libvulkan_freedreno.so`).

## v2.1 (latest)

The same driver as v2, built for **Android 9 and later**. v1 and v2 needed Android 11: they used the C library's C11 thread
functions, so on Android 9 and 10 apps fell back to the system driver ([#1](../../issues/1)).

## v2

Everything from v1, plus:

- **Zero clears of compressed images clear only the compression flags** (`TU_ZERO_FC=0` turns it off).
- **Pipelines without a fragment shader drop unused vertex outputs** (`TU_DEPTHONLY_STRIP=0` turns it off): about 1 ms less GPU time per frame in shadow-heavy scenes.
- **Opt-in, per game** (environment lines):
  - `TU_SWAPCHAIN_UBWC=1`: compressed swapchain images (Qualcomm gralloc's private usage bit).
  - `TU_FBL_NOFLUSH=2`: in games whose draws sample the render target they draw into, one cache flush before each such draw
    instead of a flush per overlapping primitive. Large gains where it applies (13.8 to about 22.5 fps in one game on a 642L),
    but a few games show brief flashes with it, so it is off by default: turn it on for one game and watch the picture.

Tested on an Adreno 642L (Android 12). The full source is `turnip-a6xx-ubwc-v2.patch` (against Mesa main `fe24cba`). Not tested on Adreno 7xx.

## v1

Stock Turnip turns off UBWC (Adreno's framebuffer compression) on every image that a shader can also write as a storage image,
on a6xx. Some Switch games render their main scene into such an image, so it ran uncompressed. v1 keeps UBWC on for them:
about **+10-15% fps** in some Switch games on an Adreno 642L. `TU_UAV_UBWC=0` turns it off. The change alone is in
`mesa-turnip-a6xx-storage-ubwc-optin.patch`.

Download the zip from [Releases](../../releases), or pick **seph1709 Turnip UBWC** in Peanuts Optimized's driver list.

License: Mesa's (MIT), see `MESA-LICENSE.rst`.
