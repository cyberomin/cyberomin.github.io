# Copyblogger-Style Jekyll Blog Template

A clean, editorial-first Jekyll theme designed for GitHub Pages.

## Run Locally with Docker Compose

1. Extract the folder and open a terminal inside it.
2. Start the local Jekyll server with LiveReload:
   ```bash
   docker compose up
   ```
3. Open **http://localhost:4000** in your browser.
4. Stop the server with `Ctrl+C` (or `docker compose down`).

## Deploy to GitHub Pages

1. Push this folder's contents to the root of a GitHub repository.
2. Edit `_config.yml` with your site title, author details, and `url` / `baseurl`.
3. Go to **Settings -> Pages** in GitHub and deploy from your `main` branch (`/ (root)`).
