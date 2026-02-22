# Chapter 9: Lane Detection using Hough Transform

This chapter examines the geometric detection of lines and road structures, essential for advanced vehicle navigation.

## 9.1 Lane Detection using Hough Transform

The Hough Transform maps points from the image space to a parameter space to identify collinear points.

### 9.1.1 Detecting Lines using Hough Transform in Images
In image space, a line is $y = mx + b$. In the **Hough Parameter Space (Polar)**, it is represented as $\rho = x \cos \theta + y \sin \theta$.
- **Voting:** Every edge pixel "votes" for all possible lines it could belong to. The peaks in the $(\rho, \theta)$ accumulator represent the most prominent lines in the image.
- **Probabilistic Hough Transform (`HoughLinesP`):** An optimization that picks a random subset of points, drastically reducing computation time for real-time applications.

```python
import cv2 as cv
import numpy as np

img = cv.imread('sudoku.png')
gray = cv.cvtColor(img,cv.COLOR_BGR2GRAY)
edges = cv.Canny(gray,50,150,apertureSize = 3)

lines = cv.HoughLinesP(edges,1,np.pi/180,100,minLineLength=100,maxLineGap=10)
for line in lines:
    x1,y1,x2,y2 = line[0]
    cv.line(img,(x1,y1),(x2,y2),(0,255,0),2)
```

![Hough Parameter Space](https://docs.opencv.org/4.13.0/d6/d10/houghlines1.svg)

### 9.1.2 Lane Detection in Videos
Extending detection to dynamic road scenes.
- **Region of Interest (ROI):** Masking out the sky and extraneous scenery to focus only on the road.
- **Averaging and Smoothing:** Combining multiple detected segments into a single left and right lane boundary, then applying temporal filters (Ch 17) to prevent jitter.

## References
- [Hough Line Transform - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d6/d10/tutorial_py_houghlines.html)
- [Hough Circle Transform - OpenCV Tutorials](https://docs.opencv.org/4.13.0/da/d53/tutorial_py_houghcircles.html)
- [Hough Space Visualization](https://docs.opencv.org/4.13.0/d6/d10/houghlines2.svg)
