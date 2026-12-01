# dw-backend

REST API for the DrainWalk website and client: accounts, subscriptions activated by keys, user statistics and a referral system. The web frontend is [spasster/dw-front](https://github.com/spasster/dw-front).

## Features

- Registration and login, JWT tokens (access, refresh, verify), password change, hardware ID (HWID) binding to an account.
- Roles: `CEO`, `MANAGER`, `BETA`, `USER`, `MEDIA`, `VISITOR` and a deactivated state.
- Subscriptions for 30, 90 and 364 days, activated with a subscription key.
- User statistics: registration date, last launch, number of launches, playtime, avatar. Public profile by username and private profile for the owner.
- Referral system: referral codes, referral count and bonus.
- Payment endpoints (`make_payment`, `success`) with the YooKassa library in the requirements.

## API

All routes are under `/api/v1/`:

| Prefix | Endpoints |
|---|---|
| `auth/` | `register/`, `login/`, `refresh/`, `verify/`, `set_hwid/`, `change_password/` |
| `sub/` | `activate_key/` |
| `stat/` | `add_stat/`, `get_user/<username>/`, `get_myself/`, `activate_ref/`, `check_ref/` |
| `payment/` | `make_payment/`, `success/` |

The Django admin is at `/admin/`. The database schema is on [dbdesigner](https://dbdesigner.page.link/MComhmhNASPFz99a6).

## Tech stack

Python 3.12, Django 5.1, Django REST Framework, SimpleJWT, django-cors-headers, django-filter, django-environ, MySQL (`mysqlclient`), Gunicorn, YooKassa, Docker, GitHub Actions.

## Getting started

Needs MySQL with a database named `drainwalk` (user `root`, port 3306, see `dw_backend/settings.py`). The password and host come from the environment variables `DJANGO_DB_PASSWORD` and `DJANGO_DB_HOST`. Also set `DJANGO_SECRET_KEY` (used for Django and for signing JWTs) and `CLOUDFLARE_TURNSTILE_SECRET_KEY`.

```bash
pip install -r requirements.txt
export DJANGO_DB_PASSWORD=...
export DJANGO_DB_HOST=127.0.0.1
python manage.py migrate
python manage.py runserver        # http://127.0.0.1:8000/api/v1/
```

The `Dockerfile` builds a `python:3.12-alpine` image and runs `collectstatic`. The workflow `.github/workflows/docker-image.yml` builds the image and pushes it to Docker Hub on every push and pull request to `main`, using the secrets `DOCKER_USER`, `DOCKER_PASSWORD` and `REPOSITORY_NAME`.

## Project structure

```
authorization/    custom user model, auth views, roles
subscription/     subscriptions and keys
user_statistics/  statistics and referrals
payment/          payment endpoints
file_system/      file model
dw_backend/       Django settings and URLs
```
