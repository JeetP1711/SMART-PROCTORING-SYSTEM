# Smart Proctoring System

A design for *Proctoring-as-a-Service*: an AI monitoring service that any online exam platform could add through a REST API and a JavaScript SDK.

> **Status: concept.** This repository holds the system design. No code has been published here yet.

## Problem

Online exams are hard to supervise. Building proctoring in-house is expensive, and most platforms only need it as a feature.

## Proposed capabilities

- Exam session creation and management
- Face detection, and detection of more than one person
- Head movement and gaze tracking
- Phone and prohibited object detection
- Audio anomaly detection
- Violation scoring and a report for each session
- API key authentication and usage-based billing

## Architecture

```mermaid
flowchart TD
    A[Exam platform] -->|SDK or API| B[API gateway]
    B --> C{Valid API key?}
    C -->|No| X[Reject]
    C -->|Yes| D[Create exam session]
    D --> E[Capture webcam and audio]
    E --> F[Proctoring engine]
    F --> G[Face and person checks]
    F --> H[Gaze and head movement]
    F --> I[Object detection]
    F --> J[Audio analysis]
    G & H & I & J --> K[Violation scoring]
    K --> L[(Session store)]
    L --> M[Report and admin dashboard]
```

## Proposed stack

| Layer | Technology |
| --- | --- |
| Frontend | React or Next.js |
| Backend | Node.js or FastAPI |
| Computer vision | Python, OpenCV, MediaPipe, YOLO |
| Streaming | WebRTC |
| Database | PostgreSQL |
| Authentication | JWT and API keys |

## Design considerations

- **Privacy:** candidates should give consent, and recordings should be kept only as long as needed.
- **Fairness:** a flag is a prompt for human review, never an automatic verdict.

---

Built by [Jeet Patel](https://github.com/JeetP1711)
