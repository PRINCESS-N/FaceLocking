# Face Recognition & Face Locking System

A CPU-friendly multi-face recognition and tracking system using OpenCV, MediaPipe FaceMesh, and ArcFace ONNX embeddings.

## Features

- ✅ **Face Enrollment** - Register new users with multiple samples
- ✅ **Real-time Multi-face Recognition** - Identify multiple faces simultaneously
- ✅ **Face Locking** - Identity-based tracking and persistence
- ✅ **Action Detection** - Detect blinks, smiles, and head movements
- ✅ **Behavior Logging** - Timeline recording of user actions
- ✅ **CPU Optimized** - Runs efficiently without GPU requirements

## Overview

This system demonstrates the evolution from simple face recognition to intelligent face tracking. It not only identifies individuals but also maintains persistent tracking of selected identities and monitors their behavior over time.

## Processing Pipeline

```
Camera → Haar Face Detection → FaceMesh 5-Point Landmarks → Face Alignment (112×112) → ArcFace ONNX Embedding → Cosine Similarity Matching → Face Locking → Action Detection → History Logging
```

## Requirements

- **Python 3.12+**
- **opencv-python**
- **numpy**
- **onnxruntime**
- **mediapipe**

### Installation

```bash
pip install opencv-python numpy onnxruntime mediapipe
```

## Project Structure

```
FaceLocking1/
│
├── data/
│   ├── enroll/                # Raw enrollment images
│   └── db/                    # Face embedding database (face_db.npz)
│
├── models/
│   └── embedder_arcface.onnx  # ArcFace ONNX embedding model
│
├── src/
│   ├── camera.py              # Camera interface
│   ├── detect.py              # Face detection
│   ├── landmarks.py           # 5-point landmark extraction
│   ├── align.py               # Face alignment
│   ├── embed.py               # ArcFace embedding generation
│   ├── enroll.py              # Face enrollment module
│   ├── recognize.py           # Multi-face recognition
│   ├── evaluate.py            # Recognition evaluation
│   ├── haar_5pt.py            # Haar cascade + 5-point landmarks
│   ├── config.py              # 🔒 Face Lock settings
│   ├── face_lock.py           # 🔒 Locking & tracking logic
│   ├── action_detection.py    # 😊 Blink, smile, head movement detection
│   └── history_logger.py      # 📝 Action history recording
│
├── main_lock.py               # 🚀 Face Locking system runner
├── init_projects.py           # Project structure initializer
└── README.md
```

## Usage Guide

### Part 1 — Face Enrollment

Register new users for the recognition system:

```bash
python -m src.enroll
```

**Controls:**
- `SPACE` - Capture current frame
- `a` - Auto-capture multiple frames  
- `s` - Save captured embeddings
- `r` - Reset current session
- `q` - Quit

**Output:** Face embeddings are stored in `data/db/face_db.npz`

> **Tip:** More enrollment samples per person improve recognition accuracy.

### Part 2 — Face Recognition

Run real-time multi-face recognition:

```bash
python -m src.recognize
```

**Controls:**
- `q` - Quit
- `r` - Reload database
- `+/-` - Adjust recognition threshold
- `d` - Toggle debug overlay

**Matching Algorithm:** Uses cosine distance between embeddings:
```
distance = 1 - cosine_similarity(embedding, db_embedding)
```

### Part 3 — Face Locking & Behavior Tracking

Advanced identity-based tracking with action detection:

```bash
python main_lock.py
```

#### How Face Locking Works

1. **Recognition Mode** - System analyzes all faces normally
2. **Lock Mode** - When target identity appears, system locks onto that person
3. **Tracking** - Maintains lock even during brief recognition failures
4. **Action Detection** - Monitors facial movements while locked
5. **Logging** - Records timeline of detected actions

#### Configuration

Edit `src/config.py` to customize:
- `TARGET_IDENTITY` - Name to track (must match enrolled name)
- `LOCK_THRESHOLD` - Recognition confidence threshold (default: 0.6)
- `MAX_LOST_FRAMES` - Frames before lock release (default: 30)
- `MOVEMENT_THRESHOLD` - Head movement sensitivity (default: 8)
- `SMILE_WIDTH_THRESHOLD` - Smile detection threshold (default: 40)
- `BLINK_EAR_THRESHOLD` - Blink detection threshold (default: 3)

#### Detected Actions

| Action | Detection Method |
|--------|------------------|
| Move Left | Nose X coordinate decreases |
| Move Right | Nose X coordinate increases |
| Blink | Eye landmark vertical distance shrinks |
| Smile | Mouth corner distance increases |

#### Action History

When a face is locked, the system automatically creates a history file:
```
<name>_history_<timestamp>.txt
```

Each entry contains:
- Timestamp
- Action type  
- Description (if applicable)


## Technical Details

### Face Locking States

| State | Description |
|-------|-------------|
| **Recognition Mode** | All faces are analyzed normally |
| **Locked Mode** | Only the selected identity is tracked |

The lock mechanism maintains persistence even during brief recognition failures and only releases if the target face disappears for the configured number of frames.

### Action Detection Algorithms

The system uses simple, explainable heuristics for action detection:

- **Head Movement**: Tracks nose tip X-coordinate changes
- **Blink Detection**: Monitors eye aspect ratio (EAR) changes  
- **Smile Detection**: Measures mouth corner distance variations

These approaches prioritize explainability and real-time performance over complex machine learning models.

## Getting Started

1. **Install Dependencies**
   ```bash
   pip install opencv-python numpy onnxruntime mediapipe
   ```

2. **Initialize Project Structure**
   ```bash
   python init_projects.py
   ```

3. **Download Model**
   - Place `embedder_arcface.onnx` in the `models/` directory

4. **Enroll Faces**
   ```bash
   python -m src.enroll
   ```

5. **Configure Target Identity**
   - Edit `src/config.py` to set `TARGET_IDENTITY`

6. **Run Face Locking System**
   ```bash
   python main_lock.py
   ```

## Results

This project demonstrates the evolution from basic face recognition to an intelligent face tracking system that:

- **Identifies** individuals with high accuracy
- **Tracks** specific identities persistently over time  
- **Monitors** facial behaviors and actions
- **Logs** comprehensive activity timelines

The system showcases practical computer vision applications using CPU-optimized algorithms suitable for real-world deployment.

## License

This project is provided for educational and research purposes.