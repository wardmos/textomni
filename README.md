# textomni

An Android plain-text editor & PDF viewer.

## Features

- **Plain-text preview & editing**: Open any readable text file to view, edit, and
  save. No extension whitelist (`txt`, `md`, `c`, `go`, `py`, `json`, `yaml`, `log`,
  `conf`, even files with no extension).
- **PDF preview**: View PDFs page by page with scrolling and zoom.
- **Content-based detection**: Sniffs file contents to decide whether a file is plain
  text instead of matching extensions, so binary files (`png`, `mp4`, `out`, ...) are
  rejected automatically.

## Tech stack

- Kotlin + Jetpack Compose
- MVVM, single Activity
- Storage Access Framework (no storage permission required)
- Built-in `PdfRenderer` (no third-party PDF dependency)
- Minimum version: Android 7.0 (minSdk 24)

## Status

🚧 In development. Current MVP: plain-text preview/editing + PDF preview.

## License

[Apache License 2.0](LICENSE) © 2026 wardmos
