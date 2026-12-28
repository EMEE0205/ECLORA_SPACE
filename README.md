# ECLORA_SPACE
**Beyond What the Eyes Can See.**

An interactive space exploration platform that takes you from the Observable Universe to the Earth through immersive 3D visualizations, cosmic information and research features.

## Project Setup

### Backend (Python 3.10+)

```powershell
cd backend
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py seed
python manage.py runserver
```

### Frontend (Node.js 18+)

Open a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

### Run both services

```powershell
powershell -ExecutionPolicy Bypass -File run.ps1
```

## Features

- Interactive 3D universe and cosmic hierarchy exploration.
- Cosmic Web, Laniakea, Virgo, Local Group and Milky Way views.
- Solar System, planets, Earth and geographical exploration.
- Cosmic Chronicle with articles, categories and year filters.
- Orbit Explorer.
- Research Hub and educational topics.
- Planet comparisons, moons, asteroids, comets, nebulae and black hole visuals.
- Sky calendar and celestial event information.
- Saved views and discoveries.

## Deployment

### Backend — Render

Root directory: `backend`

Configure the required environment variables:

- `DEBUG=0`
- `SECRET_KEY`
- `ALLOWED_HOSTS`
- `CORS_ORIGINS`
- `DATABASE_URL`
- `NASA_API_KEY` (if required)

### Frontend — Vercel

Root directory: `frontend`

Set `VITE_API_URL` to your deployed backend URL.

See `documentation/AUDIT.md` and `THIRD_PARTY_LICENSES.md` for additional project information.

## API

- `GET /api/entries/`
- `GET /api/orbit/`

## Important

Sign-in is currently a demo and does not provide real authentication. Check the deployment documentation and third-party usage terms before production deployment.
