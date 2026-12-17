# Engine Import Guide (Godot 4 · Unity · Phaser 3 · HTML5 Canvas2D)

## 1. Universal Pixel-Crispness Rules (All Engines)
- **Filter**: `Nearest` / `Point` (`imageSmoothingEnabled = false` in Canvas2D, `TEXTURE_FILTER_NEAREST` in Godot 4, `FilterMode.Point` in Unity, `pixelArt: true` in Phaser 3).
- **Compression**: **Lossless / Uncompressed** (NEVER DXT/BCn/ETC lossy compression on pixel art or `05_depth16.png` / `06_water_map.png` data maps!).
- **Camera Zoom**: Prefer clean integer or `0.5×` stepped gameplay zoom (`3.00×` default for `640×360` -> crisp `1920×1080` fill; `2.25×`–`3.20×` for `960×540` / `1920×1280`). Snap camera scroll `(camX, camY)` to exact logical pixels.

---

## 2. 2.5D Depth Occlusion & `2×2` Bayer X-Ray Shader Contract
Decode `05_depth16.png` (RGBA) per screen pixel `(x, y)`:
```glsl
// Overflow-safe uint16 1px-precision occluder depth D in [0..65535]:
float D_occ = depth_tex.r * 255.0 * 256.0 + depth_tex.b * 255.0;
float D_actor = actor_foot_y + actor_elev_px; // Universal 2.5D depth formula

bool occluded = (depth_tex.a > 0.5) && (D_occ > D_actor);
bool is_canopy_xray = (abs(depth_tex.g * 255.0 - 128.0) < 16.0);

if (occluded) {
  if (is_canopy_xray) {
    // 2x2 Bayer checkerboard X-Ray silhouette behind tree canopies / roof eaves
    bool bayer = ((int(px.x) + int(px.y)) & 1) == 0;
    if (bayer) discard; // Let spirit-jade tinted player silhouette peek through!
  }
  // Solid wall / foreground bridge rail / backrest (G == 0): occlude cleanly (0 stipple!)
}
```
> **Foreground Architecture Exclusion Law**: For lossless prop layers placed behind foreground ceiling beams or bridge railings, subtract the foreground mask (`prop_alpha &= ~top_overlay`) at bake time so props never paint over foreground rails.

---

## 3. Stepped `7–9 FPS` Hand-Pixeled Water Contract
- Quantize animation time cleanly: `frame = floor(t * fps) % frame_count` (`9 FPS` for waterfalls & plunge boils; `7 FPS` for creek rapids, ocean surf & minnows; `3–6 FPS` for lilypads, ripples & drifting leaves).
- **Hard Zero-Dry-Bleed Law**: Mask EVERY water sprite & procedural ripple pixel strictly against `06_water_map.R > 0`. Verify `audit_dry_bleed() == 0`.
- **Waterfall Plunge-Foam Tight Contact Law**: Anchor `plunge_boil` sprites so white boiling foam overlaps the bottom `3–5px` of every falling waterfall chute (`0px` dark-water gap!) while still respecting exposed islet rocks (`06_water_map.R == 0`).

---

## 4. Walkable SDF Physics (`05_walk_nav.png`)
- Decode per logical pixel `(u, v)`:
  - `sdf_px = (walk.r - 128.0) * 0.5` (`>= 0` walkable, `< 0` blocked — compute central-difference gradient `(∇x, ∇y)` for buttery smooth wall-sliding!).
  - `elev_px = walk.g * 0.25` (smoothly lifts character screen `Y` over curved stone steps and arched footbridges!).
  - `surface_id = walk.b` (`40` wood, `80` sand, `120` stairs, `160` dirt trail, `200` stone, `240` wet tidal swash).
