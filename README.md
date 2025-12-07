# 👤 Face Recognition System

A real-time face recognition application built with **OpenCV**, **MediaPipe**, and **LBPH (Local Binary Patterns Histograms)** algorithm. This system allows you to capture face images, train a machine learning model, and perform live face recognition through your webcam.

---

## 📋 Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Detailed Usage](#detailed-usage)
- [How It Works](#how-it-works)
- [Project Architecture](#project-architecture)
- [Tips & Best Practices](#tips--best-practices)
- [Troubleshooting](#troubleshooting)
- [Technologies Used](#technologies-used)
- [Future Enhancements](#future-enhancements)

---

## ✨ Features

✅ **Real-time Face Detection** - Uses MediaPipe Face Mesh for robust face detection  
✅ **Webcam Integration** - Live video feed processing with OpenCV  
✅ **Face Cropping & Storage** - Automatically extracts and saves face regions  
✅ **Machine Learning Training** - LBPH algorithm for face recognition model training  
✅ **Live Recognition** - Real-time identification with confidence scores  
✅ **Easy Workflow** - Simple 3-step process: Capture → Train → Predict  
✅ **Label Mapping** - JSON-based person name mapping for easy identification  

---

## 📁 Project Structure

```
mediaPipe/
├── capture_pics.py          # Data collection script
├── train_model.py           # Model training script
├── predict_face.py          # Real-time face recognition script
├── README.md                # Project documentation
├── dataset/                 # (Auto-created) Training data folder
│   ├── person1/
│   │   ├── 0.jpg
│   │   ├── 1.jpg
│   │   └── ...
│   ├── person2/
│   │   ├── 0.jpg
│   │   └── ...
│   └── ...
├── models/                  # (Auto-created) Trained models folder
│   ├── lbph_model.xml       # Trained LBPH model
│   └── label_map.json       # Name-to-ID mapping
└── mediapenv/               # Virtual environment
```

---

## 📦 Prerequisites

- **Python 3.7+** (recommended: Python 3.10+)
- **Webcam** (built-in or external)
- **OpenCV** with face recognition support
- **MediaPipe** library
- **NumPy** for numerical operations

---

## 🚀 Installation

### 1. Clone or Navigate to Project Directory

```bash
cd /path/to/mediaPipe
```

### 2. Create and Activate Virtual Environment

**On Linux/macOS:**
```bash
python3 -m venv mediapenv
source mediapenv/bin/activate
```

**On Windows:**
```bash
python -m venv mediapenv
mediapenv\Scripts\activate
```

### 3. Install Required Packages

```bash
pip install --upgrade pip
pip install opencv-python opencv-contrib-python mediapipe numpy
```

**Verify Installation:**
```bash
python -c "import cv2; import mediapipe; print('All dependencies installed successfully!')"
```

---

## ⚡ Quick Start

### Step 1: Capture Face Images

```bash
python capture_pics.py
```

**Instructions:**
- Enter your name when prompted
- Position your face in front of the webcam
- The system will automatically detect and crop your face
- Images are saved to `dataset/your_name/`
- Press **Q** to stop capturing (100-200 images recommended per person)

### Step 2: Train the Model

```bash
python train_model.py
```

**What happens:**
- Loads all images from the `dataset/` folder
- Trains the LBPH face recognizer
- Saves trained model to `models/lbph_model.xml`
- Creates label mapping in `models/label_map.json`
- Training completes in seconds (depending on dataset size)

### Step 3: Run Face Recognition

```bash
python predict_face.py
```

**Features:**
- Real-time face detection and recognition
- Displays person's name with confidence score
- Press **Q** to exit the application

---

## 📖 Detailed Usage

### 📸 `capture_pics.py` - Data Collection

**Purpose:** Collect training images for face recognition

**Workflow:**
1. Reads from webcam (flipped for mirror effect)
2. Detects faces using MediaPipe Face Mesh
3. Draws green bounding box around detected face
4. Crops face region and saves as JPEG
5. Saves images in `dataset/{name}/` directory

**Key Parameters:**
- `max_num_faces=1` - Detects up to 1 face per frame
- `refine_landmarks=True` - Uses refined facial landmarks
- `min_detection_confidence=0.5` - Minimum confidence threshold
- `min_tracking_confidence=0.5` - Minimum tracking threshold

**Example Session:**
```
Enter your name: Alice
# Webcam opens, position face in frame
# Press Q after collecting sufficient images
Saved 150 images to dataset/Alice
```

---

### 🤖 `train_model.py` - Model Training

**Purpose:** Train LBPH face recognizer on collected images

**Process:**
1. Scans all subdirectories in `dataset/`
2. Each directory represents one person
3. Loads all JPEG images as grayscale
4. Assigns numeric labels to each person
5. Trains LBPH recognizer on the dataset
6. Saves model and label mapping

**Output Files:**
- `models/lbph_model.xml` - Binary model file (~2-5 MB)
- `models/label_map.json` - JSON mapping:
  ```json
  {
    "0": "Alice",
    "1": "Bob",
    "2": "Charlie"
  }
  ```

**Important Notes:**
- Requires minimum 5-10 images per person for reasonable accuracy
- More training images = Better accuracy
- Training is fast (usually <5 seconds)

---

### 🎯 `predict_face.py` - Real-time Recognition

**Purpose:** Identify faces in real-time webcam feed

**Features:**
- Loads pre-trained LBPH model
- Loads label mapping from JSON
- Detects faces in webcam feed
- Predicts identity with confidence score
- Displays results in real-time overlay

**Display Information:**
- **Person Name:** Detected identity
- **Confidence Score:** Lower is better (0-100, where 0 is perfect match)

**Typical Confidence Ranges:**
- 0-50: High confidence match
- 50-100: Moderate confidence match
- 100+: Low confidence (likely unknown person)

---

## 🧠 How It Works

### Face Detection Pipeline

```
Webcam Frame
    ↓
MediaPipe Face Mesh Detection
    ↓
Extract Facial Landmarks (468 points)
    ↓
Calculate Bounding Box
    ↓
Crop Face Region
    ↓
Convert to Grayscale (for LBPH)
    ↓
LBPH Feature Extraction & Matching
    ↓
Output: Person Identity + Confidence
```

### MediaPipe Face Mesh

- **468 facial landmarks** detected per face
- Provides 3D coordinates (x, y, z)
- Robust against lighting, angle, and scale variations
- Processes at ~30 FPS on modern hardware

### LBPH Algorithm

**Local Binary Patterns Histograms:**
- Compares local texture patterns on the face
- Divides face into regions and extracts texture patterns
- Creates histogram for each region
- Calculates chi-squared distance between patterns
- Fast and lightweight compared to deep learning methods

**Advantages:**
- ✅ Fast training and prediction
- ✅ Low memory footprint
- ✅ Works well with limited data
- ✅ Robust to lighting changes

**Limitations:**
- ⚠️ Lower accuracy than deep learning methods
- ⚠️ Sensitive to face angle/rotation
- ⚠️ Requires good image quality

---

## 🏗️ Project Architecture

### Data Flow Diagram

```
PHASE 1: DATA COLLECTION
┌─────────────────────────┐
│   Webcam Input          │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   MediaPipe Detection   │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Face Cropping         │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Save to dataset/      │
└─────────────────────────┘

PHASE 2: MODEL TRAINING
┌─────────────────────────┐
│   Load Dataset          │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Train LBPH Model      │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Save Model Files      │
└─────────────────────────┘

PHASE 3: RECOGNITION
┌─────────────────────────┐
│   Webcam Input          │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Load Model & Labels   │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Detect Face           │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Predict Identity      │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│   Display Result        │
└─────────────────────────┘
```

---

## 💡 Tips & Best Practices

### For Better Accuracy:

1. **Capture Diverse Images**
   - Different lighting conditions
   - Various angles (left, right, front, slightly up/down)
   - Different distances from camera
   - With and without accessories

2. **Quality Over Quantity**
   - Ensure faces are clearly visible
   - Avoid blurry images
   - Remove images where face detection failed
   - Aim for 100-200 images per person minimum

3. **Training Data Balance**
   - Collect similar number of images per person
   - Avoid bias towards one person
   - Equal representation improves accuracy

4. **Environment Setup**
   - Use consistent lighting during capture
   - Minimize shadows on face
   - Use neutral background
   - Keep camera steady

5. **Real-time Recognition**
   - Position face clearly in frame
   - Maintain reasonable distance from camera
   - Use similar lighting as training data
   - Allow 1-2 seconds for detection

### Optimization Tips:

```bash
# Clear old dataset before collecting new data
rm -rf dataset/

# Keep only high-quality images
# Manually verify captured images before training

# Retrain model after adding new people
python train_model.py

# Test on specific images
# Modify predict_face.py to test on saved images
```

---

## 🔧 Troubleshooting

### Issue: Webcam not detected

**Solution:**
```bash
# Check available cameras
python -c "import cv2; print(cv2.VideoCapture(0).isOpened())"

# Try camera index 1 instead of 0
# Edit the script and change: cap = cv2.VideoCapture(0) to cv2.VideoCapture(1)
```

### Issue: "No module named 'mediapipe'"

**Solution:**
```bash
# Ensure virtual environment is activated
source mediapenv/bin/activate

# Install mediapipe
pip install mediapipe
```

### Issue: Low recognition accuracy

**Solutions:**
- Collect more training images (aim for 200+)
- Improve lighting conditions
- Retrain the model
- Ensure faces are clearly visible during capture

### Issue: Model file not found during prediction

**Solution:**
```bash
# Make sure you've run train_model.py first
python train_model.py

# Verify model files exist
ls -la models/
```

### Issue: Slow performance

**Solutions:**
- Reduce frame resolution in video capture
- Use a faster computer/GPU
- Reduce `min_detection_confidence` (faster but less accurate)

---

## 🛠️ Technologies Used

| Technology | Purpose | Version |
|-----------|---------|---------|
| **Python** | Programming language | 3.7+ |
| **OpenCV** | Computer vision framework | 4.x |
| **MediaPipe** | Face detection & landmarks | Latest |
| **NumPy** | Numerical computations | Latest |
| **LBPH** | Face recognition algorithm | Built-in OpenCV |

---

## 🚀 Future Enhancements

### Potential Improvements:

1. **Deep Learning Integration**
   - Replace LBPH with CNN-based face recognition
   - Use pre-trained models (FaceNet, VGGFace)
   - Improve accuracy to 99%+

2. **Advanced Features**
   - Emotion detection using MediaPipe
   - Face attribute analysis (age, gender)
   - Liveness detection (prevent spoofing)
   - Multi-face recognition simultaneously

3. **Performance Optimization**
   - GPU acceleration for faster processing
   - Model quantization for edge devices
   - Batch processing for multiple frames

4. **User Interface**
   - GUI application (PyQt/Tkinter)
   - Web interface (Flask/FastAPI)
   - Mobile app integration

5. **Database Integration**
   - Store results in database
   - Track attendance/visits
   - Generate reports

6. **Security Features**
   - Encryption of model files
   - Secure face database
   - Access control

---

## 📝 License

This project is provided as-is for educational purposes. Feel free to modify and distribute as needed.

---

## 👨‍💼 Author

Created as part of **Year 3 Intelligent Robotics Project**

---

## 📞 Support & Feedback

For issues, questions, or suggestions, please refer to the troubleshooting section or modify the scripts as needed for your use case.

---

## 📚 Additional Resources

- [OpenCV Face Recognition Documentation](https://docs.opencv.org/master/dd/d65/classcv_1_1face_1_1LBPHFaceRecognizer.html)
- [MediaPipe Face Mesh Guide](https://developers.google.com/mediapipe/solutions/vision/face_detector)
- [LBPH Algorithm Explanation](https://en.wikipedia.org/wiki/Local_binary_patterns)
- [OpenCV Tutorials](https://docs.opencv.org/master/d9/df8/tutorial_root.html)

---

**Happy Face Recognition! 🎉**

