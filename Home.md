# VisRU wiki

VisRU (Visual Reasoning and Understanding) — agentic harness giving a vision-language model a workspace of images and video plus tools to zoom, detect, segment, annotate, and verify its own claims.

## Worked example — `scene_b` stills + `trial_01.mp4`

A full MCP tool session reconstructed from `sample_data/.visru/` (registry, 35 artifacts, report ledger).

- **[MCP Tools Walkthrough](MCP-Tools-Walkthrough)** — phase-by-phase agent process, every tool call with its artifact image and JSON sidecar.
- **[Scene B / trial_01 Report](Scene-B-Trial-01-Report)** — the filed report: claims, statuses, evidence, coverage gaps.

Source in the repo: `personals/example/mcp_tools/`.

## Evaluation

- **[Eval: Baseline vs Full](Eval-Baseline-vs-Full)** — VisRU agent vs single-pass baseline on 100 V* Bench questions: accuracy, per-category split, ledger-status calibration, cost, caveats.

## Tool set covered

| Tool | Purpose |
|---|---|
| `list_assets` / registry ingest | asset IDs, hashes, dimensions |
| `view` | full frames and zoom crops at explicit scale |
| `detect` | open-vocabulary boxes, independent cross-check |
| `segment` | masks |
| `sample_frames` | video contact sheets |
| `ocr` | text lines (fails on night neon, see Phase 8) |
| `overlay` | annotation |
| `submit_report` | evidence ledger, gates `verified` on 2 independent methods |
