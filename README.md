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

Verified against the current tree (`36e628f` on `main`, Aug 10 2026):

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
on Aug 10 2026.

#### [`memorable`](https://github.com/AlexShohet2024/memorable)

Memorable Men's Retreat 2026 companion stack. Root README is currently a
one-line stub; use the package manifests and source below until that repo
grows its own docs.

| Area | Verified surface |
| --- | --- |
| `bot/` | Node.js Telegram bot (`grammY` + `@anthropic-ai/sdk`). `npm start` → `node index.js`. Entry: `bot/index.js`. |
| `web/` | React 19 + Vite site with Netlify Functions. Scripts: `dev`, `build`, `lint`, `preview`. |
| Deploy | `web/netlify.toml` builds with `npm run build`, publishes `dist`, functions in `netlify/functions`. |

**Bot intent:** recovery-aware retreat assistant (AA cultural framing, HALT
detection, sobriety-milestone recognition, 12-step explanations) plus schedule,
venue, weather, and directory helpers.

**Bot commands (from `bot/index.js`):** `/start`, `/help`, `/schedule`,
`/step [1-12]`, `/weather`, `/venue`, `/aa`, `/reflection`, `/directory`, plus
free-text classification for schedule / contact / venue / AA / HALT / milestone
topics.

**Bot environment variables (names only):**

- `TELEGRAM_BOT_TOKEN`
- `ANTHROPIC_API_KEY`
- `SCHEDULE_ICS_URL`
- `OPENWEATHER_API_KEY`
- `SHEETS_API_KEY`
- `SHEETS_SPREADSHEET_ID`

**Web Netlify functions:**

- `calendar.js` — proxies ICS from `VITE_SCHEDULE_ICS_URL`
- `contacts.js` — reads a Google Sheet via `VITE_SHEETS_API_KEY` +
  `VITE_SHEETS_SPREADSHEET_ID` and returns opted-in directory rows

**Web UI modules under `web/src/components/`:** schedule, venue (gallery /
history / rooms / rules tabs), directory, area guide, emergency, weather
widget.

Neither package documents full local setup, secrets provisioning, or runbooks
yet. Add those in `memorable` next to the code that needs them.

#### [`la-ruche-financials`](https://github.com/AlexShohet2024/la-ruche-financials)

Browser-based La Ruche financial model as a single-file HTML app (`index.html`).
Live at
[alexshohet2024.github.io/la-ruche-financials](https://alexshohet2024.github.io/la-ruche-financials).
That repository already has a substantive README (tabs, assumptions, outputs);
prefer updating docs there if the model changes.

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
