# Go Panda Cars — gopandacars.in

Live site (GitHub Pages, custom domain **gopandacars.in** kept via `CNAME`):
https://gopandacars.in/ · https://ramakrishnasaiganta.github.io/gopandacars/

## What works now (live)
- Car listing + booking with date/price calculation
- Register / Login, **Customer dashboard** (my bookings, cancel)
- **Admin dashboard** (all bookings confirm/complete/cancel, add/enable/disable cars, customers, revenue stats)
- Demo mode (localStorage) until Firebase config is filled:
  demo admin `admin@gopandacars.in / admin123` — change/remove before real launch.

## Firebase (make it real, multi-device)
1. console.firebase.google.com → create project → Add Web app → copy config into `firebase-config.js`
2. Authentication → enable Email/Password
3. Firestore Database → create → deploy `firestore.rules`
4. Admin = email listed in `ADMIN_EMAILS` in `firebase-config.js`
Then login/bookings sync across devices automatically. No code change needed.

## Django backend (`backend/`)
Full Django project: auth (register/login/logout), customer dashboard,
booking flow, Django Admin for cars/bookings, optional Firebase Admin SDK
Firestore sync (`cars/firebase.py`).

> GitHub Pages cannot run Django — deploy `backend/` to Render/Railway/PythonAnywhere:
```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver   # local
# production: gunicorn config.wsgi (Procfile included), set env from .env.example
```
Point a subdomain (e.g. `api.gopandacars.in`) at the Django host; keep
`gopandacars.in` on GitHub Pages for the front-end.
