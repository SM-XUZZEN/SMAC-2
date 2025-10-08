KWANGYA SMAC 2.0 — Local & Hosting Guide

This repository contains a browser-first prototype of KWANGYA SMAC 2.0 (login UI, particle animations, basic dashboard and comment analyzer). This README explains how to run locally and common hosting options (GitHub Pages, Vercel, Netlify).

Quick start (local)

1. Start a simple static server (Node required):

   # from project root

   node -e "require('./serve_simple.js');"

   # or use the included script if present

   node serve_simple.js

2. Open http://localhost:8080/ in your browser.

Proxy server (optional, for URL analysis)

To enable the local proxy used for URL analysis (dev only):

node proxy_server.js

Hosting options

- GitHub Pages: push to GitHub and enable Pages from the gh-pages branch or use the Action included in .github/workflows/deploy.yml to publish to gh-pages on push to main.
- Vercel: import repo and set build command to "echo 'no build'" (static). Set root to '/'.
- Netlify: drag-and-drop the repository root into Netlify or connect the GitHub repo and deploy from the root.

Security notes

The proxy proxy_server.js is a simple development tool. Do not expose it publicly without authentication and rate limits.

If you want me to deploy this to a specific host (Vercel/Netlify/GitHub Pages) I can add the necessary configuration and optionally create a small CI job.
