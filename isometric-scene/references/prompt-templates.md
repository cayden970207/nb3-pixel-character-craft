# NB3 Prompt Cookbook (Pixel Isometric Scene V6.0 & Asset Shuffler)

Always use **16:9** aspect ratio (`1344×756` or `2K`) with **Image 1 = Your Layout Guide** and **Image 2 = Exact-Pitch Craft Twin** (`style-dna/.../craft_twin_*_1344x756.png` for `C0`, OR your own committed `C0` upscaled `5.25× Point` for all subsequent tiles `T1..TN`!).

---

## Template 1 — Seed Hero Tile `C0` (`storybook-ink` or `painterly-woodland`)
```text
Transform Image 1 (the 3D color layout guide) into 100% authentic, richly hand-pixeled 2D top-down 2:1 isometric pixel art strictly matching Image 2's exact 256x144 virtual pixel grid (chunky 5.25x5.25 flat-color square pixel blocks with razor-sharp 90-degree corners, zero blur, zero anti-aliasing).

1. STRUCTURE & SILHOUETTE DECOUPLING:
- Lock exact (+0, +0) geometry on all hard architectural structures (walls, stairs, bridges, counters, steps, lanterns, benches).
- Freely break rigid 3D geometry on organic foliage, rocks, and water edges into lively hand-pixeled scalloped leaf clusters, faceted mossy stones, and stepped shoreline foam.

2. UNIFIED STYLE DNA LOCK (Match Image 2):
- [For storybook-ink]: Crisp 1-block dark espresso-plum (#2b1d20) structural outlines on EVERY foreground structure, prop, trunk, and foliage silhouette; keep walkable floors, grass, dirt, and paving low-contrast and outlineless so foreground objects pop cleanly.
- [For painterly-woodland]: Warm sunlit top-left highlights vs velvety cool plum-slate and pine-indigo shadows, rich 3x tactile micro-pixel texture, and soft hue-shifted selective outlines (selout) with zero smooth airbrush gradients.

3. ABSOLUTE BANS:
ZERO soft airbrush mist/fog, ZERO volumetric sunbeams, ZERO bloom/glow, ZERO smooth gradients, ZERO blurry anti-aliasing, ZERO pure #000000 black, ZERO people/characters, ZERO UI/text, ZERO borders.
```

---

## Template 2 — Domino Expansion Tile `T1..TN` (`+0,+0` Anchor Lock)
*Image 1 = `T<k>/guide_1344x756.png` (generated with V5.2 `--erode-margin 12`), Image 2 = YOUR OWN committed `C0` upscaled `5.25× Point` (`1344×756`).*
```text
Seamlessly extend the already-pixeled locked overlap region in Image 1 to complete the entire 16:9 frame as 100% authentic hand-pixeled 2:1 isometric pixel art strictly matching Image 2's exact 256x144 (5.25x5.25px block) grid, daylight palette, and pixel texture density.

1. ZERO-DRIFT OVERLAP LOCK:
- Keep ALL already hand-pixeled overlap strips in Image 1 100% PIXEL-IDENTICAL (+0, +0 position, exact same colors, exact same square pixel grid — do not shift, blur, or recolor locked pixels!).
- Seamlessly continue rocks, foliage, paths, wood planks, and water across the eroded boundary into the unpainted guide area with ZERO straight horizontal or vertical seam lines.

2. EXACT PIXEL BLOCK & BAN RULES:
- Every pixel must be a flat uniform 5.25x5.25 square block locked to the exact 256x144 grid.
- ZERO straight cut lines, ZERO mist/fog/sunbeams, ZERO blur/bloom, ZERO pure #000000 black, ZERO characters/UI/text/borders.
```

---

## Template 3 — V5.2 Seam-Bridge Surgical Repair Tile
*Image 1 = `bridge/guide_1344x756.png` (locked 4-sided frame + 3D core band straddling the seam), Image 2 = YOUR OWN committed `C0` (`1344×756`).*
```text
Inpaint ONLY the blurred rectangular center region inside Image 1 to seamlessly bridge the already-pixeled upper and lower scenery with continuous, organic 2:1 isometric pixel art matching Image 2's exact 256x144 (5.25x5.25px) grid.

- Keep ALL surrounding unblurred border areas 100% pixel-identical (+0, +0 alignment, exact colors).
- Connect rocks, foliage boughs, grass slopes, and wood textures organically top-to-bottom across the center band with ZERO horizontal or vertical seam lines and ZERO blur.
- ZERO airbrush mist, ZERO smooth gradients, ZERO pure #000000 black, ZERO people/UI.
```

---

## Template 4 — V2 Asset Shuffler Sheet (`#38c878` Chroma-Key Extraction)
*Image 1 = outline-free `#38c878` layout massing guide (`448×252` for 3 hero trees or 6 large props; `320×180` for 8 medium props or 4 seamless `64×64` tiles), Image 2 = Clean-Room Style DNA Craft Twin.*
```text
Render every placed silhouette in Image 1 as crisp, standalone 2:1 isometric hand-pixeled game sprites strictly matching Image 2's pixel density, lighting direction (warm top-left sun, cool plum-slate shadow), and crisp 1-pixel dark espresso-plum (#2b1d20) structural outline.

- Keep the entire background 100% FLAT UNIFORM SOLID CHROMA GREEN (#38c878) — ZERO ground cast shadows, ZERO grass floors, ZERO grid boxes, ZERO labels/text, ZERO characters!
- [For Trees]: Rich, cohesive layered feathery/scalloped foliage clusters with dark bark forks peeking naturally through air windows — ZERO round cotton-ball/marshmallow spheres, ZERO stiff vertical hanging spaghetti strands!
- [For Architectural Props / Counters / Signs]: Ruler-straight 2:1 isometric perspective with all base feet sitting squarely on the 2:1 ground plane!
- [For 64x64 Ground/Floor Tiles]: Low-contrast, OUTLINELESS (zero dark borders!) repeating tile texture filling each square cleanly edge-to-edge.
- ZERO pure #000000 black, ZERO green color spill onto sprites, ZERO blur/anti-aliasing.
```

---

## Template P1 — Painterly-Pixel Character Style Harmony Restyle
*Image 1 = Outline-free `#38c878` character pose grid (from root `nb3-pixel-character-craft` mannequins!), Image 2 = `5.25× Point` crop of YOUR OWN finished `painterly-woodland` scene.*
```text
Paint the character poses in Image 1 in the EXACT Painterly-Pixel brushwork style, warm top-left morning lighting, desaturated earthy midtones, and velvety cool plum-slate shadows of Image 2 — so the character blends naturally onto Image 2's wooden bridge and terrain without looking like a flat cartoon sticker!

- Replace harsh uniform thick dark cartoon outlines with SOFT HUE-SHIFTED SELECTIVE OUTLINES (selout: deep warm umber on hair/skirt, muted slate-indigo on dark knitwear).
- Maintain exact locked face, hairstyle, glasses, and outfit across every frame and direction; ZERO eyes/face on back views (NE, N, NW); ZERO baked furniture on seated poses.
- Flat solid #38c878 chroma-key background ONLY; ZERO ground shadows, ZERO blur, ZERO pure #000000 black or pure #FFFFFF white.
```
