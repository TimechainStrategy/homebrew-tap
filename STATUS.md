# Homebrew Tap (Halo Click) status

_Last updated: 2026-12-07_

## Recent activity (last 30 days)
- 2026-12-07: owner-approved brew style/audit CI for `Casks/halo-click.rb` (`.github/workflows/cask.yml`)
- 2026-11-29: halo-click 1.4.1 ([cc9899f](https://github.com/TimechainStrategy/homebrew-tap/commit/cc9899ffdb5026ba2d9c773ac3c05e14f1c1f2d7)) — sha256 `bfbdb79abd8884de0a049b61187b06684746315666d00455731846dbe7850ac9`, matches the 1.4.1 appcast DMG
- 2026-11-23: docs: standardize README and add STATUS.md ([#1](https://github.com/TimechainStrategy/homebrew-tap/pull/1), [52c526b](https://github.com/TimechainStrategy/homebrew-tap/commit/52c526bc07f6423c0d753e6d2ed55f5b6466e713))
- 2026-11-05: halo-click 1.4.0 ([43acdf5](https://github.com/TimechainStrategy/homebrew-tap/commit/43acdf511877f4e8cf1bb279d9edf13befd364f0))

## Open items
- Offered in the app repo, not approved: `release.sh` should `git pull --rebase` the tap before pushing the cask.

## Next up
- Keep the cask in sync when Halo Click releases (via `scripts/release.sh --publish` from the private app repo).
