# Professional Computer Vision with OpenCV and Python

<div align="center">

![OpenCV Banner](https://docs.opencv.org/4.13.0/opencv-logo2.png)

[![OpenCV Version](https://img.shields.io/badge/OpenCV-4.13.0-blue.svg?logo=opencv&logoColor=white)](https://docs.opencv.org/4.13.0/)
[![Python Version](https://img.shields.io/badge/Python-3.9+-yellow.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Complete-green.svg)]()
[![Academic Level](https://img.shields.io/badge/Level-Postgraduate-red.svg)]()
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

**A comprehensive, postgraduate-level curriculum covering the full spectrum of modern computer vision, from classical signal processing to state-of-the-art Deep Learning and Cloud Deployment.**

[Overview](#overview) • [Core Features](#core-features) • [Course Syllabus](#course-syllabus) • [Getting Started](#getting-started) • [Technology Stack](#technology-stack) • [References](#references)

</div>

---

## 📸 Project Overview

This repository contains a structured, high-level educational course designed for engineers and researchers pursuing advanced knowledge in **Computer Vision (CV)**. The curriculum leverages the **OpenCV 4.13.0** ecosystem, integrating theoretical mathematical foundations with professional-grade Python implementations.

Each chapter is mathematically rigorous, detail-oriented, and supported by official documentation from the [OpenCV-Python Tutorials](https://docs.opencv.org/4.13.0/d6/d00/tutorial_py_root.html).

---

## 🚀 Core Features

- **Mathematical Foundations:** Detailed explanations of camera geometry (Intrinsic Matrices), Convolutional theory, and Polar Space transforms.
- **Deep Learning Integration:** Comprehensive modules on `cv.dnn`, covering SSD, YOLO (v4/v5), and ONNX inference.
- **Advanced Applications:** Real-world implementations including Augmented Reality (ArUco), Human Pose Estimation (Mediapipe), and Super Resolution.
- **Industrial Deployment:** Complete workflows for building Streamlit web apps and deploying to AWS Lambda/Heroku.
- **Academic Rigor:** Every chapter includes citations, official technical diagrams, and links to relevant research.

---

## 📚 Course Syllabus (Table of Contents)

Explore the full curriculum through the links below. Each file contains theory, code snippets, and technical references.

### Phase 1: Foundations & Basic Signal Processing
1.  **[Getting Started with Images](./01_Getting_started.md)**
    *   *Image basics, coordinate systems, and I/O.* 
    *   Covers the **Pinhole Camera Model**, mathematical modeling of image formation ($x = f \frac{X}{Z}$), sampling, quantization, and the **Intrinsic Matrix ($K$)**. Includes practical guidance on reading, displaying, and saving images with specialized flags.
2.  **[Basic Image Operations](./02_Basic_Image_Operations.md)**
    *   *Arithmetic, bitwise logic, and Alpha compositing.* 
    *   Explores **Saturation Arithmetic** vs. standard modulo math, linear blending ($g(x) = (1-\alpha)f_0(x) + \alpha f_1(x) + \gamma$), bitwise operations for industrial masking, and professional **Alpha Channel** handling for digital signatures.
3.  **[Histograms & Color Segmentation](./03_Histograms_and_Color_Segmentation.md)**
    *   *Statistical distributions and HSV isolating.* 
    *   Analysis of global image signatures via discrete functions, **CLAHE** for adaptive contrast enhancement, and robust object isolation in the **HSV** color space. Applications in satellite imagery analysis using spectral bands.
4.  **[Video Processing & Analysis](./04_Video_Processing_and_Analysis.md)**
    *   *Temporal domain, background modeling (MOG2).* 
    *   Technical implementation of real-time stream handling, **FourCC** codec management, and probabilistic background modeling (MOG2/KNN) for motion detection in varying light environments.
5.  **[Contour & Shape Analysis](./05_Contour_and_Shape_Analysis.md)**
    *   *Douglas-Peucker, moments, and hierarchy.* 
    *   Geometric quantification of objects using **Contour Hierarchies** (parent/child relationships), shape simplification via Douglas-Peucker, and intruder detection systems using area constraints ($M_{00}$ moments).
6.  **[HCI: Playing Games with CV](./06_Playing_Games_Using_CV.md)**
    *   *Mapping visual cues to OS inputs via PyAutoGUI.* 
    *   Bridge software logic with OS input streams. Implementing face-based controllers through gesture detection, real-time control mapping, and state debouncing to prevent stuttering inputs.
7.  **[Web Apps with Streamlit](./07_Building_Deploy_Web_Apps_with_Streamlit.md)**
    *   *UI components and rapid prototyping.* 
    *   Rapid prototype development using Python decorators to abstract React/HTML/JS. Features interactive parameter tuning with sliders and file uploaders for real-time OpenCV processing.

### Phase 2: Feature Engineering & Geometric Vision
8.  **[Image Filtering & Enhancement](./08_Image_Filtering_and_Enhancement.md)**
    *   *Convolution, Sobel/Canny, and artistic filters.* 
    *   Deep dive into **Neighborhood Processing** and the formal definition of convolution. Implementation of multi-stage optimal edge detection (Canny) involving Non-Maximum Suppression and Hysteresis Thresholding. 
9.  **[Lane Detection & Hough Transform](./09_Lane_Detection_using_Hough_Transform.md)**
    *   *Linear geometry and parameter space.* 
    *   Mapping from image space to **Hough Parameter Space (Polar)**: $\rho = x \cos \theta + y \sin \theta$. Implementation of the **Probabilistic Hough Transform** for real-time vehicle navigation systems.
10. **[Image Restoration Techniques](./10_Image_Restoration_Techniques.md)**
    *   *Inpainting, Median blurring, and Navier-Stokes.* 
    *   Mathematical recovery of degraded signals. Covers **Navier-Stokes** and Fast Marching (Telea) methods for filling scratches, alongside edge-preserving Bilateral Filtering for impulse noise reduction.
11. **[Image Registration & Homography](./11_Image_Registration_Techniques.md)**
    *   *ORB features, RANSAC, and stitching.* 
    *   Alignment of multi-view sensor data using robust feature matching (**ORB/SIFT**) and **RANSAC** for homography matrix estimation. Applications in panorama stitching and virtual billboard placement.
12. **[ArUco Markers & Augmented Reality](./12_ArUco_Markers_for_Augmented_Reality.md)**
    *   *Pose estimation and PnP problem.* 
    *   Anchor virtual content to the 3D world. Solving the **Perspective-n-Point (PnP)** problem using 2D markers to estimate camera rotation and translation vectors ($R, t$).

### Phase 3: Modern AI & Specialized Tasks
13. **[Deep Learning with OpenCV DNN](./13_Deep_Learning_with_OpenCV.md)**
    *   *Tensor Blobs, ResNet, and ONNX.* 
    *   Industrial inference using the DNN module. Optimization techniques like **Layer Fusion**, handling 4D **Blobs**, and deploying pre-trained models from Caffe, TensorFlow, and PyTorch (via ONNX).
14. **[Face & Landmarks Detection](./14_Face_and_Landmarks_Detection.md)**
    *   *Facial geometry, SSD, and Blink Detection.* 
    *   High-fidelity face detection using **ResNet-10 SSD** models. Extraction of 68 facial landmarks to calculate the **Eye Aspect Ratio (EAR)** for driver fatigue monitoring.
15. **[Advanced Object Detection](./15_Object_Detection.md)**
    *   *MobileNet SSD, YOLO v4, and YOLO v5.* 
    *   Comparison of Single Shot architectures. Implementing **YOLO** (You Only Look Once) regression pipelines and perspective-corrected social distance monitoring systems.
16. **[Object Tracking](./16_Object_Tracking.md)**
    *   *KCF, CSRT, and Kalman Filtering.* 
    *   Trajectory maintenance using visual appearance models. Covers **Kernelized Correlation Filters (KCF)** and **CSRT** for handling occlusions, plus **Kalman Filters** for noise-resilient motion estimation.
17. **[Human Pose Estimation](./17_Human_Pose_Estimation.md)**
    *   *Skeletal tracking with Mediapipe/BlazePose.* 
    *   Real-time joint tracking using lightweight CNNs. Application in sports analytics, calculating biomechanical angles using 3D joint vector dot products.
18. **[Person Segmentation](./18_Person_Segmentation.md)**
    *   *Semantic segmentation and Portrait Mode.* 
    *   Pixel-level partitioning using **Selfie Segmentation** models. Technical implementation of "Portrait Mode" bokeh effects and "Color Pop" creative masks using soft alpha blending.
19. **[Text Detection & OCR](./19_Text_Detection_and_OCR.md)**
    *   *EAST detector and Tesseract integration.* 
    *   Multi-stage OCR pipelines. Using Fully Convolutional Networks (**EAST**) for scene text detection and **LSTM** (Long Short-Term Memory) networks for sequential character recognition.

### Phase 4: Industrial Applications & Deployment
20. **[Super Resolution](./20_Super_Resolution.md)**
    *   *Upscaling via EDSR, FSRCNN, and ESPCN.* 
    *   AI-based reconstruction of high-frequency details. Implementation of **EDSR** (Enhanced Deep Residual Networks) and **ESPCN** (Efficient Sub-Pixel CNN) for high-performance upscaling.
21. **[Barcodes & QR Codes](./21_Barcodes_and_QR_Codes_using_OpenCV.md)**
    *   *1D/2D decoding and error correction.* 
    *   Industrial markers for digital linking. Analysis of **Reed-Solomon** error correction robustness and perspective-straightening for QR finder patterns.
22. **[Cloud Deployment Strategies](./22_Deploying_Applications_on_the_cloud.md)**
    *   *AWS Lambda, Heroku, and Dockerization.* 
    *   Architectural patterns for scalable CV. Managing **Cold Starts** in serverless Lambda functions, VPC configurations, and hardware-accelerated EC2 instances for GPU inference.

---

## 🛠 Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Core** | Python 3.9+, OpenCV-Python 4.13.0 |
| **Numerical** | NumPy, SciPy |
| **Deep Learning** | OpenCV DNN, Mediapipe, ONNX, Tesseract |
| **Frontend** | Streamlit |
| **Deployment** | Docker, AWS Lambda, Heroku |
| **Tools** | Git, Markdown, Matplotlib |

---

## 🔨 Getting Started

### Prerequisites
Ensure you have Python installed. We recommend a virtual environment.

```bash
# Clone the repository
git clone https://github.com/user/opencv-course.git
cd opencv-course

# Install dependencies
pip install -r requirements.txt
```

### Running Examples
Most code snippets within the chapters are self-contained. For example, to test image thresholds:
```python
import cv2 as cv
import numpy as np

# Sample logic based on Chapter 2
img = cv.imread('image.jpg', 0)
ret, thresh = cv.threshold(img, 127, 255, cv.THRESH_BINARY)
cv.imshow('Threshold', thresh)
cv.waitKey(0)
```

---

## 📖 Recommended References

- **Official Docs:** [OpenCV 4.13.0 Python Tutorials](https://docs.opencv.org/4.13.0/d6/d00/tutorial_py_root.html)
- **Book:** *Learning OpenCV 3* by Adrian Kaehler & Gary Bradski.
- **Documentation:** [NumPy Reference Guide](https://numpy.org/doc/stable/)

---

<div align="center">

**[↑ Back to Top](#professional-computer-vision-with-opencv-and-python)**

Developed for the Computer Vision Specialist Certification. 
*Academic Excellence in Artificial Intelligence.*

</div>
