# V5.2 Eroded-Margin Domino & Forensic Seam-Bridge Guide

## Why Classic Domino Maps Still Get Subtle Straight-Line Seams
Even when overlapping tiles report low pixel MAE (`1.4–2.8`), a classic domino stitch can leave a razor-straight horizontal or vertical line right along the seed tile `C0`'s outer border (`y = 108`, `x = 192`, etc.):
- **Root Cause (Seed-Tile Edge Horizon Artifact)**: When `C0` is painted alone first, the image model naturally terminates rocks, shadows, and branches along `C0`'s frame edge. Locking `C0`'s outer `12px` rim as frozen ground truth forces neighbor tile `T1` to preserve that straight horizon cutoff forever.

---

## The 3-Layer V5.2 Prevention & Cure

### 1. Prevention: V5.2 Eroded-Margin Domino (`--erode-margin 12`)
`tools/domino_v52.py guide` automatically erodes the outer `12px` perimeter of `locked_mask` before stamping locked anchors into each new neighbor guide. The neighbor tile locks onto the safe interior core while organically re-synthesizing right across the former frame border!

### 2. Prevention: Interior-Constrained V5.1/V5.2 DP Restitch (`--margin 12`)
`tools/domino_v52.py restitch --margin 12` computes the minimum-RGB-error Dynamic Programming seam cut strictly inside `[margin, overlap - margin]`, forbidding seams from hugging any tile edge.

### 3. Cure: Forensic Straight-Line Scanner + Surgical Seam-Bridge
Always run `scan-seams` on your stitched master:
```bash
uv run --with pillow --with numpy python3 tools/domino_v52.py scan-seams \
  --image ./scene_work/master_640x360.png --segment 32 --threshold 1.50
```
If any `32px` tile-border segment reports `ratio > 1.50`:
1. **Generate a Seam-Bridge Guide** centered directly OVER the offending line (`±32px` above/below):
   ```bash
   uv run --with pillow --with numpy python3 tools/domino_v52.py bridge-guide \
     --master ./scene_work/master_640x360.png \
     --base-guide ./scene_work/domino/base_guide.png \
     --ox 248 --oy 36 --patch-roi 32,42,214,100 \
     --out-dir ./scene_work/bridge_top
   ```
2. **Paint ONLY that 1 bridge tile** (`bridge_top/guide_1344x756.png` + `C0` Craft Twin via Template 3).
3. **Splice strictly inside its DP-cut interior** (`0` drift on all locked borders!):
   ```bash
   uv run --with pillow --with numpy python3 tools/domino_v52.py bridge-apply \
     --master ./scene_work/master_640x360.png \
     --bridge-dir ./scene_work/bridge_top \
     --raw ./scene_work/bridge_top/raw.png \
     --out ./scene_work/master_v52_seamless.png
   ```
4. Re-run `scan-seams` and visually confirm at `400%` that the straight line has dropped to natural baseline (`ratio ~1.0–1.35`).
