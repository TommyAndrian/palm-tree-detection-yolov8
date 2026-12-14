# Palm Tree Detection using YOLOv8

Object detection untuk menemukan objek pohon kelapa sawit pada citra.

## Project Overview

- Deteksi satu kategori objek: pohon sawit.
- Pemeriksaan anotasi dan konsistensi dataset.
- Augmentasi citra pada data train.
- Training YOLOv8s dan evaluasi menggunakan Precision, Recall, mAP@50, dan mAP@50-95.

## Tech Stack

- Python
- Ultralytics YOLOv8
- PyTorch
- OpenCV
- Albumentations
- Roboflow
- Google Colab

## Repository Structure

```text
palm-tree-detection-yolov8/
├── notebooks/
│   └── palm-tree-detection-yolov8.ipynb
├── results/
├── .gitignore
├── requirements.txt
└── README.md
```

## Dataset

Dataset is downloaded from Roboflow at runtime. The notebook requests a Roboflow API key interactively; do not commit API keys or other credentials.

- Workspace: `capstone-djnls`
- Project: `deteksi-pohon-sawit-8tmgy`
- Version: `5`
- Export format: YOLOv8

Dataset access may require permission from the dataset owner.

## Training Configuration

| Parameter | Value |
|---|---:|
| Model | `yolov8s.pt` |
| Epochs | 45 |
| Batch size | 16 |
| Image size | 640 |
| Random seed | 42 |
| Train/validation split | 80% / 20% of original training images |

## Methodology Note

The notebook separates the original training images into train and validation subsets **before augmentation**. Augmentation is applied only to the training subset to reduce the risk of data leakage.

This is a cleaned and reproducible workflow based on the supplied notebook. Run the notebook from top to bottom to generate new metrics. Previously displayed metrics from the source notebook should not be attributed to this revised pipeline unless the experiment is rerun.

## How to Run

1. Open `notebooks/palm-tree-detection-yolov8.ipynb` in Google Colab.
2. Select a runtime (GPU recommended).
3. Run the installation and setup cells.
4. Enter your own Roboflow API key when prompted.
5. Run the remaining cells in order.
6. Upload sample test images in the inference section.

## Results

Place selected result images, plots, and evaluation summaries in the `results/` directory after rerunning the experiment. Do not upload the full dataset or large model weights unless you have a clear reason and have checked file-size and licensing constraints.

## Author

Tommy Andrian
