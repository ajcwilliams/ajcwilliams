# AGENTS.md

## Cursor Cloud specific instructions

This repository is a GitHub "special" profile repository: it contains only `README.md`,
which renders on the `@ajcwilliams` GitHub profile page. There is **no application code,
no build system, no automated tests, and no lint configuration** — the "product" is the
rendered Markdown profile.

### Previewing the profile (the dev loop)

The dev workflow is authoring `README.md` and previewing how it renders like GitHub. Use
[`grip`](https://github.com/joeyespo/grip) (GitHub Readme Instant Preview), which the
update script installs:

```
grip README.md 0.0.0.0:6419
```

Then open `http://localhost:6419/`. Editing `README.md` and refreshing the page shows the
updated render (live dev loop).

Non-obvious caveats:

- `grip` installs to `~/.local/bin`, which is **not on `PATH`** by default. Invoke it as
  `~/.local/bin/grip` (or add `~/.local/bin` to `PATH`).
- `grip` renders by calling GitHub's Markdown API and downloads GitHub's CSS assets (cached
  under `~/.grip/`). Unauthenticated requests are rate-limited (~60/hour). If you hit a rate
  limit, set a token via `grip --user <user> --pass <token>` or `GRIP_ACCESS_TOKEN`. The
  first render needs network access; assets are cached afterward.

### Lint / test / build

There is nothing to build, test, or lint in this repo. If you want a basic Markdown sanity
check, `~/.local/bin/markdown_py README.md` (installed with `grip`) renders it to HTML.
