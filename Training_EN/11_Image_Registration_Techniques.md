# Chapter 11: Image Registration Techniques

Image registration aligns multiple images of the same scene, possibly captured at different times, from different viewpoints, or by different sensors.

## 11.1 Geometric Transformations and Image Features

Alignment relies on mapping points from a source image to a target coordinate system.

### 11.1.1 Color Photography and Image Alignment
Historically used to align RGB glass plates (Prokudin-Gorskii technique). Registration compensates for the physical movement of the plates between exposures to create a sharp composite color image.

### 11.1.2 Affine Transformations
Transformations that preserve collinearity and ratios of distances (translation, rotation, scaling, and shearing).
- **Degrees of Freedom (DoF):** An affine transform has 6 DoF.
- **Warping:** Applying the transform matrix using `cv2.warpAffine()`.

### 11.1.3 Homography / Perspective Transform
A more general $3 \times 3$ transformation that handles perspective changes between two flat planes.
- **DoF:** 8.
- **Matrix Calculation:** Determined by finding 4 corresponding points in each image.

### 11.1.4 Image Features
Points of interest (Keypoints) used for automated matching.
- **Detectors:** ORB (fast, free), SIFT (highly robust to scale/rotation).
- **Descriptors:** Numerical signatures that uniquely identify the texture around a keypoint.

```python
import numpy as np
import cv2 as cv
from matplotlib import pyplot as plt

img = cv.imread('home.jpg',0)
# Initiate ORB detector
orb = cv.ORB_create()
# find the keypoints with ORB
kp = orb.detect(img,None)
# compute the descriptors with ORB
kp, des = orb.compute(img, kp)
# draw only keypoints location,not size and orientation
img2 = cv.drawKeypoints(img, kp, None, color=(0,255,0), flags=0)
```

## 11.2 Image Registration using Homography and Feature Matching

### 11.2.1 Image Alignment Demo
The standard pipeline:
1. Feature Detection + Description.
2. Feature Matching (Brute-Force or FLANN).
3. **RANSAC (Random Sample Consensus):** An iterative algorithm that robustly estimates the Homography matrix by ignoring "outlier" (incorrect) matches.

```python
import numpy as np
import cv2 as cv

# ... detect keypoints and descriptors for img1 and img2 ...

# create BFMatcher object
bf = cv.BFMatcher(cv.NORM_HAMMING, crossCheck=True)
# Match descriptors
matches = bf.match(des1,des2)
# Sort them in the order of their distance
matches = sorted(matches, key = lambda x:x.distance)
# Draw first 10 matches
img3 = cv.drawMatches(img1,kp1,img2,kp2,matches[:10],None,flags=cv.DrawMatchesFlags_NOT_DRAW_SINGLE_POINTS)
```

![Feature Matching](https://docs.opencv.org/4.13.0/d1/de0/homography_findobj.jpg)

## 11.3 Applications

### 11.3.1 Virtual Billboard
Overlaying a virtual image onto a specific surface (like a physical poster) by warping the virtual pixels into the surface's perspective using a homography matrix.

### 11.3.2 Creating Panaromas
"Stitching" multiple images together. This involves finding common features, warping images to a common canvas, and performing **Alpha Blending** (Ch 2) to hide the seams.

## References
- [Feature Matching - OpenCV Tutorials](https://docs.opencv.org/4.13.0/dc/dc3/tutorial_py_matcher.html)
- [Feature Matching + Homography - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d1/de0/tutorial_py_feature_homography.html)
- [Introduction to ORB - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d1/d89/tutorial_py_orb.html)
