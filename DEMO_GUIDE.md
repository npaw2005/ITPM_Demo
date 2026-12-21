# Live Demo: WSL Debian, Copilot, Jira, and Pull Requests

This facilitator runbook uses the isolated `ITPM_Demo` GitHub repository and `DEMO` Jira project. The team develops in WSL2 Debian Testing, uses VS Code opened from WSL, and connects Chrome DevTools MCP in WSL to Chrome running on Windows. The original `SCRUM` project and `ITPM_G7` GitHub repository remain separate from this demo.

The product stack is still undecided. The demo exercises two documentation-only product specifications and their QA evidence; it does not pretend an application has been implemented.

## Before recording

- In Windows PowerShell, confirm `wsl --list --verbose` shows the team's Debian distribution running as WSL version 2. In Debian, verify `/etc/os-release` identifies the approved Debian Testing environment and check internet access. Do not assume the standard Debian Store image is Testing; provision the team's Testing image before the demo.
- Have GitHub, Atlassian, and Slack access ready. The PM and lead QA should join public Slack channel [`#itpm-demo`](https://app.slack.com/client/T0CUAQEF3BN/C0CU1SZ13AB).
- Ask the lead QA to use a GitHub account different from the PR author; GitHub does not count the PR author as an approving reviewer.
- Confirm `DEMO Sprint 1` is active, `DEMO-1`/`DEMO-2` and their Dev/QA subtasks are in it, the two PO candidates are in the backlog, and the `main` ruleset requires a PR and one approval.
- The Jira app is connected to `#itpm-demo` and the `DEMO` project. The Slack connection posts issue-created notifications; it does not restore the deleted assignee-update automation.
- Keep secrets, tokens, and personal browser content out of the recording.

## 1. Prepare WSL, VS Code, and the Windows browser

### Install Linux tools in Debian

Use WSL2 with the team's Debian Testing distribution. Confirm it is the approved Testing image before installing tools. In the WSL terminal, inspect the OS and install the repository tools:

```bash
cat /etc/os-release
sudo apt update
sudo apt install -y ca-certificates curl git gh nodejs npm
```

Ask Copilot Agent to help if needed:

```text
I am working in WSL2 Debian Testing. First inspect /etc/os-release and confirm the current directory. Install only missing Linux packages required for this repository using apt: ca-certificates, curl, git, gh, nodejs, and npm. Explain the package list before using sudo, then run the installation and verify each command. Do not install Chrome in WSL; the browser is running on Windows. Do not install Windows software, add project dependencies, or choose an application stack.
```

Verify the tools in the WSL shell:

```bash
git --version
gh --version
node --version
npm --version
npx --version
```

Sign in to GitHub CLI separately from the VS Code GitHub account:

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth status
```

### Clone the demo repository and start VS Code from WSL

The following uses the requested local directory name `ITPM_G7` for the demo checkout. It is only a local folder name: the `origin` remote remains `ITPM_Demo`, not the original team repository.

```bash
git clone https://github.com/npaw2005/ITPM_Demo.git ITPM_G7
cd ITPM_G7
code .
```

If `code` is not found, install VS Code on Windows, install the **Remote - WSL** extension, reopen the Debian terminal, and retry `code .`. Confirm the VS Code status bar says **WSL: Debian** before continuing. Trust the workspace and install the recommended Copilot, GitHub Pull Requests, and Remote - WSL extensions. Use the VS Code integrated terminal connected to WSL, not a Windows PowerShell terminal.

### Connect WSL's Chrome DevTools MCP to Windows Chrome

The team runs Chrome on Windows with a dedicated debugging profile. In Windows PowerShell, start it with the agreed command:

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="C:\chrome-debug-profile"
```

For WSL to reach the Windows localhost port, use WSL2 mirrored networking (supported on Windows 11 22H2 and later). If `%UserProfile%\.wslconfig` already has a `[wsl2]` section, add `networkingMode=mirrored` under it rather than replacing the file. If it has no section, add:

```ini
[wsl2]
networkingMode=mirrored
```

Then run `wsl --shutdown` in PowerShell, reopen Debian, and start Chrome again. From WSL, verify the Windows Chrome DevTools endpoint:

```bash
curl -fsS http://127.0.0.1:9222/json/version
```

The response should be JSON containing the browser version and a `webSocketDebuggerUrl`. The workspace-root `.mcp.json` is the portable Copilot MCP configuration and launches Chrome DevTools MCP with `--browser-url=http://127.0.0.1:9222`; it connects to this Windows browser and does not launch a Linux Chrome. Keep `.mcp.json` at the repository root, not in `.vscode/`. Do not continue to the MCP demo if the endpoint check fails. Chrome DevTools can control authenticated tabs; use only the dedicated profile and do not expose port 9222 to other machines.

In the VS Code window opened from WSL, select the Copilot Agent session for this workspace. Run **MCP: List Servers** and start `chromeDevTools` (and `atlassian` when needed). On first Atlassian use, complete browser OAuth and authorize `itpmgroup.atlassian.net`. Never paste a token into chat or commit credentials. Verify Chrome MCP from this exact session with a read-only request to list open tabs; neither this guide's `curl` check nor Chrome tools available in another client/session prove that Copilot can use the workspace server. If the tool is missing, check the VS Code server list/output and workspace trust, then restart the server; do not report success until the tool returns tabs.

For the first setup, paste this into Copilot Agent:

```text
Read every Markdown file in this repository, plus .mcp.json and .vscode/extensions.json. Follow the repository setup instructions and .ai-standards/AGENTS.md. I am in WSL2 Debian; verify the distro and install only missing required Linux packages after explaining the apt commands and getting my approval for sudo. Do not install Chrome in WSL. Confirm this VS Code window is connected to the WSL workspace, and use the workspace-root .mcp.json as the Copilot MCP configuration. Help me start chromeDevTools from MCP: List Servers. First verify http://127.0.0.1:9222/json/version from this WSL terminal, then make a read-only Chrome DevTools MCP tool call in this same Copilot session to list tabs. Do not claim it works based only on the config, curl, or tools available in another client/session. If a check fails, explain the exact human action needed and stop short of claiming success. Do not expose port 9222 or use a personal browser profile.
```

## 2. Product Owner: refine and prioritize backlog candidates

Open the `ITPM Demo` project and its backlog in Jira. The sprint contains two ready-to-demonstrate product stories:

- `DEMO-1` — specify a customer-owned vehicle service history, under `DEMO-3`.
- `DEMO-2` — define explainable sample maintenance recommendations, under `DEMO-4`.

Two deliberately unrefined stories are in the backlog:

- `DEMO-9` — choose service appointment reminder preferences.
- `DEMO-10` — find a service record in vehicle history.

Have the PO open each candidate, identify missing decisions and acceptance criteria, then demonstrate dragging a candidate into a sprint and moving it back to the backlog. Do not leave a candidate committed to the active sprint unless the team has actually refined and selected it. Leave story points unset until refinement.

## 3. Developer: take a Jira item through a PR

For the service-history scenario, assign the `[Dev]` subtask `DEMO-5` to yourself and keep its parent story `DEMO-1` in view. Read the acceptance criteria and detailed subtask description before editing.

Ask Copilot Chat in Agent mode:

```text
Use the Atlassian MCP to read DEMO-5 and its parent DEMO-1, including all acceptance criteria. Summarize the requested artifact and propose the smallest implementation plan. Do not edit files until I approve. Follow .ai-standards/AGENTS.md and README.md. This repository has no selected application stack, so deliver only the Markdown specified by the Jira issue; do not invent a framework, runtime, dependency, test result, or CI check.
```

After agreeing on the plan, create a Jira-keyed branch:

```bash
git switch -c docs/DEMO-5-service-history-spec
```

Create `docs/demo/service-history-spec.md` as described in `DEMO-5`. Review the diff yourself, then commit and push the feature branch:

```bash
git status
git diff
git add docs/demo/service-history-spec.md
git commit -m "docs(DEMO-5): specify service history behavior"
git push -u origin docs/DEMO-5-service-history-spec
```

Create a PR to `main` using the GitHub Pull Requests view or GitHub in the browser. Use `DEMO-5` in the PR title, describe the acceptance coverage, record only checks actually run, and request the lead QA as reviewer. Do not merge your own PR or push directly to `main`.

Before handoff, ask Copilot to review without editing:

```text
Review my current diff read-only against DEMO-5 and parent DEMO-1. Identify missing acceptance coverage, unsupported assumptions, unrelated edits, secrets, or fabricated test/CI claims. Separate checks I ran from checks you only recommend.
```

## 4. QA: independently verify and approve

The lead QA takes `[QA]` subtask `DEMO-6` and reviews the PR for `DEMO-5`. Read the acceptance criteria and create the specified `docs/demo/service-history-qa-matrix.md`. Check field definitions, date validation, zero and negative odometer values, create/view/edit/remove flows, empty history, owner-only access, synthetic examples, and criterion-to-evidence traceability.

Ask Copilot to help with a read-only review:

```text
Use the Atlassian MCP to read DEMO-6 and its parent DEMO-1, then review the linked PR diff read-only. Compare it with each acceptance criterion and the repository instructions. Do not edit files, approve, merge, or claim any test passed unless you personally ran it and observed the result. List concrete findings with file/line references, Windows-host-to-WSL Chrome connectivity checks still outstanding, and what you could not verify.
```

The QA reviewer must make the approval decision in GitHub after independent review. If changes are requested, the developer updates the same branch and QA checks the new diff. On approval, use **Squash and merge** only after GitHub shows the required approval and all available checks have passed. This repository has no CI workflow, so there are no required CI status checks. Record actual verification evidence in Jira; do not describe documentation review as application/runtime testing.

## 5. Suggested recording flow

1. **PO:** open the backlog, explain why `DEMO-9` and `DEMO-10` need refinement, and demonstrate dragging a candidate to a sprint and back.
2. **SM/Dev (Niduka):** show the active sprint and `DEMO-1` / `DEMO-5`, self-assign the Dev subtask, ask Copilot to read and plan, and create the Jira-keyed branch.
3. **Dev:** create the bounded service-history specification, inspect the diff, commit, push the branch, and open the PR.
4. **Lead QA:** inspect the acceptance criteria and PR diff independently, prepare the QA matrix, record real evidence, and approve or request changes.
5. **SM:** show the merge restriction before approval; after approval, squash-merge and record the result in Jira.

Keep all demo work in `ITPM_Demo` and `DEMO`; do not use the original `ITPM_G7` remote or `SCRUM` project for the practice exercise.
