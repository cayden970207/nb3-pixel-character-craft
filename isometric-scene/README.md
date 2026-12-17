# 🏔️ Pixel Isometric Scene **V6.0** + 104-Asset Clean-Room Starter Kit (`feat/pixel-isometric-scene`)

> **Preview Branch for the upcoming [`pixel-barista`](./ROADMAP_PIXEL_BARISTA.md) Pixel Asset Studio!**  
> *Note: `main` remains 100% untouched for existing `nb3-pixel-character-craft` V2 users while we battle-test this isometric scene + asset-shuffler pipeline here.*
>
> **「零 Blender 参数化 3D 灰盒 → 5.25× 去 AI 感多米诺精绘 → V5.2 跨缝桥接无缝冻版 → 104 件统一世界观资产库 → 步进像素水体与 2.5D 可玩导出」端到端 Agent Skill 预览分支。**

---

## ✨ Visual Proofs (100% Clean-Room Original Work)

### 1. Zero-Blender `640×360` Seamless Painterly-Pixel Exterior (V5.2 Double-Key Pipeline)
Forged from a pure Three.js orthographic greybox across 9 overlapping `5.25×` tiles (`max_seam_mae = 1.45`, `0` pure `#000000`, `0` AI airbrush mist/volumetric fog):

![Morning Cascade 640x360 Final V5.2 Seamless Master](./showcases/showcase_morning_cascade_640_2x.png)

### 2. V5.2 Eroded-Margin Seam-Bridge Repair (`400%` Before vs After)
Our localized `32px` straight-line gradient scanner catches subtle Seed-Tile Edge Horizon cuts (`ratio 2.893 → 1.063`) and bridges them cleanly without touching the rest of the map:

![V5.2 Seam-Bridge 400% Before vs After](./showcases/showcase_v52_seam_bridge_proof.png)

### 3. Unified Worldview Character Harmony (`400%` Classic Ink vs Painterly-Pixel V3)
Using a `5.25×` crop of your finished scene as the Style Craft Twin proves characters can match BOTH crisp Storybook-Ink AND Painterly-Pixel brushwork worlds seamlessly:

![Painterly-Pixel Character Harmony 400% Comparison](./showcases/showcase_painterly_char_harmony.png)

### 4. Stepped `7–9 FPS` Hand-Pixeled Waterfall & `0px`-Gap Plunge Foam (`0` Dry Bleed)
![Waterfall Foam Contact 400% Proof](./showcases/showcase_waterfall_foam_contact.png)

### 5. Bundled 104-Asset Clean-Room Unified Worldview Starter Kit (`CC0-1.0`)
Open [`asset-shuffler/gallery.html`](./asset-shuffler/gallery.html) in any browser to inspect all **96 strict binary-alpha sprites + 8 seamless `64×64` outlineless ground/floor tiles** (indoor + outdoor unified `32.0 ortho-px/m` @ `57px` reference character, `0` green fringe, `0` pure black):

![104-Asset Clean-Room Unified Worldview Overview](./showcases/showcase_104_assets_overview.png)

---

## 📦 What's Inside `isometric-scene/`

| Path | Description | License |
| :--- | :--- | :--- |
| **[`SKILL.md`](./SKILL.md)** | Full V6.0 Agent Runbook (4-Question Onboarding, Pilot Gate, Mode A Auto API + Mode B Zero-API Web Relay, 5-Stage Pipeline) | MIT |
| **[`style-dna/`](./style-dna/STYLE_DNA_CATALOG.json)** | 100% Clean-Room Original Style DNA Swatches (`storybook-ink` + `painterly-woodland`) with native `256×144` & `5.25× Point 1344×756` Craft Twins | CC0-1.0 |
| **[`asset-shuffler/`](./asset-shuffler/SKILL.md)** | 104 Ready-to-Use CC0 Sprites & Seamless `64×64` Tiles + Interactive [`gallery.html`](./asset-shuffler/gallery.html) + Variation Shuffle SOP | CC0-1.0 / MIT |
| **[`tools/`](./tools/)** | 5 Zero-Hardcoded-Path Tools (`domino_v52.py`, `asset_extractor_v2.py`, `water_25d_utils.py`, `qa_scene_audit.py`, `threejs_7pass_template.html`) | MIT |
| **[`references/`](./references/)** | Battle-Tested NB3 Prompt Cookbook, Three.js 7-Pass Contract, V5.2 Seam-Bridge Guide, Godot 4 / Unity / Phaser 3 Import Specs | MIT |
| **[`ROADMAP_PIXEL_BARISTA.md`](./ROADMAP_PIXEL_BARISTA.md)** | Phase 2 Monorepo Evolution Plan toward **`pixel-barista`** (Characters + Isometric + Asset Shuffler + Top-Down + Pets + Complex FX Animations) | MIT |

---

## ⚡ Quick Start (Testing This Branch)

```bash
# 1. Clone and check out the preview branch
git clone -b feat/pixel-isometric-scene https://github.com/cayden970207/nb3-pixel-character-craft.git
cd nb3-pixel-character-craft/isometric-scene

# 2. Browse the 104 Clean-Room Assets interactively (zero build step!)
python3 -m http.server 8080
# Open http://127.0.0.1:8080/asset-shuffler/gallery.html

# 3. Verify all bundled assets & tools pass the forensic QA gate
uv run --with pillow --with numpy python3 tools/qa_scene_audit.py \
  --sprites-dir asset-shuffler/sprites \
  --tiles-dir asset-shuffler/tiles
```

Point your coding agent (Antigravity, Claude Code, Cursor, Codex) at `isometric-scene/SKILL.md` (or `isometric-scene/asset-shuffler/SKILL.md`) to start building your own zero-Blender isometric scene or shuffling unified-style props!
