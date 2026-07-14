# 🧠 AI-Based Cognitive Impairment Prediction System for Stroke Patients

## 📌 Overview

The **AI-Based Cognitive Impairment Prediction System for Stroke Patients** is a full-stack healthcare application that predicts cognitive impairment in stroke patients using Machine Learning. The system uses routinely collected rehabilitation assessment scores instead of traditional cognitive screening methods, making it useful for patients with communication or motor impairments.

The application provides a secure user authentication system, an interactive dashboard, prediction history, profile management, and AI-powered prediction using a Logistic Regression model.

---

## 🎯 Project Objective

The primary objective of this project is to develop an intelligent clinical decision support system that predicts cognitive impairment in stroke patients using three rehabilitation assessment scores:

- Fugl-Meyer Assessment (FMA)
- Modified Barthel Index (MBI)
- Timed Up and Go (TUG)

The system eliminates the dependency on direct MMSE testing and assists healthcare professionals in making faster rehabilitation decisions.

---

## ✨ Features

- Secure User Registration & Login (JWT Authentication)
- AI-Based Cognitive Impairment Prediction
- Prediction Confidence Score
- Risk Level Classification
- Personalized Medical Recommendations
- Prediction History
- User Profile Management
- Dashboard with Interactive Charts
- CSV Export
- PDF Report Generation
- Modern Healthcare User Interface
- REST API using Flask
- Streamlit Frontend
- MySQL Database Integration

---

## 🧠 Machine Learning

### Algorithm Used

- Logistic Regression

### Input Features

- FMA Score
- MBI Score
- TUG Score

### Output

- Normal Cognition
- Cognitive Impairment

---

## 🛠 Tech Stack

### Frontend
- Streamlit
- HTML
- CSS
- Plotly

### Backend
- Flask
- Flask-CORS
- REST API

### Machine Learning
- Python
- Scikit-learn
- Joblib
- NumPy
- Pandas

### Database
- MySQL
- phpMyAdmin

### Authentication
- JWT
- bcrypt

### API Testing
- Thunder Client

---

## 📂 Project Structure

```
StrokePredictionSystem/
│
├── backend/
│   ├── app.py
│   ├── auth.py
│   ├── database.py
│   ├── routes.py
│   ├── predict.py
│   ├── train_model.py
│   ├── model.py
│   ├── saved_model.pkl
│   ├── scaler.pkl
│   └── requirements.txt
│
├── frontend/
│   ├── Home.py
│   ├── Login.py
│   ├── Register.py
│   ├── Dashboard.py
│   ├── Prediction.py
│   ├── History.py
│   ├── Profile.py
│   ├── About.py
│   ├── Contact.py
│   ├── assets/
│   └── style.css
│
├── database/
│   └── database.sql
│
├── Dataset/
│   └── stroke_dataset.csv
│
├── README.md
└── LICENSE
```

---

## ⚙️ Installation

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/StrokePredictionSystem.git
```

### 2. Navigate to Project

```bash
cd StrokePredictionSystem
```

### 3. Install Backend Dependencies

```bash
cd backend
pip install -r requirements.txt
```

### 4. Configure Database

Start XAMPP

- Apache
- MySQL

Create database

```
stroke_prediction
```

Import

```
database/database.sql
```

Update database credentials in

```
backend/database.py
```

---

### 5. Start Flask Backend

```bash
python app.py
```

Backend URL

```
http://127.0.0.1:5000
```

---

### 6. Start Streamlit Frontend

```bash
cd frontend
python -m streamlit run Home.py
```

Frontend URL

```
http://localhost:8501
```

---

## 📊 API Endpoints

| Method | Endpoint | Description |
|----------|----------------|--------------------------|
| POST | /api/register | Register User |
| POST | /api/login | Login |
| POST | /api/predict | Predict Cognitive Status |
| GET | /api/history | Prediction History |
| DELETE | /api/history/{id} | Delete Prediction |
| GET | /api/profile | User Profile |
| PUT | /api/profile | Update Profile |
| POST | /api/logout | Logout |

---

## 📈 Prediction Workflow

```
Stroke Patient

↓

FMA
MBI
TUG Scores

↓

Machine Learning Model

↓

Prediction

↓

Risk Level

↓

Recommendation

↓

Save to Database
```

---

## 📷 Screenshots

### Home Page

(Add Screenshot)

### Login Page

(Add Screenshot)

### Dashboard

(Add Screenshot)

### Prediction Page

(Add Screenshot)

### Prediction History

(Add Screenshot)

---

## 🎯 Future Enhancements

- Deep Learning Models
- Electronic Health Record Integration
- Cloud Deployment
- Explainable AI (XAI)
- Multi-language Support
- Real Clinical Dataset Integration
- Doctor Appointment Module
- Email Report Delivery

---

## 👩‍💻 Author

**Deepika Poodu**

B.Tech - Computer Science & Engineering (Artificial Intelligence)

---

## 📄 License

This project is developed for educational and research purposes.

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.
# using-machine-learning-to-predict-cognitive-impairment-from-functional-assessments
An AI-powered full-stack healthcare application that predicts cognitive impairment in stroke patients using Machine Learning based on FMA, MBI, and TUG functional assessment scores. Built with Flask, Streamlit, MySQL, and Logistic Regression.
