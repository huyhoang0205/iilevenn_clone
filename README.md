# 🎙️ iilevenn

[![pnpm](https://img.shields.io/badge/pnpm-11.0.9-F69220?logo=pnpm&logoColor=white)](https://pnpm.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-16.2-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![Fastify](https://img.shields.io/badge/Fastify-5.8-000000?logo=fastify&logoColor=white)](https://fastify.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

> **AI-powered voice platform** — generate lifelike speech, manage custom voices, and build audio experiences with a modern microservices architecture.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🔐 **Authentication** | User registration, login, JWT access/refresh tokens, and profile management |
| 🔑 **API Keys** | Create and revoke API keys for programmatic access |
| 🗣️ **Text-to-Speech** | Async TTS jobs with real-time status polling and audio playback (WAV / MP3) |
| 🎤 **Voice Management** | Create, update, and delete custom voices (premade, cloned, custom categories) |
| 📚 **Voice Library** | Browse public community voices |
| 🎧 **Voice Samples** | Upload audio samples to support voice cloning workflows |
| ⚡ **Job Queue** | Background processing via RabbitMQ with durable job persistence |
| ☁️ **Object Storage** | Audio files stored in MinIO (S3-compatible) with presigned URLs |
| 🧠 **Kokoro TTS Engine** | High-quality speech synthesis powered by the Kokoro model (Python / FastAPI) |
| 🌐 **API Gateway** | Traefik reverse proxy routing `/api/*` to backend services |

---

## 🛠️ Tech Stack

### Frontend
- **Next.js 16** · **React 19** · **TypeScript**
- **Tailwind CSS 4** · **shadcn/ui** · **Radix UI**
- **Framer Motion** · **WaveSurfer.js** · **Lucide Icons**

### Backend Services
- **Fastify 5** — Auth, Voice, and Worker microservices
- **Drizzle ORM** — Type-safe PostgreSQL access (`@iilevenn/db`)
- **Zod** — Request validation
- **Argon2** — Password hashing
- **amqplib** — RabbitMQ integration

### Infrastructure
| Component | Technology |
|-----------|------------|
| Database | PostgreSQL 17 |
| Cache | Redis 7 |
| Message Queue | RabbitMQ 3.13 |
| Object Storage | MinIO |
| API Gateway | Traefik v3.2 |
| TTS Service | Python · FastAPI · Kokoro |

### Tooling
- **pnpm** workspaces (monorepo)
- **Docker Compose** for local infrastructure
- **Drizzle Kit** for migrations and Studio

---

## 📋 Prerequisites

Before you begin, make sure you have the following installed:

- 🟢 **Node.js** ≥ 20
- 📦 **pnpm** 11.x (`corepack enable && corepack prepare pnpm@11.0.9 --activate`)
- 🐳 **Docker** & **Docker Compose**
- 🐍 **Python 3.11+** *(optional — only if running the TTS service outside Docker)*

---

## 🚀 Installation

### 1️⃣ Clone the repository

```bash
git clone <repository-url>
cd iilevenn_clone
```

### 2️⃣ Install dependencies

```bash
pnpm install
```

### 3️⃣ Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` and adjust values as needed (database credentials, JWT secret, MinIO keys, service ports, etc.).

### 4️⃣ Start infrastructure (Docker)

```bash
pnpm infra
```

This starts **PostgreSQL**, **Redis**, **RabbitMQ**, **MinIO**, **TTS**, and **Traefik**.

> ⏳ The TTS container may take 1–2 minutes on first run while Kokoro models are downloaded.

Check service health:

```bash
pnpm infra:ps
```

### 5️⃣ Set up the database

```bash
# Build the shared DB package
pnpm --filter @iilevenn/db build

# Run migrations
pnpm db:migrate

# Seed premade voices (optional but recommended)
pnpm db:seed
```

### 6️⃣ Start application services

Open **separate terminals** (or use a process manager like `tmux`):

```bash
pnpm dev:auth      # Auth service  → http://localhost:3001
pnpm dev:voice     # Voice service → http://localhost:3002
pnpm dev:worker    # Worker service → http://localhost:3003
pnpm dev:web       # Web app       → http://localhost:3000
```

### 7️⃣ Open the app

| URL | Description |
|-----|-------------|
| 🖥️ [http://localhost:3000](http://localhost:3000) | Web application |
| 🔀 [http://localhost/api](http://localhost/api) | API gateway (Traefik) |
| 📊 [http://localhost:8080](http://localhost:8080) | Traefik dashboard |
| 🐰 [http://localhost:15672](http://localhost:15672) | RabbitMQ management UI |
| 📦 [http://localhost:9001](http://localhost:9001) | MinIO console |

Default RabbitMQ credentials: `iileven` / `iileven_dev`

---

## 📜 Available Scripts

| Script | Description |
|--------|-------------|
| `pnpm infra` | Start Docker infrastructure |
| `pnpm infra:down` | Stop Docker infrastructure |
| `pnpm infra:logs` | Tail infrastructure logs |
| `pnpm db:migrate` | Run database migrations |
| `pnpm db:seed` | Seed premade voices |
| `pnpm db:studio` | Open Drizzle Studio |
| `pnpm dev:web` | Start Next.js dev server |
| `pnpm dev:auth` | Start Auth service |
| `pnpm dev:voice` | Start Voice service |
| `pnpm dev:worker` | Start Worker service |
| `pnpm lint` | Lint all packages |
| `pnpm typecheck` | Type-check all packages |

---

## 📁 Project Structure

```
iilevenn/
├── 📱 apps/
│   └── web/                    # Next.js frontend (dashboard, TTS, voice UI)
│       └── src/
│           ├── app/            # App Router pages & layouts
│           ├── components/     # UI components (shadcn, TTS, voice)
│           ├── hooks/          # React hooks
│           └── lib/            # API client, auth helpers
│
├── 📦 packages/
│   └── db/                     # Shared Drizzle schema, migrations, seed
│       ├── drizzle/            # SQL migration files
│       └── src/schema/         # Table definitions (users, voices, jobs, …)
│
├── ⚙️ services/
│   ├── auth/                   # Authentication & API keys (port 3001)
│   ├── voice/                  # Voice CRUD, samples, library (port 3002)
│   ├── worker/                 # TTS job queue & processing (port 3003)
│   ├── tts/                    # Kokoro TTS engine — Python/FastAPI (port 8000)
│   └── gateway/                # Traefik static & dynamic routing config
│
├── 🐳 docker-compose.yaml      # Local infrastructure definition
├── 📄 .env.example             # Environment variable template
├── 📄 pnpm-workspace.yaml      # Monorepo workspace config
└── 📄 package.json             # Root scripts & tooling
```

### Service Responsibilities

| Service | Path | Role |
|---------|------|------|
| **Web** | `apps/web` | User-facing UI — login, dashboard, TTS studio, voice management |
| **Auth** | `services/auth` | Register, login, refresh tokens, `/me`, API key CRUD |
| **Voice** | `services/voice` | Voices, samples, public library |
| **Worker** | `services/worker` | TTS job submission, RabbitMQ consumer, MinIO uploads |
| **TTS** | `services/tts` | Speech synthesis via Kokoro (`/v1/synthesize`, `/v1/voices`) |
| **Gateway** | `services/gateway` | Routes `/api/auth`, `/api/voices`, `/api/tts` to services |
| **DB** | `packages/db` | Shared PostgreSQL schema used by all TypeScript services |

---

## 🔌 API Overview

All HTTP APIs are exposed through Traefik at `http://localhost/api`:

| Prefix | Service | Examples |
|--------|---------|----------|
| `/api/auth/*` | Auth | `POST /register`, `POST /login`, `GET /me` |
| `/api/api-keys/*` | Auth | `POST /`, `GET /`, `DELETE /:id` |
| `/api/voices/*` | Voice | `POST /`, `GET /`, `PUT /:id`, voice samples |
| `/api/library/*` | Voice | Public voice browsing |
| `/api/tts/*` | Worker | `POST /` (submit job), `GET /:jobId` (status) |

The TTS engine is called internally by the Worker service at `TTS_SERVICE_URL` (default `http://localhost:8000`).

---

## 🧪 Development Tips

- 🗄️ Use `pnpm db:studio` to inspect the database visually.
- 📋 View infrastructure logs with `pnpm infra:logs`.
- 🛑 Tear down containers with `pnpm infra:down` (volumes are preserved).
- 🔒 Change `JWT_SECRET` in production — the example value is for local dev only.

---

## 📄 License

Contact: Nguyễn Đình Huy Hoàng - [ndhhoang.02052002@gmail.com]
