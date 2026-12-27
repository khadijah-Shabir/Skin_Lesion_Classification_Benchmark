# Known limitations

Address the first three before citing these results in a paper.

## Evaluation

1. **Test data guides training.** The test split is used for early stopping and to choose
   the saved weights, then used again for the reported scores. This makes them optimistic.
   *Fix:* hold out a validation split from the training data.
2. **Lesion leakage in HAM10000.** The split is by image, but one lesion can have several
   images. 803 of 2,005 test images share a `lesion_id` with a training image.
   *Fix:* split with `GroupShuffleSplit` on `lesion_id`.
3. **ISIC 2024 models did not learn a usable classifier.** With 314 malignant training
   images against 320,532 benign, six of eight models predict "benign" for every test
   image. The other two find 2 and 3 of 79. *Fix:* balanced sampling or focal loss, and
   report partial AUC or sensitivity at fixed specificity.
4. **Possible patient leakage elsewhere.** The ISIC 2020, ISIC 2024 and FLUO-SC splits are
   not shown to be grouped by patient (2024 and FLUO-SC are split by image).
5. **Very small classes.** FLUO-SC has 4 melanoma test images, so one image changes
   melanoma recall by 25 points.
6. **Single runs.** There are no repeated seeds, cross-validation or confidence intervals.
7. **ISIC 2020 accuracy.** Predicting "benign" every time scores 0.982, higher than most
   models. Compare balanced accuracy and ROC AUC instead.

## Coverage

- ISIC 2019 has saved results for only VGG16, ResNet50, ResNet101 and MobileNetV2. The
  InceptionV3 notebook ended with an error.
- The HAM10000 Grad-CAM versus Grad-CAM++ panel has no maps for DenseNet201 and InceptionV3.
- The ISIC 2020 data split script is missing.

## Code

- The pipeline is copied across notebooks. Moving it into one Python module with a config
  file per dataset would remove the duplication.
- GPU indices are hard-coded.
- `EarlyStopping` keeps a shallow copy of the weights, so its restore step has no effect.
  Reported scores are unaffected when `best_weights.pth` loads, because it replaces them.
- `pretrained=True` is deprecated in torchvision in favour of `weights=`.
