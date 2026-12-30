<p align="center">
  <a href="./README.md"><kbd>🇬🇧 English</kbd></a>
  <a href="./README.id.md"><kbd>🇮🇩 Bahasa Indonesia</kbd></a>
</p>

# CI Website GitHub — Release & Changelog Templates

This repository contains **GitHub Actions CI/CD templates** for **Changesets**-based releases with **automatic GitHub Releases**. There are two main templates:

1. **Automatic Changesets** (`release-changelog.yml`) — CI detects `.changeset/*.md`, runs `changeset version`, commits the version bump + `CHANGELOG.md`, creates a tag, and creates a GitHub Release.
2. **Manual Changesets** (`release-changelog-manual.yml`) — the developer decides the version and runs `changeset version` themselves, commits, then CI only creates the tag and GitHub Release from the version in `package.json`.

Both templates call the reusable `github-release.yml` internally, so consumers **only need to call one workflow** — no manual tag/version/release setup required.

There is also an additional **Conventional Commits** template (`auto-changelog-commit.yml`) that does not use Changesets.

---

## Project Structure

```
.
├── .changeset/
│   ├── config.json                     # Changesets configuration
│   └── README.md
├── .github/
│   ├── rulesets/
│   │   └── main-branch-guard.json      # Example ruleset for protecting main
│   └── workflows/
│       ├── release-changelog.yml       # Template 1: automatic Changesets + GitHub Release
│       ├── release-changelog-manual.yml# Template 2: manual Changesets + GitHub Release
│       ├── github-release.yml          # Reusable: create a GitHub Release from a tag
│       ├── auto-changelog-commit.yml   # Additional: release via Conventional Commits
│       ├── self-release.yml            # This repo's pipeline: calls release-changelog.yml
│       └── lint-workflows.yml          # Auto-format YAML/JSON + actionlint
├── package.json
├── package-lock.json
├── README.md                           # English
└── README.id.md                        # Bahasa Indonesia
```

---

## Prerequisites

- GitHub repository with **Actions** enabled.
- Node.js (default **24**, configurable via the `node-version` input).
- `.changeset/` directory (run `npx changeset init` once in the target repo).
- `package.json` in the target repository.
- Conventional Commits format for the Conventional Commits template.

> **Important:** the workflows run `git push`, create tags, and create GitHub Releases using `GITHUB_TOKEN`. The **caller job** **must** grant `permissions: contents: write` to the job that calls the reusable workflow.
>
> If `main` is protected by a ruleset, allow **GitHub Actions** to bypass it, or provide the owner's `RELEASE_PAT` secret.

---

## Workflow Overview

| File | Type | Purpose |
| --- | --- | --- |
| `release-changelog.yml` | `workflow_call` (reusable) | Automatic Changesets: `changeset version` → update `CHANGELOG.md` → commit/push → tag → GitHub Release. Outputs: `released`, `tag` |
| `release-changelog-manual.yml` | `workflow_call` (reusable) | Manual Changesets: create/push tag from `package.json` → GitHub Release. Outputs: `released`, `tag` |
| `github-release.yml` | `workflow_call` (reusable) | Creates a GitHub Release from a tag; notes come from `CHANGELOG.md` (fallback: auto-generated) |
| `auto-changelog-commit.yml` | `workflow_call` (reusable) | Changesets-free alternative: version/changelog/tag from Conventional Commits |
| `self-release.yml` | `push` to `main`, `workflow_dispatch` | This repo's pipeline: calls `release-changelog.yml` |
| `lint-workflows.yml` | `push`/`pull_request` to `main`, `workflow_dispatch` | Auto-format YAML/JSON with Prettier + actionlint |

---

## 1. Automatic Changesets Template

File: `.github/workflows/release-changelog.yml`

Best when you want everything automated: developers only write a changeset file; CI bumps the version, updates the changelog, commits, tags, and releases.

### Inputs

| Input | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `node-version` | string | `'24'` | No | Node.js version |
| `branch` | string | `'main'` | No | Release source branch |
| `package-manager` | string | `'npm'` | No | `npm`, `yarn`, or `pnpm` |

Optional secret: `RELEASE_PAT` (falls back to `github.token`).

### Outputs

| Output | Description |
| --- | --- |
| `released` | `true` if a release commit was created |
| `tag` | The created release tag, e.g. `v2.2.0` |

### How it works

1. Checks out the target branch (`fetch-depth: 0`).
2. Sets up the package manager + Node.js, then installs dependencies.
3. Checks for pending changeset files: `*.md` inside `.changeset/` excluding `README.md`.
4. If any are found:
   - `npx changeset version` → bumps `package.json`, updates `CHANGELOG.md`, removes consumed changesets.
   - Commits `chore(release): update version and CHANGELOG.md [skip ci]` and pushes.
   - Creates and pushes tag `v<version>`.
   - Calls `github-release.yml` with that tag (the `github-release` job).
5. If there are no changesets, it finishes without committing, tagging, or releasing.

### Usage

In the target repo, create `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    branches:
      - main

jobs:
  release:
    permissions:
      contents: write
    uses: skrulleps/github-workflows-website/.github/workflows/release-changelog.yml@main
    secrets:
      RELEASE_PAT: ${{ secrets.RELEASE_PAT }}
    with:
      node-version: '24'
      branch: 'main'
      package-manager: 'npm'
```

For every change, create a changeset and commit it together with the code:

```bash
npx changeset
```

---

## 2. Manual Changesets Template

File: `.github/workflows/release-changelog-manual.yml`

Best when you want to control the version and changelog manually, while **tagging and GitHub Releases** stay automated.

### Inputs

| Input | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `node-version` | string | `'24'` | No | Node.js version |
| `branch` | string | `'main'` | No | Release source branch |
| `tag-prefix` | string | `'v'` | No | Release tag prefix |

Optional secret: `RELEASE_PAT`.

### Outputs

| Output | Description |
| --- | --- |
| `released` | `true` if the tag was created or already exists |
| `tag` | Release tag, e.g. `v2.2.0` |

### How it works

1. Checks out the target branch.
2. Reads `version` from `package.json`.
3. If tag `v<version>` does not exist: creates an annotated tag and pushes it.
4. Calls `github-release.yml` with that tag.
5. It does **not** run `changeset version`, commit, or modify `CHANGELOG.md`.

### Usage

Developer workflow (manual):

```bash
npx changeset
npx changeset version
# review package.json + CHANGELOG.md
git add .
git commit -m "chore(release): 2.2.0"
git push
```

GitHub Actions workflow in the target repo:

```yaml
name: Release

on:
  push:
    branches:
      - main

jobs:
  release:
    permissions:
      contents: write
    uses: skrulleps/github-workflows-website/.github/workflows/release-changelog-manual.yml@main
    secrets:
      RELEASE_PAT: ${{ secrets.RELEASE_PAT }}
    with:
      node-version: '24'
      branch: 'main'
      tag-prefix: 'v'
```

---

## 3. GitHub Release (Reusable)

File: `.github/workflows/github-release.yml`

Called automatically by both templates above. It can also be called directly.

- Idempotent: if a release for the tag already exists, the step is skipped.
- Release notes are taken from the version section in `CHANGELOG.md`; otherwise, `--generate-notes` is used.
- Inputs: `tag`, `tag-prefix`, `prerelease`.

---

## 4. Conventional Commits Template (Additional)

File: `.github/workflows/auto-changelog-commit.yml`

A Changesets-free alternative: the version and changelog are computed from commit messages (`feat:`, `fix:`, `feat!:`). This workflow creates the release commit, tag, and pushes the commit + tag.

> This template does not call `github-release.yml` internally yet. If you also want an automatic GitHub Release, call `github-release.yml` after this workflow using the tag from its `tag` output.

---

## 5. Self Release (This Repo's Pipeline)

File: `.github/workflows/self-release.yml`

This repository's pipeline uses the **Automatic Changesets Template**:

```yaml
jobs:
  run-self-release:
    permissions:
      contents: write
    uses: ./.github/workflows/release-changelog.yml
    secrets:
      RELEASE_PAT: ${{ secrets.RELEASE_PAT }}
    with:
      node-version: "24"
      branch: "main"
      package-manager: "npm"
```

Because `github-release.yml` is already called from inside `release-changelog.yml`, no separate release job is needed.

---

## 6. Lint & Auto-Format

File: `.github/workflows/lint-workflows.yml`

- Runs on `push`/`pull_request` to `main` and on `workflow_dispatch`.
- Runs `npx prettier@3 --write "**/*.{yml,yaml,json}"`.
- If files change, the bot commits and pushes `chore: auto-format YAML/JSON [skip ci]`.
- Fork PRs: changes cannot be pushed; the verification step fails and lists the files that need formatting.
- Finally runs `actionlint`.

---

## Troubleshooting

- **`released=false` / release not running:** make sure a `.changeset/*.md` file exists (excluding `README.md`) for the automatic template, or that the `package.json` version has been bumped for the manual template.
- **Tag already exists:** the manual template still proceeds to create the GitHub Release (if it does not exist yet); the automatic template skips creating an existing tag.
- **`nested job ... requesting 'contents: write'` error:** add `permissions: contents: write` to the caller job.
- **Push rejected (`GH013` / `403`):** allow GitHub Actions to bypass the `main` ruleset, or provide `RELEASE_PAT`.
- **Duplicate releases:** all templates use the idempotent `github-release.yml`, so existing releases are skipped.
- **Formatting fails on fork PRs:** run `npx prettier@3 --write "**/*.{yml,yaml,json}"` and commit.
