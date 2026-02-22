# Chapter 18: Person Segmentation

Image segmentation partitions an image into sets of pixels, in this case, isolating the human body from its environmental background.

## 18.1 Person Segmentation using Mediapipe

Utilizing the Selfie Segmentation model to generate high-resolution binary masks in real-time.

### 18.1.1 Implementation: Portrait Mode & Color Pop
- **Portrait Mode:** Applying a depth-of-field effect by using the segmentation mask to separate the foreground (person) and applying a Gaussian blur (Ch 8) exclusively to the background pixels.
- **Color Pop:** A creative effect where the background is converted to grayscale (luminance channel only) while the person remains in full BGR color, effectively "popping" the subject from the scene.
- **Alpha Blending:** Using soft masks (Ch 2) to ensure the edges of the segmentation are blended smoothy, avoiding "harsh" edges around hair and clothing.

```python
import cv2 as cv
import numpy as np

# Refine mask with Bilateral Filtering to keep edges sharp
# refined_mask = cv.bilateralFilter(output_mask, 9, 75, 75)
```

![Alpha Matting Scheme](https://docs.opencv.org/4.13.0/d1/dc5/Background_Subtraction_Tutorial_Scheme.png)

## References
- [Image Segmentation - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d3/db4/tutorial_py_watershed.html)
- [Interactive Foreground Extraction (GrabCut)](https://docs.opencv.org/4.13.0/d8/d83/tutorial_py_grabcut.html)
- [Mediapipe Selfie Segmentation](https://developers.google.com/mediapipe/solutions/vision/selfie_segmenter)
