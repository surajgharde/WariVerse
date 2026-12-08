# WariVerse

A multilingual AI assistant for pilgrims walking the **Pandharpur Wari** — the
annual ~250 km palkhi procession from Alandi and Dehu to Pandharpur, walked by
roughly two million people.

It answers questions in **Marathi, Hindi and English** about darshan timings,
live crowd levels, drinking water, toilets, medical posts, annachhatras,
walking routes and lost family members — and it can raise an emergency SOS to
the control room. The same assistant is reachable three ways, so a pilgrim with
a feature phone and no data gets the tools an app user gets:

| Channel | How it is reached |
| --- | --- |
| Chat | Expo app, text or voice, with interactive widget cards |
| In-app IVR | A keypad menu inside the app, spoken replies, no telephony provider |
| Phone IVR | Dialling the helpline — Twilio webhooks into the same orchestrator |

---

## What it does

**Conversational assistant.** One GPT-4o turn loads the recent transcript,
calls whichever of eight tools the question needs (crowd, forecast, routes,
facilities, temple info, lost & found, SOS, human escalation), then answers in
the pilgrim's language with structured cards beneath the reply. With no API key
or on a provider failure, a keyword router runs the same tools and returns the
same card shapes, so the app behaves identically minus the phrasing.

**Live crowd density** for six monitored zones (`gate-1`, `gate-2`, `gate-3`,
`temple-main`, `bhima-ghat`, `main-road`), each a 0–100 percentage of capacity
bucketed `LOW` / `MODERATE` / `HIGH` / `VERY_HIGH`, plus a 12-hour forecast
whose recommendation names the first hour crowds ease rather than the quietest
hour of the night.

**Route guidance** over three surveyed corridors instead of free-routing, so
guidance never sends someone across a barricade. Congested zones are avoided
when an alternative exists, and the least-bad corridor is returned when none
is clear.

**Facilities nearby** — medical, water, toilet, rest, food, accommodation —
nearest first, with distances and availability rendered as strings the app
prints verbatim.

**Lost & found** reports keyed by a human-readable reference id
(`WF-2026-00124`) drawn from a Postgres sequence, published to the control-room
dashboard after the row commits.

**Emergency SOS**, unauthenticated by design, with a human always in the loop:
the model can only create an emergency as `PENDING`, and an explicit
confirmation moves it to `ACTIVATED`.

**Phone + OTP auth** on normalised `+91` numbers, 30-day HS256 tokens, three
codes per number per hour. Chat and SOS need no account — safety information is
never gated behind a login.

**Community seva** endpoints for volunteer-run services and facilities, with
locking so two volunteers cannot claim the same slot.

---

## Repository layout

```
WariVerse/
├── Backend/                  FastAPI service — the whole product API
│   ├── app/
│   │   ├── routers/          conversation, crowd, facilities, routes, temple,
│   │   │                     lost_found, sos, auth, admin, voice, ivr, community
│   │   ├── services/         llm_orchestrator, crowd, route, facility, sos,
│   │   │                     stt, tts, ivr_state, palkhi, session
│   │   ├── models/           SQLAlchemy tables + Pydantic v2 schemas
│   │   └── data/             reference dataset, temple content, i18n strings
│   ├── alembic/              7 migrations
│   ├── tests/                470 tests, no Postgres or Redis required
│   ├── docker-compose.yml    nginx → api → postgres + redis + crowd simulator
│   └── README.md             full API reference and design notes
│
└── Frontend/                 pnpm workspace
    ├── artifacts/
    │   ├── wariverse/        the Expo app — chat, map, help, settings, IVR dialer
    │   ├── api-server/       Express scaffold from the workspace template
    │   └── mockup-sandbox/   Vite + shadcn/ui sandbox for design exploration
    ├── lib/                  api-spec (Orval), api-zod, api-client-react, db (Drizzle)
    └── README.md             app features and screen map
```

The product is `Backend/` plus `Frontend/artifacts/wariverse/`. The other two
artifacts and the `lib/` packages come from the workspace template and are not
on the request path.

---

## Architecture

```mermaid
flowchart LR
    App["Expo app<br/>chat · map · IVR dialer"] --> Nginx
    Phone["Phone call<br/>(Twilio)"] --> Nginx
    Nginx["nginx :80"] --> API["FastAPI :8000<br/>4 uvicorn workers"]
    API --> Orch["LLM orchestrator<br/>gpt-4o + 8 tools"]
    API --> PG[("PostgreSQL")]
    API --> Redis[("Redis")]
    Orch --> Providers["Deepgram · Whisper<br/>ElevenLabs · Google TTS"]
    Sim["crowd simulator<br/>1 replica"] --> PG
    Sim --> Redis
```

Three ideas run through the whole service:

**Degrade, never disappear.** Startup does not abort when Postgres or Redis is
unreachable; the API keeps serving safety information from cache or the bundled
reference dataset, and `/health/ready` reports the real per-dependency state.
Crowd reads are layered Redis → latest reading → time-of-day curve. The one
deliberate exception is filing a lost & found report, which returns 503 rather
than accepting something it cannot store.

**Safety wording is not generated.** SOS prompts, crowd warnings and helpline
numbers come from `app/data/i18n.py`. The model only phrases facts the tools
returned, and the prompt forbids inventing timings, distances or numbers.

**Rate limits fail in the direction that costs least.** The OTP limiter fails
*closed* — failing open would turn it into an SMS-bombing tool. The
conversation limiter fails *open*, because refusing a question about a medical
post over a cache blip is the worse outcome.

---

## Quick start

### Backend — Docker (API, Postgres, Redis, nginx, simulator)

```bash
cd Backend
cp .env.example .env          # JWT_SECRET and ADMIN_API_KEY are required
docker compose up --build
```

The api container runs migrations and an idempotent seed before serving.
Interactive docs: <http://localhost:8000/docs>. Compose refuses to start
without `JWT_SECRET` rather than booting with a default that signs real tokens.

### Backend — local

Python 3.12+.

```bash
cd Backend
python -m venv .venv && .venv\Scripts\activate    # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

alembic upgrade head
python -m scripts.seed
uvicorn app.main:app --reload
```

### Frontend

Node 18+ (the workspace targets 24) and pnpm — npm and yarn are blocked by a
preinstall guard.

```bash
cd Frontend
pnpm install
pnpm --filter @workspace/wariverse run dev     # Metro on http://localhost:8081
```

### Pointing the app at the backend

```
# Frontend/artifacts/wariverse/.env.local
EXPO_PUBLIC_API_URL=http://localhost:8000
```

On a physical device `localhost` is the phone, so use your machine's LAN IP.
Left unset, the client derives the host from Metro. `services/api.ts` is the
real client; `services/mockApi.ts` stays as the offline fallback so a pilgrim
with no signal still gets a usable reply instead of an error.

**Casing is converted in the app, not the API.** The backend is snake_case
throughout and `api.ts` runs one recursive `camelizeKeys` over every response.
Pydantic aliases only rename declared model fields, and widget `data` is an
untyped dict — a client-side transform is the only thing that covers `zone_id`,
`route_coordinates`, `updated_at` and the rest.

---

## API at a glance

Base prefix `/api`, snake_case JSON, one error envelope, `x-request-id` on
every response. Every endpoint accepts `?language=`.

| Group | Endpoints |
| --- | --- |
| Health | `GET /health`, `GET /health/ready` |
| Conversation | `POST /api/conversation/message`, `POST /api/conversation/sos/confirm` |
| Crowd | `GET /api/crowd/all`, `/{zone_id}`, `/{zone_id}/forecast` |
| Facilities | `GET /api/facilities/nearby` |
| Routes | `GET /api/routes/guidance` |
| Temple | `GET /api/temple/info` |
| Lost & found | `POST /api/lost-found`, `GET /api/lost-found/{reference_id}` |
| SOS | `POST /api/sos/trigger`, `/{sos_id}/resolve`, `/{sos_id}/update-status` |
| Auth | `POST /api/auth/otp/send`, `/otp/verify`, `GET /api/auth/me`, `POST /api/auth/profile/update` |
| Voice | `POST /api/voice/transcribe`, `POST /api/voice/speak` |
| In-app IVR | `POST /api/ivr/session/start`, `/dtmf`, `/voice` |
| Phone IVR | `POST /api/ivr/voice/answer`, `/language`, `/transcribe`, `/dtmf`, `/status` |
| Community | `/api/community/services/*`, `/api/community-facilities/*` |
| Admin | `POST /api/admin/crowd/{zone_id}`, `PUT /api/admin/temple/info`, `GET /api/admin/sos/active` |

Admin routes need `X-API-Key` and fail closed when `ADMIN_API_KEY` is unset.
Twilio webhooks are signature-checked and return 503 rather than opening up
when `TWILIO_AUTH_TOKEN` is missing — digit 9 on that menu dispatches
responders.

Full reference, request and response shapes, and the reasoning behind each
decision: **[`Backend/README.md`](Backend/README.md)**.

---

## Configuration

Everything comes from environment variables; `Backend/.env.example` lists all
of them with defaults. Required: `DATABASE_URL`, `REDIS_URL`,
`OPENAI_API_KEY`, `JWT_SECRET`. Optional provider keys switch features on
rather than off — without `DEEPGRAM_API_KEY` speech-to-text falls back to
Whisper; without any TTS key the IVR returns its prompt as text and the app
speaks it on-device.

| Provider | Used for | Falls back to |
| --- | --- | --- |
| OpenAI | orchestration (gpt-4o), Whisper STT, IVR audio (`tts-1`) | keyword router; text-only prompts |
| Deepgram | primary speech-to-text (Nova-2) | Whisper |
| ElevenLabs | English and Hindi text-to-speech | — |
| Google Cloud TTS | Marathi (`mr-IN-Wavenet-A`) | — |
| Twilio / Fast2SMS | OTP SMS, phone IVR | `SMS_PROVIDER=console` |

Marathi goes to Google rather than ElevenLabs on purpose — ElevenLabs
mispronounces it badly enough that a pilgrim would hear their own language
mangled.

---

## Tests

```bash
cd Backend && pytest
```

470 tests across 25 modules. They run **without** Postgres or Redis on purpose:
the suite exercises the degraded path that has to hold when a dependency blips
mid-Wari. The IVR state machine is pure (`(state, key) → (next state, action)`,
no I/O), so the entire menu tree is navigable in tests without a database, a
model or an audio provider.

Frontend typechecking:

```bash
cd Frontend && pnpm run typecheck
```

---

## Before a live Wari

Known gaps, each documented in detail in `Backend/README.md`:

- **The reference dataset is approximate.** Zones, facilities, waypoints and
  temple timings in `app/data/` were compiled from public sources. Replace them
  with the surveyed dataset from the Solapur district administration and the
  Mandir Samiti's published schedule — pilgrims navigate on these numbers.
- **The crowd feed is simulated.** `crowd_simulator.py` samples a hardcoded
  daily curve; it is not a trained model. Wire the CCTV/drone ingestion to
  write `crowd_density_readings` and set `CROWD_SIMULATOR_ENABLED=false`.
- **OTP codes are stored in plaintext.** Read access to `otp_codes` is enough
  to log in as any pilgrim with a code in flight. `_hash_otp()` is already
  implemented in `app/routers/auth.py`; it needs the column widened and the
  comparison switched to digests.
- **The voice endpoints are not rate limited.** Both spend money per call on
  third-party APIs and are open to anyone who can reach them.
- **The app ships one hard-coded session id.** Every *anonymous* install shares
  `"wariverse-session"`, so transcripts interleave. Authenticated callers are
  scoped by user id and are unaffected. The fix belongs in the client: generate
  a random id once per install and persist it.
- **TLS is scaffolded but commented out** in `Backend/nginx/nginx.conf` — nginx
  refuses to start without certificate files, which would take the stack down
  on a first `compose up`. Drop certs in `nginx/certs/` and uncomment.

---

## Further reading

- [`Backend/README.md`](Backend/README.md) — API reference, data model, auth,
  voice pipeline, IVR, orchestrator, design notes
- [`Frontend/README.md`](Frontend/README.md) — app features, screens, getting started
- [`Frontend/artifacts/wariverse/README.md`](Frontend/artifacts/wariverse/README.md) — app package detail
