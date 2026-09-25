# Troubleshooting & FAQ

## Common Messages

**"Password-protected ZIP requires 7-Zip or WinRAR"**
The built-in PowerShell ZIP engine can't do password protection. Either install [WinRAR](https://www.win-rar.com/) or [7-Zip](https://www.7-zip.org/), or turn off password protection to use built-in ZIP.

**"WinRAR is required for RAR format"**
7-Zip cannot create RAR archives, only WinRAR can. Install WinRAR, or switch the format to ZIP.

**"Selected compression tool not found"**
ABFZ checks WinRAR/7-Zip at their default install paths (see [Installation & Requirements](Installation-and-Requirements)). If you installed to a custom location, ABFZ won't find it, reinstall to the default path, or check with the author about custom-path support.

**A file shows a non-zero "exit code" warning during compression**
This means the underlying tool (WinRAR or 7-Zip) reported a problem with that specific item, it's usually still worth checking whether the archive was actually created. If not, common causes are a locked/in-use source file, insufficient disk space, or a corrupted source file.

**"All archives already exist and were skipped!"**
Every item in your batch already has a matching archive in the destination folder. ABFZ never overwrites existing archives, delete or move the old ones first if you want to redo them.

## Frequently Asked Questions

**Can ABFZ compress everything into one big archive instead of separate ones?**
No, by design, ABFZ always creates one archive per source item. This is the whole point of the tool: individual, independently password-protected archives.

**Does Folder mode zip the folder's contents loose, or keep the folder structure?**
The folder itself becomes the top-level entry in the archive, with its full contents (including subfolders) preserved inside, so extracting `ProjectFolder.zip` gives you back a `ProjectFolder` directory, not a pile of loose files.

**What happens if I drag a folder into Files mode?**
Only the folder's direct child files are imported, subfolders inside it are not recursed into. Use Folders mode if you want the whole folder, subfolders included, compressed as one unit.

**Does Cancel leave a broken/partial archive behind?**
No, cancelling kills the compression process immediately and deletes whatever partial archive file it had started writing. Anything already completed earlier in the batch is kept.

**Why did my job skip some files without asking?**
Existing archives at the destination are always skipped automatically, this prevents accidental overwrites. The final summary tells you how many were skipped.

**Is there a limit to how many files I can process at once?**
No hardcoded limit, ABFZ has been used with batches in the hundreds/thousands. Processing is sequential, so larger batches simply take longer.

**Does ABFZ send anything over the internet?**
No. See [Privacy & Safety](Privacy-and-Safety).

Still stuck? Contact details are on the [main repository page](https://github.com/avarwand/A-Batch-File-Zipper/releases/tag/abfz).
