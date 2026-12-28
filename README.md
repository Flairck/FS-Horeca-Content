# Up-n-Atom — 1.0.0

Flairck Scriptz — Chaos iz da Best

An original ten-burger menu for FS Horeca, using the supplied Up-n-Atom business branding. This is a **release candidate for review**; the catalog and manifest are marked prototype / not installable until the project owner approves the validated release.

## Changelog — 1.0.0

- Initial pack: 10 Final burgers and 10 disabled, global production recipes.
- No new Basic or Processed items, preparation recipes, or categories.
- Ten restaurant-branded 128 × 128 inventory PNGs and a 1024 × 576 pack cover.
- All new products use the existing eating animation and burger prop, 48-hour shelf life, and retain expired items.

## Contents and recipes

| Finished product | Processed ingredients | Portions | Hunger |
|---|---|---:|---:|
| The Atom Classic | 1× Burger Bun Portion, 1× Beef Patty, 1× Sliced Cheddar, 1× Sliced Lettuce, 1× Sliced Tomato, 1× Sliced Onion, 1× Ketchup Portion, 1× Mustard Dijon Portion | 8 | 80% |
| Atomic Double | 1× Burger Bun Portion, 2× Beef Patty, 2× Sliced Cheddar, 1× Sliced Lettuce, 1× Sliced Tomato, 1× Sliced Onion, 1× Ketchup Portion, 1× Mayonnaise Portion | 10 | 90% |
| Bacon Reactor | 1× Burger Bun Portion, 2× Beef Patty, 2× Sliced Bacon, 1× Sliced Cheddar, 1× Sliced Lettuce, 1× Sliced Onion, 1× Bbq Sauce Portion, 1× Mustard Dijon Portion | 10 | 90% |
| Warp Speed | 1× Burger Bun Portion, 2× Beef Patty, 1× Sliced Cheddar, 1× Sliced Lettuce, 1× Sliced Onion, 1× Sliced Bell Pepper, 1× Hot Sauce Portion, 1× Pinch of chili powder | 9 | 85% |
| Mushroom Moon | 1× Burger Bun Portion, 2× Beef Patty, 1× Sliced Mushroom, 1× Sliced Mozzarella, 1× Sliced Onion, 1× Sliced Lettuce, 1× Garlic Sauce Portion, 1× Pinch of black pepper | 9 | 85% |
| Rocket Ranch | 1× Burger Bun Portion, 2× Sliced Chicken Breast, 1× Sliced Bacon, 1× Sliced Cheddar, 1× Sliced Lettuce, 1× Sliced Tomato, 1× Sliced Onion, 1× Ranch Dressing Portion | 9 | 85% |
| Tropical Orbit | 1× Burger Bun Portion, 2× Sliced Chicken Breast, 1× Sliced Pineapple, 1× Sliced Lettuce, 1× Sliced Red Cabbage, 1× Sliced Bell Pepper, 1× Sliced Onion, 1× Sweet Chili Sauce Portion | 9 | 85% |
| Green Galaxy | 1× Burger Bun Portion, 2× Vegetable Patty, 1× Sliced Avocado, 1× Sliced Lettuce, 1× Sliced Tomato, 1× Sliced Cucumber, 1× Sliced Red Cabbage, 1× Garlic Sauce Portion | 9 | 85% |
| Cosmic Cod | 1× Burger Bun Portion, 2× Sliced Cod, 1× Sliced Lettuce, 1× Sliced Red Cabbage, 1× Sliced Cucumber, 1× Sliced Lemon, 1× Sliced Onion, 1× Mayonnaise Portion | 9 | 85% |
| Supernova Stack | 1× Burger Bun Portion, 3× Beef Patty, 1× Sliced Cheddar, 1× Sliced Bacon, 1× Sliced Onion, 1× Sliced Tomato, 1× Bbq Sauce Portion, 1× Hot Sauce Portion | 10 | 90% |

Each recipe produces one Final item, with 0% thirst, no alcohol and no Energy Boost. Final weights follow the sum of ingredient weights and prices are 0 placeholders for owners to set later. The artwork is illustrative; it does not define recipe ingredients or quantities.

## Requirements

- Tested against the supplied FS Horeca source version 0.4.0-5F.9.5.4 (installer contract phase 5F.9).
- 28 existing Processed items and their preparation recipes, plus 28 Basic inputs. See requirements.json for the exact IDs and expected conversions.
- The ingredient requirements must exist and be synchronized with ox_inventory. No dependency on an installed Burger Shot or Cluckin' Bell pack; missing ingredients must be resolved separately before installation.
- Existing categories are reused: inventory category `burgers` resolves to recipe category `food_burgers`.
- Existing preparation recipes, images and item definitions are retained; no overwrites or automatic repair. The current Burger Bun Portion conversion expects 10 portions per bun; if a valid local conversion differs, the installer may report Keep Existing.
- FS HUB is optional.

## Installation

1. After release approval, an administrator refreshes the FS Horeca Content Pack catalog from the repository's main branch.
2. Run the compatibility check. Resolve missing or conflicting requirements before installation; keep compatible local definitions and conversions.
3. Use the installer only once the pack is live and installable. It adds the new products and images, and imports the recipes as drafts. Back up the live data and ox_inventory before deployment.
4. If requested by the installer, restart ox_inventory/resource in the supported order. Review recipes, set restaurant availability and activate individually; owners set sale prices.
5. The pack does not modify business configuration, existing recipes, or inventory definitions outside newly added entries.

Live FiveM installation and consumption have not been tested; see root VALIDATION.md for the release-candidate checks. Review the supplied branding rights before public distribution.
