# AI-Powered Brain Tumor Detection System 🧠🔬

An advanced, full-stack medical image classification platform engineered using the **Python Flask** ecosystem, **Deep Learning (CNN)**, and asynchronous client-side **JavaScript**. This application automates the detection of structural tissue anomalies in Brain MRI scans, providing real-time binary diagnostic classifications (Tumor Detected vs. Normal Brain).

---

## 🚀 Core Features & Capabilities

- **Automated MRI Diagnostic Pipeline:** Seamless drag-and-drop file upload interface allowing medical users to submit brain MRI scans for instant evaluative analysis.
- **Deep Learning Inference Engine:** Utilizes a custom-trained Convolutional Neural Network (CNN) saved in `.h5` format to perform pixel-level pattern and edge recognition on medical images.
- **Environment Compatibility Patches:** Integrated standalone automation utilities (`check_model.py` & `fix_model.py`) to inspect model schemas, track layer weights, and patch structural tensor shapes across different execution environments (Keras/TensorFlow version mismatch handler).
- **Asynchronous User Interface:** Powered by native Vanilla JavaScript (`script.js`) utilizing the Fetch API for non-blocking UI interactions during background model evaluation.
- **Secure Access Control:** Modular user form validations and login session configurations handled safely via explicit frontend event management (`auth.js`).

---

## 🛠️ Complete Technical Stack

- **Backend Architecture:** Python 3.x, Flask Web Framework
- **Machine Learning Core:** Keras, TensorFlow Engine (Neural Network Image Computations)
- **Frontend Presentation:** HTML5 Layout Templates, Custom CSS3 Styling (`auth.css`), Vanilla JavaScript (ES6+)
- **System Maintenance Tools:** Automated structural model verification utilities (`check_model.py`, `fix_model.py`).

---

## 📊 System Architecture Flow

```text
  [User Interface / Frontend] ──(MRI Upload)──► [Asynchronous JS Fetch API]
                                                         │
                                               (Secure REST HTTP POST)
                                                         │
                                                         ▼
                                            [Flask Backend Engine (app.py)]
                                                         │
                                           (Validates Model via check/fix modules)
                                                         │
                                                         ▼
                                            [Custom CNN Trained Model (.h5)]
                                                         │
                                            (Processes Multi-dimensional Tensors)
                                                         │
                                                         ▼
  [Dynamic DOM Dashboard Render] ◄──(JSON Response)─── [Prediction Classification]
```
---
## 📋 Local Deployment & Execution
Prerequisites
Python 3.8+ installed on your system.

Required dependencies:
``` Bash 
      pip install flask tensorflow pillow Werkzeug
```
Step 1: Clone the Project Module
```Bash
git clone [https://github.com/ayushkatiyar001/Brain-Tumor-Detection.git](https://github.com/ayushkatiyar001/Brain-Tumor-Detection.git)
cd Brain-Tumor-Detection
```
Step 2: Validate Model Layer Architecture
Before triggering the live routing system, execute the verification script to run structural integrity patches on the trained weights file to ensure seamless loading:

```Bash
python check_model.py
python fix_model.py
```
Step 3: Run the Flask Web Server Gateway
```Bash
python app.py
```
Open your standard modern web browser and navigate to the local execution portal: http://127.0.0.1:5000/
---
## 📂 Structural Code Mapping
app.py (Core Gateway & Controller): Configures HTTP endpoint routing, handles target file uploads safely, and calls the predictor function.

check_model.py & fix_model.py (Model Compliance Utilities): Runs automated diagnostic parsing on the internal .h5 layer metadata to repair format or optimizer incompatibilities.

script.js (Dynamic UI Handler): Manages asynchronous DOM actions, tracks image file selections, and handles background fetch communication blocks.

auth.js & auth.html (Secure Identity Engine): Implements dynamic field validations for clean dashboard user onboarding.
