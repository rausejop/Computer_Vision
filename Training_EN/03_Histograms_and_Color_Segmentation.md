# Chapter 3: Histograms and Color Segmentation

This chapter examines the statistical distribution of color intensities and the engineering techniques used to isolate specific objects based on chromatic properties.

## 3.1 Histograms and Color Segmentation

Statistical analysis of image pixels provides a global signature of exposure, contrast, and color balance.

### 3.1.1 Histograms
A histogram ($h$) is a discrete function $h(r_k) = n_k$, where $r_k$ is the $k$-th intensity level and $n_k$ is the number of pixels in the image having intensity $r_k$.
- **Histogram Equalization:** A transformation that spreads the intensity distribution, effectively increasing global contrast.
- **CLAHE (Contrast Limited Adaptive Histogram Equalization):** Prevents over-amplification of noise by limiting contrast enhancement in localized tiles.

```python
import numpy as np
import cv2 as cv
from matplotlib import pyplot as plt

img = cv.imread('messi5.jpg',0)
plt.hist(img.flatten(),256,[0,256], color = 'r')
plt.xlim([0,256])
plt.show()

# Drawing Histogram with OpenCV
# mask = None, bins = 256, range = [0,256]
hist = cv.calcHist([img],[0],None,[256],[0,256])
```

![Histogram Comparison](https://docs.opencv.org/4.13.0/d4/d1b/histogram_equalization.png)

### 3.1.2 Color Segmentation
Isolating objects by color is most robust in the **HSV** color space.
- **Hue ($H$):** Mathematical angle ($0-360^\circ$) representing the pure color.
- **Saturation ($S$):** The vividness or "purity" of the color.
- **Value ($V$):** The brightness.
Using `cv2.inRange()`, we define a 3D volume in the HSV space to create binary masks of specific objects.

```python
import cv2 as cv
import numpy as np

cap = cv.VideoCapture(0)

while(1):
    # Take each frame
    _, frame = cap.read()

    # Convert BGR to HSV
    hsv = cv.cvtColor(frame, cv.COLOR_BGR2HSV)

    # define range of blue color in HSV
    lower_blue = np.array([110,50,50])
    upper_blue = np.array([130,255,255])

    # Threshold the HSV image to get only blue colors
    mask = cv.inRange(hsv, lower_blue, upper_blue)

    # Bitwise-AND mask and original image
    res = cv.bitwise_and(frame,frame, mask= mask)

    cv.imshow('mask',mask)
    cv.imshow('res',res)
    if cv.waitKey(5) & 0xFF == 27:
        break

cv.destroyAllWindows()
```

![HSV Color Space](https://docs.opencv.org/4.13.0/df/d9d/hsv_cone.jpg)

## 3.2 Applications

### 3.2.1 Deforestation using Color Segmentation
Satellite imagery is analyzed by segmenting "Green" spectral bands. By comparing the area ($M_{00}$ moment) of green segments over time, we calculate the rate of canopy loss in rainforests.

### 3.2.2 Analyzing Satellite Imagery using GeoTIFF Images
GeoTIFFs embed geospatial metadata within the image. Analysis involves using OpenCV for pixel-level classification (e.g., land vs. water) and geospatial libraries to map these classifications to real-world GPS coordinates and EPSG projections.

## References
- [Histograms in OpenCV - OpenCV Tutorials](https://docs.opencv.org/4.13.0/de/db2/tutorial_py_table_of_contents_histograms.html)
- [Changing Color-spaces - OpenCV Tutorials](https://docs.opencv.org/4.13.0/df/d9d/tutorial_py_colorspaces.html)
- [Histogram Equalization Theory](https://docs.opencv.org/4.13.0/d4/d1b/tutorial_histogram_equalization.html)
