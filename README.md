# Easy-Books Releases

This repository hosts the **public release files** for [Easy-Books](https://easy-books-erp.vercel.app). It contains **no source code**.

Each release here mirrors a version published from the private Easy-Books source repository and may include:

- **Desktop installers** and the auto-update feed used by the Easy-Books desktop app:
  - Windows: `Easy-Books-Setup-<version>.exe`, `*.exe.blockmap`, `latest.yml`
  - macOS: `*.dmg`, `*.dmg.blockmap`, `latest-mac.yml`
- **Linux packages**: `.deb` and tarballs (amd64 / arm64)
- **Android**: APK / AAB
- **Self-hosted server bundle**: `easy-books-server-<version>.tar.gz` and `SHA256SUMS`

Desktop update feed (electron-updater, generic provider):

```text
https://github.com/bilalpiaic/Easy-Books-releases/releases/latest/download/
```

Server container images are published separately to GitHub Container Registry:

- `ghcr.io/bilalpiaic/easy-books-backend:<version>`
- `ghcr.io/bilalpiaic/easy-books-frontend:<version>`

Install guide: see `docs/server/INSTALL.md` inside the server bundle.
