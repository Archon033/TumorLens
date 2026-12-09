# TumorLens

> Brain MRI tumour detection and segmentation: YOLO12-seg instance segmentation + Flask REST backend + PyQt5 desktop client, with direct DICOM reading, lesion risk grading and result export.

English | [中文](README.zh-CN.md)

A prototype assisting brain MRI diagnosis: the clinician picks an image (DICOM or PNG/JPG) in a desktop client, the backend runs the segmentation model and returns bounding boxes, masks and a grading suggestion, which the client overlays and can export.


## Features

- **Three tumour classes with instance segmentation**: Glioma, Meningioma, Pituitary tumor
- **Native DICOM support**: `RescaleIntercept` / `RescaleSlope` convert raw pixels to standard CT values (HU), then `WindowCenter` / `WindowWidth` normalise the window; PNG / JPG also accepted
- **Adjustable inference parameters**: confidence and IoU thresholds (0–100 in the UI)
- **Lesion risk grading** by mask area (high risk > 5000 px, medium risk > 2000 px, thresholds per tumour type)
- **Result rendering and export**: toggle original / mask, result table, export mask images and detection results
- **Decoupled client and server**: PyQt5 client ⇄ HTTP/JSON ⇄ Flask REST API

## Architecture

![System sequence](docs/design/system-sequence.png)

![Architecture and data flow](docs/design/system-architecture.png)

The client sends the image with parameters to `POST /predict`; the backend runs inference and replies with JSON (bbox, `mask_id`, confidence, Chinese label, grading advice). The client fetches the mask by `mask_id`.

## Use cases

![Screening use cases](docs/design/usecase-screening.png)

![Roles and functions](docs/design/usecase-roles.png)

## DICOM pipeline

1. `pydicom.dcmread()`
2. `pixel_array * RescaleSlope + RescaleIntercept` → standard CT values (HU)
3. window level / width normalisation to 8-bit greyscale
4. YOLO12-seg instance segmentation

## Risk grading

Grading is based on mask pixel area, with per-class thresholds defined in `TUMOR_TYPE_THRESHOLDS` (`backend/App.py`):

| Level | Rule |
| --- | --- |
| High risk | mask area > 5000 px |
| Medium risk | mask area > 2000 px |
| Low risk | otherwise |

## Repository layout

```text
backend/App.py     Flask service: inference endpoint, DICOM handling, mask cache
frontend/App.py    PyQt5 client: image loading, parameter tuning, result rendering
model.pt           trained YOLO12-seg weights (three classes)
docs/design/       design diagrams (architecture, sequence, use cases)
```

## Getting started

```bash
pip install -r backend/requirements.txt   # flask / flask-cors / pydicom / torch / ultralytics
python backend/App.py     # start the Flask inference service
python frontend/App.py    # start the PyQt5 client
```

The trained weights `model.pt` ship with the repository, so inference works right after cloning.

## Dataset

Trained on [My First Project (yen-rw9vz)](https://universe.roboflow.com/yen-rw9vz/my-first-project-htiok/dataset/1) from Roboflow Universe — three classes (Glioma / Meningioma / Pituitary tumor) with instance-segmentation labels.

## Known limitations

- The repository ships the inference path and the client only; **training scripts and logs are not included**
- No systematic evaluation on an independent test set, so no mAP / Dice figures are reported
- The grading thresholds (5000 / 2000 px) are empirical and not clinically validated
- A course / competition prototype — **not a medical diagnostic device**

## License

MIT — see [LICENSE](LICENSE).
