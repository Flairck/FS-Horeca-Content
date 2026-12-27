# FS Horeca Content

Flairck Scriptz — Chaos iz da Best

Content pack repository for FS Horeca 5F.9.4 or newer. Upload the contents of this ZIP to the root of a separate GitHub repository. Do not copy these files over live FS Horeca data.

## Packs

- Cluckin' Bell 1.0.0: four burgers and four wraps.
- Burger Shot 1.0.0: eight burgers.

## Installer contract

Validate trusted catalog, manifest, hashes, schema, requirements and compatibility before any write. Hashes alone do not authenticate the publisher. Existing IDs must never be overwritten, including categories, images and preparation recipes. Reuse compatible records; block incompatible records. Preserve local customizations. Check both FS and ox_inventory. Backup and rollback all touched files; record installed version only after success. No automatic restart or uninstall. Packs are standalone and cumulative releases may skip versions.

## Limitations

FS Horeca 5F.9.4 supports the catalog and imports production recipes as drafts. Unsupported new categories require manual review; the bundled categories already exist. 20 unique approved inventory PNGs (128 × 128) and two covers (1024 × 576) included. Shared bun image is identical in both packs. Existing image files must not be overwritten. Covers are illustrative and may differ from recipes. Installation and rollback have been simulated; actual FiveM installation has not yet been tested. Vegetable Burger Mix price 100 and preparation durations are provisional; final prices 0 are placeholders, not free-sale recommendations. Production recipes are disabled pending review. GTA-inspired names require rights review before public distribution.

Source: supplied items.json and preparation_recipes.json from the supplied FS Horeca base archive. No live data or source code is included.
