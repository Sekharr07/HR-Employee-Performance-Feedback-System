# HR Employee Performance Feedback System

A full-stack prototype for collecting employee feedback, managing employee records, and visualizing HR insights through dashboard-style pages.

The repository combines:
- A **Node.js + Express + MongoDB** backend for authentication/user/feedback APIs
- A **Flask + ML/NLP** service for performance analysis
- A **multi-page HTML/CSS/JS frontend** for employee and HR workflows

---

## Overview

This project is designed to support HR and employee feedback workflows:

- Employee login and dashboard access
- HR dashboard and analytics-style pages
- Employee onboarding and task creation forms
- Anonymous-style employee feedback submission
- Feedback data persistence in MongoDB
- ML/NLP-driven performance report generation (Flask service)

---

## Repository Structure

```text
.
├── main.py                        # Flask app + NLP/ML performance analyzer
├── password_script.js             # Express API server (auth/users/feedback)
├── password_modules/
│   └── user.js                    # Mongoose User schema
├── login_sign_page/
│   ├── index.html                 # Login UI
│   ├── backend_link.js            # Login logic + API calls
│   └── style1.css
└── opening_page/
    ├── index_1.html               # Employee dashboard
    ├── hr_homepage.html           # HR admin dashboard
    ├── hr_analytics.html          # HR analytics page
    ├── hr_feedback.html           # Feedback analytics page
    ├── employee_list.html         # Employee list page
    ├── feedback_employee.html     # Feedback submission page
    ├── add-employee.html          # Add employee form
    ├── add-task.html              # Add task form
    └── linker.js                  # Signup/creation helper script
```

---

## Tech Stack

### Frontend
- HTML, CSS, Vanilla JavaScript
- LocalStorage-based UI/session/theme state

### Backend (Node Service)
- Node.js
- Express
- Mongoose
- MongoDB

### ML/NLP Service (Python)
- Flask
- pandas, numpy, scikit-learn
- NLTK (sentiment + text preprocessing)
- Hugging Face Transformers (text generation for report insights)
- PyMongo

---

## High-Level Architecture

1. Frontend pages send requests to the Express server at `http://localhost:3000`.
2. Express handles login, user creation, user listing, and feedback persistence to MongoDB.
3. A separate Flask app in `main.py` exposes performance-analysis endpoints on port `5000`.
4. ML/NLP pipeline processes feedback text, predicts performance score, and generates strengths/recommendations.

---

## API Endpoints

### Express API (`password_script.js`, default port `3000`)

- `POST /login`  
  Validates user email/password.

- `POST /users`  
  Creates a user if email is not already used.

- `GET /users_2`  
  Returns selected user fields.

- `POST /new_user`  
  Creates a user record.

- `POST /feedback`  
  Adds feedback text to a user record.

- `GET /user_3`  
  Returns user names (used for feedback dropdowns).

### Flask API (`main.py`, default port `5000`)

- `POST /api/performace`  
  Accepts employee input and returns generated performance report.

- `GET /`  
  Renders feedback submission form template (expects templates to exist).

- `POST /submit_feedback`  
  Submits feedback, runs prediction, attempts DB persistence.

- `GET /view_feedback`  
  Lists recent feedback entries from MongoDB.

---

## Setup and Run

> This repository currently does not include dependency lock/manifests (e.g., `package.json`, `requirements.txt`), so dependencies are installed manually.

### 1) Prerequisites

- Node.js 18+ and npm
- Python 3.9+
- MongoDB (local instance)

### 2) Install Node dependencies

From repository root:

```bash
npm install express mongoose axios dotenv
```

### 3) Install Python dependencies

From repository root:

```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install flask pandas numpy scikit-learn nltk transformers torch pymongo
```

### 4) Start MongoDB

Ensure MongoDB is running locally (default URI used by Node service is `mongodb://127.0.0.1:27017/myappdb`).

### 5) Run Express server

```bash
node password_script.js
```

### 6) Run Flask ML/NLP service

In a second terminal:

```bash
python main.py
```

### 7) Access UI

Open:

- `login_sign_page/index.html` for login flow
- `opening_page/index_1.html` for employee dashboard
- `opening_page/hr_homepage.html` for HR dashboard

---

## Data and Persistence

- User and feedback records are stored in MongoDB through the Express service.
- Additional UI data (theme preferences, login status, some employee/task lists) is managed in browser LocalStorage.

---

## Current Limitations

- No tracked dependency manifests (`package.json`, `requirements.txt`) in the repository.
- No automated linting/test configuration present in the repository.
- Mixed prototype-level code with partial/in-progress integration between Node and Flask flows.

---

## Suggested Next Improvements

- Add and commit `package.json` and `requirements.txt` (or `pyproject.toml`).
- Add environment-based configuration and secret management.
- Add input validation and secure password handling (hashing/salting).
- Add automated tests and CI workflow.
- Separate frontend, Node API, and ML service into clearer modules/services.

