# CareerPilot AI 🚀

### A Full-Stack Job Search & Career Management Platform

CareerPilot AI is a full-stack web application that helps job seekers organize and manage their career journey in one place.

It provides tools to track job applications, analyze resumes against job descriptions, prepare for interviews, manage important reminders, and monitor job-search progress through analytics.

The project demonstrates full-stack development using React, FastAPI, PostgreSQL, secure authentication, REST APIs, and cloud deployment.

**Live Demo:** https://careerpilot-frontend-8dct.onrender.com

**Backend API:** https://careerpilot-backend-jnhq.onrender.com

**GitHub Repository:** https://github.com/johnbabuakula/CareerPilot-AI

---

## ✨ Key Features

### 1. Secure User Authentication
- User registration and login
- Secure password hashing using Argon2
- JWT-based authentication
- HttpOnly cookie-based sessions
- CSRF protection
- Protected routes and user-specific data access

### 2. Job Application Tracker
- Create, view, update, and delete job applications
- Track company names and job roles
- Manage application statuses:
  - Applied
  - Assessment
  - Interview
  - Selected
  - Rejected
- Search and filter applications
- List and Kanban board views
- Update application statuses directly

### 3. Resume Analyzer
- Upload PDF resumes
- Extract resume text
- Compare resume skills against job descriptions
- Calculate skill match percentage
- Identify missing skills
- Provide skill improvement suggestions

### 4. Interview Preparation Assistant
- Prepare for interviews based on job roles and topics
- Generate questions from predefined question banks
- Submit interview answers
- Receive basic answer feedback
- Save interview preparation sessions

### 5. Career Analytics Dashboard
- Track total job applications
- View application status breakdown
- Monitor application statistics
- Analyze monthly application trends
- Review company-wise application activity

### 6. Smart Reminders
- Create interview reminders
- Set application deadlines
- Schedule follow-up reminders
- Update and delete reminders
- Track completed and pending tasks
- Identify overdue reminders

---

## 📸 Application Screenshots

### Dashboard
![CareerPilot AI Dashboard](docs/screenshots/dashboard.png)

### My Applications
![Job Application Tracker](docs/screenshots/applications.png)

### Resume Analyzer
![Resume Analyzer](docs/screenshots/resume-analyzer.png)

### Interview Preparation
![Interview Preparation](docs/screenshots/interview-prep.png)

### Reminders
![Smart Reminders](docs/screenshots/reminders.png)

### Analytics
![Career Analytics](docs/screenshots/analytics.png)

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, JavaScript |
| Frontend Tooling | Vite 8 |
| Routing | React Router |
| Styling | CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL (Neon) |
| ORM | SQLAlchemy |
| Authentication | JWT, HttpOnly Cookies |
| Password Security | pwdlib, Argon2 |
| CSRF Protection | CSRF Tokens |
| PDF Processing | pypdf |
| Testing | Pytest, FastAPI TestClient |
| Version Control | Git, GitHub |
| Frontend Hosting | Render |
| Backend Hosting | Render |
| Database Hosting | Neon PostgreSQL |

---

## 🏗️ System Architecture

CareerPilot AI follows a frontend-backend architecture.

```text
                  USER
                    |
                    v
          React Frontend (Vite)
                    |
                    v
             REST API Requests
                    |
                    v
             FastAPI Backend
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Auth     Application  Resume
       Router    Router     Analyzer
          |
          +---------+---------+
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Interview  Reminders  Analytics
       Router     Router
                    |
                    v
              SQLAlchemy ORM
                    |
                    v
            Neon PostgreSQL
```

### Project Folder Structure

```text
CareerPilot-AI/
│
├── backend/
│   ├── app/
│   │   ├── core/
│   │   ├── database/
│   │   ├── models/
│   │   ├── routers/
│   │   ├── schemas/
│   │   ├── utils/
│   │   └── main.py
│   │
│   ├── tests/
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── pages/
│   │   ├── api.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   └── package.json
│
├── docs/
│   └── screenshots/
│       ├── dashboard.png
│       ├── applications.png
│       ├── resume-analyzer.png
│       ├── interview-prep.png
│       ├── reminders.png
│       └── analytics.png
│
├── .gitignore
└── README.md
```

---

## 🚀 Live Deployment

The application is deployed using the following services:

| Component | Platform |
|---|---|
| Frontend | Render |
| Backend API | Render |
| Database | Neon PostgreSQL |
| Source Code | GitHub |

**Live Application:** https://careerpilot-frontend-8dct.onrender.com

**API Documentation:** https://careerpilot-backend-jnhq.onrender.com/docs

---

## ⚙️ Local Installation and Setup

### Prerequisites

Install the following:

- Python
- Node.js and npm
- PostgreSQL or a Neon PostgreSQL account
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/johnbabuakula/CareerPilot-AI.git

cd CareerPilot-AI
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Database Configuration

Create a `.env` file inside the `backend/` directory.

Configure your database connection and application settings:

```env
DATABASE_URL=your_postgresql_connection_string

SECRET_KEY=your_secure_random_secret_key

ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

COOKIE_SECURE=false

FRONTEND_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

Replace the placeholder values with your actual configuration.

For local development, configure the database URL supported by the application. Never commit your actual `.env` file or expose database credentials.

Initialize the database using the project's database initialization module:

```bash
python -m app.database.init_db
```

### 4. Start the Backend Server

From the `backend/` directory:

```bash
python -m uvicorn app.main:app --reload
```

Backend URL:

http://localhost:8000

Interactive API documentation:

http://localhost:8000/docs

### 5. Frontend Setup

Open another terminal and navigate to the frontend:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Configure the backend API address if required using the frontend environment variable:

```env
VITE_API_URL=http://localhost:8000
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

http://localhost:5173

---

## 🧪 Testing

The backend includes automated tests covering:

- User authentication
- Job application management
- Interview sessions
- Reminder management
- Resume analysis
- PDF processing

Run the test suite from the `backend/` directory:

```bash
python -m pytest tests/ -v
```

**Last reported test result: 57 tests passed successfully.**

---

## 🔐 Security Features

- Argon2 password hashing
- JWT-based authentication
- HttpOnly authentication cookies
- CSRF token validation
- Origin and Referer validation
- Protected API endpoints
- Environment-based configuration
- User-specific data access

---

## 🎯 Project Objectives

- Simplify job application management.
- Help candidates identify missing resume skills.
- Improve interview preparation.
- Organize interviews and job-search deadlines.
- Provide insights into job-search progress.
- Demonstrate practical full-stack software development skills.

---

## 🔮 Future Enhancements

- LLM-powered resume feedback
- More advanced AI-based interview evaluation
- Personalized learning recommendations
- Email notifications for reminders
- Advanced career analytics and reporting
- Additional integrations with job portals

---

## 👨‍💻 Developer

**John Babu Akula**

B.Tech – Artificial Intelligence and Machine Learning  
SRKR Engineering College

- GitHub: https://github.com/johnbabuakula
- Project: https://github.com/johnbabuakula/CareerPilot-AI
- Live Demo: https://careerpilot-frontend-8dct.onrender.com

---

## 📄 License

This project is currently available as a portfolio project. A formal open-source license can be added separately.