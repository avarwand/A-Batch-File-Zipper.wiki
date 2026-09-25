# Usage Guide

## Select Files vs. Select Folders

ABFZ has two modes, chosen via the tabs at the top of the window. Switching tabs clears the visible list (each mode keeps its own separate item list, so switching back restores it).

| | Select Files | Select Folders |
|---|---|---|
| What gets compressed | Each **file** individually | Each **folder** as a whole, with all its contents |
| Drag & drop a file | Added directly | Ignored |
| Drag & drop a folder | Only its top-level files are imported (subfolders are not recursed into) | The whole folder is added as one item |
| "Import from folder" button | Imports direct child files only, not subfolders | N/A |
| Archive result | `document.zip` | `ProjectFolder.zip` (folder name becomes the archive name; contents preserved inside) |

Pick **Select Files** when you want one archive per file. Pick **Select Folders** when each folder should become a single self-contained archive.

## Step-by-Step

1. **Choose a mode**: the **Select Files** or **Select Folders** tab.
2. **Add items**:
   - Click **Select Files** / **Select Folders** to browse, or
   - Drag and drop files/folders straight into the list, or
   - Click **Import from Folder** (Files mode) to pull in every top-level file from a folder at once.
3. **Review the list**: remove anything you don't want with **Remove Selected**, the right-click context menu, or the **Delete** key. **Clear** empties the whole list.
4. **Set an output path** (optional): click **Browse** to pick a folder for all archives, or leave it blank to have each archive placed right next to its source file/folder.
5. **Enable password protection** (optional): check the box and set a password length (default 16 characters, lowercase letters + digits). Each item gets its own unique, randomly generated password.
6. **Choose a format**: **ZIP** or **RAR**. See [Supported Formats & Tool Capabilities](Supported-Formats-and-Tool-Capabilities) for what each requires.
7. **Optionally enable "Delete original"** if you want source files/folders removed automatically after a successful compression. Use with care: see [Privacy & Safety](Privacy-and-Safety).
8. **Click Start Compression.** The status bar and progress bar update per item; most controls lock while a job is running so settings can't change mid-run.
9. **Cancel anytime** with the **Cancel** button: it stops immediately and deletes any partially-written archive for the item in progress. Items already completed are kept.
10. **When it's done**, click **Open Output Folder** to jump straight to your archives, or find them next to the source items if you left the output path blank.
11. **If password protection was on**, open the generated `passwords_<timestamp>.csv` file for every password and size record.

## Notes While a Job Is Running

- Existing archives are **never overwritten**: if `document.zip` already exists at the destination, that file is skipped and counted in the "skipped" total shown at the end.
- If two selected items would produce the same archive name (e.g. `report.docx` and `report.pdf` in Files mode), ABFZ automatically disambiguates them using the original extension, you'll get `report docx.zip` and `report pdf.zip` instead of a collision.
- The UI stays responsive throughout, you can watch progress, but most buttons are disabled until the job finishes or you cancel.
