# Obsidian Git Sync Plugin — v1 Implementation

> One-button `Sync` (pull + commit + push) with a background auto-pull loop.
> Desktop-only, uses the system `git` binary, zero runtime dependencies.

## Goal

- A **ribbon button** (and command) that: `pull --rebase` → commit local changes → `push`.
- A **background poll** that `fetch`es every N seconds and auto-pulls when the remote is ahead.
- v2 targets (not in this note): instant cross-device notify (ntfy/webhook), conflict handling, mobile support via isomorphic-git.

## Prerequisites

- [ ] Vault is already a git repo with a remote (`git remote -v` shows it).
- [ ] `git push` / `git pull` work from the terminal **without a prompt** (SSH key or credential helper configured).
- [ ] Node + npm available for the build step.

### GitHub auth note (fine-grained PAT)

If using HTTPS + a token instead of SSH:

- Create a **fine-grained personal access token** at `https://github.com/settings/personal-access-tokens`.
- Scope it to the single vault repo.
- Give it **Contents: Read and write** repository permission (enough for pull/push).
- Store it with a git credential helper so the plugin never sees it:
  ```bash
  git config --global credential.helper store   # or 'osxkeychain' on macOS
  ```
  Then do one manual `git push` and enter the token as the password to cache it.

## File structure

```
YourVault/.obsidian/plugins/my-git-sync/
├── manifest.json
├── main.ts
├── package.json
└── tsconfig.json
```

## manifest.json

```json
{
  "id": "my-git-sync",
  "name": "My Git Sync",
  "version": "1.0.0",
  "minAppVersion": "1.0.0",
  "description": "One-button git sync (pull + commit + push) with background auto-pull.",
  "author": "you",
  "isDesktopOnly": true
}
```

`isDesktopOnly: true` because we shell out to the system `git`. Mobile support would need isomorphic-git (v2).

## main.ts

```ts
import { App, Plugin, PluginSettingTab, Setting, Notice } from "obsidian";
import { exec } from "child_process";
import { promisify } from "util";

const run = promisify(exec);

interface SyncSettings {
  pollIntervalSec: number;
  autoPull: boolean;
}

const DEFAULT_SETTINGS: SyncSettings = {
  pollIntervalSec: 120,
  autoPull: true,
};

export default class GitSyncPlugin extends Plugin {
  settings: SyncSettings;
  private pollHandle: number | null = null;
  private syncing = false;

  async onload() {
    await this.loadSettings();

    // Ribbon button
    this.addRibbonIcon("refresh-cw", "Git Sync", () => this.sync());

    // Command (bindable to a hotkey)
    this.addCommand({
      id: "git-sync-now",
      name: "Sync now (pull + commit + push)",
      callback: () => this.sync(),
    });

    this.addSettingTab(new SyncSettingTab(this.app, this));

    this.startPolling();
  }

  onunload() {
    this.stopPolling();
  }

  // Absolute path to the vault on disk
  private vaultPath(): string {
    // FileSystemAdapter exposes getBasePath(); cast keeps TS happy
    return (this.app.vault.adapter as any).getBasePath();
  }

  private async git(args: string): Promise<string> {
    const { stdout } = await run(`git ${args}`, { cwd: this.vaultPath() });
    return stdout.trim();
  }

  // Full sync: pull --rebase, then commit any local changes, then push
  async sync() {
    if (this.syncing) return;
    this.syncing = true;
    const notice = new Notice("Git: syncing…", 0);
    try {
      await this.git("pull --rebase --autostash");

      const status = await this.git("status --porcelain");
      if (status.length > 0) {
        await this.git("add -A");
        const stamp = new Date().toISOString();
        await this.git(`commit -m "vault sync ${stamp}"`);
        await this.git("push");
        notice.setMessage("Git: pushed local changes ✓");
      } else {
        notice.setMessage("Git: up to date ✓");
      }
    } catch (e: any) {
      notice.setMessage(`Git sync failed: ${e.message ?? e}`);
      console.error("[git-sync]", e);
    } finally {
      setTimeout(() => notice.hide(), 3000);
      this.syncing = false;
    }
  }

  // Background: fetch and auto-pull only if the remote is ahead
  private async pollOnce() {
    if (this.syncing) return;
    try {
      await this.git("fetch");
      // How many commits remote is ahead of local (HEAD..@{u})
      const behind = await this.git("rev-list --count HEAD..@{u}");
      if (parseInt(behind, 10) > 0 && this.settings.autoPull) {
        await this.git("pull --rebase --autostash");
        new Notice("Git: pulled remote changes ✓");
      }
    } catch (e) {
      console.error("[git-sync] poll error", e);
    }
  }

  startPolling() {
    this.stopPolling();
    const ms = Math.max(15, this.settings.pollIntervalSec) * 1000;
    // registerInterval auto-clears on unload
    this.pollHandle = this.registerInterval(
      window.setInterval(() => this.pollOnce(), ms)
    );
  }

  stopPolling() {
    if (this.pollHandle !== null) {
      window.clearInterval(this.pollHandle);
      this.pollHandle = null;
    }
  }

  async loadSettings() {
    this.settings = Object.assign({}, DEFAULT_SETTINGS, await this.loadData());
  }

  async saveSettings() {
    await this.saveData(this.settings);
    this.startPolling(); // restart with new interval
  }
}

class SyncSettingTab extends PluginSettingTab {
  constructor(app: App, private plugin: GitSyncPlugin) {
    super(app, plugin);
  }

  display(): void {
    const { containerEl } = this;
    containerEl.empty();

    new Setting(containerEl)
      .setName("Auto-pull on poll")
      .setDesc("Automatically pull when the remote is ahead.")
      .addToggle((t) =>
        t.setValue(this.plugin.settings.autoPull).onChange(async (v) => {
          this.plugin.settings.autoPull = v;
          await this.plugin.saveSettings();
        })
      );

    new Setting(containerEl)
      .setName("Poll interval (seconds)")
      .setDesc("How often to fetch and check for remote changes (min 15).")
      .addText((txt) =>
        txt
          .setValue(String(this.plugin.settings.pollIntervalSec))
          .onChange(async (v) => {
            const n = parseInt(v, 10);
            if (!isNaN(n)) {
              this.plugin.settings.pollIntervalSec = n;
              await this.plugin.saveSettings();
            }
          })
      );
  }
}
```

## package.json

```json
{
  "name": "my-git-sync",
  "version": "1.0.0",
  "description": "One-button git sync for Obsidian",
  "main": "main.js",
  "scripts": {
    "dev": "esbuild main.ts --bundle --external:obsidian --external:electron --format=cjs --platform=node --outfile=main.js --watch",
    "build": "esbuild main.ts --bundle --external:obsidian --external:electron --format=cjs --platform=node --outfile=main.js"
  },
  "devDependencies": {
    "obsidian": "latest",
    "esbuild": "^0.20.0",
    "typescript": "^5.0.0"
  }
}
```

Note `--platform=node` and `--external:electron` — required because we use `child_process`.

## tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2018",
    "module": "ESNext",
    "moduleResolution": "node",
    "lib": ["ES2018", "DOM"],
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["main.ts"]
}
```

## Build & install steps

1. [ ] Create `YourVault/.obsidian/plugins/my-git-sync/` and add the four files.
2. [ ] `npm install`
3. [ ] `npm run build` (produces `main.js`)
4. [ ] Obsidian → Settings → Community plugins → enable **My Git Sync**.
5. [ ] Click the ribbon icon (or run the "Sync now" command) to test.

## Key behaviors

- **`pull --rebase --autostash`** keeps history linear and stashes uncommitted work during a pull, so the fetch loop won't break mid-edit.
- **Poll loop only pulls, never pushes** — checks `HEAD..@{u}` and pulls only when remote is genuinely ahead. Pushing stays manual (the button) to avoid surprise commits.
- **`syncing` guard** stops the poll loop and a manual click from running git commands on top of each other.
- **Auth is out of scope** — v1 assumes the machine can already push/pull without a prompt.

## Known gaps → v2 backlog

- [ ] **No instant cross-device signal** — other devices pick up changes on their next poll (up to `pollIntervalSec` late). Instant notify = ntfy.sh or GitHub webhook + pub/sub.
- [ ] **Merge conflicts** surface as a failed rebase in the notice + console; not auto-resolved.
- [ ] **Desktop only** — mobile needs isomorphic-git instead of `child_process`.
- [ ] Consider debouncing/auto-sync on file save.
- [ ] Consider a status-bar indicator showing last sync time / ahead-behind counts.

## Reference

- Popular prior art: `obsidian-git` (Vinzent03) — worth reading before building your own.
- `isomorphic-git` — pure-JS git for the eventual mobile path.
