# Widened-range evaluation for ACT cup stacking

Evaluation protocol and generalization study for Group 2's course project in
*Physical AI (TAICA, Fall 2026)*: a Franka arm in Isaac Sim stacks a blue cup on a pink cup, trained with ACT.

**Team project:** [koIsNice/physical-ai26-course-project](https://github.com/koIsNice/physical-ai26-course-project)
(this folder also lives there as `sd411_widened_eval/`) ·
dataset [PAI202601/cup-stacking-v23-control10-keyboard-755](https://huggingface.co/datasets/PAI202601/cup-stacking-v23-control10-keyboard-755) ·
checkpoint [PAI202601/act-v23m-s42-200k](https://huggingface.co/PAI202601/act-v23m-s42-200k)

**My part:** the evaluation protocol (same start poses for every model, paired exact McNemar tests,
acceptance criteria fixed before training, fresh evaluation seeds), the widened-range configs,
the evaluation runs below, and the failure analysis that chose where to record new demonstrations.

## Question

The course's private test uses start positions we cannot see. With the public range nearly solved
(v23: 450/450 over three training seeds), we asked how the policy behaves when the cups start outside
that range, and which data fixes it.

## Result: v21 vs v23, same training seed, same start poses

| Range | Training seeds | v21 | v23 | v23 wins : losses | Exact McNemar p |
|---|---|---:|---:|---|---|
| Public ±10 cm (eval seed 2030) | 42/43/66 | 448/450 | 450/450 | 2 : 0 | 0.5 |
| W1 ±12 cm (3002) | 42/43 | 284/300 | 296/300 | 15 : 3 | 0.0075 |
| W2 ±15 cm (3002) | 42/43/66 | 393/450 | 420/450 | 37 : 10 | 9.8e-05 |
| W3 ±20 cm (fresh eval seed 3003) | 42/43/66 | 188/450 | 328/450 | 153 : 13 | 1.7e-31 |

![v21 vs v23](lab_results/figs/f10_v23_same_seed.png)

- The acceptance test (no loss on public, not worse on W2, significant gain on W3 with a fresh eval seed)
  was written down before v23 was trained, and v23 passed all three.
- The 24 keyboard-assisted demonstrations that separate v22 from v23 target the pink cup beyond the public
  box at high Y. In that region success rises from 44/123 to 66/123 (25 : 3, p = 2.7e-05); elsewhere there
  is no significant change. The subset was chosen after the results, but it is the region the data was
  recorded for.

![keyboard subset](lab_results/figs/f11_keyboard_subset.png)

## Evaluation configs (`eval_cfg/`)

Each file is the course evaluation file `eval/cup_stacking_eval.py` (course repo commit 60e3e6e) with only
the start-pose and lighting ranges changed. Offsets are per axis, around each cup's centre.

| File | Cup offset | Light intensity | Colour temp (K) |
|---|---|---|---|
| (public, course file) | ±10 cm | 2500–8000 | 3000–6500 |
| `wide_w1.py` | ±12 cm | 2000–9000 | 2750–7000 |
| `wide_w2.py` | ±15 cm | 1500–10000 | 2500–7500 |
| `wide_w3.py` | ±20 cm | 1000–12000 | 2000–8000 |
| `wide_w2p.py` | ±15 cm | public | public |
| `wide_w2l.py` | public | 1500–10000 | 2500–7500 |
| `wide_lc.py` | public | public (light colour variation 0.4) | public |

Run them like the public evaluation, replacing the task file:

    python scripts/rollout.py --task=<path>/wide_w3.py <same arguments as the public evaluation>

With the same `--seed`, every model sees the same 150 start poses, so results pair episode by episode.

## Data and tools

- `lab_results/csv_wide/`: one CSV per run (150 episodes): `item_id, score, blue_x, blue_y, pink_x, pink_y, light, temp`.
  `R101.csv`–`R108.csv` are short aliases of the matching full-name files.
- `RUNS.md`: index of all 66 runs, rebuilt by `python tools/run_index.py` (standard library only).
- `tools/wide_breakdown.py A.csv [B.csv]`: success inside/outside the public range and by direction;
  with two files, a paired comparison (exact McNemar).
- `tools/make_figs.py`, `tools/fig_v23.py`: rebuild every figure and its table in `lab_results/figs/`:

      uv run --no-project --with matplotlib python tools/make_figs.py
      uv run --no-project --with matplotlib python tools/fig_v23.py

## Limitations

The widened ranges are our own stress test, not the course's private configuration. W3 is still 73%,
the keyboard-subset analysis is post hoc, and everything is ACT in simulation only.
