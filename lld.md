# Low-Level Design (LLD) - Human Detector App

## 1. Component Details

### 1.1 HumanDetector.jsx

**Location**: `src/components/HumanDetector.jsx`

**State Variables**:
- `webcamRef` - Ref to access Webcam component and video element
- `model` - TensorFlow.js COCO-SSD model instance
- `detections` - Array of person detections from model
- `alert` - Toggles alert banner visibility
- `humanCount` - Number of humans currently detected
- `logs` - Array of detection log entries
- `alertPlayed` - Prevents voice alert from repeating
- `photoTaken` - Prevents multiple screenshots per session

**useEffects**:
1. **Model Loading**: Runs once on mount, loads `cocoSsd.load()` asynchronously
2. **Detection Interval**: Runs once on mount, sets 300ms interval to call `detect()`, cleanup clears interval

**Detection Function `detect()`** (lines 39-86):
- Checks model loaded and video readyState === 4
- Calls `model.detect(video)` and filters for `class === "person"`
- Updates `humanCount` and `detections`
- If persons > 0: enables alert, plays voice alert once, takes snapshot once, adds log entry
- If no persons: resets alert, alertPlayed, photoTaken flags
- Message: "Human detected!" (single) or "Danger! N humans detected" (multiple)

**Voice Alert `playVoiceAlert()`** (lines 29-37):
- Uses Web Speech API `SpeechSynthesisUtterance`
- Text: "Warning! Human detected"
- Pitch: 1.2, Rate: 1, Volume: 1, Lang: "en-US"

**Render Output**: Centered layout with header, human count, status indicators (green/orange/red boxes depending on count), webcam with bounding boxes, alert banner (bell icon + "Human Detected!" with Framer Motion animation), and scrollable logs panel with timestamps and snapshots.

### 1.2 BoundingBox.jsx

**Location**: `src/components/BoundingBox.jsx`

**Props**: `box` (object with left, top, width, height), `label` (string class name)

**Style**: Absolute positioned div with red 3px border, places box at top/left with given dimensions, `pointerEvents: "none"`

**Render**: Outer div with red border, inner span with red background and white label text positioned above box top ("-25px").

## 2. Detection Logic Flow

**Complete Detection Cycle** (every 300ms):
1. Check model loaded and webcam ready
2. Get predictions from `model.detect(video)`
3. Filter to persons only (`p.class === "person"`)
4. Update state: detections, humanCount
5. If persons > 0:
   - Enable alert banner
   - Play voice alert once (if !alertPlayed)
   - Take screenshot once (if !photoTaken)
   - Add log entry with timestamp, message, image
6. If no persons: reset alert, alertPlayed, photoTaken

**State Reset Conditions** (when humans disappear):
- `alertPlayed` resets to false
- `photoTaken` resets to false
- Allows fresh alerts/snapshots on next human detection

**Snapshot Capture**:
- Method: `webcamRef.current.getScreenshot()`
- Format: jpeg (configured in Webcam component)
- Storage: base64 data URL in logs state
- Frequency: one per detection session until humans disappear/reappear

**Log Entry Structure**:
```javascript
{
  time: "HH:MM:SS" (local time),
  message: "Human detected!" or "Danger! N humans detected",
  image: "data:image/jpeg;base64,..." base64 string | undefined
}
```

## 3. Styling Specifications

**Color Palette**:
- Primary Red: `#ff006a` — alerts, borders, headers, labels
- Safe Green: `#4CAF50` — "SAFE" status box
- Warning Orange: `orange` — single human status
- Danger Red: `#d00000` — multiple humans status
- Log Background: `#ffe6f0` — light pink panel
- Log Text: `#ff006a` — red headers
- White: contrast on colored boxes

**Typography**:
- Headers: 24px or 20px with fontWeight: bold
- Count display: 24px bold red
- Log entries: default paragraph
- BoundingBox labels: 14px on colored spans

**Layout**:
- Main Container: textAlign: "center"
- Webcam: position: "relative", display: "inline-block"
- Bounding Boxes: Absolute positioning within webcam
- Status Boxes: Centered, fixed width (260-330px), margin: "0 auto"
- Alert Banner: inline-flex, gap "10px", marginTop 20px
- Logs Panel: width "550px", auto margins, left-aligned text, scroll overflow (250px height)

**Responsive**: Fixed dimensions, centered alignment with margin: "0 auto"

## 4. Error Handling

- Model loading: if fails, model stays null, detection guarded by `if (model && ...)` check
- Webcam: readyState === 4 check ensures video ready, skips cycle if not
- Speech synthesis: no try/catch, single failure leaves flag set
- Screenshot: no error handling, broken image in logs possible
- PhotoTaken flag prevents repeated attempts in same session

## 5. Performance Considerations

- Detection frequency: 300ms ≈ 3 FPS balance
- Memory: logs array grows indefinitely, screenshots are base64 (could accumulate), single model instance
- Re-renders: state updates trigger React re-renders, logs.map() and detections.map() each cycle
- Browser: requires Web Speech API, WebRTC, WebGL2 optimal for TensorFlow.js, ES module type