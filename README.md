# Football AI Pro — Starter Project

## Features
- Pre-match fixture lookup by date and optional league ID
- Vercel serverless proxy keeps the API key off the browser
- Responsive Bengali-first dark UI
- Starter analysis utilities for goal rates, Poisson estimates, fair odds and expected value

## Deploy (Android-friendly)
1. Create a new GitHub repository.
2. Extract this ZIP on a computer, or use a ZIP/file manager on Android.
3. Upload the *contents* of this folder to the repository root (not the ZIP itself).
4. Import the repository into Vercel.
5. In Vercel → Settings → Environment Variables, add `API_FOOTBALL_KEY` with your API-Football key.
6. Redeploy the project.

## Important limitations
This is a starter scaffold, not a complete or validated prediction model. The current UI retrieves fixtures; team-level recent-form integration, injuries, xG, lineups, corners, bookmaker odds and robust model calibration still need implementation. The helper functions in `src/analysis/metrics.js` are foundations only and are not yet wired to a full match workflow. Never treat outputs as guaranteed results.

The API route is a Vercel serverless function. `npm run dev` with plain Vite does not run the `/api` function locally unless you add a local serverless-function setup.

## Local build
`npm install`
`npm run build`

API-Football plan limits and provider terms apply. Do not commit API keys to GitHub.
