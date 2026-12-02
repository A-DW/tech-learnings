# N8N on Raspberry Pi 5 Manual

## Overview

This manual documents a self-hosted **n8n** instance running in Docker on a Raspberry Pi 5 (8GB) with Ubuntu Server 24.04. n8n uses SQLite for persistence, serves HTTPS itself with Tailscale-issued certificates, is administered privately over Tailscale, and receives selected third-party callbacks and webhooks through a CLI-managed Cloudflare Tunnel. Gmail uses OAuth2 and other Google APIs use API keys.

The full, sanitized reference lives in its own repository: [A-DW/n8n-rpi5-selfhosted](https://github.com/A-DW/n8n-rpi5-selfhosted) (`docker-compose.yml`, `.env.example`, `cloudflared/config.example.yml`, `scripts/`, `docs/`, `SECURITY.md`). This file is the structured learning summary and quick reference.

Every hostname, address, tunnel identifier and credential below is a placeholder. Real values stay out of Git.

---

## Architecture

```text
Private client -- Tailscale --> Raspberry Pi -- HTTPS --> n8n container
Third-party service -- HTTPS --> Cloudflare -- Tunnel --> cloudflared -- HTTPS --> n8n
n8n -- outbound HTTPS --> Google and other APIs
```

| Piece | Role |
|-------|------|
| Raspberry Pi 5 + Ubuntu Server 24.04 | Host |
| Docker (Ubuntu packages `docker.io` and `docker-compose-v2`) | Container runtime and Compose v2 (`docker compose`) |
| `n8nio/n8n:2.49.8` | Pinned image, never `latest` |
| SQLite in a bind-mounted host directory (`./n8n-data`) | n8n data at `/home/node/.n8n` |
| Tailscale | Private administration, SSH and HTTPS certificates |
| Cloudflare Tunnel (`cloudflared`) | Public path for selected webhooks and the OAuth callback only |

Tailscale and Cloudflare Tunnel are **separate** network paths. Cloudflare traffic does not travel through the tailnet. Outbound API calls from n8n do not need an inbound tunnel.

---

## Why this approach was chosen

- **Private by default:** the editor is reachable only over Tailscale. Only the paths third parties genuinely need are published.
- **Small footprint:** SQLite avoids running a separate database server on a single-board computer.
- **Predictable upgrades:** a pinned image tag means the version changes only when I change it.
- **Plain host directory for data:** a bind mount keeps the database and encryption key in an ordinary folder, so the backup script can archive it directly.
- **No inbound tunnel for outbound work:** Google API calls leave the Pi directly.

Trade-offs: certificate issuance and renewal remain my responsibility, SQLite suits a single instance rather than scaling out, the data directory must be writable by the container user (UID 1000), and the Cloudflare path allowlist is not a substitute for webhook authentication.

---

## Exact procedure

### 1. Hardware and OS

Raspberry Pi 5 with 8GB RAM running Ubuntu Server 24.04. Inspect the real host instead of trusting product specifications, and review the output before sharing it:

```bash
uname -m
cat /etc/os-release
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
df -h /
timedatectl status
```

### 2. Install Docker from Ubuntu packages

```bash
sudo apt update
sudo apt install docker.io docker-compose-v2 -y
```

Verify the installed versions:

```bash
docker --version
docker compose version
apt-cache policy docker.io docker-compose-v2
sudo systemctl status docker --no-pager
```

`docker compose version` should report Compose v2. The legacy `docker-compose` v1 binary (Ubuntu's `docker-compose` package) is a different program and is not used.

Docker-group membership is effectively root access. Grant it deliberately.

### 3. Prepare the configuration and data directory

```bash
cp .env.example .env
chmod 600 .env
mkdir -p n8n-data
sudo chown 1000:1000 n8n-data
```

The n8n container runs as the `node` user (UID 1000), so it must be able to write to `n8n-data`. Keep `n8n-data` out of Git.

Replace every placeholder in `.env`. For a **new** instance generate the encryption key:

```bash
openssl rand -hex 32
```

For an **existing** instance keep the original key. Changing it makes stored credentials unreadable.

### 4. Validate and start

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
docker compose logs --tail=100 n8n
```

Do not publish expanded `config` output; it can contain secrets.

The data mount `./n8n-data:/home/node/.n8n` uses a relative host path, so it resolves against the directory that contains the compose file. Run Compose from that directory and confirm the mount source with `docker inspect n8n`.

### 5. Tailscale HTTPS certificates

With HTTPS enabled for the tailnet, issue the certificate for the host name (placeholder shown):

```bash
sudo tailscale cert <HOSTNAME>.<TAILNET_NAME>.ts.net
```

Copy the `.crt` and `.key` into a dedicated directory (`~/n8n/certs`) and mount it **read-only** into the container. `N8N_SSL_CERT` and `N8N_SSL_KEY` point at the files inside it, so n8n terminates HTTPS itself.

`scripts/renew-certs.sh` renews the certificate, copies it, fixes ownership and permissions, and restarts the container. A cron entry runs it monthly:

```text
0 0 1 * * ~/n8n/renew-certs.sh
```

### 6. Cloudflare Tunnel

Create a CLI-managed named tunnel once (these commands change the Cloudflare account):

```text
cloudflared tunnel login
cloudflared tunnel create <TUNNEL_NAME>
cloudflared tunnel route dns <TUNNEL_NAME> n8n.example.com
```

Copy `cloudflared/config.example.yml` to a local file kept out of Git and replace the placeholders. The file does not read `.env`. Validate, then run:

```text
cloudflared tunnel --config /absolute/path/to/config.yml ingress validate
cloudflared tunnel --config /absolute/path/to/config.yml run <TUNNEL_NAME>
```

The ingress allows exactly two paths and returns 404 for everything else:

```yaml
ingress:
  - hostname: n8n.example.com
    path: ^/rest/oauth2-credential/callback$
    service: https://<HOST_TAILSCALE_IPV4>:5678
    originRequest:
      originServerName: <HOSTNAME>.<TAILNET_NAME>.ts.net
  - hostname: n8n.example.com
    path: ^/webhook/.*$
    service: https://<HOST_TAILSCALE_IPV4>:5678
    originRequest:
      originServerName: <HOSTNAME>.<TAILNET_NAME>.ts.net
  - service: http_status:404
```

`originServerName` is the certificate host name, so origin TLS verification stays on. The editor and test-webhook paths are not exposed.

### 7. Google authentication

- **Gmail OAuth2:** enable the Gmail API, configure the consent screen, create the OAuth client, register the exact redirect URI shown by the n8n credential, store the client ID and secret only in n8n, then run a test to confirm token refresh.
- **API keys:** enable only the APIs in use and restrict each key to them. An API key cannot reach private Drive files or Sheets; those need user authorization.

The tunnel does not rewrite the callback URL n8n generates, so compare it with the URI registered at Google.

### 8. Backups, restore and updates

`scripts/backup.sh` archives the n8n data directory (the bind-mounted `n8n-data` folder) to a dated file in the home directory; `scripts/update.sh` pulls the pinned version you pass in `N8N_VERSION`.

```bash
tar -czf ~/n8n-backup-$(date +%Y%m%d).tar.gz ~/n8n/n8n-data/
N8N_VERSION=2.49.8 ./update.sh
```

A backup must hold the SQLite database, any binary data, the encryption key and the local configuration. Keep an off-device copy and restrict access. The archive is taken while n8n may be running, so stop the container first for a fully consistent copy.

No restore script is published. To restore: stop n8n, extract the archive so the data directory is back in place with the original encryption key, start n8n, then check that credentials decrypt and a harmless workflow runs.

Before updating: read the release notes, take a backup, update the tag in `docker-compose.yml` to match `N8N_VERSION`, run the script, then check HTTPS, credentials, OAuth and webhooks. Changing the tag back does not undo a database migration; roll back by restoring the pre-update backup.

---

## Key Compose settings

| Setting | Purpose |
|---------|---------|
| `image: n8nio/n8n:2.49.8` | Pinned version |
| `DB_TYPE: sqlite` | Embedded database |
| `ports: "${N8N_BIND_ADDRESS}:${N8N_HTTPS_PORT}:5678"` | Publish on one explicit address, not every interface; the address must exist when Docker binds |
| `N8N_PROTOCOL: https`, `N8N_SSL_CERT`, `N8N_SSL_KEY` | n8n serves HTTPS itself |
| `N8N_SECURE_COOKIE: "true"` | Secure cookies |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS: "true"` | Enforce settings-file permissions |
| `N8N_PROXY_HOPS` | Set only after verifying the real proxy chain |
| `N8N_ENCRYPTION_KEY` | Required; keep the existing key on an existing instance |
| `N8N_WEBHOOK_URL` / `N8N_EDITOR_BASE_URL` | Public webhook URL versus private editor URL |
| Certificates mounted `:ro` | Container cannot modify them |
| `./n8n-data:/home/node/.n8n` | Bind mount: host directory next to the compose file, writable by UID 1000 |

Required variables use the `${VAR:?message}` form, so Compose refuses to start with a missing value.

---

## Common mistakes to avoid

| Mistake | Why it breaks things |
|---------|----------------------|
| Using `latest` | Version changes unexpectedly; the pinned tag must also exist for ARM64 |
| Deleting or overwriting `n8n-data` | It holds the database and encryption key. `docker compose down -v` does not remove a bind mount, but deleting the directory does |
| Running Compose from another directory | The relative path `./n8n-data` can mount an empty directory instead of your data; confirm with `docker inspect n8n` |
| `n8n-data` not writable by UID 1000 | The container user cannot write its data directory |
| Replacing the encryption key on an existing instance | Stored credentials can no longer be decrypted |
| Treating the tunnel allowlist as authentication | It only limits paths; verify webhook signatures and keep application authentication |
| Using `noTLSVerify`, disabling secure cookies or making the key world-readable to silence an error | Hides the cause; fix the underlying issue instead |
| Committing `.env`, `n8n-data`, tunnel credentials, the Cloudflare login certificate, databases or backups | Ignore rules do not remove tracked files or old history; rotate anything exposed |
| Assuming an API key can read private Drive or Sheets data | Those operations need OAuth2 user authorization |

---

## Observations (not stated in the source docs)

These come from reading the source files; check them against the live host:

- **Private key mode.** `renew-certs.sh` sets mode 644 on the copied files, including the private key. The source docs acknowledge this and say to keep the certificate directory itself private on the host.

---

## Troubleshooting

| Symptom | Likely cause | What to check |
|---------|--------------|---------------|
| Secure-cookie warning | Not served over HTTPS, wrong protocol, proxy chain | URL scheme, `N8N_PROTOCOL`, `N8N_PROXY_HOPS` |
| Private key unreadable | Container user cannot read it or traverse the directory | UID/GID, ownership, directory permissions, mount path |
| TLS hostname mismatch | Name requested differs from the certificate | Hostname, certificate names, `originServerName` |
| Cloudflare 502 | Origin unreachable from the connector | Reachability from `cloudflared`'s network namespace, port, protocol, TLS verification |
| OAuth redirect mismatch | URI in n8n differs from the one registered at Google | Compare the credential's callback URL with the registered URI |
| Webhook not reachable | Test path used, workflow inactive, or blocked by ingress | Production vs test path, workflow active, ingress rules |
| Empty n8n after redeploy | Compose run from a different directory, so `./n8n-data` resolved elsewhere | Directory the compose file runs from, mount source in `docker inspect n8n`, data location |
| Credentials cannot decrypt | Wrong encryption key or mismatched database | Original key and matching database |

Useful checks:

```bash
docker compose ps
docker compose logs --tail=100 n8n
tailscale status
sudo ss -lntp
```

Sanitize any output before sharing it: remove tokens, cookies, authorization codes, account emails and real host names.

---

## Final working state

```text
Host:         Raspberry Pi 5 (8GB), Ubuntu Server 24.04, Docker + Compose v2 from Ubuntu packages
n8n:          n8nio/n8n:2.49.8, SQLite, HTTPS served by n8n itself
Data:         ./n8n-data bind mount -> /home/node/.n8n (owned by UID 1000)
Private path: Tailscale (SSH, admin, certificates)
Public path:  Cloudflare Tunnel -> OAuth callback + /webhook/* only, everything else 404
Secrets:      .env (chmod 600), tunnel credentials, encryption key -- never in Git
Operations:   backup.sh, update.sh (pinned tag), renew-certs.sh (monthly cron)
```

Full project and documentation: [A-DW/n8n-rpi5-selfhosted](https://github.com/A-DW/n8n-rpi5-selfhosted)
