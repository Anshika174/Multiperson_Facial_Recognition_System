# Multiperson_Facial_Recognition_System
Multiperson Facial Recognition System that detects and identifies multiple faces in real-time using computer vision and machine learning. Suitable for security, attendance, and access control, offering accurate, efficient, and scalable multi-face recognition in images or video streams.
Real-time AI/ML-based system for detecting and recognizing multiple faces using computer vision .

Multiperson Facial Recognition System
Engineered a real-time Multiperson Facial Recognition System leveraging OpenCV, MTCNN, and face_recognition, with a pre-trained deep learning model fine-tuned on a custom dataset. Integrated with a Flask-based web interface, the system detects and identifies multiple individuals simultaneously in live video feeds with high-speed, precision-driven recognition, empowering robust access control and next-level security infrastructure.

🚀 Features

🔍 Real-time face detection and recognition
👥 Supports multiple people simultaneously
🎯 High-accuracy recognition using deep learning models
📷 Webcam/CCTV camera integration
🧠 Modular architecture with training and inference pipeline
📈 Logs and stores recognition results for analysis
🧠 Technologies Used

Technologies Used:

Python
OpenCV
MTCNN
dlib / face_recognition
TensorFlow 
NumPy, Pandas
Flask (for web-based interface)

📂 Folder Structure

📁 multiperson-facial-recognition/ ├── dataset/ # Collected face data ├── model/ # Trained face recognition model ├── src/ │ ├── detect_faces.py # Face detection logic │ ├── train_model.py # Model training script │ ├── recognize.py # Recognition pipeline │ └── app.py # Flask app for live recognition ├── templates/ # HTML templates (Flask) ├── static/ # CSS/JS assets ├── README.md └── requirements.txt

🛠 Installation

Clone the repository:
bash- git clone https://github.com/yourusername/multiperson-facial-recognition.git cd multiperson-facial-recognition


2. Install dependencies:

bash-
pip install -r requirements.txt


3. Run the application:

bash-
python app.py

📸 How It Works

1. Capture and label face images.
2. Train a facial recognition model using embeddings.
3. Use webcam/CCTV feed for real-time detection.
4. Match detected faces with the trained data.
5. Display recognition results on screen or web UI.

📈 Future Enhancements

* 🚪 Access control system integration
* 🧪 Improved accuracy with face embeddings (FaceNet)
* 🌐 Cloud-based storage and dashboard
* 📱 Mobile version for live surveillance

---

## 📬 Contact

For any questions or collaboration ideas, feel free to reach out:

Name:\[Anshika Chaudhary]
Email: \[anshikask05@gmail.com]
LinkedIn:\[https://www.linkedin.com/in/anshika-chaudhary-5115672b7/]

> ⚠ This project is currently under development. Full functionality and documentation will be added soon.
