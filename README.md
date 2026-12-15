# 🍋 Lemon Clicker Support Center

The official support portal for the Roblox game **Lemon Clicker** (this is *not* the game). Players register, open support tickets, chat privately with the administrator and attach screenshots. The administrator gets a separate dashboard with every ticket from every player.

* **Languages:** English (default) and German, switchable at any time and remembered per browser
* **Theme:** dark by default, light theme available, fully responsive (phone, tablet, PC)
* **Stack:** Node.js 20+ · Express 5 · SQLite (`better-sqlite3`) · WebSocket (`ws`) · vanilla ES-module frontend (no build step)

---

## Quick start (local)

```bash
cd lemon-support
npm install                    # installs better-sqlite3 and its platform binary
cp .env.example .env          # then edit it, see "Administrator password" below
npm start                      # http://localhost:3000
```

For local development you can skip `.env`: if `ADMIN_PASSWORD` is not set and no administrator exists yet, a random one-time password is generated and printed in the console. Plain-HTTP local testing works because secure cookies are only forced when `NODE_ENV=production`.

Run the automated tests (starts its own server on a temporary database):

```bash
npm test
```

---

## Administrator password (important)

There is exactly **one** administrator account: the username **`Administrator`**. Its password is *never* stored in the source code or the frontend. It is read from the `ADMIN_PASSWORD` environment variable at server start and stored only as a bcrypt hash in the database.

1. Generate a strong password:
   ```bash
   node -e "console.log(require('crypto').randomBytes(24).toString('base64url'))"
   ```
2. Put it in the environment of the running service, e.g. in `.env` (file permissions `chmod 600 .env`) or in your host's secret/environment settings:
   ```
   ADMIN_PASSWORD=<the generated value>
   ```
3. Start the server. The `Administrator` account is created (or its password updated) automatically.

Rules the server enforces:

* In `NODE_ENV=production` the server **refuses to start** without `ADMIN_PASSWORD` the first time (no default password exists).
* The password must be at least 10 characters and not an obvious placeholder.
* **Rotating:** change `ADMIN_PASSWORD` and restart. The old password stops working immediately and all existing administrator sessions are logged out.
* Nobody can register the names `Administrator`, `Admin`, `Support`, `Moderator`, … (also not with `.`/`-`/`_` or case tricks such as `Admin.istrator`).
* The database itself only allows one row with the admin role (unique index), and at every start any other account holding that role is demoted.

---

## Configuration

All settings are environment variables (see `.env.example`).

| Variable | Default | Purpose |
|---|---|---|
| `ADMIN_PASSWORD` | – | Password of the `Administrator` account. **Required in production.** |
| `NODE_ENV` | – | Set to `production` when deployed (enables secure cookies + HSTS). |
| `PORT` | `3000` | HTTP port. |
| `DATA_DIR` | `./data` | SQLite database and uploaded screenshots. **Must be on persistent storage.** |
| `COOKIE_SECURE` | `true` in production | Set `false` only for plain-HTTP testing of a production build. |
| `TRUST_PROXY` | – | Number of reverse-proxy hops (e.g. `1`) so rate limiting sees real IPs. |
| `MAX_UPLOAD_MB` | `5` | Size limit per screenshot. |
| `RATE_*` | see file | Rate-limit tuning. |

---

## Deployment

The app is one Node process plus a data directory. **HTTPS is required in production** (session cookies are `Secure`).

### Option A – Docker

```bash
docker build -t lemon-support .
docker run -d --name lemon-support --restart unless-stopped \
  -p 3000:3000 -v lemon-data:/data \
  -e ADMIN_PASSWORD='<strong password>' -e TRUST_PROXY=1 \
  lemon-support
```

Put a TLS-terminating reverse proxy in front (Caddy, nginx, Traefik, Cloudflare Tunnel, …).

### Option B – VPS with systemd + nginx

```bash
sudo useradd --system --create-home lemon
sudo -u lemon git clone <repo> /home/lemon/app && cd /home/lemon/app
sudo -u lemon npm ci --omit=dev
sudo -u lemon cp .env.example .env && sudo -u lemon chmod 600 .env   # edit ADMIN_PASSWORD, TRUST_PROXY=1
```

`/etc/systemd/system/lemon-support.service`

```ini
[Service]
User=lemon
WorkingDirectory=/home/lemon/app
Environment=NODE_ENV=production
ExecStart=/usr/bin/node src/server.js
Restart=always
[Install]
WantedBy=multi-user.target
```

nginx (note the WebSocket upgrade and the upload size):

```nginx
server {
  server_name support.example.com;
  listen 443 ssl http2;            # certificates e.g. via certbot
  client_max_body_size 12m;        # 2 images x MAX_UPLOAD_MB + form fields
  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;       # live updates
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 75s;
  }
}
```

### Option C – Platform-as-a-service (Render, Railway, Fly.io, …)

Use `npm ci --omit=dev` as build command and `npm start` as start command, set `NODE_ENV=production`, `ADMIN_PASSWORD`, `TRUST_PROXY=1`, and **mount a persistent disk** and point `DATA_DIR` at it. Without a persistent disk, tickets and screenshots are lost on every deploy.

### Backups

Back up `DATA_DIR` (database + `uploads/`). For a consistent online copy of the database use `sqlite3 data/support.db ".backup backup.db"`, and copy `data/uploads/` alongside it.

### Scaling note

SQLite and the in-memory WebSocket registry mean this is designed to run as **a single instance**, which is plenty for a support desk. Running several instances would need PostgreSQL and a pub/sub layer.

---

## Features

**Players** – register/login (remember-me option), dashboard with open/closed tickets, status, last administrator response and creation date, create tickets in 7 categories with up to 2 screenshots, private chat per ticket, unread badges, read receipts, live notifications, close their own tickets.

**Administrator** – separate dashboard with all tickets, search by username or ticket ID (`LC-000042` or `42`), filter by category and status, sort newest/oldest/recent activity, unread indicators, "player last replied" timestamps, reply with screenshots, change status (Open · In Progress · Waiting for Player · Resolved · Closed), close / reopen / resolve, instant notification when a player creates a ticket or writes.

**Workflow rules** – the first administrator reply moves *Open* → *In Progress*; a player reply moves *Waiting for Player* → *In Progress* and *Resolved* → *Open*; players cannot write in *Closed* tickets (the administrator can reopen them). Every status change is shown inside the conversation.

## Security overview

| Area | Implementation |
|---|---|
| Passwords | bcrypt (cost 12), 8–72 chars, constant-time-ish login (dummy hash for unknown users) |
| Sessions | random 256-bit token in an `HttpOnly`, `SameSite=Strict`, `Secure` (production, `__Host-` prefix) cookie; only the SHA-256 of the token is stored; 12 h or 30 days with "keep me logged in"; revoked on logout and on admin password rotation |
| Authorization | role is always read from the database on each request; `requireAdmin` guards admin-only actions; players can only reach their own tickets, and other people's tickets answer **404** (existence is not leaked); status changes by players limited to "close own ticket" |
| CSRF | `SameSite=Strict` + mandatory `X-Requested-With` header + `Origin` check on every state-changing request |
| Uploads | PNG/JPG/JPEG/WEBP only; real type detected from magic bytes (client MIME is not trusted); max 2 files, size-limited; stored under random names **outside** the web root; served only through an authorized route with `nosniff` and a sandbox CSP |
| XSS | all user content escaped by the template helper; strict CSP (`script-src 'self'`, no inline scripts/styles) |
| Abuse | rate limits for login failures, registration, ticket creation, messages and overall API |
| WebSockets | authenticated via the session cookie, `Origin` must match `Host`, each user only receives their own events |
| SQL | parameterised statements only; `LIKE` wildcards in search are escaped |
| Headers | Helmet (CSP, HSTS in production, frame-ancestors none, …) |

## Project structure

```
src/
  server.js          app setup, security headers, routing
  config.js          environment configuration
  db.js              schema, admin account seeding/rotation
  middleware.js      sessions, auth guards, CSRF, rate limiters
  realtime.js        WebSocket server (live messages/notifications)
  notify.js          notification creation + push
  uploads.js         upload parsing + magic-byte validation + storage
  routes/auth.js     register / login / logout / me
  routes/tickets.js  tickets, messages, status
  routes/misc.js     notifications + protected attachment download
public/
  index.html, css/styles.css
  js/app.js          UI (dashboards, chat, admin tools)
  js/i18n.js         English + German translations, date formatting
  js/api.js          fetch wrapper
test/e2e.js          end-to-end API test (npm test)
```

Database tables: `users`, `tickets`, `messages`, `attachments`, `notifications` (as specified) plus `sessions`. Messages have a `kind` (`text` or `status`) used for status-change lines in the chat.

## Adding or editing translations

All texts live in `public/js/i18n.js`. Add a key to both the `en` and `de` objects and use `t('your.key', { name: value })`. To add another language, add a new object to `dict` and an entry to `LANGS`/`LOCALES`. API errors are sent as codes (`err.<code>` keys), so they are translated in the browser too.

## Known limitations

* No e-mail and no self-service password reset (there is no e-mail address on accounts). A forgotten player password currently requires direct database access; adding an administrator "reset password" action would be a small extension.
* Single-instance design (see *Scaling note*).
* Screenshots are not virus-scanned or re-encoded; they are only validated and served as inert images.
