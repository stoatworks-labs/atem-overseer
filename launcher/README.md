# Atem Overseer — desktop app

A small menu-bar desktop app for Atem Overseer: pick a network interface + port,
Start/Stop the server, open the dashboard, and run it from the system tray.
Built with [Tauri v2](https://tauri.app) using the fleet's reusable
[av-launcher](https://github.com/stoatworks-labs/av-launcher) shell.

Download an installer from
[Releases](https://github.com/stoatworks-labs/atem-overseer/releases).

> **Fully self-contained.** Because Atem Overseer is a Node app, this bundle
> embeds a Node runtime **and** the whole app (server + built dashboard).
> Nothing needs to be installed — no Node, no separate checkout. Just download
> and run.

> **Signing.** Released macOS builds are signed and notarised, so they open
> normally. The Windows installer is unsigned: "More info" → "Run anyway" once.
> A copy you build yourself is unsigned; [SIGNING.md](SIGNING.md) covers what
> that means on macOS.

On macOS the app asks for **Local Network** access the first time it opens. Say yes: without it,
the app can't connect to any ATEM on your network. If it's off, the app says so when it starts,
and you can turn it on in System Settings > Privacy & Security > Local Network.

## What it does

- Lists bindable network interfaces + a port field (defaults to 4700).
- **Start/Stop** the embedded Overseer server.
- **Open** the dashboard in your browser.
- Lives in the system tray; the panel themes itself to Atem Overseer's palette
  (carried in `src-tauri/launcher.toml`).

## Build

```bash
cd launcher
npm ci
bash scripts/prepare.sh        # build app + embed Node runtime for this platform
npm run tauri build            # produces installers under src-tauri/target/release/bundle
```

To stage a Node runtime for a different platform, set `NODE_PLATFORM`
(e.g. `NODE_PLATFORM=win-x64 bash scripts/prepare.sh`).

The embedded runtime (`src-tauri/node[.exe]`) and app tree
(`src-tauri/atem-overseer-app/`) are produced by `prepare.sh` and git-ignored;
they ship inside the bundle.

## The shell

The panel/tray shell (`src/`, `src-tauri/src/`, `src-tauri/crates/`,
`Cargo.lock`) is a file-for-file copy of
[av-launcher](https://github.com/stoatworks-labs/av-launcher) at `86f7c69`;
only `src-tauri/launcher.toml` (config + theme), `tauri.conf.json`,
`Info.plist`, `entitlements.plist`, the icons and `scripts/prepare.sh` are
app-specific. Refresh the shell by copying those files from a newer
av-launcher checkout, not by editing them here.
