# Web Interface Prototype

This directory contains the React/Vite user-interface prototype for Sarkari Sahayak.

## Run the interface

```bash
npm install
npm run dev
```

The app defaults to `http://localhost:8000` for its API and sends `POST /chat` requests. You can override the base URL by creating a frontend `.env` file with:

```env
VITE_API_URL=http://localhost:8000
```

## Backend status

The current repository snapshot does not include a compatible working `/chat` backend:

- `voice/voice_server.py` exposes `/token`, `/ws`, and `/health`, but not `/chat`.
- The files in `chatbot/` refer to missing modules and an older retrieval implementation.

As a result, the frontend can be run as a UI prototype, but its chat requests will fail until a compatible backend is implemented and configured.

The microphone control, language selector, and example prompt chips are placeholders; browser-based speech input and complete language-selection behavior are not implemented in this frontend snapshot.
