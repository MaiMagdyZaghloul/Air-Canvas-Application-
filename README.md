# AI-Powered Air Canvas
**Developed by:** Mai Magdy Zaghloul

An advanced Computer Vision and Machine Learning project that tracks hand gestures in real-time to create a virtual drawing canvas. This project utilizes MediaPipe for precise hand landmark tracking and OpenCV for dynamic frame manipulation and rendering.

## Overview
This application captures live webcam feeds, isolates the user's hand movements, and detects the exact coordinates of the index fingertip to act as a digital pen. By gesturing in front of the camera, users can smoothly draw in the air, switch between multiple vibrant colors, or clear the workspace completely without physical interface contact.

## Key Features
* **Markerless Hand Tracking:** Uses MediaPipe's cutting-edge pipeline to detect 21 3D hand landmarks instantly.
* **Multi-Color Palette:** Real-time color switching (Blue, Green, Red, Yellow) based on boundary selection.
* **Canvas Reset:** A localized "Clear" gesture button to instantly reset the drawing matrix.
* **Isolated Environment:** Structurally optimized to run seamlessly inside a Virtual Environment (`venv`) ensuring cross-platform stability.

---

## Technical Algorithm

1. **Frame Capture & Normalization:** Continuously capture live video frames from the webcam and mirror them horizontally for an intuitive user experience.
2. **Color Space Conversion:** Convert incoming frames from standard BGR to RGB format to comply with MediaPipe's processing requirements.
3. **Canvas Matrix Setup:** Initialize a dedicated multi-channel drawing board using an unsigned 8-bit integer array (`np.uint8`) with overhead overlay buttons.
4. **Landmark Extraction:** Process the RGB frame through the MediaPipe Hands detector to isolate the exact coordinates of the index fingertip (Landmark 8) and the thumb (Landmark 4).
5. **Path History Tracking:** Calculate drawing states and persist successive coordinates into bounded historical sub-arrays (`collections.deque`).
6. **Dynamic Rendering:** Graphically render continuous smooth segments connecting the sequential points onto both the video stream and the independent digital paint canvas.

---

## Core Requirements

To set up and run this project, ensure you deploy it inside a virtual environment using the following dependencies:

```bash
# Create and activate environment
python -m venv venv
.\venv\Scripts\activate

# Install requirements
pip install opencv-python numpy mediapipe