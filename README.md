<h1 align="center">TalentIQ</h1>
<p align="center">
  <strong>A full-stack platform for running real-time technical interviews.</strong><br />
  Video interviews, collaborative code editing, live chat, and practice problems — all in one place.
</p>

<p align="center">
  <a href="https://talent-iq-two-eta.vercel.app/">Live Demo</a> ·
  <a href="https://github.com/deepsingh-co/TalentIQ/issues">Report a Bug</a> ·
  <a href="https://github.com/deepsingh-co/TalentIQ/pulls">Request a Feature</a>
</p>

![TalentIQ dashboard](frontend/public/screenshot-for-readme.png)

---

## 📖 Overview

**TalentIQ** lets interviewers host one-on-one technical interviews and lets candidates practice coding problems solo.
Each interview room combines a Monaco-powered code editor with a secure code-execution panel and a Stream video call with
real-time chat, so the whole interview happens on a single screen.

The app is split into a React single-page frontend and an Express REST API. MongoDB stores users and interview sessions,
Clerk handles authentication, Stream powers video and chat, Inngest runs background user-sync jobs, and
[Piston](https://github.com/engineer-man/piston) executes submitted code.

---

## ✨ Features

- **Authentication with Clerk** — sign up, sign in, and protected routes on both the client and the API.
- **Interview dashboard** — create rooms, browse active sessions, and review your recent interviews with live stats.
- **1-on-1 video interviews** — camera, microphone, screen sharing, and recording controls from the Stream Video SDK.
- **Real-time chat** — a per-session messaging channel built on Stream Chat, available alongside the call.
- **Monaco code editor** — syntax highlighting and language switching for JavaScript, Python, and Java.
- **Run code in the browser** — submissions are executed through the Piston API with output and errors shown inline.
- **Practice mode** — solve problems solo, compare output against expected results, and get confetti on success.
- **Auto-close sessions** — when the host ends a room, the video call and chat channel are deleted and participants are redirected.
- **Room locking** — a session accepts exactly two participants: the host and one candidate.
- **Background jobs with Inngest** — Clerk user creation and deletion are synced to MongoDB and Stream asynchronously.
- **TanStack Query caching** — fast data fetching, mutations, and toast-based error handling on the frontend.
- **Production-ready serving** — in production, the Express server serves the built Vite frontend from a single origin.

---

## 🧰 Tech Stack

| Layer          | Technology                                                                                   |
| -------------- | -------------------------------------------------------------------------------------------- |
| **Frontend**   | React 19, Vite 7, React Router 7, TanStack Query 5, Tailwind CSS 4, DaisyUI 5, Lucide Icons  |
| **Editor**     | Monaco Editor (`@monaco-editor/react`), `react-resizable-panels`                             |
| **Auth**       | Clerk (`@clerk/clerk-react`, `@clerk/express`)                                               |
| **Video/Chat** | Stream Video and Stream Chat SDKs                                                            |
| **Backend**    | Node.js, Express 5, Mongoose 8                                                               |
| **Database**   | MongoDB (Atlas or self-hosted)                                                               |
| **Jobs**       | Inngest                                                                                      |
| **Code runner**| Piston public API (`emkc.org`) — JavaScript 18, Python 3.10, Java 15                         |

---

## 🏗️ How It Works

```
┌──────────────────────┐        REST (JWT cookie)        ┌──────────────────────┐
│  React + Vite SPA    │ ──────────────────────────────► │   Express 5 API      │
│                      │                                 │                      │
│  Clerk  ─────────────┼── auth                          │  Clerk middleware    │
│  Stream Video/Chat ──┼── WebRTC / WebSocket            │  Mongoose  ──────────┼──► MongoDB
│  Piston API ─────────┼── code execution                │  Stream SDK          │
└──────────────────────┘                                 │  Inngest handler     │
                                                         └──────────┬───────────┘
                                                                    │
                                                         Clerk events ▼
                                                              ┌───────────┐
                                                              │  Inngest  │
                                                              └───────────┘
```

1. A user signs in with Clerk and is stored in MongoDB through the Inngest `clerk/user.created` job.
2. Creating a room saves a `Session` document, creates a Stream video call, and creates a matching chat channel.
3. The second user joins the room; the API adds them to the chat channel and marks the session full.
4. Both participants write and run code, and talk over video/chat in the same split-screen view.
5. Ending the session deletes the Stream call and channel and marks the session `completed`.

---

## 📁 Project Structure

```
TalentIQ/
├── backend/
│   ├── src/
│   │   ├── controllers/      # Session and chat request handlers
│   │   ├── lib/              # Env validation, MongoDB, Stream, Inngest clients
│   │   ├── middleware/       # Clerk-protected route middleware
│   │   ├── models/           # Mongoose User and Session schemas
│   │   ├── routes/           # /api/sessions and /api/chat routes
│   │   └── server.js         # Express app entry point
│   └── .env.example
├── frontend/
│   ├── public/               # Static assets and the README screenshot
│   ├── src/
│   │   ├── api/              # Axios API wrappers
│   │   ├── components/       # Dashboard, editor, video, and layout UI
│   │   ├── data/             # Problem bank and language configuration
│   │   ├── hooks/            # TanStack Query and Stream client hooks
│   │   ├── lib/              # Axios instance, Piston runner, Stream client
│   │   └── pages/            # Home, dashboard, problems, and session pages
│   └── .env.example
├── package.json              # Root build/start scripts for deployment
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js 22+** (frontend requires 20.9+, backend and root scripts target 22)
- **npm**
- A **MongoDB** database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))
- Free accounts/keys for:
  - [Clerk](https://clerk.com/) — authentication
  - [Stream](https://getstream.io/) — video and chat
  - [Inngest](https://www.inngest.com/) — background jobs

### 1. Clone the repository

```bash
git clone https://github.com/deepsingh-co/TalentIQ.git
cd TalentIQ
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Create `backend/.env` from `backend/.env.example` and fill in the values:

```env
PORT=3000
NODE_ENV=development

DB_URL=your_mongodb_connection_url

INNGEST_EVENT_KEY=your_inngest_event_key
INNGEST_SIGNING_KEY=your_inngest_signing_key

STREAM_API_KEY=your_stream_api_key
STREAM_API_SECRET=your_stream_api_secret

CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

CLIENT_URL=http://localhost:5173
```

Start the API with hot reload:

```bash
npm run dev
```

The server listens on `http://localhost:3000` by default. Health check: `GET /health`.

### 3. Configure the frontend

In a second terminal:

```bash
cd frontend
npm install
```

Create `frontend/.env` from `frontend/.env.example` and add:

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_API_URL=http://localhost:3000/api
VITE_STREAM_API_KEY=your_stream_api_key
```

Start the Vite dev server:

```bash
npm run dev
```

Open `http://localhost:5173`.

> **Note:** Use the same Clerk publishable key in both `.env` files, and make sure the Stream API key belongs to the
> same Stream project as the secret. In development, `NODE_ENV=development` and `CLIENT_URL=http://localhost:5173`.

### 4. Set up Clerk and Inngest

- In the Clerk dashboard, enable the sign-in methods you want and copy the publishable/secret keys.
- Connect your Clerk `user.created` and `user.deleted` webhooks to Inngest so the background sync functions run.
- With the Inngest dev server (`npx inngest-cli@latest dev`) or the Inngest dashboard, register the app at
  `http://localhost:3000/api/inngest`.

---

## 🔌 API Reference

All `/api/sessions` and `/api/chat` endpoints require a valid Clerk session (cookies + `protectRoute` middleware).

| Method | Endpoint                    | Description                                         |
| ------ | --------------------------- | --------------------------------------------------- |
| GET    | `/health`                   | API health check (public)                           |
| POST   | `/api/sessions`             | Create an interview session (host only)             |
| GET    | `/api/sessions/active`      | List up to 20 active sessions                       |
| GET    | `/api/sessions/my-recent`   | List the current user's completed sessions          |
| GET    | `/api/sessions/:id`         | Get one session with host and participant populated |
| POST   | `/api/sessions/:id/join`    | Join a session (blocked if full or completed)       |
| POST   | `/api/sessions/:id/end`     | End a session (host only)                           |
| GET    | `/api/chat/token`           | Issue a Stream chat token for the current user      |
| POST   | `/api/inngest`              | Inngest function handler (background jobs)          |

**Session lifecycle:** `active` → `completed`. Only the host can end a session, and only one participant can join.

**Status codes:** `400` for invalid state (e.g. completed/full session), `401`/`404` for unauthenticated or unknown users,
`403` when a non-host tries to end a session, `409` when a session is already full.

---

## 🧪 Supported Languages & Problems

Code execution is handled client-side through the public Piston API:

| Language   | Version  | File extension |
| ---------- | -------- | -------------- |
| JavaScript | 18.15.0  | `.js`          |
| Python     | 3.10.0   | `.py`          |
| Java       | 15.0.2   | `.java`        |

Practice problems currently included:

- Two Sum
- Reverse String
- Valid Palindrome
- Maximum Subarray
- Container With Most Water

Each problem ships with a description, examples, constraints, and starter code in all three languages.

---

## 📦 Production Build

From the repository root:

```bash
npm run build   # installs backend deps, installs frontend deps, builds frontend
NODE_ENV=production npm start
```

When `NODE_ENV=production`, Express serves `frontend/dist` and falls back to `index.html` for client-side routes, so the
frontend and API run from one server. Set `CLIENT_URL` to the deployed frontend origin, and configure all secrets in
your hosting provider's environment variables.

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -m "Add your feature"`.
4. Push the branch: `git push origin feature/your-feature`.
5. Open a pull request.

Please keep changes focused, follow the existing code style, and never commit `.env` files or API secrets.

---

## 📄 License

This project is licensed under the **ISC License**.

<p align="center">Built with React, Express, MongoDB, Clerk, Stream, Inngest, and Piston.</p>
