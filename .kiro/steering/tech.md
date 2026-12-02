# Development and verification

> Newly authored on December 2, 2026. This is forward-looking guidance, not an original hackathon artifact.

- Start from the repository's [development dependencies](../../requirements-dev.txt) and use SQLite and mock transport for the local demo and regression checks.
- Run `python -m pytest tests/test_v2.py tests/test_flows.py -o addopts= -q` for changes that affect the demo journeys. Record the commit, environment, and what you actually ran.
- Keep credentials, personal information, and production data out of the repo, test artifacts, and public demo instructions.
- The [hosting guide](../../docs/vibex/HOSTING.md) documents the intended Vercel/Render setup. Do not infer the current deployed configuration or claim sandbox, production, or PostgreSQL verification from a local mock test.
