# Using the client

## First use

Download and extract the application ZIP, then run the executable. Keep its `_internal` folder beside it. Python installations can run `python -m smash_hcm_databank_client`.

If you need an account, choose **Data Access Request** to open the access form. Once your account is approved:

1. Open **Setup > Setup / Change User Login**.
2. Enter your databank username and password (or app password).
3. Choose the operating system credential vault to save the login securely. Session-only access is also available. Saving to `.env` is optional plaintext storage, not encryption.
4. Accept the update check to retrieve the file catalogue.

The status table shows connectivity, verified login, download location and catalogue version. The app checks connectivity and saved login details before displaying it.

## Main menu

- **Setup:** change login, check the connection, retrieve the catalogue, select a download location, or check for data updates.
- **Download:** choose available data and files.
- **Validate:** check downloaded files, compare an existing folder with the catalogue, or validate a local catalogue or database dump.
- **Data Access Request:** open the account request form.
- **Exit:** close the app.

Use Up/Down to move and Enter to select. Space ticks multiple items in checkbox lists. Ctrl+C cancels. `menu --plain` provides numbered choices; enter comma-separated numbers for multiple selections.

## Download options

| Option | What to select |
|---|---|
| Cohort clinical data | Variable set, cohort(s) and published preprocessing formats, such as baseline or history-730d. Matching landmark files are included when tagged with the same selection. |
| Cohort data bundles (MRI / Echo / ECG) | Cohort(s), then available data types. |
| Cohort event stream datasets | Published variables, cohort(s) and any available preprocessing formats. |
| Cohort summaries | Cohort definitions, summaries and general landmark tables. |
| Harmonized OMOP PostgreSQL dump (advanced) | A published database release. |
| SMASH-HCM ETL output (advanced) | Specific processing outputs and reports. |
| Download specific file(s) / folder | Browse the catalogue and choose individual files, multiple ZIPs or a smaller folder. |

Only published combinations are available. The app downloads files as supplied; selecting a format does not generate a new dataset or process the contents.

The browser shows aligned filenames, sizes and optional comments. At the databank root, `zips/`, and `curated/`, whole-folder downloads are disabled. Open a narrower folder such as `curated/FLORENCE/Clinical/` for **Download files in this folder** or **Download this folder and all subfolders**. All paths must appear in the catalogue.

Review the file list and total size, then answer **Download these files to: ...**:

- **Yes:** start downloading.
- **No:** cancel without transferring files.
- **Change location:** choose another folder, then confirm.

Your operating system Downloads folder is the initial suggestion. Confirmed custom locations are remembered. Progress shows bytes, percentage, speed and estimated time remaining. Successfully downloaded files are checked by size and SHA-256; failures are reported individually and verified cached files can be reused on retry. Archives are not extracted automatically.

## Validate files

Choose **Validate > Validate downloaded files** to check tracked files for missing or changed bytes. You can also compare an existing directory against the catalogue. A local PostgreSQL dump can be selected and checked by signature and checksum; this does not restore the dump or validate its database contents.

## Troubleshooting

- **Grey download option:** read the reason beside it. Configure a login and retrieve the catalogue; some data categories may not be published yet.
- **Login failed / HTTP 401:** check your username and password or app password.
- **HTTP 403:** your account may not have access to the selected data.
- **HTTP 404:** the requested file or folder is missing or unavailable to your account. Refresh the catalogue and retry.
- **Connection failed:** check your internet/VPN connection and server availability.
- **Missing or changed download:** use Validate, then download the selected file again.

See [Data updates](UPDATES.md) for updated-file choices and [Manifest guide](MANIFEST.md) for catalogue fields.
