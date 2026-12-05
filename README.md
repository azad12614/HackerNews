# Hacker News Clone

A Hacker News front page built with TypeScript, Vite and Tailwind CSS. It uses no UI framework.

**Live:** https://azad12614.github.io/HackerNews/

## Features

- Sections: news, new, ask, show and jobs
- "More" shows the next page of stories
- Story links, domains, points, authors and comment counts
- The "past" and "comments" sections show a notice, because the API has no data for them
- The search box is visual only

Data comes from the [HNPWA API](https://api.hnpwa.com/v0/news/1.json).

## Run it locally

You need [Bun](https://bun.sh).

1. Install the dependencies:

   ```bash
   bun install
   ```

2. Create `.env.local` with the API address. Without it, the story list stays empty.

   ```
   VITE_API_URL=https://api.hnpwa.com/v0/
   ```

3. Start the dev server:

   ```bash
   bun run dev
   ```

4. Open http://localhost:5173.

## Build

```bash
bun run build
```

## Deploy

A push to `main` runs `.github/workflows/static.yml`. It builds the app and publishes `dist` to GitHub Pages.
