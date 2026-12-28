# VoiceStudio-Colab-GPU

## Verification Commands
- **CI Validation Check:** `.github/workflows/validate.yml` runs:
  - Notebook cell syntax check & output check (no saved outputs in `notebook/VoiceStudio-Colab-GPU.ipynb`).
  - POSIX shell syntax check: `sh -n scripts/*.sh` (and `shellcheck`).
  - Installer check: `sh scripts/install-app.sh --check`.
  - Credential check: ensures no `*.trycloudflare.com` hostnames are committed.

## Project Structure & Architecture
- **Purpose:** Connects the official `debpalash/VoiceStudio` desktop app (AGPL-3.0) to a free Google Colab T4 GPU via Cloudflare tunnel.
- **Key Files:**
  - `install.sh`: One-command PC installer (`install-app.sh` + `install-launcher.sh`).
  - `notebook/VoiceStudio-Colab-GPU.ipynb`: Colab notebook running the backend (`:3900`) and `cloudflared`.
  - `scripts/`: Shell installers and remote launcher scripts (`voicestudio-remote.sh`, etc.).

## Gotchas & Guidelines
- **Notebooks:** Never commit saved outputs in `notebook/VoiceStudio-Colab-GPU.ipynb`. All code cells must compile valid Python.
- **Shell Scripts:** Write strict POSIX `sh` compatible scripts. Test with `sh -n`.
- **Security:** Never commit live Cloudflare tunnel URLs (`*.trycloudflare.com`).
