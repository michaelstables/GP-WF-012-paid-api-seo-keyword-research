# Changelog

## 1.1.1 - 2026-12-08

- Fixed `source_seed` in the orchestrator: it now holds the seed keyword for each row instead of the run ID.
- Fixed the DataForSEO module's manual test input so it provides `target_location` and `language`.

## 1.1.0 - 2026-08-05

- Rebuilt the package around the full running modular path from the SEO Keyword Research System folder.
- Added the main orchestrator workflow and Google Sheets save module.
- Removed the API-only workflow from the public package so the article can teach orchestration clearly.
- Kept empty utility placeholders and the large experimental DataForSEO test workflow out of the package.
- Re-sanitized public exports to remove credential references and private spreadsheet routing.

## 1.0.0 - 2026-08-03

- Initial public workflow kit release.
- Added main workflow and four required module workflows.
- Removed private credential references from public exports.
- Added installation, customization, troubleshooting, and example files.
