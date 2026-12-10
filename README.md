# PF Ready (prototype)

Static page (`index.html`) + one serverless function (`api/plan.js`) that calls the Anthropic API.
The API key is only ever read from the `ANTHROPIC_API_KEY` environment variable on the server. It is never in the page.

## Deploy on Vercel (about 5 minutes)
1. Put this folder in a new GitHub repo (or use `npx vercel` in this folder).
2. vercel.com -> Add New -> Project -> import the repo -> Deploy.
3. Project -> Settings -> Environment Variables -> add `ANTHROPIC_API_KEY` (your key). Redeploy.
4. Open the URL in a private window. Pick a demo case, tap "Check my claim", confirm the footer does NOT say "AI is unavailable".
5. In the Anthropic Console, set a monthly spend limit on that key.
