# Reproducing the experiments

## Requirements

- Python 3 and the packages in `requirements.txt`
- An NVIDIA GPU (the original runs used Tesla V100 32 GB)
- Disk space: the full working copy, with data and weights, is about 125 GB

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

The first run of each model downloads its ImageNet weights.

## 1. Prepare the data

Download the data ([DATASETS.md](DATASETS.md)), then run the preparation notebook from
its own folder.

| Dataset | Notebook | Notes |
|---|---|---|
| HAM10000 | `HAM10000/prep.ipynb` | Copies images into class folders, then splits 80/20 |
| ISIC 2017 | `ISIC_2017/dataprep.ipynb` | **Moves** the extracted images, so keep the zip files |
| ISIC 2019 | `ISIC 2019/dataprep.ipynb` | Delete the empty `UNK` folders (and any other empty class folder) before training, or `ImageFolder` fails |
| ISIC 2020 | none | Create `train/` and `test/` yourself with `benign/` and `malignant/` |
| ISIC 2024 | `ISIC_2024/dataprep.ipynb` | Needs `ISIC_2024_Training_GroundTruth.csv` |
| FLUO-SC | `FLUO-SC/prep.ipynb` | Writes `SPLIT_DATA/{train,test}/{FLUO,CLI}/`; move these into `FLUO_DATA/` and `CLI_data/` as `train/` and `test/` |

## 2. Train

Open the notebook and run all cells.

| Dataset | Notebook(s) |
|---|---|
| HAM10000 | `HAM10000/HAM10000_split/HAM10000.ipynb` |
| ISIC 2017 | `ISIC_2017/organized_dataset/2017.ipynb` |
| ISIC 2019 | `ISIC 2019/ISIC_2019_Sorted/<model>/*.ipynb` |
| ISIC 2020 | `ISIC_2020/ISIC2020_split/<model>/*.ipynb` |
| ISIC 2024 | `ISIC_2024/dataset/<model>/*.ipynb` |
| FLUO-SC | `FLUO-SC/CLI_data/CLI.ipynb`, `FLUO-SC/FLUO_DATA/FLUO.ipynb` |

**Change the GPU index first.** Notebooks hard-code devices such as `cuda:3` in
`SkinCancerTrainer.__init__`. On a single-GPU machine set it to `cuda:0`.

## 3. Explain

| Dataset | Notebook |
|---|---|
| HAM10000, ISIC 2019, 2020, 2024, FLUO-SC | `Explainability.ipynb` in the experiment folder |
| ISIC 2017 | `ISIC_2017/organized_dataset/gradcam.ipynb` |

These expect `models/<model>/best_weights.pth` in the experiment folder. Per-model runs
save weights inside each model's own folder, so gather them into one `models/` folder first.

## 4. Summarise

```bash
python scripts/summarize_results.py
```

This rewrites `docs/RESULTS.md` and the two heatmaps. It stops with an error if a
`predictions.csv` disagrees with its `metrics.json`.

Results will differ slightly between runs because no training seed is set.
