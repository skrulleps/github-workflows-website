# ci-website-github

## 2.3.0

### Minor Changes

- 4d1cb58: Add manual Changesets release template and integrate GitHub Releases into release workflows.
  
  - Add reusable `release-changelog-manual.yml` for manual Changesets flow: developers version packages and update `CHANGELOG.md` themselves, while CI creates/pushes the version tag and GitHub Release.
  - Integrate `github-release.yml` directly into `release-changelog.yml` and `release-changelog-manual.yml`, so callers only invoke one workflow and do not need to configure the release tag or GitHub Release separately.
  - Restore the automatic Changesets release workflow and simplify `self-release.yml` to call it.
  - Document the automatic and manual Changesets templates, their inputs/outputs, and GitHub Release integration.
  - Add bilingual documentation with a language navbar: `README.md` (English) and `README.id.md` (Bahasa Indonesia).

### Patch Changes

- 5ef6a50: add changes

## 2.2.0

### Minor Changes

- 4d1cb58: Add manual Changesets release template and integrate GitHub Releases into release workflows.
  
  - Add reusable `release-changelog-manual.yml` for manual Changesets flow: developers version packages and update `CHANGELOG.md` themselves, while CI creates/pushes the version tag and GitHub Release.
  - Integrate `github-release.yml` directly into `release-changelog.yml` and `release-changelog-manual.yml`, so callers only invoke one workflow and do not need to configure the release tag or GitHub Release separately.
  - Restore the automatic Changesets release workflow and simplify `self-release.yml` to call it.
  - Document the automatic and manual Changesets templates, their inputs/outputs, and GitHub Release integration in `README.md`.

## 2.1.5

### Patch Changes

- Use only the reusable GitHub Release workflow for creating releases.
  
  - Remove the inline `Create GitHub Release` step from `release-changelog.yml` so release creation is handled exclusively by the reusable `github-release.yml` job in `self-release.yml`.
  - Make `github-release.yml` idempotent by skipping creation when a GitHub Release for the tag already exists.
  - Forward the optional `RELEASE_PAT` secret from `self-release.yml` to `release-changelog.yml` for pushing release commits and tags.

## 2.1.4

### Patch Changes

- Update release workflow to enhance tagging and GitHub release creation

## 2.1.3

### Patch Changes

- Auto-format YAML/JSON in lint workflow.
  
  - Replace Prettier `--check` with `--write` in `lint-workflows.yml` and automatically commit/push formatting fixes with the `github-actions[bot]` token.
  - Run lint on `push`, `pull_request`, and `workflow_dispatch`, while failing fork PRs that still contain unformatted files.
  - Document the auto-format behavior in `README.md`.

## 2.1.2

### Patch Changes

- Integrate GitHub Release workflow into the self-release pipeline.
  
  - Update `github-release.yml`: bump `actions/checkout` to `v7` and add a `tag` input so release notes are extracted from the tagged `CHANGELOG.md` revision (falls back to `github.ref_name` when no tag is provided).
  - Expose `released` and `tag` outputs from the reusable `release-changelog.yml` workflow via `workflow_call.outputs`.
  - Extend `self-release.yml` with a `github-release` job that runs after `run-self-release` and calls `github-release.yml` using the newly created release tag.
  - Document `github-release.yml`, the updated self-release pipeline, and the current versioning/changelog status in `README.md`.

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
