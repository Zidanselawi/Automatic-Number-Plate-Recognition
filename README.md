# Real-Time Automatic License Plate Recognition & Vehicle Tracking

A computer vision pipeline for detecting vehicles and license plates in video, tracking vehicles across frames, recognizing license plate text with OCR, and generating structured detection data and annotated video output.

## Project Overview

The system combines object detection, multi-object tracking, optical character recognition (OCR), data interpolation, and result visualization.

## Key Features

- Vehicle detection with YOLOv8.
- License plate detection with a custom-trained YOLOv8 model.
- Multi-object vehicle tracking using SORT.
- License plate text recognition using EasyOCR.
- License plate text validation and character-format conversion.
- Association of each detected plate with its tracked vehicle.
- Confidence scores for plate detection and OCR results.
- CSV export of frame-level vehicle and plate information.
- Bounding-box interpolation for frames with missing detections.
- Annotated video generation with vehicle IDs and recognized plate text.

## Technology Stack

- Python
- Ultralytics YOLOv8
- PyTorch
- OpenCV
- EasyOCR
- SORT (Simple Online and Realtime Tracking)
- NumPy
- pandas
- SciPy

## Repository Structure

```text
Automatic-Number-Plate-Recognition/
├── main.py
├── util.py
├── add_missing_data.py
├── visualize.py
├── requirements.txt
├── .gitattributes
├── .gitignore
├── models/
│   └── license_plate_detector.pt
├── sort/                         # SORT dependency (Git submodule)
├── training_notebooks/
│   └── license_plate.ipynb
├── yolov8n.pt
├── sample.mp4
├── test.csv
├── test_interpolated.csv
└── out.mp4
```

## Processing Pipeline

### 1. Vehicle and License Plate Detection

Run `main.py` to process `sample.mp4`.

- YOLOv8 detects vehicles using the pretrained `yolov8n.pt` model.
- SORT assigns and maintains vehicle tracking IDs.
- The custom `models/license_plate_detector.pt` model detects license plates.
- Each plate is associated with a vehicle based on bounding-box location.
- EasyOCR reads the cropped plate image.
- Recognized text is checked and formatted using the project's plate-format rules.
- Frame-level detections and confidence scores are exported to `test.csv`.

### 2. Bounding-Box Interpolation

Run `add_missing_data.py` to interpolate vehicle and license plate bounding boxes between recorded detections. The resulting data is saved to `test_interpolated.csv`.

### 3. Result Visualization

Run `visualize.py` to read the interpolated CSV data and source video, then generate `out.mp4` with vehicle bounding boxes, license plate regions, and recognized plate text.

## Installation

The model weights and video assets are stored with Git LFS.

1. Install [Git LFS](https://git-lfs.com/).
2. Initialize Git LFS:

   ```bash
   git lfs install
   ```

3. Clone the repository:

   ```bash
   git clone https://github.com/Zidanselawi/Automatic-Number-Plate-Recognition.git
   cd Automatic-Number-Plate-Recognition
   ```

4. Create and activate a virtual environment:

   **Windows (PowerShell):**

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS / Linux:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

5. Install the Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

### SORT Dependency

The project imports the SORT tracker from `sort.sort`. The `sort/` directory is tracked as a Git submodule and its source must be available locally for the detection pipeline to run. If it is not populated after cloning, the SORT dependency needs to be initialized or provided in that directory.

## Usage

Run the scripts from the repository root, where the configured model and video paths are resolved.

**1. Detect vehicles and read license plates**

```bash
python main.py
```

Output: `test.csv`

**2. Interpolate missing frame data**

```bash
python add_missing_data.py
```

Output: `test_interpolated.csv`

**3. Generate the annotated video**

```bash
python visualize.py
```

Output: `out.mp4`

## Training Notebook

The `training_notebooks/license_plate.ipynb` notebook documents the license plate detector training workflow. The resulting detector is used by the inference pipeline through `models/license_plate_detector.pt`.

## Main Files

- **`main.py`** — vehicle detection, plate detection, tracking, OCR, and CSV export.
- **`util.py`** — OCR initialization, plate-format validation, text formatting, vehicle association, and CSV writing.
- **`add_missing_data.py`** — interpolation of missing bounding-box records.
- **`visualize.py`** — rendering of tracking and recognition results into an annotated video.
- **`requirements.txt`** — Python package dependencies.

## Author

**Zidan Selawi**

[GitHub Profile](https://github.com/Zidanselawi)
