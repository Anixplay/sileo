# Custom Lock Widgets — Sileo Repository

APT repository for the **Custom Lock Widgets** tweak. The `.deb` package metadata (including package name, version, architecture, and maintainer) is read from the package itself.

## Add the tweak package

1. In repository **Settings → Pages**, set the source to **GitHub Actions**. This must be done once by a repository administrator; the workflow token cannot enable Pages itself.
2. Add the built `.deb` file to the repository root or `debs/` and push it to `main`.
3. GitHub Actions collects `.deb` files, generates `Packages`, `Packages.gz`, `Packages.bz2`, and `Release`, then publishes them with GitHub Pages.
4. After the first successful deployment, add this source in Sileo: `https://anixplay.github.io/sileo/`.

The repository URL is `https://anixplay.github.io/sileo/`. Package indexes are generated from the actual `.deb` files on every publish.
