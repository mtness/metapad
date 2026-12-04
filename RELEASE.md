# Release draft: metapad 3.8

**Status:** prepared locally. Not pushed, tagged remotely, or published yet.

- Tag: `v3.8`
- Target: Windows 10/11 x64
- Asset: `dist/metapad-3.8-win64.zip` (175,376 bytes)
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
metapad-3.8-win64.zip  c803bf83d894d772b5353a8a17060a881dce30da056eeb02c38b24dbf050643e
metapad.exe            050b1f09080dac0b90756a28dac01a5515115bd533071e5f0ce7e6f074e0931d
```

Verify on Windows:

```powershell
Get-FileHash .\metapad-3.8-win64.zip -Algorithm SHA256
certutil -hashfile .\metapad-3.8-win64.zip SHA256
```

## Publish checklist

1. `git push fork dark`
2. `git push fork v3.8`
3. In GitHub: **Releases → Draft a new release**.
4. Select tag `v3.8`; title it `metapad 3.8`.
5. Paste the `3.8` section of `CHANGELOG.md` as the release body.
6. Upload `dist/metapad-3.8-win64.zip`.
7. Mark as latest, then publish.

## Notes

- The exe is not code-signed. A locally built file has no Mark-of-the-WEB, but public downloads may still trigger SmartScreen until the file gains reputation or is signed.
- GitHub will generate source archives from the tag automatically; no source zip needs to be uploaded manually.
