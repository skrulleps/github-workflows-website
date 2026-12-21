# ci-website-github

## 2.1.1

### Patch Changes

- Add reusable GitHub Release workflow with CHANGELOG integration

## 2.1.0

### Minor Changes

- Add CI/CD release and changelog workflow templates with documentation.
  
  - Add reusable `Release & Changelog` workflow powered by Changesets: detects pending changesets in `.changeset/`, bumps versions, updates `CHANGELOG.md`, and commits/pushes the release.
  - Add reusable `Auto Changelog from Conventional Commits` workflow using `commit-and-tag-version` to bump versions, generate `CHANGELOG.md`, and create git tags from Conventional Commits messages.
  - Add `Self Release Changelog` workflow that runs the Changesets release workflow on pushes to `main`, including `contents: write` permission on the caller job so the reusable workflow can push release commits.
  - Add comprehensive Indonesian documentation in `README.md` covering workflow inputs, usage examples, release flow, current versioning/changelog status, ruleset notes, and troubleshooting.

## 2.0.0

### Major Changes

- Add CI/CD workflows and configuration for automated versioning and changelogs and Update self-release workflow to include permissions for content writing
