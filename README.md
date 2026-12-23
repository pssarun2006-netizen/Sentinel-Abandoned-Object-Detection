# Sentinel - Abandoned Object Detection

### AI-Powered Video Surveillance Assistance using Computer Vision

Sentinel is a deep learning-based project designed to detect and track people and bags in video footage and identify potentially abandoned luggage using a timer-based alert mechanism.

## Overview

The system uses YOLO for object detection, ByteTrack for object tracking, and OpenCV for video processing. Bags that remain stationary for a configured duration without a person detected nearby are flagged as potentially abandoned.

## Features

- Person and bag detection
- Multi-object tracking
- Timer-based abandoned bag identification
- Visual alerts on detected bags
- Annotated video output

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| YOLO | Object Detection |
| OpenCV | Video Processing |
| ByteTrack | Object Tracking |
| Google Colab | Development Environment |

## Workflow

1. Load input video.
2. Detect people and bags using YOLO.
3. Track objects using ByteTrack.
4. Analyze bag movement and nearby people.
5. Generate alerts for potentially abandoned bags.
6. Display processed video.

## How to Run

1. Open the notebook in Google Colab.
2. Install required dependencies.
3. Upload a sample video.
4. Run the notebook cells.
5. View the annotated output video.

## Limitations

- Detection depends on video quality.
- Person-bag association uses a simple distance heuristic.
- The prototype does not confirm actual bag ownership.
- Real-time CCTV deployment is not implemented.

## Future Scope

- Improved ownership association
- Real-time CCTV integration
- Notification-based alerts
- Improved detection accuracy

## Project Type

Academic Deep Learning and Computer Vision Project.
