# VLA_Compact_LoHoVLA

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `control.action_policy` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | LIBERO-Spatial demonstrations at 64 x 64, open loop |
| Verdict | **pass** - converged, better than the mean action |
| Metric | val action error, 16 steps, normalised (lower is better) = **0.5088** (reference: chance / trivial baseline = 0.8008) |
| Training loss, first 10 % → last 10 % | 2.38406 → 0.05041 |
| Compute | 0.067 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

LoHoVLA (Yang et al. 2025): one network predicts the sub-task and then the actions. Workshop: sub-task = four labels (phase of the grasp, main direction of motion) instead of text; open loop, normalised actions; with the images of other frames 0.9565 (information); 9.7 M parameters, 20000 steps, batch 32, 41391 train windows, 320 val windows; peak VRAM 3.2 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/rob4c.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/rob4c.py --model lohovla
python - <<'EOF'
import json; print(json.load(open("runs/rob4_lohovla/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
