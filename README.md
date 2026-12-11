# Industrial Anomaly Detection — Dataset Repository

This repository stores the datasets, ground-truth masks, polygon annotations, and fixed split manifests for the BNBU Fall 2026 Neural Networks and Deep Learning project: **Industrial Anomaly Detection and Localization** (separated from the code bundle).

- **Upstream Project Repository**: https://github.com/Stephen1264/industrial-anomaly-detection
- **Part A Source Release**: `part-a-v1` (`project-part-a.zip`)

---

## Dataset Summary

| Dataset | Categories | Train (Normal) | Val (Normal) | Test (Normal) | Test (Defect) | Masks | Total Images |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **MVTec AD** | `bottle`, `cable`, `metal_nut`, `tile`, `wood` | 904 | 226 | 152 | 392 | 392 | 1,674 |
| **Local Capture** | `bottle`, `nut` | 80 | 30 | 26 | 24 | 24 | 160 |
| **Total** | **7 categories** | **984** | **256** | **178** | **416** | **416** | **1,834** |

- **MVTec AD**: Official test splits and masks are retained; ~20% of official normal training images per category are deterministically held out for validation via seeded SHA-256 ranking (seed 42).
- **Local Capture**: 160 RGB photographs from 32 physical objects (16 bottles, 16 nuts; 5 views per object). Splits are grouped by physical specimen (`8 train / 3 val / 5 test` per category).

---

## Directory Structure

```text
.
├── README.md
├── annotations/
│   └── local_stain_polygons.json    # Manual stain polygon coordinates (native resolution)
├── bottle_nut_reference/            # 160 locally captured JPGs & capture manifest
├── data/
│   ├── local_masks/                 # 24 native-resolution binary stain masks (PNG)
│   └── mvtec_ad/                    # 5 MVTec AD categories + SOURCE.json
└── manifests/
    ├── local_capture.json           # Fixed split & SHA-256 manifest for local capture
    └── mvtec_ad.json                # Fixed split & SHA-256 manifest for MVTec AD
```

---

## Usage with the Code Package

Copy or symlink `data/` and `bottle_nut_reference/` into `code_package/part_a/` (alongside `annotations/` and `manifests/`), then run:

```powershell
cd part_a
python -B prepare_data.py mvtec_ad --check
python -B prepare_data.py local_capture --check
```

---

## License & Attribution

- **MVTec AD**: Published by MVTec Software GmbH under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Bergmann et al., CVPR 2019). See `data/mvtec_ad/SOURCE.json` for original release and checksum records.
- **Local Capture & Annotations**: Collected and annotated by the BNBU Fall 2026 NNDL Project Team (Xiong Tianhua, Liu Chenxi, Yuan Anpeng, Han Shuo).
