# CNIC YOLO26m Detector

A custom YOLO26m object detection model trained to detect Pakistani CNIC cards and their important fields for a vehicle barrier access control system.

> This model performs object detection only. It identifies CNIC fields but does not read their text. OCR must be added separately to extract names, identity numbers, and dates.

## Model Performance

| Metric | Result |
|---|---:|
| Precision | 0.956 |
| Recall | 0.957 |
| mAP50 | 0.974 |
| mAP50-95 | 0.762 |
| Best epoch | 116 |
| Training epochs | 300 |
| Image size | 640 |
| Base model | YOLO26m |

## Classes

1. Back CNIC
2. Back CNIC Identity Number
3. CNIC Front Image
4. Date of Birth
5. Date of Expiry
6. Date of Issue
7. Father Name
8. Identity Number
9. Name
10. Picture
11. UrduCNIC Front Image

## Repository Structure

```text
cnic-yolo26m-detector/
├── weights/
│   ├── best.pt
│   └── last.pt
├── results/
│   ├── results.png
│   ├── confusion_matrix.png
│   └── confusion_matrix_normalized.png
├── data.yaml
├── requirements.txt
└── README.md


