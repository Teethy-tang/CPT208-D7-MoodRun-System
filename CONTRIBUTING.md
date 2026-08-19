# Contributing to MoodRun

MoodRun is moving from a coursework prototype to a small, usable product. Changes should improve that transition without hiding current limitations or weakening privacy and safety.

## Before starting

1. Search the roadmap and existing issues.
2. Open an issue before a large architectural, data, safety, or user-flow change.
3. Keep one pull request focused on one outcome.

Security vulnerabilities must follow [SECURITY.md](./SECURITY.md). Do not open a public issue for them.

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

## Branches and commits

`main` is the deployable product line. The `archive/coursework-demo` branch and `coursework-v1.0.0` tag are historical snapshots and must not receive product work.

Use a short-lived branch with a descriptive prefix:

- `feat/` for product capabilities
- `fix/` for defects
- `refactor/` for behaviour-preserving restructuring
- `docs/` for documentation
- `chore/` for tooling and maintenance

Write a concise imperative commit subject, for example `Add mood-analysis safety gate`.

## Pull requests

A pull request should explain:

- the user or developer problem;
- the chosen solution and important trade-offs;
- privacy, safety, and migration impact;
- the checks and manual flows used for validation;
- intentionally deferred work.

UI changes should include privacy-safe before/after evidence. Do not attach real mood entries, GPS traces, API keys, or account data.

## Product engineering expectations

- Keep model and map credentials out of client code unless they are explicitly public browser credentials.
- Treat mood text, health-adjacent signals, location, and run history as sensitive.
- Add a failure path for permissions, network calls, and third-party services.
- Preserve user confirmation for inferred emotional state.
- Do not make medical or clinical claims.
- Do not allow a model response to bypass deterministic safety policy.
- Prefer small modules with explicit domain types over adding more responsibilities to `src/app/controller.ts`.

## Documentation

Update documentation in the same pull request when changing:

- public configuration or environment variables;
- repository workflow or branch policy;
- architecture or data flow;
- user-visible safety or privacy behaviour;
- deployment requirements.

Architecture decisions with long-term consequences should be recorded in `docs/decisions/` using the existing ADR format.
