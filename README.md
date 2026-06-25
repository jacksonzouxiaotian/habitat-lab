# Geometry-Guided Narrow-Passage Navigation for Quadruped Robots

Simulation experiments for the paper:
**"Geometry-Guided, Failure-Aware Narrow-Passage Navigation for Quadruped Robots"**

Real-robot experiments (quadruped hardware) are reported in the paper and are
conducted separately from this repository.

---

## Overview

Narrow passages — doorways, corridors, gaps — are a fundamental failure mode for
autonomous quadruped navigation. RL-based policies trained on standard benchmarks
generalize poorly to unseen corridor geometries. This repository demonstrates that
a hand-crafted **Geometry-FSM** driven by live depth-derived features outperforms
RL baselines at zero retraining cost, and transfers directly to real robots.

**Key findings:**
- RL (PPO) achieves < 7% SR on real HM3D scenes despite 99%+ training SR
- APF+Gap classical baseline: 93.6% on HM3D
- Our Geometry-FSM: **100% on 157 HM3D val episodes** (0 collisions)
- On harder L/S-shaped synthetic corridors: **71.8% overall** (86.1% L-shaped, 65.4% S-shaped)
- D_min self-calibration adapts to real robot dimensions in ~75 episodes

---

## Repository Layout

```
narrow-passage-nav/
├── narrow_passage_rl/
│   ├── procedural_env.py            # Synthetic 2-D corridor simulator (primary)
│   ├── procedural_env_v2.py         # v2: L/S-shaped, asymmetric, false-feasible
│   ├── risk_estimator.py            # Geometric risk estimator
│   ├── failure_memory.py            # Episode-local failure memory
│   ├── cross_episode_memory.py      # Cross-episode persistent failure memory
│   ├── dmin_calibrator.py           # Bayesian D_min self-calibration
│   │
│   ├── eval_harder_benchmark.py     # v2 benchmark + TurnCommitFSM
│   ├── eval_habitat_geometry_fsm.py # Geometry-FSM on Habitat HM3D
│   ├── eval_habitat_apf_gap.py      # APF+Gap classical baseline
│   ├── eval_habitat_ppo_policy.py   # Trained NarrowPassagePolicy (RL)
│   ├── eval_habitat_fsm_ablations.py
│   ├── eval_dmin_calibration.py
│   │
│   ├── mine_habitat_passages.py     # Auto-mine passages from HM3D scenes
│   ├── generate_habitat_episodes.py # Anchor CSV → Habitat JSON dataset
│   ├── make_paper_tables.py         # Render Markdown / LaTeX tables
│   ├── plot_delta_d_phase.py
│   ├── plot_dmin_calibration.py
│   │
│   └── results/narrow_passage_rl/   # Result CSVs, paper tables, figures
│
├── habitat_task/                    # Habitat-Lab task integration
│   ├── narrow_passage_task.py       # NarrowPassageNav-v0
│   ├── geometry.py                  # depth → 19-dim feature extraction
│   ├── sensors.py                   # NarrowPassageGeometrySensor
│   ├── measures.py
│   └── rewards.py
│
├── habitat_config/
│   └── ppo_narrow_passage.yaml      # PPO training config
│
├── requirements.txt
└── README.md
```

---

## Results

### Harder Synthetic Benchmark — v2 (500 episodes, 7 corridor types)

| Method | Overall | Straight | L-shaped | S-shaped | Narrow exit | Narrow entry | Asymmetric | False-feas. |
|---|---|---|---|---|---|---|---|---|
| Rule baseline | 24.0% | 57.1% | 5.0% | 5.1% | 34.5% | 23.1% | 31.3% | 0% |
| **Geometry-FSM (ours)** | **71.8%** | **94.6%** | **86.1%** | **65.4%** | **94.8%** | 71.2% | 47.9% | 0% |
| FSM w/o alignment | 25.6% | 57.1% | 6.9% | 7.7% | 37.9% | 28.9% | 29.2% | 0% |

`false_feasible` corridors (physically impassable) yield 0% SR with 0% collision —
correctly rejected by body-margin gating.

### Habitat HM3D Generalization (157 val episodes, 20 held-out scenes)

| Method | SR | Narrow | Normal | Wide |
|---|---|---|---|---|
| PPO-SB3 baseline | 10.2% | 3.8% | 18.2% | 13.0% |
| PPO w/ geometry sensor | 6.4% | 2.5% | 10.9% | 8.7% |
| APF+Gap (Khatib 1986) | 93.6% | 92.4% | 100% | 82.6% |
| **Geometry-FSM (ours)** | **100%** | **100%** | **100%** | **100%** |
| **FSM + Failure Memory (ours)** | **100%** | **100%** | **100%** | **100%** |

### D_min Self-Calibration (300 synthetic episodes)

| Agent | SR | Reject rate |
|---|---|---|
| Oracle (D_true = 0.36 m) | 94.0% | 0% |
| Fixed wrong (D_hat = 0.56 m) | 67.7% | 32% |
| **Calibrated (ours)** | **89.3%** | 8% |

D_hat converges from 0.56 m → 0.39 m (9% error) within ~75 episodes.

---

## Installation

### Synthetic experiments only (no Habitat required)

```bash
git clone https://github.com/<your-username>/narrow-passage-nav.git
cd narrow-passage-nav
pip install numpy gymnasium stable-baselines3 matplotlib
```

### Habitat HM3D experiments

Requires [Habitat-Lab v0.3.3](https://github.com/facebookresearch/habitat-lab)
and the HM3D scene dataset.

```bash
# Install Habitat-Lab
pip install -e habitat-lab/
pip install -e habitat-baselines/

# Register the NarrowPassageNav-v0 task
# Copy habitat_task/ into your Habitat-Lab installation:
#   habitat-lab/habitat/tasks/narrow_passage/
# Copy habitat_config/ppo_narrow_passage.yaml to:
#   habitat-baselines/habitat_baselines/config/narrow_passage/
```

---

## Quick Start

### Synthetic v2 benchmark

```bash
python narrow_passage_rl/eval_harder_benchmark.py --episodes 500
```

### D_min self-calibration

```bash
python narrow_passage_rl/eval_dmin_calibration.py --n-episodes 300
python narrow_passage_rl/plot_dmin_calibration.py
```

### Habitat HM3D — mine dataset and evaluate

```bash
# Mine passages
conda run -n habitat python narrow_passage_rl/mine_habitat_passages.py \
    --scenes-dir data/scene_datasets/hm3d/val --target-episodes 800 \
    --out-train data/datasets/narrow_passage/anchors_train.csv \
    --out-val   data/datasets/narrow_passage/anchors_val.csv

# Evaluate Geometry-FSM
conda run -n habitat python narrow_passage_rl/eval_habitat_geometry_fsm.py

# Evaluate APF+Gap
conda run -n habitat python narrow_passage_rl/eval_habitat_apf_gap.py
```

---

## Method: Geometry-FSM

19-dimensional observation vector (derived from depth camera + localization):

```
obs = [d_ln, d_cn, d_rn,          # near depth: left / center / right
       d_lf, d_cf, d_rf,          # far depth
       cl, cr,                    # clearance left / right
       passage_width, body_margin,
       heading_error, lateral_offset, dist_to_goal,
       action[0], action[1],
       stuck_score, collision,
       prev_action[0], prev_action[1]]
```

| Mode | Trigger | Action |
|---|---|---|
| ALIGN | \|heading_error\| > 40° | Rotate in place toward goal |
| COMMIT | Normal geometry | 0.20 m/s forward + alignment correction |
| EXPLORE | Medium misalignment | 0.08 m/s forward + stronger correction |
| RECOVER | Collision or stuck\_score > 0.80 | Back up + reorient |
| FOLLOW\_SPACE | Depth asymmetry > 2.0 m (L/S junction) | Commit to open-arm direction |

**TurnCommitFSM** (v2): wraps the base FSM for L/S-shaped corridors.
Detects junction via near-ray asymmetry (`max_side − min_side > 2.0 m`,
`min_side < 0.30 m`), commits to the open-arm direction up to 60 steps.
Natural exit: `peak_heading_error > 30°` AND `|heading_error| < 0.35 rad`.

---

## Sim-to-Real Transfer

The FSM transfers to a real quadruped without retraining — only the 19-dim
feature vector needs to be reproduced from real sensors.

### Sensor Mapping

| Feature | Real-robot source |
|---|---|
| `d_ln/cn/rn/lf/cf/rf` | Depth camera (e.g. RealSense D435): min-pool at 6 fixed azimuth angles on horizontal projection |
| `cl, cr, body_margin` | Min-distance left/right from depth scan minus robot effective radius |
| `heading_error, lateral_offset` | SLAM / UWB + goal position |
| `dist_to_goal` | Same localization |
| `stuck_score, collision` | Velocity estimate + contact force / IMU jerk |

### Control Interface

FSM outputs `(v_x, ω_z)`. Map to the quadruped's locomotion controller.
Verify `ω_z` sign convention. Scale `v_x_max ≈ 0.06–0.12 m/s` to the gait range.

### Deployment Steps

1. Log the 19-dim vector in a known corridor; compare against simulator output.
2. Test straight corridors (FSM without TurnCommitFSM).
3. Test L-shaped corridor: verify `FOLLOW_SPACE` trigger fires at the junction.
4. Run `dmin_calibrator.py` on-robot to adapt to real body dimensions.
5. Enable `cross_episode_memory.py` — transfers unchanged.

### Sim-to-Real Risks

| Risk | Mitigation |
|---|---|
| Depth noise / missing values | Median-filter sectors; require minimum valid-point count |
| Effective radius varies with gait | D_min calibrator; add 5 cm margin to `min_side` threshold |
| Localization drift | Local odometry for `lateral_offset`; global SLAM for `heading_error` |
| `FOLLOW_SPACE` fails at real junction | Log asymmetry signal; lower threshold if needed |

---

## Dataset

HM3D val split, auto-mined from 102 scenes. Scene-level 80/20 train/val split.

| Split | Episodes | Narrow | Normal | Wide |
|---|---|---|---|---|
| train | 638 | 320 | 224 | 94 |
| val | 157 | 79 | 55 | 23 |

`narrow` = body_margin ≤ 0.15 m · `normal` = 0.15–0.40 m · `wide` > 0.40 m.

---

## Citation

```bibtex
@inproceedings{zou2025narrowpassage,
  title     = {Geometry-Guided, Failure-Aware Narrow-Passage Navigation for Quadruped Robots},
  author    = {Zou, Xiaotian and others},
  year      = {2025},
}
```

---

## Acknowledgements

Habitat HM3D experiments use [Habitat-Lab v0.3.3](https://github.com/facebookresearch/habitat-lab)
(Meta AI Research, MIT License) and the
[HM3D dataset](https://aihabitat.org/datasets/hm3d/) (Ramakrishnan et al., 2021).
