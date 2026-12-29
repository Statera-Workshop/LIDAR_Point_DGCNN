# LIDAR_Point_DGCNN

**PAI-SG Phase 11 `DGCNN` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| DGCNN | `perception.observed_attribute` | supervised | from_scratch, S budget | pass | 0.957 | 5 / 5 |

## Method

EdgeConv with the k-NN graph recomputed in feature space.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Wang et al., Dynamic graph CNN for learning on point clouds, ACM TOG 2019

## Results

Data: KITTI Object, first 3,000 training frames: 512-point object crops (Car, Pedestrian, Cyclist, background box); every 5th frame is test.

Value: class-balanced accuracy over 4 classes (chance 0.25; minimum 0.35).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `li_dgcnn` | 0.957 | 0.250 | 0.350 | 0.536 -> 0.392 | pass |
| 778 | `li_dgcnn_s778` | 0.952 | 0.250 | 0.350 | 0.536 -> 0.393 | pass |
| 779 | `li_dgcnn_s779` | 0.951 | 0.250 | 0.350 | 0.538 -> 0.392 | pass |
| 780 | `li_dgcnn_s780` | 0.964 | 0.250 | 0.350 | 0.545 -> 0.394 | pass |
| 781 | `li_dgcnn_s781` | 0.962 | 0.250 | 0.350 | 0.539 -> 0.392 | pass |

All 5 finished seeds: mean 0.957, range 0.951 - 0.964 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 618628 |
| n_train | 10714 |
| n_test | 2765 |
| frames | 3000 |
| class_counts | [8685, 1539, 508, 2747] |
| confusion | [[1759, 1, 3, 1], [2, 316, 10, 1], [0, 1, 122, 0], [43, 14, 9, 483]] |
| train_min | 11.9 |
| peak_vram_gb | 3.34 |

</details>

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `li_dgcnn_model.pth` (2.5 MB), SHA-256 `feba15432a3d8f2038951e68e17d129ee2b9d0be79a645b7f1691794bf995761`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_lidar.py --model dgcnn --name li_dgcnn
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
