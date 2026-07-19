# AGENTS.md

## Cursor Cloud specific instructions

- This repository is a **GitHub profile README** repo (the special `username/username` repo that renders on a GitHub profile page). It contains only `README.md`; the entire git history only ever modifies that file.
- There is **no application code, no dependencies, no build system, no lint config, and no tests**. There is nothing to `install`, `build`, `lint`, or `test`. Do not fabricate build/test tooling.
- The "product" is the rendered `README.md`, which is GitHub-flavored Markdown mixed with inline HTML and external image/badge URLs (image rendering requires network access).
- To preview the profile the way GitHub renders it, use `grip` (GitHub Readme Instant Preview). It is not a repo dependency and is not installed by the update script; install it on demand:
  - `python3 -m venv /tmp/gripenv && /tmp/gripenv/bin/pip install grip` (needs the `python3.12-venv` system package)
  - `/tmp/gripenv/bin/grip /workspace/README.md 0.0.0.0:6419` then open `http://localhost:6419`
- `grip` renders via GitHub's Markdown API, so it needs network access and may hit unauthenticated rate limits.
