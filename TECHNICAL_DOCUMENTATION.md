# Verno Intel — Technical Documentation

> **Version:** 1.1.0-draft · **Last updated:** May 2026
> **Author:** Oluwasegun (Ajet) · **Status:** Pre-launch

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Architecture Overview](#2-architecture-overview)
3. [Project Structure & File Map](#3-project-structure--file-map)
4. [Data Model & Database](#4-data-model--database)
5. [Authentication & Security](#5-authentication--security)
6. [Core Business Logic — The Search Pipeline](#6-core-business-logic--the-search-pipeline)
7. [Pricing & Credits System](#7-pricing--credits-system)
8. [API Reference](#8-api-reference)
9. [Configuration & Environment](#9-configuration--environment)
10. [Deployment & Infrastructure](#10-deployment--infrastructure)
11. [Testing](#11-testing)
12. [Current Status & Future Work](#12-current-status--future-work)

---

## 1. Executive Summary

### What is Verno Intel?

Verno Intel is a **B2B data collection platform** that harvests comprehensive place data for any city in the world. While originally built for restaurant discovery, the platform now supports **any Google Places type** (pharmacy, doctor, hospital, etc.) as well as **keyword-based searches** for categories that don't map to a predefined type (e.g. "Hörakustiker", "HNO-Praxis"). Customers specify a city, pay per-search based on city size, and receive a cleaned dataset (CSV, JSON, or Parquet) containing every matching place the Google Places API knows about in that area.

### The Problem

Google's Places API returns a maximum of 60 results per query. Collecting *all* places of a given type in a city (often hundreds to tens of thousands) requires an intelligent spatial search strategy that subdivides the city into tiles, manages API pagination, deduplicates results, and handles high-density areas adaptively.

### How It Solves It

The core of Verno Intel is an **adaptive density-based spatial search algorithm** that:

1. Geocodes a city name to coordinates
2. Fetches the real administrative boundary polygon from OpenStreetMap
3. Generates a grid of search tiles covering the city
4. Scans each tile via the Google Places Nearby Search API
5. Detects high-density areas (where the API maxes out at 60 results) and recursively subdivides those tiles into smaller regions
6. Deduplicates, cleans, and transforms the raw data into a polished dataset
7. Caches results so repeat requests are served instantly

### Tech Stack

| Layer | Technology |
|-------|-----------|
| **API Framework** | FastAPI (Python 3.11+) |
| **ORM / Models** | SQLModel + SQLAlchemy 2.0 |
| **Database** | PostgreSQL 13 |
| **Migrations** | Alembic |
| **Auth** | JWT (PyJWT) + bcrypt + TOTP-based 2FA (pyotp) |
| **External APIs** | Google Places API, Google Geocoding API, OpenStreetMap Nominatim, RapidAPI City API, API Ninjas |
| **Data Processing** | pandas, shapely |
| **Profile Configuration** | PyYAML (search campaign profiles) |
| **Storage** | Local filesystem (dev) / Google Cloud Storage (prod) |
| **Infrastructure** | Docker Compose, Terraform (GCP), Caddy reverse proxy |
| **Cloud Services** | GCS buckets, BigQuery, Cloud Tasks (planned) |

---

## 2. Architecture Overview

### Layered Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      CLIENT LAYER                           │
│  (Future frontend · Swagger UI · API consumers)             │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS
┌──────────────────────────▼──────────────────────────────────┐
│                    REVERSE PROXY (Caddy)                    │
│  Port 80/443 → backend:8000                                 │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                     API LAYER (FastAPI)                     │
│                                                             │
│  api/main.py         → App factory, CORS, middleware        │
│  api/middleware.py   → Request logging (JSON structured)    │
│  api/deps.py         → DI: SessionDep, CurrentUser, auth    │
│  api/routes/                                                │
│    ├── login.py      → OAuth2 login, 2FA verify, password   │
│    ├── users.py      → CRUD users, signup, profile          │
│    ├── searches.py   → Create/poll/download search jobs     │
│    ├── pricing.py    → Tiers, quotes, orders, credits       │
│    ├── admin.py      → Dashboard, job/cache/credit mgmt     │
│    ├── two_factor.py → 2FA setup/confirm/disable/devices    │
│    └── utils.py      → Health check, test email             │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                   SERVICE LAYER                             │
│                                                             │
│  search_algorithm_main.py  → SearchOrchestrator (core algo) │
│  search_service.py         → Job lifecycle management       │
│  search_profile.py         → YAML/JSON profile loader       │
│  place_types.py            → Place type validation          │
│  city_population_service.py→ Population APIs + tier classify│
│  boundary_service.py       → OSM boundary fetch + caching   │
│  transformer.py            → Data cleaning/transformation   │
│  storage_service.py        → Local + GCS storage backends   │
│  services_config.py        → Dataclass configs, logging     │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                     DATA LAYER                              │
│                                                             │
│  PostgreSQL 13                                              │
│    ├── users, trusted_devices        (SQLModel)             │
│    ├── search_jobs, search_metrics   (SQLAlchemy Base)      │
│    ├── cached_searches               (SQLAlchemy Base)      │
│    ├── city_boundaries               (SQLAlchemy Base)      │
│    ├── city_populations              (SQLAlchemy Base)      │
│    ├── pricing_tiers, volume_discounts, credit_bundles      │
│    ├── orders, credit_balances, credit_transactions         │
│    └── Alembic migrations (9 versions)                      │
│                                                             │
│  File Storage                                               │
│    ├── dev/data/{csv,json,parquet}/   (local, raw chunks)   │
│    ├── dev/data/output/cleaned/       (local, transformed)  │
│    ├── dev/data/output/combined/      (local, profile merge)│
│    ├── dev/checkpoints/               (local)               │
│    └── gs://verno-bucket/             (production GCS)      │
└─────────────────────────────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                   EXTERNAL SERVICES                         │
│                                                             │
│  Google Places Nearby Search API   (place discovery)        │
│  Google Geocoding API              (city → coordinates)     │
│  OpenStreetMap Nominatim           (admin boundaries)       │
│  RapidAPI City API                 (population data)        │
│  API Ninjas City API               (population fallback)    │
│  SMTP server                       (email notifications)    │
└─────────────────────────────────────────────────────────────┘
```

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Two ORM patterns** — SQLModel for user-facing tables, raw SQLAlchemy `DeclarativeBase` for job/metrics tables | The jobs system was built first with async SQLAlchemy patterns; user/pricing tables were added later following the FastAPI full-stack template (SQLModel). Both coexist via shared Alembic migrations. |
| **Background tasks via FastAPI `BackgroundTasks`** | Simple, no external broker needed for MVP. Cloud Tasks integration is scaffolded in Terraform but not yet wired in. |
| **Boundary-aware tile generation** | Using OSM's real administrative polygons instead of Google's viewport means we only search *inside* the city, avoiding wasted API calls in neighboring areas. |
| **3-tier boundary cache (L1→L2→L3)** | In-memory dict → PostgreSQL `city_boundaries` table → Nominatim API. Boundaries rarely change, so aggressive caching is safe. |
| **Dual population APIs** | RapidAPI is primary but occasionally fails; API Ninjas is the fallback. Both normalize to the same dict shape before DB upsert. |
| **Pricing in USD cents** | Avoids floating-point rounding issues. `29900` = $299.00. |

---

## 3. Project Structure & File Map

```
Geolocation_Ingestor_App/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── main.py               # FastAPI app factory, router assembly, startup
│   │   │   ├── deps.py               # Dependency injection: SessionDep, CurrentUser, auth
│   │   │   ├── middleware.py         # RequestLoggingMiddleware (JSON structured logs)
│   │   │   └── routes/
│   │   │       ├── login.py          # OAuth2 login, 2FA verify, password reset, email verify
│   │   │       ├── users.py          # User CRUD, signup, profile, password change
│   │   │       ├── searches.py       # POST create search, GET status/list, GET download
│   │   │       ├── pricing.py        # Tiers, bundles, quotes, orders, credits
│   │   │       ├── admin.py          # Superuser: dashboard, job/cache/credit management
│   │   │       ├── two_factor.py     # 2FA setup/confirm/disable, trusted device management
│   │   │       ├── utils.py          # Health check, test email
│   │   │       ├── downloads.py      # (not yet mounted — needs refactoring)
│   │   │       ├── private.py        # Local-environment-only debug routes
│   │   │       └── webhooks.py       # Webhook handling (scaffolded)
│   │   │
│   │   ├── core/
│   │   │   ├── config.py             # Pydantic Settings: all env vars, DB URI, CORS
│   │   │   ├── db.py                 # init_db(): runs on startup, seeds superuser
│   │   │   └── security.py           # JWT create/verify, bcrypt, UserManager
│   │   │
│   │   ├── models/
│   │   │   ├── __init__.py           # Central export of all models + schemas
│   │   │   ├── users.py              # User, UserCreate, Token, 2FA schemas, TrustedDevice
│   │   │   ├── jobs.py               # SearchJob, SearchMetrics, CachedSearch, CityBoundary,
│   │   │   │                         # CityPopulation, JobRequest/Response, Database, Repository
│   │   │   └── pricing.py            # PricingTier, VolumeDiscount, CreditBundle, Order,
│   │   │                             # CreditBalance, CreditTransaction + Pydantic schemas
│   │   │
│   │   ├── services/
│   │   │   ├── services_config.py        # Dataclass configs (Search, API, Storage, BigQuery),
│   │   │   │                             # JSON logger setup, global config instances
│   │   │   ├── search_algorithm_main.py  # Core search: SearchOrchestrator, TileManager,
│   │   │   │                             # PlacesClient, ResultStore, CheckpointManager,
│   │   │   │                             # CLI entry point with profile mode
│   │   │   ├── search_profile.py         # SearchPass/SearchProfile dataclasses, YAML/JSON loader
│   │   │   ├── place_types.py            # SUPPORTED_PLACE_TYPES frozenset, validation helpers
│   │   │   ├── search_service.py         # RestaurantSearchService: job lifecycle, combine+clean
│   │   │   ├── city_population_service.py  # CityAPIClient, NinjaCityAPIClient,
│   │   │   │                               # CityPopulationService, tier classification
│   │   │   ├── boundary_service.py   # BoundaryService (L1/L2/L3 cache), Nominatim fetch,
│   │   │   │                         # BoundaryAwareTileManager, shapely polygon ops
│   │   │   ├── transformer.py        # RestaurantTransformer: clean/flatten raw Places data
│   │   │   ├── storage_service.py    # StorageBackend protocol, LocalStorageBackend,
│   │   │   │                         # GCSStorageBackend, chunk combining, signed URLs
│   │   │   ├── cache_service.py      # Cache service utilities
│   │   │   └── task_queue.py         # Cloud Tasks integration (scaffolded)
│   │   │
│   │   ├── profiles/                     # Search campaign profiles (YAML/JSON)
│   │   │   └── hearing_aid_leipzig.yaml  # Multi-pass profile: ENT doctors, hospitals,
│   │   │                                 # competitors, Geers footprint, GPs
│   │   │
│   │   ├── alembic/
│   │   │   ├── env.py                # Alembic config, imports all models
│   │   │   └── versions/             # 9 migration scripts
│   │   │
│   │   ├── crud.py                   # User CRUD helpers, authenticate()
│   │   ├── main.py                   # Uvicorn entry point
│   │   ├── utils.py                  # Email utilities (not shown but imported)
│   │   ├── initial_data.py           # DB init script
│   │   └── backend_pre_start.py      # Pre-start health check
│   │
│   ├── scripts/
│   │   ├── seed_pricing.py           # Seeds pricing tiers, bundles, volume discounts
│   │   ├── prestart.sh               # Runs alembic upgrade + pre-start check
│   │   └── test.sh / format.sh / lint.sh
│   │
│   ├── tests/                        # Pytest test suites
│   ├── Dockerfile                    # Backend container image
│   └── pyproject.toml                # Dependencies (uv)
│
├── terraform/
│   ├── main.tf                       # GCS buckets, BigQuery dataset, Cloud Tasks queue
│   ├── variables.tf                  # Project config, regions, bucket names
│   └── scripts/Install_docker.sh
│
├── tests/                            # Root-level integration tests
├── docs/
│   ├── TECHNICAL_DOCUMENTATION.md    # ← This document
│   └── architecture/                 # Generated architecture diagrams (Graphviz)
│
├── legacy/                           # Original prototype code (pre-FastAPI)
├── docker-compose.yml                # PostgreSQL + Adminer + Caddy
├── Caddyfile                         # Reverse proxy: :80 → backend:8000
├── .env                              # Environment variables (not committed)
└── requirements.txt                  # Pip fallback dependencies
```

---

## 4. Data Model & Database

### Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o{ trusted_devices : "has"
    users ||--o{ orders : "places"
    users ||--o| credit_balances : "has"
    users ||--o{ credit_transactions : "generates"

    pricing_tiers ||--o{ orders : "prices"
    credit_bundles ||--o{ orders : "packages"
    orders ||--o{ credit_transactions : "creates"

    search_jobs ||--|| search_metrics : "has"
    search_jobs ||--o| cached_searches : "populates"

    users {
        uuid id PK
        string first_name
        string last_name
        string email UK
        bool is_active
        bool is_superuser
        bool is_verified
        string hashed_password
        string totp_secret
        bool totp_enabled
        datetime created_at
        datetime updated_at
    }

    trusted_devices {
        uuid id PK
        uuid user_id FK
        string token_hash
        string device_name
        datetime created_at
        datetime expires_at
    }

    search_jobs {
        uuid id PK
        string location
        string country
        json formats
        string status
        int progress_percent
        string phase
        datetime created_at
        datetime started_at
        datetime completed_at
        int total_restaurants
        json output_paths
        text error_message
        string city_tier
        int price_usd
        string order_id
    }

    search_metrics {
        int id PK
        uuid job_id FK
        string city_name
        int total_api_requests
        int unique_results
        int api_errors
        float total_search_time_seconds
        int tiles_processed
        int high_density_areas
        int deep_dive_count
        float efficiency_ratio
    }

    cached_searches {
        int id PK
        string location_key UK
        string location_display
        float latitude
        float longitude
        datetime created_at
        datetime expires_at
        int total_restaurants
        string csv_path
        string json_path
        string parquet_path
        string cleaned_csv_path
        string cleaned_json_path
        string cleaned_parquet_path
        uuid source_job_id
    }

    city_boundaries {
        int id PK
        string location_key UK
        string display_name
        int osm_id
        string osm_type
        int admin_level
        float min_lat
        float min_lng
        float max_lat
        float max_lng
        json geojson
        datetime created_at
        datetime updated_at
    }

    city_populations {
        int id PK
        string city_name
        string country_code
        bool is_capital
        int population
        float latitude
        float longitude
        string state
        datetime fetched_at
    }

    pricing_tiers {
        int id PK
        string name
        string slug UK
        int min_population
        int max_population
        bool includes_capitals
        int price_usd
        int credit_value
        bool is_active
    }

    volume_discounts {
        int id PK
        int min_cities
        int discount_percent
    }

    credit_bundles {
        int id PK
        string name
        int total_credits
        int price_usd
        bool is_active
    }

    orders {
        uuid id PK
        uuid user_id FK
        string order_type
        int pricing_tier_id FK
        string city_name
        string country_code
        int credit_bundle_id FK
        int quantity
        int subtotal_usd
        int discount_percent
        int total_usd
        string status
        datetime created_at
        datetime paid_at
    }

    credit_balances {
        int id PK
        uuid user_id FK
        int total_credits
        int used_credits
    }

    credit_transactions {
        int id PK
        uuid user_id FK
        uuid order_id FK
        string job_id
        int credits_delta
        string description
        datetime created_at
    }
```

### Table Details

#### `users` (SQLModel)
The user account table. Supports superuser flag, email verification, and optional TOTP-based 2FA. The `totp_secret` stores the Base32 TOTP seed; it's set during `/2fa/setup` but `totp_enabled` remains `false` until the user confirms with a valid code.

#### `trusted_devices` (SQLModel)
When a user completes 2FA login with `trust_this_device: true`, the server generates a random token (`secrets.token_urlsafe(48)`), stores the SHA-256 hash here, and returns the raw token to the client. On future logins, the client sends it via `X-Device-Token` header to skip TOTP. Entries expire after 30 days.

#### `search_jobs` (SQLAlchemy Base)
Tracks every search from creation to completion. Statuses: `pending → running → completed | failed | cancelled`. The `output_paths` JSON column stores both raw chunk paths and cleaned output paths. Pricing metadata (`city_tier`, `price_usd`, `order_id`) is recorded at creation time.

#### `search_metrics` (SQLAlchemy Base)
One-to-one with `search_jobs`. Captures API performance data: total requests, unique results, tiles processed, deep-dive count, efficiency ratio, search duration. Created by `RestaurantSearchService._save_metrics()` on job completion.

#### `cached_searches` (SQLAlchemy Base)
Cache layer for completed searches. Keyed by normalized location string. Stores paths to both raw and cleaned output files. Expires after 60 days (configurable via `StorageConfig.CACHE_EXPIRY_DAYS`). When a user requests a search for a cached location, credits are still charged but the result is returned immediately.

#### `city_boundaries` (SQLAlchemy Base)
Persistent L2 cache for OpenStreetMap administrative boundary polygons. Stores the full GeoJSON geometry so the search algorithm can filter tiles to only those inside the actual city limits. Stale after 180 days.

#### `city_populations` (SQLAlchemy Base)
Cache for city population data used in pricing tier classification. Unique on `(city_name, country_code)`. Stale after 30 days. Populated by `CityPopulationService` from RapidAPI or API Ninjas.

#### `pricing_tiers` (SQLModel)
Defines the three pricing tiers:

| Tier | Population | Price | Credits |
|------|-----------|-------|---------|
| Standard | < 500K | $299 | 1 |
| Major Metro | 500K–2M | $599 | 2 |
| Capital/Mega | > 2M or national capital | $999 | 3 |

#### `volume_discounts` (SQLModel)
Quantity-based discount brackets: 5+ cities → 10% off, 10+ → 15%, 20+ → 20%.

#### `credit_bundles` (SQLModel)
Pre-packaged credit packs:

| Bundle | Credits | Price | Savings |
|--------|---------|-------|---------|
| Starter Pack | 3 | $799 | ~11% |
| Regional Pack | 9 | $1,999 | ~26% |
| National Pack | 21 | $4,999 | ~28% |

#### `orders` (SQLModel)
Purchase records for both single-city and bundle orders. Lifecycle: `pending → paid | cancelled | refunded`. Bundle orders credit the user's balance on confirmation.

#### `credit_balances` (SQLModel)
One row per user. Tracks `total_credits` (lifetime purchased) and `used_credits` (lifetime consumed). The `remaining_credits` property is computed as the difference.

#### `credit_transactions` (SQLModel)
Immutable audit log for every credit movement. Positive `credits_delta` = purchase, negative = consumption. Links to both `order_id` (for purchases) and `job_id` (for search deductions).

### Migration History

| Version | Description |
|---------|------------|
| `f87e42019d05` | Create initial tables (users, search_jobs, search_metrics, cached_searches) |
| `6eab40ebcd16` | Add pricing tables + city_populations |
| `64ebe24398e3` | Rename all `_eur` columns to `_usd` |
| `8e22920e39e8` | Add `totp_secret` and `totp_enabled` to users |
| `6d64929117c3` | Create `trusted_devices` table |
| `a1b2c3d4e5f6` | Add cleaned_path columns to cached_searches |
| `a7f3b1c2d4e5` | Add city_name to search_metrics |
| `b3c4d5e6f7a8` | Create city_boundaries table |
| `bd82d41306f8` | Drop search_quota from users |

---

## 5. Authentication & Security

### Authentication Flow

Verno Intel uses **JWT bearer tokens** with OAuth2 password flow. All protected endpoints require a valid `Authorization: Bearer <token>` header.

```
┌──────────┐          ┌──────────────┐          ┌───────────┐
│  Client  │          │  POST /login │          │  Server   │
│          │────────> │/access-token │─────────>│           │
│          │          │              │          │           │
│          │          │  email +     │          │ Verify    │
│          │          │  password    │          │ password  │
│          │<──────── │              │<─────────│ (bcrypt)  │
│          │          │              │          │           │
│  if 2FA  │          │ requires_2fa │          │ Check     │
│  enabled:│<─────────│ = true       │<─────────│ totp_     │
│          │          │ + temp_token │          │ enabled   │
│          │          │ (5 min TTL)  │          │           │
│          │          │              │          │           │
│  POST    │─────────>│ /login/      │─────────>│ Verify    │
│  verify  │          │ verify-2fa   │          │ TOTP      │
│  -2fa    │<─────────│              │<─────────│ code      │
│          │          │ access_token │          │           │
│          │          │ + device_    │          │ Issue     │
│          │          │   token      │          │ real JWT  │
└──────────┘          └──────────────┘          └───────────┘
```

### Token Types

| Token | Purpose | TTL | JWT `purpose` field |
|-------|---------|-----|---------------------|
| **Access token** | Authenticate all API requests | 8 days | `"access"` (default) |
| **2FA temp token** | Only valid at `/login/verify-2fa` | 5 minutes | `"2fa"` |
| **Device token** | Skip 2FA on trusted devices | 30 days | N/A (not a JWT — raw `secrets.token_urlsafe(48)`, stored as SHA-256 hash) |

### 2FA Temp Token Guard

The dependency `get_current_user()` in `api/deps.py` explicitly rejects tokens where `purpose == "2fa"`. This prevents a temp token from being used to access any endpoint other than the 2FA verification endpoint. This is a critical security control — without it, a user who intercepts the temp token could bypass 2FA entirely.

### Two-Factor Authentication (TOTP)

The 2FA system uses **Time-based One-Time Passwords** (RFC 6238) via the `pyotp` library.

**Setup flow:**
1. `POST /2fa/setup` → Generates a `pyotp.random_base32()` secret, stores it on the user (but leaves `totp_enabled = false`), returns the secret + QR provisioning URI
2. User scans QR code with authenticator app (Google Authenticator, Authy, 1Password, etc.)
3. `POST /2fa/confirm` → User submits a 6-digit code. Server verifies with `valid_window=1` (allows ±30s clock drift). On success, sets `totp_enabled = true`

**Disable flow:**
- `POST /2fa/disable` requires both the current password AND a valid TOTP code to prevent unauthorized deactivation

### Trusted Devices

When completing 2FA with `trust_this_device: true`:
1. Server generates `secrets.token_urlsafe(48)` (64 bytes of entropy)
2. Stores `SHA-256(token)` in `trusted_devices` table with 30-day expiry
3. Returns raw token as `device_token` in the response
4. Client stores the raw token and sends it via `X-Device-Token` header on future logins
5. Server hashes the incoming token, looks it up → if valid and not expired, 2FA is skipped

Users can list and revoke trusted devices via `GET/DELETE /2fa/trusted-devices`.

### Role-Based Access

Two roles: **regular user** and **superuser**.

- **Regular users** can manage their own profile, create searches, manage orders/credits, manage their own 2FA
- **Superusers** get access to the `/admin/*` routes (dashboard, job management, cache purging, credit adjustments) and utility routes (test email)

The `get_current_active_superuser` dependency enforces superuser access.

### Password Security

- Hashed with **bcrypt** via `passlib.context.CryptContext`
- Minimum 8 characters, maximum 128
- Password reset uses time-limited email tokens (48h TTL)
- Users cannot reuse their current password when changing

### Request Logging

All HTTP requests are logged by `RequestLoggingMiddleware` in structured JSON format:

```json
{
  "method": "POST",
  "path": "/api/v1/searches/",
  "status_code": 201,
  "duration_ms": 142.5,
  "client_ip": "203.0.113.42",
  "user_agent": "Mozilla/5.0 ..."
}
```

Security events (login success/failure, 2FA events, account deletion) are logged with explicit `event` tags for audit trail analysis.

---

## 6. Core Business Logic — The Search Pipeline

This is the heart of Verno Intel. The pipeline takes a city name and a place type (or keyword) and produces a complete, deduplicated, cleaned dataset of every matching place in that city.

### End-to-End Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API as POST /searches/
    participant POP as CityPopulationService
    participant DB as PostgreSQL
    participant BG as Background Task
    participant ORCH as SearchOrchestrator
    participant GAPI as Google Places API
    participant OSM as Nominatim (OSM)
    participant FS as File Storage

    C->>API: {city: "Berlin", country: "Germany"}
    API->>API: Validate & normalize input
    API->>POP: classify_city("Berlin", "Germany")
    POP->>DB: Check city_populations cache
    alt Cache miss or stale
        POP->>POP: RapidAPI → fallback API Ninjas
        POP->>DB: Upsert city_populations
    end
    POP-->>API: (population, tier: Major Metro, 2 credits)

    API->>DB: Check credit_balances
    alt Insufficient credits
        API-->>C: 402 Insufficient credits
    end
    API->>DB: Deduct credits + log transaction

    API->>DB: Check cached_searches
    alt Cache hit (not expired)
        API-->>C: 200 Cached result (instant)
    end

    API->>DB: INSERT search_jobs (status=pending)
    API->>BG: add_task(_run_search_job, job_id)
    API-->>C: 201 {job_id, status: pending}

    BG->>DB: Load SearchJob
    BG->>ORCH: execute_search(job)

    ORCH->>GAPI: Geocode "Berlin, Germany"
    GAPI-->>ORCH: (52.52, 13.405, viewport)

    ORCH->>OSM: get_boundary("Berlin, Germany")
    OSM-->>ORCH: Boundary polygon (GeoJSON)

    Note over ORCH: Generate boundary-aware tile grid<br/>(only tiles inside city polygon)

    loop Phase 1: Initial Scan
        ORCH->>GAPI: Nearby Search (tile center, radius)
        GAPI-->>ORCH: Up to 60 results (3 pages)
        Note over ORCH: Deduplicate by place_id<br/>Buffer results, flush chunks at 500
        alt High density (60 results, 3 pages)
            Note over ORCH: Push tile to deep-dive stack
        end
    end

    loop Phase 2: Deep Dive
        Note over ORCH: Pop tile from stack
        ORCH->>GAPI: Nearby Search (smaller radius)
        alt Still high density
            Note over ORCH: Subdivide into 4 sub-tiles<br/>Push back to stack
        end
        Note over ORCH: Stop subdividing at min_step (0.005°)
    end

    ORCH->>FS: Flush final buffer
    ORCH-->>BG: SearchResult (metrics, paths)

    BG->>FS: Combine chunks → clean with Transformer
    BG->>DB: UPDATE search_jobs (status=completed)
    BG->>DB: INSERT search_metrics
    BG->>DB: UPSERT cached_searches
```

### The Search Algorithm (`search_algorithm_main.py`)

This is a ~1,670 line module with clean separation of concerns:

#### Component Responsibilities

| Class | Role |
|-------|------|
| `SearchOrchestrator` | Main coordinator. Manages the 4-phase lifecycle: geocoding → initial scan → deep dive → finalize. Handles checkpoint resume. |
| `SearchConfig` | Frozen dataclass holding algorithm parameters (`initial_step`, `min_step`, `max_pages`, `place_type`, `keyword`, `chunk_size`, `test_max_requests`). |
| `TileManager` | Grid generation and subdivision. Converts tile size to search radius in meters (adjusting for latitude). Decides when to subdivide based on density threshold. |
| `PlacesClient` | Google Places API wrapper with retry logic (`urllib3.Retry`), pagination handling, and rate-limit back-off on `OVER_QUERY_LIMIT`. Accepts both `type` and `keyword` parameters. |
| `ResultStore` | Buffers results in memory, flushes to storage in configurable chunks (default: 500 records). Supports CSV, JSON, and Parquet output. |
| `CheckpointManager` | Pickle-based state persistence. Saves `SearchState` (pending tiles, processed keys, seen place IDs, high-density stack) at configurable intervals. Enables resume after crashes. |
| `ScanMetrics` | Tracks API usage: total requests, unique results, efficiency ratio, error rate, timing. Serializable to dict for DB persistence. |
| `SearchState` | Mutable state container: pending tiles, high-density stack, processed tile keys, seen place IDs, deep-dive count. The `add_place()` method returns `True` only for new place IDs (deduplication). |
| `BoundaryAwareTileManager` | Extended tile manager from `boundary_service.py`. Only generates tiles whose center falls within the OSM polygon. Filters results to only include places within the boundary. |

#### Phase Details

**Phase 1: Geocoding + Grid Generation**
- Geocodes the location via Google Geocoding API
- Attempts to fetch the real administrative boundary from OSM Nominatim (via `BoundaryService`)
- If boundary fetch succeeds: generates tiles only within the polygon (no wasted API calls)
- If boundary fetch fails: falls back to Google's viewport with 5% padding
- Initial tile size: `0.02°` (~2.2 km)

**Phase 2: Initial Scan**
- Iterates through every tile in the grid
- For each tile: calls Places Nearby Search with the tile's center and calculated radius
- Paginates up to 3 pages (Google's max = 20 results/page = 60 max)
- New place IDs are added to `SearchState.seen_place_ids` (dedup via set)
- If a tile yields 60 results across 3 pages, it's flagged as high-density and pushed to the deep-dive stack
- Results are buffered and flushed every 500 records
- Checkpoints are saved every 50 tiles (configurable)
- Progress: 0%–50%

**Phase 3: Deep Dive**
- Pops tiles from the high-density stack
- For each: searches with a smaller radius, checks if still high-density
- If still high-density AND tile size > `min_step` (0.005°): subdivides into 4 sub-tiles and pushes them back on the stack
- Stops subdividing at `min_step` to prevent infinite recursion
- Progress: 50%–100%

**Phase 4: Finalize**
- Flushes any remaining buffered results
- Saves final checkpoint with `COMPLETED` status
- Returns `SearchResult` with total places, search time, API stats, and output paths

#### The Request Cap (`test_max_requests`)

For development and testing, the `SearchConfig.test_max_requests` parameter caps the total number of API requests. When set (e.g., `50`), the algorithm stops after that many requests regardless of how many tiles remain. Set to `None` for production.

#### Configurable Place Type & Keyword Search

The search algorithm supports three modes of operation via `SearchConfig`:

| Mode | CLI flags | API params | Use case |
|------|-----------|------------|----------|
| **Type-only** | `--place-type pharmacy` | `type=pharmacy` | When a Google Places type exists for the category |
| **Type + keyword** | `--place-type doctor --keyword "HNO"` | `type=doctor&keyword=HNO` | Filtering within a broad type |
| **Keyword-only** | `--keyword "Hörakustiker" --place-type ""` | `keyword=Hörakustiker` | When no predefined Google type fits |

`PlacesClient.search_nearby()` conditionally includes `type` and `keyword` in the Nearby Search API call. If `place_type` is empty/`None`, only `keyword` is sent; if `keyword` is `None`, only `type` is sent. At least one must be provided.

#### Place Type Validation (`place_types.py`)

Before any API call, user-supplied `place_type` values are validated against `SUPPORTED_PLACE_TYPES` — a `frozenset` of ~100 types from Google's legacy Nearby Search documentation. Invalid types are rejected with a helpful error message suggesting similar valid types and recommending `--keyword` as an alternative.

```
$ python search_algorithm_main.py "Leipzig" --place-type foobar
error: 'foobar' is not a supported Google Places type. Did you mean: bar?
Tip: If the place category you need doesn't have a dedicated type,
     use --keyword instead (e.g. --keyword 'Hörakustiker').
```

Keywords bypass this validation entirely — they are passed directly to the Google Places API, which handles them as free-text queries.

#### Search Profiles (`search_profile.py`)

For complex multi-pass campaigns, searches can be defined in a **YAML or JSON profile file** and executed with a single command:

```bash
python search_algorithm_main.py --profile profiles/hearing_aid_leipzig.yaml
```

**Profile schema:**

```yaml
name: hearing_aid_analysis_leipzig      # Used in output paths
location: "Leipzig, Germany"            # Target city
output_formats: [csv, json]             # Output formats

searches:
  - label: "ENT Doctors (HNO-Praxen)"  # Human-readable pass name
    place_type: doctor                  # Optional: Google Places type filter
    keywords:                           # Optional: keywords (each gets its own full scan)
      - "HNO"
      - "Ohrenarzt"
      - "HNO-Arzt"
    tags: [core, ent, referral_source]  # Optional: metadata tags for provenance
```

**Execution model (Option A — maximum coverage):** Each keyword within a pass gets its own full tile scan of the city. This maximizes recall at the cost of higher API usage. Results from all passes are merged and deduplicated post-hoc.

**Dataclasses:**

| Class | Module | Purpose |
|-------|--------|---------|
| `SearchPass` | `search_profile.py` | Single pass: `label`, `place_type`, `keywords`, `tags` |
| `SearchProfile` | `search_profile.py` | Full campaign: `name`, `location`, `searches`, `output_formats` |

`load_profile()` reads the file, validates all `place_type` values against `SUPPORTED_PLACE_TYPES`, and returns a `SearchProfile` instance.

#### Profile Mode: Cross-Pass Deduplication with Provenance

When running in profile mode, the CLI executes all passes sequentially, then merges results with **provenance-aware deduplication**. Instead of simply keeping the first occurrence of each `place_id`, the merge step aggregates metadata about which passes and keywords found each place.

**Three provenance columns are injected into the combined output:**

| Column | Aggregation | Example |
|--------|-------------|---------|
| `_search_label` | Unique labels, `;`-separated | `ENT Doctors (HNO-Praxen); Hospitals` |
| `_matched_keywords` | Unique keywords, `;`-separated | `HNO; Ohrenarzt` |
| `_search_tags` | Unique tags, `,`-separated | `core, ent, hospital, referral_source` |

**How it works:**

1. During execution, each pass records `(timestamp, label, keyword, tags)` in a `pass_metadata` list
2. After all passes complete, for each output format:
   - Chunk files are located using `SearchResult.timestamp` to attribute them to their source pass
   - Each chunk DataFrame gets `_search_label`, `_matched_keywords`, `_search_tags` columns injected
   - All tagged DataFrames are concatenated
   - A `groupby("place_id")` aggregation joins unique provenance values while keeping `first` for all data columns
3. The combined output is written to `output/combined/{profile_name}/{timestamp}/results.{fmt}`

**Example:** A location found by both the "HNO" and "Ohrenarzt" keywords in the ENT pass, AND by the hospital pass:

```
place_id: ChIJ_abc123
name: Universitätsklinikum Leipzig
_search_label: ENT Doctors (HNO-Praxen); Hospitals
_matched_keywords: HNO; Ohrenarzt
_search_tags: core, ent, hospital, manual_review, referral_source
```

This enables the end-user to sort and filter locations by category in a spreadsheet, and to identify high-relevance nodes (places that appear across multiple search passes) on a map.

### The Service Layer (`search_service.py`)

`RestaurantSearchService` wraps the search algorithm and manages the full job lifecycle:

1. **`execute_search(job)`** — Marks job as RUNNING, builds the orchestrator, runs the search, then:
   - Combines raw chunks into a single cleaned file per format via `_combine_and_clean()`
   - Marks job as COMPLETED with output paths
   - Saves performance metrics to `search_metrics`
   - Upserts a `cached_searches` row for future cache hits
   - On failure: marks job as FAILED with error message

2. **`_combine_and_clean()`** — Uses `LocalStorageBackend.combine_chunks()` which:
   - Reads all CSV chunks matching a prefix
   - Concatenates and deduplicates by `place_id`
   - Runs `RestaurantTransformer.transform()` with "standard" format
   - Writes a single cleaned output file

### Data Transformation (`transformer.py`)

`RestaurantTransformer` converts raw Google Places API responses into clean, flat structures:

**Extraction steps:**
- `geometry` → `latitude`, `longitude`
- `opening_hours` → `is_open_now`
- `photos[]` → `photo_reference`, `photo_count`
- `plus_code` → `plus_code_compound`, `plus_code_global`
- `types[]` → `types_primary`, `cuisine_tags`

**Derived fields:**
- `price_level` → `price_category` (Free / Inexpensive / Moderate / Expensive / Very Expensive)
- `business_status` + `permanently_closed` → `is_active` boolean
- `international_phone_number` → `phone` (E.164 format)
- `place_id` → `google_maps_url` (verification link)
- `place_id` → `verno_id` (deterministic: `vno_` + SHA-256 first 12 chars)

**Output presets:**

| Preset | Columns | Use Case |
|--------|---------|----------|
| `minimal` | verno_id, name, phone, formatted_address, lat/lng, address, rating, user_ratings_total | Quick overview |
| `standard` | Minimal + price_level, price_category, types_primary, cuisine_tags, is_active, google_maps_url | Default delivery format |
| `full` | Standard + google_place_id, business_status, plus_codes, photo_reference, photo_count | Complete dataset |

### Boundary Service (`boundary_service.py`)

Fetches real administrative boundary polygons from OpenStreetMap to ensure searches stay within city limits.

**3-tier cache strategy:**

| Level | Storage | Latency | TTL |
|-------|---------|---------|-----|
| **L1** | In-memory dict | ~0ms | Process lifetime |
| **L2** | `city_boundaries` table | ~5ms | 180 days |
| **L3** | Nominatim API | ~1-3s | N/A (persisted to L2) |

**Key features:**
- Rate-limited to 1 request/sec (Nominatim's requirement)
- Returns full GeoJSON polygon geometry
- Uses `shapely` for precise point-in-polygon checks (falls back to bounding-box check if shapely unavailable)
- `BoundaryAwareTileManager` generates tiles only within the polygon, eliminating ~20-40% of wasted API calls compared to a rectangular viewport

### Storage Service (`storage_service.py`)

Protocol-based design with two implementations:

**`LocalStorageBackend`** (development):
- Reads/writes to local filesystem under `dev/data/`
- `combine_chunks()` reads all CSV chunks, deduplicates, optionally applies transformer, writes single output file
- `generate_signed_url()` returns `file://` URIs

**`GCSStorageBackend`** (production):
- Multi-bucket support via categories (`restaurants`, `pharmacies`, `hotels`)
- Signed URL generation for secure, time-limited downloads
- Chunk combining with GCS blob operations
- Automatic multipart upload configuration (5MB chunks)

Both implement the same `StorageBackend` protocol, so switching between local and GCS requires no code changes in the service layer.

---

## 7. Pricing & Credits System

### Overview

Verno Intel uses a **credit-based pricing model** where cities are classified into tiers based on population, and each tier costs a certain number of credits.

### Tier Classification Logic

`CityPopulationService.classify_tier()` works as follows:

1. Fetch population from DB cache (or APIs if stale/missing)
2. Sort tiers by `min_population` descending
3. For each tier:
   - If city is a national capital AND tier has `includes_capitals = true` → match
   - If population falls within `[min_population, max_population)` → match
4. Fallback: lowest `min_population` tier (Standard)

### Population Data Sources

```
Request for "Berlin, Germany"
         │
         ▼
  city_populations table (DB cache, 30-day TTL)
         │
    miss or stale?
         │
    ┌────▼────┐
    │ RapidAPI │──── city-api4.p.rapidapi.com
    │ (primary)│
    └────┬────┘
         │
     returned None?
         │
    ┌────▼──────┐
    │ API Ninjas │──── api.api-ninjas.com/v1/city
    │ (fallback) │
    └────┬──────┘
         │
     returned None?
         │
    Return stale cache (better than nothing)
```

Both APIs normalize to the same dict shape:
```python
{
    "city_name": "Berlin",
    "country_code": "DE",
    "is_capital": True,
    "coordinates": {"latitude": 52.52, "longitude": 13.405},
    "population": 3645000,
    "state": "Berlin"
}
```

The `resolve_country_iso()` helper converts full country names ("Germany" → "DE") using a comprehensive mapping of ~200 countries.

### Credit Flow

**Purchasing credits:**
1. Browse bundles: `GET /pricing/bundles`
2. Create order: `POST /pricing/orders` with `order_type: "bundle"` + `credit_bundle_id`
3. Confirm payment: `POST /pricing/orders/{id}/confirm` → credits added to balance

**Using credits:**
1. `POST /searches/` with `{city, country}`
2. Server classifies city → determines credit cost
3. Checks `credit_balances.remaining_credits >= tier.credit_value`
4. Deducts credits, logs `CreditTransaction` with negative `credits_delta`
5. Creates search job (or returns cached result)

**Admin credit management:**
- `GET /admin/users/{id}/credits` — View balance + transaction history
- `POST /admin/users/{id}/credits` — Manual adjustment with required audit reason

### Price Quotes

`GET /pricing/quote?cities=Berlin,Leipzig,Munich&country=DE` returns an itemized breakdown:

```json
{
  "items": [
    {"city_name": "Berlin", "tier_name": "Capital/Mega", "price_usd": 99900, "credit_value": 3},
    {"city_name": "Leipzig", "tier_name": "Standard", "price_usd": 29900, "credit_value": 1},
    {"city_name": "Munich", "tier_name": "Major Metro", "price_usd": 59900, "credit_value": 2}
  ],
  "subtotal_usd": 189700,
  "volume_discount_percent": 0,
  "discount_usd": 0,
  "total_usd": 189700,
  "total_credits": 6
}
```

---

## 8. API Reference

All endpoints are mounted under `/api/v1`. Authentication is via `Authorization: Bearer <token>` unless noted otherwise.

### Login & Authentication

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/login/access-token` | None (email+password) | OAuth2 login. Returns JWT or 2FA temp token. Accepts `X-Device-Token` header. |
| `POST` | `/login/verify-2fa` | None (temp token in body) | Complete 2FA login. Returns real JWT + optional device token. |
| `POST` | `/login/test-token` | Bearer | Validate token, return current user. |
| `POST` | `/password-recovery/{email}` | None | Send password reset email. |
| `POST` | `/reset-password/` | None (token in body) | Reset password with email token. |
| `POST` | `/verify-email` | None | Verify email address with token. |
| `POST` | `/resend-verification` | None | Resend verification email. |

### Users

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/users/signup` | None | Public registration. Sends verification email if SMTP configured. |
| `GET` | `/users/me` | Bearer | Get current user profile. |
| `PATCH` | `/users/me` | Bearer | Update own profile (name, email). |
| `PATCH` | `/users/me/password` | Bearer | Change password. |
| `DELETE` | `/users/me` | Bearer | Delete own account (superusers cannot self-delete). |
| `GET` | `/users/` | Superuser | List all users with pagination. |
| `POST` | `/users/` | Superuser | Create user (admin). |
| `GET` | `/users/{user_id}` | Bearer | Get user by ID (own ID or superuser). |
| `PATCH` | `/users/{user_id}` | Superuser | Update any user. |
| `DELETE` | `/users/{user_id}` | Superuser | Delete any user. |

### Two-Factor Authentication

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/2fa/setup` | Bearer | Generate TOTP secret + QR URI. |
| `POST` | `/2fa/confirm` | Bearer | Activate 2FA with valid TOTP code. |
| `POST` | `/2fa/disable` | Bearer | Disable 2FA (requires password + TOTP code). |
| `GET` | `/2fa/trusted-devices` | Bearer | List active trusted devices. |
| `DELETE` | `/2fa/trusted-devices/{device_id}` | Bearer | Revoke specific trusted device. |
| `DELETE` | `/2fa/trusted-devices` | Bearer | Revoke all trusted devices. |

### Searches

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/searches/` | Bearer | Create search job. Validates input, classifies tier, deducts credits, checks cache, starts background job. |
| `GET` | `/searches/` | Bearer | List recent search jobs (newest first). |
| `GET` | `/searches/{job_id}` | Bearer | Poll job status. Returns progress, error, or download URL. |
| `GET` | `/searches/{job_id}/download?fmt=csv` | Bearer | Download cleaned dataset. Supports `csv`, `json`, `parquet`. |

**POST /searches/ request body:**
```json
{
  "city": "Berlin",
  "country": "Germany",
  "output_format": "csv",
  "recency": "auto",
  "order_id": null
}
```

**Key behaviors:**
- Input is validated: only letters, spaces, hyphens, apostrophes allowed. Title-cased for consistency.
- Duplicate search guard: rejects if a `pending` or `running` job exists for the same location.
- Cache hit: returns immediately with the cached result (credits still charged).
- `order_id` linkage: if provided, validates the order exists, belongs to the user, is paid, and matches the city.

### Pricing

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/pricing/tiers` | Session | List active pricing tiers. |
| `GET` | `/pricing/bundles` | Session | List active credit bundles. |
| `GET` | `/pricing/volume-discounts` | Session | List volume discount brackets. |
| `GET` | `/pricing/quote?cities=...&country=...` | Bearer | Get itemized price quote for multiple cities. |
| `POST` | `/pricing/orders` | Bearer | Create order (single_city or bundle). |
| `GET` | `/pricing/orders` | Bearer | List user's orders. |
| `GET` | `/pricing/orders/{order_id}` | Bearer | Get specific order. |
| `POST` | `/pricing/orders/{order_id}/confirm` | Bearer | Confirm payment → PAID. Bundles credit the balance. |
| `GET` | `/pricing/credits` | Bearer | Get credit balance. |
| `GET` | `/pricing/credits/transactions` | Bearer | List credit transaction history. |
| `POST` | `/pricing/credits/redeem` | Superuser | Manually redeem credits for a city. |

### Admin (Superuser Only)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/admin/dashboard` | System overview: user count, jobs by status, cache stats. |
| `GET` | `/admin/jobs` | List all jobs with optional `?status=` and `?location=` filters. |
| `PATCH` | `/admin/jobs/{job_id}/cancel` | Cancel a pending/running job. |
| `DELETE` | `/admin/jobs/{job_id}` | Hard-delete job + metrics. |
| `GET` | `/admin/cache` | List all cache entries with expiry status. |
| `DELETE` | `/admin/cache/{cache_id}` | Delete specific cache entry. |
| `DELETE` | `/admin/cache` | Purge all expired cache entries. |
| `GET` | `/admin/users/{user_id}/credits` | View user's balance + transaction history. |
| `POST` | `/admin/users/{user_id}/credits` | Adjust credits with audit reason. |

### Utility

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/utils/health-check/` | None | Returns `true`. |
| `POST` | `/utils/test-email/` | Superuser | Send test email to verify SMTP config. |
| `GET` | `/` | None | Root health check (returns version + timestamp). |

---

## 9. Configuration & Environment

### Pydantic Settings (`core/config.py`)

The main application configuration lives in `core/config.py` as a `pydantic_settings.BaseSettings` class. It reads from environment variables (and `.env` file) with validation and type coercion.

**Key settings groups:**

| Group | Variables | Description |
|-------|----------|-------------|
| **Project** | `PROJECT_NAME`, `API_V1_STR` (`/api/v1`), `ENVIRONMENT` | App identity and API prefix |
| **Security** | `SECRET_KEY`, `ACCESS_TOKEN_EXPIRE_MINUTES` (11520 = 8 days) | JWT signing key and token TTL |
| **Database** | `POSTGRES_SERVER`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Assembled into `SQLALCHEMY_DATABASE_URI` via `@computed_field` |
| **CORS** | `BACKEND_CORS_ORIGINS` | Comma-separated allowed origins, parsed to list |
| **SMTP** | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_TLS`, `EMAILS_FROM_EMAIL`, `EMAILS_FROM_NAME` | Email delivery. `emails_enabled` property checks if all required fields are set |
| **Superuser** | `FIRST_SUPERUSER`, `FIRST_SUPERUSER_PASSWORD` | Auto-created on startup via `init_db()` |
| **External APIs** | `GOOGLE_API_KEY`, `RAPID_API_KEY`, `RAPID_API_HOST`, `NINJA_API_KEY` | API keys for Places, population, and city data |
| **Frontend** | `DOMAIN`, `FRONTEND_HOST` | Used for email links (password reset, verification) |

### Service-Level Configuration (`services/services_config.py`)

A separate configuration layer using frozen dataclasses for the search pipeline:

```python
@dataclass(frozen=True)
class ProjectConfig:
    PROJECT_ROOT: str            # Auto-detected from file location
    GOOGLE_API_KEY: str          # From env
    GCS_CREDENTIALS_PATH: str    # Service account JSON path

@dataclass(frozen=True)
class StorageConfig:
    OUTPUT_PATH: str             # dev/data/output (local) or GCS path
    CHECKPOINT_PATH: str         # dev/checkpoints
    LOG_PATH: str                # dev/logs
    CACHE_EXPIRY_DAYS: int = 60  # How long cached searches remain valid

@dataclass(frozen=True)
class SearchAlgorithmConfig:
    INITIAL_STEP: float = 0.02   # Initial tile size (~2.2km)
    MIN_STEP: float = 0.005      # Minimum tile size (~550m)
    MAX_PAGES: int = 3           # Google's max pagination
    CHUNK_SIZE: int = 500        # Records per output chunk
    CHECKPOINT_INTERVAL: int = 50
```

These are instantiated as module-level singletons (`project_config`, `storage_config`) imported throughout the service layer.

### JSON Structured Logging

The `configure_logger()` function in `services_config.py` sets up structured JSON logging:

- `JsonFormatter` outputs each log line as a JSON object with `timestamp`, `level`, `message`, `logger`, and any `extra` fields
- `ContextAdapter` wraps loggers to inject `job_id` and `location` into every log entry for a search job
- Logs are written to both console (human-readable) and file (JSON lines) in `LOG_PATH`

### Required Environment Variables

Create a `.env` file at the project root with:

```env
# ── Core ──
PROJECT_NAME=VernoIntel
ENVIRONMENT=local
SECRET_KEY=<generate-with-openssl-rand-hex-32>
DOMAIN=localhost

# ── Database ──
POSTGRES_SERVER=localhost
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=<your-password>
POSTGRES_DB=verno_intel

# ── First Superuser ──
FIRST_SUPERUSER=admin@verno.io
FIRST_SUPERUSER_PASSWORD=<strong-password>

# ── CORS ──
BACKEND_CORS_ORIGINS=http://localhost:3000,http://localhost:8080

# ── External APIs ──
GOOGLE_API_KEY=<google-places-api-key>
RAPID_API_KEY=<rapidapi-key>
RAPID_API_HOST=city-api4.p.rapidapi.com
NINJA_API_KEY=<api-ninjas-key>

# ── SMTP (optional — emails disabled if unset) ──
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=<email>
SMTP_PASSWORD=<app-password>
SMTP_TLS=True
EMAILS_FROM_EMAIL=noreply@verno.io
EMAILS_FROM_NAME=VernoIntel

# ── Frontend (for email links) ──
FRONTEND_HOST=http://localhost:3000
```

---

## 10. Deployment & Infrastructure

### Local Development

**Prerequisites:** Python 3.10+, Docker, Docker Compose

```bash
# 1. Start PostgreSQL + Adminer + Caddy
docker compose up -d

# 2. Install Python dependencies (uses uv)
cd backend
uv sync

# 3. Run database migrations
cd app
alembic upgrade head

# 4. Seed pricing data
python scripts/seed_pricing.py

# 5. Start the backend
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

**Docker Compose services:**

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| `db` | `postgres:13` | 5432 | PostgreSQL database |
| `adminer` | `adminer` | 8080 | Database admin UI |
| `caddy` | `caddy:2` | 80/443 | Reverse proxy (`Caddyfile`: `:80 → backend:8000`) |
| `backend` | Custom (commented out) | 8000 | FastAPI application |
| `prestart` | Custom (commented out) | N/A | Runs migrations + pre-start checks |

> **Note:** The `backend` and `prestart` services are currently commented out in `docker-compose.yml`. During development, the backend is run directly with `uvicorn`. The commented configuration shows the production-ready setup.

### Docker Build

The backend `Dockerfile` uses a multi-stage approach with `uv` for fast dependency management:

```dockerfile
FROM python:3.10
WORKDIR /app/
COPY --from=ghcr.io/astral-sh/uv:0.5.11 /uv /uvx /bin/
ENV PYTHONPATH=/app/app

# Dependencies layer (cached)
RUN uv sync --frozen --no-install-project

# Application code
COPY ./app /app/app
RUN uv sync

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

### Terraform / GCP Infrastructure

The `terraform/` directory provisions GCP resources:

**Active resources:**

| Resource | Name | Purpose |
|----------|------|---------|
| **GCS Buckets** | `morsel-intel-restaurants-bucket`, `morsel-intel-pharmacies-bucket`, `morsel-intel-hotels-bucket` | Data lake storage per category. Each bucket contains `logs/`, `checkpoints/`, `data/{csv,json,parquet}/` folders |
| **BigQuery Dataset** | `job_cache` | Job result caching (planned) |
| **Cloud Tasks Queue** | `cloud-tasks-queue-test` | Async job dispatch (scaffolded, not yet wired in) |

**Planned (commented out):**
- **Cloud Run Service** — Container hosting for the backend
- **Secret Manager** — API key storage
- **Compute Engine VM** — Alternative hosting option

**GCP configuration:**
- Project: `geoingestapp`
- Region: `europe-west3` (Frankfurt)
- Storage class: `STANDARD`
- Bucket versioning: enabled
- Two service accounts: one for GCS, one for Cloud Tasks

### Pre-Start Script (`scripts/prestart.sh`)

Runs before the app starts in production:

1. `python backend_pre_start.py` — Waits for DB to be reachable
2. `alembic upgrade head` — Applies any pending migrations
3. `python initial_data.py` — Seeds the first superuser

---

## 11. Testing

### Test Infrastructure

Tests use **pytest** with the following structure:

```
backend/tests/
├── conftest.py              # Shared fixtures (DB session, test client, auth headers)
├── api/
│   └── routes/
│       └── test_*.py        # API route integration tests
├── crud/
│   └── test_*.py            # CRUD operation tests
└── scripts/
    └── test_*.py            # Utility script tests

tests/                       # Root-level tests (search algorithm, geocoding, logging)
├── test_checkpoint.py       # Checkpoint save/load roundtrip
├── test_geocode.py          # Geocoding integration tests
├── test_logger.py           # JSON logger format tests
├── test_logviewer.py        # Log viewer utility tests
├── test_places_api.py       # Places API client tests
├── test_pricing_service.py  # Population + tier classification tests
├── test_storage_service.py  # Storage backend tests
└── test_transformer.py      # Data transformation tests
```

### Running Tests

```bash
# Run all tests
cd backend
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test file
pytest tests/api/routes/test_searches.py

# Run root-level tests
cd ..
pytest tests/
```

### Key Test Fixtures (`conftest.py`)

- **`db`** — Creates a test database session with transaction rollback
- **`client`** — FastAPI `TestClient` with dependency overrides
- **`superuser_token_headers`** — Auth headers for superuser tests
- **`normal_user_token_headers`** — Auth headers for regular user tests

---

## 12. Current Status & Future Work

### What's Working (Production-Ready)

- **Authentication system** — Full login flow with TOTP 2FA, trusted devices, password reset, email verification
- **User management** — CRUD with role-based access, signup, profile management
- **Search algorithm** — Adaptive density-based spatial search with boundary awareness, checkpointing, and resume. Supports configurable place types, keyword-based search, and multi-pass YAML/JSON profiles with provenance-aware deduplication.
- **Data transformation** — Full pipeline from raw Google Places data to clean, flat CSV/JSON/Parquet
- **Pricing system** — Tier classification, credit bundles, order management, volume discounts
- **Admin panel** — Dashboard, job/cache management, credit adjustments
- **Storage abstraction** — Protocol-based design with local and GCS backends
- **Boundary service** — 3-tier cache for OSM administrative polygons
- **Database** — Full schema with 9 Alembic migrations
- **Structured logging** — JSON-formatted request and search operation logs
- **Docker + Terraform** — Infrastructure scaffolding for GCP deployment

### Known Gaps & TODOs

| Area | Gap | Priority |
|------|-----|----------|
| **Payment integration** | Order confirmation is manual (`POST /confirm`). No Stripe/PayPal integration yet. | High |
| **GCS signed URL downloads** | The download endpoint serves local `file://` URIs. GCS signed URL path is scaffolded but commented out. | High |
| **Cloud Tasks** | Background jobs use FastAPI `BackgroundTasks`. Cloud Tasks queue is provisioned in Terraform but not wired into the backend. | Medium |
| **Cloud Run deployment** | Terraform resource is commented out. Docker image builds but isn't deployed. | Medium |
| **Frontend** | No frontend exists. API is consumed via Swagger UI or direct HTTP. | Medium |
| **Rate limiting** | No API rate limiting on endpoints. Should add before public launch. | Medium |
| **Webhook notifications** | `webhooks.py` is scaffolded but empty. Should notify users when long-running jobs complete. | Low |
| **Sentry integration** | `SENTRY_DSN` env var is referenced in docker-compose but not integrated in code. | Low |
| **BigQuery caching** | Dataset provisioned in Terraform but no BigQuery integration in the backend. | Low |
| **Multi-category search** | The CLI now supports any Google Places type and keyword-based search via `--place-type`, `--keyword`, and `--profile`. GCS bucket categories (`restaurants`, `pharmacies`, `hotels`) still need wiring for non-restaurant types in the web API path. | Partial |
| **`update_search` CRUD** | Commented out in `crud.py`. Job updates go through the service layer instead. | Debt |
| **Email verification flow** | Code exists but requires SMTP configuration. No testing without real SMTP. | Debt |

### Architecture Debt

1. **Two ORM patterns** — Some tables use SQLModel, others use raw SQLAlchemy `DeclarativeBase`. This works but complicates imports and query patterns (`session.exec()` vs `session.execute()`). Consider migrating everything to SQLModel.

2. **Inline background tasks** — The `_run_search_job` function creates a new DB engine per invocation (background tasks don't share the request's session). This works but is inefficient. Cloud Tasks or Celery would be more robust.

3. **No pagination on admin endpoints** — Some admin list endpoints default to `limit=50` but don't return total counts, making pagination UX difficult.

4. **Legacy code** — The `legacy/` directory contains the original prototype. It's not imported anywhere but adds clutter to the repo.

### Suggested Launch Sequence

1. **Integrate Stripe** for payment processing on order confirmation
2. **Wire up GCS signed URLs** in the download endpoint
3. **Deploy to Cloud Run** using the existing Dockerfile + Terraform
4. **Add rate limiting** (e.g., `slowapi`) to protect against abuse
5. **Build a minimal frontend** for the search + download flow
6. **Set up Sentry** for error tracking in production
7. **Replace BackgroundTasks** with Cloud Tasks for reliable async job processing

---

## Appendix A: Running the Search Algorithm Standalone

The search algorithm can be run independently from the CLI, supporting single searches, keyword-filtered searches, and multi-pass profile campaigns.

### CLI Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `location` | *(required unless `--profile`)* | City or region to search (e.g. `"Leipzig, Germany"`) |
| `--place-type TYPE` | `restaurant` | Google Places type filter. Use `""` for keyword-only searches. |
| `--keyword KW` | `None` | Free-text keyword filter (e.g. `"HNO"`, `"Hörakustiker"`) |
| `--profile PATH` | `None` | Path to a YAML/JSON search profile for multi-pass campaigns |
| `--api-key KEY` | `$GOOGLE_API_KEY` | Google Places API key (falls back to env var) |
| `--output DIR` | `dev/data/output` | Output directory for chunk and combined files |
| `--checkpoint DIR` | `dev/checkpoints` | Checkpoint directory for crash recovery |
| `--log-dir DIR` | `dev/logs` | Log directory for structured JSON logs |
| `--job-id JOB_ID` | *(auto-generated)* | Resume a previous search by its job ID |
| `--max-requests N` | `None` | Cap total API requests (for testing) |
| `--formats` | `[csv]` | Output formats: `csv`, `json`, `parquet` |
| `-v, --verbose` | `false` | Enable verbose console output |

### Usage Examples

```bash
cd backend/app

# Default: search for restaurants in Berlin
python -m services.search_algorithm_main "Berlin, Germany"

# Search for pharmacies in Leipzig
python -m services.search_algorithm_main "Leipzig, Germany" --place-type pharmacy

# Keyword-filtered: find ENT doctors (HNO-Praxen)
python -m services.search_algorithm_main "Leipzig, Germany" \
  --place-type doctor --keyword "HNO"

# Keyword-only: hearing aid retailers (no dedicated Google type)
python -m services.search_algorithm_main "Leipzig, Germany" \
  --keyword "Hörakustiker" --place-type ""

# Multi-pass campaign from a YAML profile
python -m services.search_algorithm_main \
  --profile profiles/hearing_aid_leipzig.yaml

# Resume an interrupted search
python -m services.search_algorithm_main "Berlin, Germany" \
  --job-id <previous-job-id>

# Cap API requests for testing
python -m services.search_algorithm_main "Berlin, Germany" \
  --max-requests 50 --formats csv json --verbose
```

### Output Locations

| Path | Contents |
|------|----------|
| `output/{fmt}/{location_slug}/{timestamp}/chunk_*.{fmt}` | Raw chunks from each search pass |
| `output/combined/{profile_name}/{timestamp}/results.{fmt}` | Merged + deduplicated output (profile mode only) |
| `output/cleaned/{location_slug}/{timestamp}/restaurants.{fmt}` | Transformed output (web API path only) |
| `logs/{location_slug}_{job_id}.log` | Structured JSON log for the search run |
| `checkpoints/{location_slug}_{job_id}.ckpt` | Pickle checkpoint for crash recovery |

This is useful for:
- Testing the algorithm without starting the full API server
- One-off data collection runs for any place type or keyword
- Multi-pass competitive analysis campaigns via YAML profiles
- Debugging with verbose output
- Capping API requests with `--max-requests` during development

---

## Appendix B: Glossary

| Term | Definition |
|------|-----------|
| **Tile** | A geographic square defined by `(lat, lng, size)`. The search grid is composed of tiles. |
| **Deep dive** | The process of subdividing a high-density tile into 4 smaller tiles and re-searching. |
| **High-density area** | A tile where the Google Places API returned its maximum (60 results / 3 pages), suggesting more results exist in that area. |
| **Checkpoint** | A serialized snapshot of the search state (pending tiles, seen place IDs, etc.) saved to disk for crash recovery. |
| **Verno ID** | A deterministic, platform-specific ID (`vno_` + first 12 chars of SHA-256 of Google `place_id`). Stable across re-searches. |
| **Credit** | The internal currency for search purchases. 1 credit = 1 Standard city search. |
| **Tier** | A pricing classification based on city population: Standard (1 credit), Major Metro (2), Capital/Mega (3). |
| **Location key** | A normalized, lowercase, underscore-separated version of a city name used as a cache key. |
| **Output format** | The file format for search results: CSV, JSON (JSON Lines), or Parquet (Snappy compression). |
| **Place type** | A predefined category from Google's Places API taxonomy (e.g. `doctor`, `pharmacy`, `hospital`). Validated against `SUPPORTED_PLACE_TYPES` before API calls. |
| **Keyword** | A free-text search term passed to the Google Places API `keyword` parameter (e.g. `"HNO"`, `"Hörakustiker"`). Not validated — sent directly to the API. |
| **Search profile** | A YAML or JSON file defining a multi-pass search campaign with labels, types, keywords, tags, and output formats. |
| **Search pass** | A single entry in a profile's `searches` list. Each pass can specify a `place_type`, a list of `keywords`, and metadata `tags`. |
| **Provenance** | Metadata tracking which search pass(es) and keyword(s) found a given place. Preserved as `_search_label`, `_matched_keywords`, and `_search_tags` columns in the combined profile output. |

---

*This document was last updated May 2026. For the latest version, regenerate from source or check `docs/TECHNICAL_DOCUMENTATION.md` in the repository.*
