# Low-Light Image Enhancement for Object Detection

## A Comparative Study of Original Images, Fixed Gamma Correction, and Zero-DCE++ Using YOLO26s

## 1. Project Overview

This project investigates the impact of different low-light image enhancement techniques on object detection performance.

Although image enhancement methods aim to improve visual quality under poor illumination, better-looking images do not necessarily lead to better object detection results.

To investigate this issue, three experimental conditions are compared using the same YOLO26s object detection model and experimental settings.

## 2. Research Objectives

- Evaluate object detection performance on low-light images.
- Compare different image enhancement strategies under consistent experimental conditions.
- Investigate whether image enhancement improves object detection accuracy.
- Analyze the effect of enhancement methods on overall and category-level detection performance.

## 3. Experimental Methods

Three experimental conditions are considered:

| Method | Description |
|---|---|
| Original Images (Baseline) | Original images without enhancement |
| Fixed Gamma Correction | Gamma correction with γ = 0.7 |
| Zero-DCE++ | Learning-based low-light image enhancement |

All three conditions use YOLO26s as the object detection model.

## 4. Dataset

**Dataset:** ExDark (Exclusively Dark Dataset)

The dataset contains:

- 7,363 low-light images.
- 12 object categories.
- Training set: 5,154 images.
- Validation set: 1,480 images.
- Test set: 729 images.

The dataset is used to evaluate object detection performance under low-light conditions.

## 5. Experimental Setup

The experiments are conducted using the following configuration:

| Parameter | Value |
|---|---|
| Detection Model | YOLO26s |
| Input Image Size | 640 × 640 |
| Epochs | 10 |
| Batch Size | 8 |
| Random Seed | 42 |
| Framework | Ultralytics |
| Ultralytics Version | 8.4.216 |
| Python | 3.13.16 |
| PyTorch | 2.14.1+cu130 |
| GPU | NVIDIA Tesla T4 |
| GPU Memory | 14,913 MiB |

The same detection model and training configuration are used across the three experimental conditions to support a consistent comparison.

## 6. Evaluation Metrics

The detection performance is evaluated using:

- **Precision (P):** Measures the proportion of correct positive detections.
- **Recall (R):** Measures the proportion of actual objects successfully detected.
- **mAP@50:** Mean Average Precision at an IoU threshold of 0.50.
- **mAP@50-95:** Mean Average Precision averaged over IoU thresholds from 0.50 to 0.95.

Additional analyses include category-level evaluation, confusion matrices, and training and validation loss curves.

## 7. Experimental Results

The following reported results highlight selected performance values:

| Experimental Condition | Precision | Recall | mAP@50 | mAP@50-95 |
|---|---:|---:|---:|---:|
| Original Images | — | 69.65% | 77.37% | 51.71% |
| Fixed Gamma (γ = 0.7) | 79.00% | — | — | — |
| Zero-DCE++ | 76.75% | 68.44% | 77.00% | 51.65% |

Dashes indicate values not included in this summary. Refer to the research report for the complete experimental results.

## 8. Repository Structure

```text
Low_Light_Object_Detection/
│
├── configurations/
├── dataset_manifest/
├── data_splits/
├── prompt_history/
├── report/
│   └── figures/
├── results/
│   ├── plots/
│   └── ablation/
├── source_code/
├── .gitignore
└── README.md
```

### Directory Description

- `configurations/`: Experimental configuration files.
- `dataset_manifest/`: Dataset-related manifest information.
- `data_splits/`: Dataset split information.
- `prompt_history/`: Project-related prompt records.
- `report/`: Research report and associated figures.
- `results/`: Experimental results, plots, and ablation analysis.
- `source_code/`: Source code used in the project.

## 9. Research Focus

The central research question is:

**Does improving the visual quality of low-light images necessarily improve object detection performance?**

This study addresses this question through a comparative evaluation of conventional and learning-based enhancement approaches under consistent experimental conditions.

## 10. Authors

- Latreche Feriel
- Hamied Romaissa

**Institution:** University of El Oued

## 11. Research Report

The complete research report is available in the `report/` directory.

It presents the methodology, experimental setup, quantitative results, category-level analysis, and discussion.

## 12. Dataset and Reproducibility

The ExDark dataset is a separate research dataset. Users should obtain it from its official source and follow its applicable terms of use.

For reproducibility, use the documented experimental configurations and the corresponding source code and dataset splits provided in this repository.

---

Academic Research Project, 2026
