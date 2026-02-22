# Chapter 14: Face and Landmarks Detection

This chapter focuses on the specialized detection of human faces and the extraction of high-fidelity facial geometric features (landmarks).

## 14.1 Face Detection in OpenCV

Face detection is the prerequisite for gender/age estimation, facial recognition, and emotion analysis.

### 14.1.1 Face Detection using OpenCV DNN Module
While older methods utilized Haar Cascades, modern standards rely on the **ResNet-10 SSD (Single Shot Detector)** model.
- **Robustness:** DNN models significantly outperform traditional methods in handling variations in orientation, lighting, occlusion, and facial expressions.
- **Performance:** Designed to run at real-time speeds on standard CPUs.

```python
import numpy as np
import cv2 as cv

# Load SSD face detector
net = cv.dnn.readNetFromCaffe("deploy.prototxt", "res10_300x300_ssd_iter_140000.caffemodel")

# Detect faces
blob = cv.dnn.blobFromImage(cv.resize(img, (300, 300)), 1.0, (300, 300), (104.0, 177.0, 123.0))
net.setInput(blob)
detections = net.forward()
```

![Haar Features for Face Detection](https://docs.opencv.org/4.13.0/haar_features.jpg)

## 14.2 Applications

### 14.2.1 Face Blurring for Privacy preservation
In logistics and smart city surveillance, privacy compliance (GDPR) is essential. Detected faces are extracted from the frame, blurred using high-sigma Gaussian filters (Ch 8), and recomposited to ensure visual data cannot be personally identified.

## 14.3 Detecting Facial Landmarks

Facial landmarks are specific points (typically 68) that define the structure of eyes, eyebrows, nose, mouth, and jawline.

### 14.3.1 Facial Landmarks Detection using OpenCV
Using the `Facemark` API or regression-based neural networks (like Mediapipe) to identify these points in real-time. This allows for the mathematical modeling of the face's orientation and geometry.

### 14.3.2 Application: Blink Detection
A safety-critical application for driver monitoring. By calculating the **Eye Aspect Ratio (EAR)** using specific landmarks, the system can determine if a user's eyes are closed for an extended period, triggering an alarm to prevent accidents caused by fatigue.

## References
- [Face Detection using Haar Cascades - OpenCV Tutorials](https://docs.opencv.org/4.13.0/db/d28/tutorial_cascade_classifier.html)
- [Face Detection with DNN - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d0/dd4/tutorial_dnn_face.html)
- [Facial Landmarking documentation](https://docs.opencv.org/4.13.0/db/dd8/classcv_1_1face_1_1Facemark.html)
