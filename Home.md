<div align="center">

# Avarwand Batch File Zipper (ABFZ)

</div>
<br>

**ABFZ** is a free, offline Windows GUI tool for batch-compressing files and folders, with optional per-item password protection.
Point it at a pile of files (or folders), and it produces one archive per item, each with its own randomly generated password if you want protection, all tracked in a CSV report. No cloud, no telemetry, nothing leaves your machine.

---

## 🎬 Demo & Tutorial:
The **Presentation** , a **Tutorial** of the tool and
the **`Password`** for the downloaded file can be found in the following video:

[ABFZ Tutorial](https://www.youtube.com/watch?v=u7cQfEtE-iY)

---

- **Current version:** 1.4.3
- **Platform:** Windows 10 / 11 (PowerShell 5.1+, WPF GUI)
- **License:** Freeware ([details](License))
- **Download:** [Latest release](https://github.com/avarwand/A-Batch-File-Zipper/releases/tag/abfz)

## Wiki Contents

| Page | What's in it |
|---|---|
| [Installation & Requirements](Installation-and-Requirements) | System requirements, running ABFZ, optional WinRAR/7-Zip setup |
| [Usage Guide](Usage-Guide) | Step-by-step walkthrough, Select Files vs. Select Folders |
| [Features](Features) | Full feature list |
| [Supported Formats & Tool Capabilities](Supported-Formats-and-Tool-Capabilities) | What each combination of ZIP/RAR + WinRAR/7-Zip can do |
| [Password Protection & CSV Reports](Password-Protection-and-CSV-Reports) | How passwords are generated, stored, and reported |
| [Troubleshooting & FAQ](Troubleshooting-and-FAQ) | Common errors and fixes |
| [Privacy & Safety](Privacy-and-Safety) | Offline behavior, what does (and doesn't) touch your files |
| [Changelog](Changelog) | Version history |
| [License](License) | EULA summary |

## Quick Start

1. Run `ABFZ`
2. Choose **Select Files** or **Select Folders** mode and add your items (buttons or drag & drop).
3. Optionally set an output folder, enable password protection, and pick ZIP or RAR.
4. Click **Start Compression**.
5. Grab your archives (and password CSV, if enabled) from the output folder.

See the [Usage Guide](Usage-Guide) for the full walkthrough.

## At a Glance

- One archive per file/folder, never one big archive of everything
- Optional AES-256 password protection, unique 16-character password per item by default
- Built-in ZIP needs no extra tools; password-protected ZIP and RAR need WinRAR and/or 7-Zip
- Existing archives are never overwritten, they're skipped automatically
- Fully offline; no data collection of any kind

Questions or bugs? See [Troubleshooting & FAQ](Troubleshooting-and-FAQ) or reach out via the contact info on the [main repo page](https://github.com/avarwand/A-Batch-File-Zipper).
