# Run n8n Locally (No Docker) — `npx` & `npm -g`

A concise guide to run **n8n** on your machine using **Node.js** tools. Covers **npx** (on-demand) and **npm -g** (global install) with macOS/Windows notes.

---

## Prerequisites
- **Node.js + npm** installed  
  - Check:
    ```bash
    node -v
    npm -v
    ```
  - Download LTS if missing: https://nodejs.org

> n8n UI: `http://localhost:5678`  
> Data folder (workflows, credentials):  
> • macOS/Linux: `~/.n8n`  
> • Windows: `%USERPROFILE%\.n8n`

---

## Method 1 — `npx` (fastest to try)
Run without a permanent install.

```bash
npx n8n
```

**Change port (if 5678 is busy):**
- macOS/Linux:
  ```bash
  export N8N_PORT=5680 && npx n8n
  ```
- Windows (PowerShell):
  ```powershell
  $env:N8N_PORT=5680; npx n8n
  ```

**Public test webhook (temporary, not for production):**
```bash
npx n8n start --tunnel
```

**Stop:** `Ctrl + C`

**Remove program cache only:**
```bash
npm cache clean --force
```

**Wipe all n8n data (irreversible):**
- macOS/Linux:
  ```bash
  rm -rf ~/.n8n
  ```
- Windows (PowerShell):
  ```bash
  Remove-Item -Recurse -Force $env:USERPROFILE\.n8n
  ```

---

## Method 2 — `npm -g` (best for daily local use)
Installs n8n as a global command.

### macOS (recommended no-sudo setup)
```bash
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=$HOME/.npm-global/bin:$PATH' >> ~/.zshrc && source ~/.zshrc
npm install -g n8n
n8n
```

### Windows (PowerShell)
```powershell
npm install -g n8n
n8n
```

**Change port:**
- macOS/Linux:
  ```bash
  export N8N_PORT=5680 && n8n
  ```
- Windows (PowerShell):
  ```powershell
  $env:N8N_PORT=5680; n8n
  ```

**Update:**
```bash
npm update -g n8n
```

**Remove program cache only:**
```bash
npm cache clean --force
```
**Uninstall:**
```bash
npm uninstall -g n8n
```

---

## Troubleshooting (Quick)
- **EACCES on macOS when installing globally** → use the **no-sudo** prefix steps above (or install Node via `nvm` and then `npm i -g n8n`).
- **`n8n: command not found` after install**  
  - Ensure global bin is in `PATH`:
    - macOS: `~/.npm-global/bin`
    - Windows: `%APPDATA%\npm` (open a new terminal after install)
- **Port already in use** → set `N8N_PORT` as shown above.
- **Reset to a clean state** → delete the data folder (`~/.n8n` or `%USERPROFILE%\.n8n`).

---

## Quick Comparison

| Method     | Installs Permanently | Data Persists | Isolation | Best For                 |
|------------|----------------------|---------------|-----------|--------------------------|
| `npx n8n`  | No                   | Yes           | No        | Quick tests / learning   |
| `npm -g`   | Yes                  | Yes           | No        | Daily local development  |

---

## Notes
- Both methods store data in the same user data folder; uninstalling the app does **not** delete your workflows unless you remove that folder.
- `--tunnel` is for short-term testing only; do not expose local n8n publicly for long periods.

---

**— Behzad**
