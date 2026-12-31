# AI Web Chatbot

A full-stack collaborative coding workspace with real-time project chat and an AI assistant. The frontend is a React/Vite application; the backend is an Express API with MongoDB persistence, Socket.IO messaging, JWT authentication, Redis integration, and Google Gemini-powered responses.

## Architecture

- `soen-main/frontend/` — React 18, Vite, React Router, Axios, Socket.IO client, and WebContainer integration.
- `soen-main/backend/` — Express, Mongoose, JWT, bcrypt, Socket.IO, Redis, and Google Generative AI SDK.

## Prerequisites

- Node.js 20+ recommended.
- npm.
- A MongoDB database.
- A Redis instance.
- A Google AI Studio API key for Gemini features.

## Backend setup

```bash
cd soen-main/backend
npm install
```

Create a local `.env` file using the variable names in `.env.example`. Set real values for MongoDB, Redis, JWT signing, and Gemini. Start the API:

```bash
npm run dev
```

The backend listens on port `3000` by default (or the configured `PORT`).

## Frontend setup

In a second terminal:

```bash
cd soen-main/frontend
npm install
```

Create `.env` from `.env.example` and set `VITE_API_URL` to the backend origin, for example `http://localhost:3000`.

```bash
npm run dev
```

Open the local Vite URL printed in the terminal.

## Environment variables

Backend:
- `PORT`
- `MONGODB_URI`
- `JWT_SECRET`
- `GOOGLE_AI_KEY`
- `REDIS_HOST`
- `REDIS_PORT`
- `REDIS_PASSWORD`

Frontend:
- `VITE_API_URL`

Never commit real `.env` files or expose backend secrets through `VITE_` variables. Vite variables are included in the client bundle.

## Security and deployment notes

- The current backend CORS configuration allows all origins. Restrict it to the deployed frontend origin before production deployment.
- Configure a strong, unique `JWT_SECRET` and secure cookie/token handling.
- Add request validation, rate limiting, and authorization checks for project membership before exposing the service publicly.
- Redis and MongoDB must be reachable from the backend.
- Verify Gemini API quotas and error handling before production use.

## License

No explicit license file is currently included. All rights remain with the repository owner unless a license is added.
