---
name: pixel-isometric-scene
description: >-
  End-to-end V6.0 Zero-Blender production pipeline for creating hand-pixeled 2:1
  isometric game scenes (640x360, 960x540, or multi-screen 1920x1280 @ 24-32
  ortho-px/m) with zero AI airbrush flavor, zero visible tile seams (V5.1 DP
  Restitch + V5.2 Eroded-Margin Seam-Bridge), unified indoor/outdoor Style DNA,
  stepped 7-9 FPS pixel water, 2.5D depth occlusion, and playable HTML5 / Godot 4
  exports — plus a bundled 104-Asset Clean-Room Storybook-Ink Starter Kit &
  Asset Shuffler. Works with both Auto API (Mode A) and Zero-API Web Relay
  (Mode B: Gemini / Google Flow web).
---

# Pixel Isometric Scene V6.0 (`pixel-isometric-scene`)

> **Part of the upcoming `pixel-barista` Open-Source Pixel Asset Studio** (Preview Branch `feat/pixel-isometric-scene` — keeping `main` 100% intact for `nb3-pixel-character-craft` V2 users!).

Build studio-grade, zero-AI-flavor `2:1` isometric pixel-art game environments — **without needing Blender** — from parametric Three.js 7-pass greyboxes to seamless `5.25×` pixel masters, animated stepped water, 2.5D walk/depth physics, and matched character & prop packs.

---

## 0. Mandatory Agent Protocol (Read Before Generating Anything!)

1. **Interactive 4-Question Onboarding (Anti-Waste Gate)** — NEVER burn image generations before confirming these 4 choices with the user:
   - **Style DNA (Worldview Lock)**:
     - **`storybook-ink`** *(Bundled Clean-Room Craft Twin)*: Crisp `1px` dark espresso-plum `#2b1d20` structural outlines on all foreground structures/props/trees + low-contrast outlineless grounds (`32.0 ortho-px/m` @ `57px` character).
     - **`painterly-woodland`** *(Bundled Clean-Room Craft Twin)*: Double-Key warm-lit / cool plum-slate brushwork pixel art with soft hue-shifted `selout` (`24.0 ortho-px/m` @ `44px` character).
     - **Custom World Style**: Forge ONE original `256×144` `C0` Master Style Swatch first and lock it for the entire worldview.
     - **Worldview Unity Law**: Art style belongs to the **ENTIRE worldview** — NEVER split interiors and exteriors of the same game into mismatched art styles!
   - **Project Mode**:
     - **Full Scene (`640×360` 9 tiles / `960×540` 25 tiles / `1920×1280` multi-screen)**,
     - **Non-Destructive `5.25×` Prop/Furniture Reforge** over an existing Read-Only Master, OR
     - **Modular Asset Shuffler** (see [asset-shuffler/SKILL.md](./asset-shuffler/SKILL.md) — batch-forge species/season/style variations & seamless `64×64` tiles!).
   - **3D Greybox Source**:
     - **Zero-Blender Parametric Three.js** *(Default — zero 3D software required!)* using [tools/threejs_7pass_template.html](./tools/threejs_7pass_template.html), OR
     - User-supplied Blender / Xtra / SketchUp `2:1` orthographic export.
   - **NB3 Execution Channel (Dual-Channel — Works Everywhere!)**:
     - **Mode A (Automatic)**: Agent has an image-generation tool/API (Nano Banana 3, `16:9`, `1344×756` or `2K`, strictly `1` concurrent call, max `1` retry after `16s` cooldown on HTTP 503; never retry HTTP 429).
     - **Mode B (Zero-API Web Relay — Claude Code / Cursor / Gemini Web / Google Flow)**: Agent builds the exact `guide_1344x756.png` (Image 1) + `craft_twin_1344x756.png` (Image 2) + ready-to-copy prompt, tells the user where to save the downloaded image (`./scene_work/<tile>/raw.png`), and then automatically runs `domino_v52.py` extraction, alignment, seam-bridging, and QA!

2. **Strict Workspace Isolation**: NEVER write user project outputs inside this Skill directory! Create a clean project folder inside the user's current working directory (e.g. `./iso_scenes/<scene_id>/`).
3. **Mandatory Pilot Gate**: Always show the user **Stage 0 (3D Greybox + 6 Sanity Gates)** AND **Stage 1 (`C0` Single Hero Tile @ `300%` + 1:1 Character Scale Check)** BEFORE painting remaining tiles!

---

## Non-Negotiable Visual & Engineering Laws

1. **Pure `5.25×` Pixel Block Lock (`256×144` logical → `1344×756` / `2K`)**: NEVER generate a full `960×540` or `640×360` map in a single wide `1.4×` image call — wide calls slip into blurry AI airbrush mist and volumetric sunbeams. Forge every tile at `5.25×`.
2. **Double-Key Zero-AI-Flavor Formula (for Organic Exteriors)**: Combine (a) hue-shifted cool plum-slate shadows + gentle blur (`radius=2.2px`) on organic rocks/grass/foliage ONLY while keeping small hard props sharp (`--double-key --hard-mask`), AND (b) exact `5.25× Point` Style DNA Craft Twin. This eliminates both "flat 3D filter" look AND AI airbrush mist.
3. **V5.2 Eroded-Margin Domino (Kill Straight Seed-Tile Horizon Seams!)**:
   - NEVER freeze the outer `12px` border of a newly committed tile (`--erode-margin 12` default in `domino_v52.py guide`). Frame-edge compression at a tile's border creates razor-straight horizontal/vertical lines (`Seed-Tile Edge Horizon Artifact`) even when pixel MAE is `< 2.5`.
   - Always run `domino_v52.py restitch --margin 12` (forces DP seam cuts away from tile edges) AND `domino_v52.py scan-seams` (localized `32px` segment gradient-ratio detector). If any border flags `ratio > 1.50`, run `bridge-guide` + `bridge-apply` to erase it surgically!
4. **Read-Only Master & Lossless `5.25×` Prop Layers**: Once approved, freeze the master (`domino_v52.py lock-master --chmod-readonly`) and NEVER re-feed the whole map for furniture upgrades. Subtract foreground architecture (`top_overlay` ceiling beams / bridge rails) from every prop layer (`prop_alpha &= ~top_overlay`).
5. **Zero-Bleed Stepped Pixel Water (`7–9 FPS`) & 0-Stipple Seated Physics**:
   - Clean ONLY frozen bright surf/chutes strictly inside `06_water_map.R > 0` (`water_25d_utils.build_water_underbed`, verified `dry_diff == 0`).
   - Plunge boil foam MUST hug & overlap the bottom `3–5px` of every falling waterfall chute (`0px` dark-water gap!).
   - Clear `G == 128` overhanging canopy X-Ray tags inside seated actor bounding boxes (`clear_seat_stipple`) so seated characters have `0` Bayer stipple.
6. **Zero Pure Black (`#000000`), Zero Chroma Fringe, Strict `{0, 255}` Binary Alpha**: Verified automatically by `tools/qa_scene_audit.py`.

---

## 5-Stage End-to-End Production Workflow

### Stage 0 — Zero-Blender Three.js 7-Pass Greybox & 6 Sanity Gates
Read [references/threejs-greybox-contract.md](./references/threejs-greybox-contract.md) and start from [tools/threejs_7pass_template.html](./tools/threejs_7pass_template.html).
- Export at exact logical size (`640×360 @ 24.0 ortho-px/m` or `960×540 / 1920×1280 @ 32.0 ortho-px/m`):
  1. `01_color.png` (hue-shifted daylight blockout — warm highlights, cool plum/indigo shadows, ZERO flat grey clay)
  2. `02_hard_mask.png` (`L` binary `0/255`: `255` = sharp architectural props/facades, `0` = soft organic foliage/rocks for `--double-key`)
  3. `05_walk_nav.png` (continuous SDF `>=128` walkable + `elev_z * 4` + surface material ID)
  4. `05_depth16.png` (overflow-safe uint16 depth `D = R*256 + B` up to `65535px`, `G=0 solid / 128 canopy Bayer X-Ray / 255 ankle`, inactive pixels strictly `RGBA=(0,0,0,0)`)
  5. `06_water_map.png` (`R`: `0` dry, `96` pool, `128` creek, `192` ocean, `224` rapids, `255` waterfall)
  6. `06_scene_meta.json` (auto-derived seats, interacts, portals, exact `45°` azimuth / `30.0°` elevation camera & character scale)
- **Verify all 6 Sanity Gates**: `iso_2to1_ratio == 2.000`, `void == 0`, `dry_water_overlap == 0`, `bfs_all_zones_connected`, `tree_trunk_clearance >= 0.35m`, `seat_stipple == 0`.

### Stage 1 — Initialize V5.2 Domino Workspace & Paint Hero Seed `C0` (Pilot Gate!)
```bash
uv run --with pillow --with numpy python3 tools/domino_v52.py init \
  --guide ./scene_work/01_color.png \
  --hard-mask ./scene_work/02_hard_mask.png \
  --out ./scene_work/domino \
  --double-key --erode-margin 12

uv run --with pillow --with numpy python3 tools/domino_v52.py guide \
  --work ./scene_work/domino --tile C0
```
- Paint `C0/guide_1344x756.png` (Image 1) paired with your chosen Clean-Room Craft Twin from [style-dna/STYLE_DNA_CATALOG.json](./style-dna/STYLE_DNA_CATALOG.json) (Image 2) using [references/prompt-templates.md](./references/prompt-templates.md).
- Commit `C0`, inspect at `300%` alongside a `1:1` character sprite, and get user sign-off BEFORE continuing!

### Stage 2 — Spiral Domino Expansion (`T1..TN`), V5.1 DP Restitch & V5.2 Seam-Bridge
For each remaining tile in `plan.json` (using your OWN committed `C0` upscaled `5.25× Point` as Image 2 for 100% internal consistency!):
```bash
uv run --with pillow --with numpy python3 tools/domino_v52.py guide --work ./scene_work/domino --tile T1
# Paint T1 via Mode A (API) or Mode B (Web Relay) -> ./scene_work/domino/T1/raw.png
uv run --with pillow --with numpy python3 tools/domino_v52.py commit --work ./scene_work/domino --tile T1 --raw ./scene_work/domino/T1/raw.png
```
After all tiles commit:
```bash
uv run --with pillow --with numpy python3 tools/domino_v52.py restitch --work ./scene_work/domino --out ./scene_work/master_640x360.png --margin 12
uv run --with pillow --with numpy python3 tools/domino_v52.py scan-seams --image ./scene_work/master_640x360.png --threshold 1.50
```
If `scan-seams` flags ANY straight tile border, run `bridge-guide` → paint 1 bridge tile → `bridge-apply` (see [references/seam-bridge-v52-guide.md](./references/seam-bridge-v52-guide.md)). Then lock the master:
```bash
uv run --with pillow --with numpy python3 tools/domino_v52.py lock-master \
  --master ./scene_work/master_640x360.png \
  --out-json ./scene_work/master_sha256.json --chmod-readonly
```

### Stage 3 — Matched Props, Seamless Tiles & Character Style Harmony
- **Modular Props & Variations**: Use [asset-shuffler/SKILL.md](./asset-shuffler/SKILL.md) + the bundled **104-Asset Clean-Room Starter Kit** (`asset-shuffler/gallery.html`) + `tools/asset_extractor_v2.py`.
- **Matched Character Style**:
  - For **`storybook-ink`** scenes: pair directly with root `nb3-pixel-character-craft` V2 (`iso8`, `57px` `studio_64`).
  - For **`painterly-woodland`** scenes: restyle your character using a `5.25× Point` crop of YOUR OWN finished scene as the Craft Twin (see Template P1 in [references/prompt-templates.md](./references/prompt-templates.md)) so soft hue-shifted `selout` melts seamlessly into the brushwork world!

### Stage 4 — Animated Stepped Water, 2.5D Playable Export & Automated QA Gate
- Build `BaseClean-WaterUnderbed` + `0`-dry-bleed animated water sprites (`7–9 FPS`, `0px`-gap waterfall boil) using [tools/water_25d_utils.py](./tools/water_25d_utils.py) and import into Godot 4 / Unity / Phaser 3 / HTML5 Canvas2D ([references/engine-import-guide.md](./references/engine-import-guide.md)).
- Run the mandatory forensic release audit before shipping:
```bash
uv run --with pillow --with numpy python3 tools/qa_scene_audit.py \
  --master ./scene_work/master_640x360.png \
  --sha-json ./scene_work/master_sha256.json \
  --underbed ./scene_work/underbed_640x360.png \
  --water-map ./scene_work/06_water_map.png
```
