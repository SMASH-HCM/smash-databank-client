# Testing the client

Use a local virtual environment:

```sh
python -m pip install -e ".[dev,ui,secure]"
python -m pytest tests
python -m build
```

The tests use temporary synthetic files and mock or loopback download servers. They do not require real clinical files, developer-specific data-drive paths or databank credentials.

Coverage includes:

- Hidden password entry, credential storage and redaction.
- HTTPS access, safe paths, catalogue validation and compatible schema versions.
- Cohort/category/preprocessing filters and matching landmark files.
- File/folder comments, aligned listings and restricted bulk-download roots.
- Download progress, checksums, cache reuse and missing/changed files.
- Keep/archive/replace updates and the location confirmation.
- Plain/arrow menus, startup status and installed-package entry points.

Packaged application checks cover version/help, menu navigation, credential-vault availability, package/file checksums and exclusion of credentials or data. Live login and small-file tests use a local account only when authorized; credentials are not CI inputs.

Run the full source suite before a release. Native CI verifies application packages on Windows, Linux and both Mac architectures.
