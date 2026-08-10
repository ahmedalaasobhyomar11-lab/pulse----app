# Pulse — deploy as a website

## What changed from the preview
- Data now saves in the visitor's own browser (localStorage) instead of this chat's storage.
- The AI reflection is optional: if you don't set up a backend, it shows a supportive
  pre-written line instead of a live AI response (see "Add real AI reflections" below).
  This is intentional — an API key can't safely live in browser code, since anyone could
  view it and rack up charges on your account.

## Deploy in 10 minutes (Netlify, no coding)

1. **Install Node.js** if you don't have it: https://nodejs.org (LTS version).
2. Open a terminal in this `pulse-app` folder and run:
   ```
   npm install
   npm run build
   ```
   This creates a `dist` folder — that's your finished website.
3. Go to https://app.netlify.com/drop
4. Drag the `dist` folder onto the page.
5. Done — Netlify gives you a live URL immediately (e.g. `pulse-xyz.netlify.app`).
   You can add a custom domain for free in Site settings → Domain management.

## Alternative: Vercel (if you want GitHub-based auto-deploys)
1. Push this folder to a GitHub repo.
2. Go to https://vercel.com/new, import the repo.
3. Vercel auto-detects Vite and deploys on every push.

## Add real AI reflections (optional, later)
Right now reflections are pre-written, not AI-generated — safe by default.
To make them AI-powered:
1. Create a small serverless function (Vercel/Netlify Functions both work free)
   that holds your Anthropic API key server-side and calls the Messages API.
2. Set `VITE_REFLECTION_API_URL` in a `.env` file to that function's URL.
3. Rebuild (`npm run build`) and redeploy.
Happy to write that serverless function for you when you're ready.

## Before real people use this
- Add a privacy policy — required for anything touching mood/mental health data.
  Say plainly what's stored (mood, tags, notes), where (their own browser only, right
  now), and that it's not a substitute for professional care.
- Consider a visible note that this isn't a crisis service, with local crisis line info.
