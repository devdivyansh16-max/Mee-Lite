# MeetLite

**A lightweight meeting app with realtime chat, host controls, and automatic attendance reports.**

Built by **Divyansh Sharma** · Roll number **2501730385**

MeetLite lets a host create or schedule a meeting, share a short join code, and run a focused online room. Participants can join by code, see who is present, raise a hand, and chat in a persistent room. When someone leaves, MeetLite records the attendance interval and gives the host a clear report with total minutes per participant.

## Features

- Email/password registration and login with bcrypt password hashing
- Short-lived JWT access tokens and rotating, HttpOnly refresh-token cookies
- Host, participant, and platform-admin permissions
- Create instant or scheduled meetings with cryptographically generated join codes
- Live participant presence powered by Socket.IO
- MongoDB-backed meeting chat
- Raise hand, mute/camera state, and optional screen sharing
- Host tools: remove a participant and end the meeting
- Meeting history for hosted and joined meetings
- Attendance aggregation with join time, leave time, and total minutes
- CSV attendance export
- Admin dashboard for users and platform statistics
- Optional browser-to-browser WebRTC audio/video mesh
- Responsive, accessible interface with a dedicated dark meeting room

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, React Router, Fetch API, Context API, Socket.IO client |
| Backend | Express 5, Mongoose 8, Socket.IO, JSON Web Tokens, bcrypt |
| Database | MongoDB |
| Realtime | Socket.IO rooms and WebRTC signaling |
| Join codes | Node.js `crypto.randomBytes` |
| Tests | Node test runner, Supertest, mongodb-memory-server, Socket.IO client |

## Project structure

```text
meetlite/
├── client/                 # React + TypeScript application
│   ├── src/
│   │   ├── components/     # Shared UI and meeting controls
│   │   ├── context/        # Authentication and API state
│   │   ├── hooks/          # Realtime and WebRTC hooks
│   │   ├── pages/          # Auth, dashboard, room, attendance, admin
│   │   └── types/          # Shared API contracts
│   └── vite.config.ts
├── server/                 # Express API and Socket.IO service
│   ├── config/             # Environment and database configuration
│   ├── controllers/        # Request handlers
│   ├── middleware/         # Authentication, roles, errors, validation
│   ├── models/             # Mongoose schemas
│   ├── routes/             # REST route modules
│   ├── socket/             # Realtime meeting handlers
│   ├── tests/              # REST and Socket.IO integration tests
│   └── seed.js             # Repeatable demo data
├── docs/                   # Architecture, API, and submission notes
└── postman/                # Ready-to-import API collection
```

## Local setup

### Prerequisites

- Node.js 20 or newer
- npm 10 or newer
- MongoDB 7 or newer, locally or through a MongoDB-compatible cloud service

### 1. Install dependencies

From the `meetlite` directory:

```bash
npm install
```

### 2. Configure the server

```bash
cp server/.env.example server/.env
```

Set `MONGO_URI` to your MongoDB connection string. Generate strong JWT secrets before using the app outside local development.

### 3. Seed demo data

```bash
npm run seed
```

The seed is safe to run repeatedly. It creates three demonstration accounts and a populated meeting so every major feature can be evaluated quickly.

### 4. Start development servers

```bash
npm run dev
```

- Client: `http://127.0.0.1:5175`
- API and Socket.IO: `http://127.0.0.1:5002`

The Vite development server proxies API requests to the backend, keeping refresh cookies first-party during local development.

## Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Platform admin | `admin@meetlite.dev` | `Admin@123` |
| Meeting host | `divyansh@meetlite.dev` | `Divyansh@123` |
| Participant | `member@meetlite.dev` | `Member@123` |

These credentials are for local demonstration only. Change them before any public deployment.

## Commands

```bash
npm run dev        # Run client and server together
npm run seed       # Insert/update demo accounts and meetings
npm test           # Run backend REST and Socket.IO integration tests
npm run build      # Create the production client build
npm run audit      # Check dependencies for known vulnerabilities
```

The backend tests start an isolated in-memory MongoDB server, so they do not modify the database configured in `.env`.

### Run with Docker

With Docker Desktop installed, run:

```bash
docker compose up --build
```

Open `http://127.0.0.1:8080`. The compose stack includes MongoDB, the Express/Socket.IO API, and an Nginx-served production client with WebSocket proxying. Seed the demo data inside the running API container with:

```bash
docker compose exec api node seed.js
```

The compose secrets are development placeholders. Replace them before sharing the stack.

## Continuous integration

The included GitHub Actions workflow installs dependencies, runs the REST/Socket.IO test suite, builds the production client, and checks for high-severity dependency advisories.

## How attendance works

An attendance record is created when an authenticated user joins a meeting room and is closed when they leave, disconnect, are removed, or the host ends the meeting. A unique partial index prevents two active attendance records for the same user and meeting.

The attendance endpoint uses a MongoDB aggregation pipeline to join user profiles, calculate the elapsed interval, and round the result to minutes. Active participants are calculated up to the report request time.

## Security notes

- Passwords are hashed with bcrypt and are excluded from normal user queries.
- Access tokens expire after 15 minutes.
- Refresh tokens are random opaque values, stored only as SHA-256 hashes, and rotated on every refresh.
- Refresh cookies are HttpOnly, SameSite=Lax, and Secure in production.
- Authentication and role checks are enforced on both REST and Socket.IO events.
- Meeting membership is verified before chat, presence, attendance, or WebRTC signaling.
- Socket WebRTC payloads are relayed only between users in the same active room.
- CORS, request-size limits, and authentication rate limits are enabled.

## Optional WebRTC video

MeetLite includes browser-to-browser audio/video using `getUserMedia` and WebRTC peer connections. Socket.IO carries only signaling messages; media does not pass through the application server.

Camera and microphone access begin only after the user presses a media control. A restrictive network may require a TURN server for reliable connectivity; the project does not embed third-party TURN credentials.

## Deployment notes

For a full deployment, host the Express/Socket.IO process on a service that supports persistent WebSocket connections and provide a MongoDB database. Build the client as static files and serve them from the client host or from Express.

Required production environment variables are documented in `server/.env.example`. Set `CLIENT_ORIGIN` to the exact client origin, use strong JWT secrets, and keep `NODE_ENV=production` so secure cookies are enabled. A step-by-step checklist is available in `docs/DEPLOYMENT.md`.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [API reference](docs/API.md)
- [Deployment checklist](docs/DEPLOYMENT.md)
- [Submission checklist](docs/SUBMISSION_CHECKLIST.md)
- [LinkedIn showcase draft](docs/LINKEDIN_POST.md)
