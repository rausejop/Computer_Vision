# Chapter 8: Image Filtering and Enhancement

Filtering is the core process of image modification, used to remove noise (smoothing) or highlight features (sharpening and edge detection).

## 8.1 Introduction to Image Filtering

At the heart of filtering lies the concept of neighborhood processing.

### 8.1.1 Basics of Image Filtering
Filters modify a pixel's value based on its neighbors. 
- **Linear Filters:** The output is a linear combination of input pixels (e.g., Box blur, Gaussian blur).
- **Non-Linear Filters:** The output relies on logic or statistical selection (e.g., Median filter, Bilateral filter).

### 8.1.2 What is Convolution
Convolution is the mathematical operation: $(f * w)(x,y) = \sum \sum f(x-i, y-j)w(i,j)$. 
In image processing, we typically use **Cross-Correlation** (sliding a kernel $w$ over image $f$). The kernel design determines the effect (e.g., identity, blur, or edge detection).

```python
import numpy as np
import cv2 as cv

img = cv.imread('opencv-logo-white.png')

kernel = np.ones((5,5),np.float32)/25
dst = cv.filter2D(img,-1,kernel)
```

![Convolution Diagram](https://docs.opencv.org/4.13.0/d4/d13/filter.jpg)

## 8.2 Image Smoothing & Sharpening

Balance between detail preservation and noise reduction.

### 8.2.1 Image Smoothing and Sharpening using Convolution
- **Smoothing:** A low-pass filter (Gaussian) that attenuates high-frequency noise.
- **Sharpening:** A high-pass filter that enhances intensity gradients. This is often achieved using the **Laplacian** of an image.

## 8.3 Edge Detection

Edges correspond to discontinuities in image brightness or color.

### 8.3.1 Edge Detection Methods: Sobel and Canny
- **Sobel:** Uses first-order derivatives to find gradients in $X$ and $Y$.
- **Canny:** A multi-stage optimal detector involving noise reduction, gradient calculation, **Non-Maximum Suppression**, and **Hysteresis Thresholding**.

```python
import cv2 as cv
import numpy as np

img = cv.imread('messi5.jpg',0)
edges = cv.Canny(img,100,200)
```

![Canny Edge Detection](https://docs.opencv.org/4.13.0/da/d22/hysteresis.jpg)

### 8.3.2 Canny Edge Detection Demo
Interactive parameter tuning (Low vs. High threshold) is essential to understand how Canny differentiates between weak and strong edges.

## 8.4 Application: Build Photoshop-like Filters

Utilizing advanced filtering for artistic effects.

### 8.4.1 Photoshop-like Artistic Filters
- **Pencil Sketch:** Combining grayscale conversion, inversion, and Gaussian blur with a Color Dodge blend.
- **Cartoonizing:** Using a **Bilateral Filter** (to smooth color while keeping edges) followed by an edge mask overlay.

### 8.4.2 Build a web app for Artistic Filters
Encapsulating these filters into a Streamlit interface (Ch 7) allows users to create professional-grade artistic images instantly.

## References
- [Smoothing Images - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d4/d13/tutorial_py_filtering.html)
- [Canny Edge Detection - OpenCV Tutorials](https://docs.opencv.org/4.13.0/da/d22/tutorial_py_canny.html)
- [Image Gradients - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d5/d0f/tutorial_py_gradients.html)
