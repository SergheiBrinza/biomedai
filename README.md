# BiomedAI

A local research workbench for medical-imaging models: 20 narrow modules for radiograph, CT and MRI tasks (classification, landmark detection, measurement), a FastAPI backend that speaks DICOM, a React viewer, and 29 training scripts for models trained on publicly available or access-on-request datasets. The interface labels itself "v1.0 Research Use Only / Not a Medical Device". Main result: 20 trained weight files for 14 modules plus five body-region classifiers. Nine of the classifiers end training with a validation AUC between 0.8647 and 0.9604, while two landmark models did not learn.

## In short

- 20 modules in one registry, 14 real-inference endpoints, 29 training scripts, 20 trained weight files (13 GB with checkpoints and logs).
- Final validation AUC from the training logs: 0.9604 for lung CT screening (LUNA16), 0.9017 for fracture detection (FracAtlas), 0.8766 to 0.909 for five MURA body-region classifiers.
- Bone-age regression ends at a validation MAE of 8.18 months; cervical-spine landmarks at a mean radial error of 3.87 px.
- Training data: 19 dataset folders (5 without data), about 250 GB, each under its own terms.

<p align="center"><img src="figures/validation_auc.png" width="85%" alt="Final validation AUC per model from the training logs. Validation metrics, not clinical performance."></p>
<p align="center"><em>Final validation AUC per model from the training logs. Validation metrics, not clinical performance.</em></p>

## What it does

- Receives and sends images over DICOM C-STORE, with overlays on results.
- Routes each image to one narrow module (for example bone age, spine angle, wrist fracture, knee MRI).
- Keeps an archive of saved results.

## Architecture

- **Backend:** Python, FastAPI, WebSockets, Redis. `/api/analyze` returns demo results from the module registry when demo mode is on (the default); the 14 `/api/inference/*` endpoints load trained weights when the files exist.
- **DICOM:** a DICOM parser and pynetdicom for C-STORE receive and send; overlay rendering and a report builder; an Orthanc server in Docker Compose.
- **Models:** PyTorch with timm/torchvision backbones. EfficientNet-B2/B4 classification heads, HRNet-W32 landmark regression, a knee-MRI model whose backbone is unclear (weight file named ResNet50, v3 script uses EfficientNet-B4), and an EfficientNet-B4 regression head for bone age. Models are spread across three GPUs.
- **Frontend:** React, TypeScript, Vite and Tailwind: DICOM viewer, overlay canvas, measurement table, GPU monitor, archive browser, report export; UI in English, German and Russian.
- **Training:** one `train_*.py` per model and version (v1 to v4 for some models), each writing per-epoch JSONL logs; a shell script monitors training.

Some second versions of the training scripts document why the first version failed:

- CardioThorax v1 reached 94.5% accuracy but AUC 0.662 on 1,841 positives against 48,159 negatives.
- SpineAngle v1 plateaued at a mean radial error of 158 px. A v2 script exists; no v2 result was logged.
- GenuMRI v2 reached 74.6% accuracy with an imbalance of 189 positives to 547 negatives. v3 adds 384 px input, a 5-slice projection, class-weighted loss and AUC-based checkpoint selection.

## Results

Validation metrics from the final logged epoch of each kept training log. The logs do not record which script version produced them, and no held-out test set results were found.

| model | dataset | backbone | epochs | final validation metric |
|---|---|---|---|---|
| PulmoScreen | LUNA16 | EfficientNet-B2 | 20 | AUC 0.9604, accuracy 0.9309 |
| TraumaDetect | FracAtlas | EfficientNet-B4 | 25 | AUC 0.9017, accuracy 0.8971 |
| MURA humerus | MURA | EfficientNet-B4 | 40 | AUC 0.909, accuracy 0.8715 |
| MURA wrist | MURA | EfficientNet-B4 | 40 | AUC 0.9051, accuracy 0.8725 |
| MURA elbow | MURA | EfficientNet-B4 | 40 | AUC 0.9025, accuracy 0.8409 |
| MURA forearm | MURA | EfficientNet-B4 | 40 | AUC 0.8877, accuracy 0.8405 |
| MURA finger | MURA | EfficientNet-B4 | 40 | AUC 0.8766, accuracy 0.7961 |
| RheumaScore | MURA | EfficientNet-B4 | 40 | AUC 0.8946, accuracy 0.8415 |
| ScapulaMetric | MURA | EfficientNet-B4 | 40 | AUC 0.8647, accuracy 0.7949 |
| GenuMRI | knee MRI | unclear | 50 | AUC 0.671, accuracy 0.7364 |
| CardioThorax | CheXpert | EfficientNet-B4 | 30 | AUC 0.5797, accuracy 0.9635 |
| RadiusFractClass | GRAZPEDWRI-DX | EfficientNet-B4 | 25 | accuracy 0.8464 |
| DentaScan | DenPAR | EfficientNet-B2/B4 | 30 | accuracy 0.9533 |
| AortaWatch | ImageTBAD | EfficientNet-B4 | 30 | accuracy 0.9739 |
| OsseaAge | RSNA Bone Age | EfficientNet-B4 | 30 | MAE 8.18 months |
| PedisMetric | HVAngleEst | EfficientNet-B4 | 30 | MAE 4.34 degrees |
| CervicoMetric | CSXA | HRNet-W32 | 40 | mean radial error 3.87 px |
| CephaloPoint | cephalometric set | HRNet-W32 | 40 | mean radial error 117.95 px (no learning) |
| SpineAngle | AASCE | HRNet-W32 | 40 | mean radial error 158.44 px (no learning) |

Notes on reading this table:

- CardioThorax: high accuracy with a final AUC of 0.5797 reflects the class imbalance; the best epoch reached AUC 0.6592, below the v1 baseline of 0.662 quoted in the v2 script.
- AortaWatch: the log interleaves two concurrent runs in its first 19 lines.
- CephaloPoint: the dataset folder holds 100 synthetic files and no annotated image set, and the script falls back to synthetic samples; which data produced the kept weights is not recorded.

These are validation numbers from training runs. They are not clinical performance figures.

## Status and limitations

- Status: paused. Start, health check and stop were verified on CPU with all 20 weight files found; GPU inference and training smoke tests are pending.
- Not a medical device; the UI marks it "Research Use Only".
- 6 of the 20 registry modules have no trained weights and no inference endpoint (GonArthroGrade, CruraMetric, CoxaMetric, DensaGrade, VertFractScan, DiscusMRI).
- Several training scripts fall back to synthetic data when a dataset is missing. Test images for at least 10 modules are described as synthetic, and some modules use placeholder images from another body region.
- Several dataset folders are empty, hold only the upstream code repository, or hold an archive without data (OAI, VerSe, CTSpine1K, RSNA Lumbar, AortaSeg24).
- Automated tests exist only for the GonArthroGrade reference package (10 test functions).
- Training scripts hard-code absolute dataset paths.
- The frontend loads its fonts from an external font service.

## Licence

The training datasets are third-party and keep their own terms. Several require registration or access approval (OAI, MURA, AASCE, MRNet, ImageTBAD, RSNA Lumbar), VerSe data is CC BY-SA 4.0, CTSpine1K sub-datasets are CC BY-NC-SA, and the cephalometric dataset card states Apache-2.0. Licences of the other datasets are not recorded in the project. Dataset files are not redistributed.

This description: Copyright © 2026 Serghei Brinza. All rights reserved.
