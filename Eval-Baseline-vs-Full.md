# VisRU vs. single-pass baseline on V* Bench

Same model in both arms (`Qwen/Qwen3-VL-32B-Thinking-FP8`, OpenAI-compatible backend). Same 100 V* questions (a subset of the 191 in `bench/vstar/questions.jsonl`). Graded with `evals.score`.

- **baseline** — `runs/baseline_20260924_202632.jsonl`: one shot, whole frame downscaled to ~700x500, no tools.
- **full** — `runs/full_vstar.jsonl`: the VisRU agent with the full tool set (zoom, detect, ocr, segment, track, cross-check, ...) and an evidence ledger. The answer claim ends with a ledger status (`verified`, `supported`, ...).

## Headline

| | baseline | full | change |
|---|---:|---:|---:|
| Correct (of 100) | 52 | 61 | **+9 pts** |
| 95% interval (Wilson) | 42–62% | 51–70% | |
| Correct, among questions that got an answer (of 92) | 45 (49%) | 61 (66%) | +17 pts |
| Questions won only by one arm | 15 | 24 | |

"Of 92" drops the 8 questions where the agent never reported an answer (see Caveats). It is the fairer view of answer quality, but the first row is the strict one: a missing answer counts as a miss.

## By category

| category | n | baseline | full |
|---|---:|---:|---:|
| direct_attributes | 62 | 31 (50%) | **42 (68%)** |
| relative_position | 38 | 21 (55%) | 19 (50%) |

The whole gain is in **direct_attributes**: small things (colour, material, text) that a downscaled frame cannot resolve and that cropping or zooming recovers. Relative position needs no fine detail, so extra pixels help little, and the agent is no better than baseline there (-2 questions, within noise).

## Confidence in the answer is informative

Accuracy of `full` by the ledger status of the answer claim:

| status | n | accuracy | 95% interval |
|---|---:|---:|---:|
| verified | 24 | **88%** | 69–96% |
| supported | 63 | 57% | 45–69% |
| contested | 4 | 100% | 51–100% |
| hypothesis | 1 | 0% | — |

When the agent's evidence checks pass (`verified`) it is right 88% of the time, against baseline's 52% overall. The status is a usable trust signal: the baseline has no way to tell you which answers to believe.

## Cost

Mean per question:

| | baseline | full |
|---|---:|---:|
| Tool calls | 0 | 12.0 |
| Input tokens | 461 | 49,019 |
| Visual tokens | — | 6,778 |
| Wall time | — | ~480 s (median 443 s) |

The improvement is bought with roughly 100x the input tokens and several minutes per question.

## Caveats

- **Not statistically settled.** Paired, `full` wins 24 questions and `baseline` wins 15. An exact sign test on those gives p ≈ 0.20. The direction is consistent with the category story, but 100 questions is not enough to call +9 pts significant.
- **Subset only.** 100 of 191 V* questions. Run the other 91 before quoting a benchmark number.
- **8 questions got no answer.** Those are agent runs that ended `stuck` and never reported. They count as wrong in the headline row. Fixing the stuck runs is the cheapest accuracy still on the table.
- **Single run each.** No repeats, so there is no run-to-run variance estimate. The model is a thinking model sampled at nonzero temperature, so reruns will move a few questions.
- **Relative position does not improve.** Worth looking at before claiming a general gain.
- **Baseline input is tiny on purpose.** It sees the frame at ~0.34 scale (~460 input tokens). That is the point being tested (does zooming/tooling recover lost detail), but a stronger baseline at higher resolution would shrink the gap and is the natural next control.

## Reproduce

```
.venv/bin/python -m evals.score --questions bench/vstar/questions.jsonl \
evals/runs/baseline_20260924_202632.jsonl evals/runs/full_vstar.jsonl
```

(The scorer's table covers each run's own rows. Here both cover the same 100 ids, so no filtering is needed.)