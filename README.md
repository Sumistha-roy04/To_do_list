<div align="center">

<img src="docs/screenshots/board.png" alt="KanbanPro board with four columns of tasks" width="100%" />

# KanbanPro

**A team workspace built around a Kanban board. Assign tasks, track deadlines, chat, meet and share files in one room.**

[![Live demo](https://img.shields.io/badge/Live_demo-Vercel-6366f1?style=for-the-badge&logo=vercel&logoColor=white)](https://to-do-list-nu-six-66.vercel.app)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=000)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
[![CI](https://github.com/Sumistha-roy04/To_do_list/actions/workflows/ci.yml/badge.svg)](https://github.com/Sumistha-roy04/To_do_list/actions/workflows/ci.yml)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-video_calls-333333?logo=webrtc&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<sub>The API runs on Render, so the first request can be slow while the server wakes up.</sub>

</div>

## 📑 Table of contents

- [Features](#-features)
- [Screenshots](#-screenshots)
- [Tech stack](#️-tech-stack)
- [Architecture](#️-architecture)
- [Getting started](#-getting-started)
- [Environment variables](#-environment-variables)
- [Usage](#-usage)
- [API reference](#-api-reference)
- [Project structure](#-project-structure)
- [Deployment](#️-deployment)
- [Roadmap](#️-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

| Area | What you get |
|---|---|
| **Kanban board** | Drag tasks between To Do, In Progress, On Hold and Completed, or use the quick buttons on each card. Tasks have an assignee, priority, deadline and details |
| **Leader and member roles** | A leader registers and gets a 6-digit room code. Members join with their email and that code, and their board shows only the tasks assigned to them |
| **Team import** | Upload an Excel or CSV list to add the whole team, or add people one by one. The leader is emailed when a member signs in |
| **Calendar and timeline** | See deadlines on a monthly calendar or a 14-day timeline per person, with counts of pending and overdue work |
| **Team directory** | Progress and current tasks for every member |
| **Live updates** | Task and team changes reach everyone in the room over WebSockets |
| **Chat** | Room chat with saved history, search and a list of who is online |
| **Meetings** | Schedule meetings and join one-to-one video calls over WebRTC, with mute, camera and screen sharing |
| **Documents** | Share files, links, images and recorded voice notes |
| **Everywhere** | Search and filters by person or due date, dark mode and a mobile layout |

## 📸 Screenshots

| Calendar | Deadline timeline |
|---|---|
| <img src="docs/screenshots/calendar.png" alt="Tasks on a monthly calendar" /> | <img src="docs/screenshots/timeline.png" alt="Deadlines per person across 14 days" /> |
| **Team directory** | **Workspace chat** |
| <img src="docs/screenshots/team.png" alt="Team members with their progress and current tasks" /> | <img src="docs/screenshots/chat.png" alt="Room chat with active members" /> |

<details>
<summary><b>Choosing a role</b></summary>
<br />
<img src="docs/screenshots/welcome.png" alt="Welcome page with Leader and Team Member options" />
</details>

## 🛠️ Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, Zustand, dnd-kit, date-fns, lucide-react |
| Backend | Node.js, Express 5, `ws` WebSockets, bcryptjs, Nodemailer |
| Realtime | WebSockets (board updates, chat, presence, call signaling), WebRTC (audio and video) |
| Data | MongoDB with Mongoose, and a JSON file fallback for local development |
| Import | SheetJS (`xlsx`) |
| Hosting | Vercel (frontend), Render (API) |

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Leader<br/>React app]
    B[Member<br/>React app]
    S[Express API<br/>+ WebSocket server]
    DB[(MongoDB)]
    M[SMTP email]

    A -- "REST: tasks, team, meetings, documents" --> S
    B -- "REST" --> S
    A <-- "WebSocket: updates, chat, signaling" --> S
    B <-- "WebSocket" --> S
    A <== "WebRTC audio + video" ==> B
    S --> DB
    S -- "member signed in" --> M
```

1. **Join.** The browser opens a WebSocket and joins the room for its room code.
2. **Change.** Creating, moving or deleting a task updates the screen at once and is saved through the REST API.
3. **Broadcast.** The server tells everyone in the room, and their boards reload the latest tasks.
4. **Call.** WebRTC offers, answers and ICE candidates travel through the same WebSocket, then audio and video flow directly between browsers.

## 🚀 Getting started

### Prerequisites

- Node.js 22.12 or newer
- npm
- MongoDB, local or [Atlas](https://www.mongodb.com/atlas) (optional: without it, data is kept in a local `mock_db.json`)

### Run locally

```bash
git clone https://github.com/Sumistha-roy04/To_do_list.git
cd To_do_list
npm install

# starts the API on port 5000 and the app on port 5173
npm run dev
```

Open http://localhost:5173.

## 🔐 Environment variables

Copy [`.env.example`](.env.example) to `.env` in the project root. Everything is optional for local development.

| Variable | Description |
|---|---|
| `MONGO_URI` | MongoDB connection string. Default `mongodb://127.0.0.1:27017/kanban-dashboard` |
| `PORT` | API port, default 5000 |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Mail server for the alert a leader gets when a member signs in. Without them, a test inbox from Ethereal is used and nothing is really sent |

## 💡 Usage

1. Choose **Leader**, register, and note the room code at the top of the board.
2. Press **Import** and pick an Excel or CSV file with name and email columns. [`employees_sample.xlsx`](employees_sample.xlsx) shows the format.
3. Add tasks and assign them.
4. In a private window, choose **Team Member** and enter a member's email and the room code.
5. Move a task in one window and watch the other one update.

## 🔌 API reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Create a leader account and room code |
| `POST` | `/api/auth/login` | Leader sign-in |
| `POST` | `/api/auth/member-login` | Member sign-in with email and room code |
| `GET` | `/api/leader/members` | Team members in a room |
| `POST` | `/api/leader/add-member` | Add one member |
| `POST` | `/api/leader/import-members` | Replace the team with an imported list |
| `GET` / `POST` | `/api/tasks` | List a room's tasks, or create and update one |
| `DELETE` | `/api/tasks/:id` | Delete a task |
| `GET` | `/api/collaboration/chat` | Chat history |
| `GET` / `POST` | `/api/collaboration/meetings` | List or schedule meetings |
| `POST` | `/api/collaboration/meetings/status` | Mark a meeting upcoming, live or completed |
| `GET` / `POST` | `/api/collaboration/documents` | List or share documents |

`GET` and `DELETE` requests take the room as `?roomCode=`. WebSocket messages are JSON with a `type`: `join`, `chat`, `signal`, `active_users`, `task_update`, `member_update`, `meeting_update` and `document_update`.

## 📁 Project structure

```
To_do_list/
├── server.js               # Express API, WebSocket rooms, Mongoose models, email
├── employees_sample.xlsx   # sample team import
├── src/
│   ├── App.tsx             # role selection, sign-in, workspace
│   ├── components/         # Board, Column, TaskCard, CalendarView, TimelineView,
│   │                       # TeamDirectory, ChatView, MeetingsView, DocumentsView, ...
│   ├── store/              # Zustand store, saved in the browser and synced to the API
│   ├── types/              # Task, Employee, Status
│   └── utils/              # API address, dates, Excel parser
└── docs/screenshots/
```

## ☁️ Deployment

- **API (Render web service):** build with `npm install`, start with `npm start`, and set `MONGO_URI`.
- **Frontend (Vercel):** build with `npm run build` and publish `dist`. The production API address is set in [`src/utils/api.ts`](src/utils/api.ts), so change it there if you host your own.

## 🗺️ Roadmap

**Done**
- ✅ Drag-and-drop board with live updates
- ✅ Leader and member sign-in with room codes
- ✅ Excel and CSV team import
- ✅ Calendar, timeline and team directory
- ✅ Chat, documents and one-to-one video calls

**Planned**
- 🔲 Token-based sessions and permission checks on every API route (today, the room code is what gives access)
- 🔲 TURN relay, so calls connect across strict networks
- 🔲 Automated tests (CI already runs lint and build)

## 🤝 Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Run `npm run lint`
4. Commit your changes, push the branch and open a pull request

Found a bug or have an idea? [Open an issue](https://github.com/Sumistha-roy04/To_do_list/issues).

## 📄 License

[MIT](LICENSE)

---

<div align="center">

Built by <a href="https://github.com/Sumistha-roy04">Sumistha Roy</a>

⭐ Star this repo if you found it useful!

</div>
