# visru report — scene_b stills & trial_01.mp4

Report ID: `s_20260911_215013` · Date: 2026-09-11 · Process: [MCP Tools Walkthrough](MCP-Tools-Walkthrough)

## Right-side storefront signs

All read at 2.0x view scale (at or above inspected_scale).

| Sign | Asset | Artifact | Status |
|---|---|---|---|
| BED BATH & BEYOND (vertical neon) | im_9b9e3fc49d75 | a_0003 | verified |
| TRADER JOE'S (vertical neon) | im_9b9e3fc49d75 | a_0003 | verified |
| TRADER JOE'S (red billboard) | im_0f91bbd97367 | a_0013 | verified |
| PARK (parking garage, repeated "PARK PARK") | im_9b9e3fc49d75 | a_0006 | supported |
| CHASE (bank, octagon logo) | im_9b9e3fc49d75 | a_0007 | supported |

- BED BATH & BEYOND and both TRADER JOE'S signs **verified** — same sign read in first and last still (cross-frame corroboration a_0033 / a_0035 / a_0005).
- PARK and CHASE **supported** only — one native-scale view each; OCR returned no text on the night signage (a_0030 / a_0031). Legible to the eye, no independent second method.

## Pedestrians in the roadway

| Frame | Asset | Count | Methods |
|---|---|---|---|
| First | im_9b9e3fc49d75 | 3 | visual crop a_0008 (pair + 1 on lane markings) + detector a_0010 (marks 1,2,3; mark 9 duplicate; other marks on sidewalks) — agree |
| Last | im_0f91bbd97367 | 0 | visual crop a_0012 (left group on sidewalk beside parked car) + detector a_0011 (all 11 marks on sidewalk/background, none in near roadway) — agree |

Cross-check: count drops 3 to 0 over the ~2 s span (20 frames @ 0.1 s) as the crossing group clears the road. Consistent.

## trial_01.mp4 — intersection street-name sign

**MANCHESTER** — frame ref `vid_6499ca3d4837#108`, artifact a_0027.

Legibility window:
- #75 (t=7.5s) — too small/blurred
- #91 (t=9.1s) — partial "anchester" (a_0026)
- #100 (t=10.0s) — readable
- #108 (t=10.8s) — fully legible "Manchester" (a_0027), at or above inspected_scale, just before ego crosses

## Assets NOT inspected at native scale

- **18 middle scene_b stills**: im_62813d5f4edc, im_26e4ccc642db, im_902638fb2cb4, im_c817979be8d8, im_b8cedb3e422e, im_f3a6efd05f2b, im_25f08d79d2e5, im_193134f43b61, im_73b5cffb877f, im_d286eb811ce1, im_20ff69a7f82a, im_e9459583fd1a, im_5faa7e329529, im_6aa18c4093e5, im_d350a865eed0, im_4daee0ad80da, im_ec93c912620e, im_dc38b0e995ec. One scene 0.1 s apart, signs static, only first/last frames bear on the questions.
- **trial_01.mp4**: all frames except #42, #58, #75, #91, #100, #108 seen only as 0.26x thumbnails (a_0014). Frames outside the Manchester approach not needed.
