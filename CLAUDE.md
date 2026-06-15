# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**DevAnswers** — a Stack Overflow-like Q&A platform. Two-tier full-stack app: Node.js/Express REST API backend + React SPA frontend.

## Commands

### Backend (`devanswers-backend/`)
```bash
npm run dev       # Start dev server (nodemon)
npm start         # Start production server
npm test          # Run Vitest tests
npm run populate  # Seed MongoDB with sample data
```

### Frontend (`devanswers-frontend/`)
```bash
npm run dev       # Start Vite dev server
npm run build     # Production build
npm run lint      # ESLint
npm test          # Run Vitest tests
```

### Environment Setup
Copy `devanswers-backend/.env.example` to `.env` and fill in:
- `MONGODB_URI` — MongoDB connection string (defaults to `localhost:27017/sampleDB`)
- `JWT_SECRET` — Secret for signing JWTs
- `JWT_EXPIRATION` — Token TTL (e.g. `7d`)
- `PORT` — Backend port (default `3000`)

Frontend Axios base URL is hardcoded to `http://localhost:3000/api` in `src/api/axiosInstance.js`.

## Architecture

### Backend (`devanswers-backend/src/`)

Layered architecture: **Routes → Controllers → Services → Models**

- `app.js` — Express setup with Helmet, CORS, rate-limiting, and error handler
- `routes/` — Resource routes (`/api/auth`, `/api/questions`, `/api/answers`, `/api/tags`); public GETs, JWT-protected mutations
- `controllers/` — Thin request handlers; delegate business logic to services
- `services/` — Business logic (auth, questions, answers, tags, voting)
- `models/` — Mongoose schemas: `User`, `Question`, `Answer`, `Tag`
- `middleware/authHandler.js` — JWT verification middleware
- `middleware/errorHandler.js` — Global error handler; use `createAppError` utility to throw structured errors

Voting is tracked by storing arrays of user IDs on `Question`/`Answer` documents; `voteService.js` handles the toggle logic.

Tests use `mongodb-memory-server` (configured in `tests/setup.js`).

### Frontend (`devanswers-frontend/src/`)

React SPA with Redux state and Axios service layer:

- `App.jsx` — React Router routes; uses `BaseLayout` / `SideBarLayout` wrappers
- `pages/` — Page-level components that fetch data and compose UI
- `components/` — Reusable UI pieces (`QuestionCard`, `AnswerForm`, `VoteButtons`, etc.)
- `services/` — Axios API calls (`authService`, `questionService`, `answerService`, `tagService`)
- `reducers/` — Redux Toolkit slices: `userSlice` (auth + localStorage persistence), `questionSlice`, `themeSlice`
- `store.js` — Redux store combining the above slices
- `api/axiosInstance.js` — Shared Axios instance with base URL
- `config/config.js` — API endpoint string constants

Data flow: pages dispatch Redux thunks or call service functions → services hit the Axios instance → state updates flow back through Redux selectors.
