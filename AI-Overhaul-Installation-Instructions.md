## Installing the AI Overhaul Backend (Stash-AI-Server)

1. Choose whether you want to install Stash-AI-Server with docker or with conda/venv
   * For docker follow [Docker Stash-AI-Server Installation](https://github.com/skier233/Stash-AIServer/wiki/Docker-Stash%E2%80%90AI%E2%80%90Server-Installation)
   * For conda follow [Conda Stash-AI-Server Installation](https://github.com/skier233/Stash-AIServer/wiki/Conda-Stash%E2%80%90AI%E2%80%90Server-Installation)

## Installing the AI Overhaul Frontend
1. Find the Latest Release in [releases](https://github.com/skier233/Stash-AIServer/releases) and download `stash-ai-server-frontend-<version>.zip`.
1. Unzip the contents into a folder called whatever you'd like anywhere inside `<your-stash-base-directory>/plugins`
1. Go to stash in your web browser and navigate to `Settings->Plugins->Reload Plugins`
1. Run `Settings->Tasks->Setup AI Overhaul Plugin settings`

### Needed if stash is on a different PC than Stash-AI-Server or if stash or Stash-AI-Server are running in docker:
1. Go to `Settings->Tools->AI Overhaul Settings`
1. Under `Backend System Settings`, add a path mapping to the stash base directory.
   * For example, if your stash base directory is `C:\Stash\Stash-Server` and you're running Stash-AI-Server in docker, then you would save a path mutation with `Stash Prefix`: `C:\Stash\Stash-Server`, `Target Path`: `/app/stash`, `Slash Mode`: `Auto`

## Installing plugins for AI Overhaul
AI Overhaul is now successfully installed. However, for it to actually do anything useful, you're probably going to want to install some plugins for it which is what lets AI Overhaul recommend content, perform actions like processing videos with AI, etc.

