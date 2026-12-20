# CSV Format

[← Prev: CLI Usage](cli-usage.md) | [README](../README.md) | [Next: Multi-Locale Support →](multi-locale.md)

## Users CSV Format

Sample user CSV files (same columns in every version; the 3.3 and 3.5 files are identical, and 3.4 uses different row values): [OJS 3.3](../examples/3.3/users/users_example.csv), [OJS 3.4](../examples/3.4/users/users_example.csv), [OJS 3.5](../examples/3.5/users/users_example.csv).

Make sure to follow this CSV structure with all headers present, including the non-required ones. It is ok for non-required fields to have no values as long as the header is present.

| Column | Required | Description | Example | Can be updated? |
|--------|----------|-------------|---------|---------|
| journalPath | Yes | Path of the journal | leo | n/a
| firstname | Yes | User's first name | Homer | Yes
| lastname | No | User's last name | Simpson | Yes
| email | Yes | User's email address | homer@example.com | No - keep original
| affiliation | No | User's affiliation | University of British Columbia | Yes
| country | No | Two-letter country code | CA | Yes
| username | Yes | Username for login | hsimpson | No (new users only)
| tempPassword | Yes | Temporary password | temppassword123 | No (new users only)
| roles | Yes | Semicolon-separated list of roles | Reader;Author | No (new users only)
| reviewInterests | No | Semicolon-separated interests | interest one;interest two | Yes
| subscriptionType | No | Subscription type ID | 1 | Yes
| startDate | If subscriptionType is set | Subscription start date (YYYY-MM-DD) | 2023-01-01 | Yes
| endDate | If subscriptionType is set | Subscription end date (YYYY-MM-DD) | 2023-12-31 | Yes
| orcid | No | User's ORCID identifier | 0000-0002-1825-0097 | Yes

### Finding your journalPath

The `journalPath` is the journal's **Path** — the same value that appears in the journal's web address. You can find it in two easy ways:

1. **From the URL:** Open the journal in your browser and look at the address bar. The path is the segment that identifies the journal in the URL — for example, in `https://example.com/index.php/leo/...` the `journalPath` is `leo`.
2. **From the admin area:** Go to **Administration → Hosted Journals**. The list shows a **Path** column next to each journal's name — use that exact value.

- The journal must already exist in OJS; the importer does not create journals.

### Country code

Look for the Country in the following [file](https://github.com/sokil/php-isocodes-db-only/blob/4.0/databases/iso_3166-1.json) and use the two letter-code listed beside 'alpha_2'.

### Username

For **new users**, you can enter a username in the CSV. If you don't, one will be generated automatically upon import. A `username` should not be the same as the `email`. For **existing users** (matched by email), the username is never changed.

### Temporary password

For **new users**, you can enter a temporary password in the CSV. If you don't, one will be generated automatically upon import. If this password is shared with imported users outside of OJS, those users will be able to log in using `tempPassword`. Upon first login, they will be prompted to update their password to their own password preference. For **existing users**, `tempPassword` is ignored — passwords cannot be changed via CSV import.

### Roles

At least one role is mandatory. Fill this field with the role names from the journal's primary locale, even when the journal has more than one language. The importer matches those names only against the primary locale, so a translation used in another language will not be recognized. For the list of default available roles in OJS to select from, navigate to Users & Roles > Roles in your OJS journal or see the reference in the [Learning OJS Guide: Getting to Know Permissions and Role](https://docs.pkp.sfu.ca/learning-ojs/journal-managers/en/users#permissions-roles). Include at least the "Reader" role on each account, written as it appears in the journal's primary locale. That role is the minimum permission level granted to all users.

### Subscription types

The `subscriptionType` column expects the numeric ID of a subscription type that already exists in your journal. Subscription types define the paid access plans readers can purchase — each type has a name, cost, currency, duration, and format (Online, Print, or Print + Online).

#### Finding your subscription type ID

1. **From the admin area:** Go to **Payments → Subscription Types** (requires Manager, Site Admin, or Subscription Manager permissions). The page lists all subscription types for your journal. Click the edit button next to the type you want — the edit form opens. Look at your browser's address bar: you'll see a `typeId` parameter like `.../editSubscriptionType?typeId=3`. That number is your `subscriptionType`.

2. **From the database:** If you have database access, you can query the `subscription_types` table directly:

```sql
SELECT type_id, cost, currency_code_alpha, duration, format
FROM subscription_types
WHERE journal_id = <your-journal-id>
ORDER BY seq;
```

Notes:

- If the ID you provide doesn't exist for that journal, the row is rejected.
- Leave `subscriptionType` empty if the user should not receive a subscription.
- When `subscriptionType` is provided, `startDate` and `endDate` **must also be provided** (format: `YYYY-MM-DD`). All three or none.

### User interests

User interests in the users CSV use a semicolon-separated format:

```
interest one; interest two; another interest
```

- Leading/trailing spaces are automatically trimmed
- Empty values are ignored
- Each interest will be associated with the created user's profile

### ORCID

The ORCID field accepts multiple formats and will be automatically normalized to the standard URL format.

Accepted formats:

- **Full URL**: `https://orcid.org/0000-0002-1825-0097` or `https://sandbox.orcid.org/0000-0002-1825-0097`
- **Dashed format**: `0000-0002-1825-0097`
- **Numeric format**: `0000000218250097`

Notes:

- The last character can be a digit (0-9) or the letter X (checksum character)
- The ORCID checksum is validated during import
- Invalid ORCIDs will cause the row to be rejected
- Leave empty if the user doesn't have an ORCID
- ORCID iDs imported in this manner will appear as “unauthenticated” on the article landing pages. If the ORCID integration is enabled, these ORCID iDs will need to be either authenticated or deleted in order for the article or version to be published.

Examples:

```
https://orcid.org/0000-0002-1825-0097
0000-0001-5109-3700
0000000256781235
```

### Updating user data

It is possible to update certain data for existing OJS users by uploading a CSV via this tool. Specific fields that can be updated are indicated in the table above.

To make such an update:

- Prepare a CSV file following the above format.
- Ensure the existing email is listed for each existing user - this is how the system will identify the user to be updated. For the other fields, only include the values for the fields you want updated, keep the other fields empty.
- Username, password (`tempPassword`), and roles are never changed during an update — even if those columns contain values. Only new users receive a username, password, and role assignments. To reset a password for an existing user, use the OJS user management interface instead.

## Issues CSV Format

Sample issue CSV files: [OJS 3.3](../examples/3.3/issues), [OJS 3.4](../examples/3.4/issues), [OJS 3.5](../examples/3.5/issues).

Make sure to follow this CSV structure with all headers present, including the non-required ones. It is ok for non-required fields to have no values as long as the header is present.

| Column | Required | Description | Example | Notes |
|--------|----------|-------------|---------|-------|
| journalPath | Yes | Path of the target journal | leo | Must exist in the system |
| locale | Yes | Article locale | en_US / en | `en_US` for OJS 3.3; `en` for OJS 3.4 and 3.5. Must be enabled in the journal |
| versionIdentifier | No | Unique identifier for article versions | article-001 | Links versions together. Leave empty for single-version articles |
| version | No | Version number | 1 | Required if versionIdentifier is provided. Must be positive integer |
| articleTitle | Yes | Article title | My Research Paper | Required for version 1, optional for versions > 1 |
| articleSubtitle | No | Article subtitle | A Study of... | Optional |
| articleAbstract | No | Article abstract | This paper examines... | Optional |
| authors | Yes | Author information | See [Authors Format](#authors-format) | Required for version 1, optional for versions > 1 |
| keywords | No | Semicolon-separated keywords | science;research | Optional |
| subjects | No | Semicolon-separated subjects | Biology;Ecology | Optional |
| coverage | No | Coverage information | Global study | Optional |
| categories | No | Semicolon-separated categories | Research Article | Will be created if needed |
| doi | No | Digital Object Identifier | 10.1234/abc123 | Must be valid format |
| coverImageFilename | No | Cover image filename | cover.jpg | Must be in same directory |
| coverImageAltText | No | Alt text for cover | Journal Cover | Required if cover image used |
| submissionFiles | Header required | Private files for the editorial team | notes.pdf;dataset.csv | Optional. Separate file names with semicolons. These files are not public galleys |
| galleyFilenames | No | Semicolon-separated primary galley files | doc.docx;data.xlsx | Optional |
| galleyLabels | No | Labels for primary galleys | DOC;XLS | Must match galleyFilenames count |
| galleyLocales | No | Semicolon-separated locale for each primary galley | en;pt_BR | Optional. Empty uses the row `locale` for every galley. If filled, the count must match `galleyFilenames`, and each value must be a submission locale enabled in the journal. See [Galley locales](#galley-locales) |
| galleyViews | No | Semicolon-separated view counts per galley | 120;45 | Must match galleyLabels count. Each value is a non-negative integer. These counts are saved only for a published article |
| htmlGalley | No | Semicolon-separated HTML galley with dependent files | article.html;style.css;chart.svg | First file must be .html/.htm. See [HTML Galleys](#html-galleys) |
| htmlGalleyLocale | No | Locale of the HTML galley | ar | Optional. One locale, not one per dependent file. Empty uses the row `locale`. Must be a submission locale enabled in the journal |
| suppFilenames | No | Semicolon-separated supplementary files | supplement.pdf;data.csv | Optional |
| suppLabels | No | Labels for supplementary files | Supplement;Dataset | Must match suppFilenames count |
| suppDescriptions | No | Semicolon-separated descriptions for supplementary files | Supplementary analysis;Raw dataset (CSV) | Optional; if provided must match suppFilenames and suppLabels count |
| sectionTitle | Yes | Section name | Articles | Will be created if needed |
| sectionAbbrev | Yes | Section abbreviation | ART | Used if section is created |
| issueTitle | No | Issue title | Vol 1, No 1 (2024) | |
| issueVolume | No | Volume number | 1 | |
| issueNumber | No | Issue number | 1 | |
| issueYear | No | Publication year | 2024 | |
| issueDescription | No | Issue description | Special Edition | Optional |
| issueGalleyFilenames | No | Semicolon-separated galley files for the whole issue | full-issue.pdf;toc.pdf | Optional. Each file must be in the import directory. See [Issue galleys and cover image](#issue-galleys-and-cover-image) |
| issueGalleyLabels | No | Labels for the issue galleys | Full Issue;Table of Contents | Required when `issueGalleyFilenames` is filled. One non-empty label per file |
| issueCoverImage | No | Issue cover image filename | issue-cover.png | Optional. Same rules as `coverImageFilename`: must be in the import directory and be a .gif, .jpg, .png or .webp file |
| issuePublicationDate | No | Issue publication date | 2024-01-01 | Format: YYYY-MM-DD. When provided, sets the issue's publication date. Defaults to the import date if left empty |
| submissionStatus | Header required | Whether readers can see the article | published | Leave empty to publish the article. See [Article status](#article-status) |
| datePublished | Yes | Article date | 2024-01-15 | Format: YYYY-MM-DD. Required for version 1. The same cell is used differently for each article status. See [Article status](#article-status) |
| startPage | No | First page | 1 | See [Pages](#pages) |
| endPage | No | Last page | 15 | Optional. See [Pages](#pages) |
| copyrightYear | No | Copyright year | 2025 | Left empty if not provided |
| copyrightHolder | No | Copyright holder | Public Knowledge Project | Left empty if not provided |
| licenseUrl | No | License URL | https://creativecommons.org/licenses/by/4.0 | Left empty if not provided |
| references | No | Path to references file (.txt) | references.txt | Optional file containing article references |
| username | No | Username of the submission author for this row | jdoe | Overrides the CLI/web user as the submission's assigned user. Must exist in the system |
| funders | No | Semicolon-separated funder data | See [Funders Format](#funders-format) | Requires the Funding plugin to be enabled in the journal |
| supportingAgencies | No | Semicolon-separated supporting agencies | NSF;ESA | Localized field — provide per locale in multi-locale rows |
| articleViews | No | Total view count for the article | 256 | Must be a non-negative integer. This count is saved only for a published article |

### Article status

`datePublished` is required for every article. What that date means depends on `submissionStatus`:

- **Published**, or an empty status: readers can see the article on its issue. `datePublished` is the date the article was published, and it is also the date the article was submitted. `articleViews` and `galleyViews` are saved.
- **Queued**: the article stays in the editorial workflow. Readers do not see it. The issue remains selected on the article. `datePublished` is saved only as the date the article was submitted. The article has no publication date. `articleViews` and `galleyViews` are ignored, and the row is still imported.
- **Scheduled**: same as queued for readers, for `datePublished`, and for those ignored view counts. The article is marked scheduled for its issue.
- Any other word is rejected. That row is listed in the invalid CSV with the status error. The other rows in the file are still imported.
- An issue that contains a published article stays a public issue, and only its published articles appear on the public table of contents.
- An issue with no published article stays a future issue.

### Current issue

After the import, published issues are ordered by year, then volume, then number, newest first. The first issue in that order normally becomes the journal's current issue. The current issue is left unchanged when that first issue came from this import and an issue already in the journal has a later publication date than the imported issues. The issue order is still updated. The comparison uses each issue's publication date (`issuePublicationDate` for issues in the import).

### Article order

After the import, the articles of every issue that received rows are put in order on the issue's table of contents. This covers all the articles in that issue, including those that were already there before the import. It works the same way in OJS 3.3, 3.4 and 3.5.

- Articles are ordered by `startPage`, then by `endPage`. An article with only `startPage` counts as ending on that page, so `5` comes before `5-9`.
- Roman numerals come first, then pages that start with a letter, then pages that start with a number, and articles without pages come last. For example: `i`, `iv`, `A1`, `e9`, `e10`, `1`, `12`, `12a`, `100`.
- Roman numerals are compared by their value (`ix` before `xii`), in upper or lower case. Other pages are compared naturally, so `e9` comes before `e10`.
- A single letter that is also a roman numeral (`i`, `v`, `x`, `l`, `c`, `d`, `m`) is read as a letter when the same issue has a page made of another single letter, such as `a` or `b`. An issue paged `a`, `b`, `c`, `d` is therefore kept in alphabetical order.
- Articles with the same pages, and articles without pages, keep their order: articles already in the issue first, in their current order, then imported articles in the order of their rows in the CSV.
- An order set by hand on the issue's table of contents is replaced by this order the next time rows are imported into that issue.
- A dry run does not change the article order.

The issue "Page Order Examples" (volume 7, number 1) in the sample files shows these rules: [OJS 3.3](../examples/3.3/issues/single_locale_single_version.csv), [OJS 3.4](../examples/3.4/issues/single_version_issues.csv), [OJS 3.5](../examples/3.5/issues/single_locale_single_version.csv). Its rows are listed out of order in the CSV, and after the import the articles appear as `i-ii`, `iii-iv`, `A1-A6`, `1-11`, `12-20`, `21`, then the article without pages.

### Issue galleys and cover image

`issueGalleyFilenames`, `issueGalleyLabels` and `issueCoverImage` belong to the issue, not to the article on the row. They work the same way in OJS 3.3, 3.4 and 3.5.

- Each file in `issueGalleyFilenames` becomes an issue galley, with the label in the same position of `issueGalleyLabels`. For example, `full-issue.pdf;toc.pdf` with `Full Issue;Table of Contents`.
- The galleys and the cover image are saved in the row's `locale`. To add a galley or cover in another language, fill the columns on a row in that locale.
- Several articles in the same issue can repeat these columns. An issue galley is added only once per label and locale, and the first cover image for a locale is kept. Galleys and covers that the issue already has are never replaced.
- A dry run checks the files and labels but does not save anything.

### Finding your journalPath

The `journalPath` is the journal's **Path** — the same value that appears in the journal's web address. You can find it in two easy ways:

1. **From the URL:** Open the journal in your browser and look at the address bar. The path is the segment that identifies the journal in the URL — for example, in `https://example.com/index.php/leo/...` the `journalPath` is `leo`.
2. **From the admin area:** Go to **Administration → Hosted Journals**. The list shows a **Path** column next to each journal's name — use that exact value.

- The journal must already exist in OJS; the importer does not create journals.

### DOIs

Only fill in the `doi` column if the article was **already published with a DOI assigned to it** (for example, it was previously hosted on another platform that minted the DOI). Enter that existing DOI exactly as it was registered.

- If your journal does **not** yet use DOIs and you are just starting out, **leave this column empty**. After migration you can enable and configure DOIs under **Settings → Distribution** (set your DOI prefix and pattern there), then open the **DOIs** page in the main menu and use its bulk **Assign** action to **batch-assign DOIs** to your articles at once. Letting OJS generate them keeps your DOIs consistent and avoids duplicates.
- Do **not** invent DOIs to fill the column — an unregistered DOI will not resolve.

### Sections and categories

These describe how your content is organized in the journal. If a section or category named here does not exist yet, the importer creates it for you.

- **`sectionTitle` / `sectionAbbrev`** — Sections are the divisions a journal uses to organize an issue's table of contents (for example `Articles`). You can see and manage your journal's sections under **Settings → Journal → Sections**. If the `sectionTitle` you provide does not match an existing section, the importer creates a new one, using `sectionAbbrev` as its abbreviation. To translate a section's title, repeat the same `sectionAbbrev` in the rows of the other locale with the translated `sectionTitle`; see [Sections in several locales](multi-locale.md#sections-in-several-locales).
- **`categories`** — Categories are an optional way to group submissions across the journal. You can see and manage them under **Settings → Journal → Categories**. Provide one or more as a semicolon-separated list; any category that does not exist yet is created during import.
- If you only need a simple table of contents, set `sectionTitle` (e.g. `Articles`) and leave `categories` empty.

### Authors Format

The `authors` column holds one or more authors. Each author is a comma-separated list of **six subfields** in this order:

| Position | Subfield | Required | Maps to in OJS |
|----------|----------|----------|----------------|
| 1 | Given name | Yes | Author given name |
| 2 | Family name | No | Author family name |
| 3 | Email | No | Author email |
| 4 | ORCiD | No | Author ORCiD |
| 5 | Affiliation | No | Author affiliation (institution name) |
| 6 | Biography | No | Author biography |

#### Multiple authors

Separate author entries with a semicolon (`;`). A semicolon inside double quotes belongs to that author entry (for example, text in the biography).

#### Commas inside a subfield

Wrap the subfield in double quotes so commas are not treated as subfield separators. This applies to **affiliation** and **biography** (and any other subfield). Without quotes, each comma starts the next subfield; extra segments after biography are not imported. When the whole `authors` cell is quoted in the CSV file, escape inner quotes by doubling them (`""`), as in standard CSV.

#### Email

If email is empty, the importer uses the journal's **primary contact email** for that author.

#### Affiliation

The affiliation subfield is the institution named on the author. One institution is a single name. If that name contains commas, wrap the affiliation in double quotes.

#### Multiple affiliations

When an author belongs to more than one institution, list every institution in the same affiliation subfield and separate them with `|`. Quote the affiliation when any institution name contains a comma.

```
E.M.,Joyce,,,"Faculty of Biology, Ludwig-Maximilians-Universität München, 80638 Germany|Australian Tropical Herbarium, James Cook University, Cairns 4870, Queensland, Australia"
```

What you see after the import depends on the OJS version:

- **OJS 3.5:** Each institution is added as its own affiliation. When you edit the contributor, you see one row per institution. A recognized institution name can be linked to that institution's record.
- **OJS 3.3 and 3.4:** An author has one affiliation box. The same list stays in that box, with a semicolon between institutions instead of `|`.

An affiliation with no `|` is stored as that one institution on every version.

#### Biography

Optional sixth subfield. Wrap in double quotes when the text contains commas.

Single author, all subfields:

```
John,Doe,john@example.com,0000-0002-1825-0097,University of Example,A short bio.
```

Two authors:

```
John,Doe,john@example.com,,University of Example;Jane,Smith,jane@example.com,0000-0002-1694-233X,Another University,
```

Affiliation and biography with commas (quoted affiliation and biography):

```
Maria,Santos,maria@example.edu,,"Technical University of Lisbon, Department of Computer Science","Studies forecasting, including LSTM models."
```

Affiliation and biography with commas (must be quoted):

```
Alex,Rivera,alex.rivera@example.edu,,"Northwind Herbarium, Example University branch","P.O. Box 1000, 1000 AA Sample City, Exampleland"
```

#### Skipping empty subfields

If you want to set affiliation (or biography) but leave email and ORCiD empty, keep the commas for the skipped positions:

```
Maria,Silva,,,University of Example,
```

The `,,,` leaves email (position 3) and ORCiD (position 4) empty; `University of Example` is affiliation.

**Common mistake:** `Maria,Silva,University of Example` puts `University of Example` in the **email** field (position 3). Use `Maria,Silva,,,University of Example` instead.

### ORCiD input options

You may provide the ORCiD in any of the following forms:

- Full URL: `https://orcid.org/0000-0002-1825-0097`
- Hyphenated ID: `0000-0002-1825-0097`
- Digits only: `0000000218250097`

Notes:

- The system normalizes the value to the canonical URL form `https://orcid.org/0000-0000-0000-0000`
- The last character may be `X` (checksum), e.g., `0000-0002-1694-233X`
- Invalid formats are ignored without blocking the import

### Funders Format

The `funders` field accepts a semicolon-separated list of funders. Each funder uses commas to separate its fields, and a pipe character (`|`) to separate multiple awards for the same funder:

```
FunderName,FunderIdentification,Award1|Award2;FunderName2,FunderIdentification2,Award3
```

- Funders are separated by `;`
- Funder fields are separated by `,`
- Multiple awards for the same funder are separated by `|`
- `FunderName` is required; `FunderIdentification` and awards are optional

Examples:

```
"National Science Foundation,https://doi.org/10.13039/100000001,NSF-1234|NSF-5678"
"European Space Agency,https://doi.org/10.13039/501100000844,"
"Some Funder,,"
```

Validation:

- The Funding plugin must be enabled in the journal — rows with funder data are rejected otherwise
- When the Funding plugin's `enableGrantIdValidation` setting is on, each `FunderIdentification` (when provided) must be a Crossref Funder Registry DOI matching `https://doi.org/10.13039/...`
- Rows that fail funder validation are written to the `invalid_*.csv` file

### HTML tags in metadata

When preparing article metadata, you can include the same HTML tags as those allowed in your installation's configuration. By default, the allowed tags in OJS 3.3/3.4/3.5 metadata other than article title are as follows:
- allowed_html:	`a[href|target|title],em,strong,cite,code,ul,ol,li[class],dl,dt,dd,b,i,u,img[src|alt],sup,sub,br,p`

Additionally, starting in OJS 3.4/3.5, it is possible to include the following HTML tags in the title (these are not available in OJS 3.3):
- allowed_title_html: `b,i,u,sup,sub`

All other tags would be stripped. Note these restrictions only apply to HTML tags in article metadata and other web content, they do not apply to HTML tags used within HTML galleys.

### Locales

For an import into OJS 3.3, see the [OJS 3.3 locales table](localesTable/ojs-33-locales.md). For an import into OJS 3.4, see the [OJS 3.4 locales table](localesTable/ojs-34-locales.md). For an import into OJS 3.5, see the [OJS 3.5 locales table](localesTable/ojs-35-locales.md).

### Pages

`startPage` and `endPage` are optional. They are written together into the publication's pages field.

- When both are filled, the value is saved as `startPage-endPage` (for example, `1-15`).
- When only `startPage` is filled, that value is saved on its own, with no hyphen (for example, `12`).
- When only `endPage` is filled, or both are left empty, the pages field is left empty.

These fields are not localized. The same page values apply to every locale of the article.

The pages also set the order of the articles in their issue. See [Article order](#article-order).

### Galley locales

`galleyLocales` sets the locale of each file in `galleyFilenames`, in the same order. On OJS 3.3 use codes such as `en_US` and `pt_BR`. On OJS 3.4 and 3.5 use `en` and `pt_BR`.

- Leave the cell empty and every galley uses the row's `locale`. An empty cell is valid even when the row has several galley files.
- When the cell is filled, provide one locale per galley file. Each locale must be enabled for submissions in the journal, the same check used for the article `locale` column.
- The article locale and a galley locale can differ. An article with `locale` `en` and `galleyLocales` `pt_BR` is an English article with a Brazilian Portuguese galley.
- `htmlGalley` is not part of this list. Its locale is `htmlGalleyLocale`. Supplementary files use the article `locale`.

### HTML Galleys

The `htmlGalley` column imports an HTML file as a galley, optionally bundled with dependent files such as CSS, JavaScript, SVGs, or images.

**Format:** Semicolon-separated values — the first entry is the HTML galley, and all following entries are dependent files:

```
htmlFile.html;dependentFile1.css;dependentFile2.svg;dependentFile3.js
```

**Rules:**

- The **first file** must be the HTML galley and must have a `.html` or `.htm` extension
- All remaining files are treated as dependent files. They do not receive their own locale
- `htmlGalleyLocale` sets the locale of that one HTML galley. Leave it empty to use the row's `locale`. When it is filled, it must be a single submission locale enabled in the journal, the same check used for the article `locale` column
- The article locale and the HTML galley locale can differ. An article with `locale` `en` and `htmlGalleyLocale` `ar` is an English article whose HTML galley is Arabic, when the journal has both locales enabled for submissions
- Files should live in the same directory as the CSV (or a subfolder), referenced via relative path from the CSV directory

```
galleys/article.html;galleys/styles.css;galleys/chart.svg
```

**Example:**

```
htmlGalley: article.html;styles.css;chart.svg;app.js;logo.png
```

**Combining with regular galleys:** The `htmlGalley` and `galleyFilenames` columns can both be used in the same row. The HTML galley always receives the label `HTML`. `galleyLocales` applies only to `galleyFilenames`, and `htmlGalleyLocale` applies only to the HTML galley. If `galleyViews` is provided, it must include a count for the HTML galley — dependent files do not count toward the view count entries.

#### Known limitation

Relative paths inside the HTML file itself (e.g., `<link href="styles.css">`) are not resolved at import time. When a reader downloads the galley, they receive the raw HTML file — there is no URL routing to serve the dependent files within the reader view.

#### Dependent file types

Any file type is accepted for dependent files (CSS, SVG, PNG, JPEG, JS, fonts, etc.). Only the first file is required to be `.html` or `.htm`.

## Import File Structure

When importing issues, it's important to keep all issue assets in the same directory as the CSV file, so you just need to pass the asset names instead of a path for the asset. Here's an example of the recommended structure for your import ZIP archive:

```
import_directory/
├── users.csv
├── issues.csv
├── article.pdf
├── article2.pdf
├── presentation.pptx
├── supplement.pdf
├── data.xlsx
├── supplementary_data.csv
├── cover.jpg
```

If you put files inside a subfolder, you will need to make sure that the CSV points to the file's relative path (e.g., <em>galleys/article.pdf</em>).

For user imports, you can upload a single CSV file directly without zipping. If you have multiple CSV files, bundle them into a ZIP archive following the same structure rules described above.

[← Prev: CLI Usage](cli-usage.md) | [README](../README.md) | [Next: Multi-Locale Support →](multi-locale.md)
