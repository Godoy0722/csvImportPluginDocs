# Multi-Locale Support

[← Prev: CSV Format](csv-format.md) | [README](../README.md) | [Next: Article Versions →](article-versions.md)

The CSV import plugin supports importing articles in multiple languages, allowing journals to publish content for international audiences. This feature enables you to create articles with content in different locales while maintaining proper relationships between translations.

## How Multi-Locale Works

The multi-locale system uses three key fields to manage article translations:

- **versionIdentifier**: Links all versions of an article together
- **version**: Indicates the version number
- **locale**: Specifies the language/locale of the content (e.g., `en`, `pt_BR`, `fr_CA`)

When you provide multiple CSV rows with:
- Same `versionIdentifier`
- Same `version`
- Different `locale`

The system will:
1. Detect that you're adding a translation to an existing publication
2. Update the existing publication with the new locale data
3. Preserve all existing data in other locales

## Multi-Locale Management Rules

1. **Locale Codes**:
   - Must match locales enabled in your journal settings
   - Common examples: `en` (English), `pt_BR` (Brazilian Portuguese), `fr_CA` (Canadian French)
   - Must be validated by the server before import

2. **Required Fields for Multi-Locale**:
   - First locale import (base): Requires ALL mandatory fields (`journalPath`, `locale`, `articleTitle`, `authors`, `datePublished`)
   - Additional locale imports: Only require `versionIdentifier`, `version`, and `locale` (you can include other fields you want to translate)
   - Fields not provided will remain empty for that locale (they won't inherit from other locales), with the exception of the coverImage, which if not passed on a second locale but present on the first one, will inherit it from the first one.
   - An additional locale stays in the issue of its first-locale row. Its `issueTitle` and `issueDescription` are saved as that issue's translation, so a translated issue title does not create a second issue.

3. **Localized Fields**:
   The following fields support multi-locale data:
   - `articleTitle`
   - `articleSubtitle`
   - `articleAbstract`
   - `coverage`
   - `copyrightHolder`
   - `keywords`
   - `subjects`
   - `categories` (category titles)
   - `supportingAgencies`
   - Author names (`givenName`, `familyName`)
   - Author affiliations
   - `issueTitle`
   - `issueDescription`
   - `issueGalleyFilenames` and `issueGalleyLabels` (the issue galleys are saved in that row's `locale`)
   - `issueCoverImage` (one issue cover per locale)
   - `sectionTitle` and `sectionAbbrev` (see [Sections in several locales](#sections-in-several-locales))

4. **Non-Localized Fields**:
   These fields are shared across all locales:
   - `copyrightYear`
   - `licenseUrl`
   - `doi`
   - `datePublished`
   - `issuePublicationDate`
   - `startPage` and `endPage`
   - File attachments (galleys and supplementary files)
   - `galleyLocales` (the language of each galley file; an empty cell uses that row's `locale`)
   - `htmlGalleyLocale` (the language of the HTML galley; an empty cell uses that row's `locale`)

1. **Import Order**:
   - Always import the primary/default locale first
   - Then add additional locales in subsequent rows
   - You can import all locales in a single CSV file

2. **Consistency**:
   - Keep `versionIdentifier` and `version` consistent across locales

4. **Validation**:
   - The system validates that `identifier` + `version` + `locale` is unique
   - Duplicate combinations will be rejected with error message
   - Check the `invalid_[filename].csv` file for any failed rows

## Multi-Locale Best Practices

1. **Import Order**:
   - Always import the primary/default locale first
   - Then add additional locales in subsequent rows
   - You can import all locales in a single CSV file

2. **Consistency**:
   - Keep `versionIdentifier` and `version` consistent across locales

4. **Validation**:
   - The system validates that `identifier` + `version` + `locale` is unique
   - Duplicate combinations will be rejected with error message
   - Check the `invalid_[filename].csv` file for any failed rows

## Important Multi-Locale Notes

- All locales for a version share the same publication ID
- Readers can switch between available locales in the frontend
- Categories can have different titles per locale
- Author names and affiliations can be provided in multiple locales
- Keywords and subjects are stored per locale
- Non-localized fields (DOI, dates, etc.) remain the same across all locales
- Files (galleys, supplementary) are shared across all locales
- A galley keeps the locale from `galleyLocales` on the row that creates it. Leave that cell empty to use the article `locale` of that row. A later locale row does not change the galley's locale
- The HTML galley keeps the locale from `htmlGalleyLocale` on the row that creates it. Leave that cell empty to use the article `locale`. Dependent files are not given a locale


## Sections in several locales

A section is identified by its `sectionAbbrev`. To give a section a title in another language, use the **same `sectionAbbrev`** in each locale's row and write the translated `sectionTitle`:

| locale | versionIdentifier | sectionTitle | sectionAbbrev |
|---|---|---|---|
| en | bio-001 | Biology | BIOL |
| pt_BR | bio-001 | Biologia | BIOL |

The first row creates the section `Biology` (`BIOL`). The `pt_BR` row finds it by `BIOL` and adds `Biologia` as its Portuguese title, so the journal has one section with both titles instead of two sections.

- The translation is added only when the section has no title in that locale yet. A section that already has a title in that locale keeps it.
- A different `sectionAbbrev` means a different section, even if the titles are translations of each other.
- Leaving both `sectionTitle` and `sectionAbbrev` empty in an additional locale row keeps the article in the section of its first-locale row, without adding a translated title.
- To see the titles of each language, enable the language for **Forms** under **Settings → Website → Setup → Languages**. The section form then shows a title field per language.

For a comprehensive example of multi-locale articles with versions, see [OJS 3.3](../examples/3.3/issues/multi_locale_single_version.csv), [OJS 3.4](../examples/3.4/issues/comprehensive_locale_version.csv), and [OJS 3.5](../examples/3.5/issues/multi_locale_single_version.csv).

## ORCiD in Multi-Locale and Multi-Version

- Multi-Locale: ORCiD is non-localized. When importing another locale for the same version, if an ORCiD is provided in that row, it updates the existing author matched by email. If omitted, the existing value is preserved.
- Multi-Version: If the `authors` field is empty for a new version, authors (including ORCiD) are cloned from the previous version. If authors are provided, the ORCiD is read per author (as above) and saved for that version.

[← Prev: CSV Format](csv-format.md) | [README](../README.md) | [Next: Article Versions →](article-versions.md)
