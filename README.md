# StockSense-R2

**Robust and Cost-Aware Deep Learning for Retail Shelf-Void Detection**

StockSense-R2 is a deep learning framework for detecting empty regions on retail shelves. It is designed to support timely replenishment, reduce stockout risk and evaluate detector reliability under realistic visual disturbances such as darkness, blur, noise, glare, low contrast and occlusion.

The framework is based on **YOLOv8s** and includes model training, confidence-threshold optimisation, independent test evaluation, test-time augmentation, robustness analysis, operational-cost estimation, computational benchmarking and publication-ready figure generation.

## Key Features

* Automatic online dataset download
* YOLOv8s-based shelf-void detection
* Reproducible train-validation-test preparation
* Independent test-set evaluation
* Confidence-threshold optimisation
* Test-time augmentation
* Robustness testing under visual perturbations
* Cost-sensitive evaluation of missed voids and false alerts
* Training-time and inference-latency measurement
* GPU-memory, parameter-count and model-size reporting
* Publication-ready PNG, PDF and SVG figures
* CSV, Excel and JSON result export
* Automatic ZIP packaging of all outputs

## Dataset

The experiments use the public **Retail Shelf Void Detection Dataset**.

The original training and validation images are combined into a development pool and then repartitioned using a reproducible annotation-count-aware split. The original test set remains untouched.

| Split            | Images | Shelf-void annotations |
| ---------------- | -----: | ---------------------: |
| Training         |    472 |                  2,176 |
| Validation       |     53 |                    250 |
| Independent test |     11 |                     64 |

The dataset contains one detection class:

```text
shelf_void
```

## Model

The framework uses a pretrained YOLOv8s detector fine-tuned for single-class shelf-void detection.

Main configuration:

```text
Model: YOLOv8s
Input resolution: 768 × 768
Maximum epochs: 100
Batch size: 8
Optimiser: AdamW
Early stopping patience: 25
Random seed: 42
```

Controlled augmentation includes:

* horizontal flipping
* limited rotation
* translation
* scaling
* shear
* colour variation
* mosaic augmentation
* low-probability mixup

## Main Results

At the selected confidence threshold of 0.50, the framework achieved:

| Metric               | Validation | Independent test |
| -------------------- | ---------: | ---------------: |
| Precision            |     0.9615 |           0.9515 |
| Recall               |     0.9000 |           0.8125 |
| mAP@0.50             |     0.8843 |           0.8038 |
| mAP@0.50:0.95        |     0.5994 |           0.5843 |
| Matched-box F1-score |     0.9284 |           0.8871 |

Test-time augmentation increased the independent test matched-box F1-score to approximately **0.8992**.

## Robustness Evaluation

The trained detector was evaluated under multiple simulated retail-camera conditions.

| Condition    | F1-score |
| ------------ | -------: |
| Clean        |   0.8992 |
| Darkness     |   0.9063 |
| Blur         |   0.8348 |
| Low contrast |   0.8939 |
| Noise        |   0.8092 |
| Glare        |   0.8906 |
| Occlusion    |   0.8281 |

The model remained comparatively stable under darkness, low contrast and glare. Blur, noise and partial occlusion caused larger performance reductions.

## Operational-Cost Analysis

StockSense-R2 includes a cost-sensitive evaluation function that assigns a higher penalty to missed shelf voids than to false detections.

The default experimental cost ratio is:

```text
False-negative cost = 5
False-positive cost = 1
```

This ratio is an experimental assumption intended to represent the greater operational impact of failing to identify an empty shelf region. It should not be interpreted as a universal retail cost ratio.

The validation threshold search supports two operating strategies:

* **Accuracy-oriented operating point:** threshold selected using the highest F1-score
* **Cost-sensitive operating point:** threshold selected using the lowest operational cost

## Computational Performance

The final model was trained and evaluated on a Tesla T4 GPU.

| Measure                  |              Result |
| ------------------------ | ------------------: |
| Training time            |       23.48 minutes |
| Mean inference latency   |      39.57 ms/image |
| Throughput               | 25.27 images/second |
| Model parameters         |       11.13 million |
| Model size               |            21.50 MB |
| Estimated complexity     |        40.90 GFLOPs |
| Peak GPU training memory |             2.57 GB |

These results indicate that the model is suitable for near-real-time retail shelf monitoring.







StockSense-R2 is a research prototype. It is not a complete commercial inventory-management system and should be validated under actual store conditions before operational deployment.
