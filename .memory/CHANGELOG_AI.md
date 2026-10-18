# js-plugin-build-sdk — AI Changelog

Not git history — the *reasoning* behind changes. Newest on top.
Format per entry: date, **Changed**, **Why**, **Affected**.

## 2026-10-18 — JavaScript plugin SDK license

- **Changed:** README opening, Apache-2.0 LICENSE, and `package.json` license field.
- **Why:** The package was described loosely and the npm license field still said MIT.
- **Affected:** `README.md`, `LICENSE`, `package.json`. No publish.

## 2026-09-03 — reserved PluginType enum

- **Changed:** `PLUGIN_TYPE_INTERNAL` / `EXTERNAL` marked reserved
  (do not reuse numbers). README: capabilities + project activation.
- **Why:** One system install class; protobuf field numbers stay.
- **Affected:** `plugin.proto`, `README.md`.

---
## 2026-07-06
- **Changed:** Bootstrapped knowledge system for this repo.
- **Why:** Cross-LLM durable knowledge + working memory.
- **Affected:** this repo only.

Last Updated: 2026-07-06
