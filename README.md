# Smart Car Service

This repository is for the ITPM Scrum team's Smart Car Service project. The planned product scope covers customer and car profiles, service recommendations, bookings, and service updates.

## Setup status

The team has not chosen an implementation stack yet. This repository currently contains shared contributor standards, not an application scaffold. There are no verified setup, test, build, or deployment commands yet.

For the WSL Debian walkthrough in this isolated `ITPM_Demo` repository and the `DEMO` Jira project, see [DEMO_GUIDE.md](DEMO_GUIDE.md).

Until the team records a stack decision here:

- Do not assume or introduce a framework, database, AI provider, test runner, or deployment target.
- Do not claim the application or CI is runnable.
- Stack-independent planning and documentation can continue; implementation scaffolding waits for the decision.

Once selected, record the language, framework, database, AI/recommendation approach, test tooling, and local setup commands in this README. Then update `.ai-standards/STYLEGUIDE.md` with stack-specific conventions.

## VS Code and MCP setup

Use WSL2 with Debian Testing as the development environment. Clone the demo repository into a local directory named `ITPM_G7` if following the walkthrough literally; the remote must still be `https://github.com/npaw2005/ITPM_Demo.git`, not the original `ITPM_G7` repository. From WSL, run `cd ITPM_G7 && code .` to open the WSL workspace in VS Code. Install the **Remote - WSL** extension and use the Linux-side terminal.

Install the required Linux packages inside Debian:

```bash
sudo apt update
sudo apt install -y ca-certificates curl git gh nodejs npm
```

Verify `git --version`, `node --version`, `npm --version`, `npx --version`, and `gh --version`. Authenticate the GitHub CLI separately with `gh auth login --hostname github.com --git-protocol https --web`. Do not install Chrome in WSL; the MCP connects to the Windows Chrome instance at `http://127.0.0.1:9222`.

The workspace-root `.mcp.json` is the portable Copilot MCP configuration; keep it at the repository root (do not move it to `.vscode/mcp.json`). It starts Chrome DevTools MCP with `--browser-url=http://127.0.0.1:9222`; this requires WSL localhost access to Windows, such as WSL2 mirrored networking. Start Windows Chrome using the command in `DEMO_GUIDE.md`, then verify from WSL with `curl -fsS http://127.0.0.1:9222/json/version`. In this WSL VS Code window, use **MCP: List Servers** to start `chromeDevTools`, then ask Copilot to make a read-only call to list open tabs. Only that tool call verifies that this workspace's Copilot session can use Chrome DevTools MCP; a working browser tool in another session does not count. VS Code downloads `chrome-devtools-mcp` through `npx` the first time the server starts. See the [VS Code Copilot MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration).

For first-time setup, ask Copilot Agent:

```text
Read every Markdown file in this repository, plus .mcp.json and .vscode/extensions.json. Follow the repository setup instructions and .ai-standards/AGENTS.md. I am in WSL2 Debian; verify the distro and install only missing required Linux packages after explaining the apt commands and getting my approval for sudo. Do not install Chrome in WSL. Confirm this VS Code window is connected to the WSL workspace, and use the workspace-root .mcp.json as the Copilot MCP configuration. Help me start chromeDevTools from MCP: List Servers. First verify http://127.0.0.1:9222/json/version from this WSL terminal, then make a read-only Chrome DevTools MCP tool call in this same Copilot session to list tabs. Do not claim it works based only on the config, curl, or tools available in another client/session. If a check fails, explain the exact human action needed and stop short of claiming success. Do not expose port 9222 or use a personal browser profile.
```

On the first Atlassian connection, complete the browser-based OAuth sign-in and select the Jira site you want to authorize. Authentication is per developer and is not stored in this repository. If a server does not start automatically, open the Command Palette, run **MCP: List Servers**, and start it; use Copilot Chat to complete the Atlassian sign-in if prompted.

Both servers act with the access available to the signed-in user. Chrome DevTools can inspect and interact with pages open in the dedicated Windows Chrome profile, so do not use that profile for sensitive sessions.

## Jira and contribution workflow

- Track product work in the [SCRUM Jira project](https://itpmgroup.atlassian.net/browse/SCRUM).
- Jira's product stories are Tasks labeled `story`; issue keys such as `SCRUM-8` are used to connect issues, branches, commits, and pull requests.
- The `sprint-1` and `sprint-2` labels identify candidate groupings only. Sprint assignment is made during planning.
- Follow `.ai-standards/AGENTS.md`, `.ai-standards/GIT_AND_COMMIT_STANDARDS.md`, and `.ai-standards/SCRUM_WORKFLOW.md`.
- Open a pull request for changes to `main` and use `.github/pull_request_template.md`.

## Starting an implementation issue

After the stack is agreed, an agent or developer should first check the Jira acceptance criteria and repository instructions, then propose a small implementation plan. Include actual test commands and results in the pull request; do not invent commands or report checks that were not run.
