# Velta — Board Report Builder

Velta is a SaaS board reporting tool that lets audit and risk teams build, share and review board-ready reports.

**Your data never leaves your browser.** File processing happens entirely client-side — no spreadsheet data is ever sent to our servers. This repository is public so you can verify that yourself.

## What's in this repo

```
app/
  index.html        ← entire frontend (single file)
api/
  index.php         ← API router
  auth.php          ← magic link auth + JWT sessions
  reports.php       ← report CRUD + encrypted fields
  templates.php     ← report templates
  features.php      ← feature requests + changelog
  db.php            ← SQLite schema + migrations
  admin.php         ← admin panel
  config.php        ← configuration template (no secrets)
  email.php         ← transactional email
```

## Tech stack

- **Frontend** — vanilla JS, single HTML file, SheetJS (XLSX parsing in-browser)
- **Backend** — PHP 8, SQLite
- **Auth** — magic link email + JWT sessions
- **Data privacy** — spreadsheet data parsed locally in the browser, never transmitted

## Self-hosting

1. Copy `api/config.php` to `api/config.local.php` and fill in your values
2. Point a web server at `app/` and `api/`
3. Make sure `api/data/` is writable (SQLite database lives here)

The database schema is created automatically on first request via migrations in `db.php`.

## Feature requests

Found a bug or have an idea? Use the **Suggest a feature** button inside the app — it goes straight into our backlog.
