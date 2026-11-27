# Release draft: metapad 3.71-dark.1

**Status:** prepared locally. Not pushed, tagged remotely, or published yet.

- Tag: `v3.71-dark.1`
- Target: Windows 10/11 x64
- Asset: `dist/metapad-3.71-dark.1-win64.zip` (174,608 bytes)
- Source: <https://github.com/mtness/metapad>

## Highlights

- Dark-only Win32 UI: `#080808` background, `#00CC00` ink, `#888888` status/whitespace marks.
- Hidden-by-default menu (`Ctrl+Shift+M`); `Alt+Enter` still opens Settings.
- Exact two-pane `mtpad`-style footer.
- New/untitled files default to UTF-8 without BOM and CRLF.
- Optional whitespace marks and `Ctrl+R`/`Ctrl+H` swap, both off by default.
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
metapad-3.71-dark.1-win64.zip  6c602915a5e83badb739721c62fd7a6f4bad3a40df7adc31ec44c6b583f2fb2f
metapad.exe                    0e4c31c0bd1adea0a92f9eaed66a7e541acc88bbc3ae6456d404715292ce4775
```

Verify on Windows:

```powershell
Get-FileHash .\metapad-3.71-dark.1-win64.zip -Algorithm SHA256
certutil -hashfile .\metapad-3.71-dark.1-win64.zip SHA256
```

## Publish checklist

1. `git push fork dark`
2. `git push fork v3.71-dark.1`
3. In GitHub: **Releases → Draft a new release**.
4. Select tag `v3.71-dark.1`; title it `metapad 3.71-dark.1`.
5. Paste the `3.71-dark.1` section of `CHANGELOG.md` as the release body.
6. Upload `dist/metapad-3.71-dark.1-win64.zip`.
7. Mark as latest, then publish.

## Notes

- The exe is not code-signed. A locally built file has no Mark-of-the-WEB, but public downloads may still trigger SmartScreen until the file gains reputation or is signed.
- GitHub will generate source archives from the tag automatically; no source zip needs to be uploaded manually.
