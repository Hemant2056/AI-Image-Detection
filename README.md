

# AI vs Real Image Detection Using ResNet18 (Digital Forensics Project)

This project detects whether an image is **AI-generated or real** using a deep-learning model (ResNet18) trained in Google Colab. The model is trained on the CIFAKE dataset and achieves high accuracy in classifying synthetic vs natural images, supporting digital forensic analysis for AI-generated media.

---

## 🎯 Project Goal
To build a machine learning model that distinguishes AI-generated images from real photographs, demonstrating how AI can assist in digital forensics and content authenticity detection.

---

## 📂 Dataset
**CIFAKE Dataset (Kaggle)**  
Real vs AI-generated images  
Link: https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images

---

## 🧠 Model Used
- **ResNet18** (transfer learning)
- Loss: CrossEntropy
- Optimizer: Adam
- Metrics: Accuracy, Confusion Matrix

---

## ✅ Results
- Train Accuracy: ~ **99.7%** *  



---

## 📦 Folder Contents


AI-Image-Detection/
│── AI_Image_Detection.ipynb # Main code (Colab notebook)
│── requirements.txt # Libraries needed

│── README.md
│
├── screenshots/ # Training graphs, results, confusion matrix
└── sample_images/ # Test images (AI + real)


---

## 🚀 How to Run

### 1️⃣ Open in Google Colab  
Upload the notebook or click Colab link (if added)

### 2️⃣ Install requirements


pip install -r requirements.txt


### 3️⃣ Upload CIFAKE dataset
Extract into Colab working directory or mount Google Drive.

### 4️⃣ Run notebook cells
Trains and tests model, prints accuracy & prediction results.

---

## 🎥 Demo Video
https://drive.google.com/file/d/1wk3aSjXoHxUwpI7_DOTVBdAnwqAVYvSR/view?usp=drive_link

---

## 📊 Screenshots Included
- Training accuracy graph  
- Confusion matrix  
- Sample AI vs Real detections

Stored inside `screenshots/`

---

## 👨‍🎓 Author
Hemant Sharma
## Co Author
E. Rahdri  
University of Baltimore – Cyber Forensics Program  
Course: Information System Threat, Attack & Defense / Digital Forensics Project  
Instructor: Dr. Frank Xu  

---

## 📎 References
- CIFAKE Dataset (Kaggle)
- PyTorch ResNet18
- Google Colab

---

## ⭐ Future Improvements
- Try EfficientNet/BiT-M models
- Add web interface (Streamlit)
- Include more AI model image sources (SD, Midjourney)

---

## 📜 License
MIT License