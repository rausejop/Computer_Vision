# Chapter 7: Building & Deploy Web Apps with Streamlit

Streamlit facilitates the rapid transformation of Computer Vision prototypes into production-ready web applications.

## 7.1 Creating Web Applications using Streamlit

Modern web development for AI focuses on interactivity and ease of deployment.

### 7.1.1 Introduction to Streamlit
Streamlit abstracts the complex frontend stack (React/HTML/JS) into simple Python decorators.
- **Wired UI:** Components like `st.file_uploader` and `st.slider` automatically re-trigger the script, providing a responsive interface for parameter tuning.
- **State Management:** Essential for handling multiple user sessions and persistent data.

```python
import streamlit as st
import cv2 as cv
import numpy as np

st.title("OpenCV Digital Filter App")
uploaded_file = st.file_uploader("Choose an image...", type="jpg")

if uploaded_file is not None:
    # Convert to OpenCV format
    file_bytes = np.fromstring(uploaded_file.read(), np.uint8)
    image = cv.imdecode(file_bytes, 1)
    
    # Process
    gray = cv.cvtColor(image, cv.COLOR_BGR2GRAY)
    
    st.image(gray, caption='Processed Image', use_column_width=True)
```

![Web Application Architecture](https://docs.opencv.org/4.13.0/opencv-logo2.png)

## 7.2 Deploy Streamlit applications to cloud

Transitioning from local execution to global availability.

### 7.2.1 App Deployment using Streamlit Share
The standard for hosting open-source portfolios. It connects directly to GitHub and manages dependencies via a `requirements.txt` file.

### 7.2.2 App Deployment using Heroku
Heroku provides more control over the environment.
- **Procfile:** Defining the entry point for the web dyno (e.g., `web: streamlit run app.py`).
- **Environment Variables:** Securing API keys and specific system configurations.

## References
- [Streamlit Official Documentation](https://docs.streamlit.io/)
- [Deploying Streamlit Apps](https://docs.streamlit.io/streamlit-community-cloud/get-started/deploy-an-app)
- [OpenCV and Streamlit Integration Guide](https://streamlit.io/gallery)
