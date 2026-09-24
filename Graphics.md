# Graphics

The SDL3 GPU backend renders through the host graphics pipeline. Render targets are GPU textures, while the GS's swizzled local memory remains their backing store. This permits resolution scaling. The software GS backend remains available as a diagnostic reference.

The shared GS frontend decodes GIF packets and tracks drawing state. Backends consume that state through `GSRasterBackend`; selecting `--gs=sdlgpu` or `--gs=sw` changes the backend, not the game's command stream.

## Where to work

| Location | Responsibility |
| --- | --- |
| `src/gfx/backends/sdlgpu/sdlgpu_device.*` | Device, shaders and pipeline state |
| `sdlgpu_targets.*` in the same directory | Render targets, page ownership, upload and resolve |
| `sdlgpu_textures.*` | Texture cache, palettes and format expansion |
| `sdlgpu_backend.*`, `sdlgpu_display.cpp` | Draw batching, display composition and presentation |
| `src/gfx/gs/` | GS local-memory addressing and transfers |
| `tools/gsdump/` | Standalone renderer tests and replay tools |

Shader sources are built with the renderer. macOS translates them to Metal; Apple Silicon has a framebuffer-fetch path for GS blending and related pixel operations.

## Ownership and ordering

Draws can make a GPU texture newer than its local-memory backing. Host writes can make local memory newer than a cached texture. A resolve copies GPU results back; a refresh uploads current local-memory data.

Every observation must see preceding draws. Flush queued batches before a transfer or CPU read that depends on them. Invalidate overlapping texture views after writes. GS buffers can alias by physical page even when their base, pitch or pixel format differs, so an address-only texture key is insufficient.

Compatible targets can transfer page ownership or copy feedback directly on the GPU. Unsupported, partial or ambiguous cases retain the resolve path. Never replace a required resolve with stale CPU VRAM merely to remove a readback.

A draw that samples its own colour target reads a snapshot, copied inside the same command buffer just before the batch that needs it. Snapshot textures cycle, so earlier batches keep the copy they sampled, and a draw whose sampled texels miss everything drawn since the last snapshot shares it; the strips of a blur or channel-shuffle pass mostly do. A draw sampling another live target needs no flush when that target owes nothing to local memory, because the draws into it are already ahead in the same submission.

8-bit indexed textures whose pages one native CT32 target holds are built on the GPU from that target, with the palette from local memory, instead of reading the target back. Other indexed textures over GPU-owned pages still resolve first.

The ordered GS worker owns queued backend operations. Presentation tickets lease immutable snapshots, including their dimensions and GPU fences. Target reuse, reset or later draws must not alter a retained ticket. Window display and guest-frame production remain separate; the tickets do not add interpolation or a configurable presentation clock.

## Accuracy limits

Hardware output is evaluated with focused pixel tests, image differences and visual inspection. It is not universally bit-identical to the software backend, and the software backend itself is not a complete hardware oracle.

GS alpha factors use a divisor of 128 and may exceed one. The Apple Silicon framebuffer-fetch path handles cases that fixed-function blending approximates, including destination alpha, per-bit framebuffer masks and color wrapping. Results on another backend must be checked independently.

Known incomplete areas include alpha-test failure modes other than KEEP, depth/local-memory aliasing, preservation of depth during target growth, and some texture/filtering precision and format reinterpretations. A scene with zero approximation counters does not prove complete rendering accuracy.

## Debugging a visual defect

1. Reproduce the same save, camera and input route; preserve the save before testing.
2. Decide whether geometry/GIF data is already wrong or the backend draws correct input incorrectly.
3. Use a local GS dump or ordered backend trace to replay the exact workload with software and SDL GPU backends.
4. Add a small authored raster/transfer regression for the operation at fault.
5. Recheck the live field route after the isolated fix.

Useful optional diagnostics include `DQ8_GFX_TRACE_TARGETS`, `DQ8_GFX_TRACE_BATCHES` and `DQ8_GFX_DUMP_TEXTURES`. `DQ8_GFX_DISABLE_FRAMEBUFFER_FETCH=1` selects the older Apple Silicon blend path for comparison; it is not visually equivalent for every GS operation. `DQ8_GFX_NATIVE_CAPTURE` captures an actual immutable GPU presentation when its trigger file is requested. `DQ8_GFX_CHECK_GPU_TEXTURES=1` also builds every GPU-built 8-bit texture the old way and prints how many texels differ; it stalls on each one. Keep captures, checks and tracing outside steady-state FPS measurements.

See [[Testing]] for the standalone graphics build. [[Project Status]] records the current gameplay limits.
