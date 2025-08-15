# Real-Time Sign Language Recognition Web App

## 📖 Overview
This project is a **real-time American Sign Language (ASL) recognition system** built with **Python, Flask, OpenCV, and MediaPipe**.  
It enables:
- **Text → Sign**: Convert typed text into ASL alphabet images.
- **Sign → Text**: Recognize ASL letters from a webcam feed using a trained machine learning model.

The goal is to bridge communication gaps between hearing and speech-impaired communities using AI-powered solutions.

---

## ✨ Features
- **Real-Time Gesture Recognition** – Detects and classifies ASL signs from live webcam feed.
- **Text-to-Sign Conversion** – Converts entered text into a sequence of ASL alphabet images.
- **Browser-Based Live Streaming** – View predictions instantly through your browser.

---

## 🛠 Tech Stack
**Programming Language:** Python  
**Frameworks & Libraries:** Flask, OpenCV, MediaPipe, scikit-learn  
**Frontend:** HTML, CSS, JavaScript  
**Model Storage:** Pickle (`.p` file)  

---

## 📂 Project Structure

project-root/
├── static/ # ASL images, CSS, JS
├── templates/ # HTML templates (index.html)
├── main.py # Flask application entry point
├── requirements.txt # Project dependencies
└── sign_language_model.p # Trained model file


---

## 📊 Dataset
The model was trained on a **custom ASL alphabet dataset** stored in the `static/` folder.  
Each folder contains labeled images for a specific ASL letter.


---

## ⚙️ Installation & Setup

### 1. Clone the Repository
git clone https://github.com/your-username/sign-language-recognition.git
cd sign-language-recognition

2. Install Dependencies

pip install -r requirements.txt

3. Download Model (If File Size > 100MB)

GitHub’s limit is 100 MB. If the model is stored externally, download it here: Model Download Link
Place it in the project root as sign_language_model.p.

4. Run the Application

run the application main.py


https://github.com/user-attachments/assets/1b7be364-fd98-40e2-b8f3-7a8b6d96d43f
<img width="1224" height="938" alt="Screenshot 2025-08-15 171412" src="https://github.com/user-attachments/assets/97819715-3b31-4fe2-9f26-c9654c2a9db8" />


5. Open in Browser
http://127.0.0.1:5000

<img width="1880" height="1002" alt="Screenshot 2025-08-15 171319" src="https://github.com/user-attachments/assets/875a08d1-0506-407d-b3ee-2039489039ac" />
