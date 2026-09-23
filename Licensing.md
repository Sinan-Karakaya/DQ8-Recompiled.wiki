# Licensing and local game data

Project source uses [GNU GPL version 3](https://github.com/Sinan-Karakaya/DQ8-Recompiled/blob/main/LICENSE).
Dependencies retain their own licenses. The project is independent of Square
Enix, Level-5, and Sony; it has no license to distribute their game or assets.

Use your own lawfully obtained dump and comply with applicable law. Ownership
of a disc does not itself grant permission to redistribute its contents. The
project's software license grants rights to the project source, not the game.

Keep disc images, BIOS files, extracted assets, keys, saves, generated game C++,
and game-derived captures outside public repositories, issues, CI artifacts,
and releases. A locally linked game executable contains generated game code
and must not be presented as a project-only binary release.

## Dependencies

This table identifies the principal dependencies used by the current build.
Use the license files from the exact versions being distributed; optional
components and build flags can change distribution obligations.

| Dependency | Role | License/source |
| --- | --- | --- |
| PS2Recomp | Recompiler and PS2 runtime | [GPL v3](https://github.com/ran-j/PS2Recomp/blob/main/LICENSE); integration fork pinned by submodule |
| SIMDe | SIMD portability headers | [MIT](https://github.com/simd-everywhere/simde/blob/master/COPYING) |
| sse2neon | ARM64 intrinsic compatibility | [MIT](https://github.com/DLTcollab/sse2neon/blob/v1.9.1/LICENSE) |
| SDL3 | Window, input, and GPU API | [zlib](https://github.com/libsdl-org/SDL/blob/main/LICENSE.txt) |
| raylib | Runtime windowing/software presentation dependencies | [zlib/libpng](https://github.com/raysan5/raylib/blob/5.5/LICENSE); bundled components have separate notices |
| FFmpeg | Movie decoding | [LGPL/GPL depending on build](https://ffmpeg.org/legal.html) |
| glslang | Shader compiler | [Component-specific BSD/MIT and other notices](https://github.com/KhronosGroup/glslang/blob/15.4.0/LICENSE.txt) |
| SPIRV-Cross | Shader translation | [Apache 2.0](https://github.com/KhronosGroup/SPIRV-Cross/blob/vulkan-sdk-1.4.321.0/LICENSE) |
| ELFIO | ELF parsing/writing | [MIT](https://github.com/serge1/ELFIO/blob/Release_3.12/LICENSE.txt) |
| toml11 | Recompiler configuration | [MIT](https://github.com/ToruNiina/toml11/blob/v4.4.0/LICENSE) |
| fmt | Recompiler formatting | [MIT](https://github.com/fmtlib/fmt/blob/12.1.0/LICENSE) |
| libdwarf | Recompiler debug information | [LGPL 2.1 library and component-specific notices](https://github.com/davea42/libdwarf-code/blob/v2.2.0/COPYING) |
| Rabbitizer | Instruction analysis | [MIT](https://github.com/Decompollaborate/rabbitizer/blob/1.14.3/LICENSE) |

Retain attribution and license files when redistributing dependencies. For GPL
and LGPL components, follow the applicable corresponding-source and relinking
requirements; see the [GNU license FAQ](https://www.gnu.org/licenses/gpl-faq.html).
For imported code, document its origin and license in the contribution.
