# Community Submission Checklist

## Repository

- [x] Public GitHub repository exists.
- [x] `README.md` describes what the plugin does and how to use it.
- [x] `LICENSE` exists.
- [x] `manifest.json` exists at repository root.
- [x] `manifest.json.id` is unique and does not contain the product name prefix.
- [x] `manifest.json.description` does not include the redundant product name.
- [x] `manifest.json.version` uses `x.y.z`.
- [x] `versions.json` maps plugin version to minimum app version.

## Release

- [x] `npm run build` passes.
- [x] `npx tsc --noEmit` passes.
- [x] `npm test` passes.
- [x] GitHub release tag equals `manifest.json.version`.
- [x] Release assets include `main.js`.
- [x] Release assets include `manifest.json`.
- [x] Release assets include `styles.css`.

## Artifact attestations

Releases are built locally with `scripts/release-local.sh` from a clean clone of `main`, because GitHub Actions is unavailable for the owner account. They carry `SHA256SUMS.txt` instead of a build attestation, so the automated review shows a recommendation about missing artifact attestations. The workflow in `.github/workflows/release.yml` is not used.

## Directory Submission

- [ ] Sign in to https://community.obsidian.md.
- [ ] Link the GitHub account that owns the repository.
- [ ] Open **Plugins -> New plugin**.
- [ ] Submit `https://github.com/viggomeesters/obsidian-txt-viewer`.
- [ ] Confirm developer policies and support commitment.
- [ ] Address automated review feedback.

These final steps require the repository owner's account.

Official references:

- https://docs.obsidian.md/Plugins/Releasing/Submit%20your%20plugin
- https://github.com/obsidianmd/obsidian-releases
