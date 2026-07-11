# Secure Authentication System

A security-focused authentication platform built with Django. It is designed for hotspot/LAN environments and combines multi-factor authentication, device binding, facial verification, network checks, and tamper-evident login records.

## Table of Contents
- [Overview](#overview)
- [Key Capabilities](#key-capabilities)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [End-to-End User Flow](#end-to-end-user-flow)
- [Security and Cryptography Model](#security-and-cryptography-model)
- [Data Model](#data-model)
- [HTTP Routes](#http-routes)
- [Export and Reporting](#export-and-reporting)
- [Operational Notes](#operational-notes)
- [Troubleshooting](#troubleshooting)
- [Future Improvements](#future-improvements)

## Overview
Traditional authentication systems are vulnerable to credential theft and session hijacking. This project addresses that by requiring multiple proofs before a login is accepted:
- authenticated account
- approved network location (hotspot/subnet)
- registered user device key
- biometric face match
- cryptographic nonce signature
- integrity-preserving login record hashing

The project currently supports two operational user roles:
- `admin`: creates live authentication sessions and reviews/export login records
- `user`: registers device/face and submits login requests

## Key Capabilities
- Custom user model with role-based behavior (`user` / `admin`)
- Live authentication sessions with expiry windows
- Hotspot/subnet-restricted login
- Device registration with browser-generated ECDSA key pair
- Nonce signing and signature verification for login submission
- Face registration and verification using FaceNet embeddings
- Hash-chain based login integrity verification
- CSV and XLSX export for authentication reports

## System Architecture
High-level components:
1. **Django Web Layer** (`core/views.py`, templates)
2. **Service Layer** (`core/session_service.py`, `core/auth_service.py`, `core/user_service.py`)
3. **Cryptography Utilities** (`core/crypto_utils.py`)
4. **Network Enforcement Middleware** (`core/middleware.py`)
5. **Persistence Layer** (PostgreSQL via Django ORM models in `core/models.py`)
6. **Client Browser Layer** (Web Crypto + Camera capture in templates)

## Technology Stack
### Backend
- Python 3.x
- Django 5.2.x
- Django Extensions
- Django REST Framework (installed, not currently central to flow)

### Database
- PostgreSQL (`psycopg2-binary`)

### Security and Crypto
- `cryptography` library
- ECDSA P-256 (`SECP256R1`) for signatures
- AES-256-GCM for encrypted private-key storage
- SHA-256 for hashes/chaining/fingerprints

### Face Verification
- PyTorch
- `facenet-pytorch` (`MTCNN`, `InceptionResnetV1`)
- OpenCV
- NumPy
- Pillow

### Export
- CSV (Python stdlib)
- XLSX (`openpyxl`)

## Project Structure

```text
Authentication/
|-- requirements.txt
|-- steps.txt
|-- secure_auth/
|   |-- manage.py
|   |-- secure_auth/
|   |   |-- settings.py
|   |   |-- urls.py
|   |   |-- asgi.py
|   |   `-- wsgi.py
|   |-- core/
|   |   |-- models.py
|   |   |-- views.py
|   |   |-- middleware.py
|   |   |-- crypto_utils.py
|   |   |-- session_service.py
|   |   |-- auth_service.py
|   |   |-- user_service.py
|   |   |-- templates/
|   |   `-- migrations/
|   `-- embeddings/
`-- venv/
```

## Prerequisites
- Python 3.10+ recommended
- PostgreSQL instance
- Camera access on user devices
- Hotspot/LAN setup for local network operation
- OpenSSL-compatible certificate PEM for HTTPS local serving (recommended for camera/Web Crypto reliability)

## Installation and Setup

### 1. Clone repository
```bash
git clone <your-repo-url>
cd Authentication
```

### 2. Create and activate virtual environment
```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure environment variables
Create a `.env` file in `secure_auth/` (same level as `manage.py`) with values similar to:

```env
SECRET_KEY=your-django-secret-key
DEBUG=True

DB_NAME=auth_db
DB_USER=postgres
DB_PASSWORD=your-password
DB_HOST=localhost
DB_PORT=5432

# Base64-encoded 32-byte AES key
AES_MASTER_KEY=your-base64-encoded-32-byte-key
```

### 5. Run migrations
```bash
cd secure_auth
python manage.py migrate
```

### 6. Create superuser (admin)
```bash
python manage.py createsuperuser
```

## Configuration
Important settings are in `secure_auth/secure_auth/settings.py`:
- `AUTH_USER_MODEL = 'core.User'`
- PostgreSQL database config loaded from `.env`
- middleware includes `core.middleware.HotspotRestrictionMiddleware`
- timezone: `Asia/Kolkata`

## Running the Application
From `secure_auth/` directory:

### Standard local run
```bash
python manage.py runserver
```

### Hotspot/HTTPS run (as documented in project)
```bash
python manage.py runserver_plus 0.0.0.0:8000 --cert-file 192.168.137.1+2.pem
```

Then open:
- `https://192.168.137.1:8000` (example hotspot IP)

## End-to-End User Flow

### Admin flow
1. Login
2. Open Admin Dashboard
3. Start new authentication session (`app_code`)
4. Session is created with nonce, expiry, subnet, and signature
5. Monitor login records
6. Run integrity verification
7. Export authentication CSV/XLSX

### User flow
1. Login (primary credentials)
2. (First time) Register device (browser key pair generated)
3. (First time) Register face embedding
4. View active authentication sessions
5. Capture face for verification
6. If face passes, sign session nonce with private key
7. Submit login request
8. Receive success/error response

## Security and Cryptography Model

### 1. Authentication and authorization
- Django session auth (`authenticate`, `login`, `logout`)
- role-based controls for admin/user actions

### 2. Network enforcement
- Active session stores:
  - `gateway_ip`
  - `subnet_range`
- Middleware and login service validate user IP against session subnet

### 3. Device binding
- User browser creates ECDSA P-256 key pair
- Public key stored in DB (`Device.public_key`)
- Private key remains client-side (currently browser localStorage)

### 4. Nonce signature verification
- Session includes random `network_nonce`
- User signs nonce with device private key
- Server verifies signature using registered public key

### 5. At-rest protection
- Admin private key encrypted with AES-GCM (`private_key_encrypted`)
- AES key loaded from `AES_MASTER_KEY`

### 6. Integrity chain
- `record_hash = SHA256(user_id + session_id)`
- `chained_hash` links each login record to previous one
- `verify_session_integrity` recomputes and validates chain

### 7. Face verification
- Face detection: MTCNN
- Embedding generation: InceptionResnetV1
- Matching: cosine similarity against stored embedding (`> 0.7` threshold)

## Data Model
Main entities in `core/models.py`:

- `User`
  - custom auth model
  - fields include `email`, `role`, `public_key`, `private_key_encrypted`

- `AuthSession`
  - session metadata: `app_code`, `expiry`, `network_nonce`, `gateway_ip`, `subnet_range`, `session_signature`, `active`

- `Device`
  - user registered device key and fingerprint

- `UserProfile`
  - encrypted face embedding field (present in model)

- `LoginRecord`
  - login entries with `record_hash` and `chained_hash`

## HTTP Routes
Configured in `secure_auth/secure_auth/urls.py`.

### Authentication
- `GET/POST /` -> login
- `GET /logout/` -> logout

### Admin
- `GET /admin/dashboard/`
- `GET/POST /admin/start-session/`
- `GET /admin/verify/<uuid:session_id>/`
- `GET /admin/export-csv/<uuid:session_id>/`
- `GET /admin/export-xlsx/<uuid:session_id>/`

### User
- `GET /user/dashboard/`
- `GET/POST /user/register-device/`
- `POST /user/register-face/`
- `POST /user/face-verify/`
- `POST /user/submit/`

## Export and Reporting
Admin can export per-session login reports:
- CSV: user email, localized timestamp, client IP
- XLSX: same fields using `openpyxl`

## Operational Notes
- Project is intended for controlled networks (hotspot/LAN).
- Ensure camera permissions are granted in browser.
- Keep `AES_MASTER_KEY` secure and never commit `.env`.
- `embeddings/` directory stores face embedding `.npy` files by user UUID.

## Troubleshooting

### Login fails
- Verify user exists and password is correct.
- Confirm database connection settings in `.env`.

### Login submission returns network/hotspot error
- Confirm user device is connected to correct hotspot.
- Confirm server is accessed through hotspot IP.

### Face verification fails
- Ensure face was registered first.
- Improve lighting and camera framing.
- Confirm `embeddings/<user_id>.npy` exists.

### Signature verification fails
- Ensure device was registered before login submission.
- Do not clear browser storage between registration and submit.

### Export not working
- Check admin ownership of session.
- Ensure login records exist for selected session.

## Future Improvements
- Enforce MFA (TOTP utilities exist but are not integrated into login)
- Add stronger production hardening:
  - strict `ALLOWED_HOSTS`
  - secure cookie flags
  - HSTS/HTTPS redirects
- Add rate limiting and lockout policies
- Move user private-key storage from localStorage to more secure keystore approach
- Unify biometric storage strategy (DB-encrypted vs filesystem embeddings)
- Add automated tests for security-critical flows

---

If you are onboarding as a developer, start by reading these files in order:
1. `secure_auth/secure_auth/urls.py`
2. `secure_auth/core/views.py`
3. `secure_auth/core/auth_service.py`
4. `secure_auth/core/session_service.py`
5. `secure_auth/core/crypto_utils.py`
6. `secure_auth/core/models.py`
