# Checking for data updates

On startup, the app checks the server and any saved login. After successful access, it asks **Check for data updates now?**

- **Yes** checks the published file catalogue and offers updates to tracked downloads.
- **No** opens the menu without downloading a new catalogue or data files.

You can run the same check from **Setup > Check for data updates**. New files that you have never downloaded remain available through **Download**; the app does not download the whole databank automatically.

## Updating downloaded files

1. Select the offered updates or missing files to repair.
2. Choose what to do with the previous versions:
   - **Archive:** keep a verified copy in the download directory's `archive/` folder.
   - **Keep:** leave the previous files in place.
   - **Replace/delete:** remove the tracked previous files after the replacements pass verification.
3. Confirm the download location with **Yes / No / Change location**.

The replacement is downloaded and verified before the previous file is retired. Failed downloads leave the previous files available. Locally modified files can be kept or archived; replacement deletion is refused. A locked file stays in place with a cleanup notice.

## What the check verifies

The catalogue uses each file's SHA-256 and byte size to identify changes. A quick startup check also detects missing files or changed sizes. Use **Validate** to rehash complete local files.

An unchanged catalogue prints **Checking Databank manifest ... SUCCESS**. If a new catalogue is invalid or cannot be retrieved, the last valid cache and existing downloads are retained. Once a download location is confirmed, a convenient copy of `manifest.json` is saved there.

Updated comments or tags do not require the underlying data to be downloaded again when its size and checksum are unchanged. Catalogue schema version and data release are separate; schema 1.0 can describe many data releases. Publishers can use a stable `artifact_id` to track a file across versioned paths. See [Manifest guide](MANIFEST.md).

## Application updates

The update prompt checks **databank files**, not the executable. Download a new application ZIP from this repository's Releases page and extract it into a new folder. Saved login and download-location settings remain available.
