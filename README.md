# Portfolio Setup & AI Development Environment

This repository represents the initial setup of my modern, AI-powered development environment, completed as part of the portfolio project for **100Hires**. It documents the installation, configuration, and troubleshooting steps taken to establish a state-of-the-art workspace using Cursor IDE, Claude Code, and Codex.

---

## 🛠️ Installed Tools

A professional development environment relies on cutting-edge tools that boost developer velocity, code quality, and agentic capabilities. The following tools were successfully installed and integrated:

| Tool / Extension | Type | Primary Purpose | Key Features & Synergy |
| :--- | :--- | :--- | :--- |
| **Cursor IDE** | IDE / Editor | Core development environment | Built on VS Code with native AI features, integrated terminal, fast indexing, and advanced codebase search. |
| **Claude Code** | AI Assistant | Agentic coding & terminal execution | Command-line assistant that runs tests, edits files, searches codebases, and helps automate tasks directly in the workspace. |
| **Codex** | Extension | Code completion & synthesis | Real-time AI pair programming, offering context-aware autocomplete, inline explanations, and boilerplate generation. |

---

## 🚀 Completed Steps

To ensure a solid foundation, the following implementation plan was executed sequentially:

- [x] **Step 1: IDE Installation**
  - Downloaded and installed the **Cursor IDE** from the official website.
  - Imported core preferences and keyboard shortcuts to maintain keybindings consistency.
- [x] **Step 2: Extension Setup & AI Integration**
  - Opened the extensions marketplace in Cursor (`Ctrl+Shift+X`).
  - Searched for, installed, and configured the **Claude Code** add-on.
  - Searched for, installed, and configured the **Codex** add-on.
- [x] **Step 3: Account Authentication**
  - Completed the login flows for both Claude Code and Codex to link them securely with the IDE.
  - Verified active sessions and API connectivity to confirm real-time suggestions and command execution are functional.
- [x] **Step 4: Git Workspace Initialization**
  - Configured git identity variables locally (`user.name` and `user.email`) to match my GitHub profile.
  - Initialized a local workspace directory and set up standard Git files (e.g., `.gitignore`).
- [x] **Step 5: Remote Repository Association**
  - Created a new public repository on GitHub to host the portfolio.
  - Linked the local workspace to the remote repository.
- [x] **Step 6: Environment Documentation**
  - Authored this `README.md` to document the environment, tools, and troubleshooting logs.

---

## 🔍 Troubleshooting & Resolution Log

Setting up complex developer tools on Windows occasionally presents platform-specific quirks. Below is a detailed log of issues encountered during this setup and how they were systematically resolved:

### 1. Git Credential Manager Prompting in Non-Interactive Shells
* **Issue:** When verifying the connection to the remote repository inside the integrated terminal, the Git Credential Manager would occasionally block or hang when triggered in a non-interactive shell.
* **Analysis:** The standard Windows Git installation defaults to using the GUI credential manager, which can fail to render its dialog properly inside certain terminal emulator tabs.
* **Resolution:** 
  * Configured Git to use the standard secure Windows Credential Manager:
    ```bash
    git config --global credential.helper manager
    ```
  * Performed a one-time interactive push in an external Windows Terminal instance to complete the OAuth handshake and cache the credentials securely, resolving all subsequent non-interactive Git operations.

### 2. Windows Line Endings (CRLF) vs. Unix Line Endings (LF)
* **Issue:** Text editors on Windows use Carriage Return + Line Feed (`\r\n`) by default, which can cause formatting inconsistencies when code is pushed to Git or parsed by automated linting scripts.
* **Analysis:** Git tracks changes in line endings. If not managed, files written on Windows can trigger false differences or run-time script execution issues on Linux/Unix hosting servers.
* **Resolution:**
  * Enabled automatic line-ending conversion to handle this cleanly at the repository level:
    ```bash
    git config --global core.autocrlf true
    ```
  * This configuration ensures files are checked out with CRLF locally on Windows but normalized back to LF when committed to GitHub.

### 3. Extension Authentication Handshake Loop
* **Issue:** During the authorization phase for the Claude Code add-on, the browser redirect loop occasionally failed to pass the login token back to the Cursor editor.
* **Analysis:** High-security browser settings or aggressive pop-up blockers sometimes interfere with deep-linking protocols (`cursor://...`).
* **Resolution:**
  * Temporarily allowed the loop-back address in browser security settings.
  * Used the alternative manual authentication code provided in the login interface to paste the session token directly into the terminal, completing the authentication process seamlessly.

### 4. Customizing the Integrated Shell Profile in Cursor
* **Issue:** The default command-line profile in Cursor did not recognize some of the custom alias scripts.
* **Analysis:** The default shell profile was set to a legacy CMD instance rather than modern PowerShell Core or Git Bash.
* **Resolution:**
  * Updated Cursor's settings (`Ctrl+,`) to set PowerShell as the default terminal profile.
  * Verified that env paths were correctly inherited so commands like `git` and other global CLIs run flawlessly.

---

## 💻 Technical Environment Summary

To guarantee reproducibility, here is the technical footprint of the host environment:
* **Operating System:** Windows 10/11 (x64)
* **Git Version:** `2.51.2.windows.1`
* **Default Terminal:** PowerShell
* **Integrated Editor:** Cursor IDE

---

## 🎨 Visual Preview

Here is a conceptual view of how the modern workspace integrates seamlessly:

```mermaid
graph TD
    A[Cursor IDE] -->|Integrated Terminal| B[Claude Code CLI]
    A -->|Extensions Pane| C[Codex Completion Engine]
    A -->|Source Control| D[GitHub Public Repo]
    B -->|AI Context| A
    C -->|Inline Code| A
```

---

> *"The best way to predict the future is to invent it. An environment integrated with agentic AI assistants is the first step towards accelerated software delivery."*
