# MoodRun

[![CI](https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/actions/workflows/ci.yml/badge.svg)](https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/actions/workflows/ci.yml)
[![Deploy GitHub Pages](https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/actions/workflows/deploy-pages.yml)
[![Coursework snapshot](https://img.shields.io/badge/archive-coursework--v1.0.0-6f42c1)](https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/releases/tag/coursework-v1.0.0)

MoodRun is a mood-aware running companion that helps people check in with how they feel, choose an appropriate activity, and reflect after moving.

The repository is now in **pre-alpha product development**. Its original CPT208 coursework demonstration has been preserved unchanged on [`archive/coursework-demo`](https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/tree/archive/coursework-demo) and as the [`coursework-v1.0.0`](https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/releases/tag/coursework-v1.0.0) release.

> [!IMPORTANT]
> MoodRun is not a medical device, diagnostic service, crisis service, or substitute for professional care. The current mood assistant is an experimental local classifier. Safety handling and model-assisted analysis are active product workstreams.

## Product direction

MoodRun is being rebuilt around four principles:

- **User agency:** the system suggests; the user confirms or corrects.
- **Safety before engagement:** risk signals override normal running recommendations.
- **Privacy by default:** mood text and location data are treated as sensitive.
- **Replaceable infrastructure:** web, mobile, backend, and model providers should evolve independently.

The current build includes mood check-in, mood-based plans, route setup, live run feedback, meditation, voice assistance, local profile data, and run history. Several flows still contain prototype assumptions and should not yet be treated as production-ready.

## Current status

| Area | Status | Next product milestone |
| --- | --- | --- |
| Web experience | Functional prototype | Modularise the DOM-heavy controller and improve accessibility |
| Mood analysis | Local rule-based classifier | Add a safety gate and provider-neutral model gateway |
| Run planning | Mood-to-plan prototype | Validate recommendations and separate policy from presentation |
| Maps and tracking | Browser GPS + AMap | Harden permissions, errors, route quality, and data handling |
| Persistence | Browser `localStorage` | Define accounts, sync, export, deletion, and retention policies |
| Mobile delivery | Installable web experience | Evaluate Capacitor first, then native requirements |
| Quality | Build/type checks | Add unit, integration, and end-to-end test suites |

See the [product roadmap](./ROADMAP.md), [architecture overview](./docs/architecture/overview.md), and [mood-analysis design](./docs/mood-analysis/README.md).

## Tech stack

- Vue 3, TypeScript, Vite, Vue Router, and Pinia
- AMap Web SDK and the Browser Geolocation API
- Browser Speech APIs where supported
- Local browser persistence for the current prototype
- GitHub Actions and GitHub Pages

## Quick start

Requirements:

- Node.js 22.12 or newer
- npm 10 or newer

Install and run:

```bash
npm ci
cp .env.example .env.local
npm run dev
```

On PowerShell, create the environment file with:

```powershell
Copy-Item .env.example .env.local
```

Available checks:

```bash
npm run typecheck
npm run build
npm run check
npm run audit
npm run preview
```

`npm run check` is the routine pre-merge check. `npm run audit` is a manual dependency review to run when dependencies change and before a release.

## Environment variables

The current map implementation uses public browser credentials:

```dotenv
VITE_AMAP_KEY=your_amap_web_key
VITE_AMAP_SECURITY_CODE=your_amap_security_code
```

Copy `.env.example` to `.env.local`. Never commit real credentials. Variables prefixed with `VITE_` are bundled into client code and **must not** contain server secrets or large-model API keys.

For GitHub Pages, configure these repository secrets:

- `VITE_AMAP_KEY`
- `VITE_AMAP_SECURITY_CODE`

## Repository map

```text
.
|-- .github/                 # CI, deployment, pull-request template
|-- docs/                    # Architecture, decisions, product specifications
|-- public/                  # Static application and audio assets
|-- src/
|   |-- app/                 # App composition, router, store, legacy controller
|   |-- features/            # Mood, run, profile, meditation, and voice features
|   |-- pages/               # Route-level Vue pages
|   |-- services/            # Storage and UI services
|   `-- types/               # Shared application types
|-- CHANGELOG.md
|-- CONTRIBUTING.md
|-- ROADMAP.md
`-- SECURITY.md
```

The codebase remains a single web package for now. A future move to `apps/web`, `apps/mobile`, `services/api`, and shared packages will happen only when the backend or mobile client exists; the repository will not be reorganised speculatively.

## Development workflow

`main` is the product line and should remain deployable. For now, the solo workflow is deliberately small: create a short-lived branch, open a pull request, and merge after the `Build` check passes. Do not develop directly on the archived coursework branch.

Read [CONTRIBUTING.md](./CONTRIBUTING.md) before making a change. Security-sensitive findings should follow [SECURITY.md](./SECURITY.md), not a public issue.

## Privacy and safety

Mood text, health-adjacent signals, precise location, and movement history can be sensitive. New work must minimise collection, avoid logging raw mood text by default, keep API keys on the server, and provide explicit failure and deletion behaviour.

The planned model-assisted mood system uses deterministic safety rules, structured model output, schema validation, user confirmation, and a deterministic running-policy layer. A large language model will not be the sole safety gate or make medical claims.

## Coursework archive

The course submission is intentionally separated from ongoing product development:

- Branch: [`archive/coursework-demo`](https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/tree/archive/coursework-demo)
- Immutable tag: [`coursework-v1.0.0`](https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/tree/coursework-v1.0.0)
- Release: [`MoodRun Coursework Demo v1.0.0`](https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/releases/tag/coursework-v1.0.0)
- Coursework notes: [docs/coursework/README.md](./docs/coursework/README.md)

## License

No open-source license has been selected yet. Until a license is added, the repository is source-available for review but no permission to copy, modify, or redistribute is granted. Selecting the long-term product license is tracked in the roadmap.
