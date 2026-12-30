<p align="center">
  <a href="./README.md"><kbd>🇬🇧 English</kbd></a>
  <a href="./README.id.md"><kbd>🇮🇩 Bahasa Indonesia</kbd></a>
</p>

## Table of Contents

- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Workflow Overview](#workflow-overview)
- [1. Automatic Changesets Template](#1-automatic-changesets-template)
  - [Inputs](#inputs)
  - [Outputs](#outputs)
  - [How it works](#how-it-works)
  - [Usage](#usage)
- [2. Manual Changesets Template](#2-manual-changesets-template)
  - [Inputs](#inputs-1)
  - [Outputs](#outputs-1)
  - [How it works](#how-it-works-1)
  - [Usage](#usage-1)
- [3. GitHub Release (Reusable)](#3-github-release-reusable)
- [4. Conventional Commits Template (Additional)](#4-conventional-commits-template-additional)
  - [Inputs](#inputs-2)
  - [Outputs](#outputs-2)
  - [How it works](#how-it-works-2)
  - [Usage](#usage-2)
- [5. Self Release (This Repo's Pipeline)](#5-self-release-this-repos-pipeline)
- [6. Lint & Auto-Format](#6-lint--auto-format)
- [Troubleshooting](#troubleshooting)

# CI Website GitHub — Release & Changelog Templates

This repository contains **GitHub Actions CI/CD templates** for **Changesets**-based releases with **automatic GitHub Releases**. There are two main templates:

1. **Automatic Changesets** (`release-changelog.yml`) — CI detects `.changeset/*.md`, runs `changeset version`, commits the version bump + `CHANGELOG.md`, creates a tag, and creates a GitHub Release.
2. **Manual Changesets** (`release-changelog-manual.yml`) — the developer decides the version and runs `changeset version` themselves, commits, then CI only creates the tag and GitHub Release from the version in `package.json`.

Both templates call the reusable `github-release.yml` internally, so consumers **only need to call one workflow** — no manual tag/version/release setup required.

There is also an additional **Conventional Commits** template (`auto-changelog-commit.yml`) that does not use Changesets.

| | Changesets templates (`release-changelog*.yml`) | Conventional Commits template (`auto-changelog-commit.yml`) |
| --- | --- | --- |
| Changelog source | `.changeset/*.md` files written by developers | Commit descriptions (`feat:`, `fix:`, `feat!:`) via `commit-and-tag-version` |
| Install `@changesets/cli`? | Yes | No |
| Requires `.changeset/`? | Yes | No |
| Version bump | From the changeset (`patch` / `minor` / `major`) | Automatically from the commit type |
| Generates `CHANGELOG.md`? | Yes | Yes |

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

**All templates:**
- GitHub repository with **Actions** enabled.
- Node.js (default **24**, configurable via the `node-version` input).
- `package.json` in the target repository (with `name` and `version`).

**Changesets templates only** (`release-changelog.yml`, `release-changelog-manual.yml`):
- `.changeset/` directory (run `npx changeset init` once in the target repo).
- `@changesets/cli` installed as a dev dependency (`npm install -D @changesets/cli`) and a matching `package-lock.json` (the automatic template runs `npm ci`).

**Conventional Commits template only** (`auto-changelog-commit.yml`):
- **No Changesets install is needed** and no `.changeset/` directory is required. The workflow downloads `commit-and-tag-version` on the fly via `npx` and generates `CHANGELOG.md` from commit messages.
- Commits must follow [Conventional Commits](https://www.conventionalcommits.org/).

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

Prerequisites for the target repo (Changesets templates):

```bash
npm install -D @changesets/cli
npx changeset init
```

The workflow runs `npm ci` and `npx changeset version`, so `@changesets/cli` must be in `package.json`/`package-lock.json` and `.changeset/config.json` must exist.

For every change, create a changeset (choose the bump type and write its description) and commit the generated `.changeset/*.md` file together with the code:

```bash
npx changeset
```

> The workflow does **not** generate changeset files from commit messages. If you want the changelog derived directly from commits, use the Conventional Commits template in section 4.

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

This template also requires `@changesets/cli` + `.changeset/` in the target repo, because the developer runs `npx changeset version` locally.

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

A Changesets-free alternative for projects that want the changelog generated from commit descriptions. It uses `commit-and-tag-version` via `npx`, so the target repo does **not** need `@changesets/cli` or a `.changeset/` directory.

Requirements:
- `package.json` with `name` and `version`.
- Commits in [Conventional Commits](https://www.conventionalcommits.org/) format:
  - `feat: ...` → minor bump + entry in `CHANGELOG.md`
  - `fix: ...` → patch bump + entry in `CHANGELOG.md`
  - `feat!: ...` or `BREAKING CHANGE:` → major bump
  - `docs:`, `chore:`, `refactor:`, etc. → no version bump / not listed

### Inputs

| Input | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `node-version` | string | `'24'` | No | Node.js version |
| `branch` | string | `'main'` | No | Branch to release from |
| `tag-prefix` | string | `'v'` | No | Prefix for release tags |

Optional secret: `RELEASE_PAT` (falls back to `github.token`).

### Outputs

| Output | Description |
| --- | --- |
| `released` | `true` if a release commit and tag were created |
| `tag` | Tag name created for the release, e.g. `v2.2.0` |

### How it works

1. Checks out the target branch (`fetch-depth: 0`).
2. Skips if the last commit already starts with `chore(release):`.
3. Runs `npx --yes commit-and-tag-version@13.6.1`: bumps `package.json`, writes the new section in `CHANGELOG.md` from commit messages, commits `chore(release): v<version> [skip ci]`, and creates tag `v<version>`.
4. If the version did not change, it finishes without committing or tagging.
5. Pushes the release commit and tag to the target branch.

It does not call `github-release.yml` internally. To also create a GitHub Release, call `github-release.yml` in a separate job using the `tag` output (see example below).

### Usage

In the target repo, create `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  release:
    permissions:
      contents: write
    uses: skrulleps/github-workflows-website/.github/workflows/auto-changelog-commit.yml@main
    secrets:
      RELEASE_PAT: ${{ secrets.RELEASE_PAT }}
    with:
      node-version: '24'
      branch: 'main'
      tag-prefix: 'v'

  github-release:
    needs: release
    if: needs.release.outputs.released == 'true'
    permissions:
      contents: write
    uses: skrulleps/github-workflows-website/.github/workflows/github-release.yml@main
    with:
      tag: ${{ needs.release.outputs.tag }}
      tag-prefix: 'v'
```

Then push a commit such as `feat: add login page`. The workflow updates `CHANGELOG.md`, bumps `package.json`, creates tag `vX.Y.Z`, and the `github-release` job publishes the GitHub Release with notes extracted from `CHANGELOG.md`.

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

- **`released=false` / release not running:** make sure a `.changeset/*.md` file exists (excluding `README.md`) for the automatic template, that the `package.json` version has been bumped for the manual template, or that new commits use a version-bumping Conventional Commit type (`feat:`, `fix:`, `feat!:`) for the Conventional Commits template.
- **`changeset: not found` / `changeset version` does nothing:** only the Changesets templates need `@changesets/cli` installed and `.changeset/config.json` in the target repo. The Conventional Commits template needs neither.
- **Conventional Commits release skipped / no changelog entry:** commits with `docs:`, `chore:`, `refactor:`, etc. do not trigger a bump. Use `feat:`/`fix:`/`feat!:` or include `BREAKING CHANGE:`.
- **Tag already exists:** the manual template still proceeds to create the GitHub Release (if it does not exist yet); the automatic template skips creating an existing tag.
- **`nested job ... requesting 'contents: write'` error:** add `permissions: contents: write` to the caller job.
- **Push rejected (`GH013` / `403`):** allow GitHub Actions to bypass the `main` ruleset, or provide `RELEASE_PAT`.
- **Duplicate releases:** all templates use the idempotent `github-release.yml`, so existing releases are skipped.
- **Formatting fails on fork PRs:** run `npx prettier@3 --write "**/*.{yml,yaml,json}"` and commit.
