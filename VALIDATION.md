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

## Up-n-Atom 1.0.0 — release candidate validation (2026-12-28)

### Source and release scope

- Consulted FS_Horeca_Technical.pdf (document v1.0, source reference 0.3.0); used the newer supplied fs_horeca.zip source **0.4.0-5F.9.5.4** for installer behavior. The PDF is older and not a sufficient source of truth for Content Packs. No resource changes or PDF addendum are included.
- The standalone items.json, preparation_recipes.json and receipts.json are identical as decoded JSON to the respective resource copies. The supplied business configuration confirms maxIngredients 10 for Up-n-Atom and maxRecipes 50.
- The supplied FS-Horeca-Content-main.zip was the repository baseline; Burger Shot 1.1.0 was the structure reference. The live GitHub repository was not refreshed or modified. Verify the baseline is still current before merging catalog.json.
- Only a new upnatom pack directory plus root catalog.json, README.md and this validation document are included. Prior catalog entries, existing versions, images and covers remain unchanged. All supplied historical payload and cover hashes were independently verified.
- First release 1.0.0; schemaVersion 1; requiresPhase 5F.9; policy add-only; dependencies [].
- Release gating: **prototype / installable false** in the delivered manifest and catalog. The menu was approved, but final release/publication approval is still required. Do not publish this review ZIP as the immutable final 1.0.0 release. After approval, set both statuses to live and both installable flags to true, recompute the manifest hash in the catalog, and revalidate the final bytes.

### Static validation — PASS

| Check | Result |
|---|---|
| New Basic / Processed / preparation recipes | 0 / 0 / 0 |
| New Final products / production recipes | 10 / 10 |
| Ingredient requirements | 28 Processed + 28 Basic, all in supplied synchronized-source item definitions |
| Production status | Global, disabled; one product per recipe |
| New item IDs | Unique; absent from current source and all previous packs |
| Existing preparation recipes | Valid Basic references, numeric output/duration; local differences retained |
| Category | burgers → food_burgers; known to installer |
| Hunger | 10% per distinct ingredient + 5% per extra portion, capped at 100%; 80–90% |
| Portions | 8–10 (business limit 10) |
| Animation and expiry | eating / burger; degrade 2880, decay false; consumption 1 |
| New PNG files | 10 unique 128 × 128 RGBA; transparent corners and non-empty opaque content |
| Pack cover | 1024 × 576 PNG |
| Catalog entries | 3 / maximum 24 |
| Version manifest payload paths | 18 / maximum 96 |
| Version payload size (including manifest) | 338,065 bytes / max 8,388,608 bytes |
| Cover size (separate) | 933,590 bytes / max 2,097,152 bytes |
| SHA-256 | Verified for all 18 payloads, manifest, cover and prior releases |
| Manifest counts | Exact and verified |
| README | English menu, requirements, changelog, installation, limitations |

| Final item ID | Portions | Hunger | Weight |
|---|---:|---:|---:|
| upnatom_atom_classic | 8 | 80% | 400 g |
| upnatom_atomic_double | 10 | 90% | 500 g |
| upnatom_bacon_reactor | 10 | 90% | 500 g |
| upnatom_warp_speed | 9 | 85% | 450 g |
| upnatom_mushroom_moon | 9 | 85% | 450 g |
| upnatom_rocket_ranch | 9 | 85% | 450 g |
| upnatom_tropical_orbit | 9 | 85% | 450 g |
| upnatom_green_galaxy | 9 | 85% | 450 g |
| upnatom_cosmic_cod | 9 | 85% | 450 g |
| upnatom_supernova_stack | 10 | 90% | 500 g |

The inventory visuals and cover were generated using the supplied Up-n-Atom logo as a visual reference. Every image was separately extracted to the required square inventory dimensions and reviewed at actual size against a dark background; the branded packaging is visible in all ten. Images are illustrative and small differences from precise ingredients or the supplied logo can occur. Existing ingredient images are referenced but not copied or overwritten. The existing ox_inventory image directory was not available; its actual ingredient-image bytes were not verified.

### Actual installer functions — isolated Lua 5.4 fixture — PASS

Executed the unmodified pack integrity, catalog, preflight, installer, products, recipe categories and recipes modules from the supplied source. The fixture substituted the FiveM resource filesystem, JSON runtime adapter, business reader and ox_inventory runtime registrations (constructed from source item conversion). No live resource was written.

- Actual catalog validator accepted 3 entries; actual manifest allowlist accepted all 18 paths. Actual Lua SHA-256 and manifest validation accepted the new manifest, each payload and cover.
- Normal read-only preflight: 30 New, 57 Existing, 0 Keep, 0 Conflict, 0 Missing, 0 Review.
- Delivered prototype refused commit with installPrototype and no writes.
- Actual commit function executed with hypothetical live/installable flags **only in fixture memory** after hash checks. Normal first install added 10 Final items, 10 global draft recipes, 10 inventory images and 0 preparation records. The supplied business limit passed for every recipe; drafts were unavailable for production. OX item conversion had the expected hunger, prop, expiry and decay fields.
- Keep Existing fixture: locally modified Basic price, valid alternate bun preparation yield of 5 (current expected amount 10), and a different existing compatible image. Preflight reported 29 New, 57 Existing, 2 Keep, and zero blockers. Commit added 10 items, 10 recipes, 9 images; kept the local image and preparation bytes, price, old item/recipe entries, old OX entries and registry, and business configuration.
- Same-version reinstallation was rejected without writes. Missing Processed ingredient fixture was blocked without writes.
- Registry and committed journal were checked in simulated successful install.

### Not tested / limitations

- Actual FiveM server, HTTP retrieval from GitHub, admin Info UI/installer, ox_inventory live registration, restart, gameplay consumption, real shelf-life behavior and actual image directory. These require staging validation.
- No upgrade from an earlier Up-n-Atom version exists. A same-version reinstallation rejection was tested; a true version upgrade and rollback-on-I/O-failure were not tested.
- This is not a self-contained ingredient bootstrap: existing compatible ingredient definitions and preparation recipes must already be present (no pack dependency). Missing ingredients are correctly blocked.
- Final prices are placeholders for owners. Weights are a design choice equal to the sum of input portion weights. Review branding rights prior to public distribution.
- No other project files, live JSON data, resource patches, technical PDF edits or previously released payloads are included.

### Proposed commit

Title: Add Up-n-Atom content pack v1.0.0

Description:
- Add ten original restaurant-themed burgers using existing ingredients and known Burgers category.
- Include branded inventory PNGs, a pack cover, global draft recipes, ingredient requirements and English installation documentation.
- Extend the catalog without changing previous packs; validate hashes, counts, recipe constraints and add-only installer compatibility.
- Retain prototype status until final owner approval; publish only after final release-status/hash validation.


## Complete repository assembly — 2026-12-28

- Burger Shot 1.0.0: 19 payload hashes, counts and cover verified.
- Burger Shot 1.1.0: 21 payload hashes, counts and cover verified.
- Cluckin' Bell 1.0.0: 18 payload hashes, counts and cover verified.
- Up-n-Atom 1.0.0: 18 payload hashes, counts and cover verified.
- All three catalog entries resolve to files inside the archive; all manifest and cover hashes match.
- Every previously released pack file is byte-identical to the supplied repository snapshot.
- Up-n-Atom promoted to live/installable; README and manifest hashes refreshed. Historical fixture results above describe the original RC, not a new runtime test.
- No new Lua fixture or live FiveM test was executed during assembly. GitHub upload and HTTP retrieval remain to be verified.
- Technical reference PDF describes older source 0.3.0; current source used for catalog contract review is 0.4.0-5F.9.5.4. No resource code changed.
