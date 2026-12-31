# AI Web Chatbot — Frontend

React 18 + Vite client for the AI Web Chatbot application.

## Setup

```bash
npm install
cp .env.example .env
npm run dev
```

Set `VITE_API_URL` in `.env` to the backend API origin (for local development, `http://localhost:3000`).

## Scripts

- `npm run dev` — start the Vite development server.
- `npm run build` — create a production build in `dist/`.
- `npm run preview` — preview the production build locally.
- `npm run lint` — run ESLint.

## Main libraries

React, React Router, Axios, Socket.IO Client, Highlight.js, Markdown-to-JSX, and WebContainer API.

Do not put private API keys or server credentials in `VITE_*` variables; Vite exposes these values to the browser.
