# Sign Language Transcription

A Flask-based web application that translates sign language gestures into text using computer vision and deep learning. The app supports uploading images or videos, running live predictions from a webcam, and displaying the predicted label directly in the browser.

## Overview

This project combines:
- OpenCV for image and video processing
- MediaPipe Hands for hand detection and cropping
- TensorFlow/Keras for image classification
- Flask for the web interface

The application processes frames from an uploaded media file or a live webcam feed, detects the hand region, and feeds the cropped image into a trained convolutional neural network (CNN) model.

## Features

- Upload an image or video for prediction
- Use a live webcam stream for real-time classification
- Detect and crop the hand region automatically with MediaPipe
- Display predicted labels and confidence scores
- Train a model automatically if a pretrained model file is not present

## Project Structure

- app.py: Main Flask application, model loading/training logic, prediction endpoints, and webcam streaming
- templates/index.html: Frontend page for the app UI
- static/style.css: Styling for the web interface
- static/script.js: Frontend logic for uploads, webcam mode, and prediction requests
- data/: Training dataset folder with class folders
- uploads/: Temporary folder for uploaded media files
- modelnet_model.h5: Trained model file generated after training

## Tech Stack

- Python 3.10+
- Flask
- OpenCV
- MediaPipe
- TensorFlow / Keras
- NumPy
- HTML, CSS, JavaScript

## Installation

1. Create and activate a Python virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

2. Install the required dependencies:
   ```bash
   pip install flask opencv-python mediapipe tensorflow keras numpy
   ```

3. Prepare the dataset:
   - Place your training images under the data/ directory
   - Create one subfolder per class label
   - Example:
     ```text
     data/
       hello/
       thanks/
       yes/
     ```

## Running the Application

Start the Flask server:

```bash
python app.py
```

Then open:

```text
http://127.0.0.1:5000/
```

## Docker Support

This project includes a Docker setup for easier deployment.

### Build and run with Docker Compose

```bash
docker compose up --build
```

Then open:

```text
http://localhost:5000/
```

## Model Training Behavior

On startup, the app checks for a pretrained model file named modelnet_model.h5.

- If the model file exists, it loads it.
- If it does not exist, it trains a new CNN model from the dataset folder in data/.

The training pipeline uses image augmentation and validation splitting.

## Usage

1. Open the web app in your browser.
2. Choose either Upload or Live Webcam mode.
3. Upload an image/video or allow webcam access.
4. Click Translate to see the predicted sign label.

## Notes

- The app uses a single-hand detection approach, so the clearest results are achieved when one hand is visible and well lit.
- For best accuracy, use a dataset with consistent background lighting and clear hand shapes.
- The webcam mode requires browser permission to access your camera.

## License

This project is intended for educational and experimental use.
