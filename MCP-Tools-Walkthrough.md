# visru MCP — agent process walkthrough

Reconstructed from `sample_data/.visru/` (registry + 35 artifacts + report ledger).
Every tool call writes a PNG and a JSON sidecar to `.visru/artifacts/`; the final
report lands in `.visru/ledger/`. Filed result: [Scene B / trial_01 Report](Scene-B-Trial-01-Report).

Task: read every right-side storefront sign in the `scene_b` stills, count roadway
pedestrians in the first and last still, find where the `trial_01.mp4` intersection
street-name sign becomes legible, and file a report.

---

## Phase 0 — Ingest (`.visru/registry.json`)

20 stills + 1 video registered. Each asset gets a content hash and dimensions; the
agent never guesses IDs, it reads them here.

```json
{
  "id": "im_9b9e3fc49d75", "kind": "image",
  "paths": ["scene_b_1546479680612194.jpg"],
  "width": 1920, "height": 1280, "sha256": "9b9e3fc49d75…"
}
{
  "id": "vid_6499ca3d4837", "kind": "video",
  "paths": ["trial_01.mp4"],
  "width": 1920, "height": 1280, "fps": 10.0, "frames": 198, "duration": 19.8
}
```

- 20 `im_*` stills (`scene_b_*.jpg`), first = `im_9b9e3fc49d75`, last = `im_0f91bbd97367`.
- 1 `vid_*` (`trial_01.mp4`), 198 frames @ 10 fps.

---

## Phase 1 — Overview of first & last still

Full-frame `view` at ~1.04x to locate the right-side signage and the pedestrians.

| a_0001 — first still | a_0002 — last still |
|---|---|
| ![a_0001](artifacts/a_0001.png) | ![a_0002](artifacts/a_0002.png) |

```json
{ "id": "a_0001", "kind": "view", "parent": "im_9b9e3fc49d75",
  "params": {"box": [0,0,1920,1280]},
  "transform": {"scale": 1.0417} }
```

Signs spotted on the right: BED BATH & BEYOND, TRADER JOE'S (neon + red billboard),
PARK garage, CHASE.

---

## Phase 2 — Tight sign crops at 2.0x (first still)

The workspace rule: only trust a small-object/text reading the tool reports "at or
above inspected_scale". Each crop below is `scale: 2.0`.

| a_0003 · BED BATH & BEYOND + TRADER JOE'S neon | a_0004 · gap (wall, no sign) | a_0005 · red TRADER JOE'S billboard |
|---|---|---|
| ![a_0003](artifacts/a_0003.png) | ![a_0004](artifacts/a_0004.png) | ![a_0005](artifacts/a_0005.png) |

| a_0006 · PARK | a_0007 · CHASE |
|---|---|
| ![a_0006](artifacts/a_0006.png) | ![a_0007](artifacts/a_0007.png) |

```json
{ "id": "a_0003", "kind": "view", "parent": "im_9b9e3fc49d75",
  "params": {"box": [1160,300,1300,560]},
  "transform": {"x0": 1160, "y0": 300, "scale": 2.0} }
```

---

## Phase 3 — Roadway pedestrians, visual crops

| a_0008 · first still, crossing group | a_0009 · last still, left group |
|---|---|
| ![a_0008](artifacts/a_0008.png) | ![a_0009](artifacts/a_0009.png) |

`a_0008` box `[560,640,860,780]` — a pair + 1 on the lane markings (in the roadway).

---

## Phase 4 — Detector cross-check (`detect`, query "person")

Independent second method for the pedestrian counts. Boxes are in source pixels;
threshold 0.1.

| a_0010 · first still, 9 marks | a_0011 · last still, 11 marks |
|---|---|
| ![a_0010](artifacts/a_0010.png) | ![a_0011](artifacts/a_0011.png) |

```json
{ "id": "a_0010", "kind": "detect", "parent": "im_9b9e3fc49d75",
  "params": {"queries": ["person"], "box": [0,0,1920,1280], "threshold": 0.1},
  "marks": [
    {"id": 1, "label": "person", "box": [741.6,637.0,774.2,728.2], "score": 0.289},
    {"id": 2, "label": "person", "box": [608.6,636.5,640.3,728.6], "score": 0.264},
    {"id": 3, "label": "person", "box": [640.8,632.6,670.1,723.8], "score": 0.255},
    {"id": 9, "label": "person", "box": [652.3,615.8,673.9,653.3], "score": 0.113}
    // …marks 4,5,6,7,8 fall on sidewalks
  ] }
```

Reading: marks 1,2,3 are in the roadway (mark 9 is a duplicate head of mark 3); the
rest sit on sidewalks. **Visual (a_0008) and detector (a_0010) agree → 3.**

---

## Phase 5 — Last-still pedestrians re-inspected

`a_0011` returned 11 marks, so the agent re-cropped to check whether any are actually
on the road.

![a_0012](artifacts/a_0012.png)

`a_0012` box `[60,640,340,830]` @2.0x — the group is on the **sidewalk** beside a
parked car. **Visual + detector agree → 0 in the roadway.** Count drops 3 → 0 across
the ~2 s scene as the crossers clear the road.

---

## Phase 6 — Red TRADER JOE'S billboard (last still)

![a_0013](artifacts/a_0013.png)

`a_0013` box `[1580,460,1740,610]` @2.0x — "…ADER / …OE'S" legible.

---

## Phase 7 — Video: find & read the intersection street-name sign

### 7a. Contact sheet (`sample_frames`)

![a_0014](artifacts/a_0014.png)

```json
{ "id": "a_0014", "kind": "contact_sheet", "parent": "vid_6499ca3d4837",
  "params": {"n": 12, "cells": [
    {"ref": "vid_6499ca3d4837#42",  "index": 42,  "time": 4.2},
    {"ref": "vid_6499ca3d4837#58",  "index": 58,  "time": 5.8},
    {"ref": "vid_6499ca3d4837#75",  "index": 75,  "time": 7.5},
    {"ref": "vid_6499ca3d4837#91",  "index": 91,  "time": 9.1},
    {"ref": "vid_6499ca3d4837#108", "index": 108, "time": 10.8}
    // …9, 25, 124, 141, 157, 174, 190
  ]} }
```

### 7b. Frame overviews at native scale

| a_0017 · #42 | a_0015 · #58 | a_0016 · #75 |
|---|---|---|
| ![a_0017](artifacts/a_0017.png) | ![a_0015](artifacts/a_0015.png) | ![a_0016](artifacts/a_0016.png) |

| a_0021 · #91 | a_0024 · #100 |
|---|---|
| ![a_0021](artifacts/a_0021.png) | ![a_0024](artifacts/a_0024.png) |

### 7c. Zooming the corner pole across the approach

| a_0018 · #58 pole | a_0019 · #75 pole | a_0020 · #75 blade |
|---|---|---|
| ![a_0018](artifacts/a_0018.png) | ![a_0019](artifacts/a_0019.png) | ![a_0020](artifacts/a_0020.png) |

| a_0022 · #91 | a_0023 · #91 | a_0026 · #91 "anchester" | a_0025 · #100 |
|---|---|---|---|
| ![a_0022](artifacts/a_0022.png) | ![a_0023](artifacts/a_0023.png) | ![a_0026](artifacts/a_0026.png) | ![a_0025](artifacts/a_0025.png) |

### 7d. Legible: **MANCHESTER** at #108

![a_0027](artifacts/a_0027.png)

```json
{ "id": "a_0027", "kind": "view", "parent": "vid_6499ca3d4837#108",
  "params": {"box": [400,470,560,530]},
  "transform": {"scale": 2.0} }
```

Progression: too small at #75 → partial "anchester" at #91 (a_0026) → readable #100 →
fully legible "Manchester" at #108 (a_0027), just before the ego crosses.

---

## Phase 8 — OCR cross-check (fails on night neon)

The agent tried `ocr` as an independent second method for the signs. On the dim/neon
text it returned garbage or nothing.

| a_0028 · TJ neon | a_0029 · TJ billboard | a_0030 · PARK | a_0031 · CHASE | a_0032 · Manchester |
|---|---|---|---|---|
| ![a_0028](artifacts/a_0028.png) | ![a_0029](artifacts/a_0029.png) | ![a_0030](artifacts/a_0030.png) | ![a_0031](artifacts/a_0031.png) | ![a_0032](artifacts/a_0032.png) |

```json
{ "id": "a_0028", "kind": "ocr", "parent": "im_9b9e3fc49d75",
  "params": {"box": [1160,300,1340,560]},
  "marks": [
    {"id": 1, "label": "KCAWR", "score": 0.61},   // mirror/misread of TRADER
    {"id": 2, "label": "J",     "score": 0.98}
  ] }
// a_0029, a_0030, a_0031, a_0032: 0 text lines above min_confidence
```

Consequence: OCR could not corroborate any sign, so a different second method was
needed for verification.

---

## Phase 9 — Cross-frame confirmation (the working second method)

Same neon read in a *different* still = an independent check. The agent re-cropped the
neon in the last still.

| a_0033 · BED BATH & BEYOND (last still) | a_0034 · miss (wall) | a_0035 · TRADER JOE'S (last still) |
|---|---|---|
| ![a_0033](artifacts/a_0033.png) | ![a_0034](artifacts/a_0034.png) | ![a_0035](artifacts/a_0035.png) |

`a_0033` + first-still `a_0003` → BED BATH & BEYOND agrees across frames.
`a_0035` + `a_0003` → TRADER JOE'S agrees across frames.

---

## Phase 10 — Report (`.visru/ledger/s_20260911_215013.json`)

8 claims filed. The tool gate: `status: "verified"` requires a passing independent
check listing ≥2 methods; otherwise `status: "supported"`.

```json
{ "claim_id": "peds_first", "status": "verified",
  "text": "First scene_b frame (im_9b9e3fc49d75): 3 pedestrians in the roadway",
  "evidence": ["a_0008", "a_0010"],
  "checks": [{
    "kind": "visual-vs-detector",
    "methods": ["view crop a_0008 (pair + 1 on lane markings)",
                "detect a_0010 (marks 1,2,3 in roadway; mark 9 duplicate)"],
    "result": "agree"
  }] }
```

| Claim | Result | Status | Evidence |
|---|---|---|---|
| BED BATH & BEYOND | verified | cross-frame agree | a_0003, a_0033 |
| TRADER JOE'S (neon) | verified | cross-frame agree | a_0003, a_0035 |
| TRADER JOE'S (billboard) | verified | cross-frame agree | a_0013, a_0005 |
| PARK | supported | single view; OCR blank (a_0030) | a_0006 |
| CHASE | supported | single view; OCR blank (a_0031) | a_0007 |
| First-frame roadway peds = 3 | verified | visual vs detector agree | a_0008, a_0010 |
| Last-frame roadway peds = 0 | verified | visual vs detector agree | a_0012, a_0011 |
| Street sign = MANCHESTER (#108) | verified | cross-frame legibility | a_0026, a_0027 |

### Method summary

| Tool | Purpose | Artifacts |
|---|---|---|
| registry ingest | asset IDs + hashes | registry.json |
| `view` | full frames + 2.0x crops | a_0001–a_0009, a_0012, a_0013, a_0015–a_0027, a_0033–a_0035 |
| `detect` | pedestrian cross-check | a_0010, a_0011 |
| `sample_frames` | video contact sheet | a_0014 |
| `ocr` | attempted text cross-check (failed on night signage) | a_0028–a_0032 |
| `submit_report` | ledger | s_20260911_215013.json |
