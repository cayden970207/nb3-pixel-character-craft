# Zero-Blender Parametric Three.js 7-Pass Greybox Contract

You do **not** need Blender or 3D modeling software to author pixel-accurate `2:1` isometric worlds. Start from [../tools/threejs_7pass_template.html](../tools/threejs_7pass_template.html) and render all physics + color passes from one deterministic Three.js orthographic scene.

---

## 1. Canonical Scale & Resolution Tiers

| Tier | Logical Canvas | `ortho-px/m` | Hero Character Height | Domino Tile Count (`256×144`) | Best For |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Tier S (Crisp Single-Screen)** | `640×360` | `24.0` | `~44px` (`48×48` cell) | **9 tiles** (`3×3`) | Nature trails, waterfalls, cozy rooms, fast iteration |
| **Tier M (Medium District)** | `960×540` | `32.0` | `~57px` (`64×64` cell) | **25 tiles** (`5×5`) | Taverns, courtyard bridges, cozy 3-shop corners |
| **Tier M+ (Rich City High Street)** | `1280×720` | `32.0` | `~57px` (`64×64` cell) | **~36–42 tiles** | Multi-shop European high streets (6–8 bespoke facades, circular corner boutique + canal promenade!) |
| **Tier L (Multi-Screen Flagship)** | `1920×1280` | `32.0` | `~57px` (`64×64` cell) | Multi-screen domino + lossless `5.25×` prop layers | Mega coastal cafes, town hubs, multi-room interiors |

---

## 2. Exact `2:1` Pixel-Art Dimetric Orthographic Camera Math (Verified `< 0.000001 px` Drift!)
- `azimuth = 45°` (`Math.PI / 4`), **`elevation = 30.000°`** (`1 / sin(30°) === 2.000000` exact screen diamond! Do NOT use `35.264°` which yields `1.732:1`!).
- Exact Three.js camera position: **`camera.position.set(d, d * Math.sqrt(2 / 3), d)`**, `camera.lookAt(0, 0, 0)`.
- `frustumHalfW = (LOGICAL_W / 2) / ORTHO_PX_PER_M`
- `frustumHalfH = (LOGICAL_H / 2) / ORTHO_PX_PER_M`
- **ALWAYS call `camera.updateProjectionMatrix(); camera.updateMatrixWorld(true);`** BEFORE calling `Vector3.project(camera)`!
- Check gate: **`Math.max(|Δu_x| - 2|Δv_x|, |Δu_z| - 2|Δv_z|) < 0.001 px`** on BOTH X and Z ground axes!

---

## 3. Standard 7-Pass Export Contract

| Output File | Channels | Purpose |
| :--- | :--- | :--- |
| `01_color.png` | RGB | Hue-shifted daylight blockout (warm sun key + cool plum/indigo bounce — NEVER flat grey clay!) |
| `02_hard_mask.png` | L (`0/255`) | Optional Double-Key mask: `255` = keep sharp (bridges, stairs, counters, lanterns, benches), `0` = softly break 3D edges (rocks, grass, foliage) |
| `05_walk_nav.png` | RGB | `R` = continuous SDF (`128 + sdf*2`, `>=128` walkable), `G` = `elev_px * 4` (stairs/bridges/decks), `B` = surface material ID |
| `05_depth16.png` | RGBA | Overflow-safe `uint16` depth: `R = (D >> 8) & 255`, `B = D & 255` (`D = R*256 + B` up to `65,535px`, ZERO `510px` overflow on `540/720/1280px` scenes!), `G` = tag (`0` solid, `128` canopy `2×2` Bayer X-Ray, `255` ankle), `A` = `0/255` (inactive pixels strictly `RGBA=(0,0,0,0)`) |
| `06_water_map.png` | RGB | `R` = zone (`0` dry, `32` swash, `96` plunge pool, `128` creek, `192` ocean, `224` rapids, `255` waterfall), `G` = shore SDF / waterfall height, `B` = obstacle distance |
| `06_scene_meta.json` | JSON | Exact camera params, character pixel height, auto-derived `seats[]` (with facing direction), `interacts[]`, `portals[]`, and Sanity Gate report |

---

## 4. Mandatory 6 Automated Sanity Gates (Run Before Painting a Single Pixel!)
1. **Exact `2:1` Ortho Lock**: `ortho_error_px < 0.005`.
2. **Zero Void Pixels**: `0` unmodeled background gaps inside the logical frame.
3. **Zero Dry-Water Overlap**: Bridge decks, stepping stones, exposed boulders, and docks strictly masked `06_water_map.R == 0`.
4. **Full BFS Walkable Connectivity**: Every named zone (spawn, bridge, stairs, overlook deck, exits) reachable from spawn with `≥ 28–36px` clear aisle width.
5. **Clean Tree Trunk Clearance**: Minimum trunk-to-cliff/path clearance `>= 0.35m` so canopies never swallow walkways or clip through stone steps.
6. **Zero Seated Canopy Stipple**: Run `water_25d_utils.clear_seat_stipple()` over every seated character bounding box so seated actors have `0` overhanging `G == 128` Bayer X-Ray pixels!
