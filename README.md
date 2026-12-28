# Stockage

A stock market web app with admin, company and user areas.

## Features
- **Admin:** categories, company verification, stocks, wallet, accounts and reports
- **Company:** manage its profile, stocks and stock prices
- **User:** browse markets and companies, place orders, and view portfolio and wallet

## Built with
React (Vite), Material UI, Recharts, Django, SQLite

## Run it locally
Needs Node.js and Python 3.

```bash
cd Server
python -m venv venv
venv\Scripts\activate        # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver   # http://127.0.0.1:8000
```

```bash
cd Client
npm install
npm run dev
```
