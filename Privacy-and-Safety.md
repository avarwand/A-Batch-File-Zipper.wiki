# Privacy & Safety

## Privacy

ABFZ runs **entirely offline**. It does not collect, store, or transmit any personal data, usage statistics, or telemetry of any kind. Your files never leave your machine, all compression happens locally using PowerShell's built-in engine or a locally installed copy of WinRAR/7-Zip.

## What ABFZ Does and Doesn't Touch

- **By default, source files and folders are never modified or deleted.** ABFZ only reads them to create archives.
- **Deleting originals is opt-in.** The "Delete original" checkbox must be explicitly enabled before a job starts; without it, originals are always left exactly as they were.
- **Existing archives are never overwritten.** If an archive with the target name already exists, that item is skipped rather than replaced.
- **Cancelling is safe.** Stopping a job mid-run kills the current compression process and removes only the incomplete archive it was actively writing, completed archives from earlier in the batch are untouched.

## Working With the "Delete Original" Option

If you enable automatic deletion of source files/folders after compression, keep in mind:

- Deletion only happens **after** the archive is confirmed to exist, a failed compression won't delete the source.
- In Folder mode, deletion removes the **entire folder recursively**, so double-check your folder list before enabling this option on anything important.
- There's no undo. If you want a safety net, leave this off and delete sources manually once you've verified the archives.

## Password Handling

Generated passwords are written in plain text to a CSV report on disk (see [Password Protection & CSV Reports](Password-Protection-and-CSV-Reports)), ABFZ itself doesn't transmit them anywhere, but it's your responsibility to store or delete that CSV securely once it's served its purpose.
