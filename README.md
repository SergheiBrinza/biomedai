# BiomedAI · medical-imaging research workbench

**20 narrow modules for radiograph, CT and MRI analysis behind one DICOM-native backend and one viewer.**

<p align="center"><img src="figures/architecture.png" width="100%" alt="Architecture"></p>

---

*Source code is kept private and is available on request.*

### At a glance

```
modules in registry ........ 20
real-inference endpoints ... 14
training scripts ........... 29
trained weight files ....... 20   (13 GB with checkpoints and logs)
dataset folders ............ 19   (about 250 GB)
best validation AUC ........ 0.9604   lung CT screening, LUNA16
```

### How it works

- Receives and sends images over **DICOM C-STORE**, with overlays on results.
- Routes each image to one narrow module: bone age, spine angle, wrist fracture, knee MRI and more.
- Keeps an archive of saved results.
- The interface is labelled "v1.0 Research Use Only / Not a Medical Device".

### Stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, WebSockets, Redis; 14 `/api/inference/*` endpoints that load trained weights |
| DICOM | a DICOM parser and pynetdicom for C-STORE receive and send; overlay rendering, report builder, Orthanc in Docker Compose |
| Models | PyTorch with timm/torchvision: EfficientNet-B2/B4 classification heads, HRNet-W32 landmark regression, an EfficientNet-B4 regression head for bone age; spread across three GPUs |
| Frontend | React, TypeScript, Vite, Tailwind: DICOM viewer, overlay canvas, measurement table, GPU monitor, archive browser, report export; English, German and Russian UI |
| Training | one `train_*.py` per model and version, per-epoch JSONL logs, a shell script that monitors training |

### Results

<p align="center"><img src="figures/validation_auc.png" width="85%" alt="Validation AUC"></p>

| Module | Dataset | Backbone | Epochs | Final validation metric |
|---|---|---|---|---|
| PulmoScreen | LUNA16 | EfficientNet-B2 | 20 | AUC 0.9604 · accuracy 0.9309 |
| TraumaDetect | FracAtlas | EfficientNet-B4 | 25 | AUC 0.9017 · accuracy 0.8971 |
| MURA humerus | MURA | EfficientNet-B4 | 40 | AUC 0.909 · accuracy 0.8715 |
| MURA wrist | MURA | EfficientNet-B4 | 40 | AUC 0.9051 · accuracy 0.8725 |
| MURA elbow | MURA | EfficientNet-B4 | 40 | AUC 0.9025 · accuracy 0.8409 |
| MURA forearm | MURA | EfficientNet-B4 | 40 | AUC 0.8877 · accuracy 0.8405 |
| MURA finger | MURA | EfficientNet-B4 | 40 | AUC 0.8766 · accuracy 0.7961 |
| RheumaScore | MURA | EfficientNet-B4 | 40 | AUC 0.8946 · accuracy 0.8415 |
| ScapulaMetric | MURA | EfficientNet-B4 | 40 | AUC 0.8647 · accuracy 0.7949 |
| RadiusFractClass | GRAZPEDWRI-DX | EfficientNet-B4 | 25 | accuracy 0.8464 |
| DentaScan | DenPAR | EfficientNet-B2/B4 | 30 | accuracy 0.9533 |
| AortaWatch | ImageTBAD | EfficientNet-B4 | 30 | accuracy 0.9739 |
| OsseaAge | RSNA Bone Age | EfficientNet-B4 | 30 | MAE 8.18 months |
| PedisMetric | HVAngleEst | EfficientNet-B4 | 30 | MAE 4.34 degrees |
| CervicoMetric | CSXA | HRNet-W32 | 40 | mean radial error 3.87 px |

Validation numbers from training runs, not clinical performance figures.

### Data sources and their terms

Training datasets are third-party and keep their own terms; several require registration or access approval (OAI, MURA, AASCE, MRNet, ImageTBAD, RSNA Lumbar), VerSe is CC BY-SA 4.0, CTSpine1K sub-datasets are CC BY-NC-SA. Dataset files are not redistributed.

Copyright © 2026 Serghei Brinza. All rights reserved.
