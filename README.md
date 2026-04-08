# Crop Recognition (AgriVision)

AI-assisted crop disease recognition platform with:
- FastAPI backend for image analysis, weather enrichment, AI recommendations, and chat
- React + Vite frontend for upload, dashboards, reports, farms, profile, and chatbot flows
- EfficientNet-B3 PyTorch model integration with Grad-CAM visualization

## Monorepo Structure

```text
Crop_recognition/
  backend/    # FastAPI API, model inference, auth, services
  frontend/   # React UI (Vite + Tailwind)
```

## Core Features

- Crop disease prediction from uploaded leaf images
- Grad-CAM heatmap returned as base64 PNG data URL
- Severity and health scoring
- Weather-aware recommendations (OpenWeather)
- LLM-assisted treatment recommendations and follow-up chat (Groq)
- Email and Google/Firebase auth flows
- Farm, upload, report, dashboard, and profile APIs
- Interactive frontend pages for full workflow

## Tech Stack

Backend:
- FastAPI, Uvicorn
- PyTorch + torchvision (EfficientNet-B3)
- Pillow, NumPy, OpenCV
- SQLAlchemy + PostgreSQL (for Firebase user persistence)
- Firebase Admin SDK
- httpx, python-jose

Frontend:
- React 18 + Vite
- React Router
- Tailwind CSS
- Framer Motion
- React Leaflet
- Firebase Web SDK
- jsPDF/html2pdf

## Prerequisites

- Python 3.10+
- Node.js 18+
- npm 9+
- (Optional) PostgreSQL, if you want persistent Firebase users
- (Required for model inference) PyTorch-compatible environment

## Quick Start

### 1. Clone and open project

```powershell
git clone <your-repo-url>
cd Crop_recognition
```

### 2. Configure environment variables

Create a root `.env` file at `Crop_recognition/.env`.

```env
# Backend API and security
JWT_SECRET_KEY=change-this-in-production
JWT_ALGORITHM=HS256
JWT_EXPIRATION_HOURS=24

# Backend data and CORS
DATABASE_URL=postgresql://user:password@localhost:5432/agrivision
DATABASE_ECHO=False
INIT_DB=false

# Weather integration
WEATHER_API_KEY=your_openweather_api_key

# Groq LLM integration
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.3-70b-versatile

# Firebase Admin (backend)
FIREBASE_CREDENTIALS_PATH=backend/firebase-key.json
FIREBASE_DATABASE_URL=https://your-project.firebaseio.com
FIREBASE_PROJECT_ID=your-firebase-project-id

# Model integration
MODEL_PATH=backend/b3_model.pt
MODEL_CLASSES_PATH=backend/classes.txt
MODEL_IMAGE_SIZE=300

# Frontend env vars (Vite)
VITE_API_BASE_URL=http://127.0.0.1:8000
VITE_FIREBASE_API_KEY=your_firebase_web_api_key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_APP_ID=your-app-id
```

Notes:
- Backend loads env from both `Crop_recognition/.env` and `backend/.env`.
- Keep at least one valid Groq model in `GROQ_MODEL`.

### 3. Run backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```

Backend URLs:
- API root: http://127.0.0.1:8000
- Swagger docs: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/health

### 4. Run frontend

Open a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Frontend URL:
- http://127.0.0.1:5173 (or the Vite port shown in terminal)

## API Overview

Auth:
- `POST /auth/login`
- `POST /auth/register`
- `POST /auth/google`

Analysis and chat:
- `POST /api/analyze`
- `POST /api/chat`

Data endpoints:
- `GET /api/profile`
- `PUT /api/profile`
- `GET /api/uploads`
- `GET /api/farms`
- `POST /api/farms`
- `PUT /api/farms/{farm_id}`
- `DELETE /api/farms/{farm_id}`
- `GET /api/reports`
- `POST /api/reports/generate`
- `DELETE /api/reports/{report_id}`
- `GET /api/dashboard`
- `GET /api/client-overview`

## Frontend Routes

Public:
- `/`
- `/login`
- `/register`

Protected:
- `/overview`
- `/dashboard`
- `/farms`
- `/heatmap`
- `/alerts`
- `/upload`
- `/reports`
- `/profile`
- `/chat`

## Data Behavior and Persistence

- Most application data (uploads, farms, reports, profile) is currently stored in-memory in backend `DataStore`.
- In-memory data resets when backend restarts.
- PostgreSQL is currently used for Firebase-authenticated user creation/lookup in `users` table.
- Set `INIT_DB=true` if you want FastAPI startup to auto-create DB table metadata.

## Model Integration Details

- Default model path: `backend/b3_model.pt`
- Default classes file: `backend/classes.txt`
- Current labels include Apple, Grape, and Tomato classes.
- Model output is converted to:
  - `crop`
  - `disease`
  - `confidence`
  - `gradcam_image`

If model loading fails:
- Verify `MODEL_PATH` and `MODEL_CLASSES_PATH`
- Ensure `torch` and `torchvision` are installed
- Confirm state dict architecture matches EfficientNet-B3 classifier head

## Live Testing

Refer to `backend/TESTING.md` for:
- Swagger-based route testing
- Weather API validation
- Groq recommendation and chat validation
- Firebase ID token flow
- curl examples

## Common Issues

1. Frontend dependency conflict (ERESOLVE)
- This project uses React 18.
- Keep `react-leaflet` on 4.x (`^4.2.1`), not 5.x.

2. Backend returns recommendation fallback message
- Usually missing or invalid `GROQ_API_KEY`.

3. Weather unavailable alerts in `/api/analyze`
- Check `WEATHER_API_KEY`, coordinates, and internet connectivity.

4. Firebase auth failures on `/auth/google`
- Verify service account JSON path and Firebase project alignment.

5. Database errors on Google auth
- Verify `DATABASE_URL` and PostgreSQL reachability.

## Suggested Next Improvements

- Persist farms/uploads/reports in database instead of in-memory store
- Add proper migration tooling (Alembic)
- Add backend test suite (pytest + httpx test client)
- Add frontend unit/integration tests
- Add production-grade CORS and secret management
- Add CI pipeline for lint, test, and build
