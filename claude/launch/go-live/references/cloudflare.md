# Cloudflare

Checked in December 2026, on the Free plan with Workers, static assets and D1. Confirm limits and menu names in the [official docs](https://developers.cloudflare.com/) before relying on them.

## Quotas

- Requests for static files are free and unlimited. Workers get 100,000 requests a day, and D1 gets 100,000 written rows. Both reset at 00:00 UTC. Past the limit, requests fail.
- Every request that reaches the Worker counts, including the ones its own rate limit refuses. The free plan has one rate limiting rule at the edge, per IP, with a 10-second window. Use it on the API path.
- With `run_worker_first: ["/api/*"]`, `not_found_handling: "404-page"` and a `404.html`, unknown addresses are answered without the Worker.

## Surprises

- `_headers` applies to static files. Answers from the Worker need their own headers.
- Web Analytics is switched on by itself, and injects a script for browsers only. Turn it off under Web Analytics, in the site list, with **Manage site**.
- Observability stores requests and exceptions, and its logs can keep the visitor's IP. With it off, `wrangler tail` still shows errors live.
- "Always Use HTTPS" and the minimum TLS version are manual, under SSL/TLS, **Edge Certificates**.
- D1 keeps a restorable history that cannot be turned off: 7 days on Free, 30 on Paid. A deleted row stays in it for that long.
- Email Routing only receives. Forwarded mail from a new domain can land in spam, so have the user add a filter.

## Preview and undo

- `wrangler versions upload` returns a public address for the new version without publishing it. That version uses the production resources, so a test form writes to the live database.
- `wrangler rollback` brings back an earlier version of the Worker. Undo changes to the data separately: `wrangler d1 time-travel info <database>` before a migration prints the point to restore to. Restoring replaces the whole database, including what arrived since.

## Access

`wrangler login --device` lets the user approve access from another device. That login publishes and manages the database. DNS records and zone settings stay with the user, in the dashboard.
