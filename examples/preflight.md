# Reproduce a SharePoint path-length finding

Use PowerShell 7.2+ and run from the repository root. This creates one synthetic file in your temporary folder. The checker only reads the fixture.

```powershell
$source = New-Item -ItemType Directory -Path (Join-Path ([IO.Path]::GetTempPath()) "pathready-example-$([guid]::NewGuid())")
Set-Content -LiteralPath (Join-Path $source.FullName 'desktop.ini') -Value 'Synthetic fixture'
$library = '/sites/Operations/Shared Documents/'
./Test-M365Path.ps1 -Source $source.FullName -Destination ($library + 'Handoff')
./Test-M365Path.ps1 -Source $source.FullName -Destination ($library + ('Archive/' * 46) + 'Handoff')
```

| Destination | Decoded path length | Finding for `desktop.ini` |
| --- | ---: | --- |
| `/sites/Operations/Shared Documents/Handoff` | 53 | Reserved name pattern |
| Same library with 46 extra `Archive` folders | 421 | Decoded path exceeds 400 UTF-16 units, plus the reserved name |

The shorter destination clears the length finding while the reserved name still needs review. Test the destination you actually plan to use, then use the [migration audit guide](https://enlightpixel.com/blog/microsoft-365-copilot-sharepoint-pre-migration-audit) to check the separate Windows sync and desktop-app limits.
