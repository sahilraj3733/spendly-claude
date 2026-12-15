# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spendly — a Flask expense tracker (SQLite) built as a step-by-step teaching project. Only the landing/auth/legal pages are implemented so far; the rest is scaffolding to be filled in step by step.

## Commands

```
pip install -r requirements.txt
python app.py              # dev server with debug on, http://localhost:5001
pytest                     # tests (pytest + pytest-flask); none exist yet
pytest path/to/test.py::test_name   # single test
```

No linter or build step is configured.

## Architecture

- `app.py` — single Flask app; all routes live here. Implemented routes (`/`, `/register`, `/login`, `/terms`, `/privacy`) just render templates. Auth forms currently only render; there are no POST handlers yet.
- Placeholder routes (`/logout`, `/profile`, `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`) return stub strings labeled with the tutorial step ("coming in Step N") that should implement them. Keep the step numbering when replacing stubs.
- `database/db.py` — intentionally empty stub (Step 1). Its header comment specifies the contract: `get_db()` (SQLite connection with `row_factory` and foreign keys enabled), `init_db()` (`CREATE TABLE IF NOT EXISTS`), `seed_db()` (sample data). `app.py` does not yet import it.
- `templates/` — every page extends `base.html` (navbar, footer, blocks: `title`, `head`, `content`, `scripts`). Links use `url_for('<endpoint>')`, so renaming a view function in `app.py` breaks templates.
- `static/css/style.css` and `static/js/main.js` — shared assets loaded by `base.html`. Page-specific JS (e.g. the landing page's YouTube modal) is inlined in the page's `{% block scripts %}`.
