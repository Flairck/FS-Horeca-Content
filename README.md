# FS Horeca Content

Flairck Scriptz — Chaos iz da Best

Content pack repository for FS Horeca 5F.9.4 or newer. Upload the contents of this ZIP to the root of a separate GitHub repository. Do not copy these files over live FS Horeca data.

## Packs

- Cluckin' Bell 1.0.0: four burgers and four wraps.
- Burger Shot 1.1.0: ten burgers, improved descriptions; version 1.0.0 remains available in its version folder.

## Installer contract

Validate trusted catalog, manifest, hashes, schema, requirements and compatibility before any write. Hashes alone do not authenticate the publisher. Existing IDs must never be overwritten, including categories, images and preparation recipes. Reuse compatible records; block incompatible records. Preserve local customizations. Check both FS and ox_inventory. Backup and rollback all touched files; record installed version only after success. No automatic restart or uninstall. Packs are standalone and cumulative releases may skip versions.

## Limitations

FS Horeca 5F.9.4 supports the catalog and imports production recipes as drafts. Unsupported new categories require manual review; the bundled categories already exist. 22 unique inventory PNGs across the current packs (128 × 128) and two covers (1024 × 576) included. Shared bun image is identical in both packs. Existing image files must not be overwritten. Covers are illustrative and may differ from recipes. Burger Shot 1.0.0 installation and consumption were confirmed in-game by the project owner. Version 1.1.0 has been simulated against FS Horeca 5F.9.4.2; its live installation remains untested. Existing 1.0.0 installations need the upcoming update workflow. Vegetable Burger Mix price 100 and preparation durations are provisional; final prices 0 are placeholders, not free-sale recommendations. Production recipes are disabled pending review. GTA-inspired names require rights review before public distribution.

Source: supplied items.json and preparation_recipes.json from the supplied FS Horeca base archive. No live data or source code is included.
