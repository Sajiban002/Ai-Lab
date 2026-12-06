# Ai-Lab

An AI medical assistant that gives a preliminary assessment from symptoms and photos and connects patients with doctors through real-time chat.

## Features

- Symptom analysis with Google Gemini, returning possible conditions and first-aid guidance
- Image analysis with Google Cloud Vision
- Diagnosis history saved per user, exportable to PDF
- Real-time patient-doctor chat (Socket.io)
- Roles: patient, doctor, administrator
- JWT authentication and avatar uploads
- Health news feed with caching
- Charts and an animated 3D assistant on the frontend

## Architecture

```
React frontend (my-app/)
   |-- Python FastAPI service (backend/)   Gemini, Cloud Vision, Cloud Translate, news
   |-- Node.js / Express API (database/)   users, doctors, patients, chat, history
              |-- PostgreSQL (Sequelize)
```

## Tech stack

| Layer | Technologies |
| --- | --- |
| AI service | Python, FastAPI, Google Gemini, Google Cloud Vision, Google Cloud Translate |
| API | Node.js, Express, Sequelize, Socket.io, JWT |
| Database | PostgreSQL |
| Frontend | React, React Router, Three.js, Framer Motion, Recharts, jsPDF |

## Getting started

**Database**: create a PostgreSQL database and import `MedAI.sql`.

**AI service**

```bash
cd backend
pip install -r requirements.txt
# .env: GEMINI_API_KEY
# Google service account key: backend/key/google_credentials.json
uvicorn main:app --reload
```

**API**

```bash
cd database
npm install
# .env: DB_NAME, DB_USER, DB_PASSWORD, DB_HOST, DB_PORT, SECRET_KEY, PORT
node index.js
```

**Frontend**

```bash
cd my-app
npm install
npm start
```

## Disclaimer

This is an educational project. Its output is not a medical diagnosis and does not replace a doctor.

