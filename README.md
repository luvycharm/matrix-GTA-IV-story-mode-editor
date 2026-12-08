# Matrix

Matrix is a modified version of Save Garage, **not the official one**. NotHGM does not make, check or support it.

Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage)

## Run it
Needs Python 3.10+ and curl, on the same home network as your console.

- Windows: run `Matrix-1.0.0-windows-x64-setup.exe`, then open Matrix (opens in its own window), or `Start Matrix.bat` from source
- Mac / Linux: `sh start-matrix.sh`

On the PS5, pick **Matrix Pairing** / **Matrix** in Data Transfer. Linux users need to allow ports 1004-1006.

## Xbox
On Windows, the first screen lets you choose PS5 or Xbox Series X|S (experimental, through the Xbox app and cloud saves).

## What changed (December 2026)
New name, logo and terminal theme. Opens in an app window (engine/window.py). Update checks come from this repository; money prompts removed.

## Releasing an update
1. Raise `VERSION` in `engine/app.py` and build `Matrix-<version>-windows-x64-setup.exe` (script: `scripts/matrix-setup.nsi`).
2. On GitHub: Releases, Draft a new release, tag it `v` plus that number (for example `v1.0.1`), attach the setup file, publish.

## Notes
Your save and PSN account ID go to the GarlicSaves service for decryption. Keep backups; edits can break a save.
Licence: GPL-3.0 with the additional terms in NOTICE. Credits in CREDITS.md.
