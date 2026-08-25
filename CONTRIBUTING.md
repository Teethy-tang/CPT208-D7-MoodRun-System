# Contributing to MoodRun

MoodRun is currently a solo, pre-alpha project. The workflow is intentionally small and can grow when more contributors join.

## Local setup

Use Node.js 22.12 or newer and npm 10 or newer.

```bash
npm ci
cp .env.example .env.local
npm run dev
```

Run the required checks before opening a pull request:

```bash
npm run check
```

Run `npm run audit` manually before a release or when dependencies change.

## Simple workflow

`main` is the deployable product line. The `archive/coursework-demo` branch and `coursework-v1.0.0` tag are historical snapshots and must not receive product work.

For each change:

1. Create a short-lived branch such as `feat/mood-confirmation` or `fix/crisis-flow`.
2. Make one focused change.
3. Run `npm run check` and manually test the affected flow.
4. Open a pull request and merge it after the `Build` check passes.
5. Delete the short-lived branch after merging.

Update the README or relevant document when setup, architecture, privacy, safety, or user-visible behaviour changes.

## Product safety

- Treat mood text, health-adjacent signals, location, and run history as sensitive.
- Never commit secrets, real mood entries, or real location traces.
- Keep model-provider secrets out of browser code.
- Preserve user confirmation for inferred mood and keep deterministic safety rules outside the model.
- Do not make medical or clinical claims.

Report vulnerabilities privately by following [SECURITY.md](./SECURITY.md), not through a public issue.
