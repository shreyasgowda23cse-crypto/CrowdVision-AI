# CrowdVision AI – Real-Time Crowd Analysis & Stampede Risk Estimation

An AI-powered crowd monitoring system designed to analyse crowd density, track individual movement, and estimate potential stampede risks using computer vision and deep learning.

## Overview

CrowdVision AI aims to improve crowd safety by analysing video footage and identifying potentially dangerous crowd conditions.

The system combines computer vision and deep learning techniques to process crowd footage, track movement patterns, and support early risk detection.

## Key Features

- **Crowd Detection:** Analyse video frames to identify people in crowded environments.
- **Object Tracking:** Track detected individuals across frames.
- **Crowd Density Analysis:** Estimate crowd concentration and movement.
- **Movement Analysis:** Study crowd movement patterns.
- **Stampede Risk Estimation:** Use temporal movement information to estimate potential crowd-risk conditions.
- **Web Interface:** React-based interface for interacting with the system.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Backend | Python, Flask |
| Object Detection | YOLO |
| Object Tracking | DeepSORT |
| Deep Learning | LSTM |
| Computer Vision | OpenCV |

## System Architecture

```mermaid
flowchart TD
    A[Video Input / CCTV Footage] --> B[Frame Extraction]
    B --> C[YOLO Object Detection]
    C --> D[DeepSORT Object Tracking]
    D --> E[Crowd Feature Extraction]
    E --> F[LSTM Movement Analysis]
    F --> G[Stampede Risk Estimation]
    G --> H[Flask Backend]
    H --> I[React Dashboard]
```

## How It Works

1. **Video Input:** The system receives crowd footage or video frames.
2. **Frame Processing:** OpenCV processes the incoming frames.
3. **Person Detection:** YOLO identifies people in the frames.
4. **Object Tracking:** DeepSORT maintains tracking identities across frames.
5. **Movement Analysis:** Extracted information is used to analyse crowd movement.
6. **Risk Estimation:** LSTM-based temporal analysis supports crowd-risk estimation.
7. **Frontend Integration:** The Flask backend communicates with the React interface.

## Project Structure

Update this section to match your actual folders and filenames.

```text
CrowdVision-AI/
│
├── frontend/
│   └── React application
│
├── backend/
│   ├── Flask application
│   ├── CrowdCounter
│   └── MotionNet
│
├── models/
│   └── Deep learning models
│
├── README.md
└── requirements.txt
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd CrowdVision-AI
```

### 2. Backend Setup

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows**
```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the Flask backend using your actual application entry point.

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

## Applications

- Public event crowd monitoring
- Stadium and concert safety
- Crowd congestion analysis
- Public gathering surveillance
- Early identification of potentially dangerous crowd conditions

## Future Improvements

- Real-time CCTV stream integration
- Improved crowd-density estimation
- More robust risk prediction
- Alert and notification system
- Deployment for large-scale crowd monitoring

## Author

**Shreyas Gowda S M**

Computer Science and Engineering

[GitHub](https://github.com/shreyasgowda23cse-crypto) | [LinkedIn](https://linkedin.com/in/shreyas-gowda-s-m-04b18a395)

---

*CrowdVision AI – Towards safer and smarter crowd management.*
