# Computer Vision & Image Processing Suite

A comprehensive collection of Computer Vision implementations ranging from classical feature extraction to modern API deployment. This project serves as a technical portfolio for demonstrating core CV concepts and engineering best practices.

## 🚀 Overview

This repository implements the fundamental pipeline of Computer Vision:
1. **Preprocessing:** Grayscale conversion, Blurring, and Thresholding.
2. **Feature Detection:** Edge detection (Canny) and Corner detection (Harris).
3. **Advanced Features:** Scale-Invariant Feature Transform (SIFT) for robust matching.
4. **Deployment:** A high-performance FastAPI wrapper for real-time inference.

---

## 🛠 Tech Stack

- **Language:** Python 3.9+
- **Core Libraries:** OpenCV, NumPy, Matplotlib
- **Web Framework:** FastAPI (with Uvicorn)
- **Deep Learning:** Ultralytics (YOLOv8) - *Integration ready*

---

## 📖 Modules & Implementations

### 1. Edge Detection (Canny)
Uses the multi-stage Canny algorithm to identify structural boundaries in images.
- **Key Parameters:** Low/High thresholds for Hysteresis tracking.
- **Applications:** Shape analysis, object boundaries.

### 2. Corner Detection (Harris)
Identifies "corners" by calculating the local change in intensity for a shift in all directions.
- **Logic:** Uses the $M$ matrix (Second Moment Matrix) to find regions with two large eigenvalues.
- **Benefit:** Rotation invariant.

### 3. SIFT (Scale-Invariant Feature Transform)
A robust algorithm for detecting and describing local features.
- **Feature:** Invariant to scale, rotation, and illumination.
- **Output:** 128-dimensional descriptors used for image matching and stitching.
