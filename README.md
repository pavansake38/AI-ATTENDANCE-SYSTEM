# Multimodal AI Attendance System

An AI-powered attendance management system that uses **Face Recognition and Voice Recognition** to identify students and automate attendance tracking.

The application provides separate interfaces for teachers and students, allowing teachers to manage subjects, enroll students, monitor attendance, and maintain attendance records.

## 🚀 Project Overview

Traditional attendance systems often require manual verification and consume valuable classroom time. This project aims to simplify the attendance process using multimodal biometric authentication.

The system integrates face and voice recognition to provide an additional layer of student identification and automates attendance management through a centralized application.

## ✨ Key Features

### 1. Multimodal Student Authentication
- Face recognition for student identification.
- Voice recognition for additional identity verification.
- Integration of face and voice-processing pipelines.

### 2. Automated Attendance Management
- Webcam-based face recognition.
- Voice-based student verification.
- Automated attendance tracking.
- Attendance record management.

### 3. Teacher Portal
- Teacher authentication.
- Teacher dashboard.
- Subject creation and management.
- Student enrollment management.
- QR-based student enrollment.
- Attendance monitoring.

### 4. Student Portal
- Student authentication.
- Student dashboard.
- Subject enrollment through QR codes.
- Face and voice-based identification.

### 5. Database Management
- Supabase integration.
- Centralized student and teacher data management.
- Subject and enrollment management.
- Attendance record storage.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Backend / Web Framework | Flask |
| Database | Supabase |
| Face Recognition | dlib, OpenCV |
| Voice Recognition | Resemblyzer |
| Machine Learning | Scikit-learn |
| Authentication | bcrypt |
| Version Control | Git, GitHub |

## 🏗️ Project Architecture

The application consists of the following major components:

1. **User Interface:** Streamlit provides separate teacher and student portals.
2. **Authentication Module:** Handles user login and identity verification.
3. **Face Recognition Pipeline:** Processes facial inputs and identifies registered students.
4. **Voice Recognition Pipeline:** Extracts voice embeddings and supports student verification.
5. **Attendance Module:** Manages attendance tracking and records.
6. **Database Layer:** Connects the application to Supabase for persistent data storage.
7. **Landing Page:** Flask-based website presenting the project and its features.

## 📂 Project Structure

The project is organized into modules based on application functionality.

```text
Multimodal-AI-Attendance/
│
├── app.py
├── student_screen.py
├── teacher_screen.py
├── db.py
├── face_pipeline.py
├── voice_pipeline.py
│
├── requirements.txt
├── README.md
│
└── [Other project modules and assets]
```

*Note: Update this structure to match the exact folders and files in your GitHub repository.*

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.9 or compatible version.
- Git.
- Supabase account.
- Webcam and microphone.

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### Step 2: Navigate to the Project Directory

```bash
cd Multimodal-AI-Attendance
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure Supabase

1. Create a Supabase project.
2. Configure the required database tables.
3. Obtain your Supabase project URL and API key.
4. Configure the credentials in the application's database configuration.

Do not upload private API keys or credentials to GitHub.

### Step 6: Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🗄️ Database

The application uses Supabase for persistent data storage.

The database manages information related to:

- Teachers
- Students
- Subjects
- Student-subject enrollment
- Attendance logs

## 🔮 Future Improvements

- Deploy the complete application to a cloud platform.
- Improve face and voice recognition accuracy.
- Introduce real-time attendance analytics.
- Generate downloadable attendance reports.
- Enhance security through stronger multimodal verification.
- Improve the user interface and overall application performance.

## 👨‍💻 Author

**Pavan Teja Sake**

Computer Science and Engineering  
National Institute of Technology, Durgapur

## 📌 Project Status

The application has been developed locally, and its source code is maintained on GitHub. Cloud deployment is not yet completed.

---

⭐ If you find this project interesting, consider giving the repository a star!
