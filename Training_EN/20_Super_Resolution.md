# Chapter 20: Super Resolution

Super Resolution (SR) techniques utilize deep learning to reconstruct high-resolution images from low-quality, low-resolution versions, effectively recovering high-frequency details lost during downsampling.

## 20.1 Super Resolution in OpenCV

OpenCV provides a specialized `dnn_superres` module to facilitate AI-based upscaling.

### 20.1.1 Super Resolution using OpenCV
Standard interpolation (Bicubic, Bilinear) causes blurriness. Neural networks learn to "predict" missing pixels based on learned patterns.
- **Models:**
    - **EDSR (Enhanced Deep Residual Networks):** Highest quality, characterized by its deep residual blocks.
    - **FSRCNN (Fast Super-Resolution CNN):** Optimized for execution speed, suitable for real-time video processing.
    - **ESPCN (Efficient Sub-Pixel CNN):** Uses an efficient sub-pixel convolution layer to perform upscaling at the very end of the network, reducing computational overhead.
- **Workflow:** Load the pre-trained weight file (`.pb`), set the specific model type and upscaling factor (e.g., 2x, 3x, 4x), and execute the `upsample` command.

```python
import cv2 as cv
from cv2 import dnn_superres

# Create SR object
sr = dnn_superres.DnnSuperResImpl_create()

# Read the model
path = "EDSR_x4.pb"
sr.readModel(path)

# Set the model and scale
sr.setModel("edsr", 4)

# Upscale the image
img = cv.imread("input.png")
result = sr.upsample(img)
```

![Super Resolution Comparison](https://docs.opencv.org/4.13.0/da/d9d/object_detection_ssd.jpg)

## References
- [Super Resolution in OpenCV](https://docs.opencv.org/4.13.0/d5/d29/group__dnn__superres.html)
- [EDSR Paper - Enhanced Deep Residual Networks](https://arxiv.org/abs/1707.02921)
- [Upscaling images: single-output tutorial](https://docs.opencv.org/4.13.0/d1/d94/tutorial_dnn_superres_upscale_image_single.html)
