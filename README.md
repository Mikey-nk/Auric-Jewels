# AuricJewels — Full Stack (Django + React)

This repository contains a Django backend (SQLite) and a Vite + React frontend.
Color palette: **Black & Gold**. Product focus: **Bracelets, Necklaces, Anklets**.

## Prerequisites
- Python 3.11+ (recommended)
- Node.js 18+
- (Optional) PyCharm for backend, WebStorm for frontend

## Backend (PyCharm)
```bash
cd backend
python -m venv venv
# Windows:
# venv\Scripts\activate
# macOS/Linux:
# source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py loaddata categories
python manage.py runserver 0.0.0.0:8000
```

## Frontend (WebStorm)
```bash
cd frontend
npm install
npm run dev
```

## API Endpoints
- `GET /api/categories/` — List categories
- `GET /api/products/` — List products (filters: `?category=bracelets|necklaces|anklets`, `?q=search`)
- `GET /api/products/{id}/` — Product detail
- `GET /api/products/featured/` — First 8 products

## Notes
- Image uploads are supported in the backend via `ImageField`; for local dev, add images via Django Admin.
- CORS is open for local development. Restrict in production.
