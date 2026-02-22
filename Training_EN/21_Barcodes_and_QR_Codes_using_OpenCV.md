# Chapter 21: Barcodes and QR Codes using OpenCV

This chapter examines the industrial detection and decoding of 1D (Barcodes) and 2D (QR Codes) identification markers.

## 21.1 Introduction to QR Code and Bar Code

Markers serve as a robust method for linking physical objects to digital data.

### 21.1.1 Introduction to QR code and Bar code
- **1D Barcode (Universal Product Code):** Encodes numerical data through varying widths of parallel lines.
- **2D QR Code (Quick Response):** Uses square patterns to encode significantly more data, including URLs and complex strings, with built-in **Reed-Solomon** error correction to handle physical damage.

## 21.2 Bar Code

Automating the inventory process with computer vision.

### 21.2.1 Generating Bar Code
Utility scripts to generate standard EAN-13 or Code-128 barcodes using Python libraries, preparing data for physical printing.

### 21.2.2 Detect and Decode Bar Codes
Utilizing OpenCV's `BarcodeDetector` (or the `pyzbar` wrapper) to locate the code's region and extract the encoded string. This involves pre-processing for contrast enhancement and thresholding to ensure clean binary transitions between bars.

## 21.3 QR Code

The modern standard for high-bandwidth physical-to-digital links.

### 21.3.1 Generating QR Code
Creating QR codes with varying error correction levels (L, M, Q, H). Higher levels allow the code to remain readable even if up to 30% of the area is obscured or damaged.

### 21.3.2 Detect and Decode QR Codes
OpenCV carries a specialized `QRCodeDetector`. The process involves:
1. Finding the **Finder Patterns** (the three squares in the corners).
2. Straightening the code using a perspective transform (Ch 11).
3. Decoding the binary matrix into the original content.

```python
import cv2 as cv

# Initialize detector
qr_det = cv.QRCodeDetector()

# Detect and decode
val, pts, stencil = qr_det.detectAndDecode(img)

if pts is not None:
    # Draw bounding box
    for i in range(len(pts)):
        cv.line(img, tuple(pts[i][0]), tuple(pts[(i+1)%len(pts)][0]), (0,255,0), 3)
```

![QR Code Detection Result](https://docs.opencv.org/4.13.0/d0/d86/overlay.jpg)

## References
- [QR Code Detection - OpenCV Tutorials](https://docs.opencv.org/4.13.0/d9/d53/classcv_1_1QRCodeDetector.html)
- [Barcode Detection in OpenCV](https://docs.opencv.org/4.13.0/df/d4c/classcv_1_1barcode_1_1BarcodeDetector.html)
- [Pyzbar Library for Python](https://pypi.org/project/pyzbar/)
