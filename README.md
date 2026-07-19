# Hand Tracker (MediaPipe Tasks - Python 3.13)

## Overview

A real-time hand tracking application built with **OpenCV** and
**MediaPipe Tasks**. It detects up to two hands from a webcam, draws the
hand skeleton, displays a bounding box, identifies the left/right hand,
and counts the number of raised fingers.

## Features

-   Real-time webcam hand tracking
-   Automatic download of the `hand_landmarker.task` model
-   Detects up to 2 hands
-   Draws 21 hand landmarks
-   Draws hand skeleton connections
-   Displays a bounding box around each hand
-   Shows Left/Right hand label
-   Counts raised fingers (ZERO to FIVE)
-   Press **ESC** to exit safely

## Project Structure

``` text
project/
│── hand_tracker.py
│── README.md
└── hand_landmarker.task   (downloaded automatically if missing)
```

## Requirements

-   Python 3.13
-   OpenCV
-   NumPy
-   MediaPipe

Install dependencies:

``` bash
pip install opencv-python numpy mediapipe
```

## How to Run

``` bash
python hand_tracker.py
```

If `hand_landmarker.task` is not found, the program downloads it
automatically.

## Controls

-   **ESC** → Exit the application

## Output

The application displays: - Live webcam feed - Hand landmarks - Hand
skeleton - Magenta bounding box - Left/Right hand label - Finger count
(ZERO, ONE, TWO, THREE, FOUR, FIVE)

## Technologies Used

-   Python 3.13
-   OpenCV
-   MediaPipe Tasks API
-   NumPy

## Author

**Karan Soni**

## License

This project is intended for learning, experimentation, and educational
purposes.
