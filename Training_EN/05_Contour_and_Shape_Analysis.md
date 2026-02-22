# Chapter 5: Contour and Shape Analysis

After initial segmentation, contour analysis provides the geometric language to describe and measure objects.

## 5.1 Contour and Shape Analysis

A contour is a closed curve joining all continuous points along a boundary that share the same intensity.

### 5.1.1 Finding and Drawing Contours
Finding contours requires binary inputs (from thresholding or Canny edges).
- **Topology:** OpenCV organizes contours into a **Hierarchy** (parents/children) to represent holes within objects.
- **Approximation:** The **Douglas-Peucker algorithm** simplifies complex contours into fewer vertices while maintaining the core shape, increasing computational efficiency for shape matching.

```python
import numpy as np
import cv2 as cv

img = cv.imread('test.jpg')
imgray = cv.cvtColor(img, cv.COLOR_BGR2GRAY)
ret, thresh = cv.threshold(imgray, 127, 255, 0)
contours, hierarchy = cv.findContours(thresh, cv.RETR_TREE, cv.CHAIN_APPROX_SIMPLE)

# Draw all contours
cv.drawContours(img, contours, -1, (0,255,0), 3)

# Contour Features
cnt = contours[0]
M = cv.moments(cnt)
area = cv.contourArea(cnt)
perimeter = cv.arcLength(cnt,True)
```

![Contours Hierarchy](https://docs.opencv.org/4.13.0/d9/d8b/hierarchy.png)

## 5.2 Applications

### 5.2.1 Application: Intruder Detection
Industrial intruder detection systems combine background subtraction (Ch 4) with contour filtering.
- **Area Constraint:** Only contours with an area ($M_{00}$) larger than a human-sized threshold are flagged as alarms.
- **Bounding Box Sizing:** Analyzing the aspect ratio ($w/h$) helps distinguish between a walking person and a crawling animal.

## References
- [Contours in OpenCV - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d4/d73/tutorial_py_table_of_contents_contours.html)
- [Contour Features - OpenCV Tutorials](https://docs.opencv.org/4.13.0/dd/d49/tutorial_py_contour_features.html)
- [Contour Hierarchy Theory](https://docs.opencv.org/4.13.0/d9/d8b/tutorial_py_contours_hierarchy.html)
