# Yazaki Frontend Competition Submission

This repository contains the frontend prototype for a Yazaki-focused workflow interface.

## Scope

Only the competition frontend and workflow assets are intended to be published:

- `ui/static/` - static HTML, CSS, JavaScript, and assets
- `ui/*.pdf` - visual design references and palette documentation
- `.github/workflows/frontend-check.yml` - automated frontend submission check

Backend code, environment files, virtual environments, database dumps, and local caches are intentionally excluded from Git.

## Preview

Open the static pages directly in a browser:

- `ui/static/login.html`
- `ui/static/dashboard.html`
- `ui/static/DFC.html`
- `ui/static/ECO_list.html`

## Workflow Overview

The interface supports a competition demo flow around DFC and ECO management:

1. User signs in from the login screen.
2. Dashboard gives a quick operational overview.
3. DFC pages allow viewing, creating, and reviewing DFC records.
4. ECO pages allow viewing, creating, and reviewing ECO records.
5. Shared navigation, dark mode, responsive sidebar, search, and status views support the demo.

## GitHub Publication Notes

Before pushing, verify that `git status` only shows frontend, documentation, and workflow files. Sensitive files like `.env` and local files like `.venv/` must stay untracked.
