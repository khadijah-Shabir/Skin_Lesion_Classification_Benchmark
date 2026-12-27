# Architecture

The project is a set of self-contained Jupyter notebooks. Each dataset has its own folder,
and every training notebook holds the same `SkinCancerTrainer` pipeline. Notebooks use
relative paths, so run each one from the folder that contains it.

## 1. Project map

```mermaid
flowchart TB
    R[Repository] --> H[HAM10000]
    R --> A[ISIC_2017]
    R --> B[ISIC 2019]
    R --> C[ISIC_2020]
    R --> D[ISIC_2024]
    R --> F[FLUO-SC]
    R --> S[scripts + docs]

    H --> H1[prep.ipynb] --> H2[HAM10000_split<br/>one combined notebook]
    A --> A1[dataprep.ipynb] --> A2[organized_dataset<br/>one combined notebook]
    B --> B1[dataprep.ipynb] --> B2[ISIC_2019_Sorted<br/>per-model notebooks]
    C --> C2[ISIC2020_split<br/>per-model notebooks]
    D --> D1[dataprep.ipynb] --> D2[dataset<br/>per-model notebooks]
    F --> F1[prep.ipynb] --> F2[CLI_data and FLUO_DATA<br/>one notebook each]
```

## 2. Data flow

```mermaid
flowchart TD
    RAW[(Images + ground-truth CSV)] --> SORT[Sort into class folders]
    SORT --> SPLIT{Split source}
    SPLIT -->|official split<br/>ISIC 2017, 2019| TT[(train/ and test/)]
    SPLIT -->|random 80/20<br/>HAM10000, ISIC 2024, FLUO-SC| TT
    TT --> TR[Training images<br/>augment + normalise]
    TT --> TE[Test images<br/>resize + normalise]
    TR --> M[Model]
    TE --> M
    M --> OUT[results/&lt;model&gt;/]
    M --> W[models/&lt;model&gt;/]
```

ISIC 2017's validation set is merged into its training set. The ISIC 2020 split script is
not part of the repository.

## 3. Training loop

```mermaid
sequenceDiagram
    participant T as SkinCancerTrainer
    participant L as DataLoaders
    participant M as Model
    participant D as Disk

    T->>L: ImageFolder(train), ImageFolder(test)
    T->>T: class weights = N / (K × n_class)
    T->>M: load ImageNet weights, replace classifier
    loop up to 100 epochs
        T->>M: train one epoch (gradient clip 1.0)
        T->>M: evaluate on test split
        M-->>T: loss, accuracy
        T->>D: best_model.pth if loss improved
        T->>D: best_weights.pth if accuracy improved
        Note over T: stop after 15 epochs without<br/>a loss improvement of 0.001
    end
    T->>D: reload best_weights.pth
    T->>M: final evaluation on test split
    T->>D: metrics, predictions, plots
```

## 4. Explainability

```mermaid
flowchart LR
    W[(best_weights.pth)] --> M[Rebuild model]
    I[First test image found] --> M
    M --> FW[Forward hook:<br/>activations]
    M --> BW[Backward hook:<br/>gradients]
    FW --> C1[Grad-CAM]
    BW --> C1
    FW --> C2[Grad-CAM++]
    BW --> C2
    C1 --> P[Heatmap overlays<br/>and comparison panels]
    C2 --> P
```

| Model | Target layer |
|---|---|
| AlexNet, VGG16, MobileNetV2, EfficientNet-B0 | `features[-1]` |
| DenseNet201 | `features.denseblock4` |
| InceptionV3 | `Mixed_7c.branch_pool` |
| ResNet50, ResNet101 | `layer4[-1]` |

## 5. What each run writes

```text
models/<model>/
    best_model.pth            checkpoint with lowest test loss
    best_weights.pth          weights with highest test accuracy (used for evaluation)
results/<model>/
    metrics.json  classification_report.txt  predictions.csv
    training_history.json  model_summary.json
    confusion_matrix.png  roc_curves.png  precision_recall_curves.png
    per_class_metrics.png  training_curves.png
results/comparison/
    model_comparison.csv  summary_statistics.json  comparison plots
```

PNG plots and weights stay local; see `.gitignore`.
