# ManaSahay AI

> **"Mee Prathi Samasyaki Intelligent Sahayam."**

ManaSahay AI is a multilingual personal assistant designed to help ordinary people across India solve everyday problems through text, voice, and document understanding—using simple, accessible Indian-language explanations.

---

## Project Architecture

```text
ManaSahay Ai/
├── backend/              # Python FastAPI REST API + Pydantic + AI/OCR/Supabase services
├── frontend/             # Flutter (Material Design 3) for Android & Responsive Web
├── docs/                 # Architecture, database schema, and API specifications
├── .env.example          # Environment configuration template (never commit .env)
└── README.md             # Setup and development guide
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full system architecture, planned database schema, security controls, and phased roadmap.

---

## Development Phases

- **Phase 1 (Current):** Project architecture, folder structure, FastAPI backend foundation (`/api/health`, `/api/languages`), automated backend tests, and initial responsive Flutter Material 3 Home Screen.
- **Phase 2:** Supabase PostgreSQL schema, RLS policies, authentication (`/api/auth/register`, `/api/auth/login`), and User Dashboard.
- **Phase 3:** Multilingual AI Chat Assistant (`/api/chat`, `/api/chat/history`) with automatic language detection and 14+ Indian languages.
- **Phase 4:** Secure Document Upload (`/api/documents/upload`, `/api/documents/explain`) with OCR, translation, deadlines extraction, and simple-language explanations.
- **Phase 5:** AI Letter Generator (`/api/letters/generate`), verified Government Scheme Assistant (`/api/schemes`), and Multilingual Voice Assistant (`/api/voice/transcribe`).
- **Phase 6:** Responsive Web & Android QA, performance optimization, and deployment preparation.

---

## Setup Instructions

### 1. Environment Variables

Copy the example environment file and configure your keys when needed:

```powershell
Copy-Item .env.example backend\.env
```

> **Security Note:** Never put `AI_API_KEY` or `SUPABASE_SERVICE_ROLE_KEY` in the Flutter `frontend/` codebase. All privileged operations run exclusively through the FastAPI backend.

### 2. Backend Setup (FastAPI)

Prerequisites: Python 3.11+

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Run the backend server:

```powershell
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Interactive API documentation:
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`
- Health check: `http://127.0.0.1:8000/api/health`

Run automated backend tests:

```powershell
pytest
```

### 3. Frontend Setup (Flutter — Android & Web)

Prerequisites: Flutter SDK (3.22+ recommended) with Web and/or Android toolchain.

```powershell
cd frontend
flutter pub get
```

Run on Web (Chrome):

```powershell
flutter run -d chrome --dart-define=API_BASE_URL=http://127.0.0.1:8000
```

Run on Android Emulator / Device (note `10.0.2.2` maps to host `127.0.0.1` in Android Emulator):

```powershell
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000
```

Run Flutter tests:

```powershell
flutter test
```
