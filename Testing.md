# Testing

Use the smallest test that exercises a change, then validate its effects in the game. Unit tests, differential replays, renderer comparisons and live gameplay answer different questions; none substitutes for all the others.

Commands below run from the repository root. Build prerequisites and full runtime configuration are covered in [[Building]]. Captures and extracted game data are user-supplied local inputs.

## Continuous integration

The [CI workflow](https://github.com/Sinan-Karakaya/DQ8-Recompiled/actions/workflows/build.yml) runs automatically on pushes to `main` and pull requests, including drafts, and can also be started manually. It uses only project source and authored fixtures, without a game dump.

Source checks cover distribution, Python tooling, oracle comparison, and VU code generation. For the public repository, builds run on Linux x86-64, Linux ARM64, and macOS ARM64. Independent runtime and graphics jobs compile the recompiler, runtime with FFmpeg, launcher stub, SDL GPU renderer and shaders, then run their respective suites. The VU build uses all committed authored `.vublocks` fixtures and requires the compiled region, loop, and branch paths to execute during differential checks.

Linux graphics tests use Mesa's software Vulkan device; macOS uses Metal when available. Device-dependent skips appear in the logs and job summary. A skipped test does not validate rendering, and software Vulkan tests do not establish hardware-driver compatibility or playable field FPS. Full game builds, game-derived replays, and live visual checks remain local.

Standard GitHub-hosted runners are [free for public repositories](https://docs.github.com/en/billing/concepts/product-billing/github-actions). While the repository is private, the full matrix is disabled and only the lightweight Linux launcher and CPU graphics checks run alongside tooling checks. Making it public triggers the expanded workflow automatically. Source checks have a 10-minute timeout, runtime builds have a 45-minute timeout, graphics builds have a 30-minute timeout, and newer runs cancel superseded runs for the same branch or PR. There are no schedules, artifact uploads, or build caches; private runs still count toward the owner's monthly allowance.

## Source and tooling checks

```sh
python3 tools/check_source_distribution.py
python3 -m unittest discover -s tools/tests -v
python3 -m unittest discover -s tools/mvi -p 'test_*.py' -v
```

These checks use synthetic inputs and need no game dump. The distribution guard checks tracked filenames and common credential signatures in the current checkout; it does not inspect Git history or submodule contents, or determine licensing rights.

## Graphics without a full game build

```sh
cmake -S tools/gsdump -B build/gsdump -G Ninja
cmake --build build/gsdump
ctest --test-dir build/gsdump --output-on-failure
```

This standalone project does not require the recompiled game corpus. SDL GPU tests require an available GPU device and can be skipped when one is unavailable. Check the test report: a skipped GPU test is not a successful hardware-renderer validation. The test configuration handles the supported offscreen setting; do not force it on macOS.

The `gs-backend-regression` target compares hardware and software output using local dumps. `gs-replay-regression` compares with local reference images. Configure `DQ8_GSDUMP_DIR` for your capture directory. These targets can skip when data is missing; confirm that the expected images were actually compared.

## Runtime suites

In a configured full runtime build, here called `build/native`:

```sh
cmake --build build/native --target dq8-vu-tests dq8-vu-math-tests \
  dq8-memory-tests dq8-kernel-tests
ctest --test-dir build/native/tools/runtime \
  -R '^(vu|vu-math|memory|kernel)$' --output-on-failure
```

Additional targets cover guest pacing, render cadence, fibers and VU bounds. Build and run the relevant suite when changing those interfaces. Authored tests should prove that an optimized path is entered, not merely that its fallback still works.

## VU differential replay

Build `dq8-vu-replay` in the full runtime configuration. For a local capture prefix:

```sh
build/native/tools/runtime/dq8-vu-replay path/to/capture 1 --verify
```

The verifier compares state, VU data memory and emitted GIF packets against an independent raw-byte interpreter across resumed cycle budgets. It also exercises code modification. A single normal replay's successful exit only establishes its own repeatability; it does not compare two binaries.

Preserve a baseline executable before changing code, then compare signatures and paired timing:

```sh
python3 tools/runtime/compare_vu_replays.py \
  path/to/baseline-replay path/to/candidate-replay path/to/captures \
  --repetitions 1000 --rounds 3
```

The comparator alternates binary order, checks signatures and reports per-capture medians. These replays do not establish original-hardware equivalence or full gameplay coverage. Add authored tests for delayed flags, raw tail execution, branch forwarding, exceptional arithmetic and every code-cache invalidation offset affected by a change.

A meaningful negative control deliberately removes the new safety rule and must produce the expected state or image mismatch. A test that only checks a coverage counter is useful, but insufficient as the sole negative control.

## Trace comparison

`tools/oracle/logdiff.py` reports the first divergence between reference and candidate logs. Category filtering permits focused file/thread/audio comparisons, and normalization suppresses selected volatile values. Its self-test needs no game data:

```sh
python3 tools/oracle/logdiff.py --self-test
```

Ensure a reference actually contains the guest events being tested. An empty log, disabled patch or filtered-out category cannot prove equivalent execution. A fully automated end-to-end reference trace and RAM comparison pipeline is not currently established.

## Performance and visual acceptance

Preserve the source revision, binary identity, input set and configuration. Stop competing builds, replays and sampling during timing. Alternate baseline/candidate runs and separate profiler collection from sustained FPS windows.

Measure the same field scene and camera, with real movement and menu interaction checked separately. Count completed game renders as well as host presentations: presenting the same image repeatedly is not faster gameplay. Report scene, duration and counters, and distinguish VU-only or GS-only timing from whole-game FPS.

For graphics changes, compare actual images and inspect the live route. For timing changes, preserve guest clocks and input/audio ordering. Protect saves during repeated tests. Share reproduction instructions and authored fixtures publicly; keep copyrighted capture contents local.
