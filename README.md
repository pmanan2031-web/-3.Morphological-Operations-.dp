# 👁️ COMPUTER VISION LAB

### From Pixels to Intelligence — Image Processing, Face Detection & Object Recognition

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge\&logo=opencv\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/YOLOv8-Object%20Detection-8A2BE2?style=for-the-badge](https://img.shields.io/badge/YOLOv8-Object%20Detection-8A2BE2?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/YuNet-Face%20Detection-orange?style=for-the-badge](https://img.shields.io/badge/YuNet-Face%20Detection-orange?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Project-Completed-2E8B57?style=for-the-badge](https://img.shields.io/badge/Project-Completed-2E8B57?style=for-the-badge)" /> \</p>

\<p align="center">   \<b>A hands-on Computer Vision project exploring image processing, facial analysis, object detection, and real-time detection pipelines.\</b> \</p>

---

## 🚀 Project Overview


## 🚀 Project Overview

**Computer Vision Lab** is a practical implementation of image processing and deep learning-based visual recognition using Python.

The project transforms raw images into meaningful visual information through image enhancement, morphological operations, bitwise manipulation, face detection, and object recognition.

It combines two powerful detection models:

- **YuNet** – For human face detection and facial landmark identification.
- **YOLOv8** – For detecting and classifying multiple objects.

The final task integrates both models into a unified pipeline and evaluates their performance through FPS benchmarking.

> **Project Journey:** Image Processing → Image Analysis → Face Detection → Object Detection → Integrated Computer Vision

---

## 🎬 Project Highlights

| Feature                     | Description                                   |
| --------------------------- | --------------------------------------------- |
| 🖼️ Image Processing        | Grayscale, thresholding and image enhancement |
| 🧩 Morphological Operations | Erosion, dilation, opening and closing        |
| 🎭 Bitwise Operations       | AND, OR, XOR and NOT                          |
| 📊 Histogram Analysis       | Grayscale and RGB channel histograms          |
| 👤 Face Detection           | YuNet face detection and landmarks            |
| 🎯 Object Detection         | YOLOv8 object recognition                     |
| ⚡ Integrated Pipeline       | Combined face and object detection            |
| 📈 Performance Analysis     | FPS benchmarking and comparisons              |

---

## 🧭 Project Navigation

| Section                               | Details                 |
| ------------------------------------- | ----------------------- |
| [Overview](#-project-overview)        | Project introduction    |
| [Tech Stack](#-technology-stack)      | Tools and libraries     |
| [Architecture](#-system-architecture) | Complete workflow       |
| [Tasks](#-project-modules)            | Five implemented tasks  |
| [Dataset](#-images-and-models)        | Input images and models |
| [Installation](#-installation--setup) | Environment setup       |
| [Results](#-results--performance)     | Outputs and evaluation  |
| [Future Scope](#-future-enhancements) | Planned improvements    |

---

## 🛠️ Technology Stack

\<p align="center">   \<img src="[https://skillicons.dev/icons?i=python,opencv,vscode,github](https://skillicons.dev/icons?i=python,opencv,vscode,github)" /> \</p>

| Category            | Technologies              |
| ------------------- | ------------------------- |
| Programming         | Python 3.13               |
| Image Processing    | OpenCV                    |
| Numerical Computing | NumPy                     |
| Visualization       | Matplotlib                |
| Data Analysis       | Pandas                    |
| Face Detection      | YuNet                     |
| Object Detection    | YOLOv8 Nano               |
| Model Format        | ONNX                      |
| Development         | Jupyter Notebook, VS Code |

---

## 🏗️ System Architecture

The project follows a modular computer vision workflow.

```text
                 INPUT IMAGE / WEBCAM
                          |
                          ▼
                 IMAGE PREPROCESSING
                          |
                          ▼
              IMAGE PROCESSING MODULE
                          |
                ┌─────────┴─────────┐
                ▼                   ▼
          MORPHOLOGY          BITWISE OPS
                |                   |
                └─────────┬─────────┘
                          |
                          ▼
                 DETECTION MODULES
                          |
                 ┌────────┴────────┐
                 ▼                 ▼
             YUNET              YOLOv8
          FACE DETECTION     OBJECT DETECTION
                 |                 |
                 └────────┬────────┘
                          |
                          ▼
                INTEGRATED PIPELINE
                          |
                          ▼
                PERFORMANCE ANALYSIS
                          |
                          ▼
                  FINAL OUTPUTS
```

---

## 📚 Project Modules

### 01 | Image Processing & Morphological Analysis

\<kbd>OpenCV\</kbd> \<kbd>NumPy\</kbd> \<kbd>Matplotlib\</kbd>

**Core Implementation**

- Image loading and visualization
- Grayscale conversion
- Binary thresholding
- Erosion and dilation
- Opening and closing
- Kernel shape and size comparison
- Salt-and-pepper noise analysis

**What this module demonstrates:** How digital images can be transformed, enhanced, and cleaned using morphological techniques.

---

### 02 | Bitwise Operations & Image Analytics

\<kbd>OpenCV\</kbd> \<kbd>NumPy\</kbd> \<kbd>Matplotlib\</kbd>

**Core Implementation**

- Bitwise AND, OR, XOR and NOT
- Image masking and overlay
- Grayscale histogram
- RGB channel histograms
- Brightness adjustment
- Contrast enhancement

**What this module demonstrates:** Pixel-level image manipulation and statistical analysis of image intensity.

---

### 03 | Face Detection Engine – YuNet

\<kbd>YuNet\</kbd> \<kbd>OpenCV\</kbd> \<kbd>ONNX\</kbd>

**Core Implementation**

- Pretrained YuNet model loading
- Static image face detection
- Face bounding box visualization
- Five facial landmark detection
- Confidence score analysis
- Confidence threshold comparison
- Real-time webcam detection
- FPS calculation
- Face blurring for privacy

**What this module demonstrates:** Detecting human faces and facial landmarks using a pretrained deep learning model.

---

### 04 | Object Detection Engine – YOLOv8

\<kbd>YOLOv8\</kbd> \<kbd>Ultralytics\</kbd> \<kbd>OpenCV\</kbd>

**Core Implementation**

- YOLOv8 Nano model loading
- Static image object detection
- Object classification
- Bounding box visualization
- Confidence score analysis
- Real-time webcam detection
- IoU and confidence threshold comparison
- Per-class detection summary
- CSV result generation
- Annotated video output

**What this module demonstrates:** Identifying and localizing multiple objects in images and video streams.

---

### 05 | Integrated Computer Vision Pipeline

\<kbd>YuNet\</kbd> \<kbd>YOLOv8\</kbd> \<kbd>OpenCV\</kbd>

**Core Implementation**

- Integration of face and object detection
- Combined bounding box visualization
- Frame collection for experiments
- Morphological pre-cleaning
- Noise removal comparison
- FPS benchmarking
- Individual vs combined model comparison
- Final performance analysis
- CSV and graph generation

**What this module demonstrates:** Combining different computer vision models into one detection system and evaluating their computational performance.

---

## 🖼️ Images and Models

### Input Images

The project uses the following sample images:

| Image             | Application                         |
| ----------------- | ----------------------------------- |
| `lena.jpg`        | Face detection and image processing |
| `baboon.jpg`      | Image processing experiments        |
| `basketball1.png` | Object detection                    |
| `cat.10.jpg`      | Object detection                    |
| `p.jpg`           | Image and face detection            |

### Pretrained Models

| Model                               | Purpose          |
| ----------------------------------- | ---------------- |
| `face_detection_yunet_2023mar.onnx` | Face detection   |
| `yolov8n.pt`                        | Object detection |

---

## 📊 Results & Performance

The project generates visual outputs and experimental results across all five modules.

| Module | Output                                              |
| ------ | --------------------------------------------------- |
| Task 1 | Grayscale, threshold and morphological images       |
| Task 2 | Bitwise outputs and histograms                      |
| Task 3 | Face bounding boxes and facial landmarks            |
| Task 4 | Object labels, bounding boxes and confidence scores |
| Task 5 | Combined detection and FPS comparisons              |

### Performance Evaluation

The final integrated module evaluates:

- YuNet-only detection performance
- YOLOv8-only detection performance
- Combined detection pipeline performance
- Morphological pre-cleaning comparison

FPS values depend on the system hardware, image resolution, and model execution environment.

---

## 📸 Project Showcase

Add your actual output screenshots and detection results here.

| Image Processing                                   | Face Detection                                 |
| -------------------------------------------------- | ---------------------------------------------- |
| `![Image Processing](assets/image_processing.png)` | `![Face Detection](assets/face_detection.png)` |

| Object Detection                                   | Integrated Pipeline                                    |
| -------------------------------------------------- | ------------------------------------------------------ |
| `![Object Detection](assets/object_detection.png)` | `![Combined Detection](assets/combined_detection.png)` |

### 🎥 Detection Demo

If you have a recorded demo, add its GIF here:

```markdown
![Computer Vision Demo](assets/computer_vision_demo.gif)
```

*Replace these example image paths with your actual screenshots or GIF.*

---

## 📁 Repository Structure

```text
COMPUTER-VISION-PROJECT/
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
├── assets/
│   ├── image_processing.png
│   ├── face_detection.png
│   ├── object_detection.png
│   ├── combined_detection.png
│   └── computer_vision_demo.gif
│
├── task5_fps_results.csv
├── task5_final_comparison.csv
├── task5_morphology_comparison.csv
│
└── README.md
```

*The structure above is a suggested presentation layout. Keep only files and folders that actually exist in your repository.*

---

## ⚙️ Installation & Setup

### Step 1 – Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2 – Navigate to Project

```bash
cd YOUR_PROJECT_FOLDER
```

### Step 3 – Install Dependencies

```bash
pip install numpy pandas matplotlib opencv-python ultralytics notebook
```

### Step 4 – Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5 – Execute Project

Open `main.ipynb` and execute the cells in sequence from Task 1 to Task 5.

**Requirements:**

- Python environment with required libraries.
- Input images available in the expected folder.
- YuNet ONNX model available at the notebook's configured path.
- Webcam access for real-time webcam experiments.

---

## 📦 Generated Reports

Depending on the executed notebook cells, the project may generate:

| File                              | Description                  |
| --------------------------------- | ---------------------------- |
| `yolo_detection_results.csv`      | Object detection records     |
| `yolo_class_summary.csv`          | Class-wise detection summary |
| `task5_fps_results.csv`           | Model FPS benchmark          |
| `task5_final_comparison.csv`      | Final performance comparison |
| `task5_morphology_comparison.csv` | Morphological comparison     |
| `yolo_webcam_output.mp4`          | Annotated webcam video       |

---

## 💡 Key Learnings

- Understanding image processing fundamentals.
- Implementing morphological transformations.
- Applying bitwise image operations.
- Analyzing image histograms.
- Using YuNet for face detection.
- Applying YOLOv8 for object recognition.
- Integrating multiple pretrained models.
- Working with real-time webcam detection.
- Evaluating computer vision performance using FPS.

---

## 🔮 Future Enhancements

- Object tracking using DeepSORT.
- Face recognition integration.
- Advanced image segmentation.
- Real-time detection dashboard.
- GPU-based inference optimization.
- Streamlit-based deployment.
- Model comparison with additional architectures.

---

## 👨‍💻 Author

### Manan Patel

**Aspiring Data Scientist | Machine Learning | Deep Learning | Computer Vision**

\<p>
&#x20; \<a href="[https://github.com/pmanan2031-web](https://github.com/pmanan2031-web)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-Visit%20Profile-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Visit%20Profile-181717?style=for-the-badge\&logo=github)"/>
&#x20; \</a>
\</p>

---

\<p align="center">
&#x20; \<b>Built with Python, OpenCV and Deep Learning.\</b>
&#x20; \<br/>
&#x20; ⭐ If you like this project, consider giving it a star!
\</p>
