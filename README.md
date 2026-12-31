# AI Based Virtual Mouse

Control the computer's mouse with hand gestures and an ordinary webcam. No extra hardware.

![Hand tracking and gesture detection](docs/hand-tracking.png)

## Gestures

| Action | Gesture |
|---|---|
| Move the cursor | Index finger up |
| Left click | Index and middle fingers up, brought together |
| Right click | All five fingers up |
| Scroll | Thumb and index finger up, brought together |

## Features

- Tracks 21 points on the hand in live video
- Works out which fingers are up and how far apart they are
- Smooths the movement, so the cursor doesn't shake
- Maps an area of the camera view to the full screen
- Shows the frame rate on screen

## Design

```mermaid
flowchart LR
    A[Webcam frame] --> B[Find the hand<br/>MediaPipe]
    B --> C[21 hand points]
    C --> D[Which fingers<br/>are up?]
    D -->|Index| E[Move cursor]
    D -->|Index + middle| F[Left click]
    D -->|All five| G[Right click]
    D -->|Thumb + index| H[Scroll]
```

- **Hand detector:** the `handDetector` class wraps MediaPipe. It finds the hand, lists the points, checks the fingers and measures distances.
- **Mouse control:** the main loop turns the gesture into a mouse action with AutoPy. A click counts when two fingertips are less than 40 pixels apart.

## Tech stack

Python, OpenCV, MediaPipe, AutoPy, NumPy

## Run it

```bash
pip install opencv-python mediapipe autopy numpy
python Code.py
```

You need a webcam and good light.

## Demo and slides

- Videos: [demo 1](https://youtu.be/NZde8Xt78Iw), [demo 2](https://youtu.be/8gPONnGIPgw)
- The two presentations in this repository cover the design and the test cases.

## Team

College minor project by Bharath Kumar N, Chandrashekar V, Chethan BS, Chethan R and Chethan Rao S, guided by Dr. P. Baby Maruthi.
