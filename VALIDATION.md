# Static validation

- 16 recipes: 80–100% hunger, maximum 10 units.
- All ingredients are processed and have preparation recipes with basic inputs.
- SHA-256 hashes verified.
- Add-only simulation in both installation orders preserves existing items and a locally edited shared price. This is not a test of the future installer.

| ID | Units | Hunger |
|---|---:|---:|
| cluckin_bell_classic_burger | 9 | 80% |
| cluckin_bell_spicy_burger | 9 | 85% |
| cluckin_bell_deluxe_burger | 10 | 90% |
| cluckin_bell_bbq_burger | 9 | 85% |
| cluckin_bell_classic_wrap | 9 | 85% |
| cluckin_bell_spicy_wrap | 9 | 85% |
| cluckin_bell_bbq_wrap | 9 | 85% |
| cluckin_bell_deluxe_wrap | 10 | 95% |
| burger_shot_bleeder | 9 | 85% |
| burger_shot_money_shot | 10 | 90% |
| burger_shot_heart_stopper | 10 | 85% |
| burger_shot_meat_free | 9 | 85% |
| burger_shot_bacon_shot | 10 | 90% |
| burger_shot_bbq_shot | 9 | 85% |
| burger_shot_spicy_shot | 9 | 85% |
| burger_shot_chicken_shot | 9 | 85% |

## Image integration

- 20 unique inventory PNGs, 21 packaged copies; 128 x 128 RGBA with transparent pixels.
- Two 1024 x 576 PNG covers.
- All new item IDs absent from supplied items.json; no matching existing image references.
- All item image references resolve to included files; shared bun image and definition identical.
- All manifest and catalog hashes recomputed and verified.
- Live installation and actual server image directory not tested.

## Burger Shot 1.1.0 — release review

- Technical project reference consulted. Existing 1.0.0 version folders and cover remain immutable; only root catalog/documentation and the new 1.1.0 directory are supplied.
- Ten finished items and production recipes in Burger Shot. The eight original definitions change only their descriptions; original recipe payloads, Basic/Processed items, preparation, category and image bytes are unchanged.
- The Garlic Melt: eight distinct Processed items, ten portions, 90% hunger. The Avocado Chicken: eight distinct Processed items, nine portions, 85% hunger. No new Basic/Processed ingredients. Both new items use 2,880 minutes of shelf life and the existing burger animation prop.
- Thirteen versioned inventory PNGs including two new original 128 × 128 RGBA cutouts. Catalog and manifest SHA-256 verified against every versioned payload and both current pack covers.
- Simulated fresh install with actual FS Horeca 5F.9.4.2 validation/registration: ten draft recipes, new images, hunger values, shelf life, preserved local items, registry version 1.1.0. Simulated 1.0.0 already installed and active: compatibility check shows six New entries and zero blockers. Current resource refuses reinstall/update of the same pack ID and performs no writes. Update workflow and live FiveM v1.1.0 are not yet tested.
