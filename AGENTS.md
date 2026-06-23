# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **GitHub special profile repository** (`zx06/zx06`). Its only content is
`README.md`, which GitHub renders directly on the user's profile page.

There is **no application, build system, dependency manifest, test suite, or runnable service**.
The "product" is simply the rendered Markdown of `README.md`.

- **Dependencies:** none. There is nothing to install.
- **Build:** none.
- **Tests / lint:** no automated tests or linters are configured. If you want to sanity-check the
  Markdown, render it (e.g. with `marked` / `github-markdown-css`, or any Markdown previewer) and
  view it in a browser.
- **"Running" the app:** to preview how the profile looks, render `README.md` to HTML and open it
  in a browser. GitHub itself is the real renderer in production.

If you add real code in the future (e.g. a `package.json`), update this file and the Cloud Agent
update script accordingly.
