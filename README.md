![Your Drive — Backend](docs/cover.svg)

# Your Drive — Backend

The FastAPI backend powering Your Drive, a cloud storage application that uses Telegram's MTProto API as its storage layer.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-MTProto-26A5E4?style=flat-square&logo=telegram&logoColor=white)

## Overview

This repository is the server side of **Your Drive**, a Drive-style personal cloud storage app. Instead of a conventional object store, files are stored through Telegram's infrastructure: the backend talks to Telegram via Telethon (MTProto) and exposes a REST API that the Flutter client consumes.

## Key features

- **Upload / download / delete API** — dedicated routers (`app/upload.py`, `app/download.py`, `app/delete.py`) mounted under `/api`, plus a health-check root endpoint
- **Telegram-backed storage** — Telethon + `cryptg` for MTProto communication and chunked file processing
- **Authentication helpers** — `passlib[bcrypt]` password hashing and `python-jose[cryptography]` tokens
- **Redis caching** and async file handling (`aiofiles`, `httpx`)
- **Telegram bot bridge** — `app/telegram_bot.py` for bot-side integration

## Related repositories

- Frontend client: [Your_Drive_Frontend](https://github.com/shouvikofficial/Your_Drive_Frontend)
- Backend (this repo): [Your_Drive_backend](https://github.com/shouvikofficial/Your_Drive_backend)

## Tech stack

| Layer | Tools |
| --- | --- |
| Framework | FastAPI + Uvicorn (Python) |
| Storage engine | Telethon (Telegram MTProto), `cryptg` |
| Caching | Redis |
| Security | Passlib (bcrypt), Python-JOSE |
| Dependencies | `requirements.txt` |

## Project structure

```text
.
├── app/
│   ├── main.py          # FastAPI app ("Telegram Drive Worker"), router wiring
│   ├── upload.py        # Upload endpoints
│   ├── download.py      # Download endpoints
│   ├── delete.py        # Delete endpoints
│   └── telegram_bot.py  # Telegram bot bridge
├── requirements.txt
└── test_env.py          # Environment check helper
```

## Getting started

```bash
git clone https://github.com/shouvikofficial/Your_Drive_backend.git
cd Your_Drive_backend
pip install -r requirements.txt
```

Configure the environment variables the app expects (Telegram API identifiers and related settings — check `test_env.py` and the `app/` package for the names; never commit real values), make sure Redis is available, then start the server:

```bash
uvicorn app.main:app --reload
```

Run the [frontend client](https://github.com/shouvikofficial/Your_Drive_Frontend) against it to use the full application.

## Author

**Shouvik Dhali** — CSE graduate, research & development

- GitHub: https://github.com/shouvikofficial
- Portfolio: https://shouvikdhali.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mehshouvik420
