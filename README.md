# ChronoMind AI – Intelligent Student Study Planner

ChronoMind AI is an AI-powered study planning assistant that helps students organize their academic workload efficiently. It extracts information from uploaded documents, prioritizes tasks based on deadlines and importance, and generates personalized study schedules. The system continuously monitors changes and recommends schedule updates while ensuring that every decision remains under the user's control.

---

## Features

- 📄 OCR-based document extractio n
- 🤖 AI-powered study planning
- 📅 Google Calendar integration
- 🔄 Dynamic schedule replanning
- 🔔 Real-time reminders and notifications
- 👤 Google Authentication
- 💬 AI Study Assistant
- 📊 Personalized weekly study plans

---

## Tech Stack

### Backend
- Python
- FastAPI
- Uvicorn
- LangChain
- SQLite
- PaddleOCR
- Google Calendar API
- Server-Sent Events (SSE)

### Frontend
- React
- Vite
- Tailwind CSS
- Firebase Authentication
- Bun / npm

---

## Project Structure

```
chronomind/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── app/
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── package.json
│   ├── vite.config.ts
│   └── ...
│
└── README.md
```

---

# Installation

## Clone the Repository

```bash
git clone <repository-url>
cd chronomind
```

---

# Backend Setup

### 1. Create a Virtual Environment

```bash
python3 -m venv venv
```

### 2. Activate the Virtual Environment

#### macOS / Linux

```bash
source venv/bin/activate
```

#### Windows

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Navigate to the Backend

```bash
cd backend
```

### 5. Start the Backend Server

```bash
python -m uvicorn main:app --reload --port 8000
```

Backend runs at:

```
http://localhost:8000
```

---

# Frontend Setup

Open a new terminal.

### Navigate to the Frontend

```bash
cd frontend
```

### Install Dependencies

Using Bun:

```bash
bun install
```

or

Using npm:

```bash
npm install
```

### Start the Development Server

Using Bun:

```bash
bun run dev
```

or

Using npm:

```bash
npm run dev
```

Frontend runs at:

```
http://localhost:5173
```

---

# Running the Application

1. Start the backend server.
2. Start the frontend server.
3. Open your browser and visit:

```
http://localhost:5173
```

4. Sign in using Google.
5. Upload your study documents.
6. Generate personalized study plans.
7. Review, edit, or approve schedules.
8. Sync approved schedules with Google Calendar.

---

## Architecture

```
                +----------------------+
                |    React Frontend    |
                +----------+-----------+
                           |
                           |
                    REST API / SSE
                           |
                           ▼
                +----------------------+
                |   FastAPI Backend    |
                +----------+-----------+
                           |
        +------------------+------------------+
        |                  |                  |
        ▼                  ▼                  ▼
+---------------+  +----------------+  +---------------+
| Firebase Auth |  |  LangChain AI  |  |  PaddleOCR    |
+---------------+  +----------------+  +---------------+
        |                  |                  |
        +------------------+------------------+
                           |
                           ▼
                   +------------------+
                   |     SQLite DB    |
                   +------------------+
                           |
                           ▼
                Google Calendar API
```

---

## Future Improvements

- Multi-user collaboration
- Mobile application
- AI learning analytics
- Smart revision scheduling
- Voice assistant
- Offline mode
- Multi-language support

---

## Contributors

Power Players Team

---

## License

This project is intended for educational and research purposes.
