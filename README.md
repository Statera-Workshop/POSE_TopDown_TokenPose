# POSE_TopDown_TokenPose

**PAI-SG Phase 11 `TokenPose` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| TokenPose | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.998 | 5 / 5 |

## Method

Keypoint tokens in a transformer, decoded to heat maps. Reference: the mean pose; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Li et al., TokenPose: Learning keypoint tokens for human pose estimation, ICCV 2021

## Results

Data: SYNTHETIC articulated figures: 13 joints drawn as coloured limbs on a textured background with distractors, 128x96, one figure per image; 1,024 fixed test images. No human images.

Value: PCK@0.1 (joint within 10 % of the figure height).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_tokenpose` | 0.998 | 0.613 | 0.812 | 0.600 -> 0.031 | pass |
| 778 | `po_tokenpose_s778` | 0.998 | 0.612 | 0.812 | 0.608 -> 0.034 | pass |
| 779 | `po_tokenpose_s779` | 0.999 | 0.613 | 0.813 | 0.592 -> 0.030 | pass |
| 780 | `po_tokenpose_s780` | 0.998 | 0.612 | 0.812 | 0.607 -> 0.032 | pass |
| 781 | `po_tokenpose_s781` | 0.998 | 0.614 | 0.814 | 0.591 -> 0.030 | pass |

All 5 finished seeds: mean 0.998, range 0.998 - 0.999 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 477952 |
| bs | 32 |
| train_min | 2.1 |
| pck_005 | 0.9887 |
| mean_pose_pck | 0.6125 |
| peak_vram_gb | 0.36 |

</details>

Synthetic figures only: this says nothing about accuracy on real people (COCO, MPII, Human3.6M).

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `po_tokenpose_model.pth` (1.9 MB), SHA-256 `7116aa6d15467be172ca9b9d9495556bd1496b96b2c4f9eef275d6f6337f573f`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose.py --model tokenpose --name po_tokenpose
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
