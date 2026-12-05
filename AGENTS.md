# AGENTS.md

High-signal guidance for AI agents in `ffmpeg-converter`. Prefer executable
sources (CMake/scripts) over docs when they conflict. The committed sibling
`.github/copilot-instructions.md` holds the full Validation Strategy and
architecture details — read it; keep the two in sync when either changes.
This file is gitignored.

## Implementations and status

- **C/CMake** (`src/`) — primary engine: Linux (GTK4 GUI + CLI) and macOS
  (Cocoa GUI + CLI). **No Windows C build exists** (never worked; removed in `b369127`).
- **Free Pascal** (`fpc/`) — deprecated for new development; Windows is its
  release target, Linux builds are a dev/debug baseline, macOS is discontinued.
  Keep it in sync only when shared behavior/ABI changes.
- **.NET 10** (`dotnet-experiment/`) — experimental, planned Windows replacement
  for Pascal; not wired into any release pipeline. CLI + Avalonia GUI + xUnit tests.
- **`converter_core/`** — new Pascal library (FFmpeg 9.0) with its own docs
  (`converter_core/docs/`); tools resolve to `<lib dir>/tools` or
  `CONVERTER_CORE_TOOLS_DIR`, never `PATH`/system tools; prepared via
  `scripts/{macos,linux}_prepare.sh` into the git-ignored `converter_core/platform/`.
  Tests: `converter_core/tests/run_reestr_tests.sh|.ps1`,
  `run_platform_detection_tests.sh`.

## Build commands

C/CMake (out-of-source `build/`):

```bash
cmake -B build
cmake --build build --target linux_cli        # → build/bin/ffmpeg_converter
cmake --build build --target linux_gui        # needs libgtk-4-dev; ENABLE_LINUX_GUI
cmake -B build -DCMAKE_PREFIX_PATH=/opt/local && cmake --build build --target macos_cli
cmake --build build --target macos_gui_native && cmake --install build
```

Windows Pascal release (PowerShell, no MSYS2):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/windows_build_fpc.ps1 [-LibraryOnly|-GUIOnly]
```

.NET (from `dotnet-experiment/`):

```bash
dotnet build FfmpegConverter.slnx
dotnet test FfmpegConverter.Tests/FfmpegConverter.Tests.csproj --filter FullyQualifiedName~CommandBuilderTests
```

Hard prerequisites:

- **macOS**: static `ffmpeg` + `ffprobe` in `src/platform/macos/bin/` or CMake `FATAL_ERROR`; needs `-DCMAKE_PREFIX_PATH=/opt/local` (MacPorts jansson).
- **Linux**: missing bundled binaries only warn; runtime falls back to env vars/PATH.
- `jansson` is vendored under `third_party/` except on macOS/MacPorts.
- HQ_converter (Linux/macOS only) must be prepared in `third_party/hq_converter/`
  before configure; never modified at runtime; never shipped on Windows.

## Validation

- C tests: build first, then `ctest --test-dir build --output-on-failure`, `-R` for focused tests.
- Windows Pascal: only `fpc/test/test_windows_bundle_resolution.pas` runs (via the release script); no broader Pascal suite.
- Follow the Validation Strategy in `.github/copilot-instructions.md`: Level 1 (core/behavioral) is the default gate; UI acceptance is separate and representative, not a combinatorial matrix; reuse `dotnet-experiment/tests/ui/` automation and require preflight PASS before UI acceptance. Connection failure = environment failure, not app failure.
- Use precise evidence statuses (PASS/FAIL/NOT TESTED/UI ACCEPTANCE PENDING…); don't claim UI PASS from ViewModel tests alone.

## C architecture notes

- `src/converter/converter.h` is the public C ABI, **8 functions**; mirror changes in `fpc/converter/converter_pas.lpr`.
- `Converter` is opaque — only via `converter_create/destroy`; never touch `struct Converter` outside `converter.c`.
- `ConvertOptions.codec` / `.audio_norm` / `.audio_output_mode` are `char[32]` — `snprintf`/`strncpy`, never `strcpy`.
- In `src/CMakeLists.txt`, `core`, `utils`, `progress`, `audio`, `video`, `ffmpeg_cmd` are INTERFACE (header-only) — put `.c` files in `converter/`, `mux/`, `m4v/`, `platform/`.
- OS-specific code only in `src/platform/{linux,macos,windows}/`; guard with `CMAKE_SYSTEM_NAME` / `__APPLE__` / `_WIN32`.
- Codec strings are runtime-probed per platform (`*_vaapi`, `*_videotoolbox`, …) — never hardcode from memory; see `README.md` and `converter.h`.
- `presets.json` is the shared runtime catalog; CMake generates a platform-gated copy from `presets.json.in`. Command-builder tables (`converter_linux.c`, `converter_cmd_builder.pas`, .NET's own loader) must stay in sync with it.

## Gotchas

- **Hardware probes must be read-only by default.** A real VAAPI one-frame encode crashed GNOME/Mutter on some amdgpu systems; `vainfo -a` listing is the default, real encode is opt-in via `FFMPEG_CONVERTER_VAAPI_REAL_PROBE=1`. Apply the same pattern to any new hw probe. `FFMPEG_CONVERTER_PROBE_DEBUG=1` logs probe stderr; probe cache lives at `~/.cache/ffmpeg_converter/hw_probe_cache.bin`.
- `-o/--output` sets an output **directory**, not a filename; default `$HOME/ffmpeg_converter`.
- Apple M4V pipeline is duplicated (C `src/m4v/` + `apple_m4v_creator.m`, Pascal `fpc/converter/apple_m4v_creator.pas`) and must stay in sync: stream-copy video → fixed AAC 320k CBR via `libfdk_aac` → AC3 (384/448/640) → `MP4Box` mux → optional `-map_chapters 1 -c copy`.
- Tool discovery: executable-adjacent dir → env vars (`FFMPEG_BIN`, `FFPROBE_BIN`, `MKVMERGE_BIN`, `MP4BOX_BIN`) → `PATH`. Windows Pascal releases require bundled tools (fail if missing); macOS C also probes `/opt/local/bin/ffmpeg8`, `/opt/local/bin/ffmpeg`, `/opt/homebrew/bin`.
- CI is only the tag-driven macOS workflow (`.github/workflows/macos.yml`, tag `macos`); Windows builds are manual via `scripts/windows_build_fpc.ps1`.
- `AGENTS.md` is gitignored; keep `.github/copilot-instructions.md` (committed) in sync with any guidance change here.
