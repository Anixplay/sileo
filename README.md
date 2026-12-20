# Sileo Tweaks

A collection of tweaks for [Sileo](https://github.com/Sileo/Sileo).

## Repository structure

- `debs/` — packaged `.deb` files
- `pool/` — package storage grouped for APT repositories
- `icons/` — repository and package icons
- `Packages` — package index
- `Release` — repository metadata

## Adding a tweak

1. Build the tweak as a `.deb` package.
2. Place it in `debs/`.
3. Generate `Packages` and its compressed variants.
4. Sign and publish `Release` with repository metadata.
