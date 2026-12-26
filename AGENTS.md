# Jarhead — a modpack manager for Minecraft

Tauri v2 desktop app — Rust backend (`src-tauri`), React+TS frontend (`src`), Vite.

## Hard rules (user)

- Never touch/open/post to the user's socials — no Discord, X, Messenger, Facebook. Hard no-go.
- Never publish personal or device info — no real name, email, `C:\Users\ACER` paths, device name, or friends' names. Redact screenshots/code before publishing.
- Do not post into other communities/channels. Building our own community space is fine.

## Verify

- `cd src-tauri && cargo test --lib` — unit tests
- `npx tsc --noEmit` — frontend typecheck
- `cd src-tauri && cargo run --example sandbox` — full feature matrix
  (scan/build/load/connect + app-update); must end with **0 failure(s)** and
  self-cleans its temp dir. Debug build is fine (~2min total vs ~4min
  release) — deps are already opt-level=2.

## Connect (LAN modpack sync)

`src-tauri/src/sync.rs`. HTTP on 47676, UDP discovery on 47677 (`MMPK1`
announce, `MMPKQ` member query → host replies with instant unicast announce,
`MMPKAPP` update-seed announce). Found networks persist in `connect.json`
(`Store.found`) and resurface as stale entries (`live: false`, 14-day TTL).
Strict rule: nothing is published/applied without an explicit user action.

## App updates (GitHub releases primary + LAN gossip bonus, standalone — not Connect)

`src-tauri/src/appupdate.rs` + `scripts/release.ps1`.

- Trust = detached **minisign signature on the manifest** (`latest.json.minisig`),
  not on who serves it. Payload is bound by sha256 inside the signed manifest.
- The public channel is the primary update path: `REMOTE_SEEDER` points at
  `releases/latest/download/` on GitHub, so **every GitHub release must
  carry `latest.json` + `latest.json.minisig` + the installer as assets**
  (release.ps1 publishes there via `gh`; LAN seeding is an optional extra
  for local testing). Remote checks are cached (REMOTE_CHECK_TTL) — never
  fetch it per status poll.
- LAN gossip (`MMPKAPP` → `host:port/app/*`) is a bonus for same-network
  peers — same verify path, never required for an update to arrive.
- Seeder addrs with a scheme (`https://…`) are base URLs; bare `host:port`
  uses the `/app/` layout (`seeder_url`).
- Announces carry `machine: "peer"` — never put device names on the wire.
- `updates-seed/` is pruned to the current bundle (payload + manifest +
  sig) on every publish/reseed — don't let it accumulate old installers.
- `UPDATE_PUBKEY` in `appupdate.rs` is the maintainer's key — `release.ps1`
  generates one on first run and prints the public key to paste there.
- Forking / own release channel: replace `UPDATE_PUBKEY` and `REMOTE_SEEDER`
  with your own key + repo — both are per-project constants.
- HTTP server (`sync.rs`) binds lazily only when there's something to serve:
  Connect hosting or a seeded update bundle. `/app/*` is unauthenticated.
- `runningVersion` (the exe) vs `bundleVersion` (the published seed) are
  separate — building/running a new exe never advertises it.
- Purge rule: `downloaded` purges at <= running version, `seed` only at
  < running — never purge the version friends still need.
- App data lives in `%LOCALAPPDATA%\modpack-manager\` — installers never
  touch it. All persisted structs use `#[serde(default)]`.

## Conventions

- One way to turn "folder of jars + pack meta" into a playable launcher
  entry: `launchers::deploy_mods_dir` (mirror-copy jars, prune stale,
  resolve loader version). Connect member apply, host apply
  (`load_host_pack`), and Loader-folder loads all funnel through it —
  don't fork the logic.
- Deployed instances preserve player extras: `mods/.mm-managed.json`
  tracks files we placed (pack jars + merged extras); pruning only
  removes previously-managed jars. `extra-mods/` next to `mods/` is the
  player's drop folder — merged into `mods/` at deploy, UI refresh, and
  via the "Extra Mods" button (`open_extra_mods`). Helpers live in
  `pack.rs`; `pack::stage_instance` and the zip/mrpack installers honor
  the same rule.
- Launcher detection (`launchers::detect`) must be evidence-based:
  `.minecraft` alone is NOT the official launcher (every custom launcher
  uses it) — it requires the launcher exe / Store package. SKLauncher is
  `sklauncher` kind → vanilla-style deploy (3.x reads .minecraft, 4.0
  imports from "Official launcher").
- Monochrome dark UI, sharp edges, monospace; tab order Loader | Mods | Build
  | Connect (Connect default — members live there).
- Async Tauri commands; no std MutexGuard held across `.await`.
- HTTP handlers are spawned per-request — never block them.
