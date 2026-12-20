# Custom Lock Widgets — Sileo Repository

![Custom Lock Widgets](icons/IMG_20261004_002345_357.jpg)

APT repository for the **Custom Lock Widgets** tweak. The `.deb` package metadata (including package name, version, architecture, and maintainer) is read from the package itself.

## Add the repository to Sileo

Add `https://anixplay.github.io/sileo/` as a source, then refresh sources in Sileo. The package is `com.anixplay.customlockwidgets` (version `2.2.0`, architecture `iphoneos-arm64`). If it does not appear, remove the source and add it again to refresh its cached package index.

## Publish a package

1. In repository **Settings → Pages**, set the source to **GitHub Actions**. This must be done once by a repository administrator; the workflow token cannot enable Pages itself.
2. Add the built `.deb` file to the repository root or `debs/` and push it to `main`.
3. GitHub Actions collects `.deb` files, generates the APT package indexes and `Release` metadata, then publishes them with GitHub Pages.

Repository URL: `https://anixplay.github.io/sileo/`.
