# fall_detection
# Fall Detection System

A Python-based fall detection prototype using MediaPipe Pose and OpenCV to estimate falls from webcam images and video files.

## Features

- Detects body landmarks using MediaPipe Pose.
- Estimates falls using the vertical position of the hips.
- Captures webcam photos in Google Colab.
- Processes video files frame by frame.
- Displays pose landmarks and detection results.

## Technologies Used

- Python
- OpenCV
- MediaPipe
- NumPy
- Google Colab

## Installation

Run the following command in Google Colab:

```bash
pip install protobuf==4.25.8 numpy==1.26.4 opencv-python-headless==4.11.0.86 mediapipe==0.10.21
```

## How It Works

1. MediaPipe Pose identifies body landmarks in an image or video frame.
2. The program checks whether both hip landmarks are visible.
3. It calculates the average vertical position of the hips.
4. If the average hip coordinate is greater than `0.75`, the system reports a fall.
5. Otherwise, it reports no fall detected.

## How to Run

1. Open Google Colab and create a new notebook.
2. Copy the project code into separate cells.
3. Run the dependency installation cell.
4. Execute the remaining cells in order.
5. Run `main()` to open the menu.

### Menu Options

| Option | Description |
|---|---|
| 1 | Run simulated training |
| 2 | Test using a webcam photo |
| 3 | Test using a video file |

For webcam testing, allow camera access and click the Take Photo button.

For video testing, upload a video to Colab and enter its file path.

## Project Structure

```text
Fall-Detection-System/
├── README.md
└── fall_detection.ipynb
```

## Limitations

- The training function is simulated and does not train a machine learning model.
- The detection method uses a simple hip-position threshold.
- The system does not analyze movement over time to confirm a fall.
- The video display function may require modification to work in Google Colab.
- This prototype is intended for educational purposes and should not be relied upon for real-world safety monitoring.

## Future Improvements

- Implement temporal analysis using multiple video frames.
- Improve fall detection accuracy and reduce false alarms.
- Evaluate performance using precision, recall, and false-positive rates.
- Add alert notifications after validating the system's reliability.
