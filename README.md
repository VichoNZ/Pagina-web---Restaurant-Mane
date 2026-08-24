
=======
# Restaurant Mane

Aplicacion fullstack para un restaurante, construida como mini taller con React,
FastAPI, PostgreSQL, Docker y GitHub Actions.

## Stack

- Frontend: React + Vite + CSS Modules
- Backend: FastAPI + SQLAlchemy + Pydantic
- Base de datos: PostgreSQL (SQLite como fallback en desarrollo sin Docker)
- Testing: pytest + FastAPI TestClient
- Contenedores: Docker + Docker Compose
- CI/CD: GitHub Actions

## Variables de entorno

Copiar `.env.example` a `.env` y ajustar los valores:

| Variable | Usada por | Descripcion |
| --- | --- | --- |
| `POSTGRES_USER` | db | Usuario de PostgreSQL |
| `POSTGRES_PASSWORD` | db | Contrasena de PostgreSQL |
| `POSTGRES_DB` | db | Nombre de la base de datos |
| `DATABASE_URL` | backend | Cadena de conexion. Si no se define, usa SQLite local |
| `ALLOWED_ORIGINS` | backend | Origenes permitidos por CORS, separados por comas |
| `VITE_API_URL` | frontend | URL del API que consume el navegador (build arg) |

## Estructura

```txt
restaurant-mane/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   └── routes/
│   │       ├── menu.py
│   │       └── reservations.py
│   ├── tests/
│   │   └── test_main.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json
│   ├── nginx.conf
│   └── Dockerfile
├── .github/
│   └── workflows/
│       └── ci.yml
├── docker-compose.yml
├── .env.example
├── README.md
└── AGENTS.md
```

## Backend local

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Verificar:

- API: `http://localhost:8000`
- Docs: `http://localhost:8000/docs`
- Health: `http://localhost:8000/health`
- Menu: `http://localhost:8000/api/menu`
- Reservas: `http://localhost:8000/api/reservations`

## Frontend local

```powershell
cd frontend
npm install
npm run dev
```

Verificar:

- Sitio: `http://localhost:5173`
- Menu: `http://localhost:5173/menu`
- Reservas: `http://localhost:5173/reservas`
- Contacto: `http://localhost:5173/contacto`

## Tests

```powershell
cd backend
pytest
```

## Docker

Levanta los tres servicios (`db` PostgreSQL, `backend` FastAPI y `frontend`
React servido por Nginx). No requiere tener Python, Node ni PostgreSQL
instalados en el equipo.

```powershell
docker compose up --build
```

Verificar:

- Sitio: `http://localhost:5173`
- API: `http://localhost:8000`

Consultar la base de datos directamente:

```powershell
docker compose exec db psql -U restaurant -d restaurant_mane -c "select * from menu_items;"
```

Detener y borrar los datos de PostgreSQL:

```powershell
docker compose down -v
```

## Endpoints principales

```txt
GET  /health
GET  /api/menu
GET  /api/reservations
POST /api/reservations
```

Ejemplo de reserva:

```powershell
Invoke-RestMethod -Method Post `
  -Uri http://localhost:8000/api/reservations `
  -ContentType "application/json" `
  -Body '{"customer_name":"Vicente","phone":"+56912345678","email":"vicente@example.com","reservation_date":"2026-06-15","reservation_time":"20:00:00","people_count":4,"comment":"Mesa cerca de la ventana"}'
```

