# CLAUDE.md

## Project Overview

TempChrome is a macOS shell utility that launches Chromium with temporary, isolated user profiles. It supports both Intel (`Mac`) and Apple Silicon (`Mac_Arm`) architectures. The main entry point is `cli/tempchrome.sh`.

## Shell Scripting Conventions

- Use `bash` with `set -euo pipefail` in all new scripts
- Use 2-space indentation
- Use `shellcheck` to validate all `.sh` files before completing work
- Use meaningful variable names — avoid single-letter names except for loop indices
- Use SCREAMING_SNAKE_CASE for constants, snake_case for local variables and functions

## Project Structure

- `cli/tempchrome.sh` — core launcher script
- `raycast/` — Raycast extension (active development target). Ships as-is to the Raycast monorepo, so keep dev-only files out. See `docs/raycast-extension.md`.
- `tools/` — repo tooling that must not ship inside the extension
- `.agents/skills/` — agent skills: `raycast-extension` (traps and API references) and `raycast-ux-feedback` (UX policy). `.claude/skills` is a symlink to it.

## File Operations (TypeScript/JavaScript)

- Use `fs.promises.rm` for file/directory deletion in TS/JS code (overrides the global `trash` rule — the Raycast extension targets Node/Bun APIs directly)

## Important Notes

- Use `bun` for JavaScript/TypeScript development (e.g., Raycast extension) to leverage its speed and built-in features
- **macOS-only** — uses macOS-specific tooling (`xattr`, `open`) and architecture detection (`process.arch === "arm64"` → `Mac_Arm`, else `Mac`)
- Chromium profiles are created in `/tmp/tempchrome_profile/` with random IDs
- Every launch writes `<profileDir>/chrome_debug.log` via `--enable-logging=stderr --log-file=…`; the Raycast extension's Manage Temp Profiles list exposes a live log viewer at ⌘L
- The Raycast extension's **Install or Update Chromium…** command downloads from Google's official Chromium snapshot storage and installs to the directory configured by the `chromiumInstallDir` preference (default `~/Applications`; bundle is always `Chromium.app`). The `cli/tempchrome.sh` script no longer carries an install subcommand.
- `GOOGLE_API_KEY`, `GOOGLE_DEFAULT_CLIENT_ID`, and `GOOGLE_DEFAULT_CLIENT_SECRET` are required for the browser's Google features (e.g., Gemini, sync). These keys originate from **Debian's Chromium package** (not Chromium's source tree — Chromium ships without keys). They are already publicly visible in Debian's package sources, but note that Google's API ToS technically prohibits redistribution. The keys date from 2014 and may be outdated for some services
