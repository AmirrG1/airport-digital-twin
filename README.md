# Airport Digital Twin

Documentation-only repository for a senior capstone project focused on a computer vision based digital twin prototype for passenger flow monitoring, congestion detection, and operational KPI logging in an airport-style environment.

> Note: This repository documents the project architecture, implementation approach, outputs, and lessons learned. Original source files are not currently included.

## Project Overview

The Airport Digital Twin project was developed as a senior capstone project for the Bachelor of Science in Computer Engineering at the American University in Dubai.

The goal of the project was to convert surveillance-style video input into a continuously updated operational view of passenger movement. The system was designed to detect and track pedestrians, estimate crowd occupancy inside a defined Region of Interest (ROI), identify congestion patterns, and generate outputs that support monitoring and analysis.

## Key Features

* People detection using YOLO-based object detection
* Multi-object tracking with persistent IDs
* ROI-based occupancy monitoring
* Exponential Moving Average (EMA) smoothing for stable crowd metrics
* Bidirectional line-crossing counter using hysteresis
* Congestion detection using DBSCAN clustering
* Annotated video output with bounding boxes, ROI, counting line, and KPI overlays
* CSV export for frame-by-frame KPI and event logging
* Optional unattended baggage detection logic

## Tech Stack

* Python
* OpenCV
* Ultralytics YOLOv8
* NumPy
* Scikit-learn
* DBSCAN
* CSV logging
* AnyLogic simulation concept for future 3D visualization

## System Pipeline

```text
Video Frames
→ Preprocessing and ROI Selection
→ Object Detection
→ Multi-Object Tracking
→ KPI Computation
→ Congestion Detection
→ Event Logic and Alerts
→ Annotated Video + CSV Logs
```

## Outputs

The prototype was designed to generate:

* Annotated video output showing detected pedestrians, ROI boundary, counting line, and KPI overlays
* CSV log containing per-frame metrics such as:

  * ROI occupancy
  * EMA-smoothed occupancy
  * crossing counts
  * largest congestion cluster size
  * congestion flag
  * optional unattended baggage count

## My Contribution

My main contribution focused on the computer vision pipeline, including detection/tracking, ROI filtering, KPI computation, congestion detection, testing, and documentation.

## Limitations

* Original source files are not currently included in this repository
* Tested mainly on prerecorded video frames rather than live CCTV input
* Performance depends on camera angle, occlusion, crowd density, and lighting
* Pixel-based thresholds require calibration for new camera views
* AnyLogic 3D visualization was planned as a future enhancement and was not fully finalized in the current prototype

## Future Improvements

* Rebuild a simplified demo version of the Python pipeline
* Add real-time CCTV/IP camera input
* Improve calibration for different camera angles
* Add stronger reflection filtering
* Integrate outputs into a 3D AnyLogic simulation
* Add a dashboard for live KPI visualization
* Compare results against ground-truth counts for quantitative evaluation

## Author

Amirali Tamizi Horzadeh
GitHub: [@AmirrG1](https://github.com/AmirrG1)
