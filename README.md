# Alphabet Globe

An interactive 3D educational experience that makes alphabet learning engaging through hand-tracking interactions. Letters are 3D models arranged on a sphere and navigated through the webcam using MediaPipe Hands. Demonstrated to 300+ students.

## Features

- **3D globe experience** — alphabet letters as 3D models on a sphere (Three.js, React Three Fiber, Drei)
- **Hand-tracking navigation** — control the globe with your webcam via MediaPipe Hands
- **Admin panel** — upload and manage `.glb` letter models through an Express + Multer backend
- **Model serving** — uploaded GLB files served statically from the backend

## Tech stack

**Frontend:** React, Vite, Three.js, React Three Fiber, Drei, MediaPipe Hands  
**Backend:** Node.js, Express, Multer

## Project structure

```text
client/   # React frontend (Vite)
  src/
    components/  GlobeView, AdminPanel, globeUtils, useHandGestures
    config/      api.js
server/   # Express backend
  index.js
  uploads/   # stored .glb letter models
```

## Run locally

```bash
# Backend
cd server
npm install
npm start   # Express server (default port 4000)

# Frontend
cd ../client
npm install
npm run dev # Vite dev server
```

Set `UPLOAD_PASSWORD` in `server/.env` to protect model uploads (default: `alphabet@123`).

> Demonstrated to 300+ students as an interactive alphabet-learning experience.
