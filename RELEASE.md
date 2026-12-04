# Release draft: metapad 3.8

**Status:** branch commit and moved tag are prepared locally; force-push pending. GitHub release not published yet.

- Tag: `v3.8`
- Target: Windows 10/11 x64
- Asset: `dist/metapad-3.8-win64.zip` (175,491 bytes)
- Source: <https://github.com/mtness/metapad>

## Highlights

- Dark-only Win32 UI: `#080808` background, `#00CC00` ink, `#888888` status/whitespace marks.
- Hidden-by-default menu (`Ctrl+Shift+M`); `Alt+Enter` still opens Settings.
- Exact two-pane `mtpad`-style footer.
- New/untitled files default to UTF-8 without BOM and CRLF.
- Optional whitespace marks and `Ctrl+R`/`Ctrl+H` swap, both off by default.
- `Ctrl+Home` / `Ctrl+End` jump to the first/last position in the file.
- 4 px DPI-scaled editor padding.
- `F6` inserts a fixed `Y-m-d H:i` timestamp.
- Open and Save As use Explorer-style common dialogs.
- High-DPI aware manifest adapted from [alanbork/metapad_improved](https://github.com/alanbork/metapad_improved).
- Single portable exe, no installer, no admin rights, no telemetry.

Full details are in [`CHANGELOG.md`](CHANGELOG.md).

## Asset contents

```text
metapad.exe
README.md
README.txt
CHANGELOG.md
PERSONAL-NOTE.md
LICENSE.txt
docs/notepad-replacement.md
```

The Notepad replacement script is **not** compiled into the executable. It is documented as an optional per-user add-on in `docs/notepad-replacement.md`.

## SHA-256

```text
metapad-3.8-win64.zip  598d72cc30b0abad715de633fdff93d008d3ce04614c53cc91120c9387aed2bf
metapad.exe            050b1f09080dac0b90756a28dac01a5515115bd533071e5f0ce7e6f074e0931d
```

Verify on Windows:

```powershell
Get-FileHash .\metapad-3.8-win64.zip -Algorithm SHA256
certutil -hashfile .\metapad-3.8-win64.zip SHA256
```

## Publish checklist

1. `git push fork dark` (normal fast-forward to the credits commit).
2. `git push --force fork v3.8` (moves the tag to the same commit).
3. In GitHub: **Releases → Draft a new release**.
4. Select tag `v3.8`; title it `metapad 3.8`.
5. Paste the `3.8` section of `CHANGELOG.md` as the release body (includes the alanbork credit).
6. Upload `dist/metapad-3.8-win64.zip`.
7. Mark as latest, then publish.

## Notes

- The exe is not code-signed. A locally built file has no Mark-of-the-WEB, but public downloads may still trigger SmartScreen until the file gains reputation or is signed.
- GitHub will generate source archives from the tag automatically; no source zip needs to be uploaded manually.
- The `v3.8` tag was moved to this commit so GitHub's source archive also includes the alanbork credit. That is why step 2 force-pushes the tag; it is safe while the release is unpublished. The branch push in step 1 is a normal fast-forward.
