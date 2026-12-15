# Road Snow Classifier — TFLite model

An experimental two-class image classifier for road photos.

- **snow**: visible snow or slush on the road surface
- **no_snow**: no snow on the road surface; wet pavement belongs here

## Files

- **road_snow.tflite** — TensorFlow Lite model
- **labels.txt** — output label order: no_snow, then snow

## Input

The model accepts RGB images resized to 224 × 224 with pixel values in the 0–255 range. Its MobileNetV2 preprocessing is included inside the model.

## Limitations

The displayed class score is not a calibrated probability or a measure of real-world accuracy. This model is an educational prototype and should not be used to make driving or road-safety decisions. Performance may vary with camera viewpoint, lighting, weather, blur, and image source.

## Data sources

Training-data source and attribution notes are in ATTRIBUTION.md, UDOT_DATASET_LICENSE.md, BDD100K_LICENSE.md, and the source manifests. This model-only repository does not contain the training images.