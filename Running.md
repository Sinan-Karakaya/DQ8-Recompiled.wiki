# Running

Build from your own NTSC-U disc dump as described in [[Building]]. From the
repository root:

```sh
./build/game/src/runtime/dq8 ../Extracted_Usa/SLUS_212.07 \
  --iso=../DQ8_USA.iso --gs=sdlgpu
```

Supply both the extracted ELF and ISO. The runtime needs sector reads from the
disc, not just the executable. Run `dq8 --help` for launch options. Use
`--gs=sw` for the software reference renderer and `--scale=N` to change SDL GPU
internal resolution. Higher resolution does not change game logic timing.

Sound comes from the game's own IOP drivers, loaded from the disc, and plays on
the default audio device. `--mute` silences it without stopping the drivers: the
game waits on them, so they keep running either way.

The macOS app wrapper logs to its build directory's `logs/dq8.log`. A direct
launch prints diagnostics to the terminal. Run only one instance against a save
directory at a time, and back up your existing memory-card data before testing.
The default memory-card root is `mc0` beside the supplied ELF, for example
`../Extracted_Usa/mc0`. Saves are directory-backed; the runtime does not import
PCSX2 memory-card images automatically.

## Keyboard controls

| PS2 control | Keyboard |
| --- | --- |
| D-pad | Arrow keys |
| Left stick | W, A, S, D |
| Right stick | I, J, K, L |
| Cross | X or Space |
| Circle | C or Escape |
| Triangle | V or keypad 1 |
| Square | Z or keypad 0 |
| L1 / R1 | Q / E |
| L2 / R2 | Left Shift / Right Shift |
| L3 / R3 | R / F |
| Start / Select | Return / Tab |

In field gameplay, Circle opens the menu, Cross confirms, and Triangle cancels.
Arrow keys walk; the left stick provides analog movement.

The SDL GPU renderer accepts SDL-supported gamepads and hotplug. Face buttons
map by position: south/east/west/north to Cross/Circle/Square/Triangle. Both
sticks, D-pad, shoulders, triggers, stick clicks, Start, and Back are mapped.
Keyboard directions override the corresponding controller axis while held.
Input is cleared when the window loses focus. Rumble is not implemented.

## Troubleshooting

- **The executable only prints a stub message:** regenerate the game code and
  configure with `DQ8_LINK_GENERATED=ON` and `DQ8_LINK_OVERLAYS=ON`.
- **SDL GPU is unavailable:** check that SDL3 was found at configure time and
  that the graphics driver supports an SDL GPU backend.
- **Movies are skipped:** check the FFmpeg detection message when configuring.
- **Gameplay is slow:** a build without compiled VU1 programs runs the VU
  interpreter, which cannot keep up in the field. Record and compile them as
  described in [[Vector Units|Vector-Units]]. Lowering resolution cannot solve a
  VU CPU bottleneck.
- **No sound:** check the log for `[iop]` lines about the sound modules, and
  that `--mute` is not set. Game code generated before sound support has to be
  generated again, since the stub list changed.
- **Speech cuts in and out:** the game feeds streamed speech a little every
  frame, so it breaks up whenever the game runs below its frame rate.

For an optional frame-rate title, set `DQ8_GFX_SHOW_FPS=1` before launching.
Completed game renders and presentations are separate counters. Repeated
presentations of an unchanged image do not demonstrate playable gameplay.
Leave capture, trace, and profiling options off during ordinary play.

Read [[Project Status|Project-Status]] before reporting a known limitation. For
new issues, include the commit, game revision, OS, renderer, reproduction steps,
and relevant trimmed logs; omit game files and private data.
