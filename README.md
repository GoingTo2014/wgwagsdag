# Selkies Chrome on GitHub Codespaces

A lightweight, 100%-in-browser Chrome desktop powered by **LinuxServer.io + Selkies** running on **GitHub Codespaces** (no `trycloudflare.com`, no `429` errors, no cursor offset, persistent profile).

## How to run (3 steps)

1. Push this folder to a **private** GitHub repository.
2. *(Optional, recommended)* In GitHub **Settings → Codespaces**, set your **Region** to the closest region (e.g., **US West**).
3. In your repo, click **Code → Codespaces → Create codespace on main** (choose **4-core** for smoother FPS, or **2-core** to double your free hours).

Once the Codespace opens, `docker compose up -d` starts automatically. Open the **Ports** tab at the bottom and click the globe icon next to port **`3000`** (`Selkies Chrome`).

## Want a full XFCE Linux desktop instead of just Chrome?
In `docker-compose.yml`, replace:
```yaml
image: lscr.io/linuxserver/chromium:latest
```
with:
```yaml
image: lscr.io/linuxserver/webtop:ubuntu-xfce
```
Then run `docker compose up -d` in the Codespace terminal.

## Important: Save your free hours!
GitHub gives **60 free core-hours/month** (30 hrs on 2-core, 15 hrs on 4-core). Remember to **Stop** your Codespace when you're done so it doesn't burn hours idle.
