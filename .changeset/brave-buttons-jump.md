---
"ci-website-github": minor
---

Add manual Changesets release template and integrate GitHub Releases into release workflows.

- Add reusable `release-changelog-manual.yml` for manual Changesets flow: developers version packages and update `CHANGELOG.md` themselves, while CI creates/pushes the version tag and GitHub Release.
- Integrate `github-release.yml` directly into `release-changelog.yml` and `release-changelog-manual.yml`, so callers only invoke one workflow and do not need to configure the release tag or GitHub Release separately.
- Restore the automatic Changesets release workflow and simplify `self-release.yml` to call it.
- Document the automatic and manual Changesets templates, their inputs/outputs, and GitHub Release integration.
- Add bilingual documentation with a language navbar: `README.md` (English) and `README.id.md` (Bahasa Indonesia).
