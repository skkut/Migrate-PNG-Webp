# PNG to WebP Migration Tool - v1.2

This release makes conversion much faster on large images and adds proper support for high-resolution ComfyUI upscales.

## Highlights

- **Much faster WebP encoding**: Uses libwebp's fast encoder method (`method=0`) instead of Pillow's default (`method=4`) — about 15× faster on 64 MP images (~2 s instead of ~30 s), with files only a few percent larger at the same quality.
- **Automatic fallback for very large images**: At roughly 140 MP and above (e.g. a 48 MP image upscaled 2× to 12032×15872), libwebp's fast method can overflow VP8's 512 KB first-partition limit (`ValueError: encoding error 6`). The converter now retries with `method=2` and then `method=4`, removing any partial/empty output file if encoding fails.
- **High-resolution support**: Pillow's default decompression-bomb limit blocked opening PNGs above ~179 MP (including 2× upscales of 48 MP images). That limit is lifted, and images are now checked against WebP's maximum of 16383 pixels per side before any pixel data is decoded, keeping memory bounded. Oversized images are skipped with a clear error message instead of failing mid-encode.
- **Empty-file cleanup**: Failed encodes no longer leave empty or partial `.webp` files behind, including in `--dry-run` mode.
- **Documentation**: The README now documents fast encoding, large-image fallback, WebP's 16383 px per-side limit, and memory guidance for parallel workers.

## Standalone Platform Binaries

Standalone executables that run **without requiring a Python installation** are packaged inside platform-specific archives:

- **Windows**: `png2webp-windows.zip` (contains `png2webp.exe`)
- **Linux**: `png2webp-linux.tar.gz` (contains `png2webp`)
- **macOS**: `png2webp-macos.tar.gz` (contains `png2webp`)

## Compatibility

No CLI changes — all existing commands, options, metadata handling, timestamp preservation and dry-run behavior work as before.
