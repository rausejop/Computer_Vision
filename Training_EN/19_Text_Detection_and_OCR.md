# Chapter 19: Text Detection and OCR

Text detection and recognition involve identifying text regions in images and converting them into machine-readable characters.

## 19.1 Text Detection and OCR

Modern OCR pipelines combine specialized geometric object detection with sequential character recognition.

### 19.1.1 Introduction to OCR
OCR converts pixels of text into machine-encoded characters.
- **Deep Learning Detectors:** Standardizing on models like **EAST (Efficient and Accurate Scene Text Detector)**, which utilizes a Fully Convolutional Network to predict the word bounding boxes at multiple orientations.
- **Recognition Engines:** Integrating **Tesseract OCR**, which applies LSTM (Long Short-Term Memory) networks to recognize sequences of characters while considering the context.

```python
import cv2 as cv
import pytesseract

# Load EAST text detector example interface
# net = cv.dnn.readNet("frozen_east_text_detection.pb")

# Tesseract Integration
# text = pytesseract.image_to_string(roi_from_detector)
```

![OCR Pipeline Diagram](https://docs.opencv.org/4.13.0/da/d9d/object_detection_ssd.jpg)

## References
- [OCR with Tesseract - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d9/1e/tutorial_dnn_OCR.html)
- [Text Detection Theory](https://docs.opencv.org/4.13.0/db/da4/group__text__detect.html)
- [Pytesseract Documentation](https://pypi.org/project/pytesseract/)
