# Chapter 4: Video Processing and Analysis

Video analysis extends image processing into the temporal domain, treating video as a sequence of frames $F(x, y, t)$.

## 4.1 Video Processing

Handling real-time data streams requires efficient I/O and buffering management.

### 4.1.1 Reading and Streaming Videos
OpenCV's `VideoCapture` object interfaces with hardware drivers (DirectShow, V4L2) or file decoders (FFmpeg).
- **Latency Management:** For real-time systems, frames must be processed faster than the capture rate (e.g., 33ms for 30 FPS).
- **Buffer Clearing:** It is vital to handle the "stale frame" problem in network streams to ensure the algorithm always sees the most recent data.

```python
import numpy as np
import cv2 as cv

cap = cv.VideoCapture(0)

if not cap.isOpened():
    print("Cannot open camera")
    exit()

while True:
    # Capture frame-by-frame
    ret, frame = cap.read()

    # if frame is read correctly ret is True
    if not ret:
        print("Can't receive frame (stream end?). Exiting ...")
        break

    # Our operations on the frame come here
    gray = cv.cvtColor(frame, cv.COLOR_BGR2GRAY)

    # Display the resulting frame
    cv.imshow('frame', gray)
    if cv.waitKey(1) == ord('q'):
        break

# When everything done, release the capture
cap.release()
cv.destroyAllWindows()
```

### 4.1.2 Writing Videos
Saving processed results involves the `VideoWriter` class.
- **FourCC (Four Character Code):** Specifies the codec (e.g., `XVID`, `MJPG`, `mp4v`). Choosing the correct codec is essential for balancing file size and visual fidelity.
- **FPS Control:** The writer must match the intended playback speed of the output container.

```python
fourcc = cv.VideoWriter_fourcc(*'XVID')
out = cv.VideoWriter('output.avi', fourcc, 20.0, (640,  480))
# out.write(frame)
```

### 4.1.3 Motion Detection in Videos
Motion is detected through the variation of pixel intensity over time.
- **Frame Differencing:** Calculating $|F_t - F_{t-1}|$. Simple but sensitive to noise.
- **Background Modeling (MOG2/KNN):** Uses Mixtures of Gaussians or K-Nearest Neighbors to build a probabilistic model of the static background, allowing for robust detection of moving foreground objects even in varying light.

![Background Subtraction](https://docs.opencv.org/4.13.0/d1/dc5/Background_Subtraction_Tutorial_Scheme.png)

## References
- [Getting Started with Videos - OpenCV Tutorials](https://docs.opencv.org/4.13.0/dd/d43/tutorial_py_video_display.html)
- [Background Subtraction - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d1/dc5/tutorial_background_subtraction.html)
- [VideoWriter documentation](https://docs.opencv.org/4.13.0/dd/d9e/classcv_1_1VideoWriter.html)
