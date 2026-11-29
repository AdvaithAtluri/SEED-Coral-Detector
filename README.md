# SEED Coral Detector

SEED (Subsea Ecosystem Engineering Data-collector) is a student-built underwater robotics project for coral reef restoration. This repository shares the trained YOLO11n checkpoint, `best.pt`, for researchers and students to try on their own reef imagery.

[Explore the SEED project and AI vision walkthrough](https://advaithatluri.github.io/seed-bioglow/#vision-demo)

## Run the detector

Clone this repository or download [best.pt](best.pt). Install Ultralytics, then run the following from the folder containing the checkpoint. Replace `reef-photo.jpg` with your image path.

```bash
python -m pip install ultralytics==8.4.215
yolo detect predict model=best.pt source=reef-photo.jpg conf=0.25
```

The detector draws bounding boxes and reports confidence scores for one class, `coral`. The `conf` setting controls which detections are shown.

## Training data

We fine-tuned YOLO11n using [Coralscapes v1](https://huggingface.co/datasets/EPFL-ECEO/coralscapes). The published dataset contains 2,075 underwater images from 35 dive sites across five Red Sea countries. The training workflow uses separate splits of 1,517 training, 166 validation, and 392 test images. It converts selected coral regions from the dataset's segmentation masks into bounding boxes for a single coral class. The checkpoint records an image size of 640 pixels and a configuration of 50 epochs.

Dataset credit: Jonathan Sauder et al., [The Coralscapes Dataset: Semantic Scene Understanding in Coral Reefs](https://zenodo.org/records/15061505), ICCV Workshops 2025. Coralscapes is distributed under Apache 2.0.

## Scope and limitations

- This checkpoint detects candidate coral regions. Species identification, health assessment, and determining whether a fragment is loose require separate evaluation.
- SEED's DINOv2 reference matching runs separately from the YOLO detector.
- Held-out test metrics for this checkpoint are currently unverified. Evaluate the model on imagery from your own site before relying on its predictions.

Model framework: [Ultralytics YOLO](https://github.com/ultralytics/ultralytics). See the [Ultralytics license terms](https://www.ultralytics.com/license) for reuse and redistribution.
