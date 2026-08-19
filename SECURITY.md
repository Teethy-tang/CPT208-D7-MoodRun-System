# Security Policy

## Supported versions

MoodRun is in pre-alpha development. Security fixes are applied only to the latest commit on `main`. Coursework branches, tags, releases, and locally modified builds are historical or unsupported.

| Version | Supported |
| --- | --- |
| Latest `main` | Yes |
| `archive/coursework-demo` | No |
| `coursework-v1.0.0` | No |

## Reporting a vulnerability

Do not open a public issue or discussion. Use GitHub's private vulnerability reporting flow:

<https://github.com/Teethy-tang/CPT208-D7-MoodRun-System/security/advisories/new>

Include:

- the affected component and commit;
- reproducible steps or a minimal proof of concept;
- realistic impact;
- any known workaround;
- whether mood text, location, credentials, or other sensitive data may be exposed.

Do not access data that is not yours, disrupt the deployed service, or publish details before a fix is available.

## High-risk areas

Please give extra attention to:

- exposed map, backend, or model-provider credentials;
- cross-site scripting or unsafe rendering of user reflections;
- location and run-history disclosure;
- storage or logging of raw mood text;
- safety-flow bypasses;
- service-worker cache behaviour;
- dependency and deployment-workflow compromise.

## Response expectations

The maintainer will acknowledge a valid report when it has been reviewed, coordinate a fix and disclosure plan, and credit the reporter if requested. Response times are best-effort while the project remains independently maintained.
