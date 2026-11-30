# CodeClash 1v1 — Real-Time Coding Battle & AI Debate Arena

> A dual-engine competitive learning platform combining **1v1 Real-Time Coding Battles** (C++17 & Java 17) with an **AI & Live Debate Arena**, powered by **Socket.IO**, **Docker sandboxing**, **TensorFlow.js webcam proctoring**, **Google Gemini 2.0 Flash**, and a **DeBERTa-v3 NLP evaluation pipeline**.

**🌐 Live App:** [https://onev1-code-war-5.onrender.com/](https://onev1-code-war-5.onrender.com/)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Render-22C55E?style=flat-square)](https://onev1-code-war-5.onrender.com/)
![Tech Stack](https://img.shields.io/badge/Stack-React%2018%20%2B%20Node.js%20%2B%20MongoDB%20%2B%20Socket.IO-4F46E5?style=flat-square)
![AI & ML](https://img.shields.io/badge/AI%20%26%20ML-TensorFlow.js%20%2B%20Gemini%202.0%20%2B%20DeBERTa--v3-7C3AED?style=flat-square)

---

## ✨ Features

### ⚔️ 1v1 Coding Battles
- **Real-time matchmaking** — Public matchmaking queue (2-minute timeout) and private rooms with shareable 8-character room codes.
- **Synchronized 30-minute timer** — Server-authoritative countdown with reconnection sync (`timer-sync`).
- **Monaco Editor** — VS Code-style in-browser editor supporting **C++17** and **Java 17**.
- **Sandboxed code judge** — Docker-isolated execution (`gcc:12` and `openjdk:17-slim`) with `--network none`, 256MB memory cap, 0.5 CPU limit, and 2-second default test-case timeout (with automatic local `g++`/`javac` fallback when Docker is unavailable).
- **Live battle telemetry** — Opponent typing indicators (without revealing code), submission notifications, winner announcement modal, and paginated battle history.
- **Problem bank & Admin CRUD** — 5 starter problems auto-seeded on server startup plus a 100-problem DSA seed script (`src/seed/seedQuestions.js`) spanning Arrays, Strings, Linked Lists, Stack/Queue, Hashing, Trees, Graphs, and Heaps, alongside an `/admin/problems` management panel.

### 🛡️ In-Browser AI Proctoring
- **Webcam face detection** — Client-side **TensorFlow.js** + MediaPipe Face Detector (`@tensorflow-models/face-detection`) via WebGL.
- **Violation monitoring** — Detects missing face (>3s), multiple faces (immediate disqualification), tab switches, window blur, DevTools shortcuts (`F12`, `Ctrl+Shift+I`, `Ctrl+Shift+J`), view source (`Ctrl+U`), right-click context menu, and copy/paste (`Ctrl+C`/`Ctrl+V`).
- **3-strike enforcement** — Issues real-time warnings and terminates/disqualifies on the 3rd strike or severe violation, logging events to MongoDB (`ProctoringLog`).

### 🎙️ AI & Live 1v1 Debate Arena
- **AI Debate Mode** — Practice debating preset or custom topics against a local AI opponent (`debateScoringService.js`) with zero external API keys required.
- **Live 1v1 User Debate Mode** — Peer-to-peer debate rooms over the `/debate` Socket.IO namespace with ready checks, synchronized rounds, and AI moderation interventions every 4 messages powered by **Google Gemini 2.0 Flash** (`geminiService.js`).
- **Voice-to-Text Input** — Hands-free argument dictation via the browser **Web Speech API** (`SpeechRecognition`).
- **Logical Fallacy Detection** — Flags fallacies including *Ad Hominem*, *Hasty Generalization*, *False Dilemma*, *Circular Reasoning*, *Straw Man*, *Appeal to Authority*, *Red Herring*, and *Slippery Slope*.
- **7-Dimension Evaluation & Coach Insights** — Scores debates across *Logic*, *Evidence*, *Communication*, *Confidence*, *Critical Thinking*, *Persuasion*, and *Rebuttal* with radial meters, skill charts, personalized coaching roadmaps, and leaderboards.
- **DeBERTa-v3 NLP Pipeline (`model/`)** — Standalone Python preprocessing and `microsoft/deberta-v3-base` multi-output regression setup (`model/model.py`) for training custom 7-dimension debate scoring models.

### 🔐 Security & Dashboard
- **JWT Authentication** — `bcryptjs` password hashing (12 salt rounds), protected routes, Helmet security headers, and Express rate limiting.
- **Personalized Dashboard** — Displays coding/debate win rates, streaks, average scores, and recent activity (cleanly initialized to `0` and empty activity for new accounts).

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite 5, React Router v6, Tailwind CSS, Framer Motion, `@monaco-editor/react`, Axios, Socket.IO Client, React Hot Toast, React Icons, `date-fns` |
| **Client-Side AI & Media** | `@tensorflow/tfjs`, `@tensorflow/tfjs-backend-webgl`, `@tensorflow-models/face-detection` (MediaPipeFaceDetector), Web Speech API (`SpeechRecognition`) |
| **Backend** | Node.js 20+, Express 4, Socket.IO 4, Mongoose 8, JWT (`jsonwebtoken`), `bcryptjs`, `helmet`, `express-rate-limit`, `cors`, `morgan` |
| **Database** | MongoDB 7 (with automatic `mongodb-memory-server` fallback in local development) |
| **Code Execution Judge** | Docker (`gcc:12`, `openjdk:17-slim`) with local `g++` / `javac` fallback |
| **AI & NLP** | `@google/generative-ai` (`gemini-2.0-flash`), local heuristic debate engine (`debateScoringService.js`), Python PyTorch + Hugging Face `transformers` (`microsoft/deberta-v3-base`) |
| **Deployment** | Docker Compose (`docker-compose.yml`), Render (`render.yaml`), Nginx (frontend container) |

---

## 🚀 Quick Start

### Option 1: With Docker Compose (Recommended)

**Prerequisites:** Docker + Docker Compose

```bash
# 1. Navigate to the project directory
cd "Code Wars"

# 2. Create environment file
cp .env.example .env

# 3. Edit .env and set a strong JWT_SECRET (and optional GEMINI_API_KEY)
# notepad .env

# 4. Build and start MongoDB, Backend, and Frontend
docker compose up --build

# 5. Live deployed URLs
# Frontend: https://onev1-code-war-5.onrender.com/
# Backend:  https://onev1-code-war-4.onrender.com/api/health
```

> **Note:** On first startup, if the `problems` collection is empty, 5 starter problems are automatically seeded into MongoDB.

---

### Option 2: Self-Hosted Setup (Without Docker)

**Prerequisites:** Node.js 20+, MongoDB 7+ (optional — falls back to `mongodb-memory-server` in development if MongoDB is unavailable), `g++` and `javac` (if testing code execution without Docker).

```bash
# 1. Backend setup
cd backend
npm install
cp ../.env.example .env
# Edit backend/.env (set MONGODB_URI, JWT_SECRET, etc.)
npm run dev

# 2. (Optional) Seed 100 additional DSA questions
node src/seed/seedQuestions.js

# 3. Frontend setup (in a new terminal)
cd frontend
npm install
npm run dev
```

- **Live Frontend:** [https://onev1-code-war-5.onrender.com/](https://onev1-code-war-5.onrender.com/)
- **Live Backend API:** `https://onev1-code-war-4.onrender.com` (in Vite dev mode, `/api` and `/socket.io` proxy to the backend on port `5000`)

---

### Option 3: Standalone NLP Model Setup (`model/`)

**Prerequisites:** Python 3.9+

```bash
cd model
pip install pandas numpy torch transformers datasets scikit-learn accelerate
python model.py
```

Place debate CSV datasets in `model/data/raw/`. If the 7 target score columns are missing, `model.py` automatically generates `debate_scoring_annotation_template.csv` for annotation and outputs `model_info.json` and `src/predict.py`.

---

## ⚙️ Environment Variables

### Backend (`backend/.env` or root `.env`)
| Variable | Default | Description |
|---|---|---|
| `PORT` | `5000` | Backend HTTP/WebSocket port |
| `NODE_ENV` | `development` | `development` or `production` (`MONGODB_URI` is mandatory in production) |
| `MONGODB_URI` | `mongodb://mongodb:27017/codeclash` | MongoDB connection string (or MongoDB Atlas URI in production) |
| `JWT_SECRET` | `dev_secret` | Secret key for signing JWT tokens (set a strong secret in production) |
| `JWT_EXPIRES_IN` | `7d` | JWT expiration duration |
| `FRONTEND_URL` | `https://onev1-code-war-5.onrender.com` | Comma-separated allowed CORS origins |
| `JUDGE_TIMEOUT_MS` | `2000` | Execution time limit per test case in ms (`5000` in `render.yaml`) |
| `JUDGE_MEMORY_MB` | `256` | Docker memory limit per submission container (MB) |
| `TEMP_DIR` | `./temp` | Temporary workspace directory for code compilation |
| `GEMINI_API_KEY` | _(optional)_ | Google Gemini API key used by `geminiService.js` for live debate moderation & evaluation |

### Frontend (`frontend/.env`)
| Variable | Default | Description |
|---|---|---|
| `VITE_BACKEND_URL` | `""` (uses Vite proxy `/api` & same-origin sockets in dev) | Backend base URL for Axios and Socket.IO in production |
| `VITE_API_URL` | `${VITE_BACKEND_URL}/api` or `/api` | Explicit override for Axios API base URL |

---

## 🛡️ Judge / Code Execution

The code executor ([executor.js](file:///c:/Users/KAPIL/Desktop/Code%20Wars/backend/src/judge/executor.js)) supports two modes:

### Docker Mode (Isolated Sandbox)
- Spawns an ephemeral container per execution (`--rm`)
- `--network none` — zero network access
- `--memory 256m` — capped memory
- `--cpus 0.5` — capped CPU
- Configurable timeout (default `2000ms`) per test case
- Automatic cleanup of temporary files

```bash
# Pull judge images if running Docker judge locally
docker pull gcc:12
docker pull openjdk:17-slim
```

### Local Fallback Mode
If Docker is unavailable (e.g., local dev without Docker daemon or Render container hosting where `g++` and `openjdk17-jdk` are baked into [backend/Dockerfile](file:///c:/Users/KAPIL/Desktop/Code%20Wars/backend/Dockerfile)), the judge automatically falls back to local `g++` / `javac` process execution.

---

## 🗂️ Project Structure

```text
Code Wars/
├── docker-compose.yml               # MongoDB, Backend, and Frontend containers
├── render.yaml                      # Render cloud deployment blueprint
├── .env.example                     # Sample environment configuration
├── model/                           # Standalone DeBERTa-v3 NLP debate scoring pipeline
│   └── model.py
├── frontend/                        # React 18 + Vite + Tailwind CSS
│   ├── Dockerfile
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── src/
│       ├── api/axios.js             # Axios instance & JWT interceptors
│       ├── contexts/                # AuthContext, SocketContext
│       ├── hooks/useProctoring.js   # TFJS webcam face detection & anti-cheat hooks
│       ├── components/
│       │   ├── debate/              # CameraFeed, VoiceInput, FallacyAlert, ScoreRadial, SkillsChart, etc.
│       │   └── ...                  # DashboardLayout, Sidebar, Topbar, Timer, WinnerModal, etc.
│       └── pages/
│           ├── debate/              # DebateHome, AIDebateSetup/Room, LiveDebateSetup/Room, Result, Leaderboard, Profile
│           ├── admin/Problems.jsx   # Admin CRUD panel
│           └── ...                  # Home, Login, Signup, Dashboard, Matchmaking, Room, History
└── backend/                         # Node.js + Express + Socket.IO
    ├── Dockerfile
    ├── server.js
    └── src/
        ├── config/db.js             # MongoDB connection + dev in-memory fallback
        ├── middleware/auth.js       # JWT auth & adminAuth guards
        ├── models/                  # User, Problem, Room, Submission, Battle, ProctoringLog, Debate*
        ├── routes/                  # auth, match, problems, submissions, history, admin, debate*
        ├── controllers/             # REST controllers
        ├── services/                # debateScoringService.js (local), geminiService.js (Gemini 2.0)
        ├── socket/                  # index.js (coding battles) & debateSocket.js (/debate)
        ├── judge/executor.js        # Docker + local C++17 / Java 17 judge
        └── seed/                    # problems.js (5 starter) & seedQuestions.js (100 DSA questions)
```

---

## 🔑 API Reference

### Health & Auth
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/health`, `/api/health` | Public | Health check |
| `POST` | `/api/auth/signup` | Public | Register a new user (rate-limited) |
| `POST` | `/api/auth/login` | Public | Authenticate and receive JWT (rate-limited) |
| `GET` | `/api/auth/me` | JWT | Get current authenticated user profile & stats |

### Coding Battles & Matchmaking
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/match/find` | JWT | Join public matchmaking queue (2-min timeout) |
| `POST` | `/api/match/cancel` | JWT | Leave matchmaking queue |
| `POST` | `/api/match/create-private` | JWT | Create a private room with room code |
| `POST` | `/api/match/join-private` | JWT | Join a private room via `roomCode` |
| `GET` | `/api/problems/random` | JWT | Fetch a random active problem |
| `GET` | `/api/problems/:id` | JWT | Fetch problem by ID |
| `POST` | `/api/submissions/run` | JWT | Run code against custom/sample input |
| `POST` | `/api/submissions/submit` | JWT | Submit code against hidden test cases |
| `GET` | `/api/history` | JWT | Get paginated coding battle history |

### Admin
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/admin/problems` | Admin | List all problems |
| `POST` | `/api/admin/problems` | Admin | Create a new problem |
| `PUT` | `/api/admin/problems/:id` | Admin | Update an existing problem |
| `DELETE` | `/api/admin/problems/:id` | Admin | Delete a problem |

### AI & Live Debates
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/debate/create` | JWT | Create a new AI debate session |
| `GET` | `/api/debate/history` | JWT | Get user's debate history |
| `GET` | `/api/debate/:id` | JWT | Get debate details and arguments |
| `POST` | `/api/debate/:id/message` | JWT | Submit user argument and get AI rebuttal |
| `POST` | `/api/debate/:id/end` | JWT | End AI debate and generate evaluation |
| `POST` | `/api/debate-room/create` | JWT | Create a live 1v1 debate room |
| `POST` | `/api/debate-room/join` | JWT | Join a live debate room by code |
| `GET` | `/api/debate-room/:code` | JWT | Get live debate room details |
| `GET` | `/api/debate-leaderboard` | JWT | Fetch debate rankings |
| `GET` | `/api/debate-result/coach` | JWT | Get personalized debate coaching insights |
| `GET` | `/api/debate-result/:debateId` | JWT | Get evaluation result for a debate |

---

## ⚡ Socket.IO Events

### Coding Battle Namespace (`/`)
| Direction | Event | Description |
|---|---|---|
| Client → Server | `join-room` | Join a coding room (`{ roomId }`) |
| Client → Server | `watch-room` | Subscribe to room updates from matchmaking (`{ roomId }`) |
| Client → Server | `typing` | Broadcast live typing status (`{ roomId, isTyping }`) |
| Client → Server | `submit-solution` | Submit code for judging (`{ roomId, code, language, problemId }`) |
| Client → Server | `proctoring-violation` | Report webcam/environment violation (`{ roomId, violationType }`) |
| Client → Server | `leave-room` | Leave active room (`{ roomId }`) |
| Server → Client | `matched` | Opponent matched from public queue |
| Server → Client | `match-timeout` | Queue search timed out after 2 minutes |
| Server → Client | `room-state` | Full room, player, and problem snapshot on join |
| Server → Client | `battle-start` | Battle begins with problem and 30-minute timer |
| Server → Client | `timer-sync` | Remaining duration sync on reconnection |
| Server → Client | `player-connected` / `player-disconnected` | Opponent connection status updates |
| Server → Client | `opponent-typing` | Opponent typing indicator |
| Server → Client | `player-submitted` | Opponent submitted a solution |
| Server → Client | `submission-result` / `submission-error` | Verdict and test results for submitting player |
| Server → Client | `battle-end` | Winner / disqualification / draw announcement |

### Live Debate Namespace (`/debate`)
| Direction | Event | Description |
|---|---|---|
| Client → Server | `debate:join-room` | Join a live debate room (`{ roomCode, userId, username }`) |
| Client → Server | `debate:ready` | Toggle ready status; starts debate when both players are ready |
| Client → Server | `debate:send-message` | Send an argument (analyzed & broadcast in real time) |
| Client → Server | `debate:typing` | Broadcast typing status |
| Client → Server | `debate:next-round` | Advance to the next debate round |
| Client → Server | `debate:end` | End live debate and compute Gemini evaluations |
| Server → Client | `debate:room-update` / `debate:user-joined` | Room state & participant join notifications |
| Server → Client | `debate:started` | Live debate created and active |
| Server → Client | `debate:new-message` | New argument with per-message analysis |
| Server → Client | `debate:moderator-message` | AI moderator intervention (triggered every 4 messages if needed) |
| Server → Client | `debate:user-typing` | Opponent typing state |
| Server → Client | `debate:round-changed` | Current round updated |
| Server → Client | `debate:ended` | Debate finished and results generated |
| Server → Client | `debate:user-disconnected` | Participant disconnected |

---

## 👑 Admin Setup

To grant admin privileges to an account:

```js
// In MongoDB shell or Compass
db.users.updateOne({ username: "yourusername" }, { $set: { isAdmin: true } })
```

Then log in and navigate to `/admin/problems`.

---

## 🎨 Design System

| Token | Value |
|---|---|
| Background Primary | `#F5F6FA` |
| Card Surface | `#FFFFFF` |
| Primary (Indigo) | `#4F46E5` |
| Secondary (Purple) | `#7C3AED` |
| Success | `#22C55E` |
| Error | `#EF4444` |
| Warning | `#F59E0B` |

- Clean card surfaces with subtle `#EEF0F5` borders, gradient borders, and soft glow shadows
- **Framer Motion** page transitions, interactive widgets, and victory modals
- **Inter** for UI typography and **JetBrains Mono** for code editing

---

## 📄 License

MIT — Built for competitive coders and debaters. Good luck! ⚔️
