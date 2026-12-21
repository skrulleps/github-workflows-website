# CI Website GitHub — Template Release & Changelog

Repository ini adalah **template CI/CD berbasis GitHub Actions** untuk mengelola **versioning, rilis, dan changelog** project secara otomatis. Tersedia dua pendekatan yang bisa dipakai sebagai *reusable workflow* (dipanggil dari repository lain):

1. **Changesets** — versioning manual per perubahan (`.changeset/*.md`) lalu di-version & di-changelog otomatis saat CI jalan.
2. **Conventional Commits** — versioning & changelog otomatis dari pesan commit (`feat:`, `fix:`, `feat!:`), menggunakan `commit-and-tag-version`.

Repository ini belum berisi aplikasi/website; isinya hanya konfigurasi CI, template workflow, dan `package.json` untuk kebutuhan versioning.

---

## Struktur Proyek

```
.
├── .changeset/
│   ├── config.json              # Konfigurasi Changesets
│   └── README.md
├── .github/
│   └── workflows/
│       ├── release-changelog.yml       # Reusable: release via Changesets + git tag
│       ├── auto-changelog-commit.yml   # Reusable: release via Conventional Commits
│       ├── github-release.yml          # Reusable: buat GitHub Release dari CHANGELOG.md
│       ├── self-release.yml            # Workflow aktif: release-changelog + github-release
│       └── lint-workflows.yml          # Lint YAML/JSON (Prettier) + actionlint
├── package.json                 # Script changeset & dependency @changesets/cli
├── package-lock.json
└── README.md
```

---

## Prasyarat

- Repository GitHub dengan izin **Actions** dan **Contents: Read and write**.
- Node.js (default **24**, bisa diubah lewat input `node-version`).
- `package.json` di repository target.
- Untuk workflow Changesets: folder `.changeset/` yang sudah diinisialisasi (`npx changeset init`).
- Untuk workflow Conventional Commits: commit mengikuti format [Conventional Commits](https://www.conventionalcommits.org/).

> **Penting:** workflow memakai `git push` dan commit dengan `GITHUB_TOKEN`. Job pemanggil (*caller*) **wajib** memberi izin `permissions: contents: write` pada job yang memanggil reusable workflow — izin di dalam workflow yang dipanggil tidak bisa menaikkan izin dari caller. Jika tidak, muncul error:
>
> `The nested job 'release' is requesting 'contents: write', but is only allowed 'contents: read'.`
>
> Jika branch `main` diproteksi, izinkan GitHub Actions untuk push (atau gunakan PAT/App token).

---

## Daftar Workflow

| File | Jenis | Fungsi |
| --- | --- | --- |
| `release-changelog.yml` | `workflow_call` (reusable) | Membaca changeset, menaikkan versi, memperbarui `CHANGELOG.md`, commit & push, lalu membuat **git tag** `v<versi>`. Output job: `released`, `tag` |
| `auto-changelog-commit.yml` | `workflow_call` (reusable) | Menaikkan versi, membuat `CHANGELOG.md`, commit, membuat **git tag**, lalu push commit + tag |
| `github-release.yml` | `workflow_call` (reusable) | Membuat **GitHub Release** untuk tag tertentu; notes diambil dari bagian versi di `CHANGELOG.md` (fallback: auto-generated notes) |
| `self-release.yml` | `push` ke `main`, `workflow_dispatch` | Menjalankan `release-changelog.yml`, lalu memanggil `github-release.yml` jika rilis menghasilkan tag |
| `lint-workflows.yml` | `push`/`pull_request` ke `main`, `workflow_dispatch` | Auto-format YAML/JSON dengan `prettier --write`, commit otomatis `chore: auto-format YAML/JSON [skip ci]`, lalu jalankan actionlint |

---

## 1. Release & Changelog (Changesets)

File: `.github/workflows/release-changelog.yml`

### Input

| Input | Tipe | Default | Wajib | Keterangan |
| --- | --- | --- | --- | --- |
| `node-version` | string | `'24'` | Tidak | Versi Node.js yang dipakai |
| `branch` | string | `'main'` | Tidak | Branch sumber rilis |
| `package-manager` | string | `'npm'` | Tidak | Package manager: `npm`, `yarn`, atau `pnpm` |

### Alur kerja

1. Checkout branch target dengan `fetch-depth: 0`.
2. Setup pnpm (jika `package-manager: pnpm`) dan Node.js (dengan cache).
3. Install dependency:
   - `npm` → `npm ci`
   - `yarn` → `yarn install --frozen-lockfile`
   - `pnpm` → `pnpm install --frozen-lockfile`
4. Mengecek apakah ada file **pending changeset**: file `*.md` di `.changeset/` selain `README.md`.
5. Jika ada changeset:
   - Menjalankan `npx changeset version` → menaikkan versi di `package.json`, menghapus file changeset yang sudah terpakai, dan membuat/memperbarui `CHANGELOG.md`.
   - Commit `chore(release): update version and CHANGELOG.md [skip ci]` lalu push ke branch target.
   - Membuat dan push **git tag** anotasi `v<versi>` dari `package.json` (jika tag belum ada).
6. Jika tidak ada changeset, workflow selesai tanpa commit (aman, tidak ada perubahan).

### Output job

| Output | Keterangan |
| --- | --- |
| `released` | `true` jika ada commit rilis yang dibuat |
| `tag` | Nama tag rilis yang dibuat/ditemukan, mis. `v2.2.0` (kosong jika tidak ada rilis) |

### Cara pakai sebagai reusable workflow

Di repository lain, buat file misalnya `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    branches:
      - main

jobs:
  release:
    uses: skrulleps/github-workflows-website/.github/workflows/release-changelog.yml@main
    with:
      node-version: '24'
      branch: 'main'
      package-manager: 'npm'
    permissions:
      contents: write
```

> Ganti `@main` dengan tag/commit SHA jika ingin versi workflow yang terkunci.

### Menambah changeset saat development

Setelah mengubah fitur/bugfix, buat changeset:

```bash
npx changeset
```

Lalu pilih package, jenis perubahan (`patch`, `minor`, `major`), dan tulis deskripsi singkat. File `.changeset/<nama-acak>.md` yang dihasilkan **commit bersama perubahan kode**. Saat di-push ke `main`, workflow akan memprosesnya.

Script yang tersedia di `package.json`:

```bash
npm run version     # npx changeset version
npm run changesets  # changeset init (inisialisasi ulang folder .changeset)
```

> Catatan: `changesets` dijalankan untuk inisialisasi, bukan untuk membuat changeset baru. Untuk membuat changeset gunakan `npx changeset`.

---

## 2. Auto Changelog dari Conventional Commits

File: `.github/workflows/auto-changelog-commit.yml`

Workflow ini cocok jika tidak ingin menulis file changeset manual. Versi dan changelog dihitung otomatis dari riwayat commit menggunakan `commit-and-tag-version`.

### Input

| Input | Tipe | Default | Wajib | Keterangan |
| --- | --- | --- | --- | --- |
| `node-version` | string | `'24'` | Tidak | Versi Node.js yang dipakai |
| `branch` | string | `'main'` | Tidak | Branch sumber rilis |

### Alur kerja

1. Checkout branch target dengan histori penuh (`fetch-depth: 0`).
2. Setup Node.js.
3. Menjalankan `npx --yes commit-and-tag-version@13.6.1`:
   - Menentukan bump versi (`patch`/`minor`/`major`) dari pesan commit Conventional Commits.
   - Memperbarui `package.json`, `package-lock.json` (jika ada), dan `CHANGELOG.md`.
   - Membuat commit rilis `chore(release): <versi> [skip ci]`.
   - Membuat **git tag** `<versi>` (mis. `v1.1.0`).
4. Push commit beserta tag dengan `git push --follow-tags origin HEAD:<branch>`.

Workflow ini memakai `concurrency` per branch (`auto-release-<branch>`) dengan `cancel-in-progress: false` agar dua rilis tidak berjalan bersamaan.

### Contoh pemanggilan

```yaml
name: Auto Release

on:
  push:
    branches:
      - main

jobs:
  release:
    uses: skrulleps/github-workflows-website/.github/workflows/auto-changelog-commit.yml@main
    with:
      node-version: '24'
      branch: 'main'
    permissions:
      contents: write
```

### Format commit yang dikenali

| Commit | Efek versi |
| --- | --- |
| `fix: perbaiki bug login` | patch (0.0.x) |
| `feat: tambah halaman baru` | minor (0.x.0) |
| `feat!: ubah API` / `BREAKING CHANGE:` | major (x.0.0) |
| `chore:`, `docs:`, `ci:`, `refactor:`, `test:` | umumnya tidak menaikkan versi rilis |

Commit dari bot rilis (`chore(release): ...`) akan diabaikan berkat `[skip ci]`.

---

## 3. GitHub Release

File: `.github/workflows/github-release.yml`

Reusable workflow untuk membuat **GitHub Release** dari tag yang sudah ada. Jika `CHANGELOG.md` punya section untuk versi tag tersebut, isinya dipakai sebagai release notes; jika tidak, GitHub akan men-generate notes otomatis.

### Input

| Input | Tipe | Default | Wajib | Keterangan |
| --- | --- | --- | --- | --- |
| `tag` | string | `''` | Tidak | Tag rilis yang dibuat. Jika kosong, memakai `github.ref_name` (mis. saat dipanggil dari `push` tag) |
| `tag-prefix` | string | `'v'` | Tidak | Prefix tag untuk mengambil versi dari nama tag saat mencari section di `CHANGELOG.md` |
| `prerelease` | boolean | `false` | Tidak | Tandai release sebagai pre-release |

### Alur kerja

1. Checkout repo pada ref tag (`inputs.tag` atau ref saat ini) dengan `fetch-depth: 0`.
2. Ekstrak release notes dari `CHANGELOG.md` sesuai versi tag.
3. Buat GitHub Release via `gh release create` dengan `--notes-file` (jika notes ketemu) atau `--generate-notes` (fallback), plus `--prerelease` jika diminta.

> `github.token` di workflow ini mengikuti izin job pemanggil. Pastikan caller memberi `permissions: contents: write`.

---

## 4. Self Release (Pipeline Project Ini)

File: `.github/workflows/self-release.yml`

Workflow ini adalah pipeline milik repository ini sendiri (bukan reusable workflow) dan aktif otomatis setiap `push` ke `main` atau lewat `workflow_dispatch`. Ia menjalankan dua job berurutan:

1. `run-self-release` → memanggil `release-changelog.yml` (bump versi, update changelog, commit, push, buat tag).
2. `github-release` → jika job pertama menghasilkan tag, memanggil `github-release.yml` dengan tag tersebut untuk membuat GitHub Release.

```yaml
jobs:
  run-self-release:
    permissions:
      contents: write
    uses: ./.github/workflows/release-changelog.yml
    with:
      node-version: "24"
      branch: "main"
      package-manager: "npm"

  github-release:
    needs: run-self-release
    if: needs.run-self-release.outputs.tag != ''
    permissions:
      contents: write
    uses: ./.github/workflows/github-release.yml
    with:
      tag: ${{ needs.run-self-release.outputs.tag }}
      tag-prefix: "v"
      prerelease: false
```

---

## Status Versioning & Changelog Saat Ini

Ringkasan kondisi repository saat ini:

| Item | Status |
| --- | --- |
| Versi di `package.json` | `2.1.1` |
| File `CHANGELOG.md` | Sudah ada (berisi rilis `2.0.0`, `2.1.0`, `2.1.1`) |
| Git tag rilis (`v2.1.1`, dst.) | Belum ada (dibuat otomatis oleh workflow saat rilis berikutnya) |
| File changeset aktif di `.changeset/` | Akan diproses saat push ke `main` |
| Workflow `self-release.yml` | Aktif: menjalankan `release-changelog.yml` lalu `github-release.yml` |

Catatan:

- `release-changelog.yml` sekarang **membuat dan push git tag** `v<versi>` setelah commit rilis, lalu mengeluarkan tag lewat output `tag`.
- `self-release.yml` memakai output tersebut untuk memanggil `github-release.yml`, sehingga setiap rilis baru otomatis punya **git tag** dan **GitHub Release** dengan notes dari `CHANGELOG.md`.
- `package-lock.json` masih mencatat versi `2.0.0`; setelah `npx changeset version` dijalankan, lockfile ikut diperbarui otomatis.
- Trigger `workflow_dispatch` tersedia untuk menjalankan rilis manual dari tab Actions.

---

## Troubleshooting

- **Workflow tidak melakukan commit/rilis:** pastikan ada file `.changeset/*.md` selain `README.md` (untuk Changesets) atau commit Conventional Commits baru (untuk `auto-changelog-commit.yml`).
- **Error `nested job ... requesting 'contents: write', but is only allowed 'contents: read'`:** tambahkan `permissions: contents: write` di level **job pemanggil** (caller) yang memakai `uses: ...`, bukan hanya di workflow yang dipanggil.
- **Push ditolak (`protected branch` / `403`):** atur Ruleset/Branch protection agar mengizinkan GitHub Actions, atau gunakan token dengan izin tulis.
- **Gagal install `pnpm`/`yarn`:** pastikan lockfile (`pnpm-lock.yaml` / `yarn.lock`) ada dan sesuai, dan untuk Yarn pastikan tersedia di environment (Yarn tidak disetup khusus di workflow).
- **`CHANGELOG.md` tidak punya link repo:** pastikan `repo` di `.changeset/config.json` sesuai dengan repository tujuan (`skrulleps/github-workflows-website`).
- **Rilis ganda:** jangan aktifkan `release-changelog.yml` dan `auto-changelog-commit.yml` sekaligus pada trigger `push` yang sama.
