# 🛰️ Satellite Image Analysis & Object Detection System

A curated interactive dashboard for CNN-based satellite image analysis — focused on land-cover detection (roads, water bodies, infrastructure), preprocessing pipelines, and geospatial visualization.

---

## 📋 Project Summary

- **Engineered** a CNN-based pipeline to detect and classify land-cover objects (roads, water bodies, infrastructure) from high-resolution satellite imagery using machine learning models.
- **Applied** multi-stage image preprocessing and feature extraction techniques to improve detection accuracy on noisy and low-contrast remote-sensing datasets.
- **Implemented** geospatial visualization of detection outputs, enabling analysts to identify patterns across large satellite datasets.

---

## 🚀 How to Run

### Option 1 — Open Locally
Just open `index.html` in any modern browser (Chrome, Firefox, Edge). No server or dependencies needed.

### Option 2 — GitHub Pages (Live URL)
1. Push this folder to a GitHub repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Your dashboard will be live at `https://<your-username>.github.io/<repo-name>`

---

## 📁 Folder Structure

```
satellite-detection-system/
├── index.html        ← Main dashboard (self-contained)
├── README.md         ← This file
└── assets/           ← For any future images or extra CSS/JS
```

---

## 🧠 Tech Stack Covered

| Category | Models / Tools |
|---|---|
| Land Cover Classification | CNN, ResNet, DeepLabV3+, U-Net, EuroSAT |
| Road Detection | D-LinkNet, ResNet-34, SpaceNet, DeepGlobe |
| Water Body Detection | WaterNet, MECNet, BandNet, Sentinel-2 |
| Infrastructure Detection | Mask-RCNN, mmrotate, SpaceNet Buildings |
| Preprocessing | Pansharpening, Cloud Removal, NDVI, SAR |
| Object Detection | YOLO, Faster-RCNN, OBBDetection, DOTA |
| Geospatial Visualization | Rasterio, Geopandas, Folium, TorchGeo, QGIS |

---

## 📦 Key Datasets

- **DeepGlobe** — 803 images, 7 land-cover classes, 50cm resolution
- **EuroSAT** — 27,000 Sentinel-2 patches, 10 LULC classes
- **SAT-6** — 405,000 patches covering roads, buildings, water
- **SpaceNet** — Building footprints + road networks globally
- **Massachusetts Roads & Buildings** — Labeled aerial imagery

---

## ✨ Dashboard Features

- 🔍 Real-time search across all resources
- 🏷️ Tag filters (PyTorch, TensorFlow, U-Net, YOLO, Dataset, etc.)
- ⭐ Bookmark resources for quick access
- ➕ Add your own custom resources
- 📊 Live stats bar
- 9 focused categories aligned to the project pipeline

---

## 🔗 Source

Built on top of [satellite-image-deep-learning](https://github.com/satellite-image-deep-learning/techniques) — customized and focused for this specific CNN land-cover detection project.
