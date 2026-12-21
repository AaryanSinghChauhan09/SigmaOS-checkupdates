# Changelog

## Unreleased

### Added

- delegate to native sigmaos-pacman checkupdates (2026-12-03, `07dec4c`)
- Add CONTRIBUTING.md (2026-12-02, `b978cd8`)
- Add SECURITY.md (2026-12-02, `3acd4c4`)
- Add docs directory (2026-12-02, `97926dc`)
- Add CHANGELOG.md (2026-12-02, `4be50bc`)
- Add shell CI workflow (2026-11-30, `a3c17b5`)
- Add missing component files (2026-11-30, `79e2fcd`)

### Fixed

- Fix dead glob guard and wire up --unrequired (2026-12-09, `297ff09`)
- only report genuinely newer versions in checkupdates (2026-12-03, `f7df20b`)

### Changed

- sigmaos-checkupdates: add --json output ({updates:[{name,from,to}],count}) (2026-12-07, `c913422`)
- Initial commit: SigmaOS-checkupdates (2026-11-29, `3fde65e`)
