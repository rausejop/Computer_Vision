# Chapter 15: Object Detection

Object detection combines classification (Ch 13) and localization, identifying multiple objects and their coordinates within a single frame.

## 15.1 Object Detection in OpenCV

We explore three industry-standard architectures, balancing speed and accuracy for different hardware constraints.

### 15.1.1 Object Detection using SSD MobileNet
**SSD (Single Shot MultiBox Detector)** handles detection in a single forward pass. MobileNet is used as the "backbone" to extract features; it is highly optimized for lightweight devices (mobile phones and IoT).

### 15.1.2 Object Detection using YOLO v4
**YOLO (You Only Look Once)** treats detection as a regression problem to spatially separated bounding boxes and associated class probabilities. YOLO v4 introduced the "Bag of Freebies" and "Bag of Specials" to increase accuracy without increasing inference cost.

### 15.1.3 Object Detection using YOLO v5
YOLO v5, primarily established in PyTorch, is highly efficient for real-time applications. OpenCV's DNN module can execute these models by exporting them to the **ONNX (Open Neural Network Exchange)** format.

```python
import cv2 as cv
import numpy as np

# Load the network
net = cv.dnn.readNetFromONNX("yolov5s.onnx")

# Prepare the image (blob)
img = cv.imread("image.jpg")
blob = cv.dnn.blobFromImage(img, 1/255.0, (640, 640), swapRB=True, crop=False)
net.setInput(blob)

# Run Inference
outputs = net.forward(net.getUnconnectedOutLayersNames())

# Post-processing: Non-Maximum Suppression (NMS)
# ... thresholding boxes by confidence and removing overlapping boxes ...
```

![Object Detection Pipeline](https://docs.opencv.org/4.13.0/da/d9d/object_detection_ssd.jpg)

## 15.2 Applications

### 15.2.1 Social Distance Monitoring
Using object detection to track human density in public spaces.
- **Euclidean Distance:** Calculating the physical space between detected person bounding boxes.
- **Perspective Correction:** Using homography (Ch 11) to map camera view to a "birds-eye view" for accurate real-world distance measurements (e.g., ensuring 2-meter separation).

## References
- [Deep Learning in OpenCV - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d2/d58/tutorial_table_of_contents_dnn.html)
- [Face Detection with DNN - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d0/dd4/tutorial_dnn_face.html)
- [ONNX Model Export Guide](https://docs.opencv.org/4.13.0/da/d9d/tutorial_dnn_yolo.html)
