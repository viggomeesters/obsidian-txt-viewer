<p align="center">
  <img src="assets/hero.svg" alt="TXT Viewer" width="100%">
</p>

<p align="center">
  <a href="https://github.com/viggomeesters/obsidian-txt-viewer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/viggomeesters/obsidian-txt-viewer?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-green?style=flat-square"></a>
  <img alt="Minimum app version 1.5.0+" src="https://img.shields.io/badge/minimum-1.5.0%2B-7c3aed?style=flat-square">
  <img alt="Read-only" src="https://img.shields.io/badge/mode-read--only-0f766e?style=flat-square">
</p>

# TXT Viewer

TXT Viewer is a read-only plugin for inspecting `.txt` files with line numbers, search navigation, filtering, line-ending warnings, and large-file guards.

It is not a text editor. It is built for quick inspection of plain text exports, AI output, notes from other systems, and generated files where opening a raw text file is not enough context.

![TXT Viewer preview](assets/screenshot.svg)

## Features

- Opens `.txt` files in a dedicated view.
- Shows stable line numbers.
- Supports soft wrap on/off.
- Searches within the file and navigates between matching lines.
- Offers a filter mode that shows only matching lines while preserving original line numbers.
- Shows line count, character count, byte count, line-ending type, wrap status, filter status, and render cap status.
- Reports mixed line endings and possible binary content.
- Refreshes the file after external changes.
- Renders large files with caps to keep the view responsive.
- Stays read-only by design: it never writes back to text files.

## Large files

TXT Viewer renders the first 10,000 lines in normal text mode. Filter mode renders the first 1,000 matching lines. Additional lines are counted and reported in the status or warning area.

## Privacy and security

TXT Viewer does not make network requests and does not send vault content to external services. It does not use the system clipboard. It reads files through the vault API and renders a local view.

## Why read-only?

Plain text looks simple, but editing still creates risk around encodings, line endings, generated output, and accidental changes. TXT Viewer intentionally avoids writing to disk in v0.1.

## Installation

### Community plugin directory

Install from the [Obsidian Community directory](https://community.obsidian.md/plugins/txt-viewer) or search for TXT Viewer in Settings → Community plugins → Browse.

### Manual installation

1. Download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/viggomeesters/obsidian-txt-viewer/releases/latest).
2. Create this folder in your vault: `.obsidian/plugins/txt-viewer/`.
3. Put the downloaded files in that folder.
4. Reload the app.
5. Enable **TXT Viewer** in **Settings -> Community plugins**.

### BRAT installation

For beta testing, install the plugin with [BRAT](https://github.com/TfTHacker/obsidian42-brat) using this repository URL:

```text
https://github.com/viggomeesters/obsidian-txt-viewer
```

## Usage

Open any `.txt` file in your vault. The file opens with TXT Viewer.

Use the toolbar to:

- search inside the file
- move to the previous or next matching line
- switch between full text and filtered lines
- toggle soft wrap
- refresh the file after external changes

## Development

```bash
npm install
npm run build
npx tsc --noEmit
npm test
```

For local development, copy or symlink this repository into `.obsidian/plugins/txt-viewer/` inside a test vault.

## Release process

Community plugin files are installed from GitHub releases. Releases are made by the maintainer with a local script that builds from a clean clone of `main`:

1. Update `manifest.json`, `package.json`, `package-lock.json`, `versions.json` and `CHANGELOG.md`, and merge that to `main`.
2. Dry run: `./scripts/release-local.sh <version> --dry-run` checks the version and the changelog section, runs `./scripts/check.sh` and prints the checksums, without tagging or publishing.
3. Release: `./scripts/release-local.sh <version>` creates a tag that exactly matches `manifest.json.version` and publishes `main.js`, `manifest.json`, `styles.css` and `SHA256SUMS.txt` as release assets.

Details are in [CONTRIBUTING.md](CONTRIBUTING.md). Releases are built locally, so they carry checksums but no build attestation.

## Community directory

TXT Viewer is listed in the [Obsidian Community directory](https://community.obsidian.md/plugins/txt-viewer).

## License

[MIT](LICENSE)


[Obsidian 1.15.1 assessment: checked source, local results and remaining host validation](docs/obsidian-1.15.1.md).
