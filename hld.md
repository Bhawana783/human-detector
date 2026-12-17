# High-Level Design (HLD) - Human Detector App

## 1. Overview
The **Human Detector App** is a real-time AI-powered surveillance and monitoring application built with **React** and **Vite**. It uses the **COCO-SSD** deep learning model via **TensorFlow.js** to detect humans through a live webcam feed. The application draws bounding boxes around detected humans, triggers visual and voice alerts, and maintains detection logs with snapshots.

This project demonstrates browser-based AI inference, real-time video processing, and interactive UI behavior without relying on heavy backend systems.

---

## 2. Architecture

### 2.1 Technology Stack
- **Frontend**: React 19 with Vite build tool
- **AI/ML**: TensorFlow.js (^4.22.0) with COCO-SSD model (^2.2.3)
- **UI Components**: Framer Motion (animations), React Icons (bell icon)
- **Webcam**: react-webcam package
- **Styling**: Inline CSS with custom colors and responsive design

### 2.2 High-Level Components
```
src/
├── components/
│   ├── HumanDetector.jsx   (main container component)
│   ├── BoundingBox.jsx     (draws boxes around detections)
│   └── (other UI components: Chat, Footer, Header, etc.)
├── assets/                 (images, icons)
├── App.css / App.jsx       (root application setup)
├── index.css / main.jsx    (entry points)
└── config/                 (api configuration)
```

### 2.3 Data Flow
1. **Model Loading**: `cocoSsd.load()` is called once on component mount (useEffect)
2. **Continuous Detection**: `detect()` function runs every 300ms via `setInterval`
3. **Prediction Processing**:
   - Model detects objects in the video frame
   - Predictions are filtered to only include "person" class
   - Human count is updated state
   - Alert state is triggered if persons > 0
   - Snapshot is taken once per detection session
   - Detection logs are maintained in state array

### 2.4 Key Features Overview
- **Real-time human detection** via webcam
- **Bounding box visualization** around detected humans
- **Human count display** with color-coded status:
  - 🟢 SAFE (0 humans)
  - 🟠 Human Detected (1 human)
  - ⚠️ DANGER (2+ humans)
- **Voice alert** ("Warning! Human detected") plays once per detection session
- **Snapshot capture** stored in detection logs
- **Detection logs** panel showing time-stamped messages and images
- **Alert debouncing** to prevent repeated voice alerts

---

## 3. System Interfaces

### 3.1 Webcam Interface
- **Source**: `react-webcam` Webcam component
- **Video Size**: 640x480 pixels
- **Format**: JPEG screenshots
- **Ref**: `webcamRef` for accessing video element and capturing screenshots

### 3.2 Model Interface
- **Library**: `@tensorflow-models/coco-ssd`
- **Input**: HTMLVideoElement from webcam
- **Output**: Array of predictions with `bbox` [x, y, width, height] and `class` labels
- **Load Time**: Asynchronous model loading on first render

### 3.3 UI Interface
- **Display Area**: Centered webcam with bounding boxes
- **Human Count**: Prominently displayed at top
- **Status Indicators**: Color-coded safe/normal/danger messages
- **Alert Banner**: Bell icon with "Human Detected!" message (animated with Framer Motion)
- **Logs Panel**: Scrollable panel with time-stamped entries and snapshot thumbnails

### 3.4 Alert System
- **Voice Alert**: Web Speech API `speechSynthesis` - plays once per detection session
- **Visual Alert**: Red background banner with bell icon, animated entrance
- **Reset Condition**: States reset when human count goes to 0

---

## 4. State Management

| State Variable | Type | Description | Update Trigger |
|----------------|------|-------------|----------------|
| `model` | `any` | Loaded COCO-SSD model instance | `cocoSsd.load()` completion |
| `detections` | `Array` | Filtered person detections from model | Every 300ms detection cycle |
| `alert` | `boolean` | Whether alert banner should show | When persons > 0 |
| `humanCount` | `number` | Count of detected humans | Every detection cycle |
| `alertPlayed` | `boolean` | Whether voice alert has been played | Once per detection session |
| `photoTaken` | `boolean` | Whether snapshot has been captured | Once per detection session |
| `logs` | `Array` | Detection log entries with time, message, image | On each new snapshot |
| `alertPlayed` | `boolean` | Flag to prevent repeated voice alerts | Manual reset when count goes to 0 |

---

## 5. External Dependencies
- `@tensorflow-models/coco-ssd` - Object detection model
- `@tensorflow/tfjs` - TensorFlow runtime for browser
- `react-webcam` - Webcam access component
- `framer-motion` - Animation library for UI transitions
- `react-icons` - Icon set (FaBell for alerts)

---