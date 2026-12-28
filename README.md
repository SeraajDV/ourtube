# OurTube

Search YouTube videos and generate MP3 download links, with local download history.

**Live demo:** https://ourtube-downloader.vercel.app

## Overview

OurTube is a Next.js app with a simple flow: search for a video, pick a result, generate an MP3 link, and review your history. Search and link generation use a third-party RapidAPI service. No media is hosted by the app.

## Features

- Video search, with optional voice input where the browser supports it.
- MP3 link preparation for a chosen result.
- Download history stored in browser localStorage, with re-download actions.
- History analytics: daily activity, top channels and totals.
- Light and dark themes, responsive UI.

Use it in line with YouTube's terms and local copyright law.

## Tech stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS 4, shadcn/ui and Radix UI, sonner
- react-speech-recognition
- RapidAPI (`yt-search-and-download-mp3`)

## Getting started

Requires Node.js 20+ and pnpm.

```sh
pnpm install
pnpm dev
```

Environment variable (name only), set in `.env.local`:

- `RAPIDAPI_KEY`: RapidAPI key for the search and download service

Other commands:

```sh
pnpm lint
pnpm build
pnpm start
```

## Project structure

- `app/`: pages (`search`, `download`, `downloads`, `history`), `actions/search.ts`, `api/download/route.ts`
- `components/`: layout, search and theme components
- `hooks/`, `lib/`: local storage hooks and download history helpers

## Deployment

Deployed on Vercel. Set `RAPIDAPI_KEY` in the project environment variables.
