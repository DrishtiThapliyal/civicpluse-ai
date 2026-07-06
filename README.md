# CivicPulse AI

AI-powered community issue reporter built for the **"AI for Better Living and Smarter Communities"** challenge.

Citizens describe a local civic problem in plain language. Gemini AI classifies the category and urgency, drafts a ready-to-submit formal complaint, and routes it to the right department. A live community dashboard auto-prioritizes issues by urgency so administrators can act on what matters most, faster.

## Tech
Single-file static app — vanilla HTML/CSS/JS + Tailwind (CDN) + Google Gemini API. No backend, no build step.

## Run locally
Just open `index.html` in a browser. Paste your free Gemini API key (get one at https://aistudio.google.com/app/apikey) — it's saved only in your browser's localStorage, never sent anywhere else.

## Deploy (fastest path — Vercel)
1. Push this folder to a new GitHub repo.
2. Go to https://vercel.com/new, import the repo, click Deploy (no config needed — it's static).
3. Copy the live URL.

## Deploy (alternative — Netlify drag & drop)
Go to https://app.netlify.com/drop and drag the folder in. Done in 10 seconds.
