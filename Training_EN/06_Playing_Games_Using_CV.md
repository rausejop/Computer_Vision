# Chapter 6: Playing Games Using CV (HCI)

This chapter explores Human-Computer Interaction (HCI) by mapping visual cues to hardware-level inputs.

## 6.1 PyAutoGUI Overview

`PyAutoGUI` serves as the bridge between software logic and the Operating System's input stream.

### 6.1.1 Introduction to HCI with PyAutoGUI
HCI involves automating user tasks. 
- **Screen Awareness:** Querying the OS for resolution and cursor position.
- **Synthesized Input:** Programming mouse movements, clicks, and keystrokes based on external sensor data (in this case, the camera).

```python
import pyautogui
import cv2 as cv

# Get screen size
width, height = pyautogui.size()

# Move mouse to center
pyautogui.moveTo(width / 2, height / 2)

# Type greeting
pyautogui.write('Hello Computer Vision!', interval=0.25)
```

In OpenCV, we can also handle mouse events directly to create Interactive UIs:

```python
import cv2 as cv
import numpy as np

# mouse callback function
def draw_circle(event,x,y,flags,param):
    if event == cv.EVENT_LBUTTONDBLCLK:
        cv.circle(img,(x,y),100,(255,0,0),-1)

# Create a black image, a window and bind the function to window
img = np.zeros((512,512,3), np.uint8)
cv.namedWindow('image')
cv.setMouseCallback('image',draw_circle)

while(1):
    cv.imshow('image',img)
    if cv.waitKey(20) & 0xFF == 27:
        break
cv.destroyAllWindows()
```

## 6.2 Application

### 6.2.1 Playing Online Games with Faces
- **State Debouncing:** Implementing a temporal buffer to ensure single gestures don't trigger "stuttering" keyboard inputs.

## References
- [Mouse as a Paint-Brush - OpenCV Tutorials](https://docs.opencv.org/4.13.0/db/d5b/tutorial_py_mouse_handling.html)
- [PyAutoGUI Documentation](https://pyautogui.readthedocs.io/)
- [Trackbar as the Color Palette - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d9/dc8/tutorial_py_trackbar.html)
