<p align="center">
  <img src="./docs/banner.png" width="100%" alt="automatizacion — Real-time IoT template: PLC → MQTT → Socket.IO → React" />
</p>

<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.es.md">Español</a>
</p>

A starter template for real-time automation projects. PLCs and sensors publish readings over MQTT, the backend relays them over Socket.IO, and an authenticated React dashboard displays them live.

It includes full authentication (sign-up, email confirmation, password recovery, profile), device management through an API, a Docker-based development environment and a dockerized production stack that runs on the client's local network over plain HTTP or with HTTPS (own certificate or Let's Encrypt).

---

## In production

A water-extraction analytics dashboard from a production project built on this template (client data anonymized).

<p align="center">
  <img src="./docs/screenshot-1.png" width="100%" alt="Extraction analysis view: quick period filters and KPI cards" />
</p>

<p align="center">
  <img src="./docs/screenshot-2.png" width="100%" alt="Daily volume chart, weekday breakdown and extraction log" />
</p>

---

## Stack

| Layer       | Technology                                                                         |
| ----------- | ---------------------------------------------------------------------------------- |
| Broker      | Mosquitto 2.1 (MQTT)                                                               |
| Backend     | Node.js 24 · TypeScript 6 · Express 5 · Socket.IO 4 · Mongoose 9 · Nodemailer      |
| Frontend    | React 19 · Vite 8 · TypeScript 6 · Tailwind CSS 4 · shadcn/ui · TanStack Query     |
| Database    | MongoDB 8                                                                          |
| Security    | JWT · bcrypt · helmet · express-rate-limit · environment variable validation (zod) |
| Quality     | ESLint · Prettier · Vitest                                                         |
| Production  | Docker Compose · Nginx (reverse proxy; HTTP, own HTTPS or Let's Encrypt) · certbot |

---

## Architecture

```
PLC / sensors
     │  MQTT publish (flat JSON, one topic per device)
     ▼
Mosquitto ──────────────────────────────────────────────┐
     │  mqtt://                                          │
     ▼                                                   │
Backend (Node.js)                                        │
 ├── Express REST  /api/auth, /api/devices, /api/health  │
 ├── MQTT service  subscribes to the topics in the Device collection
 └── Socket.IO     emits `device-reading` to the `device-{id}` room
     │  ws://  (JWT in the handshake)
     ▼
Frontend (React)
 ├── AppLayout (sidebar) + SocketProvider (authenticated connection)
 └── DashboardView: one card per device with its `fields`
```

**Data flow**

1. Each device is registered in MongoDB (`Device` collection) with its `topic` and the `fields` to display.
2. On startup (and whenever a device is created, edited or deleted) the backend subscribes to those topics.
3. When a message arrives, the backend normalizes it and emits `device-reading` to the `device-{id}` room.
4. The dashboard requests the device list, joins their rooms (`join-device`) and renders each reading. When it joins, it immediately receives the last known reading.

### MQTT payload format

Flat JSON published to the device's exact topic:

```json
{ "timestamp": "2026-01-01T12:00:00Z", "temperatura": 25.4, "presion": 1.2, "en_marcha": true }
```

- `timestamp` is optional; if missing, the time the message arrived is used.
- The remaining keys must match the device's `fields[].key`. Numbers, strings, booleans and `null` are accepted; nested values are ignored.

### Devices

```json
{
  "id": "demo-001",
  "name": "Dispositivo de ejemplo",
  "topic": "planta/demo-001",
  "fields": [
    { "key": "temperatura", "label": "Temperatura", "unit": "°C" },
    { "key": "presion", "label": "Presión", "unit": "bar" }
  ]
}
```

- `id` is the device identifier (e.g. its serial number) and cannot be changed.
- `topic` must be unique and contain no wildcards (`+`, `#`).
- `label` is optional (if missing, `key` is shown).

There is no admin screen: devices are managed through the API (requires `Authorization: Bearer <token>`) or with the seed script.

| Method | Route              | Description                              |
| ------ | ------------------ | ---------------------------------------- |
| GET    | `/api/devices`     | Lists devices                            |
| GET    | `/api/devices/:id` | Gets one device                          |
| POST   | `/api/devices`     | Creates one (`id`, `name`, `topic`, `fields`) |
| PUT    | `/api/devices/:id` | Updates one (`name`, `topic`, `fields`)  |
| DELETE | `/api/devices/:id` | Deletes one                              |

The seed (`npm run seed`) creates or updates the devices defined in `backend/src/scripts/seed.ts`; replace the example with your project's devices.

Changes made through the API are applied to the MQTT subscriptions immediately. Changes made from another process (the seed or direct edits in MongoDB) are picked up by the backend in under 30 seconds, without restarting it.

### Socket.IO events

| Direction        | Event             | Data                                                                                              |
| ---------------- | ----------------- | ------------------------------------------------------------------------------------------------- |
| client → server  | `join-device`     | `deviceId`, ack `{ ok: true }` or `{ ok: false, error }`                                          |
| client → server  | `leave-device`    | `deviceId`                                                                                        |
| client → server  | `get-mqtt-status` | ack `{ connected }`                                                                               |
| server → client  | `device-reading`  | `{ deviceId, timestamp, receivedAt, values }` (the initial reading on join also includes `ageMs`) |
| server → client  | `mqtt-status`     | `{ connected }`: the backend's connection to the broker, on connect and on every change           |

`receivedAt` is the server time when the reading was received (`timestamp` may come from the PLC, whose clock may drift). The dashboard shows the server and broker status, and marks each device as **En línea** (online), **Sin datos** (no data — more than `VITE_DEVICE_TIMEOUT` seconds without readings, 60 by default) or **Esperando datos** (waiting for data). `/api/health` includes `mqtt: "connected" | "disconnected"`.

Any authenticated user can see any device; the only check is that the device exists.

### Authentication API

All routes live under `/api/auth`. **Auth** marks routes that require a token; **Limit** marks routes with rate limiting (20 requests per 15 minutes per IP).

| Method | Route                     | Auth | Limit | Description                                    |
| ------ | ------------------------- | :--: | :---: | ---------------------------------------------- |
| POST   | `/create-account`         |      |   ✓   | Sign-up; emails a confirmation code            |
| POST   | `/confirm-account`        |      |   ✓   | Confirms the account with the 6-digit code     |
| POST   | `/request-code`           |      |   ✓   | Resends the confirmation code                  |
| POST   | `/login`                  |      |   ✓   | Returns the JWT (plain text)                   |
| POST   | `/forgot-password`        |      |   ✓   | Emails a password reset code                   |
| POST   | `/validate-token`         |      |   ✓   | Validates the reset code                       |
| POST   | `/update-password/:token` |      |   ✓   | Sets the new password using the code           |
| GET    | `/user`                   |  ✓   |       | Current user                                   |
| PUT    | `/profile`                |  ✓   |       | Updates name and email                         |
| POST   | `/update-password`        |  ✓   |       | Changes the password (asks for the current one) |
| POST   | `/check-password`         |  ✓   |   ✓   | Verifies the current password                  |

Confirmation and recovery codes expire after 10 minutes (MongoDB TTL index). Business errors: `{ error }`; validation errors: `{ errors: [{ msg, ... }] }`.

---

## Project structure

```
.
├── backend/
│   ├── src/
│   │   ├── config/        env.ts (variable validation) · db · cors · mailer
│   │   ├── controllers/   AuthController · DeviceController
│   │   ├── emails/        email templates
│   │   ├── middleware/    auth (JWT) · socketAuth · rateLimit · validation · errorHandler
│   │   ├── models/        User · Token · Device
│   │   ├── routes/        authRoutes · deviceRoutes
│   │   ├── services/      mqtt/ (subscriptions and parsing) · websocket/ (Socket.IO and rooms)
│   │   ├── scripts/       seed.ts
│   │   ├── server.ts      creates the Express app (without opening the port, for tests)
│   │   └── index.ts       startup: MongoDB, HTTP, Socket.IO, MQTT and graceful shutdown
│   ├── tests/             Vitest + supertest
│   └── Dockerfile
├── frontend/
│   ├── public/            favicon · theme-init.js (theme applied before first paint)
│   └── src/
│       ├── api/           AuthAPI · DeviceAPI · errors
│       ├── components/    AppSidebar · AppLogo · NavUser · PageHeader · auth/ (form pieces) · devices/ · loading/ · ui/ (shadcn)
│       ├── context/       SocketContext · SocketProvider
│       ├── hooks/         useAuth · useDeviceReadings · useLogout · useTheme
│       ├── layouts/       AppLayout (sidebar) · AuthLayout
│       ├── lib/           axios · socket · config · utils
│       ├── views/         DashboardView · ProfileView · auth/
│       └── router.tsx     lazy-loaded routes
├── docker/
│   ├── nginx/             web image Dockerfile, templates and snippets
│   ├── certbot/           issue/renewal script
│   ├── mosquitto/         dev/prod configs, acl.example, auth/ and certs/ (not versioned)
│   └── mongo/             application user creation
├── docker-compose.yml       development infrastructure
├── docker-compose.prod.yml  production stack
└── package.json             scripts that orchestrate both projects
```

---

## Development

### Requirements

- Node.js 24 or later
- Docker Desktop (or Docker Engine + Compose) for MongoDB, Mosquitto and Mailpit

### Getting started

```bash
npm run install:all
```

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

In `backend/.env`, change `JWT_SECRET` to a random string of at least 32 characters. The remaining defaults already point to the Docker services.

```bash
npm run infra:up
```

> If MongoDB is already installed on your machine (for example as a Windows service), port 27017 will be taken and the `mongo` container won't start. You can use your local MongoDB (the default `DATABASE_URL` already points to `localhost:27017`) and start only the rest with `docker compose up -d mosquitto mailpit`, or stop the local service.

```bash
npm run seed
```

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:3000 (health check at `/api/health`)
- Mailpit (inbox for development emails): http://localhost:8025

When you sign up, the confirmation code arrives in Mailpit.

### Send a test reading

With the seed's example device, publish a message from the Mosquitto container:

```bash
docker compose exec mosquitto mosquitto_pub -t planta/demo-001 -m '{"temperatura": 24.8, "presion": 1.1, "flujo": 12.5, "en_marcha": true}'
```

### Scripts (from the root)

| Script                | What it does                                                         |
| --------------------- | -------------------------------------------------------------------- |
| `npm run install:all` | Installs root, backend and frontend dependencies                     |
| `npm run dev`         | Backend (`tsx watch`) and frontend (Vite) in parallel                |
| `npm run build`       | Builds backend and frontend                                          |
| `npm run lint`        | ESLint in both projects                                              |
| `npm run typecheck`   | Type checking in both projects                                       |
| `npm test`            | Tests (Vitest) in both projects                                      |
| `npm run format`      | Formats everything with Prettier (`format:check` only verifies)      |
| `npm run seed`        | Creates/updates the seed devices                                     |
| `npm run infra:up`    | Starts MongoDB, Mosquitto and Mailpit (`infra:down` stops them)      |
| `npm run prod:up`     | Builds and starts the production stack (`prod:down`, `prod:logs`)    |

Each project also has its own scripts (`npm run <script> --prefix backend`). To run a single test file: `npx vitest run tests/mqtt.test.ts` inside `backend/` (or the equivalent path in `frontend/`).

### Development environment variables

`backend/.env` (validated on startup; if any is missing or invalid, the server reports which one and stops):

| Variable                                                                  | Description                                                      |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `NODE_ENV`                                                                | `development` · `production` · `test`                            |
| `PORT`                                                                    | HTTP port (3000)                                                 |
| `FRONTEND_URL`                                                            | Origin allowed by CORS and base URL for the links in emails      |
| `TRUST_PROXY`                                                             | Proxies in front of the backend (0 in development, 1 behind Nginx) |
| `DATABASE_URL`                                                            | MongoDB URI                                                      |
| `JWT_SECRET`                                                              | Secret used to sign JWTs (min. 32 characters)                    |
| `JWT_EXPIRES_IN`                                                          | Token lifetime (`1d`, `12h`...)                                  |
| `MQTT_URL`                                                                | `mqtt://`, `mqtts://`, `ws://` or `wss://`                       |
| `MQTT_USER` / `MQTT_PASSWORD`                                             | Broker credentials (empty in development)                        |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_SECURE` / `SMTP_USER` / `SMTP_PASSWORD` | SMTP server                                                      |
| `MAIL_FROM`                                                               | Email sender                                                     |

`frontend/.env.local` (embedded in the build):

| Variable               | Description                                                                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `VITE_APP_NAME`        | Name shown on the login page, the sidebar and the tab title                                                                         |
| `VITE_APP_DESCRIPTION` | Description under the name on the login page (defaults to "Monitoreo en tiempo real")                                               |
| `VITE_APP_LOGO`        | Path to the client's logo inside `frontend/public` (e.g. `/logo.svg`); empty = generic icon                                         |
| `VITE_BRAND_COLOR`     | Brand color (any CSS color); empty = blue. Hex values go in quotes (`"#185fa5"`): without them the `#` is read as a comment         |
| `VITE_FOOTER_TEXT`     | Login footer; `{year}` is replaced with the current year; empty = no footer                                                         |
| `VITE_API_URL`         | API URL, including `/api`                                                                                                           |
| `VITE_WS_URL`          | Socket.IO URL; empty = same origin as the frontend                                                                                  |

---

## Adapting the template to a new project

1. Customize the branding in `frontend/.env.local` (and its equivalent without `VITE_` in `.env.production`): name (`VITE_APP_NAME`), description, color (`VITE_BRAND_COLOR="#185fa5"`, with quotes) and login footer. For the logo, copy the file into `frontend/public/` (for example `logo.svg`) and set its path in `VITE_APP_LOGO=/logo.svg`. The logo is shown on a white background on the login page and in the sidebar; SVG or PNG with a transparent background work best. Also change the backend's `MAIL_FROM` sender. The fonts (Inter for text and Plus Jakarta Sans for headings) ship with the app; to change them, install another `@fontsource-variable` package, import it in `main.tsx` and edit `--font-sans`/`--font-heading` in `index.css`.
2. Define your devices in `backend/src/scripts/seed.ts` or through the API, and have the PLCs publish using the payload format described above.
3. Add views in `frontend/src/views/`, their route in `router.tsx` and their entry in the matching group of `NAV_GROUPS` in `components/AppSidebar.tsx`. Start each view with `<PageHeader icon={...} title="..." description="..." />`. While it downloads, the view shows `ViewSkeleton`; for API data, create a skeleton shaped like the content (like `DeviceCardSkeleton`).
4. Add shadcn/ui components with `npx shadcn add <component>` inside `frontend/` (they land in `components/ui/`).
5. For new backend resources, follow the model → controller → routes pattern (with `express-validator` + `handleInputErrors`) and mount them in `server.ts`.
6. If the project needs per-device permissions, the check goes in the `join-device` handler in `services/websocket/index.ts` and in `deviceRoutes.ts`.

---

## Production

Everything runs in Docker: Nginx serves the frontend and proxies `/api` and `/socket.io` to the backend. MongoDB and the backend are not exposed outside the server. Mosquitto exposes 1883 (local network, no TLS) and 8883 (TLS); both require a username and password.

### Web access modes (`TLS_MODE`)

| Mode          | When to use it                                                              | What it does                                                                                                                       |
| ------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `none`        | The client's local network (LAN), without certificates. **This is the default.** | HTTP only on port 80. No HSTS or certbot.                                                                                     |
| `custom`      | LAN with its own certificates (e.g. from the client's corporate CA)         | HTTPS with `docker/nginx/certs/server.crt` and `server.key`; HTTP redirects to HTTPS.                                              |
| `letsencrypt` | Server reachable from the internet with a public domain                     | HTTPS with Let's Encrypt (certbot service). Starts on HTTP, obtains the certificate and switches to HTTPS on its own; automatic renewal. |

In every mode the app works with any IP or hostname used to reach the server (`http://192.168.1.50`, `http://servidor-planta`...). `PUBLIC_URL` only sets the URL shown in emails.

With `none`, the login password and the token travel unencrypted over the local network, and browsers show "Not secure" on the login form. This is common on isolated plant networks; if the client's policy requires encryption, use `custom`.

### 1. Server requirements

- Linux with Docker Engine and the Compose plugin.
- Open firewall ports: 80 (and 443 with `custom` or `letsencrypt`) for the web, 1883 towards the plant network and 8883 if there are PLCs outside it.
- `letsencrypt` only: a public domain with a DNS A/AAAA record pointing to the server and port 80 reachable from the internet.

### 2. Variables

```bash
cp .env.production.example .env.production
chmod 600 .env.production
```

Fill in the values: `TLS_MODE`, `PUBLIC_URL` and the secrets. Use random passwords without URL special characters (`openssl rand -hex 24`), because the MongoDB ones are inserted into the connection URI. With `letsencrypt`, uncomment `COMPOSE_PROFILES=letsencrypt` and set `DOMAIN` and `CERTBOT_EMAIL`.

### 3. Web certificate (`TLS_MODE=custom` only)

Place the certificate (full chain) and its key in `docker/nginx/certs/` with these names:

```bash
cp ruta/al/certificado.crt docker/nginx/certs/server.crt
cp ruta/a/la/clave.key docker/nginx/certs/server.key
chmod 600 docker/nginx/certs/server.key
```

The certificate must include the IP or hostname used to reach the server (SAN field), and the users' machines must trust the CA that signed it. If the files are missing, the `web` container won't start and its log says so. When replacing them, restart Nginx with `docker compose -f docker-compose.prod.yml --env-file .env.production restart web`.

### 4. Mosquitto: users, permissions and certificates

Users (one for the backend, which must match `MQTT_USER`/`MQTT_PASSWORD`, and one per PLC). The first one, with `-c`, creates the file:

```bash
docker run --rm -it -v "$PWD/docker/mosquitto/auth:/mosquitto/auth" eclipse-mosquitto:2.1-alpine mosquitto_passwd -c /mosquitto/auth/passwd backend
```

```bash
docker run --rm -it -v "$PWD/docker/mosquitto/auth:/mosquitto/auth" eclipse-mosquitto:2.1-alpine mosquitto_passwd /mosquitto/auth/passwd plc-demo-001
```

Per-topic permissions: copy and edit the example.

```bash
cp docker/mosquitto/acl.example docker/mosquitto/auth/acl
```

Own TLS certificates for port 8883: place `server.crt` (full chain) and `server.key` in `docker/mosquitto/certs/`. If the PLCs verify the server, they must trust the CA that signed that certificate. Mosquitto requires them even if you don't use port 8883.

The container runs as the image's `1883` user, so those files must be readable by it:

```bash
sudo chown -R 1883:1883 docker/mosquitto/auth docker/mosquitto/certs
```

```bash
sudo chmod 600 docker/mosquitto/auth/* docker/mosquitto/certs/server.key
```

### 5. Start

```bash
npm run prod:up
```

(equivalent to `docker compose -f docker-compose.prod.yml --env-file .env.production up -d --build`; Node is not needed on the server if you use the Docker command directly).

With `letsencrypt`, on first start Nginx serves HTTP only, certbot obtains the certificate through the HTTP-01 challenge and in under a minute Nginx switches to HTTPS on its own. Renewals are automatic (certbot checks every 12 h and Nginx reloads every 6 h). To test without using up Let's Encrypt's issuance limit, use `CERTBOT_STAGING=true` and, when done, delete the `automatizacion_letsencrypt` volume before switching back to `false`. The certbot service accepts Let's Encrypt's terms of service when issuing.

Create the devices in production:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.production exec backend node dist/scripts/seed.js
```

### Built-in security measures

- **Network:** only 80/443 and 1883/8883 are published. MongoDB sits on an internal network with no internet access; the backend is only reachable through Nginx.
- **Containers:** read-only file system, `cap_drop: ALL` (only strictly necessary capabilities are added back), `no-new-privileges`, non-root user in backend and Mosquitto, pinned image versions, health checks, memory limits and log rotation.
- **Nginx:** strict CSP (`script-src 'self'`), `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, no version in headers, rate limiting on `/api` and a maximum body size. With HTTPS, also TLS 1.2/1.3 and HSTS (the HSTS header is never sent over HTTP).
- **Backend:** helmet, CORS that only accepts the same origin (frontend served by Nginx) or `FRONTEND_URL`, rate limiting on authentication, validation of every input, environment variables validated on startup, bcrypt passwords, internal errors without details to the client, and graceful shutdown.
- **MongoDB:** authentication required; the backend uses a user with permissions on its own database only (root is used only for initialization).
- **Mosquitto:** no anonymous access, hashed passwords, per-user/topic ACL and TLS on the external port.
- **Secrets:** `.env.production`, Mosquitto users and certificates, and Nginx certificates are in `.gitignore` and outside the image build context.
