# OJS CSV Import Plugin

This guide will help you use the CSV import plugin in OJS versions 3.3.X, 3.4.X, and 3.5.X. The instructions are similar for each version.

This plugin allows administrators to import users and issues with their associated metadata in CSV format into OJS 3.3.X, 3.4.X, and 3.5.X. This plugin supports both a web interface (GUI) and a command-line interface (CLI).

## Quick Start

### Web Interface

Navigate to **Tools → Import/Export → CSV Import Plugin**. In the **Import** tab, select the import type (Issues or Users), upload your CSV file or a ZIP archive, optionally enable Data Validation Mode, and click **Import**. If your CSV's columns don't match the plugin's, use the **Standardize CSV** tab first to download a copy with the right columns. See [Web Interface Usage](docs/web-interface.md) for details.

### CLI

Import users:

```bash
php tools/importExport.php CSVImportPlugin users [username] [pathToFolderWithCsvFiles] [sendWelcomeEmail]
```

Import issues:

```bash
php tools/importExport.php CSVImportPlugin issues [username] [pathToFolderWithCsvFiles]
```

Standardize a CSV's columns:

```bash
php plugins/importexport/csv/tools/fixCsvColumns.php <issues|users> <csvFile>
```

See [CLI Usage](docs/cli-usage.md) for parameter details and examples.

## Documentation

- [Web Interface Usage](docs/web-interface.md) — standardize and import via the OJS GUI
- [CLI Usage](docs/cli-usage.md) — standardize and import from the command line
- [CSV Format](docs/csv-format.md) — column reference for users and issues CSVs
- [Multi-Locale Support](docs/multi-locale.md) — import articles in multiple languages
- [Article Versions](docs/article-versions.md) — track revisions of the same article
- [Supplementary Files Descriptions](docs/supplementary-files.md) — describe supp files per locale
- [Dry Mode](docs/dry-mode.md) — validate CSVs without persisting
- [Troubleshooting](docs/troubleshooting.md) — common errors and fixes
