# Live Demo: Fresh WSL2 Debian Testing, Copilot, Jira, and Pull Requests

This facilitator runbook uses the isolated `ITPM_Demo` GitHub repository and `DEMO` Jira project. It is written for a **clean Windows PC (from scratch)** with no pre-installed WSL2, Debian, VS Code, Git, or `gh`. You will enable the required Windows features, install WSL2 and Debian, configure `sudo`, switch Debian to the `testing` branch, install VS Code and Linux dev tools, sign in with GitHub OAuth (VS Code and `gh`), and connect Chrome DevTools MCP in WSL to Chrome running on Windows. The original `SCRUM` project and `ITPM_G7` GitHub repository remain separate from this demo.

The product stack is still undecided. The demo exercises two documentation-only product specifications and their QA evidence; it does not pretend an application has been implemented.

## Before recording

- Confirm you are on **Windows 11 22H2 or later** (required for WSL2 mirrored networking) with **Administrator access** on Windows and working internet access.
- Because this starts from a fresh PC, decide whether to record **Section 1.1** (enabling Windows features, rebooting, and installing WSL2/Debian) or complete the Windows reboot before hitting record.
- Ensure Google Chrome is installed on Windows (do **not** install Chrome inside WSL).
- Have GitHub, Atlassian, and Slack access ready. The PM and lead QA should join public Slack channel [`#itpm-demo`](https://app.slack.com/client/T0CUAQEF3BN/C0CU1SZ13AB).
- Ask the lead QA to use a GitHub account different from the PR author; GitHub does not count the PR author as an approving reviewer.
- Confirm `DEMO Sprint 1` is active, `DEMO-1`/`DEMO-2` and their Dev/QA subtasks are in it, the two PO candidates are in the backlog, and the `main` ruleset requires a PR and one approval.
- The Jira app is connected to `#itpm-demo` and the `DEMO` project. The Slack connection posts issue-created notifications; it does not restore the deleted assignee-update automation.
- Keep secrets, tokens, and personal browser content out of the recording.

## 1. Set up Windows, WSL2 Debian Testing, VS Code, and the Windows browser

### 1.1 Enable Windows features and install WSL2 (`wsl.exe`)

Open **Windows PowerShell as Administrator**.

You need **two** Windows optional features enabled for WSL2:

- `Microsoft-Windows-Subsystem-Linux` (**Windows Subsystem for Linux**)
- `VirtualMachinePlatform` (**Virtual Machine Platform**)

*(Note: `Hyper-V` and `Windows Hypervisor Platform` are not required for WSL2 and can stay disabled.)*

Enable both features from PowerShell (or enable them via **Turn Windows features on or off** in Windows):

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux -NoRestart
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart
```

**Restart Windows** after enabling those features so Windows completes the activation.

After rebooting, open **Windows PowerShell as Administrator** again and install WSL2 (`wsl.exe`) without a default distro first, then verify it:

```powershell
wsl --install --no-distribution
wsl --set-default-version 2
wsl --version
```

*(If `wsl --install` is unavailable or you prefer `winget`, install the WSL package with `winget install --id Microsoft.WSL -e`, then run `wsl --set-default-version 2` and `wsl --version`.)*

Now install a fresh **Debian** distribution:

```powershell
wsl --install -d Debian
```

When Debian launches for the first time, create your Linux username and password (remember the exact username for the `sudo` step below).

Back in PowerShell, confirm Debian is registered as **WSL version 2**:

```powershell
wsl --list --verbose
```

If `VERSION` shows `1` instead of `2`, convert it:

```powershell
wsl --set-version Debian 2
```

### 1.2 Add your user to `sudoers` (for seamless `sudo`)

On a fresh WSL Debian image, `sudo` may not be installed yet and your new user may not be in the `sudo` group. Configure it as `root` from **Windows PowerShell**:

```powershell
wsl -d Debian -u root
```

Inside the root shell, install `sudo` and add your user to the `sudo` group (replace `<username>` with your Linux username):

```bash
apt update
apt install -y sudo
usermod -aG sudo <username>
```

*(Optional — for seamless no-password `sudo` during the demo)* add a validated sudoers drop-in file:

```bash
echo '<username> ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/90-<username>-nopasswd
chmod 0440 /etc/sudoers.d/90-<username>-nopasswd
visudo -cf /etc/sudoers.d/90-<username>-nopasswd
```

*(Only use `NOPASSWD` on a dedicated local demo/dev machine. Delete `/etc/sudoers.d/90-<username>-nopasswd` afterward if you want password prompts restored.)*

Exit the root shell and restart the Debian instance so your new group membership takes effect:

```bash
exit
```

In **Windows PowerShell**:

```powershell
wsl --terminate Debian
wsl -d Debian
```

Verify `sudo` works seamlessly in the Debian shell:

```bash
groups
sudo -v
```

If you enabled `NOPASSWD`, confirm no password is requested:

```bash
sudo -n true && echo "sudo is ready without a password prompt"
```

### 1.3 Switch Debian to the `testing` branch

Check the current release and see which APT source format your fresh Debian image uses:

```bash
cat /etc/os-release
ls -la /etc/apt/sources.list /etc/apt/sources.list.d/
```

Update **whichever** file exists on your image (do **not** duplicate both):

**Option A — Traditional `/etc/apt/sources.list`** (e.g., Debian 12 `bookworm`):

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo tee /etc/apt/sources.list > /dev/null <<'EOF'
deb http://deb.debian.org/debian testing main contrib non-free-firmware
deb http://deb.debian.org/debian testing-updates main contrib non-free-firmware
deb http://security.debian.org/debian-security testing-security main contrib non-free-firmware
EOF
```

**Option B — DEB822 `/etc/apt/sources.list.d/debian.sources`** (e.g., Debian 13 `trixie` and newer):

```bash
sudo cp /etc/apt/sources.list.d/debian.sources /etc/apt/sources.list.d/debian.sources.bak
sudo tee /etc/apt/sources.list.d/debian.sources > /dev/null <<'EOF'
Types: deb
URIs: http://deb.debian.org/debian
Suites: testing testing-updates
Components: main contrib non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: http://security.debian.org/debian-security
Suites: testing-security
Components: main contrib non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
EOF
```

*(Do not include `testing-backports` — Debian Testing has no backports suite and `apt update` will fail if it is listed.)*

Upgrade the distro to **Debian Testing**:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt autoremove -y
```

Confirm you are now running Testing:

```bash
cat /etc/os-release
cat /etc/debian_version
```

### 1.4 Install Linux tools and authenticate `gh` in Debian

In the Debian Testing terminal, install the repository tools:

```bash
sudo apt update
sudo apt install -y ca-certificates curl git gh nodejs npm
```

Ask Copilot Agent to help later (or if any tool is missing):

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

Sign in to GitHub CLI (`gh`) using browser OAuth (separate from the VS Code GitHub account sign-in):

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth status
```

### 1.5 Install VS Code, set up GitHub OAuth & extensions, and clone the demo repository

On **Windows**, install VS Code fresh (either from [code.visualstudio.com](https://code.visualstudio.com) with **Add to PATH** checked, or from PowerShell via `winget`):

```powershell
winget install --id Microsoft.VisualStudioCode -e --accept-package-agreements --accept-source-agreements
```

Close and reopen your Debian terminal so Windows' `code` launcher is on `PATH`, then verify it:

```bash
which code
code --version
```

Install the **WSL** extension first (plus the core Copilot & GitHub PR extensions) from PowerShell or Debian:

```bash
code --install-extension ms-vscode-remote.remote-wsl
code --install-extension GitHub.copilot
code --install-extension GitHub.copilot-chat
code --install-extension GitHub.vscode-pull-request-github
```

Complete **VS Code GitHub OAuth**: open VS Code, click the **Accounts** icon in the bottom-left corner → **Sign in with GitHub**, and authorize in the browser (this is separate from `gh auth login` in WSL).

In the **Debian** terminal, clone `ITPM_Demo` into a local folder named `ITPM_G7` (only a local directory name — the `origin` remote remains `ITPM_Demo`, not the original team repository) and launch VS Code connected to WSL:

```bash
git clone https://github.com/npaw2005/ITPM_Demo.git ITPM_G7
cd ITPM_G7
code .
```

Confirm the VS Code status bar says **WSL: Debian** before continuing. Trust the workspace, install any remaining workspace-recommended extensions from `.vscode/extensions.json`, and use the VS Code integrated terminal connected to WSL — not a Windows PowerShell terminal.

### 1.6 Connect WSL's Chrome DevTools MCP to Windows Chrome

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
Read every Markdown file in this repository, plus .mcp.json and .vscode/extensions.json. Follow the repository setup instructions and .ai-standards/AGENTS.md. I am in WSL2 Debian; verify the distro and install only missing required Linux packages after explaining the apt commands and getting my approval for sudo. Do not install Chrome in WSL; Windows Chrome is already running with --remote-debugging-port=9222 and signed in to GitHub and Jira. Confirm this VS Code window is connected to the WSL workspace, and use the workspace-root .mcp.json as the Copilot MCP configuration. First verify http://127.0.0.1:9222/json/version from this WSL terminal. If WSL cannot reach it, inspect Windows %UserProfile%\.wslconfig and configure WSL so it can reach Windows Chrome at http://127.0.0.1:9222: prefer adding networkingMode=mirrored under [wsl2] (preserving any existing settings) if my Windows version supports it, or explain and set up the safest localhost-only alternative (such as an SSH/port-forward bridge to the Windows host without exposing port 9222 to the LAN) if mirrored networking is unavailable. Show the exact change before editing .wslconfig, and if you change it, pause and instruct me to run `wsl --shutdown` in Windows PowerShell and reopen Debian/VS Code (restarting Chrome only if it stopped responding on port 9222). Once the endpoint responds from WSL, help me start chromeDevTools from MCP: List Servers, then make a read-only Chrome DevTools MCP tool call in this same Copilot session to list open tabs. Do not claim it works based only on the config, curl, or tools available in another client/session. If a check fails, explain the exact human action needed and stop short of claiming success. Do not expose port 9222 to other machines or use a personal browser profile.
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

0. **Fresh PC setup (optional to record before the reboot, or live):** enable `Microsoft-Windows-Subsystem-Linux` and `VirtualMachinePlatform`, reboot, install WSL2 (`wsl.exe`) and Debian, add your user to `sudo`/`sudoers`, switch Debian to `testing`, install Linux tools (`git`, `gh`, `node`/`npm`), run `gh auth login`, install VS Code + extensions + GitHub OAuth, clone `ITPM_Demo`, and start `chromeDevTools` / `atlassian` MCP servers.
1. **PO:** open the backlog, explain why `DEMO-9` and `DEMO-10` need refinement, and demonstrate dragging a candidate to a sprint and back.
2. **SM/Dev (Niduka):** show the active sprint and `DEMO-1` / `DEMO-5`, self-assign the Dev subtask, ask Copilot to read and plan, and create the Jira-keyed branch.
3. **Dev:** create the bounded service-history specification, inspect the diff, commit, push the branch, and open the PR.
4. **Lead QA:** inspect the acceptance criteria and PR diff independently, prepare the QA matrix, record real evidence, and approve or request changes.
5. **SM:** show the merge restriction before approval; after approval, squash-merge and record the result in Jira.

Keep all demo work in `ITPM_Demo` and `DEMO`; do not use the original `ITPM_G7` remote or `SCRUM` project for the practice exercise.
