# ⚙️ Webtop with systemd and Podman Quadlet

[Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html) generates a systemd service for each `.container` file. KDE and XFCE both use HTTPS, Basic Auth and persistent storage. All variants default to WebSockets on `3001/tcp` and let you switch to [WebRTC](https://docs.linuxserver.io/selkies/user-guide/webrtc/) on `59000/udp` in the sidebar.

## 📦 Choose a unit

| Podman mode | Unprivileged | Privileged |
| --- | --- | --- |
| Rootless | [KDE](rootless/unprivileged/webtop-kde.container) · [XFCE](rootless/unprivileged/webtop-xfce.container) | [KDE](rootless/privileged/webtop-kde.container) · [XFCE](rootless/privileged/webtop-xfce.container) |
| Rootful | [KDE](rootful/unprivileged/webtop-kde.container) · [XFCE](rootful/unprivileged/webtop-xfce.container) | [KDE](rootful/privileged/webtop-kde.container) · [XFCE](rootful/privileged/webtop-xfce.container) |

Start with **rootless, unprivileged**. Install only the file you want to run. To run both desktops at once, replace the matching lines in the second desktop's `[Container]` section before installing it.

```ini
Environment=SELKIES_WEBRTC_UDP_MUX_PORT=59001
PublishPort=3002:3001
PublishPort=59001:59001/udp
```

> **Trusted LAN only.** Podman publishes both TCP and UDP ports on all host interfaces by default. Restrict access to your LAN with your firewall.

> **Privileged containers** pass `--privileged` to Podman. With rootful Podman, every new image can run with broad access to the host. Review [the risks](../README.md#privileges) before choosing this mode. All examples set `START_DOCKER=false` to keep Webtop's nested Docker daemon off.

## 🔧 Prepare the host

Run the commands from the **repository root** on a Linux host with systemd, Podman Quadlet and cgroup v2. Use your normal login shell, including for the rootful examples.

1. Create the `webtop-password` secret once using the [rootless password prompt](../README.md#create-the-rootless-password) (option 1) or the [rootful prompt](../README.md#create-the-rootful-password). Skip this if the secret already exists in that mode.
2. Choose a desktop and variant below. Use `xfce` for XFCE or `privileged` for the privileged variant.
3. If switching from `podman run`, save your work and stop the old container first. Quadlet uses `--replace` and can remove a container with the same name. Back up files outside `/config` and check the storage mapping before starting.

```bash
desktop=kde
variant=unprivileged
unit="webtop-$desktop"
```

The default named volumes are `webtop-kde-config` and `webtop-xfce-config`. Rootless and rootful Podman have separate storage. To reuse a **bind mount**, replace the `Volume=` line in the selected source file before installing. Use your absolute path and create the directory first.

```ini
Volume=/home/alex/webtop/kde:/config:Z
```

For a [custom certificate](../README.md#tls), you can also add two `Volume=` lines under `[Container]` with absolute host paths.

```ini
Volume=/home/alex/webtop/kde-tls/fullchain.pem:/config/ssl/cert.pem:ro,Z
Volume=/home/alex/webtop/kde-tls/privkey.pem:/config/ssl/cert.key:ro,Z
```

## ▶️ Install and start

Run **one** of the following blocks in the same shell. Reinstalling overwrites edits to that installed file. The `[Install]` section starts Webtop automatically when the corresponding systemd manager starts.

### Rootless

The user service uses your UID and GID through `%U` and `%G`. Container startup runs as UID 0 inside the user namespace.

```bash
dest="${XDG_CONFIG_HOME:-$HOME/.config}/containers/systemd/$unit.container"
podman secret inspect webtop-password >/dev/null &&
install -Dm644 "systemd/rootless/$variant/$unit.container" "$dest" &&
systemctl --user daemon-reload &&
systemctl --user restart "$unit.service"
```

To start your user services at boot and keep them running after logout, [enable lingering](https://man7.org/linux/man-pages/man1/loginctl.1.html) once for your account.

```bash
sudo loginctl enable-linger "$(id -un)"
```

### Rootful

The system service starts at boot. The commands set the desktop's `PUID` and `PGID` from your normal account.

```bash
dest="/etc/containers/systemd/$unit.container"
sudo podman secret inspect webtop-password >/dev/null &&
sudo install -Dm644 "systemd/rootful/$variant/$unit.container" "$dest" &&
sudo sed -i \
  -e "s/^Environment=PUID=.*/Environment=PUID=$(id -u)/" \
  -e "s/^Environment=PGID=.*/Environment=PGID=$(id -g)/" "$dest" &&
sudo systemctl daemon-reload &&
sudo systemctl restart "$unit.service"
```

[Verify the browser login](../README.md#verify) from another machine on the LAN.

<a name="updates"></a>

## 🔄 Automatic image updates

[Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html) translates `AutoUpdate=registry` in each file into `--label io.containers.autoupdate=registry` in the generated `podman run` command. No extra `Label=` entry is needed.

Enable [Podman's timer](https://docs.podman.io/en/latest/markdown/podman-auto-update.1.html) once per mode. It checks all running containers enrolled for updates in that mode daily. The dry run previews updates without applying them. Check the schedule with `list-timers`.

**Rootless**

```bash
podman auto-update --dry-run
systemctl --user enable --now podman-auto-update.timer
systemctl --user list-timers podman-auto-update.timer
```

**Rootful**

```bash
sudo podman auto-update --dry-run
sudo systemctl enable --now podman-auto-update.timer
sudo systemctl list-timers podman-auto-update.timer
```

When LinuxServer publishes a changed image for the selected Fedora tag, Podman pulls it and restarts the service. This disconnects active sessions. Files in `/config` persist. Packages installed in the container's writable layer are lost. Host OS patches remain a separate task.

To turn off updates for one desktop, remove `AutoUpdate=registry` from its installed file, then reload and restart that service.

<a name="manage"></a>

## 🛠️ Manage the service

For XFCE, substitute `webtop-xfce.service`. After editing the installed `.container` file, reload systemd and restart Webtop.

| Task | Rootless | Rootful |
| --- | --- | --- |
| Status | `systemctl --user status webtop-kde.service` | `sudo systemctl status webtop-kde.service` |
| Logs | `journalctl --user -u webtop-kde.service -n 50` | `sudo journalctl -u webtop-kde.service -n 50` |
| Reload definitions | `systemctl --user daemon-reload` | `sudo systemctl daemon-reload` |
| Restart | `systemctl --user restart webtop-kde.service` | `sudo systemctl restart webtop-kde.service` |
| Stop | `systemctl --user stop webtop-kde.service` | `sudo systemctl stop webtop-kde.service` |
| Update history | `journalctl --user -u podman-auto-update.service -n 50` | `sudo journalctl -u podman-auto-update.service -n 50` |
