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
│       ├── release-changelog.yml       # Reusable: release via Changesets
│       ├── auto-changelog-commit.yml   # Reusable: release via Conventional Commits
│       └── self-release.yml            # Workflow aktif: menjalankan release-changelog.yml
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
| `release-changelog.yml` | `workflow_call` (reusable) | Membaca changeset, menaikkan versi, membuat/memperbarui `CHANGELOG.md`, commit & push |
| `auto-changelog-commit.yml` | `workflow_call` (reusable) | Menaikkan versi, membuat `CHANGELOG.md`, commit, membuat **git tag**, lalu push commit + tag |
| `self-release.yml` | `push` ke `main` | Menjalankan `release-changelog.yml` untuk repository ini sendiri |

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
6. Jika tidak ada changeset, workflow selesai tanpa commit (aman, tidak ada perubahan).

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

## 3. Self Release

File: `.github/workflows/self-release.yml`

Workflow ini aktif otomatis setiap ada `push` ke branch `main` dan memanggil `release-changelog.yml` untuk repository ini sendiri:

```yaml
jobs:
  run-self-release:
    permissions:
      contents: write
    uses: ./.github/workflows/release-changelog.yml
    with:
      node-version: '24'
      branch: 'main'
      package-manager: 'npm'
```

---

## Status Versioning & Changelog Saat Ini

Ringkasan kondisi repository saat ini:

| Item | Status |
| --- | --- |
| Versi di `package.json` | `1.0.0` (tetap, belum pernah di-bump otomatis) |
| File `CHANGELOG.md` | **Belum ada** |
| Git tag rilis (`v1.0.0`, dst.) | **Belum ada** |
| File changeset aktif di `.changeset/` | Belum ada (hanya `README.md`) |
| Workflow `self-release.yml` | Sudah aktif untuk `push` ke `main` |

**Jadi, apakah versi rilis sudah fix dan ada changelog-nya?** Belum sepenuhnya:

- Versi yang tercatat saat ini adalah `1.0.0` di `package.json`, tetapi belum ada rilis/tag yang menandai versi tersebut di Git.
- `CHANGELOG.md` baru akan dibuat setelah ada minimal satu file changeset yang di-commit ke `.changeset/`, lalu workflow `release-changelog.yml` berjalan di `main`.
- Workflow `release-changelog.yml` **tidak membuat git tag** — ia hanya mengubah `package.json`, membuat `CHANGELOG.md`, dan commit. Karena itu versi rilis belum "terkunci" sebagai tag di Git.
- Workflow `auto-changelog-commit.yml` memang membuat git tag dan `CHANGELOG.md`, tetapi saat ini belum ada workflow pemicu (`on: push`) di repository ini yang memanggilnya.

### Rekomendasi agar versi & changelog pasti tercatat

1. **Jika memakai Changesets:** tambahkan pembuatan tag setelah `changeset version`, misalnya di `release-changelog.yml`:

   ```yaml
   - name: Version packages & update CHANGELOG.md
     if: steps.check_changeset.outputs.has_changesets == 'true'
     run: |
       npx changeset version
       npx changeset tag
   ```

   Lalu push tag bersama commit:

   ```bash
   git push --follow-tags origin "HEAD:${RELEASE_BRANCH}"
   ```

   (sesuaikan langkah commit/push yang sudah ada agar memakai `--follow-tags`).

2. **Saat ini:** buat minimal satu changeset (`npx changeset`), commit, dan push ke `main` agar `CHANGELOG.md` dan versi baru terbentuk. Setelah itu buat tag rilis secara manual jika perlu:

   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

3. **Alternatif:** buat workflow baru yang memanggil `auto-changelog-commit.yml` (jangan bersamaan dengan `self-release.yml` untuk menghindari dua proses rilis yang saling bertabrakan).

---

## Troubleshooting

- **Workflow tidak melakukan commit/rilis:** pastikan ada file `.changeset/*.md` selain `README.md` (untuk Changesets) atau commit Conventional Commits baru (untuk `auto-changelog-commit.yml`).
- **Error `nested job ... requesting 'contents: write', but is only allowed 'contents: read'`:** tambahkan `permissions: contents: write` di level **job pemanggil** (caller) yang memakai `uses: ...`, bukan hanya di workflow yang dipanggil.
- **Push ditolak (`protected branch` / `403`):** atur Ruleset/Branch protection agar mengizinkan GitHub Actions, atau gunakan token dengan izin tulis.
- **Gagal install `pnpm`/`yarn`:** pastikan lockfile (`pnpm-lock.yaml` / `yarn.lock`) ada dan sesuai, dan untuk Yarn pastikan tersedia di environment (Yarn tidak disetup khusus di workflow).
- **`CHANGELOG.md` tidak punya link repo:** pastikan `repo` di `.changeset/config.json` sesuai dengan repository tujuan (`skrulleps/github-workflows-website`).
- **Rilis ganda:** jangan aktifkan `release-changelog.yml` dan `auto-changelog-commit.yml` sekaligus pada trigger `push` yang sama.
