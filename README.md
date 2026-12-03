# PathReady — SharePoint and OneDrive migration preflight

Start with a read-only PowerShell check for the 400-character decoded SharePoint and OneDrive path limit and common invalid names. Point it at a local archive and a planned destination. The script reports what to review before upload and needs no Microsoft 365 sign-in.

[PathReady for Windows 11](https://enlightpixel.com/products/pathready) · [Free app download](https://enlightpixel.com/products/pathready/download) · [EnlightPixel](https://enlightpixel.com/)

## Run it

Use PowerShell 7.2 or later. Save the script locally, then run:

```powershell
./Test-M365Path.ps1 -Source 'C:\Incoming\Archive' -Destination '/sites/Operations/Shared Documents/Client archives'
```

Use the [reproducible preflight example](examples/preflight.md) to see a real length finding and a reserved filename using one sample file.

Use `-IncludeSourceFolder` if you will upload the Archive folder itself. The default models uploading its contents. Pipe results to `Export-Csv -NoTypeInformation -LiteralPath ./path-findings.csv` if you want a shareable report. Review it before sharing because it contains relative filenames.

## How length is measured

Enter a decoded server-relative destination, including the site and library. Use a literal space where the URL has `%20`. The hostname and leading slash are excluded from the estimate. The script uses PowerShell's UTF-16 string length, so a surrogate pair counts as two units. An empty result means this scan produced no findings under its chosen checks. It also reports unreadable directories and skipped links when encountered.

This preflight does not verify tenant permissions, destination names independently of local entries, sync-client limits, or upload success. Review Microsoft’s current service rules before migration. [Microsoft naming and path limits](https://support.microsoft.com/en-us/onedrive/restrictions-and-limitations-in-onedrive-and-sharepoint)

### Why can a path pass the cloud check and still fail on Windows?

The Windows path includes your local sync root. A desktop app with a shorter path limit may fail to open a file even when its decoded cloud path is under 400 characters. PathReady offers an optional 260-character Windows compatibility check. See the [Copilot and SharePoint pre-migration audit guide](https://enlightpixel.com/blog/microsoft-365-copilot-sharepoint-pre-migration-audit) for the math and a separate PowerShell example.

## Compare two destinations

Run both commands against the same source folder. A shorter destination recovers room for every file below it. Review remaining findings before changing any source names.

```powershell
$source = 'C:\Incoming\Archive'
./Test-M365Path.ps1 -Source $source -Destination '/sites/Operations/Shared Documents/Client archives/2026 handoff'
./Test-M365Path.ps1 -Source $source -Destination '/sites/Operations/Shared Documents/Handoff'
```

## In the app

In PathReady, compare a shorter destination to see which findings it resolves.

![PathReady destination comparison showing how a shorter library target affects path lengths](docs/screenshots/sharepoint-destination-comparison.webp)

Review the remaining name changes before preparing a separate copy.

![PathReady repair review showing original names and proposed changes before staging](docs/screenshots/path-repair-review.webp)

### Can I scan a file share or review it for Copilot without tenant access?

PathReady Free can scan local folders and readable NAS or UNC shares within its inventory limits. It can also flag large files, Outlook archives, legacy Office formats and clutter, then export its Copilot and Migration Readiness findings in `spmt-audit.csv`. Pro stages larger verified copies to local NTFS. Commercial can stage to supported network locations and brand the handoff. Your team handles the upload.

Open a [sample handoff report](https://enlightpixel.com/samples/pathready/handoff.html) and its [path-map CSV preview](https://enlightpixel.com/samples/pathready/path-map.html) to see what the app produces. See [PathReady vs. SharePoint Migration Tool](https://enlightpixel.com/compare/pathready-vs-alternatives) for where each fits in a migration.

For checker issues, include your PowerShell version, a made-up relative path, and the result you expected. Keep tenant URLs and real filenames out of public issues. Send account questions to [EnlightPixel support](https://enlightpixel.com/contact).

See [LICENSE](LICENSE) for MIT terms and [NOTICE](NOTICE.md) for what they cover.
