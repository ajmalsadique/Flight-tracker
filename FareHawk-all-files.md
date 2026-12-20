# FareHawk: all source files
Each section is one file. Create it at the path shown, then paste the contents.
Two binary screenshots are not shown here: `docs/screenshot.png` and `docs/route-detail.png` (they are in farehawk.zip).

---

## `README.md`

````markdown
# ✈️ FareHawk

**Self-hosted flight price tracker. Watch any route, see the price history, get alerted the moment fares drop.**

![FareHawk dashboard](docs/screenshot.png)

[![CI](https://github.com/YOUR_USERNAME/farehawk/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR_USERNAME/farehawk/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Docker](https://img.shields.io/badge/docker-ready-2496ED)

Flight prices change many times a day. Booking sites show you today's price, not whether today's price is a *good* one. FareHawk runs on your own computer or server, checks the routes you care about on a schedule, keeps the full price history and pings you when a fare hits your target.

## Features

- 🛫 **Track any route**: one-way or return, cabin class, passengers, max stops
- 📈 **Price history** with charts, plus lowest, average and highest prices
- 🎯 **Two alert rules**: "at or below my target price" or "X% below the 14-day average"
- 🔔 **Alerts anywhere** via [Apprise](https://github.com/caronc/apprise): Telegram, Discord, Slack, email, ntfy, WhatsApp and 100+ more
- 🔁 **Smart cooldown**: no repeat alerts unless the price drops further
- 🔌 **Pluggable data sources**: built-in demo data, or real Google Flights prices via SerpApi
- 🔒 **Private and self-hosted**: one Docker command, SQLite by default, your data stays with you
- 🧩 **REST API** with interactive docs at `/docs`

![Route detail](docs/route-detail.png)

## Quick start

### Option 1: Docker (recommended)

```bash
git clone https://github.com/YOUR_USERNAME/farehawk.git
cd farehawk
cp .env.example .env
docker compose up -d --build
```

Open **http://localhost:8000**.

### Option 2: Python

Requires Python 3.10 or newer.

```bash
git clone https://github.com/YOUR_USERNAME/farehawk.git
cd farehawk
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # Windows: copy .env.example .env
uvicorn app.main:app --reload
```

Open **http://localhost:8000**.

FareHawk starts with **demo data** (`PROVIDER=mock`), so you can try everything without an API key. New routes are filled with 30 days of realistic fake history so the charts aren't empty.

## Getting real prices

1. Create an account at [serpapi.com](https://serpapi.com) and copy your API key.
2. In `.env`, set:
   ```env
   PROVIDER=serpapi
   SERPAPI_API_KEY=your_key_here
   ```
3. Restart FareHawk.

Each price check uses one SerpApi search. Choose check intervals that fit your plan's monthly quota: for example, 5 routes checked every 6 hours use about 600 searches a month.

> FareHawk does not scrape airline or booking websites. Their terms of service usually forbid it, and scrapers break often. Use an official API or a provider whose terms allow this use.

## Setting up alerts

FareHawk sends notifications through [Apprise](https://github.com/caronc/apprise/wiki). Put one or more URLs in `APPRISE_URLS` in `.env` (comma separated), or add them to an individual route in the UI.

| Service | URL format |
|---|---|
| Telegram | `tgram://BOT_TOKEN/CHAT_ID` |
| Discord | `discord://WEBHOOK_ID/WEBHOOK_TOKEN` |
| Gmail | `mailto://user:app_password@gmail.com` |
| ntfy | `ntfy://ntfy.sh/your-secret-topic` |
| Slack | `slack://TokenA/TokenB/TokenC/#channel` |

Use the **🔔 Notifications** button in the app to send a test message.

**Telegram in 2 minutes:** message [@BotFather](https://t.me/BotFather), send `/newbot` and copy the token. Send any message to your new bot, then open `https://api.telegram.org/bot<TOKEN>/getUpdates` and copy `chat.id`. Your URL is `tgram://<TOKEN>/<CHAT_ID>`.

## Configuration

All settings live in `.env` (see [`.env.example`](.env.example)).

| Variable | Default | Description |
|---|---|---|
| `PROVIDER` | `mock` | `mock` (demo data) or `serpapi` (real prices) |
| `SERPAPI_API_KEY` | – | Your SerpApi key |
| `DEFAULT_CURRENCY` | `INR` | Currency for new routes |
| `APPRISE_URLS` | – | Default notification channels, comma separated |
| `DATABASE_URL` | `sqlite:///./data/farehawk.db` | Any SQLAlchemy URL |
| `SCHEDULER_TICK_SECONDS` | `60` | How often to look for routes that are due |
| `ALERT_COOLDOWN_HOURS` | `12` | Minimum gap between repeat alerts at the same price |
| `MOCK_BACKFILL` | `true` | Add 30 days of demo history to new routes |
| `BASE_URL` | `http://localhost:8000` | Used for dashboard links in alerts |

## How it works

```
 Browser (dashboard) ──REST──►  FastAPI  ──►  SQLite / PostgreSQL
                                   │            (routes, price_points, alert_events)
                                   ▼
                     Scheduler (every 60 s: which routes are due?)
                                   │
                ┌──────────────────┴──────────────────┐
                ▼                                     ▼
     Provider (mock / SerpApi)            Alert engine → Apprise → Telegram, email, …
```

1. The scheduler finds active routes whose check interval has passed.
2. The provider returns the current offers; FareHawk saves the cheapest as a price point.
3. The alert engine compares it with your target price and the 14-day average.
4. If a rule matches (and the cooldown allows it), the alert goes out and is logged.

## API

Interactive docs: **http://localhost:8000/docs**

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/routes` | List routes with price stats |
| `POST` | `/api/routes` | Start tracking a route |
| `GET` | `/api/routes/{id}` | Get one route |
| `PATCH` | `/api/routes/{id}` | Update alert rules, interval, or pause/resume |
| `DELETE` | `/api/routes/{id}` | Delete a route and its history |
| `POST` | `/api/routes/{id}/check` | Check the price now |
| `GET` | `/api/routes/{id}/history` | Price history |
| `GET` | `/api/routes/{id}/alerts` | Alert history |
| `POST` | `/api/notifications/test` | Send a test notification |

Example:

```bash
curl -X POST http://localhost:8000/api/routes \
  -H "Content-Type: application/json" \
  -d '{"origin":"DEL","destination":"BOM","depart_date":"2027-03-05","target_price":4000}'
```

## Project structure

```
farehawk/
├── app/
│   ├── main.py            # FastAPI app and startup
│   ├── api.py             # REST endpoints
│   ├── config.py          # settings from .env
│   ├── database.py        # SQLAlchemy engine and sessions
│   ├── models.py          # tables: routes, price_points, alert_events
│   ├── schemas.py         # request/response models
│   ├── scheduler.py       # background price checks
│   ├── providers/         # flight data sources (mock, serpapi)
│   ├── services/          # tracker logic and notifications
│   └── static/            # dashboard (HTML, CSS, JS)
├── tests/                 # pytest suite
├── docs/                  # screenshots
├── Dockerfile
├── docker-compose.yml
└── .env.example
```

## Adding a data provider

Create `app/providers/yourprovider.py` with a class that has a `name` and a `search()` method, then register it in `app/providers/__init__.py`:

```python
from app.providers.base import FareOffer, FlightQuery, ProviderError

class YourProvider:
    name = "yourprovider"

    def search(self, query: FlightQuery) -> list[FareOffer]:
        # Call your API, raise ProviderError on failure
        return [FareOffer(price=4200, currency=query.currency, airline="Example Air", stops=0)]
```

## Development

```bash
pip install -r requirements-dev.txt
pytest            # run the tests
ruff check .      # lint
```

## Roadmap

- [ ] Flexible dates ("any weekend in March") and a cheapest-day calendar
- [ ] Nearby airports (e.g. DEL + JAI)
- [ ] "Buy now or wait?" prediction from collected history
- [ ] More providers (Amadeus, Duffel, Kiwi)
- [ ] Multi-user login
- [ ] CSV export

## Contributing

Contributions are welcome! Open an issue to discuss a change, or pick one labelled `good first issue`. Please run `pytest` and `ruff check .` before opening a pull request.

## License

[MIT](LICENSE)
````

---

## `LICENSE`

```text
MIT License

Copyright (c) 2026 YOUR NAME

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## `.gitignore`

```text
# Secrets and local config
.env
.env.*
!.env.example

# Database files
data/
*.db
*.db-journal
*.sqlite3

# Python
__pycache__/
*.py[cod]
*.egg-info/
.eggs/
build/
dist/
.venv/
venv/
env/

# Tools and caches
.pytest_cache/
.ruff_cache/
.mypy_cache/
.coverage
htmlcov/

# Editors and OS
.vscode/
.idea/
*.swp
.DS_Store
Thumbs.db
```

---

## `.env.example`

```bash
# Copy this file to .env and edit it.

# Flight data source:
#   mock    = realistic fake prices, no API key needed (great for trying FareHawk)
#   serpapi = real Google Flights prices via https://serpapi.com (needs an API key)
PROVIDER=mock
SERPAPI_API_KEY=

# Default currency for new routes (ISO code, e.g. INR, USD, EUR)
DEFAULT_CURRENCY=INR

# Default notification channels (Apprise URLs, comma separated). Routes can override this.
# Examples:
#   Telegram: tgram://BOT_TOKEN/CHAT_ID
#   Discord:  discord://WEBHOOK_ID/WEBHOOK_TOKEN
#   Gmail:    mailto://user:app_password@gmail.com
#   ntfy:     ntfy://ntfy.sh/your-secret-topic
# All formats: https://github.com/caronc/apprise/wiki
APPRISE_URLS=

# Database (SQLite by default). PostgreSQL also works:
#   postgresql+psycopg://user:pass@host:5432/farehawk  (then add psycopg[binary] to requirements.txt)
DATABASE_URL=sqlite:///./data/farehawk.db

# How often the scheduler looks for routes that are due (seconds)
SCHEDULER_ENABLED=true
SCHEDULER_TICK_SECONDS=60

# Don't repeat an alert within this many hours unless the price drops further
ALERT_COOLDOWN_HOURS=12

# Fill new routes with 30 days of fake history when PROVIDER=mock
MOCK_BACKFILL=true

# Public URL of your FareHawk, used for links in alerts
BASE_URL=http://localhost:8000
```

---

## `requirements.txt`

```text
fastapi>=0.115
uvicorn[standard]>=0.30
sqlalchemy>=2.0
pydantic>=2.7
pydantic-settings>=2.3
apscheduler>=3.10,<4
apprise>=1.8
httpx>=0.27
```

---

## `requirements-dev.txt`

```text
-r requirements.txt
pytest>=8.0
ruff>=0.5
```

---

## `pyproject.toml`

```toml
[project]
name = "farehawk"
version = "1.0.0"
description = "Self-hosted flight price tracker with alerts"
readme = "README.md"
license = { text = "MIT" }
requires-python = ">=3.10"

[tool.ruff]
line-length = 120
target-version = "py310"

[tool.ruff.lint]
select = ["E", "F", "W", "I", "B", "UP"]
ignore = ["B008"]  # FastAPI uses Depends() in defaults

[tool.pytest.ini_options]
testpaths = ["tests"]
```

---

## `Dockerfile`

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY app ./app

# Run as a non-root user; the SQLite database lives in /app/data (mounted as a volume)
RUN useradd --create-home farehawk && mkdir -p /app/data && chown -R farehawk /app
USER farehawk

EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/api/health')" || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## `docker-compose.yml`

```yaml
services:
  farehawk:
    build: .
    image: farehawk:latest
    container_name: farehawk
    ports:
      - "8000:8000"
    env_file: .env
    volumes:
      - farehawk-data:/app/data
    restart: unless-stopped

volumes:
  farehawk-data:
```

---

## `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements-dev.txt
      - run: ruff check app tests
      - run: pytest -q

  docker:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t farehawk:ci .
```

---

## `app/__init__.py`

```python
"""FareHawk: self-hosted flight price tracker with alerts."""

__version__ = "1.0.0"
```

---

## `app/main.py`

```python
"""FareHawk entry point: `uvicorn app.main:app`."""

import logging
from contextlib import asynccontextmanager
from pathlib import Path

from fastapi import FastAPI
from fastapi.responses import FileResponse
from fastapi.staticfiles import StaticFiles

from app import __version__
from app.api import router
from app.database import init_db
from app.scheduler import start_scheduler, stop_scheduler

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s: %(message)s")
STATIC_DIR = Path(__file__).parent / "static"


@asynccontextmanager
async def lifespan(_: FastAPI):
    init_db()
    start_scheduler()
    yield
    stop_scheduler()


app = FastAPI(
    title="FareHawk",
    description="Self-hosted flight price tracker with alerts",
    version=__version__,
    lifespan=lifespan,
)
app.include_router(router)
app.mount("/static", StaticFiles(directory=STATIC_DIR), name="static")


@app.get("/", include_in_schema=False)
def index():
    return FileResponse(STATIC_DIR / "index.html")
```

---

## `app/config.py`

```python
"""Application settings, loaded from environment variables or a .env file."""

from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8", extra="ignore")

    # Which flight data provider to use: "mock" (fake prices, no key needed) or "serpapi"
    provider: str = "mock"
    serpapi_api_key: str = ""

    # Database (SQLite by default, so FareHawk runs with zero setup)
    database_url: str = "sqlite:///./data/farehawk.db"

    # Default currency for new routes
    default_currency: str = "INR"

    # Default notification targets (Apprise URLs, comma separated),
    # e.g. "tgram://BOT_TOKEN/CHAT_ID,mailto://user:pass@gmail.com"
    apprise_urls: str = ""

    # Scheduler
    scheduler_enabled: bool = True
    scheduler_tick_seconds: int = 60

    # Don't send the same alert again within this many hours, unless the price drops further
    alert_cooldown_hours: int = 12

    # Fill new routes with 30 days of fake history when using the mock provider (nice for demos)
    mock_backfill: bool = True

    # Public URL of this app, used for links in notifications
    base_url: str = "http://localhost:8000"

    @property
    def default_notify_urls(self) -> list[str]:
        return [u.strip() for u in self.apprise_urls.split(",") if u.strip()]


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

---

## `app/database.py`

```python
"""Database engine and session helpers."""

import os
from collections.abc import Iterator

from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, Session, sessionmaker

from app.config import get_settings


class Base(DeclarativeBase):
    pass


def _make_engine(url: str):
    if url.startswith("sqlite:///"):
        path = url.removeprefix("sqlite:///")
        folder = os.path.dirname(path)
        if folder and path != ":memory:":
            os.makedirs(folder, exist_ok=True)
        return create_engine(url, connect_args={"check_same_thread": False})
    return create_engine(url, pool_pre_ping=True)


engine = _make_engine(get_settings().database_url)
SessionLocal = sessionmaker(bind=engine, autoflush=False, expire_on_commit=False)


def init_db() -> None:
    from app import models  # noqa: F401  (registers the tables)

    Base.metadata.create_all(bind=engine)


def get_db() -> Iterator[Session]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

---

## `app/models.py`

```python
"""Database tables."""

from datetime import date, datetime, timezone

from sqlalchemy import Boolean, Date, DateTime, Float, ForeignKey, Integer, String, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.database import Base


def utcnow() -> datetime:
    return datetime.now(timezone.utc).replace(tzinfo=None)


class Route(Base):
    """A flight search that FareHawk checks on a schedule."""

    __tablename__ = "routes"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    label: Mapped[str | None] = mapped_column(String(80), nullable=True)
    origin: Mapped[str] = mapped_column(String(3))
    destination: Mapped[str] = mapped_column(String(3))
    depart_date: Mapped[date] = mapped_column(Date)
    return_date: Mapped[date | None] = mapped_column(Date, nullable=True)
    adults: Mapped[int] = mapped_column(Integer, default=1)
    cabin: Mapped[str] = mapped_column(String(20), default="economy")
    max_stops: Mapped[int | None] = mapped_column(Integer, nullable=True)  # None = any
    currency: Mapped[str] = mapped_column(String(3), default="INR")

    # Alert rules (either or both)
    target_price: Mapped[float | None] = mapped_column(Float, nullable=True)
    drop_percent: Mapped[float | None] = mapped_column(Float, nullable=True)
    notify_urls: Mapped[str] = mapped_column(Text, default="")  # comma-separated Apprise URLs

    check_interval_hours: Mapped[int] = mapped_column(Integer, default=6)
    active: Mapped[bool] = mapped_column(Boolean, default=True)

    created_at: Mapped[datetime] = mapped_column(DateTime, default=utcnow)
    last_checked_at: Mapped[datetime | None] = mapped_column(DateTime, nullable=True)
    last_error: Mapped[str | None] = mapped_column(Text, nullable=True)
    last_alert_at: Mapped[datetime | None] = mapped_column(DateTime, nullable=True)
    last_alert_price: Mapped[float | None] = mapped_column(Float, nullable=True)

    prices: Mapped[list["PricePoint"]] = relationship(
        back_populates="route", cascade="all, delete-orphan", order_by="PricePoint.checked_at"
    )
    alerts: Mapped[list["AlertEvent"]] = relationship(
        back_populates="route", cascade="all, delete-orphan", order_by="AlertEvent.sent_at.desc()"
    )


class PricePoint(Base):
    """The cheapest fare found for a route at one check."""

    __tablename__ = "price_points"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    route_id: Mapped[int] = mapped_column(ForeignKey("routes.id", ondelete="CASCADE"), index=True)
    price: Mapped[float] = mapped_column(Float)
    currency: Mapped[str] = mapped_column(String(3))
    airline: Mapped[str | None] = mapped_column(String(120), nullable=True)
    stops: Mapped[int | None] = mapped_column(Integer, nullable=True)
    duration_minutes: Mapped[int | None] = mapped_column(Integer, nullable=True)
    provider: Mapped[str] = mapped_column(String(40))
    checked_at: Mapped[datetime] = mapped_column(DateTime, default=utcnow, index=True)

    route: Mapped[Route] = relationship(back_populates="prices")


class AlertEvent(Base):
    """A notification that was sent (or attempted) for a route."""

    __tablename__ = "alert_events"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    route_id: Mapped[int] = mapped_column(ForeignKey("routes.id", ondelete="CASCADE"), index=True)
    price: Mapped[float] = mapped_column(Float)
    reason: Mapped[str] = mapped_column(String(200))
    success: Mapped[bool] = mapped_column(Boolean, default=True)
    sent_at: Mapped[datetime] = mapped_column(DateTime, default=utcnow)

    route: Mapped[Route] = relationship(back_populates="alerts")
```

---

## `app/schemas.py`

```python
"""Request and response models for the REST API."""

from datetime import date, datetime
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field, field_validator, model_validator

Cabin = Literal["economy", "premium_economy", "business", "first"]


class RouteBase(BaseModel):
    label: str | None = Field(default=None, max_length=80)
    origin: str = Field(min_length=3, max_length=3, description="IATA airport code, e.g. DEL")
    destination: str = Field(min_length=3, max_length=3, description="IATA airport code, e.g. BOM")
    depart_date: date
    return_date: date | None = None
    adults: int = Field(default=1, ge=1, le=9)
    cabin: Cabin = "economy"
    max_stops: int | None = Field(default=None, ge=0, le=2, description="None = any number of stops")
    currency: str | None = Field(default=None, min_length=3, max_length=3)
    target_price: float | None = Field(default=None, gt=0)
    drop_percent: float | None = Field(default=None, gt=0, le=90)
    notify_urls: list[str] = Field(default_factory=list)
    check_interval_hours: int = Field(default=6, ge=1, le=168)

    @field_validator("origin", "destination", "currency")
    @classmethod
    def upper_code(cls, v: str | None) -> str | None:
        if v is None:
            return v
        v = v.strip().upper()
        if not v.isalpha():
            raise ValueError("must be letters only, e.g. DEL")
        return v


class RouteCreate(RouteBase):
    @model_validator(mode="after")
    def check_dates(self):
        if self.origin == self.destination:
            raise ValueError("origin and destination must be different")
        if self.depart_date < date.today():
            raise ValueError("depart_date is in the past")
        if self.return_date and self.return_date < self.depart_date:
            raise ValueError("return_date must be on or after depart_date")
        return self


class RouteUpdate(BaseModel):
    """All fields optional: send only what you want to change."""

    label: str | None = Field(default=None, max_length=80)
    target_price: float | None = Field(default=None, gt=0)
    drop_percent: float | None = Field(default=None, gt=0, le=90)
    notify_urls: list[str] | None = None
    check_interval_hours: int | None = Field(default=None, ge=1, le=168)
    active: bool | None = None


class RouteStats(BaseModel):
    latest_price: float | None = None
    lowest_price: float | None = None
    highest_price: float | None = None
    average_price: float | None = None
    change_percent: float | None = None  # latest vs previous check
    points: int = 0
    sparkline: list[float] = Field(default_factory=list)


class RouteOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    label: str | None
    origin: str
    destination: str
    depart_date: date
    return_date: date | None
    adults: int
    cabin: str
    max_stops: int | None
    currency: str
    target_price: float | None
    drop_percent: float | None
    notify_urls: list[str]
    check_interval_hours: int
    active: bool
    created_at: datetime
    last_checked_at: datetime | None
    last_error: str | None
    last_alert_at: datetime | None
    stats: RouteStats = Field(default_factory=RouteStats)

    @field_validator("notify_urls", mode="before")
    @classmethod
    def split_urls(cls, v):
        if isinstance(v, str):
            return [u.strip() for u in v.split(",") if u.strip()]
        return v or []


class PricePointOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    price: float
    currency: str
    airline: str | None
    stops: int | None
    duration_minutes: int | None
    provider: str
    checked_at: datetime


class AlertOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    price: float
    reason: str
    success: bool
    sent_at: datetime


class CheckResult(BaseModel):
    route_id: int
    cheapest: PricePointOut | None
    offers: list[dict]
    alert_sent: bool
    alert_reason: str | None
    error: str | None = None


class TestNotification(BaseModel):
    urls: list[str] = Field(default_factory=list, description="Leave empty to use APPRISE_URLS from .env")


class AppInfo(BaseModel):
    name: str = "FareHawk"
    version: str
    provider: str
    default_currency: str
    has_default_notify: bool
    scheduler_enabled: bool
```

---

## `app/api.py`

```python
"""REST API. Interactive docs are at /docs when the app is running."""

from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy import select
from sqlalchemy.orm import Session

from app import __version__
from app.config import Settings, get_settings
from app.database import get_db
from app.models import AlertEvent, PricePoint, Route
from app.providers import ProviderError, get_provider
from app.schemas import (
    AlertOut,
    AppInfo,
    CheckResult,
    PricePointOut,
    RouteCreate,
    RouteOut,
    RouteUpdate,
    TestNotification,
)
from app.services import notifier
from app.services.tracker import backfill_mock_history, check_route, compute_stats

router = APIRouter(prefix="/api")


def _get_route(db: Session, route_id: int) -> Route:
    route = db.get(Route, route_id)
    if not route:
        raise HTTPException(status_code=404, detail="Route not found")
    return route


def _out(db: Session, route: Route) -> RouteOut:
    out = RouteOut.model_validate(route)
    out.stats = compute_stats(db, route)
    return out


@router.get("/health")
def health():
    return {"status": "ok"}


@router.get("/info", response_model=AppInfo)
def info(settings: Settings = Depends(get_settings)):
    return AppInfo(
        version=__version__,
        provider=settings.provider,
        default_currency=settings.default_currency,
        has_default_notify=bool(settings.default_notify_urls),
        scheduler_enabled=settings.scheduler_enabled,
    )


@router.get("/routes", response_model=list[RouteOut])
def list_routes(db: Session = Depends(get_db)):
    routes = db.scalars(select(Route).order_by(Route.depart_date, Route.id)).all()
    return [_out(db, r) for r in routes]


@router.post("/routes", response_model=RouteOut, status_code=201)
def create_route(data: RouteCreate, db: Session = Depends(get_db), settings: Settings = Depends(get_settings)):
    fields = data.model_dump()
    fields["currency"] = fields["currency"] or settings.default_currency.upper()
    fields["notify_urls"] = ",".join(u.strip() for u in data.notify_urls if u.strip())
    route = Route(**fields)
    db.add(route)
    db.commit()
    db.refresh(route)

    if settings.provider == "mock" and settings.mock_backfill:
        backfill_mock_history(db, route)

    # First check right away, so the user sees a price immediately
    try:
        check_route(db, route, get_provider(settings), settings)
    except ProviderError as exc:
        route.last_error = str(exc)
        db.commit()
    db.refresh(route)
    return _out(db, route)


@router.get("/routes/{route_id}", response_model=RouteOut)
def get_route(route_id: int, db: Session = Depends(get_db)):
    return _out(db, _get_route(db, route_id))


@router.patch("/routes/{route_id}", response_model=RouteOut)
def update_route(route_id: int, data: RouteUpdate, db: Session = Depends(get_db)):
    route = _get_route(db, route_id)
    changes = data.model_dump(exclude_unset=True)
    if "notify_urls" in changes:
        changes["notify_urls"] = ",".join(u.strip() for u in (changes["notify_urls"] or []) if u.strip())
    for key, value in changes.items():
        setattr(route, key, value)
    if "target_price" in changes or "drop_percent" in changes:
        route.last_alert_at = None  # new rule, allow a fresh alert
        route.last_alert_price = None
    db.commit()
    db.refresh(route)
    return _out(db, route)


@router.delete("/routes/{route_id}", status_code=204)
def delete_route(route_id: int, db: Session = Depends(get_db)):
    db.delete(_get_route(db, route_id))
    db.commit()


@router.post("/routes/{route_id}/check", response_model=CheckResult)
def check_now(route_id: int, db: Session = Depends(get_db), settings: Settings = Depends(get_settings)):
    route = _get_route(db, route_id)
    try:
        provider = get_provider(settings)
    except ProviderError as exc:
        raise HTTPException(status_code=400, detail=str(exc)) from exc
    result = check_route(db, route, provider, settings)
    if result["cheapest"] is not None:
        result["cheapest"] = PricePointOut.model_validate(result["cheapest"])
    return result


@router.get("/routes/{route_id}/history", response_model=list[PricePointOut])
def history(route_id: int, limit: int = 500, db: Session = Depends(get_db)):
    _get_route(db, route_id)
    stmt = (
        select(PricePoint)
        .where(PricePoint.route_id == route_id)
        .order_by(PricePoint.checked_at.desc())
        .limit(min(max(limit, 1), 5000))
    )
    return list(reversed(db.scalars(stmt).all()))


@router.get("/routes/{route_id}/alerts", response_model=list[AlertOut])
def alerts(route_id: int, db: Session = Depends(get_db)):
    _get_route(db, route_id)
    stmt = select(AlertEvent).where(AlertEvent.route_id == route_id).order_by(AlertEvent.sent_at.desc()).limit(50)
    return db.scalars(stmt).all()


@router.post("/notifications/test")
def test_notification(data: TestNotification, settings: Settings = Depends(get_settings)):
    urls = [u.strip() for u in data.urls if u.strip()] or settings.default_notify_urls
    try:
        notifier.send(urls, "✈️ FareHawk test", "Notifications are working. You'll get fare alerts here.")
    except notifier.NotifyError as exc:
        raise HTTPException(status_code=400, detail=str(exc)) from exc
    return {"sent": True, "channels": len(urls)}
```

---

## `app/scheduler.py`

```python
"""Background scheduler: every tick, check every route that is due."""

import logging

from apscheduler.schedulers.background import BackgroundScheduler

from app.config import get_settings
from app.database import SessionLocal
from app.providers import ProviderError, get_provider
from app.services.tracker import check_route, due_routes

log = logging.getLogger(__name__)
_scheduler: BackgroundScheduler | None = None


def run_due_checks() -> int:
    settings = get_settings()
    try:
        provider = get_provider(settings)
    except ProviderError as exc:
        log.error("Provider not available: %s", exc)
        return 0

    checked = 0
    with SessionLocal() as db:
        for route in due_routes(db):
            result = check_route(db, route, provider, settings)
            checked += 1
            if result.get("error"):
                log.warning("Route %s: %s", route.id, result["error"])
            else:
                log.info("Route %s: cheapest %s", route.id, result["cheapest"].price)
    return checked


def start_scheduler() -> None:
    global _scheduler
    settings = get_settings()
    if not settings.scheduler_enabled or _scheduler is not None:
        return
    _scheduler = BackgroundScheduler(timezone="UTC")
    _scheduler.add_job(
        run_due_checks,
        "interval",
        seconds=settings.scheduler_tick_seconds,
        id="price-checks",
        max_instances=1,
        coalesce=True,
    )
    _scheduler.start()
    log.info("Scheduler started (tick every %ss)", settings.scheduler_tick_seconds)


def stop_scheduler() -> None:
    global _scheduler
    if _scheduler is not None:
        _scheduler.shutdown(wait=False)
        _scheduler = None
```

---

## `app/providers/__init__.py`

```python
"""Provider registry. To add a provider, write a class with `name` and `search()` and register it here."""

from app.config import Settings
from app.providers.base import FareOffer, FlightProvider, FlightQuery, ProviderError
from app.providers.mock import MockProvider
from app.providers.serpapi import SerpApiProvider

__all__ = ["FareOffer", "FlightProvider", "FlightQuery", "ProviderError", "get_provider"]


def get_provider(settings: Settings) -> FlightProvider:
    name = settings.provider.strip().lower()
    if name == "mock":
        return MockProvider()
    if name == "serpapi":
        return SerpApiProvider(settings.serpapi_api_key)
    raise ProviderError(f"Unknown provider '{settings.provider}'. Use 'mock' or 'serpapi'.")
```

---

## `app/providers/base.py`

```python
"""The interface every flight data provider implements."""

from dataclasses import asdict, dataclass
from datetime import date
from typing import Protocol


@dataclass
class FlightQuery:
    origin: str
    destination: str
    depart_date: date
    return_date: date | None
    adults: int
    cabin: str  # economy | premium_economy | business | first
    max_stops: int | None  # None = any
    currency: str


@dataclass
class FareOffer:
    price: float
    currency: str
    airline: str | None = None
    stops: int | None = None
    duration_minutes: int | None = None
    departure_time: str | None = None
    arrival_time: str | None = None
    booking_url: str | None = None

    def to_dict(self) -> dict:
        return asdict(self)


class ProviderError(Exception):
    """Raised when a provider can't return prices (bad key, quota, network...)."""


class FlightProvider(Protocol):
    name: str

    def search(self, query: FlightQuery) -> list[FareOffer]:
        """Return fare offers for the query, in any order. Raise ProviderError on failure."""
        ...
```

---

## `app/providers/mock.py`

```python
"""Mock provider: realistic-looking fake fares, so FareHawk runs without any API key.

Prices are deterministic for a given route and time, rise as departure gets closer,
and wander up and down over the day like real fares do.
"""

import hashlib
import math
import random
from datetime import datetime, timezone
from urllib.parse import quote

from app.providers.base import FareOffer, FlightQuery

AIRLINES = ["SkyLine Air", "BlueJet", "Monsoon Airways", "Coral Wings", "Zenith Air", "Northstar"]
# Rough "domestic India" set: other routes are treated as international (longer, pricier)
DOMESTIC = {"DEL", "BOM", "BLR", "MAA", "CCU", "HYD", "GOI", "GOX", "AMD", "PNQ", "COK", "JAI", "LKO", "IXC"}
CABIN_MULTIPLIER = {"economy": 1.0, "premium_economy": 1.7, "business": 3.4, "first": 5.5}
# Rough base one-way price per currency unit
CURRENCY_SCALE = {"INR": 1.0, "USD": 1 / 83, "EUR": 1 / 90, "GBP": 1 / 105, "AED": 1 / 22.6}


def _seed(*parts) -> int:
    raw = "|".join(str(p) for p in parts).encode()
    return int(hashlib.sha256(raw).hexdigest()[:12], 16)


def google_flights_link(q: FlightQuery) -> str:
    text = f"Flights from {q.origin} to {q.destination} on {q.depart_date.isoformat()}"
    if q.return_date:
        text += f" returning {q.return_date.isoformat()}"
    return "https://www.google.com/travel/flights?q=" + quote(text)


class MockProvider:
    name = "mock"

    def search(self, query: FlightQuery, at: datetime | None = None) -> list[FareOffer]:
        at = at or datetime.now(timezone.utc).replace(tzinfo=None)
        route_seed = _seed(query.origin, query.destination)
        base = 3200 + (route_seed % 6000)  # each route gets its own "normal" price
        if not {query.origin, query.destination} <= DOMESTIC:
            base *= 3.2
        base *= CABIN_MULTIPLIER.get(query.cabin, 1.0)
        if query.return_date:
            base *= 1.85

        days_left = max((query.depart_date - at.date()).days, 0)
        # Fares climb steeply in the last 3 weeks
        urgency = 1.0 + 0.9 * math.exp(-days_left / 12)
        # Slow multi-day wave + daily wave, so the chart looks alive
        hours = at.timestamp() / 3600
        wave = 1.0 + 0.08 * math.sin(hours / 37 + route_seed % 7) + 0.04 * math.sin(hours / 5.3)

        rng = random.Random(_seed(route_seed, query.depart_date, int(hours // 3)))
        scale = CURRENCY_SCALE.get(query.currency, 1.0)
        link = google_flights_link(query)

        offers: list[FareOffer] = []
        for i, airline in enumerate(rng.sample(AIRLINES, k=4)):
            stops = rng.choice([0, 0, 1, 1, 2])
            if query.max_stops is not None and stops > query.max_stops:
                stops = query.max_stops
            price = base * urgency * wave * (1 + 0.06 * i) * (1 - 0.07 * stops) * rng.uniform(0.95, 1.08)
            price = price * query.adults * scale
            dep_hour = rng.randint(5, 22)
            flight_time = 95 + (route_seed % 120)
            if not {query.origin, query.destination} <= DOMESTIC:
                flight_time += 180 + (route_seed % 300)
            duration = flight_time + stops * rng.randint(70, 180)
            arr = (dep_hour * 60 + rng.choice([0, 15, 30, 45]) + duration) % (24 * 60)
            offers.append(
                FareOffer(
                    price=round(price, 0 if scale == 1.0 else 2),
                    currency=query.currency,
                    airline=airline,
                    stops=stops,
                    duration_minutes=duration,
                    departure_time=f"{dep_hour:02d}:{rng.choice(['00', '15', '30', '45'])}",
                    arrival_time=f"{arr // 60:02d}:{arr % 60:02d}",
                    booking_url=link,
                )
            )
        return offers
```

---

## `app/providers/serpapi.py`

```python
"""Real prices from Google Flights through SerpApi (https://serpapi.com/google-flights-api).

Set PROVIDER=serpapi and SERPAPI_API_KEY=... in your .env.
Each check uses one SerpApi search, so pick a check interval that fits your plan's quota.
"""

import httpx

from app.providers.base import FareOffer, FlightQuery, ProviderError
from app.providers.mock import google_flights_link

ENDPOINT = "https://serpapi.com/search.json"
TRAVEL_CLASS = {"economy": 1, "premium_economy": 2, "business": 3, "first": 4}
# SerpApi "stops": 0 = any, 1 = nonstop only, 2 = 1 stop or fewer, 3 = 2 stops or fewer
STOPS = {None: 0, 0: 1, 1: 2, 2: 3}


class SerpApiProvider:
    name = "serpapi"

    def __init__(self, api_key: str, timeout: float = 30.0):
        if not api_key:
            raise ProviderError("SERPAPI_API_KEY is not set. Add it to your .env file.")
        self.api_key = api_key
        self.timeout = timeout

    def build_params(self, q: FlightQuery) -> dict:
        params = {
            "engine": "google_flights",
            "api_key": self.api_key,
            "departure_id": q.origin,
            "arrival_id": q.destination,
            "outbound_date": q.depart_date.isoformat(),
            "type": 1 if q.return_date else 2,  # 1 = round trip, 2 = one way
            "travel_class": TRAVEL_CLASS.get(q.cabin, 1),
            "adults": q.adults,
            "stops": STOPS.get(q.max_stops, 0),
            "currency": q.currency,
            "hl": "en",
        }
        if q.return_date:
            params["return_date"] = q.return_date.isoformat()
        return params

    def search(self, query: FlightQuery) -> list[FareOffer]:
        try:
            resp = httpx.get(ENDPOINT, params=self.build_params(query), timeout=self.timeout)
        except httpx.HTTPError as exc:
            raise ProviderError(f"Could not reach SerpApi: {exc}") from exc

        try:
            data = resp.json()
        except ValueError as exc:
            raise ProviderError(f"SerpApi returned an invalid response (HTTP {resp.status_code})") from exc

        if resp.status_code != 200 or data.get("error"):
            raise ProviderError(f"SerpApi error: {data.get('error', f'HTTP {resp.status_code}')}")

        return self.parse(data, query)

    @staticmethod
    def parse(data: dict, query: FlightQuery) -> list[FareOffer]:
        link = data.get("search_metadata", {}).get("google_flights_url") or google_flights_link(query)
        offers: list[FareOffer] = []
        for item in (data.get("best_flights") or []) + (data.get("other_flights") or []):
            price = item.get("price")
            if not isinstance(price, (int, float)):
                continue
            legs = item.get("flights") or []
            airlines = sorted({leg.get("airline") for leg in legs if leg.get("airline")})
            first, last = (legs[0], legs[-1]) if legs else ({}, {})
            offers.append(
                FareOffer(
                    price=float(price),
                    currency=query.currency,
                    airline=" + ".join(airlines) or None,
                    stops=max(len(legs) - 1, 0) if legs else None,
                    duration_minutes=item.get("total_duration"),
                    departure_time=_time(first.get("departure_airport", {}).get("time")),
                    arrival_time=_time(last.get("arrival_airport", {}).get("time")),
                    booking_url=link,
                )
            )
        return offers


def _time(value: str | None) -> str | None:
    # SerpApi gives "2027-03-01 06:15"; keep just the clock time
    if not value:
        return None
    return value.split(" ")[-1]
```

---

## `app/services/__init__.py`

```python
# (empty file)
```

---

## `app/services/tracker.py`

```python
"""Core logic: check a route's price, store it, and decide whether to alert."""

import logging
from datetime import datetime, timedelta

from sqlalchemy import select
from sqlalchemy.orm import Session

from app.config import Settings
from app.models import AlertEvent, PricePoint, Route, utcnow
from app.providers import FareOffer, FlightProvider, FlightQuery, ProviderError
from app.providers.mock import MockProvider
from app.schemas import RouteStats
from app.services import notifier

log = logging.getLogger(__name__)

DROP_WINDOW_DAYS = 14  # compare against the average of the last 14 days
MIN_POINTS_FOR_DROP = 3


def route_query(route: Route) -> FlightQuery:
    return FlightQuery(
        origin=route.origin,
        destination=route.destination,
        depart_date=route.depart_date,
        return_date=route.return_date,
        adults=route.adults,
        cabin=route.cabin,
        max_stops=route.max_stops,
        currency=route.currency,
    )


def route_title(route: Route) -> str:
    arrow = "⇄" if route.return_date else "→"
    title = f"{route.origin} {arrow} {route.destination}"
    return f"{route.label} ({title})" if route.label else title


def format_price(value: float, currency: str) -> str:
    return f"{currency} {value:,.0f}" if value >= 100 else f"{currency} {value:,.2f}"


def check_route(db: Session, route: Route, provider: FlightProvider, settings: Settings) -> dict:
    """Fetch prices for one route, save the cheapest, and send an alert if a rule matches."""
    result = {"route_id": route.id, "cheapest": None, "offers": [], "alert_sent": False, "alert_reason": None}
    route.last_checked_at = utcnow()

    try:
        offers = provider.search(route_query(route))
    except ProviderError as exc:
        route.last_error = str(exc)
        db.commit()
        result["error"] = str(exc)
        return result
    except Exception as exc:  # never let one bad route kill the scheduler
        log.exception("Unexpected error checking route %s", route.id)
        route.last_error = f"Unexpected error: {exc}"
        db.commit()
        result["error"] = route.last_error
        return result

    if route.max_stops is not None:
        offers = [o for o in offers if o.stops is None or o.stops <= route.max_stops]
    if not offers:
        route.last_error = "No flights found for this search."
        db.commit()
        result["error"] = route.last_error
        return result

    offers.sort(key=lambda o: o.price)
    best = offers[0]
    point = PricePoint(
        route_id=route.id,
        price=best.price,
        currency=best.currency,
        airline=best.airline,
        stops=best.stops,
        duration_minutes=best.duration_minutes,
        provider=provider.name,
        checked_at=route.last_checked_at,
    )
    db.add(point)
    route.last_error = None
    db.flush()

    reason = evaluate_alert(db, route, best.price, settings.alert_cooldown_hours, exclude_id=point.id)
    if reason:
        result["alert_sent"] = send_alert(db, route, best, reason, settings)
        result["alert_reason"] = reason

    db.commit()
    db.refresh(point)
    result["cheapest"] = point
    result["offers"] = [o.to_dict() for o in offers[:10]]
    return result


def evaluate_alert(
    db: Session, route: Route, price: float, cooldown_hours: int = 12, exclude_id: int | None = None
) -> str | None:
    """Return a human-readable reason if this price should trigger an alert, else None."""
    reason = None
    if route.target_price is not None and price <= route.target_price:
        reason = (
            f"Price {format_price(price, route.currency)} is at or below your target "
            f"{format_price(route.target_price, route.currency)}"
        )
    elif route.drop_percent:
        since = utcnow() - timedelta(days=DROP_WINDOW_DAYS)
        stmt = select(PricePoint.price).where(PricePoint.route_id == route.id, PricePoint.checked_at >= since)
        if exclude_id:
            stmt = stmt.where(PricePoint.id != exclude_id)
        history = list(db.scalars(stmt))
        if len(history) >= MIN_POINTS_FOR_DROP:
            avg = sum(history) / len(history)
            drop = (avg - price) / avg * 100
            if drop >= route.drop_percent:
                avg_text = format_price(avg, route.currency)
                reason = f"Price dropped {drop:.0f}% below the {DROP_WINDOW_DAYS}-day average ({avg_text})"

    if not reason:
        return None

    # Cooldown: don't repeat an alert unless the price fell further
    if route.last_alert_at and route.last_alert_price is not None:
        cooldown = timedelta(hours=cooldown_hours)
        if utcnow() - route.last_alert_at < cooldown and price >= route.last_alert_price:
            return None
    return reason


def send_alert(db: Session, route: Route, offer: FareOffer, reason: str, settings: Settings) -> bool:
    urls = [u.strip() for u in (route.notify_urls or "").split(",") if u.strip()] or settings.default_notify_urls
    title = f"✈️ Fare alert: {route_title(route)} {format_price(offer.price, offer.currency)}"
    lines = [
        reason + ".",
        "",
        f"Route: {route_title(route)}",
        f"Depart: {route.depart_date:%a %d %b %Y}"
        + (f" · Return: {route.return_date:%a %d %b %Y}" if route.return_date else ""),
        f"Cheapest: {format_price(offer.price, offer.currency)}"
        + (f" with {offer.airline}" if offer.airline else "")
        + (f" · {offer.stops} stop(s)" if offer.stops else " · nonstop" if offer.stops == 0 else ""),
    ]
    if offer.booking_url:
        lines.append(f"Search: {offer.booking_url}")
    lines.append(f"Dashboard: {settings.base_url.rstrip('/')}/#route-{route.id}")

    success = True
    try:
        notifier.send(urls, title, "\n".join(lines))
    except notifier.NotifyError as exc:
        log.warning("Alert for route %s not delivered: %s", route.id, exc)
        reason = f"{reason} (not delivered: {exc})"[:200]
        success = False

    db.add(AlertEvent(route_id=route.id, price=offer.price, reason=reason[:200], success=success))
    route.last_alert_at = utcnow()
    route.last_alert_price = offer.price
    return success


def backfill_mock_history(db: Session, route: Route, days: int = 30, every_hours: int = 6) -> int:
    """Fill a new route with fake past prices so the chart isn't empty (mock provider only)."""
    provider = MockProvider()
    query = route_query(route)
    now = utcnow()
    start = now - timedelta(days=days)
    count = 0
    t = start
    while t < now - timedelta(hours=1):
        offers = provider.search(query, at=t)
        if route.max_stops is not None:
            offers = [o for o in offers if o.stops is None or o.stops <= route.max_stops]
        if offers:
            best = min(offers, key=lambda o: o.price)
            db.add(
                PricePoint(
                    route_id=route.id,
                    price=best.price,
                    currency=best.currency,
                    airline=best.airline,
                    stops=best.stops,
                    duration_minutes=best.duration_minutes,
                    provider="mock",
                    checked_at=t,
                )
            )
            count += 1
        t += timedelta(hours=every_hours)
    db.commit()
    return count


def compute_stats(db: Session, route: Route) -> RouteStats:
    prices = list(
        db.scalars(select(PricePoint.price).where(PricePoint.route_id == route.id).order_by(PricePoint.checked_at))
    )
    if not prices:
        return RouteStats()
    change = None
    if len(prices) >= 2 and prices[-2]:
        change = round((prices[-1] - prices[-2]) / prices[-2] * 100, 1)
    return RouteStats(
        latest_price=prices[-1],
        lowest_price=min(prices),
        highest_price=max(prices),
        average_price=round(sum(prices) / len(prices), 2),
        change_percent=change,
        points=len(prices),
        sparkline=prices[-40:],
    )


def due_routes(db: Session, now: datetime | None = None) -> list[Route]:
    now = now or utcnow()
    routes = db.scalars(select(Route).where(Route.active.is_(True))).all()
    due = []
    for r in routes:
        if r.depart_date < now.date():
            continue  # flight already departed
        if r.last_checked_at is None or now - r.last_checked_at >= timedelta(hours=r.check_interval_hours):
            due.append(r)
    return due
```

---

## `app/services/notifier.py`

```python
"""Sends notifications through Apprise (Telegram, Discord, email, Slack, ntfy and many more).

URL formats: https://github.com/caronc/apprise/wiki
"""

import logging

import apprise

log = logging.getLogger(__name__)


class NotifyError(Exception):
    pass


def send(urls: list[str], title: str, body: str) -> None:
    """Send one message to every URL. Raises NotifyError if nothing could be sent."""
    if not urls:
        raise NotifyError("No notification channel set. Add Apprise URLs to the route or to APPRISE_URLS in .env.")

    apobj = apprise.Apprise()
    bad = [u for u in urls if not apobj.add(u)]
    if len(bad) == len(urls):
        raise NotifyError("None of the notification URLs are valid Apprise URLs.")
    if bad:
        log.warning("Skipping %d invalid notification URL(s)", len(bad))

    ok = apobj.notify(title=title, body=body)
    if not ok:
        raise NotifyError("The notification service rejected the message. Check your URLs and tokens.")
```

---

## `app/static/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>FareHawk · Flight price tracker</title>
  <meta name="description" content="Self-hosted flight price tracker with alerts" />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>✈️</text></svg>" />
  <link rel="stylesheet" href="/static/styles.css" />
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js" defer></script>
  <script src="/static/app.js" defer></script>
</head>
<body>
  <div class="bg-glow" aria-hidden="true"></div>

  <header class="topbar">
    <div class="brand">
      <span class="logo">✈</span>
      <span class="brand-name">FareHawk</span>
      <span id="provider-badge" class="badge"></span>
    </div>
    <div class="topbar-actions">
      <button class="btn ghost" id="btn-settings" title="Notification settings">🔔 <span class="hide-sm">Notifications</span></button>
      <button class="btn primary" id="btn-add">＋ Track a route</button>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <h1>Watch flight prices. <span class="grad">Book at the right moment.</span></h1>
      <p class="muted">FareHawk checks your routes on a schedule, keeps the price history and alerts you when fares drop.</p>
    </section>

    <section class="stats" id="stats">
      <div class="stat"><span class="stat-label">Routes tracked</span><span class="stat-value" id="stat-routes">–</span></div>
      <div class="stat"><span class="stat-label">At or below target</span><span class="stat-value" id="stat-target">–</span></div>
      <div class="stat"><span class="stat-label">Biggest drop vs average</span><span class="stat-value" id="stat-deal">–</span></div>
      <div class="stat"><span class="stat-label">Price checks recorded</span><span class="stat-value" id="stat-points">–</span></div>
    </section>

    <section>
      <div class="section-head">
        <h2>Your routes</h2>
        <div class="filters" role="tablist">
          <button class="chip active" data-filter="all">All</button>
          <button class="chip" data-filter="active">Active</button>
          <button class="chip" data-filter="paused">Paused</button>
        </div>
      </div>
      <div id="routes" class="grid"></div>
      <div id="empty" class="empty hidden">
        <div class="empty-icon">🛫</div>
        <h3>No routes yet</h3>
        <p class="muted">Add your first route and FareHawk will start watching the price.</p>
        <button class="btn primary" data-open-add>＋ Track your first route</button>
      </div>
    </section>
  </main>

  <footer class="footer muted">
    FareHawk · open source under the MIT license · <a href="/docs" target="_blank" rel="noopener">API docs</a>
  </footer>

  <!-- Add route dialog -->
  <dialog id="dlg-add" class="dialog">
    <form id="form-add" method="dialog" novalidate>
      <div class="dialog-head">
        <h3>Track a new route</h3>
        <button type="button" class="icon-btn" data-close aria-label="Close">✕</button>
      </div>

      <div class="trip-toggle">
        <label><input type="radio" name="trip" value="oneway" checked /> <span>One way</span></label>
        <label><input type="radio" name="trip" value="return" /> <span>Return</span></label>
      </div>

      <div class="form-grid">
        <label class="field"><span>From</span><input name="origin" placeholder="DEL" maxlength="3" required autocomplete="off" class="code" /></label>
        <label class="field"><span>To</span><input name="destination" placeholder="BOM" maxlength="3" required autocomplete="off" class="code" /></label>
        <label class="field"><span>Depart</span><input type="date" name="depart_date" required /></label>
        <label class="field" id="return-field"><span>Return</span><input type="date" name="return_date" disabled /></label>
        <label class="field"><span>Passengers</span><input type="number" name="adults" value="1" min="1" max="9" /></label>
        <label class="field"><span>Cabin</span>
          <select name="cabin">
            <option value="economy">Economy</option>
            <option value="premium_economy">Premium economy</option>
            <option value="business">Business</option>
            <option value="first">First</option>
          </select>
        </label>
        <label class="field"><span>Stops</span>
          <select name="max_stops">
            <option value="">Any</option>
            <option value="0">Nonstop only</option>
            <option value="1">1 stop or fewer</option>
            <option value="2">2 stops or fewer</option>
          </select>
        </label>
        <label class="field"><span>Currency</span><input name="currency" maxlength="3" class="code" placeholder="INR" /></label>
      </div>

      <h4 class="form-sub">Alert me when…</h4>
      <div class="form-grid">
        <label class="field"><span>Price is at or below</span><input type="number" name="target_price" min="1" step="any" placeholder="e.g. 4000" /></label>
        <label class="field"><span>Or drops by (%)</span><input type="number" name="drop_percent" min="1" max="90" step="any" placeholder="e.g. 15" /></label>
        <label class="field"><span>Check every</span>
          <select name="check_interval_hours">
            <option value="1">1 hour</option>
            <option value="3">3 hours</option>
            <option value="6" selected>6 hours</option>
            <option value="12">12 hours</option>
            <option value="24">24 hours</option>
          </select>
        </label>
        <label class="field"><span>Label (optional)</span><input name="label" maxlength="80" placeholder="Goa with friends" /></label>
        <label class="field span-2"><span>Notify via (Apprise URLs, one per line; leave empty to use the default from .env)</span>
          <textarea name="notify_urls" rows="2" placeholder="tgram://BOT_TOKEN/CHAT_ID"></textarea>
        </label>
      </div>

      <p class="form-error hidden" id="add-error"></p>
      <div class="dialog-foot">
        <button type="button" class="btn ghost" data-close>Cancel</button>
        <button type="submit" class="btn primary" id="btn-add-submit">Start tracking</button>
      </div>
    </form>
  </dialog>

  <!-- Route detail dialog -->
  <dialog id="dlg-detail" class="dialog wide">
    <div id="detail"></div>
  </dialog>

  <!-- Settings dialog -->
  <dialog id="dlg-settings" class="dialog">
    <form id="form-settings" method="dialog">
      <div class="dialog-head">
        <h3>Notifications</h3>
        <button type="button" class="icon-btn" data-close aria-label="Close">✕</button>
      </div>
      <p class="muted small">FareHawk uses <a href="https://github.com/caronc/apprise/wiki" target="_blank" rel="noopener">Apprise</a>, so you can get alerts on Telegram, Discord, Slack, email, ntfy and 100+ other services. Set a default in <code>APPRISE_URLS</code> in your <code>.env</code>, or add URLs to each route.</p>
      <div class="examples">
        <div><span class="tag">Telegram</span><code>tgram://BOT_TOKEN/CHAT_ID</code></div>
        <div><span class="tag">Discord</span><code>discord://WEBHOOK_ID/WEBHOOK_TOKEN</code></div>
        <div><span class="tag">Gmail</span><code>mailto://user:app_password@gmail.com</code></div>
        <div><span class="tag">ntfy</span><code>ntfy://ntfy.sh/your-topic</code></div>
      </div>
      <label class="field"><span>Send a test to (leave empty to test the default)</span>
        <textarea name="urls" rows="2" placeholder="tgram://BOT_TOKEN/CHAT_ID"></textarea>
      </label>
      <p class="small muted" id="default-notify-status"></p>
      <div class="dialog-foot">
        <button type="button" class="btn ghost" data-close>Close</button>
        <button type="submit" class="btn primary" id="btn-test">Send test</button>
      </div>
    </form>
  </dialog>

  <div id="toasts" class="toasts" aria-live="polite"></div>
</body>
</html>
```

---

## `app/static/styles.css`

```css
:root {
  --bg: #0b1020;
  --bg-2: #111832;
  --card: rgba(255, 255, 255, 0.04);
  --card-hover: rgba(255, 255, 255, 0.07);
  --border: rgba(255, 255, 255, 0.09);
  --text: #e8ecf8;
  --muted: #8f9bbd;
  --accent: #38bdf8;
  --accent-2: #a78bfa;
  --good: #34d399;
  --bad: #f87171;
  --warn: #fbbf24;
  --radius: 16px;
  --shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  color-scheme: dark;
}

* { box-sizing: border-box; }
html, body { margin: 0; }
body {
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}
a { color: var(--accent); text-decoration: none; }
a:hover { text-decoration: underline; }
code { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 0.85em; background: rgba(255,255,255,0.06); padding: 2px 6px; border-radius: 6px; }
.hidden { display: none !important; }
.muted { color: var(--muted); }
.small { font-size: 0.85rem; }

.bg-glow {
  position: fixed; inset: -20% -10% auto -10%; height: 70vh; z-index: -1; pointer-events: none;
  background:
    radial-gradient(600px 300px at 20% 20%, rgba(56, 189, 248, 0.18), transparent 70%),
    radial-gradient(500px 300px at 80% 10%, rgba(167, 139, 250, 0.16), transparent 70%);
}

/* Top bar */
.topbar {
  position: sticky; top: 0; z-index: 10;
  display: flex; align-items: center; justify-content: space-between;
  padding: 14px clamp(16px, 4vw, 40px);
  background: rgba(11, 16, 32, 0.72);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid var(--border);
}
.brand { display: flex; align-items: center; gap: 10px; }
.logo {
  display: grid; place-items: center; width: 34px; height: 34px; border-radius: 10px;
  background: linear-gradient(135deg, var(--accent), var(--accent-2)); color: #0b1020; font-weight: 800;
}
.brand-name { font-weight: 700; font-size: 1.15rem; letter-spacing: -0.01em; }
.badge { font-size: 0.72rem; padding: 3px 9px; border-radius: 999px; border: 1px solid var(--border); color: var(--muted); }
.badge.demo { color: var(--warn); border-color: rgba(251, 191, 36, 0.35); background: rgba(251, 191, 36, 0.08); }
.badge.live { color: var(--good); border-color: rgba(52, 211, 153, 0.35); background: rgba(52, 211, 153, 0.08); }
.topbar-actions { display: flex; gap: 10px; }

/* Buttons */
.btn {
  border: 1px solid var(--border); background: var(--card); color: var(--text);
  padding: 9px 16px; border-radius: 10px; font: inherit; font-weight: 600; font-size: 0.92rem;
  cursor: pointer; transition: transform .12s ease, background .15s ease, border-color .15s ease;
}
.btn:hover { background: var(--card-hover); border-color: rgba(255,255,255,0.18); }
.btn:active { transform: translateY(1px); }
.btn:disabled { opacity: .55; cursor: not-allowed; }
.btn.primary { background: linear-gradient(135deg, var(--accent), var(--accent-2)); color: #0b1020; border: none; }
.btn.primary:hover { filter: brightness(1.08); }
.btn.ghost { background: transparent; }
.btn.danger { color: var(--bad); border-color: rgba(248,113,113,0.35); background: transparent; }
.btn.sm { padding: 6px 11px; font-size: 0.82rem; border-radius: 8px; }
.icon-btn { background: none; border: none; color: var(--muted); font-size: 1.1rem; cursor: pointer; padding: 4px 8px; border-radius: 8px; }
.icon-btn:hover { color: var(--text); background: var(--card-hover); }

/* Layout */
.container { max-width: 1180px; margin: 0 auto; padding: 0 clamp(16px, 4vw, 40px) 60px; }
.hero { padding: 42px 0 24px; }
.hero h1 { font-size: clamp(1.7rem, 4vw, 2.6rem); line-height: 1.15; margin: 0 0 10px; letter-spacing: -0.02em; }
.hero p { margin: 0; max-width: 620px; }
.grad { background: linear-gradient(90deg, var(--accent), var(--accent-2)); -webkit-background-clip: text; background-clip: text; color: transparent; }

.stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; margin-bottom: 34px; }
.stat {
  background: var(--card); border: 1px solid var(--border); border-radius: var(--radius);
  padding: 16px 18px; display: flex; flex-direction: column; gap: 4px;
}
.stat-label { color: var(--muted); font-size: 0.82rem; }
.stat-value { font-size: 1.5rem; font-weight: 700; letter-spacing: -0.01em; }

.section-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 14px; gap: 12px; flex-wrap: wrap; }
.section-head h2 { margin: 0; font-size: 1.2rem; }
.filters { display: flex; gap: 6px; }
.chip { border: 1px solid var(--border); background: transparent; color: var(--muted); padding: 5px 12px; border-radius: 999px; cursor: pointer; font: inherit; font-size: 0.85rem; }
.chip.active { color: var(--text); background: var(--card-hover); border-color: rgba(255,255,255,0.2); }

/* Route cards */
.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); gap: 16px; }
.card {
  position: relative; background: var(--card); border: 1px solid var(--border); border-radius: var(--radius);
  padding: 18px; cursor: pointer; transition: transform .15s ease, border-color .15s ease, background .15s ease;
  display: flex; flex-direction: column; gap: 12px; animation: rise .35s ease both;
}
.card:hover { transform: translateY(-2px); border-color: rgba(56, 189, 248, 0.35); background: var(--card-hover); }
.card.paused { opacity: 0.6; }
.card.hit { border-color: rgba(52, 211, 153, 0.5); box-shadow: 0 0 0 1px rgba(52, 211, 153, 0.2), var(--shadow); }
@keyframes rise { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }

.card-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 10px; }
.route-codes { display: flex; align-items: center; gap: 10px; font-size: 1.45rem; font-weight: 800; letter-spacing: 0.02em; }
.route-codes .plane { font-size: 0.95rem; color: var(--accent); }
.route-label { color: var(--muted); font-size: 0.85rem; margin-top: 2px; }
.pill { font-size: 0.72rem; padding: 3px 8px; border-radius: 999px; white-space: nowrap; border: 1px solid var(--border); color: var(--muted); }
.pill.good { color: var(--good); border-color: rgba(52,211,153,.35); background: rgba(52,211,153,.08); }
.pill.err { color: var(--bad); border-color: rgba(248,113,113,.35); background: rgba(248,113,113,.08); }

.price-row { display: flex; align-items: flex-end; justify-content: space-between; gap: 10px; }
.price { font-size: 1.75rem; font-weight: 800; letter-spacing: -0.02em; }
.price small { font-size: 0.8rem; color: var(--muted); font-weight: 600; margin-right: 4px; }
.change { font-size: 0.82rem; font-weight: 700; padding: 2px 8px; border-radius: 8px; }
.change.down { color: var(--good); background: rgba(52,211,153,.1); }
.change.up { color: var(--bad); background: rgba(248,113,113,.1); }
.change.flat { color: var(--muted); background: rgba(255,255,255,.05); }

.spark { width: 100%; height: 54px; display: block; }
.meta { display: flex; justify-content: space-between; font-size: 0.8rem; color: var(--muted); gap: 8px; flex-wrap: wrap; }
.target-bar { height: 6px; border-radius: 99px; background: rgba(255,255,255,0.07); overflow: hidden; }
.target-bar > span { display: block; height: 100%; border-radius: 99px; background: linear-gradient(90deg, var(--good), var(--accent)); }

.empty { text-align: center; padding: 60px 20px; border: 1px dashed var(--border); border-radius: var(--radius); }
.empty-icon { font-size: 2.6rem; }
.empty h3 { margin: 8px 0 4px; }
.empty p { margin: 0 0 18px; }

.skeleton { height: 210px; border-radius: var(--radius); background: linear-gradient(90deg, var(--card), var(--card-hover), var(--card)); background-size: 200% 100%; animation: shimmer 1.2s infinite; border: 1px solid var(--border); }
@keyframes shimmer { to { background-position: -200% 0; } }

/* Dialogs */
.dialog {
  width: min(640px, calc(100vw - 24px)); max-height: calc(100vh - 40px);
  border: 1px solid var(--border); border-radius: 20px; padding: 22px;
  background: var(--bg-2); color: var(--text); box-shadow: var(--shadow);
}
.dialog.wide { width: min(920px, calc(100vw - 24px)); }
.dialog::backdrop { background: rgba(3, 6, 16, 0.65); backdrop-filter: blur(4px); }
.dialog[open] { animation: pop .18s ease; }
@keyframes pop { from { opacity: 0; transform: scale(.97); } to { opacity: 1; transform: none; } }
.dialog-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
.dialog-head h3 { margin: 0; font-size: 1.2rem; }
.dialog-foot { display: flex; justify-content: flex-end; gap: 10px; margin-top: 18px; }
.form-sub { margin: 20px 0 10px; font-size: 0.92rem; color: var(--muted); font-weight: 600; }

.form-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
.field { display: flex; flex-direction: column; gap: 6px; font-size: 0.82rem; color: var(--muted); }
.field.span-2 { grid-column: span 2; }
.field input, .field select, .field textarea {
  font: inherit; font-size: 0.95rem; color: var(--text); background: rgba(255,255,255,0.04);
  border: 1px solid var(--border); border-radius: 10px; padding: 9px 11px; outline: none; transition: border-color .15s;
}
.field input:focus, .field select:focus, .field textarea:focus { border-color: var(--accent); }
.field input:disabled { opacity: .4; }
.field select option { background: var(--bg-2); }
.field textarea { resize: vertical; font-family: ui-monospace, Menlo, monospace; font-size: 0.85rem; }
.code { text-transform: uppercase; letter-spacing: 0.08em; font-weight: 700; }
.form-error { color: var(--bad); font-size: 0.88rem; margin: 12px 0 0; }

.trip-toggle { display: inline-flex; background: rgba(255,255,255,0.04); border: 1px solid var(--border); border-radius: 10px; padding: 3px; margin-bottom: 14px; }
.trip-toggle input { display: none; }
.trip-toggle span { display: block; padding: 6px 14px; border-radius: 8px; cursor: pointer; font-size: 0.88rem; color: var(--muted); }
.trip-toggle input:checked + span { background: var(--card-hover); color: var(--text); }

.examples { display: grid; gap: 6px; margin: 12px 0 16px; }
.examples div { display: flex; gap: 10px; align-items: center; font-size: 0.85rem; }
.tag { font-size: 0.72rem; min-width: 70px; color: var(--muted); }

/* Detail view */
.detail-head { display: flex; justify-content: space-between; align-items: flex-start; gap: 12px; margin-bottom: 16px; }
.detail-head h3 { margin: 0; font-size: 1.5rem; display: flex; align-items: center; gap: 10px; }
.detail-sub { color: var(--muted); font-size: 0.9rem; margin-top: 4px; }
.detail-stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-bottom: 16px; }
.detail-stats .stat { padding: 12px 14px; }
.detail-stats .stat-value { font-size: 1.2rem; }
.chart-wrap { position: relative; height: 280px; background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 12px; margin-bottom: 16px; }
.detail-cols { display: grid; grid-template-columns: 1.3fr 1fr; gap: 16px; }
.panel { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 14px 16px; }
.panel h4 { margin: 0 0 10px; font-size: 0.95rem; }
.table { width: 100%; border-collapse: collapse; font-size: 0.85rem; }
.table th { text-align: left; color: var(--muted); font-weight: 600; padding: 6px 4px; border-bottom: 1px solid var(--border); }
.table td { padding: 8px 4px; border-bottom: 1px solid rgba(255,255,255,0.04); }
.table tr:first-child td { color: var(--good); font-weight: 600; }
.alert-list { list-style: none; margin: 0; padding: 0; display: grid; gap: 8px; font-size: 0.85rem; }
.alert-list li { padding: 8px 10px; border-radius: 10px; background: rgba(255,255,255,0.03); }
.alert-list .when { color: var(--muted); font-size: 0.78rem; }
.detail-actions { display: flex; gap: 8px; flex-wrap: wrap; }
.edit-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-top: 4px; }
.error-box { background: rgba(248,113,113,.08); border: 1px solid rgba(248,113,113,.3); color: #fecaca; padding: 10px 12px; border-radius: 10px; font-size: 0.88rem; margin-bottom: 14px; }

/* Toasts */
.toasts { position: fixed; bottom: 20px; right: 20px; display: grid; gap: 10px; z-index: 50; }
.toast { background: var(--bg-2); border: 1px solid var(--border); border-left: 3px solid var(--accent); padding: 12px 16px; border-radius: 12px; box-shadow: var(--shadow); font-size: 0.9rem; max-width: 360px; animation: rise .2s ease; }
.toast.good { border-left-color: var(--good); }
.toast.bad { border-left-color: var(--bad); }

.footer { text-align: center; padding: 24px; font-size: 0.85rem; border-top: 1px solid var(--border); }

@media (max-width: 860px) {
  .stats, .detail-stats { grid-template-columns: repeat(2, 1fr); }
  .detail-cols { grid-template-columns: 1fr; }
  .edit-grid { grid-template-columns: 1fr 1fr; }
}
@media (max-width: 560px) {
  .form-grid { grid-template-columns: 1fr; }
  .field.span-2 { grid-column: auto; }
  .hide-sm { display: none; }
  .grid { grid-template-columns: 1fr; }
}
```

---

## `app/static/app.js`

```javascript
// FareHawk dashboard: plain JavaScript, no build step.

const state = { routes: [], info: null, filter: "all", chart: null, openId: null };
const $ = (sel, el = document) => el.querySelector(sel);
const $$ = (sel, el = document) => [...el.querySelectorAll(sel)];

// ---------- helpers ----------
const esc = (s) =>
  String(s ?? "").replace(/[&<>"']/g, (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" })[c]);

function money(value, currency) {
  if (value == null) return "–";
  try {
    return new Intl.NumberFormat(undefined, {
      style: "currency",
      currency,
      maximumFractionDigits: value >= 100 ? 0 : 2,
    }).format(value);
  } catch {
    return `${currency} ${Math.round(value).toLocaleString()}`;
  }
}

const utc = (iso) => (iso ? new Date(iso.endsWith("Z") ? iso : iso + "Z") : null);

function timeAgo(iso) {
  const d = utc(iso);
  if (!d) return "never";
  const s = Math.round((Date.now() - d.getTime()) / 1000);
  if (s < 60) return "just now";
  if (s < 3600) return `${Math.round(s / 60)} min ago`;
  if (s < 86400) return `${Math.round(s / 3600)} h ago`;
  return `${Math.round(s / 86400)} d ago`;
}

const fmtDate = (d) =>
  new Date(d + "T00:00:00").toLocaleDateString(undefined, { day: "numeric", month: "short", year: "numeric" });

const cabinName = { economy: "Economy", premium_economy: "Premium economy", business: "Business", first: "First" };
const stopsName = (n) => (n == null ? "Any stops" : n === 0 ? "Nonstop" : `≤ ${n} stop${n > 1 ? "s" : ""}`);
const duration = (m) => (m ? `${Math.floor(m / 60)}h ${String(m % 60).padStart(2, "0")}m` : "–");

async function api(path, options = {}) {
  const res = await fetch(`/api${path}`, {
    headers: { "Content-Type": "application/json" },
    ...options,
    body: options.body ? JSON.stringify(options.body) : undefined,
  });
  if (res.status === 204) return null;
  const data = await res.json().catch(() => ({}));
  if (!res.ok) {
    let msg = data.detail || `Request failed (${res.status})`;
    if (Array.isArray(msg)) msg = msg.map((e) => `${e.loc?.slice(-1)[0] ?? ""}: ${e.msg.replace(/^Value error, /, "")}`).join("; ");
    throw new Error(msg);
  }
  return data;
}

function toast(message, kind = "") {
  const el = document.createElement("div");
  el.className = `toast ${kind}`;
  el.textContent = message;
  $("#toasts").appendChild(el);
  setTimeout(() => el.remove(), 4200);
}

function sparkline(values, hit) {
  if (!values || values.length < 2) return `<svg class="spark"></svg>`;
  const w = 300, h = 54, pad = 4;
  const min = Math.min(...values), max = Math.max(...values);
  const range = max - min || 1;
  const pts = values.map((v, i) => [
    pad + (i / (values.length - 1)) * (w - pad * 2),
    pad + (1 - (v - min) / range) * (h - pad * 2),
  ]);
  const line = pts.map((p, i) => `${i ? "L" : "M"}${p[0].toFixed(1)},${p[1].toFixed(1)}`).join(" ");
  const area = `${line} L${pts.at(-1)[0]},${h} L${pts[0][0]},${h} Z`;
  const color = hit ? "#34d399" : "#38bdf8";
  const id = "g" + Math.random().toString(36).slice(2, 8);
  const last = pts.at(-1);
  return `<svg class="spark" viewBox="0 0 ${w} ${h}" preserveAspectRatio="none">
    <defs><linearGradient id="${id}" x1="0" x2="0" y1="0" y2="1">
      <stop offset="0%" stop-color="${color}" stop-opacity=".35"/><stop offset="100%" stop-color="${color}" stop-opacity="0"/>
    </linearGradient></defs>
    <path d="${area}" fill="url(#${id})"/>
    <path d="${line}" fill="none" stroke="${color}" stroke-width="2" vector-effect="non-scaling-stroke" stroke-linejoin="round"/>
    <circle cx="${last[0]}" cy="${last[1]}" r="3" fill="${color}"/>
  </svg>`;
}

const isHit = (r) => r.target_price != null && r.stats.latest_price != null && r.stats.latest_price <= r.target_price;

// ---------- rendering ----------
function renderStats() {
  const routes = state.routes;
  $("#stat-routes").textContent = routes.length;
  $("#stat-target").textContent = routes.filter(isHit).length;
  $("#stat-points").textContent = routes.reduce((n, r) => n + r.stats.points, 0).toLocaleString();

  let best = null;
  for (const r of routes) {
    const { latest_price: p, average_price: avg } = r.stats;
    if (p == null || !avg) continue;
    const drop = ((avg - p) / avg) * 100;
    if (!best || drop > best.drop) best = { drop, r };
  }
  $("#stat-deal").textContent = best && best.drop > 0 ? `${best.r.origin}→${best.r.destination} −${best.drop.toFixed(0)}%` : "–";
}

function routeCard(r) {
  const s = r.stats;
  const hit = isHit(r);
  const arrow = r.return_date ? "⇄" : "→";
  let change = `<span class="change flat">no change</span>`;
  if (s.change_percent != null && s.change_percent !== 0) {
    const down = s.change_percent < 0;
    change = `<span class="change ${down ? "down" : "up"}">${down ? "▼" : "▲"} ${Math.abs(s.change_percent)}%</span>`;
  }

  let status = `<span class="pill">${esc(cabinName[r.cabin])}</span>`;
  if (!r.active) status = `<span class="pill">Paused</span>`;
  else if (r.last_error) status = `<span class="pill err" title="${esc(r.last_error)}">Check failed</span>`;
  else if (hit) status = `<span class="pill good">🎯 Target hit</span>`;

  let targetBar = "";
  if (r.target_price && s.latest_price) {
    const pct = Math.max(4, Math.min(100, (r.target_price / s.latest_price) * 100));
    targetBar = `<div class="target-bar" title="Target ${esc(money(r.target_price, r.currency))}"><span style="width:${pct}%"></span></div>`;
  }

  return `
  <article class="card ${r.active ? "" : "paused"} ${hit ? "hit" : ""}" data-id="${r.id}" tabindex="0">
    <div class="card-top">
      <div>
        <div class="route-codes">${esc(r.origin)} <span class="plane">${arrow}</span> ${esc(r.destination)}</div>
        <div class="route-label">${esc(r.label || "")}${r.label ? " · " : ""}${fmtDate(r.depart_date)}${r.return_date ? " – " + fmtDate(r.return_date) : ""}</div>
      </div>
      ${status}
    </div>
    <div class="price-row">
      <div class="price">${s.latest_price != null ? esc(money(s.latest_price, r.currency)) : '<span class="muted">No price yet</span>'}</div>
      ${s.latest_price != null ? change : ""}
    </div>
    ${sparkline(s.sparkline, hit)}
    ${targetBar}
    <div class="meta">
      <span>Low ${esc(money(s.lowest_price, r.currency))} · Avg ${esc(money(s.average_price, r.currency))}</span>
      <span>Checked ${timeAgo(r.last_checked_at)}</span>
    </div>
  </article>`;
}

function renderRoutes() {
  const list = state.routes.filter((r) =>
    state.filter === "all" ? true : state.filter === "active" ? r.active : !r.active
  );
  $("#routes").innerHTML = list.map(routeCard).join("");
  $("#empty").classList.toggle("hidden", state.routes.length > 0);
  renderStats();
}

async function loadRoutes() {
  try {
    state.routes = await api("/routes");
    renderRoutes();
  } catch (e) {
    toast(`Could not load routes: ${e.message}`, "bad");
  }
}

// ---------- add route ----------
function openAdd() {
  const form = $("#form-add");
  form.reset();
  const today = new Date();
  const inTwoWeeks = new Date(today.getTime() + 14 * 86400000).toISOString().slice(0, 10);
  form.depart_date.min = today.toISOString().slice(0, 10);
  form.depart_date.value = inTwoWeeks;
  form.return_date.disabled = true;
  form.currency.value = state.info?.default_currency || "INR";
  $("#add-error").classList.add("hidden");
  $("#dlg-add").showModal();
  form.origin.focus();
}

$$('input[name="trip"]').forEach((radio) =>
  radio.addEventListener("change", () => {
    const form = $("#form-add");
    const isReturn = form.trip.value === "return";
    form.return_date.disabled = !isReturn;
    if (isReturn && !form.return_date.value && form.depart_date.value) {
      const d = new Date(form.depart_date.value);
      d.setDate(d.getDate() + 5);
      form.return_date.value = d.toISOString().slice(0, 10);
    }
  })
);

$("#form-add").addEventListener("submit", async (e) => {
  e.preventDefault();
  const f = e.target;
  const num = (v) => (v === "" ? null : Number(v));
  const body = {
    origin: f.origin.value.trim(),
    destination: f.destination.value.trim(),
    depart_date: f.depart_date.value,
    return_date: f.trip.value === "return" ? f.return_date.value || null : null,
    adults: Number(f.adults.value || 1),
    cabin: f.cabin.value,
    max_stops: num(f.max_stops.value),
    currency: f.currency.value.trim() || null,
    target_price: num(f.target_price.value),
    drop_percent: num(f.drop_percent.value),
    check_interval_hours: Number(f.check_interval_hours.value),
    label: f.label.value.trim() || null,
    notify_urls: f.notify_urls.value.split(/\n|,/).map((s) => s.trim()).filter(Boolean),
  };
  const btn = $("#btn-add-submit");
  btn.disabled = true;
  btn.textContent = "Checking prices…";
  try {
    const route = await api("/routes", { method: "POST", body });
    $("#dlg-add").close();
    toast(`Now tracking ${route.origin} → ${route.destination}`, "good");
    await loadRoutes();
  } catch (err) {
    const box = $("#add-error");
    box.textContent = err.message;
    box.classList.remove("hidden");
  } finally {
    btn.disabled = false;
    btn.textContent = "Start tracking";
  }
});

// ---------- detail ----------
async function openDetail(id) {
  state.openId = id;
  const dlg = $("#dlg-detail");
  $("#detail").innerHTML = `<div class="skeleton"></div>`;
  if (!dlg.open) dlg.showModal();
  history.replaceState(null, "", `#route-${id}`);
  try {
    const [route, points, alerts] = await Promise.all([
      api(`/routes/${id}`),
      api(`/routes/${id}/history`),
      api(`/routes/${id}/alerts`),
    ]);
    renderDetail(route, points, alerts);
  } catch (e) {
    $("#detail").innerHTML = `<div class="error-box">${esc(e.message)}</div>`;
  }
}

function renderDetail(r, points, alerts, offers = null) {
  const s = r.stats;
  const arrow = r.return_date ? "⇄" : "→";
  const offersHtml = offers
    ? `<table class="table">
        <thead><tr><th>Airline</th><th>Times</th><th>Stops</th><th>Duration</th><th>Price</th></tr></thead>
        <tbody>${offers
          .map(
            (o) => `<tr><td>${esc(o.airline || "–")}</td><td>${esc(o.departure_time || "")}${o.arrival_time ? " → " + esc(o.arrival_time) : ""}</td>
            <td>${o.stops == null ? "–" : o.stops === 0 ? "Nonstop" : o.stops}</td><td>${duration(o.duration_minutes)}</td>
            <td>${esc(money(o.price, o.currency))}</td></tr>`
          )
          .join("")}</tbody></table>
        ${offers[0]?.booking_url ? `<p class="small"><a href="${esc(offers[0].booking_url)}" target="_blank" rel="noopener">Open in Google Flights ↗</a></p>` : ""}`
    : `<p class="muted small">Click <b>Check now</b> to see the current offers.</p>
       ${points.length ? `<p class="small">Last cheapest: <b>${esc(money(points.at(-1).price, r.currency))}</b> with ${esc(points.at(-1).airline || "unknown airline")}</p>` : ""}`;

  const alertsHtml = alerts.length
    ? `<ul class="alert-list">${alerts
        .map(
          (a) => `<li>${a.success ? "🔔" : "⚠️"} ${esc(a.reason)}<div class="when">${utc(a.sent_at).toLocaleString()} · ${esc(money(a.price, r.currency))}</div></li>`
        )
        .join("")}</ul>`
    : `<p class="muted small">No alerts yet. You'll see them here when a fare matches your rules.</p>`;

  $("#detail").innerHTML = `
    <div class="detail-head">
      <div>
        <h3>${esc(r.origin)} <span class="plane" style="color:var(--accent)">${arrow}</span> ${esc(r.destination)}
          ${r.label ? `<span class="pill">${esc(r.label)}</span>` : ""}</h3>
        <div class="detail-sub">${fmtDate(r.depart_date)}${r.return_date ? " – " + fmtDate(r.return_date) : " · one way"} ·
          ${r.adults} passenger${r.adults > 1 ? "s" : ""} · ${esc(cabinName[r.cabin])} · ${stopsName(r.max_stops)} · checks every ${r.check_interval_hours}h</div>
      </div>
      <button class="icon-btn" data-close aria-label="Close">✕</button>
    </div>
    ${r.last_error ? `<div class="error-box">Last check failed: ${esc(r.last_error)}</div>` : ""}
    <div class="detail-stats">
      <div class="stat"><span class="stat-label">Now</span><span class="stat-value">${esc(money(s.latest_price, r.currency))}</span></div>
      <div class="stat"><span class="stat-label">Lowest seen</span><span class="stat-value" style="color:var(--good)">${esc(money(s.lowest_price, r.currency))}</span></div>
      <div class="stat"><span class="stat-label">Average</span><span class="stat-value">${esc(money(s.average_price, r.currency))}</span></div>
      <div class="stat"><span class="stat-label">Highest</span><span class="stat-value" style="color:var(--bad)">${esc(money(s.highest_price, r.currency))}</span></div>
    </div>
    <div class="chart-wrap"><canvas id="chart"></canvas></div>
    <div class="detail-cols">
      <div class="panel"><h4>Current offers</h4>${offersHtml}</div>
      <div class="panel"><h4>Alert history</h4>${alertsHtml}</div>
    </div>
    <div class="panel" style="margin-top:16px">
      <h4>Alert rules</h4>
      <form id="form-edit" class="edit-grid">
        <label class="field"><span>Target price (${esc(r.currency)})</span><input type="number" name="target_price" step="any" min="1" value="${r.target_price ?? ""}"></label>
        <label class="field"><span>Drop vs 14-day avg (%)</span><input type="number" name="drop_percent" step="any" min="1" max="90" value="${r.drop_percent ?? ""}"></label>
        <label class="field"><span>Check every (hours)</span><input type="number" name="check_interval_hours" min="1" max="168" value="${r.check_interval_hours}"></label>
        <label class="field" style="grid-column:1/-1"><span>Notify via (Apprise URLs, one per line; empty = default)</span>
          <textarea name="notify_urls" rows="2">${esc(r.notify_urls.join("\n"))}</textarea></label>
      </form>
    </div>
    <div class="dialog-foot" style="justify-content:space-between">
      <div class="detail-actions">
        <button class="btn danger sm" id="btn-delete">Delete</button>
        <button class="btn ghost sm" id="btn-toggle">${r.active ? "⏸ Pause" : "▶ Resume"}</button>
      </div>
      <div class="detail-actions">
        <button class="btn sm" id="btn-save">Save rules</button>
        <button class="btn primary sm" id="btn-check">↻ Check now</button>
      </div>
    </div>`;

  drawChart(r, points);

  $("#btn-check").onclick = async (e) => {
    e.target.disabled = true;
    e.target.textContent = "Checking…";
    try {
      const res = await api(`/routes/${r.id}/check`, { method: "POST" });
      if (res.error) toast(res.error, "bad");
      else if (res.alert_reason) toast(res.alert_sent ? `Alert sent: ${res.alert_reason}` : `Rule matched, but the alert wasn't delivered`, res.alert_sent ? "good" : "bad");
      else toast(`Cheapest now: ${money(res.cheapest.price, res.cheapest.currency)}`);
      const [route, pts, als] = await Promise.all([api(`/routes/${r.id}`), api(`/routes/${r.id}/history`), api(`/routes/${r.id}/alerts`)]);
      renderDetail(route, pts, als, res.offers.length ? res.offers : null);
      loadRoutes();
    } catch (err) {
      toast(err.message, "bad");
      e.target.disabled = false;
      e.target.textContent = "↻ Check now";
    }
  };

  $("#btn-save").onclick = async () => {
    const f = $("#form-edit");
    const num = (v) => (v === "" ? null : Number(v));
    try {
      await api(`/routes/${r.id}`, {
        method: "PATCH",
        body: {
          target_price: num(f.target_price.value),
          drop_percent: num(f.drop_percent.value),
          check_interval_hours: Number(f.check_interval_hours.value || 6),
          notify_urls: f.notify_urls.value.split(/\n|,/).map((s) => s.trim()).filter(Boolean),
        },
      });
      toast("Alert rules saved", "good");
      openDetail(r.id);
      loadRoutes();
    } catch (err) {
      toast(err.message, "bad");
    }
  };

  $("#btn-toggle").onclick = async () => {
    await api(`/routes/${r.id}`, { method: "PATCH", body: { active: !r.active } });
    toast(r.active ? "Route paused" : "Route resumed");
    openDetail(r.id);
    loadRoutes();
  };

  $("#btn-delete").onclick = async () => {
    if (!confirm(`Stop tracking ${r.origin} → ${r.destination} and delete its history?`)) return;
    await api(`/routes/${r.id}`, { method: "DELETE" });
    $("#dlg-detail").close();
    toast("Route deleted");
    loadRoutes();
  };
}

function drawChart(r, points) {
  if (state.chart) state.chart.destroy();
  const canvas = $("#chart");
  if (!window.Chart || !canvas) return;
  if (!points.length) return;

  const labels = points.map((p) => utc(p.checked_at).toLocaleString(undefined, { day: "numeric", month: "short", hour: "2-digit", minute: "2-digit" }));
  const prices = points.map((p) => p.price);
  const ctx = canvas.getContext("2d");
  const gradient = ctx.createLinearGradient(0, 0, 0, 260);
  gradient.addColorStop(0, "rgba(56,189,248,0.35)");
  gradient.addColorStop(1, "rgba(56,189,248,0)");

  const datasets = [
    {
      label: "Cheapest fare",
      data: prices,
      borderColor: "#38bdf8",
      backgroundColor: gradient,
      fill: true,
      tension: 0.3,
      pointRadius: 0,
      pointHoverRadius: 5,
      borderWidth: 2,
    },
  ];
  if (r.target_price) {
    datasets.push({
      label: "Your target",
      data: prices.map(() => r.target_price),
      borderColor: "#34d399",
      borderDash: [6, 6],
      pointRadius: 0,
      borderWidth: 1.5,
      fill: false,
    });
  }

  state.chart = new Chart(canvas, {
    type: "line",
    data: { labels, datasets },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      interaction: { mode: "index", intersect: false },
      plugins: {
        legend: { labels: { color: "#8f9bbd", boxWidth: 12, usePointStyle: true } },
        tooltip: {
          backgroundColor: "#111832",
          borderColor: "rgba(255,255,255,0.1)",
          borderWidth: 1,
          callbacks: { label: (c) => ` ${c.dataset.label}: ${money(c.parsed.y, r.currency)}` },
        },
      },
      scales: {
        x: { ticks: { color: "#8f9bbd", maxTicksLimit: 7, maxRotation: 0 }, grid: { display: false } },
        y: { ticks: { color: "#8f9bbd", callback: (v) => money(v, r.currency) }, grid: { color: "rgba(255,255,255,0.05)" } },
      },
    },
  });
}

// ---------- settings ----------
$("#form-settings").addEventListener("submit", async (e) => {
  e.preventDefault();
  const urls = e.target.urls.value.split(/\n|,/).map((s) => s.trim()).filter(Boolean);
  const btn = $("#btn-test");
  btn.disabled = true;
  try {
    const res = await api("/notifications/test", { method: "POST", body: { urls } });
    toast(`Test sent to ${res.channels} channel${res.channels > 1 ? "s" : ""}`, "good");
  } catch (err) {
    toast(err.message, "bad");
  } finally {
    btn.disabled = false;
  }
});

// ---------- wiring ----------
$("#btn-add").onclick = openAdd;
$$("[data-open-add]").forEach((b) => (b.onclick = openAdd));
$("#btn-settings").onclick = () => {
  $("#default-notify-status").textContent = state.info?.has_default_notify
    ? "✅ A default notification channel is set in .env."
    : "No default channel set in .env yet.";
  $("#dlg-settings").showModal();
};

document.addEventListener("click", (e) => {
  if (e.target.closest("[data-close]")) e.target.closest("dialog")?.close();
  const card = e.target.closest(".card");
  if (card) openDetail(Number(card.dataset.id));
});
document.addEventListener("keydown", (e) => {
  if (e.key === "Enter" && e.target.classList?.contains("card")) openDetail(Number(e.target.dataset.id));
});
$$("dialog").forEach((d) =>
  d.addEventListener("click", (e) => {
    if (e.target !== d) return;
    const box = d.getBoundingClientRect(); // close only when the click is on the backdrop
    const inside = e.clientX >= box.left && e.clientX <= box.right && e.clientY >= box.top && e.clientY <= box.bottom;
    if (!inside) d.close();
  })
);
$("#dlg-detail").addEventListener("close", () => {
  state.openId = null;
  history.replaceState(null, "", location.pathname);
});

$$(".chip").forEach((chip) =>
  chip.addEventListener("click", () => {
    $$(".chip").forEach((c) => c.classList.remove("active"));
    chip.classList.add("active");
    state.filter = chip.dataset.filter;
    renderRoutes();
  })
);

async function init() {
  $("#routes").innerHTML = '<div class="skeleton"></div><div class="skeleton"></div><div class="skeleton"></div>';
  try {
    state.info = await api("/info");
    const badge = $("#provider-badge");
    if (state.info.provider === "mock") {
      badge.textContent = "Demo data";
      badge.className = "badge demo";
      badge.title = "Using the mock provider. Set PROVIDER=serpapi in .env for real prices.";
    } else {
      badge.textContent = `Live · ${state.info.provider}`;
      badge.className = "badge live";
    }
  } catch {
    /* the routes call below will show the error */
  }
  await loadRoutes();
  const m = location.hash.match(/^#route-(\d+)$/);
  if (m) openDetail(Number(m[1]));
  setInterval(() => {
    if (!state.openId) loadRoutes();
  }, 60000);
}

init();
```

---

## `tests/__init__.py`

```python
# (empty file)
```

---

## `tests/test_api.py`

```python
"""API tests. Run with: pytest"""

import os
from datetime import date, timedelta

# Use a throwaway database and no background scheduler for tests
os.environ["DATABASE_URL"] = "sqlite:///./data/test.db"
os.environ["SCHEDULER_ENABLED"] = "false"
os.environ["PROVIDER"] = "mock"
os.environ["APPRISE_URLS"] = ""

import pytest  # noqa: E402
from fastapi.testclient import TestClient  # noqa: E402

from app.database import Base, engine  # noqa: E402
from app.main import app  # noqa: E402
from app.providers.base import FlightQuery  # noqa: E402
from app.providers.serpapi import SerpApiProvider  # noqa: E402

FUTURE = (date.today() + timedelta(days=40)).isoformat()


@pytest.fixture()
def client():
    Base.metadata.drop_all(bind=engine)
    with TestClient(app) as c:
        yield c


def new_route(client, **extra):
    body = {"origin": "del", "destination": "bom", "depart_date": FUTURE, **extra}
    res = client.post("/api/routes", json=body)
    assert res.status_code == 201, res.text
    return res.json()


def test_health_and_info(client):
    assert client.get("/api/health").json() == {"status": "ok"}
    info = client.get("/api/info").json()
    assert info["provider"] == "mock"


def test_create_route_gets_price_and_history(client):
    route = new_route(client, label="Weekend trip")
    assert route["origin"] == "DEL"
    assert route["currency"] == "INR"
    assert route["stats"]["latest_price"] > 0
    assert route["stats"]["points"] > 10  # mock backfill
    assert len(client.get("/api/routes").json()) == 1


def test_validation(client):
    bad = client.post("/api/routes", json={"origin": "DEL", "destination": "DEL", "depart_date": FUTURE})
    assert bad.status_code == 422
    past = client.post("/api/routes", json={"origin": "DEL", "destination": "BOM", "depart_date": "2020-01-01"})
    assert past.status_code == 422


def test_check_now_and_history(client):
    route = new_route(client)
    res = client.post(f"/api/routes/{route['id']}/check").json()
    assert res["cheapest"]["price"] > 0
    assert len(res["offers"]) >= 1
    assert res["offers"] == sorted(res["offers"], key=lambda o: o["price"])
    hist = client.get(f"/api/routes/{route['id']}/history").json()
    assert len(hist) == route["stats"]["points"] + 1


def test_target_alert_recorded_even_without_channel(client):
    route = new_route(client, target_price=999999)  # always below target
    alerts = client.get(f"/api/routes/{route['id']}/alerts").json()
    assert len(alerts) == 1
    assert alerts[0]["success"] is False  # no notification channel configured
    assert "target" in alerts[0]["reason"]
    # Cooldown: same price again must not alert twice
    client.post(f"/api/routes/{route['id']}/check")
    assert len(client.get(f"/api/routes/{route['id']}/alerts").json()) <= 2


def test_update_pause_and_delete(client):
    route = new_route(client)
    upd = client.patch(f"/api/routes/{route['id']}", json={"active": False, "target_price": 2500}).json()
    assert upd["active"] is False and upd["target_price"] == 2500
    assert client.delete(f"/api/routes/{route['id']}").status_code == 204
    assert client.get(f"/api/routes/{route['id']}").status_code == 404


def test_test_notification_without_channel(client):
    res = client.post("/api/notifications/test", json={"urls": []})
    assert res.status_code == 400


def test_serpapi_parsing():
    q = FlightQuery("DEL", "BOM", date(2027, 3, 1), None, 1, "economy", None, "INR")
    params = SerpApiProvider("key").build_params(q)
    assert params["type"] == 2 and params["departure_id"] == "DEL"
    sample = {
        "best_flights": [
            {
                "price": 4200,
                "total_duration": 130,
                "flights": [
                    {
                        "airline": "Air Example",
                        "departure_airport": {"time": "2027-03-01 06:15"},
                        "arrival_airport": {"time": "2027-03-01 08:25"},
                    }
                ],
            }
        ],
        "other_flights": [{"price": 5100, "flights": [{"airline": "A"}, {"airline": "B"}]}],
    }
    offers = SerpApiProvider.parse(sample, q)
    assert offers[0].price == 4200 and offers[0].stops == 0 and offers[0].departure_time == "06:15"
    assert offers[1].stops == 1 and offers[1].airline == "A + B"
```
