# Subscription Marketing Platform for Small Businesses (copy 1)

A subscription-based marketing platform for small businesses: a React + TypeScript front end (auth, dashboard, content creator, subscriptions, settings) backed by a Flask API with JWT auth, SQLAlchemy, and Stripe payments.

## What's inside

- Front end (repo root): `App.tsx` with route protection, `AuthContext.tsx`, and pages — `Login`, `Register`, `Dashboard`, `ContentCreator`, `Subscriptions`, `Settings`, `Layout`, `NotFound`.
- `main.py` — the Flask application factory, registering blueprints for auth, users, content, subscriptions, and payments under `/api/*`.
- `requirements.txt` — Flask, Flask-SQLAlchemy, Flask-Cors, PyJWT, Stripe, gunicorn, pytest.
- `Marketing Platform Documentation.md`, `Marketing Platform Development Todo List.md` — documentation and task list.

## Tech

React, TypeScript, React Router; Python, Flask, SQLAlchemy (SQLite by default), Stripe.

## Run

```sh
pip install -r requirements.txt   # back end
```

The front end is a standard Vite-style React app (`npm install`, `npm run dev`).

## Status

Working copy of the platform (duplicate snapshot, retained as "copy 1").
