# Skin Lesion Classification Benchmark

Eight ImageNet-pretrained CNNs compared on skin lesion images from six public dataset
families, with Grad-CAM and Grad-CAM++ visual explanations. Built with PyTorch.

> **Research code only.** These models are not validated for clinical use and must not be
> used to diagnose anyone.

## What is in here

| | |
|---|---|
| **Models** | AlexNet, VGG16, InceptionV3, ResNet50, ResNet101, DenseNet201, MobileNetV2, EfficientNet-B0 |
| **Datasets** | HAM10000, ISIC 2017, 2019, 2020, 2024, FLUO-SC (clinical and fluorescence) |
| **Method** | Full fine-tuning, class-weighted cross-entropy, augmentation, early stopping |
| **Explainability** | Grad-CAM, Grad-CAM++ |
| **Outputs** | Per-model metrics, predictions, training history and comparison tables |

## How the work fits together

```mermaid
flowchart LR
    A[(Raw images<br/>+ label CSVs)] --> B[Data preparation<br/>notebooks]
    B --> C[(train/ and test/<br/>one folder per class)]
    C --> D[Training<br/>8 CNN backbones]
    D --> E[(best_weights.pth)]
    D --> F[(metrics, predictions,<br/>history, plots)]
    E --> G[Grad-CAM and<br/>Grad-CAM++]
    C --> G
    F --> H[summarize_results.py]
    H --> I[docs/RESULTS.md]
```

More diagrams are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Results at a glance

![Balanced accuracy](docs/figures/balanced_accuracy.png)

| Dataset | Classes | Test images | Best balanced accuracy | Best ROC AUC |
|---|---|---|---|---|
| HAM10000 | 7 | 2,005 | 0.786 (VGG16) | 0.958 (EfficientNet-B0) |
| ISIC 2017 | 3 | 600 | 0.693 (MobileNetV2) | 0.834 (VGG16) |
| ISIC 2019 (4 models only) | 8 | 6,191 | 0.529 (VGG16) | 0.897 (MobileNetV2) |
| ISIC 2020 | 2 | 6,541 | 0.663 (AlexNet) | 0.857 (EfficientNet-B0) |
| ISIC 2024 | 2 | 80,213 | 0.519 (EfficientNet-B0) | 0.884 (VGG16) |
| FLUO-SC clinical | 6 | 315 | 0.661 (EfficientNet-B0) | 0.914 (EfficientNet-B0) |
| FLUO-SC fluorescence | 6 | 315 | 0.659 (VGG16) | 0.903 (InceptionV3) |

Full tables are in [docs/RESULTS.md](docs/RESULTS.md).

**Read these numbers with care** ([details](docs/LIMITATIONS.md)):

- The test split was also used to pick the best epoch, so the scores are optimistic.
- 803 of 2,005 HAM10000 test images show a lesion that also appears in training.
- On ISIC 2024, about 99.9% accuracy means almost nothing: the models find at most 3 of
  79 malignant images.

## Explanations

Grad-CAM and Grad-CAM++ on one HAM10000 test image (class `akiec`). DenseNet201 and
InceptionV3 are left out because no maps were produced for them in this panel.

![Grad-CAM comparison](docs/figures/ham10000_gradcam_vs_gradcampp.png)

<sub>Source image: HAM10000 (Tschandl et al., 2018), CC BY-NC 4.0.</sub>

## Quick start

```bash
git clone <your-repository-url>
cd <repository-folder>
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Rebuild the result tables from the saved predictions (no images or GPU needed)
python scripts/summarize_results.py
```

To retrain, download the data ([docs/DATASETS.md](docs/DATASETS.md)) and follow
[docs/REPRODUCE.md](docs/REPRODUCE.md).

## Repository layout

```text
.
├── HAM10000/            prep.ipynb, HAM10000_split/ (training, explainability, results)
├── ISIC_2017/           dataprep.ipynb, organized_dataset/
├── ISIC 2019/           dataprep.ipynb, ISIC_2019_Sorted/ (one notebook per model)
├── ISIC_2020/           ISIC2020_split/ (one notebook per model)
├── ISIC_2024/           dataprep.ipynb, dataset/ (one notebook per model)
├── FLUO-SC/             prep.ipynb, CLI_data/, FLUO_DATA/
├── scripts/             summarize_results.py
├── docs/                documentation and figures
└── requirements.txt
```

Images, archives and model weights are not tracked (the working copy is about 125 GB).

## Documentation

| Document | Contents |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | Diagrams of the structure, pipeline and training loop |
| [Methodology](docs/METHODOLOGY.md) | Preprocessing, training settings, metrics, explainability |
| [Datasets](docs/DATASETS.md) | Sources, class counts, expected folder layout |
| [Reproduce](docs/REPRODUCE.md) | Step-by-step instructions |
| [Results](docs/RESULTS.md) | Every model on every dataset |
| [Limitations](docs/LIMITATIONS.md) | Known issues and suggested fixes |
