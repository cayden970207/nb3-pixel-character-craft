---
name: pixel-asset-shuffler
description: >-
  Batch-forge, shuffle, and extract zero-fringe, strict binary-alpha {0, 255}
  2:1 isometric pixel-art props, trees, botanicals, interior furniture, vehicles,
  critters, and seamless 64x64 outlineless ground/floor tiles locked to ONE
  unified worldview Style DNA (32.0 ortho-px/m @ 57px reference character).
  Bundles 104 ready-to-use CC0 Clean-Room Storybook-Ink assets + interactive
  gallery inspector.
---

# Pixel Asset Shuffler V1.0 (`asset-shuffler`)

> **Bundled in Preview Branch `feat/pixel-isometric-scene`** — evolving into `skills/pixel-asset-shuffler/` inside the upcoming **`pixel-barista`** Studio!

## What's Bundled (100% Clean-Room CC0-1.0)
Open [gallery.html](./gallery.html) directly in any browser (or serve via `python3 -m http.server`) to browse all **104 ready-to-use unified Storybook-Ink assets** (`32.0 ortho-px/m`, `0` green fringe, `0` pure `#000000`, strict `{0, 255}` binary alpha):
- **15 Hero Trees** (Pine, Spruce, Morning Birch, Vibe-Cafe Windswept Sakura, Weeping Willow, Coastal Olive/Citrus, Sunlit Oak, Coastal Palm, Amber Maple, Winter Pine, Lavender Wisteria, Feathery Autumn Birch, Apple Orchard, Crimson Maple, Ancient Hollow Oak)
- **16 Botanicals & Gardens** (Hydrangea, Pink Rose, Berry Shrub, Mossy Fern Rock, Creek Iris, Wildflower Tuft, Potted Citrus, Hanging Basket, Lupines, Snapdragons, Raised Herb Bed, Boxwood Hedge, Topiary Planter, Rose Trellis, Sunflowers, Mushroom Log)
- **22 Street & Woodland Props** + **15 Unified Interior Cafe & Home Props** (separate Espresso Machine + Coffee Grinder, straight `2:1` Bakery Counter, Vinyl Turntable, Pastry Case, Armchair, Bookshelf, Stone Hearth, etc. — proving 100% indoor = outdoor unified Style DNA!)
- **8 Magic & Festival Market Props** + **7 Coastal & Water Props** + **13 Town Vehicles, Critters & Modular Structures**
- **8 Seamless `64×64` Low-Contrast Outlineless Ground/Floor Tiles** (Woodland Dirt, Emerald Meadow Grass, Town Cobble, Warm Yorkstone Plaza, Cafe Herringbone Hardwood, Garden Stepping-Stone Path, Coastal Golden Sand, Mossy Cottage Flagstone)

---

## 3 Asset Shuffle Modes (2-Ingredient V2 Formula)

Always build an **outline-free soft `#38c878` chroma-key layout massing guide** (`448×252` for large trees/vehicles/structures, `320×180` for small/medium props & `64×64` tiles, upscaled nearest-neighbor to `16:9` `1344×756` or `2K`) and pair it with an exact-pitch Clean-Room Craft Twin from `../style-dna/` or your own approved sprites from `sprites/`:

1. **Species / Variant Shuffle**: Keep the exact `#38c878` slot heights (`32.0 ortho-px/m`) and swap species/furniture briefs (`3` hero trees per `448×252` sheet, `6–8` props per `320×180` sheet) — zero cloned stamps!
2. **Season / Biome Shuffle**: Feed an approved tree or prop from `sprites/` as Image 2 and shuffle its foliage/surface palette across Spring (blossom), Summer (emerald), Autumn (feathery golden-amber/crimson), or Winter (snow-laden frost) while locking identical lineweight and pixel density.
3. **Worldview Style Shuffle**: Pair any asset sheet with a different `style-dna/` Craft Twin (e.g., `storybook-ink` ↔ `painterly-woodland`) to translate an entire prop library into a new game worldview.

## Exact Sub-Pixel Extraction & Mandatory Cleanliness Gate

```bash
# 1. Extract sheet with 24x24 fine phase search + 3x3 core median + enclosed chroma-pocket sweep:
uv run --with pillow --with numpy python3 ../tools/asset_extractor_v2.py extract-sheet \
  --raw ./my_sheet_2k.png \
  --grid 320x180 --cols 4 --rows 2 \
  --names "prop_a,prop_b,prop_c,prop_d,prop_e,prop_f,prop_g,prop_h" \
  --out-dir ./extracted_sprites

# 2. Run mandatory forensic audit (0 non-binary alpha, 0 chroma fringe, 0 pure #000000):
uv run --with pillow --with numpy python3 ../tools/asset_extractor_v2.py audit-dir --dir ./extracted_sprites

# 3. For 64x64 outlineless ground/floor tiles, verify 3x3 wraparound seamlessness:
uv run --with pillow --with numpy python3 ../tools/asset_extractor_v2.py verify-tiles --dir ./extracted_tiles
```

### Hard Quality Laws
- **Trees & Foliage**: Ban smooth round cotton-ball / marshmallow spheres AND ban stiff vertical spaghetti strings — enforce rich, cohesive overlapping scalloped leaf/blossom sprays with dark bark forks peeking through.
- **Architectural Furniture (`2:1` Iso Lock)**: Use ruler-straight `2:1` wireframe guides for counters, tables, benches, and A-frame signs so every ground foot sits squarely on the `2:1` isometric plane.
- **Ground & Floor Tiles**: Keep all `64×64` repeating ground/floor tiles **low-contrast and outlineless** (ZERO dark structural outlines) so outlined props, trees, and characters POP naturally on top!
- **Enclosed Chroma Pockets**: Always inspect bike wheel spokes, trellises, greenhouse roof vents, and branch sky-windows at `300%` over dark backgrounds (`audit-dir` catches trapped `#38c878` automatically!).
