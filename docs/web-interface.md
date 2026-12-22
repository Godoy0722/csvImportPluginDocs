# Web Interface Usage

[README](../README.md) | [Next: CLI Usage →](cli-usage.md)

The plugin page at **Tools → Import/Export → CSV Import Plugin** has two tabs:

- **Standardize CSV** fixes the columns of a CSV before you import it.
- **Import** imports issues and users.

## Standardizing a CSV

The import reads each column by its position, so a CSV with extra, missing or reordered columns puts values into the wrong fields. The **Standardize CSV** tab rewrites a CSV so its columns match what the import expects:

1. Open the **Standardize CSV** tab.
2. Upload a single CSV file (not a ZIP).
3. Select the import type the CSV is for (**Issues** or **Users**).
4. Click **Standardize CSV**.

A standardized copy downloads right away as `<yourFile>_standardized.csv`, and your original file is not changed. In the copy:
- The columns are in the order the import expects.
- Missing columns are added, empty.
- Unknown columns are removed. A removed column that had values is marked with `*`, and its values are still in your original file.

The page then shows the import type, a table of the removed and added columns, and a note when the columns were reordered. If required columns were missing, a warning lists them: they were added empty, so fill them in on each row before importing.

The tool refuses a CSV whose header row repeats a column name, or whose rows don't have the same number of values as the header. Fix those first, then try again.

The same tool is available from the command line. See [CLI Usage](cli-usage.md#standardizing-csv-columns).

## Importing

1. Prepare the CSV file for issue or user import in accordance with the [CSV preparation instructions](csv-format.md).
2. Open the **Import** tab.
3. Select the import type (**Issues** or **Users**).
4. Upload your CSV file or a ZIP archive containing CSV files and associated assets.
5. Optionally enable **Data Validation** to validate without persisting changes. More on the [Data Validation mode here](dry-mode.md).
6. Optionally enable **Send Welcome Email** (visible only for user imports).
7. Click **Import**.

When using a ZIP file for issue imports, place your CSV files along with any referenced assets (cover images, PDF files, supplementary files) either at the root of the archive or inside a single folder. If the ZIP contains exactly one folder and no CSV files at the root, that folder will be used automatically.

After the import completes, the interface displays a summary with:
- Import type and whether Data Validation mode was used
- Number of files processed
- Total, successful, and failed row counts
- Download links for any `invalid_*.csv` files containing rejected rows
- For issue imports, a note about the [DOI URL file](#the-doi-url-file)

### The DOI URL file

When an issue import creates articles that have a DOI, the browser downloads a file named `doi_urls_<date>_<time>.txt` as soon as the import finishes. It has one line for each DOI, with the DOI and the URL of the article page it belongs to, separated by a comma:

```
10.1234/abc123,https://journal.example.org/index.php/myjournal/article/view/69
10.1234/abc124,https://journal.example.org/index.php/myjournal/article/view/70/version/71
```

The URL starts with the address you are using to reach the site, so a file made on a test server points at the test server. A DOI that belongs to an older version of an article points at that version's page. Only rows that were imported are listed, and each DOI is listed once.

With **Data Validation** on, nothing is downloaded. The summary says how many DOIs the file would list after a real import, or that no file would be created because none of the articles has a DOI.

> If you receive any errors, see the [Troubleshooting page](troubleshooting.md) for common issues and solutions.

> **Note:** The same CSV format rules, multi-locale support, article versioning, and Data Validation mode behavior described in the sections below apply equally to both the web interface and the CLI.

[README](../README.md) | [Next: CLI Usage →](cli-usage.md)
