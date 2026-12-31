# DeepCariesScan

AI-assisted caries detection and severity staging on periapical dental X-rays. **Research prototype, not a medical device.**

[Live demo](https://hafsakhanum.pythonanywhere.com/) · Free hosting: the first scan after a period of inactivity can take about 15 seconds. Demo data may be cleared at any time; please use sample X-rays only, not identifiable patient images.

## What it does
Upload a periapical X-ray. The model draws a box around each suspected lesion, names the stage (enamel, dentin 1–3, pulp), and shows its confidence. Dentists can save scans to patient records and export a PDF report. It is a decision-support aid, not a diagnosis.

## Results (held-out test set: 103 images, 3 training seeds)

| Metric | Result |
|---|---|
| mAP50 | 0.203 ± 0.011 |
| mAP50-95 | 0.082 ± 0.006 |

| Stage | mAP50-95 |
|---|---|
| Pulp | 0.21 |
| Dentin 3 | 0.10 |
| Dentin 2 | 0.05 |
| Dentin 1 | 0.03 |
| Enamel | 0.01 |

The model is strongest on advanced lesions and **weak on early ones** (enamel, dentin 1). Most errors fall between neighbouring stages.

## How it was built
- **Data:** 1,093 periapical X-rays (anonymised clinical images provided by KCD, plus open datasets). All bounding boxes were hand-corrected under a single depth-based rule; 200 images were added through model-assisted labeling.
- **Evaluation:** images were grouped by near-duplicate similarity (perceptual hashing) before splitting, so copies of one X-ray never span train and test. Augmentation is applied to training images only, on the fly. Results are reported over 3 seeds, with the test set used once.
- **Model:** YOLO26s at 1024 px, compared with YOLO11s and 640 px.
- **App:** Flask, SQLite, vanilla HTML/CSS/JS. CPU inference takes about 1 s per X-ray on a laptop.

## Limitations
- Splits are not by patient (patient IDs were unavailable), so patient-level leakage is possible.
- Labels come from one annotator who is not a dentist; no clinical review.
- Small test set, no external validation, not clinically validated.
- Expects standard X-ray orientation: results change if the image is rotated, because the model was not trained for rotation.

## Run locally
```bash
python -m venv venv
# Windows: venv\Scripts\activate    Linux/macOS: source venv/bin/activate
pip install -r backend/requirements.txt
# place your weights at backend/weights/best.pt
# Windows PowerShell: $env:DCS_DEV="1"    Linux/macOS: export DCS_DEV=1
python backend/app.py
```
In production, set `DCS_SECRET_KEY` to a long random value. Demo accounts are created on first run (see `backend/app.py`).

## Model weights and data
Weights and clinical images are **not included**, because the model was trained on clinical data. Please contact the author about access.

## License and credits
Code: AGPL-3.0 (this project uses Ultralytics YOLO, which is also AGPL-3.0). The open datasets used (fyp26 and 2247 on Roboflow Universe) are CC BY 4.0; credit goes to their authors.