
---

### 📘 QUIZZO – Backend Quiz Service
```markdown
# QUIZZO – Backend Quiz Service

## Overview
**QUIZZO** is a backend API service designed to handle **quiz generation, flashcards, and image-based question support**.  
It provides clean REST APIs for frontend integration and is built with **Python (Flask or FastAPI)**.

---

## 🚀 Features
- ✅ Create, update, and delete quizzes  
- ✅ Support for **flashcards** with text and images  
- ✅ RESTful API endpoints for easy frontend integration  
- ✅ Image upload and processing support  
- ✅ Configurable environment settings  

---

## 🛠 Tech Stack
- **Backend**: Python (Flask / FastAPI)  
- **Database**: SQLite / PostgreSQL  
- **Libraries**: Defined in `requirement.txt` (e.g., flask, requests, pillow, etc.)  

---

## 📂 Project Structure
QUIZZO-BACKEND/
  api/
    dependencies.py        # Handles dependencies like DB, services
    routes/                # API routes for different modules
      quiz.py              # Quiz management endpoints
      text_flashcard.py    # Flashcard related APIs
      image.py             # Image upload/processing APIs
      health.py            # Health check endpoint
  app/
    main.py                # Application entry point
  config/
    settings.py            # Environment configurations
  requirement.txt          # Project dependencies




-

## ▶️ Running the Project
1. Clone the repository  
2. Install dependencies:
   ```bash
   pip install -r requirement.txt

python app/main.py
