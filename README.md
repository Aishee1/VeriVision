# VeriVision : A Two-Stage Explainable AI-Based Digital Image Authenticity Verification System for Facial Manipulation Detection

**VeriVision** is a final-year group project developed by a team of four B.Tech Computer Science Engineering students. The project focuses on detecting manipulated and AI-generated facial images using deep learning and computer vision techniques.

The system analyzes an uploaded image and classifies it through a two-stage detection pipeline. It also uses **Grad-CAM visualization** to provide a heatmap indicating the regions of the image that contributed to the model's prediction.

## 👁️ Project Overview

With the increasing availability of image-editing and generative-AI tools, manipulated facial images can be difficult to distinguish from authentic photographs. Such images can be used for misinformation, identity manipulation, impersonation, and other forms of digital misuse.

**VeriVision** aims to provide an accessible image-analysis system that can:

* Detect whether an uploaded image is **real or fake**
* Further identify whether a fake image is **AI-generated or morphed**
* Extract facial regions for more focused analysis
* Generate **Grad-CAM heatmaps** to visualize important regions used by the model
* Present the prediction through a simple web interface
* Generate a downloadable report containing the analysis results

## 🎯 Objectives

The main objectives of the project are:

1. Develop a deep-learning-based system for detecting manipulated facial images.
2. Distinguish authentic images from manipulated images.
3. Classify detected fake images into AI-generated and morphed categories.
4. Use facial-region extraction to improve the relevance of image analysis.
5. Provide visual explanations of model predictions using Grad-CAM.
6. Develop a user-friendly frontend for uploading and analyzing images.
7. Integrate the trained models with a Flask backend to provide predictions through a web application.

## 🔀 Detection Pipeline

VeriVision uses a **two-stage classification approach**.

```text
                    ┌──────────────────┐
                    │   Upload Image   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Flask Backend    │
                    └────────┬─────────┘
                             │
                             ▼
                 ┌────────────────────────┐
                 │ Stage 1: Real vs Fake  │
                 └───────────┬────────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
                   Real              Fake
                    │                 │
                    ▼                 ▼
       Frontend Result Page       Facial Region Extraction
                                      │
                                      ▼
                           ┌────────────────────────┐
                           │ Stage 2: AI vs Morphed │
                           └───────────┬────────────┘
                                       │
                                       ▼
                              Prediction + Confidence
                                       │
                                       ▼
                                Grad-CAM Heatmap
                                       │
                                       ▼
                              Frontend Result Page

```

### Stage 1 - Real vs Fake

The first model determines whether the input image belongs to the **real** or **fake** category.

### Stage 2 - AI vs Morphed

If an image is classified as fake, the facial region is processed further to distinguish between:

* **AI-generated images**
* **Morphed/manipulated images**

This two-stage approach allows the system to first identify whether manipulation is present and then determine its probable category.

## 💾 Machine Learning Model

The project uses **MobileNetV2** as the base convolutional neural network architecture.

The models use:

* MobileNetV2 pretrained architecture
* Transfer learning
* Global Average Pooling
* Dense classification layers
* Dropout regularization
* Adam optimizer
* Categorical cross-entropy with label smoothing

The MobileNetV2 base layers are initially used as a pretrained feature extractor, with additional classification layers added for the project's specific classification tasks.

## 🌤️ Grad-CAM Visualization

VeriVision incorporates **Grad-CAM (Gradient-weighted Class Activation Mapping)** to make the model's predictions more interpretable.

Instead of presenting only a classification result, the system generates a heatmap showing the areas of the image that contributed most strongly to the prediction.

This provides a visual explanation of the model's decision and makes the output easier to interpret.

## 🕵️‍♂️ Facial Region Extraction

For the second stage of detection, the project uses **MTCNN-based face extraction** to identify and isolate facial regions from input images.

The extracted facial regions are then passed to the appropriate classification pipeline.

## 🛠️ Technology Stack

### Frontend

* React.js
* Vite
* CSS
* JavaScript
* HTML Canvas
* jsPDF
* html2canvas

### Backend

* Python
* Flask
* REST API
* OpenCV
* Pillow

### Machine Learning

* TensorFlow
* Keras
* MobileNetV2
* MTCNN
* Grad-CAM

### Development Tools

* Git
* GitHub
* Visual Studio Code

## 📁 Project Structure

```text
VeriVision/
│
├── backend/
│   ├── app.py
│   ├── clean_dataset.py
│   ├── preprocess_faces.py
│   ├── train_stage1.py
│   ├── train_stage2.py
│   ├── .gitignore
│   │
│   └── models/
│       └── trained model files
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── api.js
│   │   └── ...
│   ├── public/
│   ├── package.json
│   └── ...
│
├── README.md
└── .gitignore

```

> Large datasets, uploaded images, generated heatmaps, and trained model files are excluded from version control where appropriate.

## ⚙️ Installation & Setup

### Prerequisites

Make sure the following are installed:

* Python 3.11+
* Node.js and npm
* Git

### 1. Clone the Repository

```bash
git clone https://github.com/Aishee1/VeriVision.git
cd VeriVision

```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend

```

Create and activate a virtual environment:

```bash
python -m venv venv

```

**Windows:**

```powershell
venv\Scripts\activate

```

Install the required Python packages:

```bash
pip install -r requirements.txt

```

Start the Flask server:

```bash
python app.py

```

The backend will run on the configured local Flask port.

### 3. Frontend Setup

Open another terminal and navigate to the frontend:

```bash
cd frontend

```

Install dependencies:

```bash
npm install

```

Start the development server:

```bash
npm run dev

```

Open the local URL provided by Vite in your browser.

## 💻 How the Application Works

1. The user uploads an image through the React frontend.
2. The image is sent to the Flask backend.
3. The backend performs the required preprocessing.
4. Stage 1 determines whether the image is real or fake.
5. If the image is fake, the facial region is extracted.
6. Stage 2 determines whether the image is AI-generated or morphed.
7. Grad-CAM is used to generate a visual explanation.
8. The prediction, confidence information, and heatmap are returned to the frontend.
9. The frontend displays the result.
10. The user can generate/download a report containing the analysis.

## 📊 Dataset & Training

The project uses separate datasets for the different stages of classification.

The training workflow includes:

```text
Raw Dataset
     ↓
Dataset Cleaning
     ↓
Image Preprocessing
     ↓
Face Extraction
     ↓
Stage-specific Dataset
     ↓
Model Training
     ↓
Validation & Testing
     ↓
Trained Model
     ↓
Flask Integration

```

Dataset files and other large generated assets are not included in the GitHub repository because of their size.

## 📄 Report Generation

The frontend includes a report-generation feature that allows users to save the analysis results.

The generated report can include information such as:

* Uploaded image
* Classification result
* Confidence information
* Detection category
* Grad-CAM visualization

The report is generated on the client side using JavaScript libraries such as **jsPDF** and **html2canvas**.

## 🚧 Limitations

VeriVision is an academic prototype and should not be treated as a definitive forensic verification system.

Some limitations include:

* Model performance depends on the quality and diversity of the training data.
* New manipulation and generative-AI techniques may not always be detected accurately.
* Predictions represent model outputs rather than absolute proof of authenticity.
* Very low-quality, heavily compressed, or unusual images may affect detection performance.
* The system is primarily designed around facial-image manipulation.

## 🧭 Future Scope

Potential future improvements include:

* Expanding the training datasets with more diverse manipulation techniques.
* Improving detection of newer generative-AI models.
* Exploring newer CNN and transformer-based architectures.
* Improving model accuracy and robustness against compression and resizing.
* Adding video deepfake detection.
* Developing a stronger confidence-calibration mechanism.
* Deploying the system as a scalable cloud application.
* Adding authentication and secure image-processing mechanisms.
* Extending explainability beyond Grad-CAM.

## 👥 Project Team

**VeriVision** was developed as a final-year group project by a team of four B.Tech Computer Science Engineering students.

## 🎓 Academic Project

**Project:** VeriVision : AI-Powered Fake & Morphed Image Detection
**Project Type:** Final Year Group Project
**Team Size:** 4
**Degree:** B.Tech in Computer Science & Engineering
**Institution:** Siliguri Institute of Technology
**University:** Maulana Abul Kalam Azad University of Technology (MAKAUT)

## 📜 Disclaimer

VeriVision is developed for **academic and research purposes**. Its predictions should be considered model-based assessments and should not be treated as conclusive evidence of image authenticity in legal, forensic, or other high-stakes situations.

---

✨ **VeriVision** : Exploring the use of deep learning and computer vision for detecting manipulated facial images.
