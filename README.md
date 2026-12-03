# 👁️ Computer Vision – Image Processing, Face & Object Detection

\<p align="center">   \<b>A Complete Computer Vision Project using Python, OpenCV, YuNet & YOLOv8\</b> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.13-blue?logo=python](https://img.shields.io/badge/Python-3.13-blue?logo=python)" />   \<img src="[https://img.shields.io/badge/OpenCV-Image%20Processing-green?logo=opencv](https://img.shields.io/badge/OpenCV-Image%20Processing-green?logo=opencv)" />   \<img src="[https://img.shields.io/badge/YOLOv8-Object%20Detection-purple](https://img.shields.io/badge/YOLOv8-Object%20Detection-purple)" />   \<img src="[https://img.shields.io/badge/YuNet-Face%20Detection-orange](https://img.shields.io/badge/YuNet-Face%20Detection-orange)" />   \<img src="[https://img.shields.io/badge/Status-Completed-success](https://img.shields.io/badge/Status-Completed-success)" /> \</p>

---

## 📌 About The Project

This project is a practical implementation of **Computer Vision and Image Processing** techniques using Python.

It explores how computers process digital images, identify visual patterns, detect human faces, and recognize multiple objects in images and real-time webcam streams.

The project is organized into five tasks, starting with basic image processing and progressing towards an integrated face and object detection system.

The main goal is to understand computer vision concepts through practical implementation, visualization, and performance comparison.

## 📑 Table of Contents

- [Project Objectives](#-project-objectives)
- [Technologies Used](#-technologies-used)
- [Project Tasks](#-project-tasks)
- [Project Workflow](#-project-workflow)
- [Dataset and Images](#-dataset-and-images)
- [Installation](#-installation-and-setup)
- [How to Run](#-how-to-run)
- [Results and Outputs](#-results-and-outputs)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🎯 Project Objectives

- Understand digital image processing techniques.
- Perform grayscale conversion and image thresholding.
- Apply morphological operations to images.
- Implement image masking and bitwise operations.
- Analyze grayscale and RGB color histograms.
- Detect human faces using the YuNet model.
- Detect multiple objects using YOLOv8.
- Build an integrated face and object detection pipeline.
- Compare model performance using FPS benchmarking.

## 🛠️ Technologies Used

| Technology       | Application                              |
| ---------------- | ---------------------------------------- |
| Python           | Core programming language                |
| OpenCV           | Image processing and computer vision     |
| NumPy            | Numerical computing and array operations |
| Matplotlib       | Image visualization and graphs           |
| Pandas           | Result analysis and CSV handling         |
| YuNet            | Face detection                           |
| YOLOv8           | Object detection                         |
| ONNX             | Deep learning model format               |
| Jupyter Notebook | Development environment                  |

---

## 🚀 Project Tasks

### 🔹 Task 1 – Image Processing & Morphological Operations

This task focuses on fundamental image processing techniques.

**Concepts implemented:**

- Image loading and visualization
- Grayscale image conversion
- Binary thresholding
- Erosion
- Dilation
- Opening
- Closing
- Kernel shape and size comparison
- Salt-and-pepper noise analysis

**Objective:** Understand how image transformations and morphological operations affect image structure and remove noise.

### 🔹 Task 2 – Bitwise Operations & Image Histograms

This task explores logical operations on images and image intensity distribution.

**Concepts implemented:**

- Bitwise AND
- Bitwise OR
- Bitwise XOR
- Bitwise NOT
- Image masking and overlay
- Grayscale histogram
- RGB color channel histograms
- Brightness adjustment
- Contrast adjustment

**Objective:** Understand image masking, pixel-level operations, and image intensity analysis.

### 🔹 Task 3 – Face Detection Using YuNet

This task implements face detection using the pretrained YuNet deep learning model.

**Concepts implemented:**

- YuNet model loading
- Face detection in static images
- Face bounding boxes
- Facial landmark detection
- Confidence score visualization
- Confidence threshold comparison
- Real-time webcam face detection
- FPS calculation
- Face blurring for privacy

**Objective:** Detect human faces and facial landmarks in images and webcam streams.

### 🔹 Task 4 – Object Detection Using YOLOv8

This task uses YOLOv8 Nano for object detection.

**Concepts implemented:**

- YOLOv8 model loading
- Object detection in images
- Bounding box visualization
- Object class identification
- Confidence score calculation
- Real-time webcam object detection
- Confidence and IoU threshold comparison
- Object detection summary
- CSV result generation
- Annotated video output

**Objective:** Identify and locate multiple objects using a pretrained object detection model.

### 🔹 Task 5 – Integrated Face & Object Detection Pipeline

This is the final integrated task, combining face detection and object detection.

**Concepts implemented:**

- Integration of YuNet and YOLOv8
- Combined face and object detection
- Bounding box and landmark visualization
- Frame collection for experiments
- Morphological noise removal comparison
- Detection performance benchmarking
- FPS comparison of different pipelines
- Final comparison tables and graphs
- CSV report generation

**Objective:** Build and evaluate a combined computer vision pipeline using two different detection models.

---

## 🔄 Project Workflow

```text
             INPUT IMAGES / WEBCAM
                      |
                      ▼
              IMAGE PROCESSING
                      |
                      ▼
             MORPHOLOGICAL OPS
                      |
                      ▼
             BITWISE OPERATIONS
                      |
                      ▼
               FACE DETECTION
                  (YuNet)
                      |
                      ▼
              OBJECT DETECTION
                 (YOLOv8)
                      |
                      ▼
             INTEGRATED PIPELINE
                      |
                      ▼
             PERFORMANCE ANALYSIS
                      |
                      ▼
             RESULTS & VISUALIZATION
```

---

## 🖼️ Dataset and Images

The project uses sample images for testing and experimentation.

| Image             | Purpose                              |
| ----------------- | ------------------------------------ |
| `lena.jpg`        | Image processing and face detection  |
| `baboon.jpg`      | Image processing experiments         |
| `basketball1.png` | Object detection experiments         |
| `cat.10.jpg`      | Object detection experiments         |
| `p.jpg`           | Image and face detection experiments |

Images are loaded from the project directory or the `data/images/` folder.

**Models:**

- YuNet: `face_detection_yunet_2023mar.onnx`
- YOLOv8: `yolov8n.pt`

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd YOUR_PROJECT_FOLDER
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib opencv-python ultralytics
```

### 4. Install Jupyter Notebook

```bash
pip install notebook
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `main.ipynb` in Jupyter Notebook.

The YOLOv8 weights can be downloaded automatically by Ultralytics when the model is loaded. Make sure the YuNet ONNX model is available at the path expected by the notebook.

---

## ▶️ How to Run

1. Clone or download the project repository.
2. Install the required Python libraries.
3. Place the sample images in the expected image folder.
4. Open `main.ipynb`.
5. Execute the notebook cells in order, from Task 1 to Task 5.
6. Allow the models to load or download their required weights.
7. Check the generated visualizations, detection results, and performance comparisons.

**Note:** Webcam-based tasks require a working webcam and a compatible OpenCV display environment. Static-image experiments can be run separately.

---

## 📊 Results and Outputs

The project produces visual and analytical outputs, including:

| Task   | Expected Output                                           |
| ------ | --------------------------------------------------------- |
| Task 1 | Grayscale, binary and morphological images                |
| Task 2 | Bitwise results, histograms and adjusted images           |
| Task 3 | Face bounding boxes and facial landmarks                  |
| Task 4 | Object bounding boxes, labels and confidence scores       |
| Task 5 | Combined detections, FPS benchmarks and comparison graphs |

Additional outputs may include CSV reports and annotated webcam videos, depending on the executed notebook cells.

---

## 🧠 Learning Outcomes

Through this project, I gained practical experience in:

- Image processing fundamentals using OpenCV.
- Morphological transformations and noise reduction.
- Pixel-level image manipulation.
- Histogram analysis and image enhancement.
- Face detection using YuNet.
- Object detection using YOLOv8.
- Integrating multiple computer vision models.
- Real-time webcam-based detection.
- Model performance evaluation using FPS.
- Visualizing and exporting experimental results.

---

## 🔮 Future Improvements

- Implement object tracking using DeepSORT.
- Add more advanced face detection models.
- Improve detection under different lighting conditions.
- Build a real-time monitoring dashboard.
- Optimize inference speed.
- Deploy the application using Streamlit.

---

## 👨‍💻 Author

### Manan Patel

Aspiring Data Scientist | Machine Learning & Deep Learning Enthusiast

\<p>
&#x20; \<a href="[https://github.com/pmanan2031-web](https://github.com/pmanan2031-web)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-pmanan2031--web-black?logo=github](https://img.shields.io/badge/GitHub-pmanan2031--web-black?logo=github)" />
&#x20; \</a>
\</p>

**Project Domain:** Computer Vision | Image Processing | Deep Learning | Face Detection | Object Detection

---

\<p align="center">
&#x20; ⭐ If you find this project useful, don't forget to star the repository!
\</p>
