# ☕ Pixel Barista — Studio Monorepo Evolution Roadmap (Phase 2)

> **Current Phase (Phase 1 — Branch `feat/pixel-isometric-scene`)**: Battle-test `pixel-isometric-scene` V6.0 + `pixel-asset-shuffler` V1.0 side-by-side without disrupting `main` (`nb3-pixel-character-craft` V2).
>
> **Next Phase (Phase 2 — Studio Cutover & Rename to `pixel-barista`)**: Once isometric blind-tests pass end-to-end, reorganize into a unified Multi-Skill Monorepo (GitHub rename automatically 301-redirects all existing `nb3-pixel-character-craft` URLs!).

---

## Target `pixel-barista` Studio Architecture

```text
pixel-barista/
├── README.md                          # Unified Studio hub + module matrix + showcase gallery
├── .claude-plugin/marketplace.json    # One-click full Studio OR individual skill installation
├── core/                              # Shared pixel engine (single source of truth)
│   ├── style_dna/                     # Clean-Room Worldview Style Packs (storybook-ink, painterly-woodland, chibi-bright, xianxia...)
│   ├── extract/                       # 24x24 virtual-grid sub-pixel extractor, binary alpha, enclosed chroma sweep
│   ├── stitch/                        # V5.1 DP Restitch + V5.2 Eroded-Margin + Seam-Bridge + Straight-Line Scanner
│   ├── water_25d/                     # 7-9 FPS stepped water, EDT SDF, 2.5D depth16 + Bayer X-Ray
│   ├── nb3_bridge/                    # Dual-Channel Mode A (Auto API) + Mode B (Zero-API Web Relay)
│   └── qa/                            # Automated headless Chromium + forensic pixel release gates
├── skills/
│   ├── pixel-character/               # [Shipped V2] iso8 / topdown4 / side2 + 14 actions + Painterly-Pixel restyle
│   ├── pixel-isometric-scene/         # [Testing in this branch] Zero-Blender Three.js -> 5.25x Domino -> 2.5D Playable
│   ├── pixel-asset-shuffler/          # [Testing in this branch] 104+ Clean-Room Starter Kit + Species/Season/Style Shuffle
│   ├── pixel-topdown-scene/           # [Planned] 3/4 Top-Down RPG maps reusing core/stitch + core/water_25d
│   ├── pixel-pets/                    # [Planned] Quadruped/avian/fantasy pets & mounts (CC0 IK skeletons)
│   └── pixel-fx-animation/            # [Planned] Complex multi-frame FX (waterfalls, spells, combat, cooking/fishing loops)
├── scripts/sync_core_to_skills.py     # Vendors minimal core tools into each skill so standalone `npx skills add --skill ...` works zero-error
└── studio-viewer/                     # Unified browser workbench (Character Turntable + Scene Walktest + Asset Shuffler Gallery + FX Player)
```

## Core Philosophy: Unified Worldview Style DNA
Every module in **Pixel Barista** locks onto ONE chosen `style_dna` and ONE metric scale (`24.0` or `32.0 ortho-px/m`) — so characters, interiors, exteriors, trees, street furniture, pets, and animated water generated across separate sessions always look hand-drawn by the exact same indie studio.
