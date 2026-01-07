## Install or Update the Backend (pick one path)

### Conda/Venv (host)
1. Download the latest `stash-ai-server-backend-*.zip` release and unzip it where you want to run the backend.
2. (Optional) Edit `config.env` if you need to change ports or DB settings.
3. Install dependencies: `./scripts/install.ps1` (Windows PowerShell) or `./scripts/install.sh` (Linux/macOS).
4. Start the backend: `./scripts/start.ps1` or `./scripts/start.sh`. The backend must be running before the frontend setup task.
5. Update later with `./scripts/update.ps1` or `./scripts/update.sh` from the same folder.

### Docker
1. Download the latest `stash-ai-server-docker-*.zip` release and unzip it.
2. (Optional) Edit `config.env` if you need to change ports or DB settings.
3. Install dependencies: `./scripts/install.ps1 -StashRoot <path-to-your-stash-root>` (Windows PowerShell) or `./scripts/install.sh -StashRoot <path-to-your-stash-root>` (Linux/macOS).
4. Start the backend: `./scripts/start.ps1` or `./scripts/start.sh`. The backend must be running before the frontend setup task.
5. Update later with `./scripts/update.ps1` or `./scripts/update.sh` from the same folder.

## Install or Update the Frontend
1. In stash go to `Settings -> Plugins`, find **AI Overhaul** in the available plugins list, and install it. Repeat this to update when a new version is published.
2. With the backend already running, run `Settings -> Tasks -> Setup AI Overhaul Plugin settings` to finish wiring the UI to the backend.

## Browsing from a Different Machine
If you will use stash from a browser on a different computer than the computer running AI Overhaul Backend:
1. Set the backend URL to something reachable from that browser (e.g., your internal LAN IP). If you expose it publicly to the internet, set a **Shared API Key** in both Backend System Settings and the AI Overhaul plugin settings in stash, and place stash-ai-server behind an HTTPS reverse proxy.
2. Update the CSP allowlist: edit `<stash_root>/plugins/community/AIOverhaul/AIOverhaul.yml` and add your backend URL under `csp: connect-src` so the browser can talk to it.

## Quick Health Check (System Status)
<img width="1234" height="223" alt="image" src="https://github.com/user-attachments/assets/5c96337e-d3b1-482f-99c2-b595b0854866" />

Open `Settings -> Tools -> AI Overhaul Settings` and look at **System Status**. A healthy setup shows green "Ready", backend connected, versions compatible, and the stash database path marked OK (see screenshot). If anything is red, fix that first.

## Path Mappings (when and how)
Path mappings are only needed when file paths differ between stash and Stash-AI-Server (different machines, Docker/WSL, or a plugin server that sees different paths).

1. Go to `Settings -> Tools -> AI Overhaul Settings` and scroll to **Path Mappings**.
2. Click **Add Mapping**, set `Stash Path` to a path from stash's perspective, and `Stash-AI-Server Path` to how the backend sees the same files. Leave `Slash Mode` as `Auto`.
   * Example (Windows stash, Linux/Docker backend): `Stash Path` `E:\Media\` -> `Stash-AI-Server Path` `/media/`.
3. If stash and the backend share identical paths, you do not need a mapping.

### Plugin Path Mappings
Plugins that use a remote server (such as skier_ai_tagging) may also need path mappings.
1. To add plugin-specific path mappings, Go to `Settings -> Tools -> AI Overhaul Settings` and scroll down to the plugin and select `Configure`
2. Add the path mapping for that plugin similar to above for the Stash-AI-Server

If path mappings are needed, make sure AI Overhaul has path mappings that allow it to be able to access the root folder of your *stash installation* as well as the stash 

## Installing AI Overhaul Plugins
Once the backend and frontend are set, install extra AI Overhaul plugins to unlock features.
1. Go to `Settings -> Tools -> AI Overhaul Settings`.
2. Click **Install** for the plugin you want, then **Configure** to set options (including any plugin-specific path mappings if that plugin runs on a different host/path layout).

## Recommended Setup

### Prerequisite to installing `Skier AI Tagging`
* Ensure you have [nsfw_ai_model_server](https://github.com/skier233/nsfw_ai_model_server?tab=readme-ov-file#nsfw-ai-tagging-enhance-your-local-content-organization) version 3.1 or newer.

1. Install `Skier AI Tagging` to tag images and videos.
   * If your nsfw_ai_model_server sees different paths than stash, configure a path mapping inside the plugin settings.
   * If your nsfw_ai_model_server is at a different URL than the default, update it in `AI Overhaul Settings` -> `Skier AI Tagging` -> `Configure` -> `Remote Service Url`
   * For more info see [Using Skier AI Tagging](https://github.com/skier233/Stash-AIServer/wiki/Using-Skier-AI-Tagging-with-AI-Overhaul).
1. Install `Personalized TF-IDF Recommender`** to get recommendations on the `Recommended Scenes` page based on tagging and watch history.
1. Install `Tag Hybrid Recommender`** to get similar-scene suggestions in the `Similar` tab on scene details.

** = These recommenders are simple POCs. They improve as you process scenes with `Skier AI Tagging`.
