# Methodology

## Models

All eight come from `torchvision.models` with ImageNet weights. The final classification
layer is replaced to match the number of classes, and all layers are trained.

## Preprocessing

InceptionV3 uses 299×299 input; every other model uses 224×224.

| Step | Training | Test |
|---|---|---|
| Resize | 1.1 × input size, then random crop | input size |
| Horizontal flip | p = 0.5 | no |
| Rotation | ±15° | no |
| Colour jitter | brightness, contrast, saturation 0.2; hue 0.1 | no |
| Translation | up to 10% | no |
| Normalise | ImageNet mean and std | same |

## Training settings

| Setting | AlexNet, VGG16 | Other models |
|---|---|---|
| Optimiser | SGD, lr 0.01, momentum 0.9 | Adam, lr 0.001 |
| Weight decay | 1e-4 | 1e-4 |
| Schedule | Cosine annealing over 100 epochs | Step: ×0.5 every 20 epochs |

- Batch size 128 (32 for ISIC 2017).
- Up to 100 epochs, early stopping with patience 15 on test loss.
- Gradient norm clipped to 1.0.
- InceptionV3 adds 0.4 × auxiliary loss.
- No random seed is set for training.

## Class imbalance

The loss is cross-entropy weighted by `N / (K × n_class)`, where `N` is the number of
training images, `K` the number of classes and `n_class` the images in that class. No
resampling is used.

## Metrics

Saved by the notebooks: accuracy, weighted precision, recall and F1, per-class scores,
Cohen's kappa, ROC AUC (weighted one-vs-rest when there are more than two classes).

Added by `scripts/summarize_results.py`: balanced accuracy and melanoma/malignant recall,
both computed from `predictions.csv`.

## Explainability

Grad-CAM weights each activation map by its average gradient. Grad-CAM++ uses a
pixel-wise weighting of the gradients. Both explain the predicted class. Target layers are
listed in [ARCHITECTURE.md](ARCHITECTURE.md#4-explainability). The maps are qualitative:
they have not been scored against lesion segmentation masks.
