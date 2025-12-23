# AI Overhaul Developer Overview

Welcome to **AI Overhaul**, a hybrid FastAPI + React stack that plugs advanced AI tooling and a robust plugin system into [Stash](https://github.com/stashapp/stash). This page summarizes what the project does today, how the plugin/runtime surface works, and the fastest way for developers to extend or contribute.

## What the project provides

- **Backend orchestration** – a FastAPI service that brokers tasks between Stash and AI workers (tagging pipelines, recommendation engines, auto-markers, etc.) with PostGres/Alembic persistence and async task management.
- **Frontend plugin** – React based frontend that allows users to directly run plugin tasks with context from any page in stash, new pages like the recommended scenes page, similar scenes pages for users to see recommended content provided by plugins
- **Plugin registry** – [a declarative registry (Python)](https://github.com/skier233/AIOverhaul_Plugin_Catalog_Official) where plugins can be defined without affecting core backend code. Custom registries are support and the base registry is included for users by default so any plugins you contribute to this registry users can easily install from in stash.
- **Recommendation engine framework** – shared models/utilities (`stash_ai_server.recommendations.*`) so plugins can fetch scenes, score them, and stream typed payloads back to the UI.
- **Plugin runtime** – an isolated loader that discovers Python packages under `backend/plugins/`, runs their migrations, exposes their HTTP handlers, and wires them into Stash.

## Why the plugin system matters

Any stash python plugin that is ran as a task by the user can be implemented for AI Overhaul instead. In fact, there are many benefits to doing so:

| Capability | How plugins hook in |
|------------|---------------------|
| **Actions / Tasks** | Register custom `ActionDefinition`s to add new buttons in Stash that bring context from the user's current page and what is selected directly to your plugin. Accessible to the user when you want it to be, not just in the settings menu. |
| **Services** | Provide long-running service objects (e.g., ML inference daemons) that other plugins can address through the service registry. Plugins can be stateful and hold true caches. Stash native python plugins lose state after being executed. |
| **Recommendation sources** | Implement recommenders via `@recommender` decorator to power Similar Scenes or global discovery feeds. |
| **Asynchronous Plugin Tasks** | Plugin tasks are run asynchronously by default. Say goodbye to your plugin task getting blocked behind another task. |
| **Persistent Storage** | Efficiently store data from your plugin directly to the AI Overhaul database easily. You can also easily use `alembic`-style migrations for creating and managing your plugins database table |
| **Dependency management** | True dependency management built-in. Define your dependencies and AI Overhaul will ensure they are installed for the user.  |

## Getting started as a plugin author

A great place to get started developing plugins for **AI Overhaul** is by looking through the example plugins in the [official plugin catalog](https://github.com/skier233/AIOverhaul_Plugin_Catalog_Official).

## Contributing to the core project

- **Bug fixes / features** – open a PR against `main`;
- **Plugin runtime improvements** – edit `stash_ai_server/plugin_runtime/*`; keep backwards compatibility with existing plugin manifests.
- **Recommendation framework** – extend `stash_ai_server/recommendations/*` with new helpers or context definitions so all plugins benefit.
- **Frontend** – update components under `frontend/src/` (React + Vite) and run `npm run build` and ensure the frontend continues to work before committing.

Before contributing, check open issues/discussions for coordination.

---
**Need help?** File an issue, tag `@skier233`, or drop into the [Discord ](https://discord.gg/GBYYzRGg4Z) to brainstorm new plugin ideas. Contributions of all sizes, bug fixes, doc tweaks, or tests are appreciated.
