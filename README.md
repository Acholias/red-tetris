**English** · [Français](README.fr.md)

# 🕹️ Red Tetris

**Real-time multiplayer web game platform built with React and Node.js**

---

## 📖 Overview

This project is a complete web platform where users can play the famous game **Tetris**, either solo or against other players in real-time multiplayer.

It features a modern architecture using **React + Vite** for the frontend, **Node.js** for the backend, and **Socket.io** for smooth, instant multiplayer.

---

## 🖼️ Previews

![Home page](readme-data/welcome.png)
*Home page: enter your username and room*

![Waiting room](readme-data/room.png)
*Waiting room showing the players present before the game starts*

![Admin game settings](readme-data/room-admin.png)
*Admin waiting room, where the game settings can be changed*

![Game in progress](readme-data/game.png)
*Multiplayer Tetris game showing penalties*

![Spectator mode](readme-data/spectator.png)
*Spectator mode, to join a game already in progress*

---

## ✨ Features

### 🎮 The Game (Tetris)
- ✅ **Solo & Multiplayer** — Play alone to practice or face other players in real time.
- ✅ **Spectator mode** — Join a game in progress to watch the other players without interfering.
- ✅ **Penalties** — Penalties sent to opponents to spice up multiplayer games.
- ✅ **Customization** — Multiple visual themes and difficulty modes.
- ✅ **Custom pieces** — Custom pieces inspired by the game *Blokus*.

### 🌐 Web Platform & Tech Stack
- 🚀 **Modern frontend** — Built with React and Vite, with strict type checking.
- 🔌 **Real time** — Smooth communication over WebSockets (`socket.io`).
- 👤 **User management** — Username entered in a modal on the home page and saved automatically in cookies.

### 🧪 Tests & Quality
The project enforces strict test coverage:
- **Minimum coverage:** 70% (statements, functions, lines) and 50% (branches).
- **Frontend/Backend:** Thorough unit tests for the game logic, and integration tests for the API endpoints.
- **Mocking:** Database calls and sub-functions are mocked during tests.

## ⚙️ Continuous Integration (CI)

The project includes a CI pipeline configured with **GitHub Actions**. It runs automatically on every `push` or `pull_request` on the `master` branch.

The workflow runs the following checks in parallel on the `client`, `server` and `shared` modules:
- Node.js environment setup (v24).
- Dependency installation.
- Test suite and coverage check (`npm run coverage`).

---

## 🚀 Installation & Usage

The project is split into two main parts, the client (front end) and the server (back end), plus a shared folder.

### 🖥️ Client (Frontend)

1. Install and build:
```bash
cd client
npm install
npm run build
```

2. Run in development:
```bash
npm run dev
```

3. Run the tests:
```bash
npm run coverage
```

### ⚙️ Server (Backend)

1. Install:
```bash
cd server
npm install
```

2. Run in development:
```bash
npm run dev
```

3. Run the tests:
```bash
npm run coverage
```

### 🔗 Shared Code

To run the tests on the shared logic:
```bash
cd shared
npm run coverage
```

---

## 👥 Authors

**Auguste Deroubaix** (Agtdbx) 🔗 [GitHub](https://github.com/agtdbx) • 🎓 42 Student</br>
**Lucas Mugot** (Acholias) 🔗 [GitHub](https://github.com/Acholias) • 🎓 42 Student
