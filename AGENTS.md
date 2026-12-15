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

## GTA6 (VODKA) launch chain
Sunshine app `GTA6 (VODKA / GE-Proton)` → `/usr/local/bin/launch-vodka /games/CustomGames/GTA6/Game --console series-s` → `/opt/vodka/vodka/linux/run.sh` (play mode, forwards `--execute`) → `vodka.exe run Z:\...\game_scarlett_master.exe` under GE-Proton 11-18 via umu-run (`VODKA_RUNNER=proton`, `PROTONPATH=/opt/ge-proton/GE-Proton11-18`).
- The game payload (`game_scarlett_master.exe`) is an Xbox Series X dump; it only runs through the VODKA compatibility layer, never directly.
- VODKA state (persisted in the DATA_DIR home volume): saves `~/.local/share/vodka/data` (`settings.ini` per TitleID `7952987A`), cache `~/.cache/vodka` (`last-run.log`, pipeline blobs), prefix `~/.local/share/vodka/proton`.
- VODKA runtime DLLs live beside `vodka.exe` in `/opt/vodka/vodka/`: `dlss/` (nvngx_dlss, nvngx_dlssd), `streamline/` (sl.interposer, sl.dlss_g, sl.reflex...), `mfg/MFGUnlocker.dll`. VODKA auto-discovers them; `LARP_STREAMLINE_DIR`/`LARP_DLSS_PATH`/`LARP_MFG_UNLOCKER` env vars override (run.sh maps Linux→Windows paths).
- On this host (RTX 3060, 12 GB) VODKA selects the NVIDIA adapter, makes the D3D12 device and runs Reflex. The old MiniVI/MiniXS launcher was removed from the stack in favour of VODKA; the running container carried dpkg `mini-xs-launcher` until the next rebuild.
- Config dirs must be seeded as `gamer` AFTER user creation in the Dockerfile (`install --owner=gamer` fails if the user doesn't exist yet).

## Sunshine apps (Sunlight interface)
- Seeded from `sunshine-config/apps.json` → `/usr/local/share/headless-sunshine-steam/apps.json` → `~/.config/sunshine/apps.json`, but the entrypoint only installs it when the live file does NOT exist. The live file lives in the persistent home volume and survives rebuilds — to change the app list, edit it in the container (or delete it to re-seed) and restart Sunshine.
- Intended app list: Desktop, Low Res Desktop, Steam Big Picture, GTA6 (VODKA / GE-Proton). Heroic and Steam Desktop apps were dropped on request; they remain installed in the image.
- App icons live in `sunshine-config/images/` (e.g. `gta6.png`, official Rockstar Store cover art cropped square to 512px), COPY'd into `/usr/share/sunshine/` by the Dockerfile; apps.json references them via `image-path: gta6.png`.
- The entrypoint removes a stale `/tmp/.X0-lock` before starting Xorg; without this an unclean container restart wedges the stack in a "Server is already active for display 0" restart loop.

## Gamepad / controller input (virtualhid)
- Sunshine virtual gamepad (ds5/x360 virtual pad for Moonlight controller input) uses **/dev/uhid**, NOT just /dev/uinput. Mouse/keyboard passthrough use uinput, so those worked while the gamepad was dead — a misleading symptom.
- Symptom when /dev/uhid is missing: log shows "Gamepad ds5 is disabled due to No such file or directory" and NO virtual gamepad input device is ever created (only Mouse/Keyboard passthrough events appear).
- Fix (baked into the stack):
  - compose.yaml: map /dev/uhid:/dev/uhid in devices: AND add cgroup rule "c 10:239 rwm" (uhid is misc major 10, minor 239 on this host; verify with stat -c "%t %T" /dev/uhid on the host).
  - Dockerfile entrypoint: the host /dev/uhid is crw------- root root, but Sunshine runs as gamer. add_device_group cannot help (uhid group is root and the 600 mode grants no write), so the entrypoint explicitly chowns /dev/uhid to gamer.
- The virtual gamepad input device is created lazily on Moonlight client connect, not at startup — at idle you still only see Mouse/Keyboard passthrough events. Verify via the log (no ds5 error) and by connecting a client.
- "gamepad = x360" in sunshine.conf selects the pad type; the default ds5 backend also needs /dev/uhid. Both gamepad and gamepad_driver=virtualhid are valid knobs.

## Texture glitching / VODKA graphics settings
- Symptom: textures "bugging out" (shimmer, wrong colors, pop-in, corruption) on first play.
- Root causes (in order of likelihood):
  1. Shader cache not pre-warmed — VODKA translates shaders on-the-fly; incomplete translation = garbage textures. Fix: run run.sh --prepare full /path/to/game before playing.
  2. Default upscaler (TAAU at 720p internal) causes temporal instability during motion. Fix: switch to DLSS Quality on NVIDIA cards.
  3. Texture streaming under pressure — game internal budget may be set for Series S (8GB) even on 96GB VRAM cards. Fix: texture_detail=full, texture_streaming_quality=ultra.
- Settings baked into entrypoint (seed block after steam-register-library):
  - upscaler = dlss, upscaler_mode = quality, upscaler_sharpening = 0.3
  - texture_detail = full, texture_streaming_quality = ultra, max_tex_upgrades_per_frame = 20
- The seed block only changes keys still at "default", so user F10 menu changes are never overwritten.
- VODKA settings.ini location: ~/.local/share/vodka/data/<title-id>/settings.ini (persisted in DATA_DIR volume).
- Shader prep syntax: run.sh --prepare full|balanced|fast GAME_DIR (NOT --prepare-mode).
- F9 in-game shows VRAM usage and render/output sizes for debugging.

## Jagged clothing textures (anisotropic filtering)
- Symptom: jagged/aliasing artifacts specifically on clothes/fabric, even after shader prep.
- Root cause: the title ships anisotropicFiltering=0 (off) in its settings.xml. Without
  aniso filtering, high-frequency fabric patterns viewed at an angle shimmer/alias badly.
  This is separate from the general texture-glitch fix above.
- Fixes baked into the entrypoint seed block:
  - settings.xml: anisotropicFiltering 0 -> 8 (the actual fix for jagged cloth).
  - settings.ini: ped_max_texture_quality=ultra, ped_prop_max_texture_quality=ultra,
    subsurface_scatter_quality=ultra (skin), hair_gpu_memory_budget=ultra.
  - upscaler_sharpening reduced 0.3 -> 0.2 (less sharpening amplifies cloth aliasing).
- Note: settings.xml lives in the game storage dir and is rewritten by the game on exit,
  so the entrypoint re-applies the aniso fix every start. User in-game aniso changes would
  be reverted to 8 on next boot; adjust the seed block if a different value is preferred.
- If jagged cloth persists at aniso=8, the DLSS Quality upscaler (720p internal) may be
  the limiter for fine fabric detail; try upscaler_mode=native (DLAA) to trade FPS for
  cleanest fine-detail rendering on the 96GB card.
