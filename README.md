# Solar Panel Detection and Orientation Analysis Using YOLO-OBB

## Project Overview

This project presents a computer vision pipeline for automatic solar panel detection and spatial orientation analysis in aerial imagery.

The system combines deep learning, computational geometry, graph-based clustering, and circular statistics to detect solar panels, estimate their orientations, and identify dominant spatial patterns within solar panel installations.

Unlike conventional object detection approaches, this project extracts additional geometric information from oriented bounding boxes (OBB), enabling a more detailed analysis of detected objects.

## Key Features

- Automatic solar panel detection using YOLO11s-OBB
- Oriented bounding box prediction
- Confidence-based detection filtering
- Geometric orientation estimation
- Graph-based orientation grouping
- Circular angular distance and circular mean calculation
- Dominant orientation identification
- Handling of multiple equally dominant orientations
- Quantitative model evaluation and visualization

## Dataset

The project uses the Aerial Solar Panels OBB dataset from Roboflow, version 3.

The dataset contains 131 annotated aerial images.

| Dataset Split | Images | Annotated Instances |
|---|---:|---:|
| Training | 120 | 615 |
| Validation | 5 | 23 |
| Test | 6 | 25 |
| Total | 131 | 663 |

The annotations are provided in YOLO-OBB format, preserving both the location and rotation of solar panels.

## Methodology

### 1. Object Detection

The YOLO11s-OBB model was trained to detect solar panels at different positions, scales, and orientations in aerial images.

Training configuration:

- Model: YOLO11s-OBB
- Epochs: 50
- Input image size: 640 × 640
- Framework: Ultralytics YOLO
- Environment: Google Colab
- GPU: NVIDIA Tesla T4

### 2. Model Evaluation

Model performance was evaluated using standard object detection metrics:

- Precision
- Recall
- mAP@50
- mAP@50–95
- Confusion matrix
- Precision–Recall curve
- F1–Confidence curve
- Recall–Confidence curve

### 3. Geometric Orientation Estimation

The four corner coordinates of each predicted oriented bounding box are extracted.

The longest side of the bounding box is identified using Euclidean distances, and its orientation is calculated using the arctan2 function.

All orientation angles are normalized to the interval [0°, 180°), where 0° and 180° represent the same physical axis.

### 4. Confidence-Based Filtering

A confidence threshold of 0.50 is applied before orientation analysis to reduce the influence of low-confidence detections.

### 5. Graph-Based Orientation Grouping

Solar panels are represented as nodes in a graph.

Two nodes are connected when their circular angular distance is less than or equal to 15°.

Connected components are identified using graph traversal to group panels with similar orientations.

### 6. Circular Statistics

Standard arithmetic averaging is unsuitable for axial orientation data near the 0°/180° boundary.

Therefore, a circular mean based on angle doubling is implemented to calculate representative panel orientations.

For example:

- Orientations of 2° and 178° produce a mean orientation of 0°.
- Orientations of 10°, 15°, and 20° produce a mean orientation of 15°.

### 7. Dominant Orientation Analysis

The largest orientation group is identified for each image.

The system calculates:

- Number of detected solar panels
- Number of orientation groups
- Dominant orientation angle
- Number of panels in the dominant group
- Percentage of panels belonging to the dominant group

The algorithm also supports multiple equally dominant orientation groups.

## Model Performance

The following results were recorded in the notebook:

| Metric | Training | Validation | Test |
|---|---:|---:|---:|
| Precision | 91.60% | 90.86% | 90.74% |
| Recall | 89.11% | 86.46% | 84.00% |
| mAP@50 | 93.58% | 87.51% | 85.41% |
| mAP@50–95 | 71.33% | 57.30% | 72.62% |

The test results demonstrate promising detection performance on unseen aerial images, although the small dataset limits broader conclusions.

## Orientation Analysis Results

After confidence-based filtering, the final orientation analysis produced the following results:

| Metric | Result |
|---|---:|
| Images with analyzed detections | 4 |
| Total detected panels | 20 |
| Average panels per image | 5.00 |
| Average orientation groups per image | 2.75 |
| Images with one dominant orientation | 4 |
| Images with multiple dominant orientations | 0 |
| Average dominant group proportion | 67.0% |

## Technologies Used

- Python
- PyTorch
- Ultralytics YOLO
- Roboflow
- NumPy
- Pandas
- OpenCV
- Matplotlib
- Google Colab

## Mathematical Concepts

The project integrates several mathematical and computational concepts:

- Linear algebra
- Vector geometry
- Euclidean distance
- Trigonometry
- Graph theory
- Connected components
- Circular statistics
- Statistical performance evaluation

## Running the Project

1. Open the Jupyter Notebook in Google Colab.
2. Enable GPU acceleration.
3. Install the required dependencies.
4. Add a Roboflow API key to Colab Secrets using the name ROBOFLOW_API_KEY.
5. Download the annotated dataset.
6. Train the YOLO11s-OBB model.
7. Update model checkpoint and output paths if necessary.
8. Execute the evaluation and orientation analysis sections.

Required packages:

    pip install ultralytics roboflow numpy pandas matplotlib opencv-python

## Limitations

- Estimated orientations represent image-coordinate angles rather than geographic azimuths.
- Orientation accuracy depends on bounding box quality.
- The 15° grouping threshold was selected empirically.
- The dataset and test set are relatively small.
- Panel condition assessment is limited by image resolution.

## Future Work

- Integration of geospatial metadata
- Geographic azimuth estimation
- Evaluation on larger and more diverse datasets
- Adaptive orientation grouping thresholds
- Solar panel damage and contamination detection
- Automated analysis of solar panel installations

## Author

**Dorina Keringer**

MSc Data Science Student

Faculty of Sciences, University of Novi Sad

Academic Deep Learning Project

2026
