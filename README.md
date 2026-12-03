# Computer Vision: Image Processing, Face Detection & Object Detection

## 📌 Project Overview

This project demonstrates different Computer Vision techniques using **Python, OpenCV, YuNet, and YOLOv8**.

It covers image processing, morphological operations, bitwise operations, image histograms, face detection, object detection, and an integrated face + object detection pipeline.

The project is divided into five tasks, with practical implementation and visual outputs using existing images and webcam input.

## 🎯 Project Objectives

- Understand fundamental image processing techniques.
- Perform morphological operations on images.
- Apply bitwise operations and image masking.
- Analyze grayscale and color image histograms.
- Detect human faces using the YuNet model.
- Detect objects using the YOLOv8 model.
- Build an integrated face and object detection pipeline.
- Compare detection performance using FPS benchmarking.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| OpenCV | Image processing and computer vision |
| NumPy | Numerical and array operations |
| Matplotlib | Image visualization and plotting |
| Pandas | Data handling and result analysis |
| YuNet | Face detection |
| YOLOv8 | Object detection |
| ONNX | YuNet model format |

## 📂 Project Structure

```text
Computer-Vision-Project/
│
├── main.ipynb
│
├── data/
│   ├── images/
│   │   ├── lena.jpg
│   │   ├── baboon.jpg
│   │   ├── basketball1.png
│   │   ├── cat.10.jpg
│   │   └── p.jpg
│   │
│   └── models/
│       └── face_detection_yunet_2023mar.onnx
│
├── yolo_detection_results.csv
├── yolo_class_summary.csv
├── task5_fps_results.csv
├── task5_final_comparison.csv
├── task5_morphology_comparison.csv
│
└── README.md
```

*Note: The notebook searches for images in the project root and `data/images/`. The YuNet model is downloaded automatically if it is missing. The YOLOv8 model is loaded through Ultralytics.*

## 📚 Tasks Implemented

### Task 1: Image Processing & Morphological Operations

- Environment setup and image loading.
- Image display and grayscale conversion.
- Image binarization using thresholding.
- Morphological operations:
  - Erosion
  - Dilation
  - Opening
  - Closing
- Kernel shape and size comparison.
- Salt-and-pepper noise analysis.

### Task 2: Bitwise Operations & Image Histograms

- Bitwise AND operation.
- Bitwise OR operation.
- Bitwise XOR operation.
- Bitwise NOT operation.
- Masked overlay on real images.
- Grayscale histogram.
- Color channel histograms.
- Brightness and contrast adjustment using Alpha and Beta.

### Task 3: Face Detection Using YuNet

- Load the pretrained YuNet face detection model.
- Detect faces in static images.
- Draw face bounding boxes.
- Detect five facial landmarks.
- Display face confidence scores.
- Perform real-time face detection using a webcam.
- Calculate FPS.
- Compare different confidence score thresholds.
- Apply Gaussian blur for privacy protection.

### Task 4: Object Detection Using YOLOv8

- Load pretrained YOLOv8 Nano model.
- Detect objects in static images.
- Draw bounding boxes and class labels.
- Display confidence scores.
- Perform real-time object detection using a webcam.
- Save annotated webcam video.
- Compare confidence and IoU thresholds.
- Generate per-class detection summaries.
- Export detection results into CSV files.

### Task 5: Integrated Face & Object Detection Pipeline

- Combine YuNet face detection and YOLOv8 object detection.
- Create a unified detection pipeline.
- Capture the same 100 frames for experiments.
- Use existing images as a fallback if the webcam is unavailable.
- Apply morphological pre-cleaning.
- Compare detection results before and after noise removal.
- Benchmark YuNet, YOLOv8, and combined pipeline using FPS.
- Generate final comparison
