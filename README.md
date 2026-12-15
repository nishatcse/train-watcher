# Train Watcher

> **Bangladesh Railway ticket availability watcher.** Polls the booking site's search API for the
> routes you care about and sends a **Telegram** (and, in the cloud build, push) alert the moment
> seats appear.

![Node.js](https://img.shields.io/badge/Node.js-%3E%3D22-339933?logo=node.js&logoColor=white)
![Flutter](https://img.shields.io/badge/Mobile-Flutter-02569B?logo=flutter&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/DB-PostgreSQL-4169E1?logo=postgresql&logoColor=white)

**Read-only by design.** The watcher only *observes* seat availability — it never reserves, holds
or buys a ticket, and it never solves a CAPTCHA or OTP for you. You still book by hand on the
official site.

## Overview

The repository holds several cooperating pieces, each usable on its own:

| Component | Path | What it is |
|---|---|---|
| **Standalone watcher** | `src/` | Single-machine Node.js watcher. Reads `routes.json`, polls the search API, alerts over Telegram. No database. |
| **Cloud backend** | `backend/` | Always-on Node + PostgreSQL service (API + scheduler) for 24/7 watching, deployed on Railway. Push + Telegram alerts. |
| **Mobile app** | `mobile/` | Flutter (Android) client that pairs with the backend, lets you add watchers and rings your phone. |
| **Holder worker** | `holder-worker/` | Optional separate service that keeps *the owner's own* seats held through a real Chrome (Cloudflare Turnstile blocks plain HTTP). |

The standalone watcher and the cloud backend are independent: you can run just `src/` on a laptop or
Raspberry Pi, or deploy `backend/` + `mobile/` for a phone-driven setup.

## How it works

- Each cycle checks **all** watched routes in parallel through the `search-trips-v2` endpoint — no
  browser needed, so it is light. One search response already lists every train and every class for
  a `(from, to, date)` pair, so watchers differing only by train share a single request.
- Availability is treated as a single number (`online + counter`), because every ticket is sold
  online and the counter holds no separate stock. Alerts are **edge-triggered**: you are notified on
  the first sighting of seats and whenever the count changes, never for an unchanged result.
- Prior state is persisted (`state/availability-state.json` for the standalone build; PostgreSQL for
  the backend) so restarts don't re-fire alerts.
- Sessions expire roughly every 12 hours and require a human check, so an occasional manual re-login
  is expected. The watcher attempts a headless token refresh first (where the site provides a refresh
  token) and warns before a session lapses rather than guessing.

### `scanAllPairs`

Setting `"scanAllPairs": true` on a route makes the watcher pull every station of that train from the
`/train-routes` API and check each forward station pair — useful when, say, Dhaka→Chattogram is full
but Dhaka→Cumilla is open.

## Tech stack

- **Node.js** (CommonJS, `>=22`) for the watcher, scheduler and holder worker
- **Playwright** (full / `playwright-core`) to drive a real Chrome for login and seat holding
- **Express 5** + **PostgreSQL** (`pg`) for the cloud backend
- **Flutter** (Dart SDK `^3.10`) for the Android app
- **Telegram Bot API** and **Firebase Cloud Messaging** (`google-auth-library`) for alerts

## Getting started (standalone watcher)

### Prerequisites

- Node.js 22+
- A Chrome/Chromium binary (for the one-time login flow)
- A Telegram bot token and chat ID
- A Bangladesh Railway (Shohoz) account used **only** for watching

### Installation

```bash
git clone https://github.com/epsilonnotpstu/train-watcher.git
cd train-watcher
PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 npm install
cp .env.example .env     # then fill it in
```

### Configuration

All options are documented with comments in [`.env.example`](.env.example). The most commonly used:

| Variable | Meaning |
|---|---|
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | Where alerts are sent |
| `POLL_INTERVAL_SECONDS` | Gap between cycles (default 15; keep it reasonable) |
| `SCAN_CONCURRENCY` | Requests in flight at once (default 2 — start low) |
| `SCAN_JITTER_MS` | Random pre-request stagger (default 120) |
| `RAILWAY_USERNAME` / `RAILWAY_PASSWORD` | The watcher account |
| `BROWSER_EXECUTABLE_PATH` | Path to Chrome/Chromium (e.g. `/usr/bin/chromium` on a Pi) |

Routes to watch live in `routes.json`:

```json
[
  { "from": "Dhaka", "to": "Chattogram", "date": "31-Jul-2026",
    "train": "TURNA (741)", "class": "SNIGDHA" }
]
```

Write city and train names exactly as the site shows them (`Chattogram`, `TURNA (741)`), not
URL-encoded. Invalid names or dead dates are caught at start-up against the handshake catalog.

`RAILWAY_SESSION_COOKIES=` is left blank; the first run opens a browser, logs in and writes it back.
You can also prime it manually with `npm run relogin`.

### Running

| Command | Purpose |
|---|---|
| `npm run watch` | Run the watcher continuously |
| `npm run check-once` | Run one cycle and exit (handy for testing setup) |
| `npm run relogin` | Re-login the watcher account (opens Chrome, keeps the refresh token) |
| `npm run refresh` | Renew the token via refresh token (no browser) |
| `npm run test-telegram` | Verify the bot/chat configuration |
| `npm run location -- "TURNA (741)"` | Show live train location via the BR Explorer API |
| `npm run logs` | Tail the running watcher's log |

Run it always-on with systemd:

```bash
sudo cp deploy/train-watcher.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now train-watcher
journalctl -u train-watcher -f
```

> **Running two watchers on one account breaks both.** Each re-login invalidates the other's session
> token. If you need two, give each its own Railway account (`RAILWAY_USERNAME` / `RAILWAY_PASSWORD`).

## Cloud backend & mobile app

The always-on deployment is documented in **[`backend/README.md`](backend/README.md)** (Railway +
PostgreSQL + Firebase push, device pairing, operations). The Flutter client lives in
[`mobile/`](mobile/). Keep the backend at **one replica** so the request rate against the booking
site is not doubled.

## Rate limiting — be careful

Every request carries the **same** `x-device-id` / `x-device-key`, so the server sees a single
device. The real limit is undocumented, so:

- Start with `SCAN_CONCURRENCY=2` and watch the logs for `429`.
- Only raise it gradually after sustained clean runs.
- On a `429` the scanner pauses the whole batch and honours `Retry-After`. The escalation risk runs
  `429` (temporary) → device-key ban (needs re-login) → account block (worst case).

## Live train location

```bash
npm run location -- "TURNA (741)"
npm run location -- "741"
```

Requires BR Explorer account details in `.env` (`BREX_PHONE`, `BREX_UID`, `BREX_UPASS`). Output
includes a readable status, coordinates, a Google Maps link, and speed/delay/last-update info.

## Project structure

```
train-watcher/
├── src/                 standalone watcher (loop, session renewal, parallel scan, Telegram)
│   ├── index.js         watcher loop
│   ├── checker.js       per-route check + notification
│   ├── api-client.js    search-trips-v2 + train-routes calls
│   ├── scanner.js       station-pair expansion, bounded pool, 429 backoff
│   ├── catalog.js       city/train/class/date validation
│   └── ...
├── backend/             always-on Node + PostgreSQL service (Railway)
├── mobile/              Flutter Android client
├── holder-worker/       optional Chrome-based seat holder
├── deploy/              systemd unit
├── routes.json          routes to watch
└── .env.example         documented configuration
```

## Notes

- The project is for personal use with your own account. Keep request volume modest.
- `discover*.js` are ad-hoc API exploration scripts kept for reference; they are not part of the
  watcher runtime.

## Contributing

Issues and pull requests are welcome. The backend and holder worker ship with test suites
(`npm test` in `backend/` and `holder-worker/`); please keep them green.

## License

Released under the ISC License (see `package.json`).

## Author

**Md. Afridi Alom Pranto** — Patuakhali Science and Technology University (PSTU), Bangladesh
GitHub: [@epsilonnotpstu](https://github.com/epsilonnotpstu)
