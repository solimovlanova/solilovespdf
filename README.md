# solilovespdf

A self-hosted PDF workbench. Drop a file, pick an action, get the result. No accounts, no database, no analytics.

Files are processed on your own server and kept only in RAM. The processing container has no route to the internet, and the app checks this and shows it in the UI.

## Tools

- Markdown to PDF, with 7 themes and a live preview
- PDF to Markdown, with OCR for scanned pages
- Word, ODT, RTF, PowerPoint and Excel to PDF
- Merge PDFs, Office files and images
- Organize pages: reorder, rotate, delete, split, extract

## Stack

FastAPI, React 19, TypeScript, Docker Compose, nginx, Terraform (AWS).

## Licence

MIT, see [LICENSE](LICENSE).

## Releases

Releases are created automatically when commits land on the main branch. Use messages like `feat: ...` (minor), `fix: ...` (patch) or `feat!: ...` (major). Versions are tagged `vX.Y.Z`. `docs:`, `chore:`, `ci:` and `test:` do not release.
