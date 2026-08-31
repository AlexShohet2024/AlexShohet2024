## Hi, I'm @AlexShohet2024

I'm interested in building wearable applications that help improve recovery
outcomes for people with addiction and mental health conditions.

### Current focus

- Learning how to connect Zepp OS wearable applications to a companion
  application.
- Exploring Zepp OS integration patterns for recovery-focused health workflows.
- Looking to collaborate with people who have experience in wearable app
  development, Zepp OS, or recovery technology.

### Repository status

This is the `AlexShohet2024` GitHub profile repository. Its tracked technical
surface on `main` is limited to this profile `README.md`.

Verified against the current tree (`36e628f` on `main`, Aug 31 2026):

| Present | Not present |
| --- | --- |
| Profile `README.md` | Application or wearable source code |
| GitHub profile HTML comment | Package manifests, build configs, or lockfiles |
| | Tests, CI workflows (`.github/`), or linters |
| | Public APIs, SDKs, or deployment configs |
| | Operational runbooks or troubleshooting guides |

Because there is no executable project here, there are no verified install,
build, test, lint, release, or troubleshooting commands to document in this
repository.

Engineering documentation for product code should live next to that code in
the application repository that owns the implementation—not in this profile
repo.

### Related public repositories

Other public repositories under `@AlexShohet2024` (separate trees; not part of
this profile repo). Details below were verified against public GitHub contents
on Aug 31 2026. Related-repo last pushes are unchanged since the last docs
pass: `memorable` 2026-05-31, `la-ruche-financials` 2026-04-03. No Zepp OS
code in either tree.

#### [`memorable`](https://github.com/AlexShohet2024/memorable)

Memorable Men's Retreat 2026 companion stack (Villa Maria Del Mar, Santa Cruz,
May 29–31 2026). Live web app: [mmr.beora.ai](https://mmr.beora.ai). Telegram
bot: [t.me/memorableretreat_bot](https://t.me/memorableretreat_bot). Root README
is a one-line stub; `web/README.md` is still Vite template boilerplate. Use the
source below until that repo grows its own docs.

| Area | Verified surface |
| --- | --- |
| `bot/` | Node.js Telegram bot (`grammY` + `@anthropic-ai/sdk` + `node-fetch`). `npm start` → `node index.js`. Entry: `bot/index.js`. Model: `claude-haiku-4-5-20251001` (`max_tokens` 500). |
| `web/` | React 19 + Vite site. Scripts: `dev`, `build`, `lint`, `preview`. No Netlify proxy in `vite.config.js`. |
| Deploy | `web/netlify.toml` builds with `npm run build`, publishes `dist`, functions in `netlify/functions`. |

**Bot intent:** recovery-aware retreat assistant (AA cultural framing, HALT
detection, sobriety-milestone recognition, 12-step explanations) plus schedule,
venue, weather, and directory helpers. Structured logs are JSON lines
`{ ts, cat, sub }`. Runtime is grammY long polling (`bot.start()` at the end of
`bot/index.js`); there is no webhook path. Keep the Node process running.

**Bot commands (from `bot/index.js`):** `/start`, `/help`, `/schedule`,
`/step [1-12]`, `/weather`, `/venue`, `/aa`, `/reflection`, `/directory`, plus
free-text classification for schedule / contact / venue / AA / HALT / milestone
topics. `/step` without 1–12 replies with a usage hint.

**Bot environment variables (names only):**

- `TELEGRAM_BOT_TOKEN`
- `ANTHROPIC_API_KEY`
- `SCHEDULE_ICS_URL`
- `OPENWEATHER_API_KEY`
- `SHEETS_API_KEY`
- `SHEETS_SPREADSHEET_ID`

**Web environment variables (names only):**

- `VITE_SCHEDULE_ICS_URL` — Netlify `calendar` function
- `VITE_SHEETS_API_KEY` + `VITE_SHEETS_SPREADSHEET_ID` — Netlify `contacts` function
- `VITE_OPENWEATHER_API_KEY` — client `WeatherWidget` (not the bot key)

**Web Netlify functions:**

- `calendar.js` — proxies ICS from `VITE_SCHEDULE_ICS_URL`; 500 if unset
- `contacts.js` — reads Google Sheets `A:F` and returns opted-in rows; 500 if
  key/id missing or JSON parse fails

**Web UI:** client-side page state in `web/src/App.jsx` (not React Router).
Tabs: schedule, venue (gallery / history / rooms / rules), directory, area
guide, emergency. Guest-facing venue/wifi/contact copy lives in
`web/src/data/static.js` — keep secrets and personal numbers out of this
profile README.

##### Developer pitfalls (verified against source)

- **Bot `.env` is never loaded.** `bot/index.js` reads `process.env` only.
  There is no `dotenv` dependency. Root and `bot/.env` are gitignored, but
  `npm start` will not pick them up. Export vars in the process environment
  (or the host's secret store). Missing `TELEGRAM_BOT_TOKEN` fails at
  `new Bot(...)` on process start, before any command handler runs.
- **Local Vite does not serve functions.** `web/vite.config.js` has no proxy.
  `npm run dev` cannot satisfy `/.netlify/functions/calendar` or
  `/.netlify/functions/contacts`. Schedule and directory need Netlify Dev (or
  equivalent) plus the `VITE_*` vars. `useICS` checks `r.ok` and sets
  `error: "fetch_failed"` on a 404/500. `DirectoryPage` does **not** check
  `r.ok`: a JSON 500 from `contacts` (`{ error: "Missing config" }`) becomes
  an empty directory ("No contacts yet"), while non-JSON Vite 404s hit
  `.catch` and show the load warning.
- **Function env vs client env.** `calendar.js` / `contacts.js` read
  `process.env.VITE_*`. Production needs those names set as Netlify site
  environment variables (then a rebuild). A `web/.env.local` file is enough
  for Vite client replacement, not for deployed functions. Restrict Sheets /
  ICS keys as server secrets; do not treat the `VITE_` prefix as "client only."
- **Weather key is public in the bundle.** `WeatherWidget.jsx` inlines
  `import.meta.env.VITE_OPENWEATHER_API_KEY` at `vite build`. Changing the
  Netlify env var without rebuilding leaves the old key in `dist`. Restrict
  that key by HTTP referrer. The widget returns `null` if the key is unset.
  Bot `/weather` does not guard a missing `OPENWEATHER_API_KEY` (it calls
  OpenWeather with `appid=undefined` and may reply "Weather unavailable").
- **Directory sheet contract.** Both bot and `contacts.js` use range `A:F`,
  skip the header row, keep rows whose column F contains `"yes"`
  (case-insensitive), and map A–E → `room`, `name`, `email`, `phone`, `city`.
  Rows without a name are dropped. Missing sheet env vars: bot `/directory`
  replies "No contacts loaded yet."; the function returns 500.
- **Two ICS parsers.** Bot splits on `BEGIN:VEVENT` and regexes
  `SUMMARY`/`DTSTART`. Non-`Z` timestamps are forced to PDT (`-07:00`). Web
  uses `ical.js` after the Netlify proxy. Empty bot schedule → "Could not load
  schedule. Check https://mmr.beora.ai". Missing ICS URL → calendar function
  500 (`No ICS URL configured`). The proxy does not check the upstream HTTP
  status; a 404 body is still returned as `200 text/calendar`, and `useICS`
  then fails parse → `fetch_failed`.
- **Weather is hardcoded to Santa Cruz.** Bot and widget use
  OpenWeather `lat=36.9741&lon=-122.0308`, imperial units. The widget only
  buckets forecast labels `May 29` / `May 30` / `May 31` (no `timeZone`
  option, so the label follows the browser locale). After that weekend the
  three-day forecast row stays empty even when current conditions render.
  Bot `/weather` instead prints the first four distinct forecast days from
  the 5-day API.
- **Timezone.** Display formatting uses `America/Los_Angeles` throughout
  the bot and schedule page. The weather widget forecast labels do not.
- **No tests or CI** in `memorable`. `.env` files are gitignored
  (`bot/.env`, `web/.env.local`).

Document full local setup, secrets provisioning, and runbooks in `memorable`
next to the code that needs them—not here.

#### [`la-ruche-financials`](https://github.com/AlexShohet2024/la-ruche-financials)

Browser-based La Ruche financial model as a single-file HTML app (`index.html`).
Live at
[alexshohet2024.github.io/la-ruche-financials](https://alexshohet2024.github.io/la-ruche-financials).
That repository already has a substantive README (seven tabs, default
assumptions, how to change slider defaults, GitHub Pages republish in
60–90 seconds). Prefer updating docs there if the model changes. No build
step, no package manager, no server.

Neither related repository currently contains Zepp OS wearable integration
code. When that work is published, document setup, architecture, interfaces,
and operations in the application repo that owns the implementation.

### Documentation checklist for future code

When application or wearable-integration code is added (here or in a dedicated
repo), keep documentation close to the implementation and cover:

- **Setup:** required SDKs (including Zepp OS tooling if applicable), local
  tools, credentials, environment variables, and supported development
  environments.
- **Architecture:** how the wearable app, companion app or backend, data sync,
  authentication, and pairing flows fit together.
- **Developer workflows:** exact commands for installing dependencies, running
  tests, building artifacts, linting, and preparing releases.
- **Public interfaces:** API contracts, example requests and responses, data
  schemas, permissions, and compatibility constraints.
- **Operations:** deployment steps, monitoring entry points, rollback guidance,
  and owner contacts for production incidents.
- **Troubleshooting:** common device connection, permissions, sync,
  certificate, API connectivity, and logging issues with concrete diagnostics.

Do not invent commands or behaviors—verify each item against source before
publishing it.

### Contact

- Telegram: `@Alexshohet`
- Pronouns: he
- Fun fact: I've been in recovery for a long time.

<!---
AlexShohet2024/AlexShohet2024 is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
