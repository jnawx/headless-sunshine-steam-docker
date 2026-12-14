# headless-sunshine-steam-docker — agent notes

## Komodo deployment
- Komodo Core API: `http://192.168.1.3:9120`, auth headers `X-Api-Key`/`X-Api-Secret` from `$KOMODO_API_KEY`/`$KOMODO_API_SECRET`. Komodo 2.2.0.
- Server `nawxserver` (192.168.1.3), server_id `6a5036af4f3bbb74a8de0337`. Stack `cloud-gaming`, stack id `6b1ef2e91cdee88430450208`.
- Deploy: `POST /execute/DeployStack` with body `{"stack":"<stack id>"}` (field name is `stack`, not `server_id`/`id`).
- The stack's build context on the host is `/etc/komodo/stacks/cloud-gaming` (a git clone of this repo). `DeployStack` does NOT always rebuild the image — after pushing, either redeploy or manually `git pull && docker compose build && docker compose up -d` there with `NVIDIA_GPU_ID=0` exported.
- Komodo's `info.deployed_hash` can lag reality; verify with `docker inspect` on the host.

## Remote command execution pattern
- No direct SSH/docker access from the agent sandbox. Run commands on the host via Komodo: `POST /write/CreateAction` with a `.ts` action using `komodo.execute_server_terminal({server:"nawxserver", terminal:"<name>", command:...})`, then `POST /execute/RunAction`.
- RunAction often returns 500 on first call but the action still executes; retry once and collect output from the diag receiver at `http://172.22.0.16:18099/<name>` (host curls the output file back).
- `terminal` tool rejects extra fields (`description`, `summary_hint`, `timeout_value`) — only `command` and `summary`/`timeout` are valid.

## Wine setup (critical gotchas)
- Ubuntu 24.04 `wine` metapackage installs the **32-bit** loader at `/usr/bin/wine`; 64-bit exes fail with `ShellExecuteEx failed: Bad EXE format`. The `wine64` package ships `/usr/lib/wine/wine64` but **no `/usr/bin/wine64` symlink** — always use the full path.
- A prefix created by the 32-bit loader refuses 64-bit apps ("is a 32-bit installation"). Prefixes must be initialized with the same loader bitness: `/usr/lib/wine/wine64 wineboot --init`.
- `launch-wine` prefers `/usr/lib/wine/wine64` when present.

## GTA6 (MiniXS) launch chain
Sunshine app `GTA6 (MiniVI Launcher)` → `/usr/bin/minivi-launcher` (native Linux, dpkg `mini-xs-launcher` 0.2.21) → reads `~/.local/share/minixs-launcher/config.json` (`linux_runner.command` must be `/usr/lib/wine/wine64`) → runs `builds/v2.1.2/MiniXS.exe play` under wine64 with `WINEPREFIX=/games/WinePrefixes/GTA6`.
- `MiniXS.exe play` needs `LARP_GAME_DIR` (set to `/games/CustomGames/GTA6/Game` in the Sunshine app env) or it exits "no title executable specified". `VICTORY_HOME=/games/CustomGames/GTA6` also set.
- The game payload (`game_scarlett_master.exe`) is an Xbox Series X dump; it only runs through the MiniXS compatibility runtime (`play` subcommand), never directly.
- Verified working up to title init (shader replacement, title DLL binding, input prompts). A later `larp::copyback` error ("no readback buffer ... WaterTarget") is a MiniXS runtime limitation, not a stack misconfiguration.
- Launcher config dir must be seeded as `gamer` AFTER user creation in the Dockerfile (`install --owner=gamer` fails if the user doesn't exist yet).