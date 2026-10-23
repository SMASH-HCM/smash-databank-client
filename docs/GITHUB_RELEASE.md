# Building and publishing releases

The repository is [SMASH-HCM/smash-databank-client](https://github.com/SMASH-HCM/smash-databank-client). The application and command are named `smash-hcm-databank-client`.

## Automatic release candidates

Each push to `main` runs tests and builds native Windows, Linux, Apple Silicon Mac and Intel Mac packages, plus a Python wheel and source package. Successful jobs publish a uniquely tagged prerelease with checksums. Candidates do not replace the latest stable release.

For example, source version `0.14.1`, run 42 and commit `abcdef0...` produce tag `v0.14.1-rc.42.abcdef0`. Candidate packages identify themselves as `0.14.1rc42`. Review the Actions results and test the candidate on your intended platforms.

## Publish a stable release

The stable tag must match the versions in `pyproject.toml` and `src/smash_hcm_databank_client/__init__.py`.

1. Choose the reviewed source commit. For a candidate, use the commit recorded by its release tag.
2. Create and push the matching stable tag. For source version 0.14.1, replace `<reviewed-commit>` below with its actual commit ID:

   ```sh
   git tag -a v0.14.1 <reviewed-commit> -m "SMASH-HCM Databank Client 0.14.1"
   git push origin v0.14.1
   ```

3. Open **Actions > Prepare draft release > Run workflow**. Select `main` for the workflow and enter `v0.14.1` as the tag.
4. Wait for the builds and checks to pass. The workflow creates a draft prerelease with all packages attached.
5. Review the draft under **Releases**, check the assets, and test a downloaded package.
6. Uncheck **This is a pre-release**, select **Set as latest release**, and publish.

The draft should have four platform ZIPs, one Python wheel, one Python source archive, and a `.sha256` file for each: twelve uploaded assets. GitHub also provides its own source-code downloads.

Copying candidate assets into a stable release retains their internal `rc` version. The stable workflow rebuilds the reviewed source with its stable version instead. Do not move published tags or overwrite released assets. Publish corrections under a new version.

## Build locally

Use a local virtual environment on the target operating system and CPU architecture:

```sh
python -m venv .venv-build
# Activate the environment for your OS, then:
python -m pip install -e ".[binary,dev]"
python -m pytest tests
python tools/build_binary.py --out dist/binary
```

The builder produces a folder-mode application ZIP with the Python runtime, menu and credential-vault support. Extract the whole ZIP and keep `_internal` beside the executable. It also creates archive/file checksums, build information and dependency license notices. Existing output destinations are not overwritten.

Application builds contain no credentials, clinical data or local settings. Platform packages must be built and tested on their native platforms. Mac packages are unsigned and not notarized. The workflow stops at a draft for stable releases so the assets can be reviewed before publication.

For Python-only packages, install the development extras and run `python -m build`. Use the wheel in a local environment; from a checkout, `python -m pip install ".[ui,secure]"` provides the menu and OS credential-vault integration.
