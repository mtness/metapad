# Personal note

This is my private fork of metapad. It is not an official SoBiT Corp release and is not connected to Alexander Davidson's original project. I kept the original copyright and GPLv3 license intact; everything below is my own reasoning for the fork.

## Why

I wanted a Notepad replacement that is literally one small portable exe. The WinUI rewrite I tried first worked, but even self-contained it produced a ~150 MB folder. That is the opposite of the point. Win32 metapad starts instantly and stays around 280 KiB, so it stays.

The baseline is SoBiT's 3.71 code, not the cleaner-looking 3.51-derived forks. The older file engines mangle UTF-8 without BOM. Since UTF-8/no-BOM is the default I care about, the 3.71 engine wins over a tidier menu.

I also wanted the footer to match `mtpad` exactly:

```text
Ln:1    Col:1    Pos:0                  length:46    lines:4    49 B    UTF8    CRLF
```

So the status bar is owner-drawn and subclassed instead of being restyled through comctl.

## Choices I made on purpose

- **`AllowDark`, not `ForceDark`.** `ForceDark` made dropdown menus dark-on-dark and unreadable. `AllowDark` keeps the dropdowns readable.
- **Menu hidden by default.** The Win32 menu bar stays light and is the one surface the dark-mode APIs will not theme. `Ctrl+Shift+M` brings it back when needed. `Alt+Enter` still opens Settings with the menu hidden.
- **Old menu shape, dieted.** I trimmed the bloat but did not redesign the menu into something unrecognisable. Muscle memory matters more than looking modern.
- **New toggles default off.** Whitespace marks and the `Ctrl+R`/`Ctrl+H` swap are opt-in. Nobody should get surprising behaviour from an update.
- **New files are UTF-8/no-BOM with CRLF.** This was the actual reason for the fork. It also exposed a bug: `SetFileFormat()` used to bail out when the menu was hidden, so new files inherited an empty format and saved as Windows-1252 with CR. That is fixed.
- **4 px text padding.** It is DPI-scaled and reapplied on resize. `EM_SETRECT` clears the selection margin, so `EM_SETMARGINS` is restored immediately after it.
- **Explorer-style file dialogs, not a COM rewrite.** `OFN_EXPLORER` pins `GetOpenFileName`/`GetSaveFileName` to the shell view instead of the old Win32 dialog. They still use Windows' own theme, though; a true dark file picker would need a separate `IFileDialog` rewrite, which is not worth the complexity for this fork right now.
- **No Notepad registration inside the exe.** File associations are per-user and should be reversible. The registration lives in a howto with a copy-paste script, outside the binary. See [`docs/notepad-replacement.md`](docs/notepad-replacement.md).

## What this fork is not

- Not a full modernisation. No tabs, no panels, no spellcheck, no telemetry, no updater.
- Not an administrator tool. Nothing here needs UAC. A true `System32\notepad.exe` replacement would need admin via IFEO or file replacement, so I deliberately did not do it.
- Not signed. A locally built exe has no Mark-of-the-WEB, but public distribution would still need SmartScreen reputation or code signing. That is outside this repository.

## Distribution note

The release asset is a zip with the exe, license, and docs. GitHub will also generate source archives from the tag. If I move the exe after running the Notepad add-on, I have to rerun the registration script because it stores an absolute path.
