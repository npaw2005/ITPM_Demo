# Cross-Agent Standards

These instructions apply to all human and AI contributors working in this repository.

## Delivery guardrails

- Never fabricate test results, build passes, Jira updates, or deployment outcomes. Report commands actually run and any unavailable check explicitly.
- Never push directly to `main`. Work in a Jira-linked feature branch and merge only through a pull request.
- Never commit secrets, credentials, tokens, private keys, or environment-specific `.env` values.
- Keep changes small, reviewable, and tied to one Jira issue.
- Preserve existing behavior unless the Jira story or acceptance criteria require a change.
- Do not alter assignment deliverable requirements outside the approved backlog.
- Check the README for project decisions before scaffolding. If the stack or another required implementation choice is undecided, do not invent it; report the decision needed and wait.

## Working practice

- Use WSL2 with Debian Testing as the team's default development environment. Run repository commands and VS Code MCP servers inside that WSL workspace; do not install Linux tools in Windows or Windows applications in WSL.
- Before setup work, inspect `/etc/os-release` and the repository requirements. Install only missing Linux packages needed for this workspace with `apt`, explaining the package list and requesting `sudo` approval as required. Do not install Linux Chrome: Chrome runs on Windows and the DevTools MCP connects to it at `http://127.0.0.1:9222`.
- Verify MCP access from the same VS Code Copilot session opened in the WSL workspace. A checked-in `.mcp.json`, a successful endpoint `curl`, or Chrome tools available in another client/session do not prove this session can use the server. Start `chromeDevTools` from this workspace's `.mcp.json` and make a read-only tool call that lists tabs before reporting it as working. If the endpoint or tool call fails, report the exact blocker and the next human action; do not silently use another browser connection or claim success.
- Do not silently change the product stack while installing environment packages.
- Read the repository structure and existing patterns before implementation.
- Use testable acceptance criteria and add focused tests for behavior changed or introduced.
- Use shift-left quality: developers add unit or component tests and peer-review PRs; QA verifies acceptance criteria, edge cases, exploratory behavior, and PR evidence.
- Update directly related documentation with product and AI behavior changes.
- Keep local `.ai-docs/` setup and Jira mapping material outside application source unless the team explicitly chooses otherwise.

## Definition of Done

- Acceptance criteria are satisfied and linked in the Jira issue.
- Automated checks covering the change pass in this environment or failures are reported precisely.
- No secrets or sensitive data are introduced.
- QA evidence and at least one QA/peer review are available for the PR.
- The relevant documentation is updated.
- The Jira issue is moved to Done only after review approval and merge evidence.
