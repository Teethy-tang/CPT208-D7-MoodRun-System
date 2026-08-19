# MoodRun Product Roadmap

This roadmap expresses order and release gates, not fixed delivery dates. Issues and pull requests should link back to the relevant outcome.

## P0 — Product foundation and safety

- [x] Preserve the coursework demo as a branch, tag, and release.
- [x] Add CI, contribution workflow, ownership, issue forms, and repository policies.
- [ ] Handle the existing `supportLevel: crisis` signal before any normal running recommendation.
- [ ] Replace percentage-like mood certainty with calibrated confidence bands.
- [ ] Add tests for crisis language, negation, quotations, mixed mood, and uncertain input.
- [ ] Select and document an open-source license.
- [x] Resolve the dependency advisories present at repository-foundation time.

Exit gate: the main flow cannot recommend a normal run after a crisis signal, and every pull request receives an automated build result.

## P1 — Modular web product

- [ ] Split the DOM-heavy application controller into typed feature services and Vue components.
- [ ] Define stable mood, plan, route, run-session, reflection, and user-preference domains.
- [ ] Add unit tests for policy and storage modules.
- [ ] Add Playwright coverage for the critical check-in-to-summary journey.
- [ ] Complete keyboard, screen-reader, reduced-motion, colour-contrast, and permission-denied flows.
- [ ] Establish error reporting without collecting raw mood or location content.

Exit gate: core flows are testable without a real map, GPS sensor, speech API, or model provider.

## P2 — Model-assisted mood analysis

- [ ] Add a server-side MoodRun API; never ship model-provider keys to clients.
- [ ] Implement a provider-neutral `MoodAnalysisProvider` contract.
- [ ] Keep deterministic safety detection and running policy outside the model.
- [ ] Validate structured responses and support `uncertain` as a first-class result.
- [ ] Build an anonymised, bilingual evaluation set and compare at least two providers.
- [ ] Add quotas, timeouts, cost limits, provider fallback, and a rule-based offline fallback.
- [ ] Add explicit user confirmation and correction feedback.

Exit gate: the selected provider meets agreed safety, validity, latency, cost, and user-correction thresholds in a closed beta.

## P3 — Accounts, sync, and privacy controls

- [ ] Decide whether accounts are necessary for the first real user group.
- [ ] Define purpose, retention, export, correction, and deletion for every stored field.
- [ ] Separate mood data from precise location data.
- [ ] Add authentication, encrypted transport, least-privilege access, and auditable deletion if cloud sync is introduced.
- [ ] Complete privacy impact and cross-border-data assessments before production use.

Exit gate: users understand and control what is stored, why it is stored, and how to remove it.

## P4 — App distribution

- [ ] Validate the responsive web product and PWA installation first.
- [ ] Prototype a Capacitor shell for mobile packaging and background/location constraints.
- [ ] Add native integrations only where the web platform is insufficient.
- [ ] Prepare app-store privacy declarations, permissions copy, signing, release channels, and crash monitoring.

Exit gate: a small invited group can install, update, use, and uninstall the app with documented support boundaries.

## Later opportunities

- Opt-in personal trends without diagnostic claims.
- Wearable and health-platform integrations.
- Safer adaptive coaching based on user feedback and run history.
- Curated social or small-group experiences with moderation controls.
- Internationalisation and region-specific support resources.

## Explicitly out of scope for now

- Clinical diagnosis or treatment recommendations.
- Fully autonomous exercise decisions.
- Training a proprietary large model before evaluation data exists.
- Premature microservices or a speculative monorepo migration.
- Growth features that require collecting unnecessary sensitive data.
