# Product Requirements Document (PRD) - Human Detector App

## 1. Product Overview
Human Detector App - Real-time AI-powered human detection surveillance app. Uses TensorFlow.js + COCO-SSD model to detect humans via webcam, with bounding boxes, voice alerts, and detection logging.

## 2. Target Audience
Security personnel, developers learning browser AI, researchers, general users.

## 3. Functional Requirements (FR)

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Access user's webcam for live video | High |
| FR-2 | Load and use COCO-SSD model | High |
| FR-3 | Detect humans (class "person") | High |
| FR-4 | Draw bounding boxes around humans | High |
| FR-5 | Display human count (0, 1, 2+) | High |
| FR-6 | Color-code status: green/orange/red | High |
| FR-7 | Play voice alert "Warning! Human detected" first time | High |
| FR-8 | Capture snapshot when human first detected | High |
| FR-9 | Maintain detection logs with timestamp + snapshot | High |
| FR-10 | Reset state when no humans detected | High |
| FR-11 | Display log entries with time and message | Medium |
| FR-12 | Show alert banner with bell icon | Medium |
| FR-13 | Use Framer Motion for alert animation | Low |
| FR-14 | Reset state allowing fresh alerts when humans reappear | Medium |

## 4. Non-Functional Requirements (NFR)

| ID | Requirement | Priority |
|----|-------------|----------|
| NFR-1 | Run entirely in browser (no backend) | High |
| NFR-2 | Detection interval ~300ms (~3 FPS) | Medium |
| NFR-3 | Work on modern browsers with webcam | High |
| NFR-4 | Respect privacy - webcam requires permission | High |
| NFR-5 | Voice alert uses Web Speech API (not all browsers) | Medium |
| NFR-6 | Model loading may take 5-15s first time | Medium |
| NFR-7 | Work on desktop and mobile browsers | Medium |
| NFR-8 | No heavy backend - all client-side | High |

## 5. Technical Requirements (TR)

| ID | Requirement | Priority |
|----|-------------|----------|
| TR-1 | Built with React 19 and Vite | High |
| TR-2 | Use @tensorflow-models/coco-ssd ^2.2.3 | High |
| TR-3 | Use @tensorflow/tfjs ^4.22.0 | High |
| TR-4 | Use react-webcam ^7.2.0 | High |
| TR-5 | Use framer-motion ^12.23.24 | Medium |
| TR-6 | Use react-icons ^5.5.0 (FaBell) | Medium |
| TR-7 | ES module syntax ("type":"module") | High |
| TR-8 | ESLint with React Hooks plugin | Medium |
| TR-9 | CSS-based inline styling | Medium |
| TR-10 | Deploy to static hosting (Vite preview) | High |

## 6. User Stories

| US ID | User Story | Acceptance Criteria |
|---------|------------|--------------------|
| US-1 | ...access webcam after permission | - Webcam initializes<br>- Shows 640x480 feed with red border |
| US-2 | ...see humans detected | - Bounding boxes around persons<br>- "person" label<br>- Real-time updates |
| US-3 | ...know how many humans | - Count displays prominently<br>- Updates dynamically<br>- Shows 0, 1, or N |
| US-4 | ...be alerted when human detected | - Red banner with bell icon<br>- Voice "Warning! Human detected" (first time)<br>- Animates with Framer Motion |
| US-5 | ...see status based on count | - 0: green "SAFE — No Human Detected"<br>- 1: orange "Human Detected"<br>- 2+: red "DANGER — Multiple Humans Detected!" |
| US-6 | ...view detection history | - Scrollable "Detection Logs" panel<br>- Each entry: timestamp (HH:MM:SS), message, snapshot thumbnail |
| US-7 | ...have alerts reset when humans leave | - Alert turns off when no humans<br>- Flags reset<br>- Next detection triggers fresh alert/snapshot |

## 7. Acceptance Criteria
- Application loads with Vite dev server
- Webcam initializes after permission
- Model loads asynchronously (console: "Model Loaded!")
- Model detects "person" class from video
- Bounding boxes render correctly around persons
- Human count updates accurately (0, 1, 2+)
- Status color-coding works (green/orange/red)
- Voice alert plays once per detection session
- Snapshot captured and displayed in logs
- Detection logs accumulate with timestamps
- State resets when humans disappear, allowing fresh alerts
- Layout centered, red accent (#ff006a) consistent
- Status boxes have appropriate colors/messages
- Alert banner animates entrance
- Logs panel has scroll with fixed height
- Snapshot thumbnails display (120px width)
- Responsive on desktop browser
- No console errors during normal operation
- Model loading completes within 5-15s
- Detection runs every 300ms interval
- ES module syntax works without errors
- ESLint passes
- Application builds with `vite build`
- Application previews with `vite preview`

## 8. Out of Scope
- Multi-user accounts, remote webcam streaming, historical analytics
- Object types other than "person", confidence threshold adjustment
- Multiple webcam support, cloud storage for snapshots (memory only)
- User profiles, session persistence, admin dashboard
- Export/log download functionality, external system integration

## 9. Dependencies

### External Packages
- @tensorflow-models/coco-ssd ^2.2.3 — Object detection model
- @tensorflow/tfjs ^4.22.0 — ML runtime
- react-webcam ^7.2.0 — Webcam access
- framer-motion ^12.23.24 — UI animations
- react-icons ^5.5.0 — Icon set (FaBell)

### Browser Dependencies
- WebRTC for webcam access
- Web Speech API for voice alerts
- WebGL2 for TensorFlow.js performance
- ES6+ module support

### Dev Dependencies
- vite ^7.2.4 — Build tool
- react ^19.2.0 — UI library
- react-dom ^19.2.0 — DOM renderer
- eslint ^9.39.1 — Linting
- eslint-plugin-react-hooks ^7.0.1 — React Hooks linting
- eslint-plugin-react-refresh ^0.4.24 — Refresh component linting
- @types/react ^19.2.5 — TypeScript types
- @types/react-dom ^19.2.3 — React DOM types

## 10. Success Metrics
Model load time, detection FPS (~3), bounding box accuracy, voice alert reliability, snapshot capture rate. All 13 functional requirements met, all acceptance criteria passed, zero critical bugs, cross-browser compatibility (at least 2 major browsers).