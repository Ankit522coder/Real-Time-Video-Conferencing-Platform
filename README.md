# Real-Time Video Conferencing Platform

![React](https://img.shields.io/badge/Frontend-React-61DAFB)
![Node.js](https://img.shields.io/badge/API-Node.js-339933)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248)

**One-line summary:** A full-stack web application for joining video meetings, sharing audio/video or screens, and chatting in real time.

**Live demo:** [Paste live demo link](https://example.com)

## Problem

The project provides a browser-based meeting room so users can connect through a meeting code, communicate with video and audio, share a screen, and send chat messages without a separate desktop application.

## Key Features

- User registration and login
- Create or enter a meeting using a meeting code
- Join meetings as an authenticated user or guest
- Real-time camera and microphone controls
- Screen sharing when supported by the browser
- Peer-to-peer video and audio through WebRTC
- In-meeting text chat
- Meeting activity history for authenticated users
- Meeting-code validation for guest entry

## Tech Stack

| Tool | Role |
| --- | --- |
| React 18 | Builds the landing, authentication, history, and meeting interfaces |
| React Router | Handles frontend page navigation |
| Material UI | Provides buttons, text fields, icons, cards, and other UI components |
| Axios | Sends authentication and meeting-history requests to the backend |
| Socket.IO Client | Exchanges room, chat, WebRTC signaling, and participant events |
| WebRTC | Streams browser audio, video, and screen sharing between peers |
| Node.js | Runs the backend JavaScript application |
| Express 5 | Provides the REST API and middleware |
| Socket.IO | Creates meeting rooms and relays WebRTC signaling and chat events |
| MongoDB / Mongoose | Stores users and meeting history |
| bcrypt | Hashes passwords before registration |
| dotenv | Loads backend environment variables |
| CORS | Configures cross-origin HTTP access |

## Architecture

```text
Browser
  ├── React frontend
  │   ├── Registration and login
  │   ├── Meeting lobby
  │   ├── WebRTC media controls
  │   └── Socket.IO chat and signaling
  │
  └── HTTP + WebSocket connections
        │
        ├── Express REST API
        │   ├── User routes
        │   └── MongoDB data access
        │
        └── Socket.IO server
            ├── Meeting rooms
            ├── Chat relay
            └── WebRTC offer, answer, and ICE signaling
```

Meeting media is established as peer-to-peer WebRTC connections. Socket.IO is used for participant discovery and signaling rather than forwarding the media streams.

### Folder Structure

```text
Real-Time-Video-Conferencing-Platform/
├── Backend/
│   ├── src/
│   │   ├── app.js
│   │   ├── controllers/
│   │   │   ├── socketManager.js
│   │   │   └── user.controller.js
│   │   ├── models/
│   │   │   ├── meeting.model.js
│   │   │   └── user.model.js
│   │   └── routers/
│   │       └── users.routes.js
│   ├── package.json
│   ├── .env.example
│   └── .env # local file, not committed
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── contexts/
│   │   │   └── AuthContext.jsx
│   │   ├── pages/
│   │   │   ├── authentication.jsx
│   │   │   ├── history.jsx
│   │   │   ├── home.jsx
│   │   │   ├── landing.jsx
│   │   │   └── VideoMeet.jsx
│   │   ├── styles/
│   │   ├── utils/
│   │   ├── App.js
│   │   └── environment.js
│   ├── package.json
│   └── vercel.json
└── README.md
```

## Database Models

MongoDB is accessed through Mongoose.

| Model | Fields |
| --- | --- |
| `User` | `name` (required), `username` (required and unique), `password` (required), `token` |
| `Meeting` | `user_id`, `meetingCode` (required), `date` (required, defaults to the current date) |

## API Routes

All REST routes are prefixed with `/api/v1/users`.

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/register` | Register a user |
| `POST` | `/login` | Authenticate and return a token |
| `POST` | `/add_to_activity` | Save a meeting code to the authenticated user's history |
| `GET` | `/get_user_activity` | Return a user's meeting history |
| `GET` | `/validate_meeting/:meetingCode` | Check whether a meeting room is currently active |

The backend also exposes `GET /home`, which returns a JSON health-style response.

## Frontend Routes

| Route | Page |
| --- | --- |
| `/` | Landing page |
| `/auth` | Sign-in and registration |
| `/home` | Authenticated meeting-code entry |
| `/history` | Authenticated meeting history |
| `/:url` | Meeting lobby and conference room |

## Socket.IO Events

| Event | Direction | Purpose |
| --- | --- | --- |
| `join-call` | Client to server | Join a room identified by the meeting URL |
| `user-joined` | Server to clients | Share participant socket IDs |
| `signal` | Bidirectional | Relay WebRTC offer, answer, and ICE data |
| `chat-message` | Bidirectional | Relay meeting chat messages |
| `user-left` | Server to clients | Notify participants that a socket disconnected |

## Authentication and Security

- Passwords are hashed with bcrypt before a user is saved.
- Login compares the submitted password with the stored bcrypt hash.
- Successful login creates a random hexadecimal token and stores it on the user document.
- The frontend stores the token in `localStorage` and sends it with history requests.
- The `/home` and `/history` frontend pages use a route wrapper that checks for a token in `localStorage`.
- Guest meeting entry requires a meeting code that is currently active in the Socket.IO room map.
- JSON request bodies are limited to 40 KB.
- Invalid JSON bodies receive a dedicated 400 response.

TODO: The current token is a random server-generated string stored as a model field, not a JWT or signed session. There is no backend authentication middleware or route-specific token expiry. A production implementation should add HTTPS, secure token handling, authorization middleware, expiration, and stricter CORS configuration. The existing backend allows CORS origins with a wildcard configuration.

## Setup

### Prerequisites

- Node.js
- npm
- MongoDB
- A browser with camera, microphone, and WebRTC support

### 1. Clone the Repository

```bash
git clone https://github.com/Ankit522coder/Real-Time-Video-Conferencing-Platform.git
cd Real-Time-Video-Conferencing-Platform
```

### 2. Configure the Backend

Create `Backend/.env` using variable names only:

```env
MONGO_URI=
PORT=
```

- `MONGO_URI` is used to connect to MongoDB.
- `PORT` is optional; the backend defaults to `8000`.

Install and run the backend:

```bash
cd Backend
npm install
npm run dev
```

The API and Socket.IO server run on `http://localhost:8000` by default.

### 3. Configure the Frontend

Create `frontend/.env` only if the backend is not running locally:

```env
REACT_APP_SERVER_URL=
```

`REACT_APP_SERVER_URL` defaults to `http://localhost:8000`.

Install and run the frontend:

```bash
cd frontend
npm install
npm start
```

The React development server starts on a CRA-provided local port, normally `3000`.

Never commit real secret values or `.env` files.

## Screenshots

> Replace these placeholders with project screenshots.

### Landing Page

![Landing page screenshot placeholder](./screenshots/landing-page.png)

### Authentication

![Authentication screenshot placeholder](./screenshots/authentication.png)

### Meeting Lobby

![Meeting lobby screenshot placeholder](./screenshots/meeting-lobby.png)

### Video Conference

![Video conference screenshot placeholder](./screenshots/video-conference.png)

## Challenges Solved

- Combined Socket.IO room membership with WebRTC offer, answer, and ICE signaling.
- Added peer reconnection and participant cleanup when socket connections leave.
- Switched local camera and microphone tracks dynamically for in-call controls.
- Added screen-sharing support while retaining fallback behavior for unsupported browsers.
- Added meeting-code validation and separate authenticated and guest entry paths.
- Stored meeting history against authenticated MongoDB users.

TODO: TURN server configuration is not present in the code. The WebRTC configuration only defines Google's public STUN server.

## Future Scope

TODO: Confirm planned work with the project author. Before implementing new scope, verify it against the project goals.

- TURN-server support for more reliable WebRTC connectivity
- Backend middleware for authenticated meeting and history routes
- Signed, expiring session tokens
- Persistent chat and meeting data
- Meeting hosts, permissions, and participant controls
- Automated tests for authentication, API routes, and signaling
- Stricter CORS and production security configuration

## Author

**Ankit**

- [GitHub](https://github.com/Ankit522coder)
- LinkedIn: [Add LinkedIn profile link](https://www.linkedin.com)
- Email: [Add email address](mailto:TODO@example.com)
