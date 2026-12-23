# Electronics Store

E-commerce website for electronics.

## Tech Stack
- Backend: Django 5.2 + Django REST Framework + MySQL
- Frontend: React (Vite) + Tailwind CSS

## Backend Setup
```
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```
Create a `.env` file in `backend/` with these variables: `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`.
```
python manage.py migrate
python manage.py runserver
```

## Frontend Setup
```
cd frontend
npm install
npm run dev
```