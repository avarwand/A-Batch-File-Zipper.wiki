# Supported Formats & Tool Capabilities

## What Each Format Needs

| Format | Tools needed | What ABFZ uses |
|---|---|---|
| ZIP, no password | None | PowerShell's built-in `Compress-Archive` |
| ZIP, with password | WinRAR **or** 7-Zip | Whichever is installed (WinRAR preferred if both are present) |
| RAR (with or without password) | WinRAR only | WinRAR's command-line tool, 7-Zip cannot create RAR files |

ABFZ detects installed tools automatically and tells you up front, before starting a job, if what you've asked for isn't possible with what's installed, it won't let a job start and then fail partway through for a missing-tool reason.

## Capability Matrix by Installed Tools

### No tools installed
- ✅ Create ZIP without password
- ✅ Open ZIP without password
- ❌ Create ZIP with password
- ❌ Create or open RAR files

### 7-Zip only
- ✅ Create ZIP, with or without password
- ✅ Open ZIP and RAR files
- ❌ Create RAR files (7-Zip can't create RAR, only extract it)

### WinRAR only, or WinRAR + 7-Zip
- ✅ Full support for everything: create/open ZIP and RAR, with or without password

## Which Tool Runs, and How

- **Built-in ZIP** (no external tool): silent, no window.
- **WinRAR creating ZIP**: runs WinRAR's GUI process, shown minimized in the taskbar.
- **WinRAR creating RAR**: runs WinRAR's command-line tool completely silently, no window at all.
- **7-Zip creating ZIP**: runs completely silently, no window.

All password-protected archives (ZIP or RAR) use **AES-256 encryption**, and compression is set to maximum (Optimal/level 9) regardless of which tool is used.

## Known Limitations

- ZIP with password protection **requires** WinRAR or 7-Zip, the built-in PowerShell ZIP has no password support.
- RAR format **requires** WinRAR specifically; 7-Zip cannot create RAR archives (only open them).
- Compression is sequential, one item at a time, not in parallel.
- The About window is disabled while a compression job is running.

See [Troubleshooting & FAQ](Troubleshooting-and-FAQ) for what to do when ABFZ reports a missing tool.
