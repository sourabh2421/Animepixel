# Animepixel

An anime discovery and streaming web app — search for anime, browse trending titles, and watch episodes in the browser.

> The app code lives in the `Animeprix/` folder in this repo.

## Features

- Home page with hero and trending sections
- Anime search and watch page with HLS playback via hls.js
- Express backend proxy for search, anime info, trending and streaming links
- Backend tests with Jest + Supertest

## Tech Stack

- **Frontend:** React 19, Vite, React Router, Tailwind CSS, hls.js
- **Backend:** Node.js, Express, Axios

## Getting Started

```bash
git clone https://github.com/sourabh2421/Animepixel.git
cd Animepixel/Animeprix
npm install
npm run dev
```

Backend: `cd backend && npm install && npm start`. Copy `backend/env.example` to `.env` and adjust if needed.
