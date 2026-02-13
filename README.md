# Face Recognition System

A real-time face detection and recognition system built with OpenCV and Python. This project uses the LBPH (Local Binary Patterns Histograms) face recognizer to identify people through a webcam feed.

## Features

- **Live Face Detection**: Real-time face detection using Haar Cascade classifiers
- **Face Recognition**: Identifies known faces with confidence scoring
- **Multi-frame Verification**: Confirms identities across multiple frames to reduce false positives
- **Training Pipeline**: Easy-to-use scripts for capturing and training face data
- **Flexible Labeling**: Label faces during live capture sessions

## Project Structure

```
.
├── capture_face.py           # Capture face images for a single person
├── label_faces_live.py       # Label multiple people's faces in real-time
├── train_faces.py            # Train the recognition model from dataset
├── face_detect.py            # Basic face detection (no recognition)
├── face_detectv1_0.py        # Face recognition v1.0
├── face_detectv2_0.py        # Face recognition v2.0 (enhanced)
├── opencv_test.py            # Test OpenCV installation
├── test_cam.py               # Test camera connection
├── face_model.yml            # Trained model file (generated)
└── dataset/                  # Face image dataset (generated)
    ├── person1/
    ├── person2/
    └── ...
```

## Prerequisites

- Python 3.7+
- OpenCV with contrib modules
- Webcam/camera

## Installation

1. **Install required packages**:
```bash
pip install opencv-contrib-python numpy
```

2. **Test your setup**:
```bash
# Test OpenCV installation
python opencv_test.py

# Test camera
python test_cam.py
```

## Usage

### Step 1: Collect Face Data

**Option A: Single Person Capture**

1. Edit `capture_face.py` and change the name variable:
```python
name = "your_name"  # Change this to the person's name
```

2. Run the capture script:
```bash
python capture_face.py
```

3. Press **SPACE** to capture images (aim for 50 images with varied angles and expressions)
4. Press **Q** to quit

**Option B: Multi-Person Live Labeling**

1. Edit `label_faces_live.py` to configure keyboard shortcuts:
```python
LABELS = {
    ord('j'): "jed",
    ord('a'): "alice",
    # Add more people as needed
}
```

2. Run the labeling script:
```bash
python label_faces_live.py
```

3. Press the assigned key when the person's face is visible
4. Collect 50 images per person

### Step 2: Train the Model

```bash
python train_faces.py
```

This will:
- Process all images in the `dataset/` folder
- Create a `face_model.yml` file with the trained model
- Print the label mapping (copy this for the next step)

### Step 3: Run Face Recognition

**Basic Version (v1.0)**:
```bash
python face_detectv1_0.py
```

**Enhanced Version (v2.0)** - Recommended:
```bash
python face_detectv2_0.py
```

1. Update the `label_map` dictionary in your chosen script with the output from training:
```python
label_map = {
    0: "Nell",
    1: "charli",
    2: "henry",
    # ... etc
}
```

2. Run the recognition script
3. Press **Q** to quit

## Version Differences

### face_detectv1_0.py
- Basic face recognition
- Simple confidence threshold (< 80)
- Immediate name display

### face_detectv2_0.py (Recommended)
- **Multi-frame verification**: Requires 5 consistent frames before confirming identity
- **Tunable confidence threshold**: Default 50 (lower = stricter)
- **Color-coded feedback**:
  - 🟢 Green: Confirmed identity
  - 🟡 Yellow: Verifying identity
  - 🔴 Red: Unknown person
- **Debug output**: Prints confidence scores for threshold tuning

## Configuration

### Adjusting Recognition Accuracy (v2.0)

In `face_detectv2_0.py`, tune these parameters:

```python
REQUIRED_CONSISTENT_FRAMES = 5  # Frames needed to confirm (higher = more stable)
CONFIDENCE_THRESHOLD = 50       # Recognition threshold (lower = stricter)
```

**Confidence Threshold Guide**:
- 40-50: Very strict (fewer false positives, may miss some known faces)
- 50-60: Balanced (recommended starting point)
- 60-80: Lenient (more detections, more false positives)

### Camera Settings

If you have multiple cameras, change the camera index:
```python
cap = cv2.VideoCapture(0)  # Change 0 to 1, 2, etc.
```

### Performance Optimization

To improve FPS, adjust the resize factor in detection scripts:
```python
small_gray = cv2.resize(gray, (0, 0), fx=0.5, fy=0.5)  # Reduce for faster processing
```

## Tips for Best Results

### Data Collection
- Capture 50+ images per person
- Include varied angles (front, left, right, up, down)
- Include different expressions (neutral, smiling, etc.)
- Use good lighting conditions
- Ensure only one face is visible when capturing

### Recognition Accuracy
- Ensure good lighting during recognition
- Face the camera directly for best results
- Maintain a reasonable distance from camera
- Retrain the model if adding new people

## Troubleshooting

**Camera won't open**:
- Check camera permissions
- Try different camera indices (0, 1, 2)
- Run `test_cam.py` to verify camera access

**Poor recognition accuracy**:
- Collect more training images (100+ recommended)
- Adjust `CONFIDENCE_THRESHOLD` in v2.0
- Improve lighting conditions
- Retrain with more varied images

**"Unknown" for known faces**:
- Lower the `CONFIDENCE_THRESHOLD` (try 60-70)
- Collect more training data
- Check that label_map matches the trained model

**ModuleNotFoundError**:
- Install opencv-contrib-python: `pip install opencv-contrib-python`
- Don't use regular opencv-python (missing face recognition module)

## Technical Details

- **Face Detection**: Haar Cascade Classifier (haarcascade_frontalface_default.xml)
- **Face Recognition**: LBPH (Local Binary Patterns Histograms)
- **Image Processing**: Grayscale conversion for optimal detection
- **Performance**: Real-time processing with optional frame resizing

## License

This project is open source and available for educational purposes.

## Contributing

Feel free to fork this project and submit pull requests for improvements!

## Acknowledgments

- Built with OpenCV
- Uses Haar Cascade classifiers for face detection
- LBPH algorithm for face recognition
