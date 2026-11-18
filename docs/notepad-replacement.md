# Replacing Notepad (optional add-on)

This is a **separate add-on**, not part of `metapad.exe`. Nothing here is compiled into the binary. The script only writes per-user registry keys under `HKCU`, so it needs no admin rights and no UAC prompt.

## What is actually possible

| Goal | Per-user, no admin? | How |
| --- | --- | --- |
| Make metapad appear in **Open with** | Yes | Register under `HKCU\Software\Classes\Applications` and add `OpenWithProgids` entries |
| Make typing `notepad` in **Run** / ShellExecute open metapad | Yes | Per-user `App Paths\notepad.exe` |
| Choose metapad as the default app for `.txt`, `.log`, etc. | Yes, but manually | Settings → Apps → Default apps → Choose defaults by file type |
| Intercept calls that launch `C:\Windows\System32\notepad.exe` directly | No | Requires admin: IFEO `Debugger` under `HKLM`, or replacing the system binary |

The final default-app choice uses Windows' protected `UserChoice` key with a per-user hash. Do not try to forge it; a script should open Settings and let the user click. That is what the script below does.

## Register

Run this from the folder that contains `metapad.exe`, in a normal PowerShell window:

```powershell
$ErrorActionPreference = 'Stop'

$exe = (Resolve-Path '.\metapad.exe').Path
$command = '"{0}" "%1"' -f $exe
$classes = 'Registry::HKEY_CURRENT_USER\Software\Classes'
$progId = 'metapad.txt'

# Make metapad selectable in "Open with".
$openCmd = "$classes\Applications\metapad.exe\shell\open\command"
New-Item -Path $openCmd -Force | Out-Null
Set-ItemProperty -Path $openCmd -Name '(default)' -Value $command
Set-ItemProperty -Path $openCmd -Name 'IsolatedCommand' -Value $command

# Give the ProgID a readable name.
$progKey = "$classes\$progId"
New-Item -Path $progKey -Force | Out-Null
Set-ItemProperty -Path $progKey -Name '(default)' -Value 'metapad text file'
New-Item -Path "$progKey\shell\open\command" -Force | Out-Null
Set-ItemProperty -Path "$progKey\shell\open\command" -Name '(default)' -Value $command

# Offer metapad for common text extensions. This does NOT set the default.
$extensions = @('.txt', '.log', '.md', '.json', '.ini', '.cfg')
foreach ($ext in $extensions) {
    $key = "$classes\$ext\OpenWithProgids"
    New-Item -Path $key -Force | Out-Null
    New-ItemProperty -Path $key -Name $progId -PropertyType String -Value '' -Force | Out-Null
}

# Make Win+R / ShellExecute("notepad") find metapad.
$appPath = 'Registry::HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\App Paths\notepad.exe'
New-Item -Path $appPath -Force | Out-Null
Set-ItemProperty -Path $appPath -Name '(default)' -Value $exe
Set-ItemProperty -Path $appPath -Name 'Path' -Value (Split-Path -Path $exe -Parent)

Write-Host 'Registered metapad. Choose your default file types in Settings.'
Start-Process 'ms-settings:defaultapps'
```

Edit the `$extensions` list if you want more or fewer types. Do **not** add executable-script extensions such as `.bat`, `.cmd`, `.ps1`, or `.reg`; those have execution semantics and should not be redirected to a text editor.

If you move `metapad.exe`, rerun the script from the new folder. The registered paths are absolute.

## Finish in Settings

In the window that opens:

1. Go to **Apps → Default apps → Choose defaults by file type**.
2. For each type you care about (at least `.txt`), choose **metapad**.
3. Alternatively, right-click a text file → **Open with** → **Choose another app** → metapad → **Set default**.

## Verify

- `Win+R`, type `notepad`, press Enter → metapad opens.
- Right-click a `.txt` file → **Open with** → metapad is listed.
- Settings shows metapad as the default for your chosen extensions.

`Win+R` goes through ShellExecute, so the `App Paths` trick works there. A program that explicitly starts `%SystemRoot%\System32\notepad.exe` will still get Microsoft Notepad; that cannot be changed without admin.

## Unregister

```powershell
$classes = 'Registry::HKEY_CURRENT_USER\Software\Classes'

Remove-Item -Path "$classes\metapad.txt" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item -Path "$classes\Applications\metapad.exe" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item -Path 'Registry::HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\App Paths\notepad.exe' -Recurse -Force -ErrorAction SilentlyContinue

foreach ($ext in @('.txt', '.log', '.md', '.json', '.ini', '.cfg')) {
    Remove-ItemProperty -Path "$classes\$ext\OpenWithProgids" -Name 'metapad.txt' -ErrorAction SilentlyContinue
}

Write-Host 'Removed the metapad add-on registrations.'
Start-Process 'ms-settings:defaultapps'
```

Unregistering removes the registrations but does not silently change a `UserChoice` default you already picked. Change or reset that in Settings if needed.
