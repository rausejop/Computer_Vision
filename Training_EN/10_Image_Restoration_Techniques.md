# Chapter 10: Image Restoration Techniques

Restoration seeks to recover an original image that has been degraded by noise or physical damage.

## 10.1 Image Restoration using Filtering and Inpainting

Restoration algorithms mathematical models to fill gaps (inpainting) or remove noise.

### 10.1.1 Noise Reduction with Median and Bilateral Filtering
- **Median Filter:** Specifically designed to target impulse noise (Salt and Pepper). It replaces a pixel with the median of its neighbors, preserving sharp edges much better than a simple blur.
- **Bilateral Filter:** A non-linear, edge-preserving filter where the weight of a neighbor depends on both spatial distance and color similarity.

```python
import numpy as np
import cv2 as cv

img = cv.imread('noisy_img.jpg')
# 9x9 kernel for median blur
median = cv.medianBlur(img,5)
# Bilateral filter: d=9, sigmaColor=75, sigmaSpace=75
blur = cv.bilateralFilter(img,9,75,75)
```

![Bilateral Filter Effect](https://docs.opencv.org/4.13.0/d4/d13/filter.jpg)

### 10.1.2 Fix Image uisng Inpainting
Inpainting is used to replace missing or damaged regions (scratches).
- **Fast Marching Method (Telea):** Propagates pixel information from the boundary of the hole to the center, weighted by distance and neighbor continuity.
- **Navier-Stokes:** Solves partial differential equations to ensure that the texture and structure flow naturally through the repaired area.

```python
import numpy as np
import cv2 as cv

img = cv.imread('messi_2.jpg')
mask = cv.imread('mask2.png',0)

dst = cv.inpaint(img,mask,3,cv.INPAINT_TELEA)
```

![Inpainting Diagram](https://docs.opencv.org/4.13.0/df/d3d/inpaint_basics.jpg)

## 10.2 Applications

### 10.2.1 Image Restoration Application
Developing an automated pipeline for cleaning scanned historical photographic archives.
- **Preprocessing:** Automatic scratch detection using thresholding and morphological operations.
- **Execution:** Applying iterative inpainting to remove the identified artifacts without blurring the original details.

## References
- [Image Inpainting - OpenCV Tutorials](https://docs.opencv.org/4.13.0/df/d3d/tutorial_py_inpainting.html)
- [Bilateral Filter documentation](https://docs.opencv.org/4.13.0/d4/d86/group__imgproc__filter.html#ga9d7064d478c95d61503cf9a3a916619b)
- [Fast Non-Local Means Denoising - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d5/d69/tutorial_py_non_local_means.html)
