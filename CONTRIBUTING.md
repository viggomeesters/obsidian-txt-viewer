# Contributing

Thanks for considering a contribution.

## Development

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

Releases are made by the maintainer with a local script that builds from a clean clone of `main`:

- `./scripts/release-local.sh <version> --dry-run` checks the version and the changelog section, runs `./scripts/check.sh` and prints the checksums, without tagging or publishing.
- `./scripts/release-local.sh <version>` then tags, publishes `main.js`, `manifest.json`, `styles.css` and `SHA256SUMS.txt`, and reads the release back with `./scripts/check.sh --release`.
- The release workflow in `.github/workflows/release.yml` (manually started, not tag-triggered) is not used while GitHub Actions is unavailable.

## Scope

TXT Viewer is read-only. Contributions should preserve these constraints:

- no text editing or write-back
- no clipboard access unless a future issue explicitly accepts that tradeoff
- no runtime network APIs
- no external service calls
- no broad file type registration beyond `.txt` without a focused design note

## Pull requests

Keep pull requests focused and include synthetic text fixtures for behavior changes. Do not include private vault content in tests, screenshots, or issues.
