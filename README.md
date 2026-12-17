# My Story

**Plan your life. Create your story.**

My Story is a private, multi-user personal life planner: real accounts with email verification and password reset, a personal dashboard, daily/weekly/monthly planning, habits and routines, projects and notes, vision and goals, self-care trackers, lifestyle organisers and journal pages.

Built with React 19, TypeScript, Vite and Lucide icons. The app runs locally on Express 5 + SQLite (`node:sqlite`) and is deployed on Cloudflare Workers with D1, R2 and static assets through Sites.

## Live site

- Production: **https://my-story-sptqe8.freebuff.site**
- Preview: https://my-story-sptqe8-preview.freebuff.site
- Site ID: `741bd200-4420-4bac-8353-da845fda8214` (also in `sites.json`)

## Run locally

```bash
npm install
npm run build
npm start
```

Open **http://127.0.0.1:8787**.

For hot-reload development:

```bash
npm run dev
```

This starts the API on `127.0.0.1:8787` and Vite on `127.0.0.1:5173`; open the Vite URL. The Vite proxy forwards `/api` and `/uploads` to the API.

Every account is private. Register with your own name, email, username and password to start your own planner.

## Accounts and security

- Registration asks for Full Name, Email Address, Username, Password and Confirm Password, with show/hide password toggles and inline validation.
- Login accepts email or username, has Remember Me (30 days instead of 1 day), Forgot Password and a Create New Account link.
- New accounts must verify their email before signing in. Verification links work for 24 hours. Reset links work for 1 hour, are single-use, and end all existing sessions.
- Passwords are hashed with scrypt in the local server and PBKDF2-SHA-256 (100,000 iterations) in the Cloudflare Worker. Plain passwords are never stored.
- Sessions use a random token in an HttpOnly, SameSite=Lax cookie (plus Secure on HTTPS); only a hash of the token is stored in the database.
- Auth and login attempts are rate-limited.
- Every planner record, state document and uploaded image belongs to one user. Another signed-in user gets a 404 for images they do not own, and signed-out visitors get 401 on private routes.
- Dashboard, planner pages and API routes are protected; signed-out visitors are sent to `/login`.
- **Start fresh** in the sidebar clears the signed-in user's planner to a clean starter kit while keeping the account.

### Email delivery (verification and password reset)

Email is sent through the optional [Resend](https://resend.com) HTTP API when these environment variables (or Worker secrets) are set:

| Variable | Purpose |
| --- | --- |
| `RESEND_API_KEY` | Resend API key. Without it, no real email is sent. |
| `MAIL_FROM` | Verified sender, e.g. `My Story <hello@yourdomain.com>`. Defaults to Resend's onboarding sender. |
| `APP_URL` | Public base URL used in email links. Defaults to the request origin. |
| `EXPOSE_DEV_LINKS=1` | Also show reset links on screen on a public server. Use only for private testing. |

Fallback when no Resend key is configured:

- Local/development: verification and reset links are shown in the app as "Local preview link" buttons. Links are also logged in the server console.
- Public deployment: verification links are shown in the app so new users can finish sign-up without an email service. Password reset links are **not** shown on the public site (that would let anyone reset another person's password); forgot-password explains that email is not configured yet. Add `RESEND_API_KEY` and `MAIL_FROM` to Sites secrets to enable real verification and password reset emails.

### Other local settings

| Variable | Purpose |
| --- | --- |
| `MY_STORY_PORT` | Local server port (default `8787`). |
| `MY_STORY_HOST` | Bind address (default `127.0.0.1`). |
| `NODE_ENV=production` | Marks the local session cookie `Secure` and hides dev reset links; use only behind HTTPS. |
| `DATA_DIR` | Folder for the SQLite database and uploads (default `data/`). |

Do not commit `.env` files, API keys or real password values.

## Typography and design

- **Headings:** Libre Bodoni (400–700, with italics), loaded from Google Fonts in `index.html`.
- **Body text, forms, buttons and numbers:** Inter (400–700).
- **Pastel palette:** Sage Green `#A8B5A0`, Lavender `#C5B6D9`, Butter Yellow `#F4D98B`, Dusty Pink `#E8BFC4`, Baby Blue `#B9D5E8`, Peach `#F5D5C2`, Warm Beige `#EDE0D7`, Cream `#FFF8F0`, White `#FFFFFF`.
- **Category colour themes:** Productivity uses Sage Green, Vision uses Lavender, Self-Care uses Dusty Pink, Lifestyle uses Butter Yellow and Peach, and My Space uses Baby Blue and Cream. Dashboard and account pages use a soft pink, lavender and butter blend.
- **Design:** dreamy Pinterest-inspired pastel cards, cream canvas with soft colour glows, gentle glass surfaces, delicate borders, large rounded corners, soft shadows, smooth hover and page animations, and category-tinted headings, buttons, calendars and progress trackers.
- CSS files: `src/styles/base.css` holds the tokens and primitives; `src/styles/pinterest.css` adds the full pastel theme layer for every page and component. Old dark rules in `dashboard.css`, `pages.css`, `selfcare.css`, `auth.css` and `responsive.css` were remapped to light surfaces and dark plum ink.
- Without Google Fonts, headings fall back to Palatino/Georgia and body text to system UI fonts. No local font files are needed.

## Android app

- An installable Android app is in `android-app/`. It wraps the live site in a secure WebView, so login, accounts, the database and saved data are the same as the website.
- Built APK: `android-app/MyStory.apk` (package `com.mystory.planner`, supports Android 7.0 and newer).
- Custom pastel app icon, adaptive icon, splash screen and an in-app loading splash are included. Photos can be chosen for uploads from the phone.
- Source code and full build steps: `android-app/README.md`. The APK is signed with a local debug key for personal sideloading. No Google Play Console or paid tools are needed.

## Progressive Web App (PWA)

- My Story is a fully installable PWA. Open the public link in a phone browser and tap **Install My Story App** (or use the browser menu → Add to Home Screen).
- Manifest: `public/manifest.webmanifest`. Service worker: `public/sw.js`. Icons: `public/icons/`.
- After install, My Story opens in standalone mode with its own icon, splash screen and theme colour.
- An **Install My Story App** button and a **Share My Story** button appear on the login page and in the app top bar. iPhone users get an on-screen guide for adding to the home screen.
- No APK download or Google Play Store is required.

## What is included

- **Dashboard** — personalised welcome, date and clock, daily tasks, calendar, upcoming events, habit progress, goals, projects, quick note, weekly chart and favourite quote.
- **Productivity** — Daily Planner, Weekly Planner, Monthly Planner, Habit Tracker, Routines, Projects, Notes and Monthly Reset.
- **Vision** — My Year, Vision Board (private image uploads), Goals with milestones, Bucket List, Future Self and Achievements.
- **Self-Care** — Challenges, Workouts, Meal Planner with groceries and favourites, Skincare Routine, Water Tracker, Sleep Tracker and Mood Tracker.
- **Lifestyle** — Money Manager, Savings Tracker with goals and deposit/withdraw history, Reading Library, Learning Tracker, Travel Planner, Household and People.
- **My Space** — Personal Journal, Gratitude Journal, Memories with photos, Reflections, Favourite Quotes and Ideas.

Every page supports create, edit and delete, search/filtering, empty states, confirmations, validation and autosave. Images are resized in the browser before private upload.

## Data storage

- **Local:** SQLite database at `data/mystory.sqlite`; uploaded images in `data/uploads/`. Back up the whole `data/` folder. It is excluded from git by `.gitignore`.
- **Public deployment:** Cloudflare D1 (`DB`) stores users, sessions, tokens, each user's planner state and upload ownership; Cloudflare R2 (`FILES`) stores private images. The Worker creates its tables on first use.

## Worker and deployment

- `worker/index.mjs` — Cloudflare Worker serving `/api/*` and `/uploads/*` with the same API contract as the local server, plus static assets via `env.ASSETS`.
- `sites.manifest.json` — Sites deploy manifest (entrypoint, ES modules, `dist` assets, SPA fallback).
- `sites.json` — Sites site ID and URLs.
- `wrangler.toml` — local Wrangler config for testing the Worker with local D1/R2 stand-ins (`npx wrangler dev --port 8794`).

Sites storage bindings: D1 `DB` and R2 `FILES` for both `preview` and `production`.
"# MyStory" 
