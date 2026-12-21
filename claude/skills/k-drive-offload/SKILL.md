---
name: k-drive-offload
description: Free space on C by moving folders to the K drive and leaving junctions so every path still works. Use when Charles says disk/C is full, storage is high, "move stuff to K", "offload", or asks what can be moved off C.
---

# K drive offload

C (461 GB) fills up; K (2.8 TB, "New Volume") is the overflow. Everything lives under `K:\datify-offload\`.

## Layout

- `K:\datify-offload\apps\<name>` — folders from `C:\Users\cjswa\Documents\jadepuma\apps\<name>`
- `K:\datify-offload\links\<name>` — any other folder moved with a junction
- `K:\datify-offload\tools\` — move scripts, logs, scan reports (`c-drive-scan-*.md`)
- Earlier batches: `move-folders.ps1` (2026-12-03), `move-batch2.ps1` (2026-12-21). Copy the newest as a template.

## Steps

1. `Get-PSDrive C` — record free GB as the baseline.
2. Pick candidates: biggest non-junction folders that have been idle for days. Read the newest `tools\c-drive-scan-*.md` first; rescan if it is more than a couple of weeks old. Never move `apps\Datify` or `apps\client-os` (live repos), Program Files, Windows or active AppData.
3. For each candidate check: newest file date (skip node_modules/.git), `git status --porcelain` count (record it), and nested links (`cmd /c dir /AL /S <folder>`). npm workspaces put junctions in node_modules.
4. Move with the template script. It must, per folder:
   - `robocopy src dst /E /SJ /SL /COPY:DAT /DCOPY:DAT /MT:16` (copy nested links as links, don't follow them)
   - verify with `robocopy src dst /E /XJ /L` and require exit code 0
   - `Rename-Item` source to `<name>.__moved` — if this fails the folder is in use: skip it, leave source untouched
   - `mklink /J <src> <dst>`, then delete the parked copy with `cmd /c rd /s /q` (never `Remove-Item -Recurse`, which can follow junctions into their targets)
5. Run it in the background; it logs to `tools\<script>.log`.
6. Verify: each path is a junction to K, `git status` counts match the recorded ones, and `Get-PSDrive C` shows the gain. Report the measured GB, not the du estimate.

## Caches: use the app's setting, not a junction

npm cache (`npm config set cache K:\...`), pnpm store (`K:\.pnpm-store` already exists), pip, Playwright (`PLAYWRIGHT_BROWSERS_PATH`), Docker/WSL disks (Docker Desktop settings or `wsl --export/--import`). Ask Charles before changing any of these.

## Undo

Delete the junction (`cmd /c rmdir <src>`, which removes only the link), then `robocopy <dst> <src> /E /SJ /SL /MOVE`.
