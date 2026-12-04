# metapad — personal dark fork

Small, portable Win32 text editor. One executable, no installer, no admin rights, no telemetry.

Current release: **3.8** (Windows x64, ~281 KiB).

This repository lives at [mtness/metapad](https://github.com/mtness/metapad). It is my personal fork of [SoBiT's metapad 3.71](https://github.com/sobitcorp/metapad), itself a continuation of [Alexander Davidson's original metapad](https://github.com/alexd/metapad). Not affiliated with SoBiT Corp or the original authors.

The historical upstream readme and full version history are kept in [`README.txt`](README.txt). This file describes this fork.

## Why this fork exists

I wanted the tiny, instant-loading Win32 metapad engine, but with a dark Windows 11 look and exact `mtpad`-style footer. A WinUI rewrite got rejected: even self-contained, it wanted a ~150 MB folder instead of one small exe.

So the old C code stays. The changes are deliberately narrow: dark-only palette, a hidden-by-default menu, UTF-8/no-BOM + CRLF defaults, and a few keyboard/whitespace options.

See [`PERSONAL-NOTE.md`](PERSONAL-NOTE.md) for the reasoning and the trade-offs I accepted.

## Download

Grab the zip from [GitHub Releases](https://github.com/mtness/metapad/releases) and verify its SHA-256 against [`RELEASE.md`](RELEASE.md).

The exe is portable: unpack, run `metapad.exe`. No installer, no admin rights. The file is not code-signed, so SmartScreen may warn on a downloaded copy until it gains reputation. The build is the same source and the same hash published with the release.

## What changed here

- Dark-only UI: `#080808` background, `#00CC00` editor ink, `#888888` status and whitespace marks.
- Dark title bar; dark scrollbars via `DarkMode_Explorer` + comctl v6.
- Status bar is owner-drawn and subclassed so comctl v6 cannot theme it light.
- Menu bar hidden by default; `Ctrl+Shift+M` toggles it. `Alt+Enter` still opens Settings.
- Original metapad menu shape, dieted down after the dark-mode work.
- Exact two-pane footer:
  - left: `Ln:x    Col:x    Pos:x`
  - right: `length:x    lines:x    x B    UTF8    CRLF`
- New and untitled files default to **UTF-8 without BOM** and **CRLF**.
- Existing ASCII-only no-BOM files are detected as UTF-8 instead of ANSI; genuinely invalid high-byte UTF-8 stays ANSI.
- Saving writes UTF-8 without BOM; the footer byte count excludes any BOM.
- Optional whitespace mark overlay (default off).
- Optional `Ctrl+R` / `Ctrl+H` swap (default off):
  - default: `Ctrl+R` = switch font, `Ctrl+H` = Replace
  - swapped: `Ctrl+R` = Replace, `Ctrl+H` = switch font
- 4 px DPI-scaled padding around the Rich Edit text area.
- `F6` inserts a fixed `Y-m-d H:i` timestamp, independent of user locale.
- Open and Save As use Explorer-style common dialogs (`OFN_EXPLORER`).
- High-DPI aware manifest adapted from [alanbork/metapad_improved](https://github.com/alanbork/metapad_improved); text and owner-drawn elements stay crisp on Windows 11.
- x64 build works with portable MinGW-w64; no Visual Studio runtime required.

All new options are off by default.

## Build

With a MinGW-w64 x64 toolchain on `PATH`:

```bat
windres --input-format=rc -I include --define USE_RICH_EDIT --define UNICODE -O coff metapad.rc -o build\metapad.res

gcc -O2 -fcommon -DUSE_RICH_EDIT -DBUILD_METAPAD_UNICODE -DUNICODE -D_UNICODE -DNDEBUG ^
  -Wno-incompatible-pointer-types -Wno-int-conversion -I include ^
  metapad.c strings.c encoding.c file_utils.c file_load.c file_save.c ^
  external_viewers.c settings_load.c settings_save.c w32crt.c ^
  build\metapad.res -mwindows -municode -s -O2 ^
  -lcomctl32 -lcomdlg32 -lshell32 -lole32 -ladvapi32 ^
  -o build\metapad.exe
```

`windres` must define `USE_RICH_EDIT` and `UNICODE`; otherwise the string table desyncs. The linker may print `ld.exe: .rsrc merge failure: multiple non-default manifests` and still produce a working exe. Kill any running `metapad*` processes before rebuilding.

## Use

```bat
metapad.exe [filename]
```

Settings live in `HKCU\Software\metapad`. If `metapad.ini` exists next to the exe, metapad switches to portable ini mode and does not use the registry.

| Key | Action |
| --- | --- |
| `Ctrl+Shift+M` | Show/hide the menu bar |
| `Alt+Enter` | Open Options → Settings |
| `Ctrl+R` / `Ctrl+H` | Font toggle / Replace, or swapped if the option is enabled |
| `Ctrl+Home` / `Ctrl+End` | Jump to the first/last position in the file |
| `F6` | Insert `Y-m-d H:i` timestamp |

The two new toggles are in **Options → Settings… → General**, bottom row: `Swap Ctrl+R / Ctrl+H` and `Show whitespace marks`.

## Notepad replacement

The Notepad replacement registration is an optional **add-on**, not part of the executable. It is a per-user, no-admin script and a howto; see [`docs/notepad-replacement.md`](docs/notepad-replacement.md).

Windows will not let a portable exe truly replace `System32\notepad.exe` without elevation. The add-on covers the supported per-user routes: Open with registration, an `App Paths` entry named `notepad.exe`, and choosing file types in Settings.

## Known limitations

- Dark mode is best-effort Win32 dark mode: the editor, title bar, scrollbars and status bar are dark; the classic menu bar and the Explorer-style Open/Save dialogs still follow Windows' own theme.
- A true dark file picker would require replacing `GetOpenFileName`/`GetSaveFileName` with the COM `IFileDialog` API. Not worth the complexity for this fork.
- The exe is not code-signed.
- This is a personal fork. I keep it small and do not plan to take broad feature requests.

## Repository layout

| Path | Purpose |
| --- | --- |
| `README.md` | This file |
| `README.txt` | Historical upstream readme and full version history |
| `CHANGELOG.md` | Changelog for this fork |
| `PERSONAL-NOTE.md` | Why this fork exists, and what I deliberately did not do |
| `RELEASE.md` | Draft notes and checksums for the current release |
| `docs/notepad-replacement.md` | Optional per-user Notepad replacement add-on |
| `build/metapad.exe` | Local build output (gitignored) |

## Credits

- Alexander Davidson — original metapad.
- [SoBiT / sobitcorp](https://github.com/sobitcorp/metapad) — metapad 3.71 base this fork starts from.
- [alanbork](https://github.com/alanbork/metapad_improved) — high-DPI manifest and per-monitor awareness adapted into this fork.

## License

GPLv3. See [`LICENSE.txt`](LICENSE.txt).
