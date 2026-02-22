# Chapter 1: Getting Started

This chapter establishes the fundamental principles of computer vision, bridging the gap between physical light capture and digital representation. We explore the mathematical models of camera geometry and the practical frameworks for image manipulation using OpenCV, following the official [OpenCV-Python Tutorials](https://docs.opencv.org/4.13.0/d6/d00/tutorial_py_root.html).

## 1.1 Image Basics

Digital images are multidimensional signals resulting from the projection of 3D scenes onto 2D sensors. Understanding this transition is vital for any high-level vision task.

### 1.1.1 Geometry of Image Formation
The process of image formation is mathematically modeled using the **Perspective Projection** or **Pinhole Camera Model**. Light rays from a 3D point $P(X, Y, Z)$ pass through an optical center to strike an image plane at coordinates $(x, y)$.

![Pinhole Camera Model Overview](https://docs.opencv.org/4.13.0/Drawing_1_Tutorial_Result_0.png)

The relationship is defined by:
$$x = f \frac{X}{Z}, \quad y = f \frac{Y}{Z}$$
where $f$ is the focal length. In professional systems, we utilize the **Intrinsic Matrix ($K$)** to account for pixel scaling and principal point offsets:
$$K = \begin{bmatrix} f_x & s & c_x \\ 0 & f_y & c_y \\ 0 & 0 & 1 \end{bmatrix}$$

### 1.1.2 Digital Image Formation
Physical radiance is converted into a discrete digital grid through:
1.  **Sampling:** Discretizing the spatial domain into pixels.
2.  **Quantization:** Mapping continuous intensity to discrete levels (typically 8-bit, $0-255$).
3.  **Bayer Filtering:** Sensors use a Color Filter Array (CFA) to capture different wavelengths. A full RGB image is reconstructed via **Demosaicing** interpolation.

### 1.1.3 Image Formats
-   **Lossy (JPEG):** Uses the Discrete Cosine Transform (DCT) to discard high-frequency data, providing high compression.
-   **Lossless (PNG, TIFF):** Preserves all data. PNG is ideal for web (supports Alpha transparency), while TIFF is the standard for high-bit depth scientific imagery.

## 1.2 Getting started with Images

Practical image handling requires a robust programming interface. OpenCV provides highly optimized C++ backends for Python.

### 1.2.1 Reading, Displaying and Saving Images
OpenCV uses the `imread` and `imwrite` functions. It is critical to manage window states and memory properly.
```python
import numpy as np
import cv2 as cv

# Read an image. 
# The second argument is a flag which specifies the way image should be read.
# cv.IMREAD_COLOR : Loads a color image. Any transparency of image will be neglected. It is the default flag.
# cv.IMREAD_GRAYSCALE : Loads image in grayscale mode
# cv.IMREAD_UNCHANGED : Loads image as such including alpha channel
img = cv.imread('messi5.jpg', cv.IMREAD_COLOR)

if img is None:
    print("Check file path")

cv.imshow('image',img)
k = cv.waitKey(0) & 0xFF

# Wait for 's' key to save and exit
if k == ord('s'):
    cv.imwrite('messigray.png',img)
    cv.destroyAllWindows()
```

![OpenCV Logo](https://docs.opencv.org/4.13.0/opencv-logo2.png)

### 1.2.1 Color Images
Standard OpenCV images are represented in **BGR** (Blue, Green, Red) format. This historical quirk requires conversion for use with libraries like Matplotlib (which uses RGB). Additionally, **HSV** (Hue, Saturation, Value) is preferred for object isolation as it separates intensity from color information.

### 1.2.3 Basic Image Manipulations
Images are stored as **NumPy ndarrays**, allowing for high-performance slicing and arithmetic.
- **ROI (Region of Interest):** Slicing a sub-array `img[y:y+h, x:x+w]`.
- **Scaling:** Resizing using interpolation methods like `INTER_LINEAR` or `INTER_AREA`.

### 1.2.4 Annotating images
Drawing functions allow for data visualization. Using **Anti-Aliased (`LINE_AA`)** lines is the professional standard to prevent jagged edges in annotations.
```python
# Create a black image
img = np.zeros((512,512,3), np.uint8)

# Draw a diagonal blue line with thickness of 5 px
cv.line(img,(0,0),(511,511),(255,0,0),5)

# Drawing a rectangle
cv.rectangle(img,(384,0),(510,128),(0,255,0),3)

# Drawing a circle
cv.circle(img,(447,63), 63, (0,0,255), -1)

# Adding Text
font = cv.FONT_HERSHEY_SIMPLEX
cv.putText(img,'OpenCV',(10,500), font, 4,(255,255,255),2,cv.LINE_AA)
```

## References
- [Getting Started with Images - OpenCV Tutorials](https://docs.opencv.org/4.13.0/db/deb/tutorial_display_image.html)
- [Drawing Functions in OpenCV - OpenCV Tutorials](https://docs.opencv.org/4.13.0/dc/da5/tutorial_py_drawing_functions.html)
- [Coordinate Systems in OpenCV](https://docs.opencv.org/4.13.0/d3/df2/tutorial_py_basic_ops.html)
