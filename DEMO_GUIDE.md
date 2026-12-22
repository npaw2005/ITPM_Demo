# Live Demo: AI-Assisted WSL2 Debian Testing, Copilot, Jira, and Pull Requests

This facilitator runbook uses the isolated `ITPM_Demo` GitHub repository and `DEMO` Jira project. It is written for a **clean Windows PC (from scratch)** with an **AI-first setup flow**: you manually bootstrap WSL2 Debian, `sudo`, VS Code (with the **WSL** extension), **Windows Node.js LTS**, Windows Chrome (with remote debugging), and **GitHub Copilot CLI** — then let **Copilot CLI** switch Debian's APT sources to `testing` and let **VS Code Copilot Agent** handle the remaining repo setup (reading docs, installing Linux tools & extensions, configuring `chromeDevTools` via WSL interop with Windows `node.exe` — **no `networkingMode=mirrored` needed** — and verifying MCP servers) before transitioning into the PO, Dev, and QA demo.

The original `SCRUM` project and `ITPM_G7` GitHub repository remain separate from this demo. The product stack is still undecided; the demo exercises two documentation-only product specifications and their QA evidence, not an implemented application.

## Before recording

- Confirm you are on **Windows 10/11** with **WSL2**, **Administrator access** on Windows, and working internet access. *(No `networkingMode=mirrored` is required in `.wslconfig`, so Windows TUN VPNs such as `xray_tun` continue working cleanly in default NAT mode.)*
- Decide whether to record **Section 1.1** (enabling Windows features, rebooting, and installing WSL2/Debian) or complete the Windows reboot before hitting record.
- Ensure Google Chrome is installed on Windows (do **not** install Chrome inside WSL).
- Have GitHub (with Copilot access), Atlassian, and Slack access ready. The PM and lead QA should join public Slack channel [`#itpm-demo`](https://app.slack.com/client/T0CUAQEF3BN/C0CU1SZ13AB).
- Ask the lead QA to use a GitHub account different from the PR author; GitHub does not count the PR author as an approving reviewer.
- Confirm `DEMO Sprint 1` is active, `DEMO-1`/`DEMO-2` and their Dev/QA subtasks are in it, the two PO candidates are in the backlog, and the `main` ruleset requires a PR and one approval.
- The Jira app is connected to `#itpm-demo` and the `DEMO` project. The Slack connection posts issue-created notifications; it does not restore the deleted assignee-update automation.
- Keep secrets, tokens, and personal browser content out of the recording.

## 1. AI-assisted setup: WSL2 Debian Testing, VS Code, and Windows Chrome MCP

> **Manual vs. AI boundary:** Steps **1.1–1.3** are quick manual bootstraps. From **1.4** onward, Copilot handles the config edits, checks, and extension installs while you approve a few human-only actions (running `apt full-upgrade`, browser OAuth, Workspace Trust, and starting MCP servers in the UI).

### 1.1 Enable Windows features, install WSL2 + Debian, and launch Windows Chrome

Enable these **two** Windows features (leave **Hyper-V** and **Windows Hypervisor Platform** unchecked):

- `Microsoft-Windows-Subsystem-Linux` (**Windows Subsystem for Linux**)
- `VirtualMachinePlatform` (**Virtual Machine Platform**)

Via **Turn Windows features on or off** (GUI) **or** elevated PowerShell:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux -NoRestart
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart
```

**Restart Windows** after enabling them.

After rebooting, open **Windows PowerShell as Administrator** to install WSL2 (`wsl.exe`) and Debian:

```powershell
wsl --install --no-distribution
wsl --set-default-version 2
wsl --version
wsl --install -d Debian
```

*(If `wsl --install` is unavailable or you prefer `winget`, install WSL with `winget install --id Microsoft.WSL -e` first.)*

When Debian launches for the first time, create your Linux username and password (remember the exact username for **1.2**). Back in PowerShell, confirm `VERSION` is `2`:

```powershell
wsl --list --verbose
```

*(If it shows `1`, run `wsl --set-version Debian 2`.)*

Start **Windows Chrome** now with the dedicated debugging profile and sign in to GitHub and Jira so it is already running when Copilot checks it later:

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="C:\chrome-debug-profile"
```

### 1.2 Add your user to `sudoers` and relogin

On a fresh WSL Debian image, `sudo` may not be installed and your user may not be in the `sudo` group. Open Debian as `root` from **Windows PowerShell**:

```powershell
wsl -d Debian -u root
```

Install `sudo` and add your user to the `sudo` group (replace `<username>` with your Linux username):

```bash
apt update
apt install -y sudo
usermod -aG sudo <username>
```

*(Optional — for seamless no-password `sudo` during the demo)* add a validated drop-in rule:

```bash
echo '<username> ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/90-<username>-nopasswd
chmod 0440 /etc/sudoers.d/90-<username>-nopasswd
visudo -cf /etc/sudoers.d/90-<username>-nopasswd
```

*(Only use `NOPASSWD` on a dedicated local demo/dev machine. Remove `/etc/sudoers.d/90-<username>-nopasswd` afterward if you want password prompts restored.)*

Exit the root shell and relogin cleanly so group membership reloads:

```bash
exit
```

In **Windows PowerShell**:

```powershell
wsl --terminate Debian
wsl -d Debian
```

Verify `sudo`:

```bash
groups
sudo -v
```

*(If `NOPASSWD` is enabled, `sudo -n true && echo "sudo works without a password"` should succeed silently.)*

### 1.3 Install base tools + Copilot CLI on Debian, and VS Code (+ WSL extension) on Windows

> **Important (`npm` version warning before switching to Testing):**
> The `@github/copilot` npm package requires **Node.js 22+ (npm 10+)**. Fresh Debian Stable ships older Node.js versions:
> - **Debian 12 (`bookworm`):** Node.js **18.20.x** (too old)
> - **Debian 13 (`trixie`):** Node.js **20.19.x** (too old)
> - **Debian `testing` (`forky`):** Node.js **24.x** (works after switching!)
>
> So **before** switching to `testing`, use GitHub's **standalone Copilot CLI installer** (no Node.js 22 needed, and no duplicate Node install later).

In **Debian**, install `ca-certificates`, `curl`, `git`, and **GitHub Copilot CLI**:

```bash
sudo apt update
sudo apt install -y ca-certificates curl git
curl -fsSL https://gh.io/copilot-install | bash
```

*(Verify `copilot --version`; if your shell says `command not found`, reopen Debian or check `$HOME/.local/bin` is on `PATH`.)*

<details>
<summary>Alternative: if you specifically want to install Copilot CLI via <code>npm</code> before switching to Testing</summary>

Install Node.js 22 LTS using `nvm` first, then install `@github/copilot`:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source "$HOME/.nvm/nvm.sh"
nvm install 22
node --version   # Must be v22.x or higher
npm --version    # Must be 10.x or higher
npm install -g @github/copilot
```

*(Only use this fallback if you prefer npm; otherwise the standalone installer above keeps your Node.js setup clean for Debian Testing's native Node.js 24.x.)*
</details>

On **Windows**, install **VS Code** (check **Add to PATH** in the installer, or use `winget`) and install the **WSL** extension manually **before** running `code .` from Debian so it launches straight into **WSL: Debian**:

```powershell
winget install --id Microsoft.VisualStudioCode -e --accept-package-agreements --accept-source-agreements
```

Open a new PowerShell window (so `code` is on `PATH`), install the **WSL** extension, and install **Node.js LTS on Windows** (needed so WSL can spawn Windows `node.exe` via WSL interop to reach Windows Chrome on `http://127.0.0.1:9222` without enabling `networkingMode=mirrored`):

```powershell
code --install-extension ms-vscode-remote.remote-wsl
winget install --id OpenJS.NodeJS.LTS -e --accept-package-agreements --accept-source-agreements
```

*(You can also install the **WSL** extension from the VS Code Extensions panel by searching **WSL** / `ms-vscode-remote.remote-wsl`. Copilot in VS Code will install the remaining workspace extensions from `.vscode/extensions.json`. Verify Windows Node is at `C:\Program Files\nodejs\node.exe`.)*

### 1.4 Let Copilot CLI switch Debian to `testing`, then run the upgrade

In **Debian**, launch Copilot CLI and sign in with `/login`:

```bash
copilot
```

Once signed in, paste this prompt into **Copilot CLI**:

```text
I am on a fresh WSL2 Debian install and want to switch this distro to the Debian testing branch. First inspect /etc/os-release, /etc/apt/sources.list, and /etc/apt/sources.list.d/ to check whether this image uses traditional sources.list or DEB822 debian.sources (and note the exact keyring path, such as debian-archive-keyring.pgp or .gpg). Back up whichever file is active, then update it to use testing, testing-updates, and testing-security with components main contrib non-free-firmware (do not duplicate both formats, and do NOT include testing-backports because Debian testing has no backports suite). Show me the exact file change and verify there are no syntax or duplicate-source issues. Do NOT run apt full-upgrade yourself — stop and notify me when the sources are ready so I can run sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove -y manually.
```

Exit Copilot CLI (`/exit` or `Ctrl+C` twice) or open a second Debian tab, then run the upgrade yourself:

```bash
sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove -y
```

Confirm Debian is now on **testing**:

```bash
cat /etc/os-release
cat /etc/debian_version
```

*(You can skip installing `gh`, `nodejs`, and `npm` manually — Copilot Agent in **1.6** will install them and handle the GitHub CLI keyring automatically if needed.)*

### 1.5 Clone the demo repo and open VS Code in WSL

In the **Debian** terminal, clone `ITPM_Demo` into a local folder named `ITPM_G7` (only a local directory name — the `origin` remote remains `ITPM_Demo`, not the original team repository) and launch VS Code connected to WSL:

```bash
git clone https://github.com/npaw2005/ITPM_Demo.git ITPM_G7
cd ITPM_G7
code .
```

1. Confirm the VS Code bottom-left status bar says **WSL: Debian**.
2. Click **Yes, I trust the authors** when prompted for Workspace Trust.
3. Complete **VS Code GitHub OAuth**: click the **Accounts** icon in the bottom-left corner → **Sign in with GitHub**, and authorize in the browser (separate from `gh auth login`).

### 1.6 Hand off workspace, extension, and MCP setup to Copilot Agent

Open **Copilot Chat** in **Agent** mode inside the **WSL: Debian** VS Code window (if Copilot Chat isn't visible yet, install `GitHub.copilot-chat` from Extensions or run `code --install-extension GitHub.copilot-chat` in the WSL terminal).

Paste this single setup prompt into **Copilot Agent**:

```text
Read every Markdown file in this repository, plus .mcp.json and .vscode/extensions.json. Follow the repository setup instructions and .ai-standards/AGENTS.md.

1. Linux tools & GitHub CLI: Confirm this VS Code window is connected to the WSL2 Debian Testing workspace (inspect `/etc/os-release`). Install any missing required Linux packages using `apt`: `ca-certificates`, `curl`, `git`, `gh`, `nodejs`, and `npm` (explain the commands before using `sudo`). If `gh` is not available in Debian testing (`Unable to locate package gh`), do NOT mix Debian unstable/sid — instead add GitHub's official APT keyring and repository (`/etc/apt/keyrings/githubcli-archive-keyring.gpg` and `/etc/apt/sources.list.d/github-cli.list` pointing to `https://cli.github.com/packages stable main`), run `sudo apt update`, and install `gh`. Verify `git --version`, `gh --version`, `node --version`, `npm --version`, and `npx --version`. Then check `gh auth status`; if not authenticated, stop short of claiming it is ready and tell me to run `gh auth login --hostname github.com --git-protocol https --web`. Do not install Chrome in WSL; Windows Chrome is already running with --remote-debugging-port=9222 and signed in to GitHub and Jira.

2. Extensions: Inspect .vscode/extensions.json and install any missing recommended VS Code extensions using `code --install-extension` from the WSL integrated terminal, then verify which ones are installed.

3. Windows Chrome MCP via WSL interop (NO mirrored mode): Do NOT add `networkingMode=mirrored` to Windows %UserProfile%\.wslconfig — keep WSL2 in default NAT mode so Windows TUN VPNs (like xray_tun) stay isolated from WSL and do not break outbound internet. Verify `/mnt/c/Program Files/nodejs/node.exe` exists and verify Windows Chrome is responding on Windows loopback with `powershell.exe -NoProfile -Command "Invoke-RestMethod -Uri 'http://127.0.0.1:9222/json/version' | Select-Object Browser"`. Configure Chrome DevTools MCP to launch Windows `node.exe` directly via WSL interop (stdio bridged across WSL interop, so `127.0.0.1:9222` hits Windows loopback directly):
   - command: "/mnt/c/Program Files/nodejs/node.exe"
   - cwd: "/mnt/c"
   - args: ["C:\\Program Files\\nodejs\\node_modules\\npm\\bin\\npx-cli.js", "-y", "chrome-devtools-mcp@latest", "--browserUrl", "http://127.0.0.1:9222"]
   Prefer updating the local/user Copilot MCP config (e.g. `~/.copilot/mcp-config.json` or VS Code user `mcp.json`) so the workspace-root `.mcp.json` stays clean for other platforms — or if VS Code only picks up the workspace `.mcp.json` for this session, explain before editing it and remind me NOT to commit the Windows-specific path. Do NOT duplicate the same server across multiple MCP config files, and do NOT expose port 9222 to other machines.

4. MCP verification: Guide me to start `chromeDevTools` (and `atlassian` when needed, completing its browser OAuth for itpmgroup.atlassian.net) from MCP: List Servers. Then make a read-only Chrome DevTools MCP tool call in this same Copilot session to list open tabs. Do not claim it works based only on the config, Windows Invoke-RestMethod check, or tools available in another client/session. If any check fails, explain the exact human action needed and stop short of claiming success. Never use a personal browser profile, paste tokens into chat, or commit credentials.
```

> **Quick reference — what still needs your click:**
> - **GitHub OAuth** in VS Code (Accounts menu) and **`gh auth login`** in browser.
> - **Workspace Trust** prompt when `code .` opens.
> - **Starting MCP servers** from **MCP: List Servers** and completing first-time **Atlassian OAuth** (`itpmgroup.atlassian.net`) in the browser.
> - Approving **PR reviews/merges** in GitHub.

Once Copilot confirms Chrome DevTools MCP lists open tabs (and Atlassian MCP is ready), transition directly into **Section 2 (PO)**, **Section 3 (Dev)**, and **Section 4 (QA)**.

*(Reference note: Launching `/mnt/c/Program Files/nodejs/node.exe` via WSL interop bridges stdin/stdout across the WSL boundary and lets `node.exe` connect directly to Windows `http://127.0.0.1:9222` — completely unaffected by WSL2 NAT mode or TUN VPNs like `xray_tun`. Do not commit machine-specific `/mnt/c/...` paths to the shared repo `.mcp.json`.)*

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

0. **Manual bootstrap:** enable `Microsoft-Windows-Subsystem-Linux` and `VirtualMachinePlatform`, reboot, install WSL2 (`wsl.exe`) + Debian, launch Windows Chrome with remote debugging (logged into GitHub & Jira), configure `sudo`/`sudoers` and relogin, install `ca-certificates curl git` + standalone Copilot CLI (`https://gh.io/copilot-install`), and on Windows install VS Code + **WSL** extension (`ms-vscode-remote.remote-wsl`) + **Node.js LTS** (`winget install --id OpenJS.NodeJS.LTS -e`).
1. **AI-assisted Debian Testing upgrade:** run `copilot` (`/login`) to back up and switch APT sources to `testing`, run `sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove -y`, then go straight to `git clone` `ITPM_Demo` and `code .`.
2. **AI-assisted VS Code setup:** trust the workspace, sign in with GitHub OAuth, and paste the **1.6** Copilot Agent prompt to install `gh`/`nodejs`/`npm` (adding GitHub's official APT keyring/repo if `gh` isn't in Debian `testing`), install extensions, verify `gh auth`, configure `chromeDevTools` via WSL interop with Windows `node.exe` (no `networkingMode=mirrored`), start MCP servers, and verify Chrome DevTools tabs.
3. **PO:** open the backlog, explain why `DEMO-9` and `DEMO-10` need refinement, and demonstrate dragging a candidate to a sprint and back.
4. **SM/Dev (Niduka):** show the active sprint and `DEMO-1` / `DEMO-5`, self-assign the Dev subtask, ask Copilot to read and plan, and create the Jira-keyed branch.
5. **Dev:** create the bounded service-history specification, inspect the diff, commit, push the branch, and open the PR.
6. **Lead QA:** inspect the acceptance criteria and PR diff independently, prepare the QA matrix, record real evidence, and approve or request changes.
7. **SM:** show the merge restriction before approval; after approval, squash-merge and record the result in Jira.

Keep all demo work in `ITPM_Demo` and `DEMO`; do not use the original `ITPM_G7` remote or `SCRUM` project for the practice exercise.
