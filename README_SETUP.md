# ClinNote AI / Speech-to-Text — Setup & Run Guide

This zip contains source code only (no `node_modules`, `target`, `.venv`, `dist`/`build`
artifacts, or secrets). Follow this guide to get it running on a fresh machine.

## Project layout

```
desktop_app/            Shared Python transcription logic + legacy Tkinter app
desktop_app/rust_recorder/   Rust WASAPI recorder (system+mic capture), built as a DLL
tauri_app/               Tauri desktop app (ClinNote AI) — the shipped product
tauri_app/python_backend/    Headless JSON sidecar (backend.py) that wraps desktop_app
password_reset_service/  Node/Express password-reset microservice (see its own README)
```

The Tauri app's recording/transcription logic is NOT duplicated in `tauri_app` — it
dynamically imports `desktop_app/medical_term_converter.py` at runtime
(`tauri_app/python_backend/backend.py` inserts `desktop_app` onto `sys.path`).

## Prerequisites (Windows)

- **Node.js** (with npm)
- **Rust** (stable toolchain) + **Cargo** — https://rustup.rs
- **Python 3.10**, installed with the **Tk/tcl** component (default on python.org
  installer) — other Python versions on the machine are fine to have too, but the
  build/run steps below assume `py -3.10` resolves to a 3.10 interpreter with `tkinter`.
  Verify with:
  ```
  py -3.10 -c "import tkinter; print('ok')"
  ```
- **Tauri CLI** — installed via `npm install` in `tauri_app` (it's a devDependency).

> Your Windows username directory must not need to be referenced via `python` on PATH
> during dev — this project intentionally launches the backend via `py -3.10` instead
> of a bare `python` command, because PATH-resolved `python.exe` under a profile
> directory containing a space (e.g. `C:\Users\Some User\...`) breaks process creation
> in `tauri-plugin-shell`. Always use the Python Launcher (`py`, at `C:\Windows\py.exe`).

## Known hard-coded requirement: `D:\` drive

`desktop_app/rust_recorder/src/audio/windows.rs` writes recordings to a hard-coded
path: `D:\call recording`. **A `D:\` drive must exist** on any machine that records
audio (dev or packaged), or recording will fail to start. This is a pre-existing
constraint of the current code — not something this guide works around.

## 1. Set up `desktop_app` (Python deps)

```powershell
cd desktop_app
py -3.10 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## 2. Build the Rust recorder DLL

```powershell
cd desktop_app\rust_recorder
cargo build --release
```

This produces `desktop_app\rust_recorder\target\release\rust_recorder.dll`, which
`desktop_app/rust_recorder.py` loads via `ctypes` (searched relative to `desktop_app`).

> If a rebuild fails with "Access is denied" on the DLL, an app or leftover
> `python.exe`/`clinnote-ai.exe` process still has it loaded — close them first
> (`tasklist | findstr /i clinnote`, then `taskkill /PID <pid> /F`).

## 3. Run the Tauri app in dev mode

```powershell
cd tauri_app
npm install
npm run dev
```

In dev mode (`debug_assertions`), the Rust shell (`src-tauri/src/lib.rs`,
`spawn_python`) runs `py -3.10 python_backend/backend.py` directly from source — no
PyInstaller build needed to iterate on Python or Rust-DLL changes. Just rebuild the
DLL (step 2) and/or edit the `.py` files, then restart `npm run dev`.

## 4. Building a production backend executable (PyInstaller)

The installed/shipped app does **not** run from source — it runs a frozen
`python_backend.exe`. Two spec files exist in this repo; **only one is correct**:

- ✅ `desktop_app/python_backend.spec` — **use this one**. It sets `pathex` to
  `desktop_app`, which lets PyInstaller's static analyzer trace into
  `medical_term_converter.py` and correctly bundle its real dependencies
  (`tkinter`, Whisper's data files via `collect_data_files('whisper')`, etc.).
- ❌ `tauri_app/python_backend/python_backend.spec` and the root-level
  `python_backend.spec` — stale duplicates missing `pathex`. Building with these
  produces an exe that crashes at runtime with
  `ModuleNotFoundError: No module named 'tkinter'` as soon as it imports
  `medical_term_converter`. Do not use them.

Build:

```powershell
cd desktop_app
py -3.10 -m pip install pyinstaller
py -3.10 -m PyInstaller python_backend.spec --noconfirm
```

Output: `desktop_app\dist\python_backend.exe` (several hundred MB — bundles
PyTorch/Whisper).

> If a rebuild fails with `ValueError: Trying to collect PKG file ... into itself!`,
> delete `desktop_app\build` and `desktop_app\dist` first — the spec bundles the
> entire `desktop_app` folder as data, and stale PyInstaller output from a previous
> run gets caught in that recursion.

## 5. How the packaged app finds/loads the backend at runtime

`tauri_app/src-tauri/src/lib.rs` (`spawn_python`, non-debug build) uses a
**thin-installer** pattern:

1. On first run, the app downloads a zip from `window.BACKEND_BUNDLE_URL`
   (set in `tauri_app/src/index.html`) to
   `%APPDATA%\<bundle identifier>\python_backend\backend_bundle.tmp.zip`, then
   extracts it to `%APPDATA%\<bundle identifier>\python_backend\python_backend.exe`.
   The `<bundle identifier>` is the `identifier` field in
   `tauri_app/src-tauri/tauri.conf.json`.
2. On every subsequent run, if `python_backend.exe` already exists at that path, it's
   reused as-is — **there is no version check**, so a stale local copy will never
   auto-update itself.
3. Only if that file is missing does it fall back to a bundled Tauri sidecar (which
   requires `bundle.externalBin` to be configured in `tauri.conf.json` — as of this
   guide, it isn't, so that fallback path isn't actually functional).

To ship a fix to end users:

1. Rebuild the backend exe (step 4).
2. Zip it so `python_backend.exe` sits at the **root** of the zip (no wrapping folder):
   ```powershell
   Compress-Archive -Path desktop_app\dist\python_backend.exe -DestinationPath python_backend_bundle_win_x64_v1.zip
   ```
3. Upload it as a release asset to the GitHub release referenced by
   `BACKEND_BUNDLE_URL` in `tauri_app/src/index.html`, **using the exact same
   filename** the URL points to (replace the existing asset rather than renaming).
4. Remember: machines that already downloaded a copy won't re-download automatically.
   To force a refresh on a given machine, delete
   `%APPDATA%\<bundle identifier>\python_backend\` and relaunch the app.

## 6. Building the installer

```powershell
cd tauri_app
npm run build
```

This runs `tauri build` and produces an installer under
`tauri_app\src-tauri\target\release\bundle\`. This does **not** rebuild or bundle the
Python backend for you — the installed app relies on the thin-installer download
described above, so make sure the GitHub release asset is up to date first.

## 7. Password reset service (optional, separate component)

See `password_reset_service/README.md`. Briefly:

```bash
cd password_reset_service
npm install
cp .env.example .env   # fill in Firebase Admin + SMTP credentials
npm run dev
```

## Secrets — do not commit

This zip deliberately excludes:
- `secrets/` (contains a Firebase Admin SDK service account key in the original
  project)
- `.env` files (e.g. `password_reset_service/.env`)

If you recreate these locally, **never commit them to git**. The project's
`.gitignore` (at the repo root) already accounts for both.
