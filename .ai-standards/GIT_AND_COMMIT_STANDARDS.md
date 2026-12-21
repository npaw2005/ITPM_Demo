# Git and Commit Standards

## Branch naming

Use:

`<type>/<JIRA-KEY>-short-slug`

Examples:

- `feat/PROJ-12-car-profile`
- `fix/PROJ-18-booking-conflict`
- `test/PROJ-21-recommendation-edge-cases`
- `docs/PROJ-25-ai-feature-documentation`

Run Git, GitHub CLI, and MCP commands from the repository's WSL2 Debian Testing shell. `code .` should open the WSL workspace; do not switch to a Windows-side clone for the demo.

## Commit format

Use Conventional Commit format with a Jira key in the scope:

`<type>(<JIRA-KEY>): <concise summary>`

Rules:

- Keep the summary on one line and at or below 72 characters.
- Use imperative, concise wording.
- Do not include long explanations in commit summaries.
- Use the same Jira key in the PR title and branch name.

Example:

`feat(PROJ-12): add car mileage profile form`

## Pull request checklist

Every PR must include:

- Jira key
- Summary of change
- Acceptance criteria covered
- Test evidence with commands actually run
- Known limitations or follow-up work
- QA review/approval
- Confirmation that no secrets or sensitive data were added

## Merge policy

- Never push directly to `main`.
- Use a pull request.
- Require at least one approving review, intended as QA or peer review.
- Prefer squash merge.
- Block force pushes and branch deletions on `main`.
