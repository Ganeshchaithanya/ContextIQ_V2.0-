# Project structure and change routing

> Newly authored on December 2, 2026. This is forward-looking guidance, not an original hackathon artifact.

- `app/` contains the application backend. When changing user-facing behavior, identify the affected route and add or update its regression test under `tests/`.
- `brightmart/` is the demo store. Changes to cart or checkout handoffs should be checked on both surfaces, not only in the backend.
- `docs/vibex/` and [VERIFICATION.md](../../VERIFICATION.md) document the V2 workflow and limitations. Update the walkthrough if a user-visible step or its prerequisites change.
- Preserve [upstream attribution](../../NOTICE). Before sharing any new workspace artifacts, remove credentials and private session content.
