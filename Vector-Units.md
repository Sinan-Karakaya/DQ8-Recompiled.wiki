# Vector Units

VU0 and VU1 are vector processors with paired instructions, delayed results and separate pipeline resources. Correct VU execution includes when a result becomes visible, not only its final numerical value.

DQ8Recomp keeps an interpreter and adds ahead-of-time compiled VU code. The generator reads locally supplied code images or execution profiles and emits C++ specializations. The host compiler builds these with the runtime; no executable memory is generated during play. Game microcode and captured profiles are not distributed with the project.

## Current compiled execution

The registry matches the VU unit and every instruction byte before selecting a native block or individual pair. Unknown or unsupported code falls back to the interpreter. Code uploads invalidate affected decoded/native cache entries.

Eligible ordinary regions retain VF lanes, VI values, ACC and immediate-I versions in local variables. A compile-time plan calculates hazards and result visibility, avoiding repeated instruction dispatch and pipeline bookkeeping. The region publishes the visible state and its still-pending pipeline tail on exit.

The accepted implementation supports ordinary regions up to 16 instruction pairs and selected straight conditional loops up to 32 pairs. Retained loops can carry delayed CLIP and visible/pending Q across iterations. Eligibility remains deliberately narrower than the full instruction set. Larger ordinary regions and general control-flow graphs are not part of the accepted implementation.

Guarded ARM64 arithmetic accelerates common inputs. Exceptional values and rounding boundaries keep exact fallback calculations. Unsupported runtime conditions also fall back; static compilation is not permission to approximate PS2 floating-point behavior.

## Correctness contract

Changes must preserve:

- VF/VI/ACC write latency, partial destination masks and cancellation of older pending writes.
- Immediate-I ordering within an instruction pair and CLIP/MAC/STATUS visibility, including sticky flags.
- Branch delay slots and the previous VI value required by branch forwarding rules.
- Visible versus pending Q, DIV resource stalls and D/I flags; reading Q does not imply waiting for it.
- Arbitrary cycle-budget exits, stop requests, code invalidation and resumption.
- Store ordering and GIF packet contents/timing around XGKICK and callbacks.
- Constant registers, floating-point normalization, rounding and exceptional arithmetic.

An incoming pending result may still be invisible when a compiled region begins. Likewise, a result from the last few instructions may need to remain pending after exit. Publishing either early can pass a whole-program comparison while failing a short resumed execution.

## Collecting local compilation inputs

After reaching a scene in an interpreter build, an execution profile can record
previously uncompiled four-pair entries:

```sh
mkdir -p build/vu-local
PS2_VU_AOT_PROFILE="$PWD/build/vu-local/field.vublocks" \
  ./build/game/src/runtime/dq8 ../Extracted_Usa/SLUS_212.07 \
  --iso=../DQ8_USA.iso --gs=sdlgpu
cmake -S . -B build/game \
  "-DPS2X_VU_AOT_IMAGES=$PWD/build/vu-local/field.vublocks"
cmake --build build/game --target dq8 dq8-vu-replay --parallel 2
```

Use a new profile filename for each recording and remove the recording variable
before timing. Profiles cover only executed code; reaching native coverage does
not eliminate all per-instruction work.

For differential inputs, set `PS2_VU_CAPTURE_DIR` to a fresh local directory.
`PS2_VU_CAPTURE_TRIGGER` can name a file created after reaching the desired scene.
Captures contain `.code`, `.data`, and `.state` files and require the current state
layout. The recorder only takes states with drained pipelines; it does not replace
authored tests of in-flight state.

The replay driver's `--emit-aot=path.vublocks` emits executed block entries from a
capture. Raw 4 KiB VU0 and 16 KiB VU1 code images are also accepted by the generator.
`PS2X_VU_AOT_IMAGES` is a semicolon-separated list of absolute input paths;
`PS2X_VU_AOT_PAIR_IMAGES` adds individual pairs, and `PS2X_VU_AOT_LOOP_IMAGES` scans
local code images for supported retained loops. Wider-profile selection and
coverage analysis are developer workflows, not an automatic game installer.
All three lists must be empty to disable generated VU code.

Generated code defaults to 32 shards with two concurrent runtime compilation jobs
under Ninja. `PS2X_VU_AOT_SHARDS` and `PS2X_VU_AOT_COMPILE_JOBS` control these limits.
Keep inputs, generated registries and capture output local and out of releases.

## Working on the implementation

The principal files are under `thirdparty/PS2Recomp/ps2xRuntime/src/lib/vu/`:

| Files | Purpose |
| --- | --- |
| `ps2_vu1_core.cpp`, `ps2_vu1_cache.cpp` | Execution, decode, pipeline retirement and code identity |
| `ps2_vu1_upper*`, `ps2_vu1_lower*` | Arithmetic and lower-instruction semantics |
| `ps2_vu1_region*` | Static scheduling, local values and region publication |
| `ps2_vu1_loop*` | Retained-loop planning and execution |
| `ps2_vu1_exec.inl` | Compiled execution selection and fallback |

The generator is `thirdparty/PS2Recomp/tools/compile_vu_blocks.py`. Authored tests live in the submodule's `ps2xTest/`; the parent project's replay driver is `tools/runtime/vu_replay.cpp`.

Start with a small authored program that proves the intended optimization is actually entered. Test partial budgets and subsequent raw execution, not just final results. Include a negative control that deliberately breaks the semantic rule and must fail. Then run captured differential replays and measure accepted coverage on the real workload.

`PS2_VU_EXECUTION=interpreter` selects the interpreter for diagnosis. The replay verifier additionally uses an independent raw-byte reference path. Agreement with that reference protects against regressions; it is not by itself proof of agreement with original hardware.

Exact byte matching and fallback preserve a path for modified microprograms: changed code cannot silently reuse an incompatible specialization. A faster modified program may require rebuilding its local AOT profile. This is infrastructure for future modding, not a released modding interface.

See [[Testing]] for replay commands and measurement requirements.
