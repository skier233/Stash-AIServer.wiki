# AI Overhaul Developer Overview

Welcome to **AI Overhaul**, a hybrid FastAPI + React stack that plugs advanced AI tooling and a robust plugin system into [Stash](https://github.com/stashapp/stash). This page summarizes what the project does today, how the plugin/runtime surface works, and the fastest way for developers to extend or contribute.

## What the project provides

- **Backend orchestration** – a FastAPI service that brokers tasks between Stash and AI workers (tagging pipelines, recommendation engines, auto-markers, etc.) with SQLite/Alembic persistence and async task management.
- **Frontend plugin** – React based frontend that allows users to directly run plugin tasks with context from any page in stash, new pages like the recommended scenes page, similar scenes pages for users to see recommended content provided by plugins
- **Plugin registry** – [a declarative registry (Python)](https://github.com/skier233/AIOverhaul_Plugin_Catalog_Official) where plugins can be defined without affecting core backend code. Custom registries are support and the base registry is included for users by default so any plugins you contribute to this registry users can easily install from in stash.
- **Recommendation engine framework** – shared models/utilities (`stash_ai_server.recommendations.*`) so plugins can fetch scenes, score them, and stream typed payloads back to the UI.
- **Plugin runtime** – an isolated loader that discovers Python packages under `backend/plugins/`, runs their migrations, exposes their HTTP handlers, and wires them into Stash.

## Why the plugin system matters

| Capability | How plugins hook in |
|------------|---------------------|
| **Actions / Tasks** | Register custom `ActionDefinition`s to add new buttons in Stash or automations that enqueue background work. |
| **Services** | Provide long-running service objects (e.g., ML inference daemons) that other plugins can address through the service registry. |
| **Recommendation sources** | Implement recommenders via `@recommender` decorator to power Similar Scenes, global discovery feeds, or custom dashboards. |
| **HTTP & Websocket endpoints** | Expose plugin-specific REST routes or websocket listeners under `/api/v1/plugins/<name>/*`. |
| **Migrations & settings** | Ship `alembic`-style migrations plus declarative settings forms so end users can configure plugins directly in Stash. |

## Architecture at a glance

```
+---------------------+        +-------------------------+
| Stash (Windows/mac) |<-----> | AI Overhaul Backend     |
|  GraphQL + Webhook  | HTTP   |  FastAPI + Task Manager |
+---------------------+        +------------+------------+
                                              |
                                      Plugin Runtime
                                      (Python packages under backend/plugins/)
                                              |
                           +------------------+------------------+
                           |                                      |
                  Recommendations                      Tagging / Inference Services
                           |                                      |
                    Frontend React plugins <---- WebSocket/API ---> Backend actions
```

The backend talks to Stash through its official API (and optional DB access when available), queues work in the task manager, and streams updates over websockets so the frontend stays in sync. Plugins hook into every layer through well-defined registries instead of monkey-patching core modules.

## Getting started as a plugin author

1. **Clone + install**
   ```powershell
   git clone https://github.com/skier233/stash-ai-server
   cd stash-ai-server/backend
   pip install -e .[dev]
   cp config.sample.env config.env
   ```
2. **Copy the plugin template**
   - `backend/plugins/baseline_popularity_plugin` is a minimal recommender.
   - `backend/plugins/skier_aitagging_plugin` shows advanced tagging pipelines.
3. **Register your components**
   - Use `@recommender`, `@action`, or `services.registry.register` to advertise capabilities.
   - Define `plugin.yml` and optional migrations under `plugins/<name>/migrations/`.
4. **Run the dev server**
   ```powershell
   # from repo root
   docker compose up backend_dev --build
   ```
   The backend hot-reloads plugin code when mounted via the dev compose target.
5. **Test + document**
   - Add unit tests under `backend/tests/` or plugin-specific suites.
   - Document new settings in the plugin’s README/`plugin.yml`.

## Contributing to the core project

- **Bug fixes / features** – open a PR against `main`; include tests plus a short summary in `README.md` if behavior changes.
- **Plugin runtime improvements** – edit `stash_ai_server/plugin_runtime/*`; keep backwards compatibility with existing plugin manifests.
- **Recommendation framework** – extend `stash_ai_server/recommendations/*` with new helpers or context definitions so all plugins benefit.
- **Frontend** – update components under `frontend/src/` (React + Vite) and run `npm run build` before committing.
- **Docs** – augment `README.md`, this file, or plugin-specific docs to help others ramp up quickly.

Before contributing, check open issues/discussions for coordination, follow the existing formatting/linting rules (see `pyproject.toml` and ESLint config), and run at least the relevant `pytest backend/tests/...` targets or frontend unit tests.

---
**Need help?** File an issue, tag `@skier233`, or drop into the community Discord to brainstorm new plugin ideas. Contributions of all sizes—bug fixes, doc tweaks, or full-blown AI pipelines—are welcome.
