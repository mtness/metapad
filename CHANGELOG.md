# Changelog

All notable changes to this personal fork are documented here.

Based on [SoBiT metapad v3.71](https://github.com/sobitcorp/metapad/releases/tag/v3.71), which continues [Alexander Davidson's original metapad](https://github.com/alexd/metapad). The historical upstream changelog remains in [`README.txt`](README.txt).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [3.8] - 2026-12-04

### Added

- Dark-only theme: `#080808` editor background, `#00CC00` ink, `#888888` status/whitespace marks.
- Dark title bar and dark scrollbars via `DarkMode_Explorer` and comctl v6.
- Owner-drawn, subclassed status bar that stays dark even with comctl v6 loaded.
- `Ctrl+Shift+M` toggles the menu bar; visibility is persisted as `m_ShowMenu`.
- `Ctrl+Home` / `Ctrl+End` jump to the first/last position in the file. The old *Go To Selection* / *Go To Caret* commands remain in the Edit menu, without keys.
- Settings checkboxes for `Swap Ctrl+R / Ctrl+H` and `Show whitespace marks`; both default off.
- Optional whitespace mark overlay in the editor.
- 4 px DPI-scaled padding around the Rich Edit text area.
- High-DPI aware application manifest (`True/PM`, `PerMonitorV2`), adapted from [alanbork/metapad_improved](https://github.com/alanbork/metapad_improved).
- Portable MinGW-w64 x64 build recipe in [`README.md`](README.md).
- Fork documentation: [`README.md`](README.md), this changelog, [`PERSONAL-NOTE.md`](PERSONAL-NOTE.md), [`RELEASE.md`](RELEASE.md).
- Optional Notepad replacement add-on howto in [`docs/notepad-replacement.md`](docs/notepad-replacement.md). The script is not compiled into the executable.

### Changed

- Footer is now two owner-drawn panes:
  - left: `Ln:x    Col:x    Pos:x`
  - right: `length:x    lines:x    x B    UTF8    CRLF`
- New and untitled files default to UTF-8 without BOM and CRLF.
- ASCII-only no-BOM files are detected as UTF-8 instead of ANSI; invalid high-byte UTF-8 remains ANSI.
- Saves write UTF-8 without BOM; the byte count excludes any BOM.
- Menu bar is hidden by default because the Win32 menu bar is the one surface the dark-mode APIs do not theme.
- Restored comctl v6 for dark scrollbars and corners.
- Embedded version info now identifies this fork as `3.8` (language-plugin sync stays at upstream `3.71`).
- `F6` now inserts a fixed `Y-m-d H:i` timestamp instead of a locale-dependent short date/time.
- Open and Save As now request Explorer-style common dialogs with `OFN_EXPLORER`.

### Fixed

- `SetFileFormat()` no longer returns early when the menu bar is hidden, so new files actually receive the configured UTF-8/CRLF default.
- New Settings checkboxes moved into the visible property-sheet area; at `y=136` they were clipped below the tab control and overlapped OK/Cancel.
- String-table desync in resource builds; `windres` must define `USE_RICH_EDIT` and `UNICODE`.
- `EM_SETRECT` padding is reapplied on every resize, with `EM_SETMARGINS` restored afterwards so the selection margin survives.
- x64 build issues: typed `ExpandDifMap`, `LONG_PTR` subclass casts, `-fcommon`.
- Byte-count and status updates for UTF-8 files.
- `OPENFILENAME` structs are zero-initialised before use, so no reserved fields leak into the common dialogs.
- Whitespace marks are drawn in the editor font (Rich Edit answers `WM_GETFONT` with `NULL`), so dots and tab arrows no longer use the system font.

## [3.71] - 2021-11

- SoBiT upstream baseline. See [`README.txt`](README.txt) for the full historical changelog.

[3.8]: https://github.com/mtness/metapad/releases/tag/v3.8
[3.71]: https://github.com/sobitcorp/metapad/releases/tag/v3.71
