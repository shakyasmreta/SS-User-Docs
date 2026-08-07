# Auth cloud (for friend testers)

**ss-auth-cloud** is the hosted license allowlist. You run it on a server; friends use keys you create in the admin UI with the real engine (not mock mode).

## For you (operator)

### Docker (recommended on VPS / cloud)

```bash
cd ss-auth-cloud
cp .env.example .env
# set strong ADMIN_PASSWORD and SESSION_SECRET

# HTTP
docker compose up -d --build

# HTTPS (DNS A/AAAA → this host; set DOMAIN=auth.example.com in .env)
# also set TRUST_PROXY=1 and COOKIE_SECURE=1
docker compose \
  -f docker-compose.yml \
  -f deploy/docker-compose.https.yml \
  --profile https up -d --build
```

### Bare metal

```bash
cd ss-auth-cloud
cp .env.example .env
# set strong ADMIN_PASSWORD and SESSION_SECRET
npm install
npm start
```

| | Default (change in production) |
|--|--------------------------------|
| Admin user | `admin` |
| Admin password | `changeme-ss-admin` |
| Port | `8787` |
| Admin UI | `http://HOST:8787/admin` |

### Create a key for a friend

1. Open `/admin` and log in  
2. **Create API key** with a label (e.g. `alice-laptop`)  
3. **Copy the full key once** and send it privately  
4. Later: **Revoke** or **Delete** when access should end  

### Full local stack

```bash
cd ss-stack-deploy
./local/run-stack.sh --project ~/code/some-repo
```

## For friend developers

```bash
export STATE_SENTINEL_AUTH_MODE=remote
export STATE_SENTINEL_AUTH_URL=https://YOUR_SERVER:8787/v1
export STATE_SENTINEL_API_KEY='ss_live_…'   # key you received

state-sentinel doctor
state-sentinel init --path /path/to/project
state-sentinel run --path /path/to/project
```

Engine must reach the auth URL over the network (firewall / HTTPS reverse proxy).

## Security checklist (hosting)

1. HTTPS in front of the service  
2. Strong `ADMIN_PASSWORD` + `SESSION_SECRET`  
3. `COOKIE_SECURE=1` when using HTTPS  
4. Backup `data/store.json`  
5. Prefer not exposing admin on the public internet without IP allowlist or extra auth  

## Storage

JSON file store at `DATA_DIR/store.json` (pure JS, no native addons). Suitable for friend-dev allowlists; keep a backup. On WSL, run the server from a Linux-native path (or use `ss-stack-deploy/local/run-stack.sh`, which stages automatically).
