# AGENTS.md — Rojo Fork (EricsenSemedo/rojo)

Fork of `rojo-rbx/rojo` on the `headless-api` branch (boatbomber's PR #639).
Adds a HeadlessAPI with `ConnectAsync()` for programmatic Rojo connections.

## Why This Fork Exists

The official Rojo plugin requires a manual "Connect" click in Studio. PR #639
adds a `game.Rojo` ModuleScript that other plugins can `require()` to call
`ConnectAsync()` programmatically. This fork uses that branch until PR #639
merges upstream — at which point this fork can be retired.

## Key Facts

- **Branch:** `headless-api`
- **Version:** 7.7.0-rc.1 (protocol 5)
- **CLI binary:** `target/release/rojo`
- **Studio plugin:** Built from `plugin.project.json` → `Rojo.rbxm`
- **Plugin install path (Linux/Vinegar):** `~/.local/share/vinegar/prefixes/studio/drive_c/users/ericsens/AppData/Local/Roblox/Plugins/Rojo.rbxm`

## Build

```bash
# Prerequisites: Rust (cargo), git submodules initialized
git submodule update --init --recursive

# Build CLI
cargo build --release

# Build Studio plugin (use any rojo binary to build)
./target/release/rojo build plugin.project.json -o Rojo.rbxm

# Install plugin to Studio
cp Rojo.rbxm ~/.local/share/vinegar/prefixes/studio/drive_c/users/ericsens/AppData/Local/Roblox/Plugins/
```

## Sync Upstream

```bash
git fetch upstream master
git merge upstream/master
# Rebuild CLI + plugin after merging
```

## HeadlessAPI Interface

The forked Rojo plugin places a ModuleScript at `game.Rojo`. Usage from another plugin:

```lua
local RojoModule = require(game:WaitForChild("Rojo"))
local API = RojoModule.API

-- Request permission (one-time popup)
API:RequestAccess(plugin, { "ConnectAsync", "DisconnectAsync", "Connected" })

-- Connect/disconnect
API:ConnectAsync("localhost", "34872")
API:DisconnectAsync()

-- Check state
local isConnected = API.Connected  -- boolean
```

## Used By

- **Stitch** (`~/projects/Stitch`) — Roblox UI framework. Uses this fork for
  zero-click Rojo sync during development.
