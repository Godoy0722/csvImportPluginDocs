# CLI Usage

[← Prev: Web Interface Usage](web-interface.md) | [README](../README.md) | [Next: CSV Format →](csv-format.md)

## Importing Users

To import users from a CSV file, use the following command:

```bash
php tools/importExport.php CSVImportPlugin [--sendWelcomeEmail] [--dry-mode] users [username] [pathToFolderWithCsvFiles]
```

Parameters:
- `username`: The username of a valid Journal manager. This username is used to validate that the command is running by a valid user as a security step.
- `pathToFolderWithCsvFiles`: Path to the CSV file containing user data. Can be absolute or relative to the OJS root directory.

Optional flags (must be placed before the `users`/`issues` positional argument):
- `--sendWelcomeEmail`: Send welcome emails to imported users. The sender email will be the user retrieved by the username on the CLI command. No emails are sent when combined with `--dry-mode`.
- `--dry-mode`: Validate the CSV without persisting any data. See [Dry Mode](dry-mode.md).

Example:
```bash
php tools/importExport.php CSVImportPlugin --sendWelcomeEmail users admin /path/to/folder_with_csv_user_files
```

## Importing Issues

To import issues from a CSV file, use the following command:

```bash
php tools/importExport.php CSVImportPlugin [--dry-mode] issues [username] [pathToFolderWithCsvFiles]
```

Parameters:
- `username`: The username of a valid Journal manager. This username is used to validate that the command is running by a valid user as a security step.
- `pathToFolderWithCsvFiles`: Path to the CSV file containing issue data. Can be absolute or relative to the OJS root directory.

Optional flags (must be placed before the `issues` positional argument):
- `--dry-mode`: Validate the CSV without persisting any data. See [Dry Mode](dry-mode.md).

Example:
```bash
php tools/importExport.php CSVImportPlugin issues admin /path/to/folder_with_csv_issue_files
```

When the imported articles have DOIs, the import writes a DOI URL file into the same folder as the CSV files and prints its path:

```
DOI URL file created: /path/to/folder_with_csv_issue_files/doi_urls_2026-12-22_134345.txt. It lists 27 DOI(s), each with the URL of the article it belongs to.
```

Each line has a DOI and the URL of its article page. The URLs use `base_url` from `config.inc.php`, or the journal's own `base_url[journalPath]` when one is set. See [The DOI URL file](web-interface.md#the-doi-url-file) for the format. A new file is created on every import, so earlier ones are not overwritten, and its `.txt` extension keeps the next import from reading it as an issues CSV. With `--dry-mode`, no file is written; the report says where it would be created and how many DOIs it would list.

## Standardizing CSV Columns

To rewrite a CSV so its columns match what the import expects, run this from the OJS installation directory:

```bash
php plugins/importexport/csv/tools/fixCsvColumns.php <issues|users> <csvFile>
```

Parameters:
- `issues|users`: Which import the CSV is for.
- `csvFile`: The CSV to standardize. Can be absolute or relative to the current directory.

The columns are put in the order the import expects, missing columns are added empty and unknown columns are removed. The CSV is rewritten in place, and the original is first saved next to it as `<csvFile>.<date>-<time>.bak`. The script prints a table of the removed and added columns, says when the columns were reordered, and warns about missing required columns. Nothing is changed when the header row repeats a column name or a row doesn't have the same number of values as the header.

The **Standardize CSV** tab of the web interface does the same, but downloads a standardized copy instead of changing the file. See [Web Interface Usage](web-interface.md#standardizing-a-csv).

> **Important Notes**
>
>  - The user obtained through the username will be the same one assigned to the submission files. It's also recommended that a dedicated importUser is created for this purpose with the Author role so that it's separate from existing Journal Manager and editor user accounts.
>  - The last CLI attribute must be the path to the CSV file, and not directly the CSV file itself.
>  - The CSV file and any referenced files (PDFs, images) must be readable by the user running the CLI script.
>  - The script must be executed from the OJS installation directory
>  - Ensure you have proper permissions to execute PHP scripts and access the files
>

[← Prev: Web Interface Usage](web-interface.md) | [README](../README.md) | [Next: CSV Format →](csv-format.md)
