# Style Guide

## Repository structure

Until the implementation stack is selected, use clear feature-oriented directories and avoid unrelated framework scaffolding.

- `src/` or a framework-standard application directory for production code.
- `tests/` or the framework-standard test directory for automated tests.
- `docs/` for setup, architecture, API, and AI-feature documentation.
- `.github/` for contribution and automation configuration.
- `.ai-standards/` for shared agent and workflow instructions.

Keep root files minimal. Add a README only when setup commands and architecture scope can be stated accurately.

## Development environment

- Use WSL2 with Debian Testing as the default developer shell. Open the repository from that shell with `code .` so Git, Node.js, `gh`, and MCP processes run inside WSL.
- Install workspace prerequisites with Debian `apt`; do not install a second Linux browser for MCP.
- Chrome DevTools MCP connects from WSL to Windows Chrome at `http://127.0.0.1:9222`. Use WSL mirrored networking or another verified localhost-forwarding setup.

## Coding standards

- Prefer descriptive names that match domain language: car profile, service package, booking, and notification.
- Prefer small functions and explicit data structures over hidden shared state.
- Validate external inputs at boundaries and never trust client-side validation alone.
- Separate deterministic AI/recommendation logic from UI and transport code so it can be tested.
- Do not log secrets or sensitive personal data.
- Handle empty, invalid, unavailable, and conflict states explicitly.
- Add focused tests for changed behavior; do not claim broad coverage from smoke tests.

## Documentation standards

- Keep AI feature documentation specific: inputs, baseline logic, Sprint 2 evolution, deterministic behavior, output explanation, limits, and fallback behavior.
- Record test evidence with command, environment, scope, and actual result.
- Update directly affected documentation in the same change.
- Keep product and Sprint plans traceable to Jira keys.

## Pull request standards

- One PR addresses one Jira story or tightly related subtask.
- Include Jira key, summary, test evidence, acceptance coverage, and QA review.
- Keep the diff limited to the story, tests, and directly related documentation.
- Use squash merge for a clean `main` history unless the repository owner approves another merge strategy.
