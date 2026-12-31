<!-- Copyright (c) 2026 Timothy Charles Holborn. Licensed under CC BY-NC-ND 4.0 -->
# Model Completion Claims — `cotter-bend-river`

- **Timestamp (UTC):** `2026-12-29T00:54:57.184761+00:00`
- **Maturity Tier:** `M1` (Track B `SOTA-11` verified binary upgrade; human art review pending)
- **Art Approval:** `"PENDING_HUMAN_REVIEW"` (never self-awarded)
- **License / Policy:** `CC-BY-NC-ND-4.0` / `PC-PAYDOWN-1.0`

## Artifact SHA-256 & Metrics
- **Primary Runtime `.10d`:** `dist/cotter-bend-river-pbr.10d` (`715d2bb2dd2760f374752a2a7b9a18b3ec4e8822ab89567a34c67432e2cb435c`, `130176` B, `non_render_ratio=0.0`)
- **Sealed `.hmc` (`QBDL` v1):** `dist/cotter-bend-river.hmc` (`f6a6a7a243e8cc7ebc46ece91c5f2557d5663a67f67d6b41f9a7e66c7cfe9734`, `21049344` B, `ktx2_count=3`, `res=1024x1024`)
- **Geometry:** `2854` verts, `5520` tris, `dims=[1158.3999, 55.41, 1068.09]`, `min_y=19.86`
- **UV Coverage:** `u=[0.02, 0.98]`, `v=[0.02, 0.98]` (`96.0%` V)
- **Materials:** `1` (`MAT5` unit factor lock `base_color=[1,1,1,1]`, `roughness=1.0`, `TXVR 0x0412`)
- **Skeletal Rig:** `has_skl2=False`

## Delivery Targets (`REQ-ASSET-01`)
| Target | Path | Status | Evidence |
|---|---|---|---|
| **Open Master (Editable)** | `dist/open-master/cotter-bend-river-open-master.json` | Sealed | `master_10d` + source `.vibe` + `.qar` backup |
| **Film (`H5`)** | `dist/derivatives/cotter-bend-river-film-h5.10d` | Generated | `sha256=56eba7af5cb92045...` |
| **Open-World Game (`H4` slim)** | `dist/derivatives/cotter-bend-river-game-h4-slim.10d` | Generated | `sha256=715d2bb2dd2760f3...` |
| **Cartoon (Stylized)** | `dist/derivatives/cotter-bend-river-cartoon.10d` | Generated | `sha256=da9141af94a36ccb...` |

## Honest Open IDs
- `HG-4`: Human visual art acceptance (`art_approval: "PENDING_HUMAN_REVIEW"`).
- Note: Procedural PBR texture synthesis / neural-v2 promotion completed; hero photogrammetry/sculpting polish remains open for human art-director sign-off.
