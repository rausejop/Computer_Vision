# Chapter 2: Basic Image Operations

This chapter delves into the fundamental mathematical operations performed on images, including point-wise arithmetic, thresholding, and the utilization of the Alpha channel for transparency and compositing.

## 2.1 Arithmetic and Logical Operations

Image processing is, at its core, numerical linear algebra applied to 2D tensors.

### 2.1.1 Arithmetic Operations on Images
Arithmetic operations involve modifying pixel values through addition, subtraction, and multiplication.
- **Addition/Blending:** Used for noise reduction or image layering. OpenCV's `addWeighted` implements: $g(x) = (1-\alpha)f_0(x) + \alpha f_1(x) + \gamma$.
- **Saturation Math:** Unlike standard Python math, OpenCV uses **Saturation Arithmetic** where values are clipped at 0 and 255 to prevent overflow/underflow artifacts.

```python
import numpy as np
import cv2 as cv

x = np.uint8([250])
y = np.uint8([10])

print( cv.add(x,y) ) # 250+10 = 260 => 255 (Saturation)
print( x+y )         # 250+10 = 260 % 256 = 4 (Modulo)
```

### 2.1.2 Thresholding in Images
Thresholding is a form of non-linear quantization used to segment objects from their background.
- **Global Thresholding:** Effective for high-contrast images.
- **Adaptive Thresholding:** Calculates thresholds for small regions (tiles), allowing for segmentation in unevenly lit scenes.

### 2.1.3 Logical Operations on Images
Bitwise operations (AND, OR, NOT, XOR) are essential for industrial masking and blending objects.

```python
# Load two images
img1 = cv.imread('messi5.jpg')
img2 = cv.imread('opencv-logo-white.png')

# I want to put logo on top-left corner, So I create a ROI
rows,cols,channels = img2.shape
roi = img1[0:rows, 0:cols]

# Now create a mask of logo and create its inverse mask also
img2gray = cv.cvtColor(img2,cv.COLOR_BGR2GRAY)
ret, mask = cv.threshold(img2gray, 10, 255, cv.THRESH_BINARY)
mask_inv = cv.bitwise_not(mask)

# Now black-out the area of logo in ROI
img1_bg = cv.bitwise_and(roi,roi,mask = mask_inv)

# Take only region of logo from logo image.
img2_fg = cv.bitwise_and(img2,img2,mask = mask)

# Put logo in ROI and modify the main image
dst = cv.add(img1_bg,img2_fg)
img1[0:rows, 0:cols] = dst
```

![Bitwise Operation Diagram](https://docs.opencv.org/4.13.0/d0/d86/overlay.jpg)

## 2.2 Alpha Channel

The Alpha channel adds a fourth dimension to the standard BGR image, representing the opacity of each pixel.

### 2.2.1 Understanding and Using the Alpha Channel
Transparency is mathematically handled via **Alpha Compositing**. An Alpha ($A$) value of 255 is fully opaque, while 0 is fully transparent. Professional pipelines often use **Premultiplied Alpha** ($RGB \cdot A$) to optimize rendering speed and prevent color bleeding at edges.

## 2.3 Applications

### 2.3.1 Application 1: Creating Watermarks
Watermarking involves overlaying a semi-transparent logo onto an image. This requires extracting the Alpha channel of the logo and performing a weighted blend only on the overlapping pixels of the base image.

### 2.3.2 Application 2: Creating a Digital Signature
Digital signatures are extracted using **Global Binarization** (Otsu's Method) to separate ink from paper. Once isolated, the signature is converted into a transparent PNG for virtual document signing.

## References
- [Arithmetic Operations on Images - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d0/d86/tutorial_py_image_arithmetics.html)
- [Basic Operations on Images - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d3/df2/tutorial_py_basic_ops.html)
- [Linear Blending Theory](https://docs.opencv.org/4.13.0/d5/dc4/tutorial_adding_images.html)
