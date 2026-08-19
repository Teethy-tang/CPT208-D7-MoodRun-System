# ADR 0001: Separate the Coursework Snapshot from the Product Line

- Status: Accepted
- Date: 2026-08-19
- Decision owners: MoodRun maintainers

## Context

The repository began as a university coursework demonstration and is now being continued as a real product experiment. Coursework evidence needs to remain inspectable, while the default repository page, automation, documentation, and source should be free to evolve toward production quality.

Maintaining two repositories would split history and discovery. Keeping all future work directly on the coursework snapshot would make it difficult to distinguish assessed artefacts from later changes.

## Decision

1. Preserve commit `e383161cc169cf9495674ec53ea155477950c0a6` as:
   - the `archive/coursework-demo` branch;
   - the annotated `coursework-v1.0.0` tag;
   - the matching GitHub Release.
2. Use `main` as the deployable product line.
3. Develop through short-lived branches and pull requests.
4. Treat the archive branch and tag as read-only.
5. Keep the repository name and history for now; product branding and a custom domain may evolve independently.

## Consequences

### Positive

- Coursework evidence remains directly accessible and historically accurate.
- Existing commit history, stars, links, and Pages configuration remain together.
- The default GitHub experience can describe the product honestly.
- Future releases can use normal product versioning without rewriting the course submission.

### Costs and risks

- The repository name continues to contain the course code.
- Git history retains coursework assets even when product files later change.
- GitHub Pages represents the product line and is not a permanent hosted copy of every archive.
- Contributors must understand that branches are not separate access-control or storage boundaries.

## Alternatives considered

### Create a second product repository

This gives the cleanest product identity but splits history and creates additional maintenance overhead before the product direction is validated.

### Keep coursework on `main` and develop on a permanent product branch

This would leave the default GitHub and deployment experience coursework-focused and turn the product into a long-lived side branch.

### Copy coursework files into a folder on `main`

This duplicates material and still does not provide an immutable snapshot. Git references are a more accurate archival mechanism.
