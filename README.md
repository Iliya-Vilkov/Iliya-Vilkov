# Iliya Vilkov — Python Backend Developer

[![Python](https://img.shields.io/badge/Python-3.12+-blue.svg)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688.svg)](https://fastapi.tiangolo.com)
[![Django](https://img.shields.io/badge/Django-6.x-green.svg)](https://djangoproject.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-blue.svg)](https://postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-✓-2496ED.svg)](https://docker.com)
[![Celery](https://img.shields.io/badge/Celery-5.x-37814A.svg)](https://docs.celeryq.dev)
[![Redis](https://img.shields.io/badge/Redis-✓-DC382D.svg)](https://redis.io)

Python backend developer. I design REST APIs with Django and FastAPI and work with PostgreSQL, Celery, Redis and Docker.

## About

- **Location**: Nizhny Novgorod, Russia (open to relocation: Moscow, Saint Petersburg; open to remote)
- **Email**: iliyavilkov@gmail.com
- **Telegram**: [@EnotDD](https://t.me/EnotDD)
- **LinkedIn**: [ilia-vilkov](https://www.linkedin.com/in/ilia-vilkov-52806a391/)
- **Status**: Open to work — Python Backend Developer

I am looking for a product team in a SaaS or IT company. Six years of managing business processes help me design APIs around real workflows.

## Tech Stack

| Category | Technologies |
|---|---|
| **Languages** | Python 3.12+ |
| **Frameworks** | FastAPI, Django, Django REST Framework |
| **DB & ORM** | PostgreSQL, SQLAlchemy, Alembic, Django ORM |
| **Queues / Cache** | Celery, Redis, Flower |
| **Search** | Elasticsearch, Qdrant |
| **Auth** | JWT |
| **DevOps** | Docker, Docker Compose, Nginx, CI/CD |
| **Testing** | pytest |
| **Tools** | Git, SQL, Sentry |

## Work Experience

### Python Developer | [Gisline](https://gisline.tech) | June 2026 — Present

GISLINE is a platform for cadastral engineers: geometry checks for territorial zones and XML packages for Roskadastr.

**Stack:** Python 3.12, FastAPI, SQLAlchemy 2, Alembic, PostgreSQL 16, Celery, Redis, Docker, nginx, S3 (Yandex Object Storage)

- Moved accounts, roles and projects to PostgreSQL: models, Alembic migrations and repositories.
- Implemented XML submission to Roskadastr: packages of hundreds of files, a zone decision card, neighbouring plots and land-use rules.
- Set up Docker Compose for local and production environments: API, workers, beat, Flower, frontend behind nginx.
- Moved geometry runs to Celery with separate queues for short and heavy jobs, so a long calculation does not block the API.
- Parsed Rosreestr responses from protocol PDFs and error statements, so rejected zones return for a new decision.
- Reduced submission history payload: admin history on production exceeded 700 MB and crashed the API at the 768 MB limit.
- Moved source files and order output to Yandex Object Storage: archives download from the bucket by link.
- Moved zone assembly to a server-side queue, so a run continues after the engineer closes the page.

### Python Developer | [NotPIM](https://notpim.com/) | May 2026 — June 2026

PIM system for product catalog management and product card enrichment. Worked in a team with GitLab, code review and Jira.

**Stack:** Django, DRF, PostgreSQL, Elasticsearch, Qdrant, Redis, Celery, LangChain, OpenRouter, Docker, GitLab CI

- Designed a unified search API over PostgreSQL, Elasticsearch, Qdrant and web sources.
- Added semantic search on Qdrant and full-text search on Elasticsearch with reindexing.
- Built product catalog quality control on Celery: issue model, analytics and quality sorting.
- Automated product card enrichment: HTML cleanup, LLM extraction of attributes and write-back to the enrichment pipeline.

### Python Developer | Equilic | June 2025 — May 2026

SaaS productivity platform: diary, tasks, finance and calendar. Designed the architecture from scratch and brought the product to production.

**Stack:** Django 6, DRF, PostgreSQL, Celery, Redis, Docker, pytest, Sentry

- Designed 26 Django models with GIN indexes and DB-level constraints.
- Implemented 40+ REST endpoints with OpenAPI docs (drf-spectacular).
- Set up background jobs on Celery and Redis: daily reports, reminders and trial subscription management.
- Built billing with trial, active, past_due and cancelled statuses, a webhook handler and feature flags; connected YooKassa and T-Bank.
- Covered the product with tests at 80%, set up CI with migration checks and Sentry in production.

### Python Developer | [PRODUCTLAB](https://tablecrm.com) | October 2024 — June 2025

TableCRM is a CRM for business process automation. Team of 16–18 engineers, Scrum.

**Stack:** FastAPI, PostgreSQL, AWS S3, Docker, pytest, Git

- Developed and maintained a REST API on FastAPI in a microservice architecture.
- Moved image uploads to AWS S3 and set up Docker Compose for local and production environments.
- Took part in CI/CD, code review and pytest testing.
- Connected bank and online cash register payments, so the CRM covered the full payment cycle.
- Refactored the codebase: fixed FastAPI typing, added function descriptions and removed 1000+ linter errors.

## Projects

### WALLET — concurrent wallet API

REST API for wallet balances with correct handling of concurrent operations.

**Stack:** FastAPI, async SQLAlchemy, PostgreSQL, Alembic, Docker, pytest, GitHub Actions

**Links:** [GitHub](https://github.com/Iliya-Vilkov/WALLET)

### BookingSeats — cafe seat booking system (team project)

Event-driven REST API for cafe table reservations. Team project at Yandex Practicum.

**Stack:** FastAPI, PostgreSQL, SQLAlchemy, Alembic, RabbitMQ, Celery, Flower, Docker, JWT, Pydantic v2

- Outbox Pattern → RabbitMQ → Celery for reliable event delivery
- REST API for cafes, tables, time slots, dishes, promotions, bookings and media
- Email notifications via Celery and task monitoring via Flower
- Request tracing with `correlation_id` (`X-Request-ID`) from API to Celery

**Links:** [GitHub](https://github.com/Iliya-Vilkov/BOOKING_SEATS)

### Foodgram — recipe social network

Backend with REST API, authentication, subscriptions, favourites, shopping list and tag filtering.

**Stack:** Python, Django, DRF, PostgreSQL, Docker, Nginx, GitHub Actions

**Links:** [GitHub](https://github.com/Iliya-Vilkov/foodgram)

### MovieHub — movie exchange platform

Movies, genres, actors, ratings and comments. Favourites, subscriptions, watchlist, search by genres and actors.

**Stack:** Python, Django, DRF, PostgreSQL, Docker

**Links:** [GitHub](https://github.com/Iliya-Vilkov/MovieHub)

## Education

- **2026** — Yandex Practicum, Python Developer (advanced level)
- **2022** — IT Academy, Python Developer
- **2019** — NSUEE, Bachelor's degree, Information Technologies and Communication Systems

## Repositories

| Project | Stack | Links |
|---|---|---|
| **WALLET** | FastAPI, async SQLAlchemy, PostgreSQL, Docker | [GitHub](https://github.com/Iliya-Vilkov/WALLET) |
| **BookingSeats** | FastAPI, RabbitMQ, Celery, SQLAlchemy | [GitHub](https://github.com/Iliya-Vilkov/BOOKING_SEATS) |
| **Foodgram** | Django, DRF, Docker, Nginx, CI/CD | [GitHub](https://github.com/Iliya-Vilkov/foodgram) |
| **MovieHub** | Django, DRF, PostgreSQL, Docker | [GitHub](https://github.com/Iliya-Vilkov/MovieHub) |
| **events-aggregator** | Events Provider API aggregator | [GitHub](https://github.com/Iliya-Vilkov/events-aggregator) |

---

**Last updated**: December 2026
