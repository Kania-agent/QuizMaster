# 🧩 QuizMaster - Interactive Quiz Platform

> Create and play quizzes with scoring, leaderboard, and timed challenge modes.

**Built by MiMo** | AI-Powered Development

---

## 📸 Screenshots

### Dashboard Overview
![Dashboard Full](screenshots/dashboard_full.png)

### Dashboard View
![Dashboard View](screenshots/dashboard_view.png)

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    QuizMaster Architecture                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐    ┌──────────────┐    ┌───────────────────┐      │
│  │  User    │───▶│  Frontend    │───▶│  Dashboard Engine  │      │
│  │  Input   │    │  (HTML/CSS)  │    │  (JavaScript)      │      │
│  └──────────┘    └──────────────┘    └───────────────────┘      │
│                          │                      │               │
│                          ▼                      ▼               │
│                  ┌──────────────┐    ┌───────────────────┐      │
│                  │  UI Render   │    │  Data Processing   │      │
│                  │  Engine      │    │  & Analytics       │      │
│                  └──────────────┘    └───────────────────┘      │
│                          │                      │               │
│                          ▼                      ▼               │
│                  ┌──────────────┐    ┌───────────────────┐      │
│                  │  Component   │    │  Chart/Canvas      │      │
│                  │  Manager     │    │  Renderer          │      │
│                  └──────────────┘    └───────────────────┘      │
│                          │                      │               │
│                          └──────────┬───────────┘               │
│                                     ▼                           │
│                          ┌───────────────────┐                  │
│                          │  State Manager     │                  │
│                          │  & Event System    │                  │
│                          └───────────────────┘                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

- ✅ Interactive quiz with multiple choice
- ✅ Real-time scoring system
- ✅ Leaderboard rankings
- ✅ Category-based quiz selection
- ✅ Countdown timer
- ✅ Progress tracking

---

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Charts**: Canvas API for data visualization
- **Design**: Dark theme with responsive layout
- **Architecture**: Single-page application (SPA)

---

## 🤖 AI Agents Used

- **Agent Tools**: codex,claude-code
- **Models**: gemini-series,claude-series

---

## 🚀 Getting Started

1. Clone the repository
2. Open `index.html` in your browser
3. No build step or dependencies required!

---

## 📄 License

MIT License - Built with ❤️ by AI Agents
