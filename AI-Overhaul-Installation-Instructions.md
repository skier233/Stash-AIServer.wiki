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
AI Overhaul is now successfully installed. However, for it to actually do anything useful, you're probably going to want to install some plugins which is what lets AI Overhaul recommend content, perform actions like processing videos with AI, etc.

### Installing AI Overhaul plugins is easy:
1. Go to `Settings->Tools->AI Overhaul Settings`.
1. Click Install at the bottom for which plugin you want to install.
1. After installed, you can configure installed plugins with the configure button.

## Recommended Setup

### Prerequisite to installing `Skier AI Tagging`
* Ensure you have [nsfw_ai_model_server ](https://github.com/skier233/nsfw_ai_model_server?tab=readme-ov-file#nsfw-ai-tagging-enhance-your-local-content-organization) already installed with version 3.0 or newer.


1. Install `Skier AI Tagging` to be able to tag images and videos.
   * If your [nsfw_ai_model_server ](https://github.com/skier233/nsfw_ai_model_server?tab=readme-ov-file#nsfw-ai-tagging-enhance-your-local-content-organization) uses different file paths from stash, set the path mapping(s) by configuring the plugin once installed (just like you did above for AI Overhaul)
   * If your [nsfw_ai_model_server ](https://github.com/skier233/nsfw_ai_model_server?tab=readme-ov-file#nsfw-ai-tagging-enhance-your-local-content-organization) is running at a different url than the default, edit the url as well
   * For more info on [Skier AI Tagging](https://github.com/skier233/Stash-AIServer/wiki/Using-Skier-AI-Tagging-with-AI-Overhaul), check out [Using Skier AI Tagging](https://github.com/skier233/Stash-AIServer/wiki/Using-Skier-AI-Tagging-with-AI-Overhaul)
1. Install Personalized TF-IDF Recommender**
   * This will show recommended scenes in the `Recommended Scenes` page based on data from `Skier AI Tagging` and what scenes you've watched previously.
1. Install Tag Hybrid Recommender**
   * This will show recommended similar scenes in the `Similar` tab of the `Scene Details` page to let you see scenes similar to the current scene based on data from `Skier AI Tagging`.

** = These recommenders are fairly simple POC's. They will likely be somewhat useful but expect far more advanced and capable recommenders in the future. These Recommenders will benefit greatly from processing scenes with `Skier AI Tagging`. See [Using Skier AI Tagging](https://github.com/skier233/Stash-AIServer/wiki/Using-Skier-AI-Tagging-with-AI-Overhaul) to get started tagging.
