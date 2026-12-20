<div align="center">

# ✈️ FareHawk

### Track flight prices. Get alerted when fares drop. Book at the right moment.

A self-hosted flight price tracker with price history charts and instant alerts.

[![CI](https://github.com/nissamalamal/farehawk/actions/workflows/ci.yml/badge.svg)](https://github.com/nissamalamal/farehawk/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
[![Stars](https://img.shields.io/github/stars/nissamalamal/farehawk?style=social)](https://github.com/nissamalamal/farehawk/stargazers)

<img src="docs/screenshot.png" alt="FareHawk dashboard" width="900" />

</div>

---

## ✨ Features

| | |
|---|---|
| 🛫 **Track any route** | One-way or return, cabin, passengers, max stops |
| 📈 **Price history** | Charts with lowest, average and highest fares |
| 🎯 **Smart alerts** | When the price hits your target, or drops X% below the 14-day average |
| 🔔 **Notify anywhere** | Telegram, Discord, email, Slack, ntfy and 100+ more via [Apprise](https://github.com/caronc/apprise) |
| 🔒 **Self-hosted** | One Docker command, your data stays with you |
| 🧪 **Try it instantly** | Built-in demo data, no API key needed |

## 🚀 Quick start

**With Docker**

```bash
git clone https://github.com/nissamalamal/farehawk.git
cd farehawk
cp .env.example .env
docker compose up -d --build
```

**With Python 3.10+**

```bash
git clone https://github.com/nissamalamal/farehawk.git
cd farehawk
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                # Windows: copy .env.example .env
uvicorn app.main:app --reload
```

Open **http://localhost:8000** and click **＋ Track a route**.

## ⚙️ Setup

**Real prices:** FareHawk starts with demo data. For live Google Flights prices, get a key from [SerpApi](https://serpapi.com) and add it to `.env`:

```env
PROVIDER=serpapi
SERPAPI_API_KEY=your_key_here
```

**Alerts:** add a notification URL to `.env`, then use the **🔔 Notifications** button in the app to send a test.

```env
APPRISE_URLS=tgram://BOT_TOKEN/CHAT_ID
```

Other formats: `discord://WEBHOOK_ID/WEBHOOK_TOKEN`, `mailto://user:app_password@gmail.com`, `ntfy://ntfy.sh/your-topic`. See [all services](https://github.com/caronc/apprise/wiki).

All other settings are explained in [`.env.example`](.env.example).

## 🧩 Tech stack

**FastAPI** · **SQLAlchemy + SQLite** · **APScheduler** · **Apprise** · **Chart.js** · **Docker**

REST API docs are built in at **http://localhost:8000/docs**.

## 🗺️ Roadmap

- [ ] Flexible dates and a cheapest-day calendar
- [ ] "Buy now or wait?" price prediction
- [ ] More data providers
- [ ] Multi-user login

## 🤝 Contributing

Pull requests are welcome. Run `pytest` and `ruff check .` before opening one. To add a new data source, see `app/providers/`.

## 📄 License

[MIT](LICENSE) © nissamalamal

<div align="center">

If FareHawk saves you money, please give it a ⭐

</div>
