# Architecture Overview

## Status

MoodRun is currently a client-only Vue application. This document distinguishes the existing implementation from the target product boundaries so that restructuring can happen incrementally.

## Current runtime

```mermaid
flowchart LR
    User[User] --> Web[Vue web application]
    Web --> Local[localStorage]
    Web --> Geo[Browser geolocation]
    Web --> Speech[Browser speech APIs]
    Web --> AMap[AMap web services]
```

The current application has no custom backend, remote account store, or large-model API. Shared flow state lives in Pinia, durable prototype data lives in `localStorage`, and `src/app/controller.ts` still coordinates a large portion of the user interface through direct DOM operations.

## Target product boundaries

```mermaid
flowchart LR
    Web[Web client] --> API[MoodRun API]
    Mobile[Mobile client] --> API
    API --> Policy[Safety and running policy]
    API --> Store[(Product data store)]
    API --> Provider[Model provider adapter]
    Web --> Device[Browser device APIs]
    Mobile --> Native[Native device APIs]
    Web --> Maps[Map provider adapter]
    Mobile --> Maps
```

The diagram is a boundary map, not a commitment to deploy every box immediately. The web application stays as one package until a real backend or mobile client makes extraction useful.

## Domain boundaries

| Domain | Responsibility | Must not own |
| --- | --- | --- |
| Mood check-in | User input, suggestion, confirmation, correction | Medical diagnosis or final safety decision |
| Safety policy | Deterministic risk escalation and activity gating | Marketing engagement or model-specific parsing |
| Run planning | Validated plan selection and intensity policy | Direct UI manipulation |
| Route and session | Location permissions, route state, run metrics | Mood inference or profile retention policy |
| Reflection | Post-activity prompts and user-authored notes | Hidden psychological profiling |
| Identity and storage | Consent, access, export, deletion, retention | Feature-specific presentation |
| Provider adapters | Translate stable domain requests to external APIs | Product policy or API keys in client code |

## Dependency direction

Feature presentation may depend on domain types and application services. Domain policy must not depend on Vue components, browser DOM state, AMap objects, or a specific large-model SDK.

Preferred direction:

```text
UI -> application service -> domain policy -> typed result
                          -> provider interface -> external service
```

This makes policy testable without a browser and allows web, mobile, and future providers to share the same behaviour.

## Data classification

Treat the following as sensitive by default:

- free-text mood reflections;
- inferred mood and safety signals;
- precise and historical location;
- run routes and timestamps;
- profile data linked to activity history;
- voice recordings or transcripts if recording is ever introduced.

Do not log these fields merely for debugging. Every new persistent field needs a documented purpose, retention period, deletion path, and access boundary.

## Near-term refactoring seams

1. Move mood-analysis orchestration out of the global controller.
2. Separate safety policy from mood classification and running recommendations.
3. Wrap map, geolocation, speech, audio, and storage behind typed interfaces.
4. Replace direct DOM construction with Vue components feature by feature.
5. Add unit tests at each extracted boundary before changing behaviour.

## Repository evolution

The current structure remains intentionally simple. When a backend and mobile shell actually exist, the likely structure is:

```text
apps/
  web/
  mobile/
services/
  api/
packages/
  domain/
  contracts/
  test-fixtures/
```

That migration requires its own architecture decision. It should not happen only to make the repository appear more mature.
