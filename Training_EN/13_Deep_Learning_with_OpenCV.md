# Chapter 13: Deep Learning with OpenCV

This chapter explores OpenCV's Deep Neural Network (DNN) module, which enables the integration of pre-trained state-of-the-art models into computer vision pipelines for high-performance inference.

## 13.1 OpenCV DNN Module

The DNN module is an inference engine optimized for CPU and GPU architectures. It supports models from popular frameworks like TensorFlow, Caffe, PyTorch (via ONNX), and Darknet.

### 13.1.1 Introduction to Deep Learning with OpenCV
Deep Learning involves training neural networks with multiple "hidden" layers to automatically learn hierarchical features. 
- **Inference vs. Training:** OpenCV focuses on the **Inference** (deployment) phase. By specializing in execution rather than training, it provides extreme optimization through layer fusion and hardware-specific backends (OpenCL, Halide, Vulkan).
- **The Blob:** Images must be pre-processed into a 4D tensor called a **Blob** ($N \times C \times H \times W$) using `cv2.dnn.blobFromImage()`, which handles scaling, mean subtraction, and channel swapping.

```python
import numpy as np
import cv2 as cv

# Prepare input
blob = cv.dnn.blobFromImage(image, scalefactor=1.0, size=(224, 224), 
                            mean=(104, 117, 123), swapRB=False, crop=False)

# Load model and set input
net = cv.dnn.readNetFromCaffe(protoFile, weightsFile)
net.setInput(blob)
preds = net.forward()
```

![DNN Classification Diagram](https://docs.opencv.org/4.13.0/object_detection_ssd.jpg)

### 13.1.2 Image Classification using OpenCV DNN Module
Classification assigns a label to an entire image.
- **Top-1 vs. Top-5 Accuracy:** Evaluation metrics used to determine how often the correct class is among the model's highest probability predictions.
- **Architectures:** Exploring models like ResNet (Residual Networks) and Inception, which use "Skip Connections" to allow signals to bypass certain layers, solving the vanishing gradient problem.

## 13.2 Applications

### 13.2.1 Build a web app for classifying images
Creating an interactive tool where users upload images and receive real-time classification results. This involves utilizing a Streamlit frontend (Ch 7) to pipe image data through a Deep Learning backend, providing immediate feedback on visual content.

## References
- [Deep Learning in OpenCV - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d2/d58/tutorial_table_of_contents_dnn.html)
- [How to use the DNN Module with C++ and Python](https://docs.opencv.org/4.13.0/da/d9d/tutorial_dnn_yolo.html)
- [ONNX and OpenCV Integration](https://docs.opencv.org/4.13.0/d5/de7/tutorial_dnn_googlenet.html)
