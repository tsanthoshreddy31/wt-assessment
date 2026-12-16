# Deployment (Docker Compose & Podman Quadlets)

Both `assignments/resume` and `assignments/form` are built as multi-arch (`linux/amd64`, `linux/arm64`), non-root OCI images by `.github/workflows/ghcr.yml` and pushed to GHCR:

- `ghcr.io/<owner>/wt-assessment/resume:latest` (serves on port `3030`)
- `ghcr.io/<owner>/wt-assessment/form:latest` (serves on port `8080`)

Caddy terminates HTTPS on ports `80`/`443` and proxies:
- `/` -> `resume:3030`
- `/form/*` -> `form:8080`

## Option 1: Docker Compose (or Podman Compose)

From the repository root:

```bash
# Optional: set your domain for automatic Let's Encrypt HTTPS (defaults to localhost)
export DOMAIN=your-domain.example.com
export GHCR_OWNER=tsanthoshreddy31

docker compose pull
docker compose up -d
```

To build locally instead of pulling from GHCR:

```bash
docker compose up -d --build
```

## Option 2: Podman Quadlets (systemd)

> Note: Replace `tsanthoshreddy31` in `resume.container` and `form.container` if deploying from a different GitHub owner/fork.

### Rootless user setup

1. Allow rootless containers to bind ports `80` and `443` (one-time host config):

   ```bash
   echo "net.ipv4.ip_unprivileged_port_start=80" | sudo tee /etc/sysctl.d/99-podman-unprivileged-ports.conf
   sudo sysctl --system
   loginctl enable-linger "$USER"
   ```

2. Install the `Caddyfile` and Quadlet units (`%E` resolves to `~/.config` in user mode):

   ```bash
   mkdir -p ~/.config/wt-lab ~/.config/containers/systemd
   cp Caddyfile ~/.config/wt-lab/Caddyfile
   cp quadlets/*.network quadlets/*.volume quadlets/*.container ~/.config/containers/systemd/
   ```

3. Set your domain in `~/.config/containers/systemd/caddy.container` (`Environment=DOMAIN=your-domain.example.com`), then start:

   ```bash
   systemctl --user daemon-reload
   systemctl --user start caddy.service
   ```

4. Enable automatic image updates from GHCR:

   ```bash
   systemctl --user enable --now podman-auto-update.timer
   ```

### System-wide (root) setup

Copy `Caddyfile` to `/etc/wt-lab/Caddyfile` and `quadlets/*.{network,volume,container}` to `/etc/containers/systemd/`, then run:

```bash
sudo systemctl daemon-reload
sudo systemctl start caddy.service
sudo systemctl enable --now podman-auto-update.timer
```
