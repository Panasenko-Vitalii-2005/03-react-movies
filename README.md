# React Movies — Movie Search

A React and TypeScript movie search interface powered by The Movie Database (TMDB).

Part of the GoIT Full-Stack Developer course.

## Demo

[Open the live demo on Vercel](https://03-react-movies-ivory-five.vercel.app).

## Tech stack

- React
- TypeScript
- Vite
- Axios
- CSS Modules
- React Hot Toast
- TMDB API

## Features / learning objectives

- Search movies by keyword through the TMDB API
- Display results in a movie grid and open movie details in a modal
- Handle loading, empty and error states

## Local setup

Install a supported Node.js LTS release, then run:

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite. Use `npm run build` for a production build.

Before starting, create `.env.local` and set `VITE_TMDB_TOKEN` to your own TMDB API read-access token. Vite client variables are exposed to the browser; do not use private server credentials.
