# Live Demo: Windows, Copilot, Jira, and Pull Requests

This is a facilitator's runbook for a live Windows Sandbox demo using the separate `ITPM_Demo` GitHub repository and `DEMO` Jira project. The original `SCRUM` project and `ITPM_G7` repository are not the demo targets.

The product stack is still undecided. The prepared exercise is documentation-only so it demonstrates Jira-to-branch-to-PR-to-QA without quietly choosing an application stack. Once the team decides its stack, use a real product story for a coding demo.

## Before recording

- Start Windows Sandbox and confirm it has internet access.
- Have the GitHub, Atlassian and Slack sign-in details available; sign in as the same user who has access to the demo repo and Jira site.
- Ask the lead QA to use a different GitHub account from the PR author. GitHub does not count the PR author as an approving reviewer.
- Confirm `DEMO Sprint 1` is active (December 21, 2026–January 4, 2027), `DEMO-1` and `DEMO-2` are in it, and the GitHub `main` ruleset requires a PR and one approval.
- The Jira app is connected to the public Slack channel [`#itpm-demo`](https://app.slack.com/client/T0CUAQEF3BN/C0CU1SZ13AB) and the `DEMO` project. The existing `#demo` is private, so it was not reused. Have the PM and lead QA join `#itpm-demo` before recording.
- The Slack connection posts issue-created notifications; it does not restore the deleted assignee-update automation.
- Keep secrets, tokens and personal browser content out of the recording.

## 1. Set up Windows and VS Code

Install these in the Windows Sandbox:

1. **Git for Windows:** <https://git-scm.com/download/win>
2. **Visual Studio Code:** <https://code.visualstudio.com/download>
3. **Node.js LTS (includes npm):** <https://nodejs.org/en/download>
4. **Google Chrome stable:** <https://www.google.com/chrome/>
5. **GitHub CLI (`gh`):** open PowerShell **as Administrator** and install it machine-wide with WinGet:

   ```powershell
   winget install --id GitHub.cli --exact --scope machine
   ```

   If WinGet reports that machine scope is unavailable, run `winget install --id GitHub.cli --exact` from an elevated PowerShell window and accept the installer’s system-wide option if offered. Close and reopen PowerShell after installation so the updated `PATH` is loaded.

Use the defaults in the installers. Open PowerShell and verify:

```powershell
git --version
node --version
npm --version
gh --version
```

Clone and open the demo repo:

```powershell
git clone https://github.com/npaw2005/ITPM_Demo.git
cd ITPM_Demo
code .
```

If `code` is not recognized, open VS Code and choose **File > Open Folder**, then select the cloned `ITPM_Demo` folder.

In VS Code:

1. Trust the cloned workspace.
2. Install the recommended GitHub Copilot and GitHub Pull Requests extensions if VS Code offers them.
3. Sign in to GitHub from the Accounts menu and confirm Copilot Chat is available.
4. If you plan to use GitHub CLI commands, authenticate it separately from VS Code with `gh auth login --hostname github.com --git-protocol https --web`, then verify with `gh auth status`. VS Code's GitHub sign-in does not automatically sign `gh` in.
5. Open Copilot Chat and select **Agent** mode. Open the MCP servers/tools menu and start `atlassian` and `chromeDevTools` if they have not started.
6. On the first Atlassian connection, complete the browser OAuth sign-in and authorize the `itpmgroup.atlassian.net` site. Never paste an API token into chat or commit credentials.
7. Approve the Chrome DevTools MCP server only after reviewing the trust prompt. It can inspect and control Chrome pages, including authenticated pages. Use a clean Chrome profile for the demo.

The repo-level `.mcp.json` supplies the two MCP definitions. Atlassian is hosted remotely; Chrome DevTools is downloaded with `npx` on first start. When VS Code is opened through Remote - WSL instead of as a Windows workspace, the MCP command runs in WSL and requires Node.js and Chrome there.

## 2. Developer: take a Jira item through a PR

Open the `ITPM Demo` project in Jira and its active sprint. Assign the unassigned developer story **DEMO-1** to yourself and move it to **In Progress**. Read its acceptance criteria before changing files.

Paste this into Copilot Chat in Agent mode:

```text
Use the Atlassian MCP to read the Jira issue I am working on in the DEMO project, including its description and acceptance criteria. Summarize the acceptance criteria and propose the smallest implementation plan. Do not edit files until I approve the plan. Follow this repository's AGENTS.md and README. This demo repo has no chosen product stack, so keep this exercise documentation-only; do not invent a framework, runtime, dependency, test result, or CI check.
```

After confirming the plan, create a Jira-keyed branch. Substitute the actual issue key:

```powershell
git switch -c docs/DEMO-1-windows-mcp-troubleshooting
```

Have Copilot make a narrowly scoped documentation change, then review the diff yourself. Use the actual issue key in the commit and PR title:

```powershell
git status
git diff
git add README.md
git commit -m "docs(DEMO-1): clarify Windows MCP setup"
git push -u origin docs/DEMO-1-windows-mcp-troubleshooting
```

Create a PR from that branch to `main` using the GitHub Pull Requests view or GitHub in the browser. Fill in the PR template, link the Jira issue in the title or description, describe the change, list actual verification (or say no automated tests apply), and request the lead QA as reviewer. Do not merge your own PR or push directly to `main`.

Useful Copilot prompt after editing:

```text
Review my current diff against the Jira acceptance criteria and repository instructions. Do not change files. Identify missing criteria, inaccurate setup steps, secrets, unrelated edits, or claims of tests/CI that were not actually run. Separate checks I ran from checks you only recommend.
```

## 3. QA: independently test and approve the PR

The lead QA takes **DEMO-2**, checks that the Jira key and acceptance criteria match, reviews the file diff, and verifies the Windows install and MCP sign-in steps. Ask the developer for evidence where a command or behavior cannot be reproduced. A green check that does not exist is not test evidence; this repo has no CI workflow yet.

In VS Code, check out the PR using the GitHub Pull Requests extension, then paste:

```text
Use the Atlassian MCP to read the linked DEMO Jira issue and its acceptance criteria. Review the current PR diff read-only against each criterion and the repository instructions. Do not edit files, approve, merge, or claim any test passed unless you personally ran it and observed the result. List concrete findings with file/line references, Windows-specific edge cases to test, and the exact checks still outstanding. If there are no findings, say what you verified and what you could not verify.
```

The QA reviewer must make the approval decision in GitHub after their own review. If changes are requested, the developer updates the same branch and QA reviews the new diff. On approval, use **Squash and merge** only after GitHub shows the required approval and all available checks have passed. No CI status checks are configured because the repository has no CI workflow. Confirm the PR is merged, then transition the Jira issue to **Done** with the merge evidence.

## 4. Suggested recording flow

1. **PM:** state the tiny story goal and acceptance criteria in Jira.
2. **SM/Dev (Niduka):** show `DEMO Sprint 1`, self-assign `DEMO-1`, move it to In Progress, ask Copilot to read/plan, then create the Jira-named branch.
3. **Dev:** make the bounded documentation edit, inspect the diff, commit, push the branch, and open the PR.
4. **Lead QA:** inspect the acceptance criteria and PR diff independently, test the Windows steps, record actual evidence, and approve or request changes.
5. **SM:** demonstrate that a PR without QA approval cannot merge; after approval, squash-merge and record the result in Jira.

Keep `DEMO-1` and `DEMO-2` separate from the real `SCRUM` backlog. The demo project is a practice environment, not evidence that the final product stack has been selected.
