# docker-gitlab

Docker Compose stack that deploys **GitLab EE** behind the
[nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) reverse proxy running
on the development server.

## How it works

```
Internet → nginx-proxy (80/443) → gitlab container (internal :80)
SSH      → host :2222            → gitlab container :22
```

- **nginx-proxy** auto-detects the GitLab container via `VIRTUAL_HOST` /
  `VIRTUAL_PORT` environment variables and adds it to its nginx config.
- **acme-companion** (if running alongside nginx-proxy) issues a Let's Encrypt
  certificate automatically using `LETSENCRYPT_HOST` / `LETSENCRYPT_EMAIL`.
- GitLab's built-in nginx is set to plain HTTP (`listen_https = false`) because
  TLS termination happens at nginx-proxy. The `X-Forwarded-Proto: https` header
  is forwarded so GitLab still generates `https://` URLs.

## Prerequisites on the server

1. The nginx-proxy stack must already be running and have created its Docker
   network (default name: `nginx-proxy`).
2. The network must be external — this compose file does **not** create it.

## First-time deployment

```bash
# 1. Copy and fill in the env file
cp .env.example .env
$EDITOR .env

# 2. Create the data directory (adjust path to match GITLAB_HOME in .env)
mkdir -p /srv/gitlab/{config,logs,data}

# 3. Deploy
docker compose up -d
```

GitLab takes ~2 minutes to fully start. Check progress with:

```bash
docker logs -f gitlab
# or
docker exec -it gitlab gitlab-ctl status
```

## Updating GitLab

1. Bump `GITLAB_VERSION` in `.env` to the new version.
2. Re-pull and restart:

```bash
docker compose pull && docker compose up -d
```

> Always follow the [GitLab upgrade path](https://docs.gitlab.com/ee/update/index.html)
> — do not skip major versions.

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `GITLAB_VERSION` | `17.10.0` | Image tag |
| `GITLAB_HOSTNAME` | *(required)* | FQDN for GitLab (e.g. `gitlab.example.com`) |
| `GITLAB_SSH_PORT` | `2222` | Host port mapped to GitLab SSH |
| `GITLAB_HOME` | `/srv/gitlab` | Host path for persistent data |
| `LETSENCRYPT_EMAIL` | *(required)* | Email for Let's Encrypt certificates |
| `NGINX_PROXY_NETWORK` | `nginx-proxy` | Docker network shared with nginx-proxy |

## Key files

- `docker-compose.yml` — service definition
- `.env.example` — template; copy to `.env` and fill in real values
- `.gitignore` — excludes `.env` from git (never commit secrets)

## Gotchas

- **SSH port**: Users must clone with `git clone ssh://git@<host>:2222/...` or
  configure `~/.ssh/config` with `Port 2222`.
- **nginx-proxy network**: If the network name differs from `nginx-proxy`, set
  `NGINX_PROXY_NETWORK` in `.env`.
- **Secrets in `.env`**: Never commit `.env` — it is git-ignored by design.
