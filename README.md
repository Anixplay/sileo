# Custom Lock Widgets — Sileo Repository

APT repository for the **Custom Lock Widgets** tweak. The `.deb` package metadata (including package name, version, architecture, and maintainer) is read from the package itself.

## Add the tweak package

1. Add the built `.deb` file to the repository root or `debs/` and push it to `main`.
2. The GitHub Actions workflow collects `.deb` files, generates `Packages`, `Packages.gz`, `Packages.bz2`, and `Release`, then publishes them with GitHub Pages. It also tries to enable Pages automatically.
3. If automatic setup is not allowed, in repository **Settings → Pages**, set the source to **GitHub Actions**.
4. After the first successful deployment, add this source in Sileo: `https://anixplay.github.io/sileo/`.

The repository URL is `https://anixplay.github.io/sileo/`. Package indexes are generated from the actual `.deb` files on every publish.
