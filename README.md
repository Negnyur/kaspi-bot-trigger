# Kaspi sync trigger

A minimal public GitHub Actions workflow for externally triggered price and order synchronization. It contains no store source code or product data.

The workflow runs only when dispatched, calls the protected production sync endpoint, and reads `CRON_SECRET` from GitHub Actions secrets.
