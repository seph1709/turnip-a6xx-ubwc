# Turnip a6xx UBWC

Mesa Turnip (the open-source Vulkan driver for Adreno GPUs) for **Adreno 6xx and 7xx**, packaged for
Switch emulators and other apps that load custom drivers (adrenotools zip: `meta.json` + `libvulkan_freedreno.so`).

**What's different:** stock Turnip turns off UBWC (Adreno's framebuffer compression) on every image that a
shader can also write as a storage image, on a6xx. Some Switch games render their main scene into such an
image, so it ran uncompressed. This build keeps UBWC on for them.

Measured on an Adreno 642L (Android 12): about **+10-15% fps** in some Switch games, with less GPU time per frame.

- Based on Mesa main `fe24cba` (27.0.0-devel, 2026-12-10), plus a fix so waiting on several fences sleeps instead of spinning.
- **Turn the change off** with the environment line `TU_UAV_UBWC=0` if a game shows broken pictures.
- Works on Android 12 (minApi 28).
- The change is in `mesa-turnip-a6xx-storage-ubwc-optin.patch` (this build defaults it on).

Download the zip from [Releases](../../releases), or pick **seph1709 Turnip UBWC** in Peanuts Optimized's driver list.

License: Mesa's (MIT), see `MESA-LICENSE.rst`.
