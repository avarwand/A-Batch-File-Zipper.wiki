# Installation & Requirements

## System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or later (included with Windows) if running the `.ps1` script directly
- .NET Framework (included with Windows, provides the WPF GUI)
- No installation, admin rights, or internet connection required

## Running ABFZ

ABFZ ships two ways:

- **Standalone `.exe`**: download from the [releases page](https://github.com/avarwand/A-Batch-File-Zipper/releases/tag/abfz) and double-click to run.
- **PowerShell script (`.ps1`)**: right-click the file → **Run with PowerShell**, or run it from a PowerShell prompt. If your system blocks unsigned scripts, you may need to allow execution for this file (e.g. via `Unblock-File` or an adjusted execution policy), check with your IT admin on managed machines.

No files are installed, no registry entries are created, and nothing runs in the background after you close the window.

## Optional Tools: WinRAR and 7-Zip

ABFZ works out of the box for password-free ZIP archives using PowerShell's built-in compression. For everything else, it looks for these tools in their default install locations:

| Tool | Expected path |
|---|---|
| 7-Zip | `C:\Program Files\7-Zip\7z.exe` |
| WinRAR (GUI) | `C:\Program Files\WinRAR\WinRAR.exe` |
| WinRAR (command-line) | `C:\Program Files\WinRAR\Rar.exe` |

If you install either tool with its default settings, ABFZ detects it automatically, no configuration needed. If a required tool isn't found, ABFZ tells you exactly what's missing and links to where to get it before letting you start compression.

Which tool do you actually need? That depends on what you want to create, see [Supported Formats & Tool Capabilities](Supported-Formats-and-Tool-Capabilities) for the full breakdown.

- [Download 7-Zip](https://www.7-zip.org/)
- [Download WinRAR](https://www.win-rar.com/)

## Verifying It's Working

On first launch, open the **About** window (bottom of the main window), it shows your current tool capabilities based on what ABFZ found on your system, so you can confirm WinRAR/7-Zip detection before starting a real job.
