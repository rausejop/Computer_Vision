# Chapter 17: Human Pose Estimation

Human Pose Estimation (HPE) involves identifying and tracking the spatial coordinates of skeletal joints to analyze posture and movement.

## 17.1 Human Pose Estimation using Mediapipe

Mediapipe offers a highly optimized framework for real-time skeletal tracking.

### 17.1.1 Introduction to mediapipe for Human Pose Estimation
Mediapipe utilizes **BlazePose**, a lightweight convolutional neural network that generalizes pose estimation for high-fidelity joint tracking.
- **Top-Down Inference:** Detecting the person first and then estimating joint locations within the detected bounding box.
- **Keypoints:** Identifying 33 standard landmarks (indices) including face points, hands, and feet to create a full kinematic skeleton.

```python
import cv2 as cv

# OpenCV DNN Pose Estimation (OpenPose) example interface
# net = cv.dnn.readNetFromTensorflow("graph_opt.pb")
# ... set input and forward ...
# detections return heatmap of joint positions
```

![Pose Estimation Diagram](https://docs.opencv.org/4.13.0/da/d9d/object_detection_ssd.jpg)

## 17.2 Application: Sports Analytics

Analysis of movement efficiency and technique.

### 17.2.1 Golf swing analysis and training
By calculating the angles between specific joint vectors (e.g., shoulder-hip angle or hip-knee-ankle alignment), professional systems provide automated feedback on biomechanical form. This requires calculating the dot product between 3D joint vectors to determine the precise angular orientation across critical phases of the swing.

## References
- [Mediapipe Pose Documentation](https://developers.google.com/mediapipe/solutions/vision/pose_landmarker)
- [Deep Learning in OpenCV](https://docs.opencv.org/4.13.0/d2/d58/tutorial_table_of_contents_dnn.html)
- [Biometrics and Motion Tracking Theory](https://docs.opencv.org/4.13.0/db/d10/tutorial_dnn_pose.html)
