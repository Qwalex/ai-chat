# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **kimi-k2-simple-api** — a Node.js (Express) AI chat web application that proxies multiple LLM models via the [OpenRouter](https://openrouter.ai) API. Single service: one Express server serves both the REST API and the static frontend on port 3000.

### Running the app

```bash
npm start        # → node server.js → http://localhost:3000
```

No build step required — the frontend is vanilla JS/CSS served statically from `public/`.

### Environment

Copy `.env.example` → `.env`. The only secret required for chat functionality is `OPENROUTER_API_KEY`. The app starts without it but all chat/message endpoints will return 500.

### Key caveats

- **No database**: conversations are stored in-memory (`Map`). Restarting the server clears all conversations.
- **No hot-reload**: the project has no `nodemon`/`--watch` configured. After code changes, restart the server manually (`kill` the process, then `npm start` again).
- **No linter/test config**: the project has no ESLint, Prettier, or test framework configured. There are no automated tests.
- **Node version**: Dockerfile uses Node 24.13-alpine, but Node 22 LTS works fine for development.
- **Uploads directory**: `public/uploads/` is auto-created on startup for image uploads.
- **Blog**: Markdown files in `blog/` directory are rendered server-side via `marked`.
