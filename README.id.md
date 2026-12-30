<p align="center">
  <a href="./README.md"><kbd>🇬🇧 English</kbd></a>
  <a href="./README.id.md"><kbd>🇮🇩 Bahasa Indonesia</kbd></a>
</p>

## Daftar Isi

- [Struktur Proyek](#struktur-proyek)
- [Prasyarat](#prasyarat)
- [Daftar Workflow](#daftar-workflow)
- [1. Template Automatic Changesets](#1-template-automatic-changesets)
  - [Input](#input)
  - [Output](#output)
  - [Alur kerja](#alur-kerja)
  - [Cara pakai](#cara-pakai)
- [2. Template Manual Changesets](#2-template-manual-changesets)
  - [Input](#input-1)
  - [Output](#output-1)
  - [Alur kerja](#alur-kerja-1)
  - [Cara pakai](#cara-pakai-1)
- [3. GitHub Release (Reusable)](#3-github-release-reusable)
- [4. Template Conventional Commits (Tambahan)](#4-template-conventional-commits-tambahan)
  - [Input](#input-2)
  - [Output](#output-2)
  - [Alur kerja](#alur-kerja-2)
  - [Cara pakai](#cara-pakai-2)
- [5. Self Release (Pipeline Repo Ini)](#5-self-release-pipeline-repo-ini)
- [6. Lint & Auto-Format](#6-lint--auto-format)
- [Troubleshooting](#troubleshooting)

# CI Website GitHub — Template Release & Changelog

Repository ini berisi **template CI/CD GitHub Actions** untuk release berbasis **Changesets** dengan **GitHub Release otomatis**. Tersedia dua template utama:

1. **Automatic Changesets** (`release-changelog.yml`) — CI mendeteksi `.changeset/*.md`, menjalankan `changeset version`, commit perubahan versi + `CHANGELOG.md`, membuat tag, lalu membuat GitHub Release.
2. **Manual Changesets** (`release-changelog-manual.yml`) — developer menentukan versi & menjalankan `changeset version` sendiri, commit, lalu CI hanya membuat tag dan GitHub Release dari versi di `package.json`.

Keduanya sudah memanggil reusable `github-release.yml` secara internal, jadi pemakai **cukup memanggil satu workflow** — tidak perlu setting tag/version/release manual.

Tersedia juga template tambahan berbasis **Conventional Commits** (`auto-changelog-commit.yml`) yang tidak memakai Changesets.

| | Template Changesets (`release-changelog*.yml`) | Template Conventional Commits (`auto-changelog-commit.yml`) |
| --- | --- | --- |
| Sumber changelog | File `.changeset/*.md` yang ditulis developer | Deskripsi commit (`feat:`, `fix:`, `feat!:`) via `commit-and-tag-version` |
| Perlu install `@changesets/cli`? | Ya | Tidak |
| Perlu folder `.changeset/`? | Ya | Tidak |
| Penentuan bump versi | Dari changeset (`patch` / `minor` / `major`) | Otomatis dari tipe commit |
| Menghasilkan `CHANGELOG.md`? | Ya | Ya |

---

## Struktur Proyek

```
.
├── .changeset/
│   ├── config.json                     # Konfigurasi Changesets
│   └── README.md
├── .github/
│   ├── rulesets/
│   │   └── main-branch-guard.json      # Contoh ruleset proteksi branch main
│   └── workflows/
│       ├── release-changelog.yml       # Template 1: Changesets otomatis + GitHub Release
│       ├── release-changelog-manual.yml# Template 2: Changesets manual + GitHub Release
│       ├── github-release.yml          # Reusable: buat GitHub Release dari tag
│       ├── auto-changelog-commit.yml   # Tambahan: release via Conventional Commits
│       ├── self-release.yml            # Pipeline repo ini: memanggil release-changelog.yml
│       └── lint-workflows.yml          # Auto-format YAML/JSON + actionlint
├── package.json
├── package-lock.json
├── README.md                           # English
└── README.id.md                        # Bahasa Indonesia
```

---

## Prasyarat

**Semua template:**
- Repository GitHub dengan **Actions** aktif.
- Node.js (default **24**, bisa diubah lewat input `node-version`).
- `package.json` di repository target (punya `name` dan `version`).

**Khusus template Changesets** (`release-changelog.yml`, `release-changelog-manual.yml`):
- Folder `.changeset/` (jalankan `npx changeset init` sekali di repo target).
- `@changesets/cli` terpasang sebagai dev dependency (`npm install -D @changesets/cli`) dan `package-lock.json` yang sinkron (template automatic menjalankan `npm ci`).

**Khusus template Conventional Commits** (`auto-changelog-commit.yml`):
- **Tidak perlu install Changesets** dan tidak perlu folder `.changeset/`. Workflow mengunduh `commit-and-tag-version` lewat `npx` dan menghasilkan `CHANGELOG.md` dari pesan commit.
- Commit harus mengikuti format [Conventional Commits](https://www.conventionalcommits.org/).

> **Penting:** workflow melakukan `git push`, membuat tag, dan membuat GitHub Release memakai `GITHUB_TOKEN`. Job pemanggil (*caller*) **wajib** memberi `permissions: contents: write` pada job yang memanggil reusable workflow.
>
> Jika `main` diproteksi ruleset, izinkan **GitHub Actions** untuk bypass, atau isi secret `RELEASE_PAT` milik owner.

---

## Daftar Workflow

| File | Jenis | Fungsi |
| --- | --- | --- |
| `release-changelog.yml` | `workflow_call` (reusable) | Changesets otomatis: `changeset version` → update `CHANGELOG.md` → commit/push → tag → GitHub Release. Output: `released`, `tag` |
| `release-changelog-manual.yml` | `workflow_call` (reusable) | Changesets manual: buat/push tag dari `package.json` → GitHub Release. Output: `released`, `tag` |
| `github-release.yml` | `workflow_call` (reusable) | Membuat GitHub Release dari tag; notes diambil dari `CHANGELOG.md` (fallback auto-generated) |
| `auto-changelog-commit.yml` | `workflow_call` (reusable) | Alternatif tanpa Changesets: version/changelog/tag dari Conventional Commits |
| `self-release.yml` | `push` ke `main`, `workflow_dispatch` | Pipeline repo ini: memanggil `release-changelog.yml` |
| `lint-workflows.yml` | `push`/`pull_request` ke `main`, `workflow_dispatch` | Auto-format YAML/JSON dengan Prettier + actionlint |

---

## 1. Template Automatic Changesets

File: `.github/workflows/release-changelog.yml`

Cocok kalau mau semua otomatis: developer hanya menulis file changeset, CI yang menaikkan versi, update changelog, commit, tag, dan release.

### Input

| Input | Tipe | Default | Wajib | Keterangan |
| --- | --- | --- | --- | --- |
| `node-version` | string | `'24'` | Tidak | Versi Node.js |
| `branch` | string | `'main'` | Tidak | Branch sumber rilis |
| `package-manager` | string | `'npm'` | Tidak | `npm`, `yarn`, atau `pnpm` |

Secret opsional: `RELEASE_PAT` (fallback `github.token`).

### Output

| Output | Keterangan |
| --- | --- |
| `released` | `true` jika commit rilis dibuat |
| `tag` | Tag rilis yang dibuat, mis. `v2.2.0` |

### Alur kerja

1. Checkout branch target (`fetch-depth: 0`).
2. Setup package manager + Node.js, lalu install dependency.
3. Cek file pending changeset: `*.md` di `.changeset/` selain `README.md`.
4. Jika ada:
   - `npx changeset version` → bump `package.json`, update `CHANGELOG.md`, hapus changeset terpakai.
   - Commit `chore(release): update version and CHANGELOG.md [skip ci]` lalu push.
   - Buat & push tag `v<versi>`.
   - Panggil `github-release.yml` dengan tag tersebut (job `github-release`).
5. Jika tidak ada changeset, selesai tanpa commit/tag/release.

### Cara pakai

Di repo target, buat `.github/workflows/release.yml`:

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

Prasyarat di repo target (template Changesets):

```bash
npm install -D @changesets/cli
npx changeset init
```

Workflow menjalankan `npm ci` dan `npx changeset version`, jadi `@changesets/cli` harus ada di `package.json`/`package-lock.json` dan `.changeset/config.json` harus ada.

Setiap ada perubahan, buat changeset (pilih tipe bump dan tulis deskripsinya) lalu commit file `.changeset/*.md` yang dihasilkan bersama kode:

```bash
npx changeset
```

> Workflow **tidak** membuat file changeset dari pesan commit. Kalau mau changelog langsung diturunkan dari commit, pakai template Conventional Commits di bagian 4.

---

## 2. Template Manual Changesets

File: `.github/workflows/release-changelog-manual.yml`

Cocok kalau versi & changelog ingin dikontrol manual oleh developer, tetapi pembuatan **tag dan GitHub Release** tetap otomatis.

### Input

| Input | Tipe | Default | Wajib | Keterangan |
| --- | --- | --- | --- | --- |
| `node-version` | string | `'24'` | Tidak | Versi Node.js |
| `branch` | string | `'main'` | Tidak | Branch sumber rilis |
| `tag-prefix` | string | `'v'` | Tidak | Prefix tag rilis |

Secret opsional: `RELEASE_PAT`.

### Output

| Output | Keterangan |
| --- | --- |
| `released` | `true` jika tag berhasil dibuat/ditemukan |
| `tag` | Tag rilis, mis. `v2.2.0` |

### Alur kerja

1. Checkout branch target.
2. Baca `version` dari `package.json`.
3. Jika tag `v<versi>` belum ada: buat tag anotasi dan push.
4. Panggil `github-release.yml` dengan tag tersebut.
5. **Tidak** menjalankan `changeset version`, tidak commit, dan tidak mengubah `CHANGELOG.md`.

### Cara pakai

Template ini juga membutuhkan `@changesets/cli` + `.changeset/` di repo target, karena developer menjalankan `npx changeset version` secara lokal.

Workflow developer (manual):

```bash
npx changeset
npx changeset version
# review package.json + CHANGELOG.md
git add .
git commit -m "chore(release): 2.2.0"
git push
```

Workflow GitHub Actions di repo target:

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

Dipakai otomatis oleh kedua template di atas. Bisa juga dipanggil langsung.

- Idempotent: jika release untuk tag tersebut sudah ada, step dilewati.
- Release notes diambil dari section versi di `CHANGELOG.md`; jika tidak ada, pakai `--generate-notes`.
- Input: `tag`, `tag-prefix`, `prerelease`.

---

## 4. Template Conventional Commits (Tambahan)

File: `.github/workflows/auto-changelog-commit.yml`

Alternatif tanpa Changesets untuk project yang ingin changelog dihasilkan dari deskripsi commit. Workflow ini memakai `commit-and-tag-version` lewat `npx`, jadi repo target **tidak perlu** `@changesets/cli` maupun folder `.changeset/`.

Syarat:
- `package.json` dengan `name` dan `version`.
- Commit mengikuti format [Conventional Commits](https://www.conventionalcommits.org/):
  - `feat: ...` → bump minor + entri di `CHANGELOG.md`
  - `fix: ...` → bump patch + entri di `CHANGELOG.md`
  - `feat!: ...` atau `BREAKING CHANGE:` → bump major
  - `docs:`, `chore:`, `refactor:`, dll. → tidak menaikkan versi / tidak masuk changelog

### Input

| Input | Tipe | Default | Wajib | Keterangan |
| --- | --- | --- | --- | --- |
| `node-version` | string | `'24'` | Tidak | Versi Node.js |
| `branch` | string | `'main'` | Tidak | Branch sumber rilis |
| `tag-prefix` | string | `'v'` | Tidak | Prefix tag rilis |

Secret opsional: `RELEASE_PAT` (fallback `github.token`).

### Output

| Output | Keterangan |
| --- | --- |
| `released` | `true` jika commit rilis dan tag dibuat |
| `tag` | Tag rilis yang dibuat, mis. `v2.2.0` |

### Alur kerja

1. Checkout branch target (`fetch-depth: 0`).
2. Skip jika commit terakhir sudah diawali `chore(release):`.
3. Jalankan `npx --yes commit-and-tag-version@13.6.1`: bump `package.json`, tulis section baru di `CHANGELOG.md` dari pesan commit, commit `chore(release): v<versi> [skip ci]`, dan buat tag `v<versi>`.
4. Jika versi tidak berubah, selesai tanpa commit atau tag.
5. Push commit rilis dan tag ke branch target.

Workflow ini tidak memanggil `github-release.yml` secara internal. Kalau mau sekalian membuat GitHub Release, panggil `github-release.yml` di job terpisah memakai output `tag` (lihat contoh di bawah).

### Cara pakai

Di repo target, buat `.github/workflows/release.yml`:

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

Lalu push commit, misalnya `feat: tambah halaman login`. Workflow akan update `CHANGELOG.md`, menaikkan `package.json`, membuat tag `vX.Y.Z`, dan job `github-release` membuat GitHub Release dengan notes dari `CHANGELOG.md`.

---

## 5. Self Release (Pipeline Repo Ini)

File: `.github/workflows/self-release.yml`

Pipeline repo ini memakai **Template Automatic Changesets**:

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

Karena `github-release.yml` sudah dipanggil dari dalam `release-changelog.yml`, tidak perlu job release terpisah.

---

## 6. Lint & Auto-Format

File: `.github/workflows/lint-workflows.yml`

- Jalan di `push`/`pull_request` ke `main` dan `workflow_dispatch`.
- Menjalankan `npx prettier@3 --write "**/*.{yml,yaml,json}"`.
- Jika ada perubahan, bot commit & push `chore: auto-format YAML/JSON [skip ci]`.
- PR dari fork: perubahan tidak bisa di-push; step verifikasi gagal dan memberi tahu file yang perlu diformat.
- Terakhir menjalankan `actionlint`.

---

## Troubleshooting

- **`released=false` / release tidak jalan:** pastikan ada file `.changeset/*.md` (selain `README.md`) untuk template automatic, versi `package.json` sudah dinaikkan untuk template manual, atau commit baru memakai tipe Conventional Commit yang menaikkan versi (`feat:`, `fix:`, `feat!:`) untuk template Conventional Commits.
- **`changeset: not found` / `changeset version` tidak jalan:** hanya template Changesets yang butuh `@changesets/cli` terpasang dan `.changeset/config.json` di repo target. Template Conventional Commits tidak butuh keduanya.
- **Release Conventional Commits skip / tidak ada entri changelog:** commit dengan `docs:`, `chore:`, `refactor:`, dll. tidak memicu bump. Pakai `feat:`/`fix:`/`feat!:` atau sertakan `BREAKING CHANGE:`.
- **Tag sudah ada:** template manual tetap lanjut membuat GitHub Release (kalau belum ada); template otomatis skip pembuatan tag yang sudah ada.
- **Error `nested job ... requesting 'contents: write'`:** tambahkan `permissions: contents: write` di job caller.
- **Push ditolak (`GH013` / `403`):** izinkan GitHub Actions bypass ruleset `main`, atau isi `RELEASE_PAT`.
- **Release dobel:** semua template memakai `github-release.yml` yang idempotent, jadi release existing akan dilewati.
- **Format gagal di PR fork:** jalankan `npx prettier@3 --write "**/*.{yml,yaml,json}"` lalu commit.
