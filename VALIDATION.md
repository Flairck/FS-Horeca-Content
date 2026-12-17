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
