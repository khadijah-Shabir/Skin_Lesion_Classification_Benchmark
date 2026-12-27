# Datasets

No images or label files are distributed with this repository. Download them from the
original providers and follow each dataset's licence and citation terms.

## Sources

| Dataset | Source | Reference |
|---|---|---|
| HAM10000 | [Harvard Dataverse](https://doi.org/10.7910/DVN/DBW86T) | Tschandl et al., *Scientific Data*, 2018 |
| ISIC 2017 | [ISIC Challenge](https://challenge.isic-archive.com/data/) | Codella et al., *ISBI*, 2018 |
| ISIC 2019 | [ISIC Challenge](https://challenge.isic-archive.com/data/) | Tschandl et al. 2018; Codella et al. 2018; Combalia et al. 2019 |
| ISIC 2020 | [ISIC Challenge](https://challenge.isic-archive.com/data/) | Rotemberg et al., *Scientific Data*, 2021 |
| ISIC 2024 (SLICE-3D) | [ISIC Challenge](https://challenge.isic-archive.com/data/) | Kurtansky et al., *Scientific Data*, 2024 |
| FLUO-SC | *add the download link* | *add the citation* |

## Class counts

### HAM10000 (80/20 per class, seed 42)

| Split | akiec | bcc | bkl | df | mel | nv | vasc |
|---|---|---|---|---|---|---|---|
| train | 261 | 411 | 879 | 92 | 890 | 5,364 | 113 |
| test | 66 | 103 | 220 | 23 | 223 | 1,341 | 29 |

### ISIC 2017 (official test set; validation merged into train)

| Split | melanoma | nevus | seborrheic_keratosis |
|---|---|---|---|
| train | 404 | 1,450 | 296 |
| test | 117 | 393 | 90 |

### ISIC 2019 (official split; `UNK` not used)

| Split | AK | BCC | BKL | DF | MEL | NV | SCC | VASC |
|---|---|---|---|---|---|---|---|---|
| train | 867 | 3,323 | 2,624 | 239 | 4,522 | 12,875 | 628 | 253 |
| test | 374 | 975 | 660 | 91 | 1,327 | 2,495 | 165 | 104 |

### ISIC 2020 and ISIC 2024

| Dataset | Split | benign | malignant |
|---|---|---|---|
| ISIC 2020 | train | 25,696 | 464 |
| ISIC 2020 | test | 6,424 | 117 |
| ISIC 2024 | train | 320,532 | 314 |
| ISIC 2024 | test | 80,134 | 79 |

### FLUO-SC (80/20, seed 42)

| Modality | Split | ACK | BCC | CCE | MEL | NEV | SEK |
|---|---|---|---|---|---|---|---|
| clinical | train | 448 | 396 | 62 | 15 | 126 | 201 |
| clinical | test | 112 | 100 | 16 | 4 | 32 | 51 |
| fluorescence | train | 445 | 398 | 62 | 15 | 127 | 201 |
| fluorescence | test | 112 | 100 | 16 | 4 | 32 | 51 |

## Expected layout

Every training notebook reads `torchvision.datasets.ImageFolder` folders:

```text
<experiment folder>/
├── train/<class_name>/*.jpg
└── test/<class_name>/*.jpg
```

| Dataset | Experiment folder |
|---|---|
| HAM10000 | `HAM10000/HAM10000_split/` |
| ISIC 2017 | `ISIC_2017/organized_dataset/` |
| ISIC 2019 | `ISIC 2019/ISIC_2019_Sorted/` |
| ISIC 2020 | `ISIC_2020/ISIC2020_split/` |
| ISIC 2024 | `ISIC_2024/dataset/` |
| FLUO-SC | `FLUO-SC/CLI_data/` and `FLUO-SC/FLUO_DATA/` |
