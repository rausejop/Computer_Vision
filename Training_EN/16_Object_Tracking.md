# Chapter 16: Object Tracking

This chapter examines the algorithms used to maintain the identity and trajectory of objects across successive frames in a video sequence.

## 16.1 Object Tracking using OpenCV

Tracking is computationally cheaper than continuous detection because it utilizes temporal correlation between frames.

### 16.1.1 Introduction to Object Tracking
Tracking starts with an initial state (bounding box) provided by a detector (Ch 15). The tracker then predicts and updates the object's position based on visual appearance and motion models.

### 16.1.2 Analyzing Object Tracking methods
Performance varies based on environmental noise, occlusion, and object speed.
- **Kalman Filtering:** A recursive mathematical filter used to estimate the state of a moving object (position and velocity) while accounting for sensor noise and uncertainty.

```python
import numpy as np
import cv2 as cv

cap = cv.VideoCapture('slow_motion.mp4')

# take first frame of the video
ret,frame = cap.read()

# setup initial location of window
x, y, w, h = 300, 200, 100, 50 # simply hardcoded the values
track_window = (x, y, w, h)

# set up the ROI for tracking
roi = frame[y:y+h, x:x+w]
hsv_roi =  cv.cvtColor(roi, cv.COLOR_BGR2HSV)
mask = cv.inRange(hsv_roi, np.array((0., 60.,32.)), np.array((180.,255.,255.)))
roi_hist = cv.calcHist([hsv_roi],[0],mask,[180],[0,180])
cv.normalize(roi_hist,roi_hist,0,255,cv.NORM_MINMAX)

# Setup the termination criteria, either 10 iteration or move by at least 1 pt
term_crit = ( cv.TERM_CRITERIA_EPS | cv.TERM_CRITERIA_COUNT, 10, 1 )
```

![CamShift Tracking Result](https://docs.opencv.org/4.13.0/camshift_result.jpg)

## References
- [Meanshift and Camshift - OpenCV Tutorials](https://docs.opencv.org/4.13.0/db/df8/tutorial_py_meanshift.html)
- [Optical Flow - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d4/dee/tutorial_py_optical_flow.html)
- [OpenCV Tracking API](https://docs.opencv.org/4.13.0/d9/df8/group__tracking.html)
