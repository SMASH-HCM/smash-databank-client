# SMASH-HCM Databank Client

Download clinical datasets, cohort summaries, and ECG, MRI and Echo files from the [SMASH-HCM Databank](https://smash-hcm.ucd.ie/databank).

**[Download the app](https://github.com/SMASH-HCM/smash-databank-client/releases/latest)** | **[Request access](https://forms.gle/nNDDBbX8ah15dNcs8)**

## Access

You need an approved databank account. If you do not have one, complete the access request form above. The app also has a **Data Access Request** menu option.

## Install and set up

1. Download the ZIP for your computer: Windows, Mac (Apple Silicon or Intel), or Linux. Choose a stable release unless you want to test a release candidate.
2. Extract the whole ZIP. Keep the executable and its `_internal` folder together.
3. Run `smash-hcm-databank-client.exe` on Windows. On Mac or Linux, open a terminal in the extracted folder and run `./smash-hcm-databank-client`.
4. Choose **Setup > Setup / Change User Login** and enter your databank username and password. Choose the operating system credential vault to remember your login securely.
5. Accept **Check for data updates now?** to retrieve the list of available files.

You only need to set up your login once when using saved credentials.

## Download data

1. Open **Download** and choose the type of data you need.
2. Select the available cohorts, data types or files. Use **Space** to tick multiple items and **Enter** to continue.
3. Review the selected files and total size.
4. Confirm **Download these files to: ...** with **Yes**, or choose **Change location**. Your Downloads folder is suggested initially; the app remembers a confirmed custom location.

Each download shows progress and is checked against its published size and checksum. ZIP files stay zipped; extract them after downloading. Use **Validate > Validate downloaded files** later to check that your files are still present and unchanged.

| Download option | Contents |
|---|---|
| Cohort clinical data | Train/test CSVs, matching landmark files and available preprocessing formats. |
| Cohort data bundles | ECG, MRI and Echo archives grouped by cohort. |
| Cohort event stream datasets | Published event streams grouped by cohort. |
| Cohort summaries | Cohort definitions, summary tables and general landmark tables. |
| Harmonized OMOP PostgreSQL dump (advanced) | A database dump. |
| SMASH-HCM ETL output (advanced) | Published processing outputs and reports. |
| Download specific file(s) / folder | Browse files, select several ZIPs, or download a smaller folder and its contents. |

Grey options explain what is missing, such as login details or files not yet published. The available choices come from the databank's file catalogue (`manifest.json`).

Whole-folder downloads are disabled at the databank root, `zips/`, and `curated/`. Open a smaller folder, such as `curated/FLORENCE/Clinical/`, to download its contents recursively.

## Python option

Python 3.9+ users can install from a source checkout in an activated virtual environment:

```sh
python -m pip install ".[ui,secure]"
python -m smash_hcm_databank_client
```

Python wheel downloads are also included in releases. Use `menu --plain` for a numbered menu.

[Full menu guide](docs/MENU.md) | [Data updates](docs/UPDATES.md) | [All documentation](docs/README.md)
