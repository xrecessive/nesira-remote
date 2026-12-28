# Nesira Remote — Traveling Tiger Center

Drive **Nesira**, the Traveling Tiger Center cart, from a browser:
live OAK-D camera stream + joystick control served from the cart's
Raspberry Pi (`stream_server.py` in the cart codebase), exposed at
**https://nesira.travelingtigercenter.com** through a Cloudflare Tunnel.

This repo holds only the runbook and tunnel config template.
**Never commit tunnel credentials** (`~/.cloudflared/<uuid>.json`),
API tokens, or certs.

## Architecture

```
browser ──HTTPS──> Cloudflare edge ──tunnel (QUIC, outbound)──>
  cloudflared on the Pi ──http://localhost:8080──> stream_server.py
    ├─ GET /stream   MJPEG from OAK-D colour camera (on-device JPEG)
    ├─ GET /         joystick page (touch/mouse/WASD)
    ├─ POST /claim|/cmd|/hb|/release   single-driver lease + deadman
    ├─ POST /say     lease-gated, 140-char cap, 5 s cooldown
    └─ POST /estop   clears command + lease immediately
```

Safety lives on the Pi (duty cap 0.30, 1 s deadman watchdog,
front/rear fusion gates before any motion). A human physically with
the cart supervises remote driving and can cut power at any time.

## Run it

On the Pi:

```bash
cd ~/carts/pi && .venv/bin/python stream_server.py            # :8080
~/.local/bin/cloudflared tunnel --config ~/.cloudflared/config.yml run nesira
```

Or double-click the Desktop **Remote Nesira** launcher for the server;
run the tunnel from a terminal (or as a systemd service).

## One-time tunnel setup

```bash
~/.local/bin/cloudflared tunnel login        # browser: approve the domain
~/.local/bin/cloudflared tunnel create nesira
~/.local/bin/cloudflared tunnel route dns nesira nesira.travelingtigercenter.com
# write ~/.cloudflared/config.yml from cloudflared-config.example.yml,
# filling in the tunnel UUID printed by `tunnel create`
```

## Linking from the (Blogger) main site

travelingtigercenter.com is a Blogger blog — there is no website repo
to edit. In the Blogger editor (HTML view) on the games page, paste
`blogger-link.html`, or simply link a button to
`https://nesira.travelingtigercenter.com`.

## Optional hardening (no code change)

Put **Cloudflare Access** in front of the tunnel hostname to require
login for watching/driving. Fully public was the launch choice; the
lease/duty/safety caps limit damage either way.

## Status

Live since 2026-12-28 at https://nesira.travelingtigercenter.com
(separate `nesira` tunnel; the pre-existing `tiger-live` /
`obs-live-stream` tunnels are untouched). Note: USB devices can
re-enumerate after supply droops (UNO ttyACM0 -> ttyACM1 observed);
start the server with `NESIRA_SERIAL_PORT=/dev/ttyACM1` if so.

## Supervisor (auto-restart)

Run `~/carts/pi/remote_supervisor.sh` instead of stream_server.py
directly. It restarts the server if /status goes silent (the OAK
occasionally drops off USB and wedges DepthAI; the tunnel keeps
running). Serial port is auto-detected via the by-id symlink.

## Stream source note

Remote video is the OAK-D **left mono camera (grayscale)**: the
colour video pipeline repeatedly resets the OAK device (proven by
isolation test: +30 USB disconnects/180 s with colour streaming,
zero without; mono encoder stable). Depth/VIO safety fusion
shares the same device, so mono is the safe default.
