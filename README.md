# Automatic Number Plate Recognition

A computer vision system for vehicle tracking and automatic license plate recognition from video. The project combines object detection, multi-object tracking, optical character recognition (OCR), and frame-by-frame result processing.

## Overview

The pipeline detects vehicles and license plates in video frames, associates each detected plate with its vehicle, reads the plate text, and records recognition results for further processing and visualization.

## Key Features

- Vehicle detection using YOLOv8.
- License plate detection using a trained YOLOv8 model.
- Vehicle tracking using the SORT tracking algorithm.
- License plate text recognition using EasyOCR.
- License plate text formatting and confidence score extraction.
- CSV export of vehicle and license plate detections.
- Bounding-box interpolation for intermediate frames.
- Annotated video generation with vehicle and license plate information.

## Technologies

- Python
- Ultralytics YOLOv8
- OpenCV
- EasyOCR
- SORT (Simple Online and Realtime Tracking)
- NumPy
- pandas
- SciPy

## Project Structure

```text
.
├── main.py
├── util.py
├── add_missing_data.py
├── visualize.py
├── models/
│   └── license_plate_detector.pt
├── sort/
├── training_notebooks/
│   └── license_plate.ipynb
├── yolov8n.pt
├── sample.mp4
├── test.csv
├── test_interpolated.csv
└── out.mp4
```

## Processing Pipeline

1. **Detection and tracking** — `main.py` detects vehicles and license plates, tracks vehicles across frames, associates plates with vehicles, and exports detections to `test.csv`.
2. **Data interpolation** — `add_missing_data.py` interpolates bounding-box data between detected frames and saves the processed records to `test_interpolated.csv`.
3. **Visualization** — `visualize.py` uses the processed data to generate an annotated video saved as `out.mp4`.

## Installation

Python 3.9 or later is recommended.

Clone the repository with its SORT submodule:

```bash
git clone --recurse-submodules https://github.com/Zidanselawi/Automatic-Number-Plate-Recognition.git
cd Automatic-Number-Plate-Recognition
```

Install dependencies:

```bash
pip install -r requirements.txt
```

If the repository was cloned without submodules, initialize SORT:

```bash
git submodule update --init --recursive
```

## Usage

Ensure the input video and model files are available at the paths configured in the scripts.

Run vehicle and license plate detection:

```bash
python main.py
```

Interpolate missing bounding-box records:

```bash
python add_missing_data.py
```

Generate the annotated output video:

```bash
python visualize.py
```

## Training Notebook

The `training_notebooks/license_plate.ipynb` notebook documents the license plate detector training workflow.

## Author

**Zidan Selawi**

GitHub: [@Zidanselawi](https://github.com/Zidanselawi)
