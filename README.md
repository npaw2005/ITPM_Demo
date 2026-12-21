# Smart Car Service

This repository is for the ITPM Scrum team's Smart Car Service project. The planned product scope covers customer and car profiles, service recommendations, bookings, and service updates.

## Setup status

The team has not chosen an implementation stack yet. This repository currently contains shared contributor standards, not an application scaffold. There are no verified setup, test, build, or deployment commands yet.

For the Windows Sandbox walkthrough in the isolated `ITPM_Demo` repository and `DEMO` Jira project, see [DEMO_GUIDE.md](DEMO_GUIDE.md).

Until the team records a stack decision here:

- Do not assume or introduce a framework, database, AI provider, test runner, or deployment target.
- Do not claim the application or CI is runnable.
- Stack-independent planning and documentation can continue; implementation scaffolding waits for the decision.

Once selected, record the language, framework, database, AI/recommendation approach, test tooling, and local setup commands in this README. Then update `.ai-standards/STYLEGUIDE.md` with stack-specific conventions.

## VS Code and MCP setup

Open this repository in VS Code with GitHub Copilot Chat enabled. `.mcp.json` configures the official Atlassian remote MCP server and Chrome DevTools MCP for Copilot; `.vscode/extensions.json` recommends the Copilot extensions if they are not installed.

Prerequisites for the Chrome DevTools MCP:

- Install Node.js LTS (including npm) and current stable Google Chrome.
- Run VS Code in the same environment where those are installed. For a Windows workspace, install both on Windows; a Remote - WSL workspace runs MCP commands in WSL instead.
- VS Code downloads `chrome-devtools-mcp` through `npx` the first time the server starts.

On the first Atlassian connection, complete the browser-based OAuth sign-in and select the Jira site you want to authorize. Authentication is per developer and is not stored in this repository. If a server does not start automatically, open the Command Palette, run **MCP: List Servers**, and start it; use Copilot Chat to complete the Atlassian sign-in if prompted.

Both servers act with the access available to the signed-in user. Chrome DevTools can inspect and interact with pages open in Chrome, so avoid using it with sensitive browser sessions unless needed.

## Jira and contribution workflow

- Track product work in the [SCRUM Jira project](https://itpmgroup.atlassian.net/browse/SCRUM).
- Jira's product stories are Tasks labeled `story`; issue keys such as `SCRUM-8` are used to connect issues, branches, commits, and pull requests.
- The `sprint-1` and `sprint-2` labels identify candidate groupings only. Sprint assignment is made during planning.
- Follow `.ai-standards/AGENTS.md`, `.ai-standards/GIT_AND_COMMIT_STANDARDS.md`, and `.ai-standards/SCRUM_WORKFLOW.md`.
- Open a pull request for changes to `main` and use `.github/pull_request_template.md`.

## Starting an implementation issue

After the stack is agreed, an agent or developer should first check the Jira acceptance criteria and repository instructions, then propose a small implementation plan. Include actual test commands and results in the pull request; do not invent commands or report checks that were not run.
