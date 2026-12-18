# 🖥️🐧 Fedora Webtop with Podman

Open a Fedora KDE Plasma or XFCE desktop from another computer on your LAN with [LinuxServer Webtop](https://docs.linuxserver.io/images/docker-webtop/). Both container images support `linux/amd64` and `linux/arm64`.

Choose **KDE or XFCE**. Both use HTTPS and Basic Auth on TCP port `3001`. Selkies starts new clients on **WebSockets**. You can switch to [WebRTC](https://docs.linuxserver.io/selkies/user-guide/webrtc/) in the sidebar. WebRTC uses UDP port `59000` for direct media traffic.

**Running both desktops at once?** For the second desktop, use `-p 3002:3001`, set `SELKIES_WEBRTC_UDP_MUX_PORT=59001` and publish `-p 59001:59001/udp`. Keep the UDP port number the same on the host and in the container.

## 📦 Getting started

Use Bash on the Linux host and run the commands from your normal user account. On Fedora, install the tools if needed.

```bash
sudo dnf install podman curl openssl
```

1. Create a password for [rootless Podman](#rootless) or [rootful Podman](#rootful).
2. Pick **one** command below. For personal use, start with a rootless named volume.
3. Open `https://<server-ip>:3001/` in your browser and [sign in](#verify).

| Desktop | Rootless | Rootful |
| --- | --- | --- |
| Fedora KDE Plasma | [Volume](#rootless-kde-with-a-named-volume) · [Bind mount](#rootless-kde-with-a-bind-mount) | [Volume](#rootful-kde-with-a-named-volume) · [Bind mount](#rootful-kde-with-a-bind-mount) |
| Fedora XFCE | [Volume](#rootless-xfce-with-a-named-volume) · [Bind mount](#rootless-xfce-with-a-bind-mount) | [Volume](#rootful-xfce-with-a-named-volume) · [Bind mount](#rootful-xfce-with-a-bind-mount) |

[Systemd and automatic updates](#systemd) · [Custom certificates](#tls) · [What `--privileged` changes](#privileges) · [Container commands](#manage)

The browser username is **`webtop`**. Change `CUSTOM_USER` to use a different name. By default, the two desktops share a Podman secret within each mode. The secret keeps the password out of your shell history. For rootless Podman, you can also [set the password directly in the run command](#plaintext-password). The examples set `TZ=Europe/Copenhagen`.

> **Trusted LAN only.** Podman publishes `3001/tcp` and `59000/udp` on all host interfaces by default. Restrict both ports to your LAN with your firewall. Anyone who signs in can use passwordless `sudo` inside Webtop.

## 💾 Persistent storage

Webtop uses `/config` as the home directory of its desktop user, `abc`. Both storage options keep your home files and settings when you replace the container.

- **Named volume** — Podman creates and manages `webtop-kde-config` or `webtop-xfce-config` on first use.
- **Bind mount** — You can browse the files directly under `/home/<USER>/webtop/<folder>`. The examples use `$HOME/webtop/kde` and `$HOME/webtop/xfce`. Change the folder name in both the directory creation and the mount if needed.

Keep a separate directory or volume for each desktop. The `install -d` command creates the desktop folder with access limited to your user. On Fedora, `:Z` gives the bind mount a private SELinux label. Use it only on a dedicated folder, never on your entire home directory.

<a name="rootless"></a>

## ▶️ Run Webtop with rootless Podman

Run the container without `sudo`. The `--userns=keep-id` mapping lets the desktop write files as your host user. With `--user=0:0`, Webtop's startup process runs as root inside that user namespace. It sets the desktop user's IDs from `PUID` and `PGID`.

### Create the rootless password

Choose **one** of the following options for HTTP Basic Auth.

#### 🔑 Option 1. Use a Podman secret (recommended)

Choose a long, unique password for the browser login. Input stays hidden. Run this once, wait for Podman to print a secret ID, then choose a [KDE](#rootless-kde-with-a-named-volume) or [XFCE](#rootless-xfce-with-a-named-volume) command below.

```bash
(
  IFS= read -rs -p 'New Webtop password: ' pw || exit 1
  printf '\n'
  if [[ -z "$pw" ]]; then
    echo 'Empty password. Run this step again.' >&2
    exit 1
  fi
  printf '%s' "$pw" | podman secret create webtop-password -
)
```

<a name="plaintext-password"></a>

#### 🔓 Option 2. Set a plaintext password in `podman run`

Skip the secret creation step. This example starts **Fedora KDE with a named volume**. Replace `REPLACE_WITH_YOUR_OWN_PASSWORD` with a unique password before running it.

> **Keep your password private.** This command can leave the password in your shell history and in [`podman inspect` output](https://docs.podman.io/en/latest/markdown/podman-container-inspect.1.html). Keep real passwords out of Git.

```bash
podman run -d \
  --name webtop-kde \
  --label io.containers.autoupdate=registry  \
  --shm-size=1g \
  --userns=keep-id \
  --user=0:0 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  -e SELKIES_ENABLE_DUAL_MODE=true \
  -e SELKIES_MODE=websockets \
  -e SELKIES_WEBRTC_UDP_MUX_PORT=59000 \
  -e PASSWORD='REPLACE_WITH_YOUR_OWN_PASSWORD' \
  -p 3001:3001 \
  -p 59000:59000/udp \
  -v webtop-kde-config:/config \
  lscr.io/linuxserver/webtop:fedora-kde
```

[Verify the login](#verify) with username `webtop` and the password you entered.

For XFCE or a bind mount, use the matching rootless command below and replace the entire `--secret webtop-password,type=env,target=PASSWORD` line with `-e PASSWORD='REPLACE_WITH_YOUR_OWN_PASSWORD'`, keeping the trailing backslash.

### Rootless KDE with a named volume

```bash
podman run -d \
  --name webtop-kde \
  --label io.containers.autoupdate=registry  \
  --shm-size=1g \
  --userns=keep-id \
  --user=0:0 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  -e SELKIES_ENABLE_DUAL_MODE=true \
  -e SELKIES_MODE=websockets \
  -e SELKIES_WEBRTC_UDP_MUX_PORT=59000 \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 3001:3001 \
  -p 59000:59000/udp \
  -v webtop-kde-config:/config \
  lscr.io/linuxserver/webtop:fedora-kde
```

### Rootless KDE with a bind mount

```bash
install -d -m 700 "$HOME/webtop/kde" &&
podman run -d \
  --name webtop-kde \
  --label io.containers.autoupdate=registry  \
  --shm-size=1g \
  --userns=keep-id \
  --user=0:0 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  -e SELKIES_ENABLE_DUAL_MODE=true \
  -e SELKIES_MODE=websockets \
  -e SELKIES_WEBRTC_UDP_MUX_PORT=59000 \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 3001:3001 \
  -p 59000:59000/udp \
  -v "$HOME/webtop/kde:/config:Z" \
  lscr.io/linuxserver/webtop:fedora-kde
```

### Rootless XFCE with a named volume

```bash
podman run -d \
  --name webtop-xfce \
  --label io.containers.autoupdate=registry  \
  --shm-size=1g \
  --userns=keep-id \
  --user=0:0 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  -e SELKIES_ENABLE_DUAL_MODE=true \
  -e SELKIES_MODE=websockets \
  -e SELKIES_WEBRTC_UDP_MUX_PORT=59000 \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 3001:3001 \
  -p 59000:59000/udp \
  -v webtop-xfce-config:/config \
  lscr.io/linuxserver/webtop:fedora-xfce
```

### Rootless XFCE with a bind mount

```bash
install -d -m 700 "$HOME/webtop/xfce" &&
podman run -d \
  --name webtop-xfce \
  --label io.containers.autoupdate=registry  \
  --shm-size=1g \
  --userns=keep-id \
  --user=0:0 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  -e SELKIES_ENABLE_DUAL_MODE=true \
  -e SELKIES_MODE=websockets \
  -e SELKIES_WEBRTC_UDP_MUX_PORT=59000 \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 3001:3001 \
  -p 59000:59000/udp \
  -v "$HOME/webtop/xfce:/config:Z" \
  lscr.io/linuxserver/webtop:fedora-xfce
```

[Verify the login](#verify) from another machine on the LAN.

<a name="rootful"></a>

## ▶️ Run Webtop with rootful Podman

Run the container with `sudo podman`. Use your normal login shell so `$HOME`, `id -u` and `id -g` still refer to you. Rootful Podman has separate containers, named volumes and secrets. Use `sudo podman` consistently for these containers. Neither mode needs [`--privileged`](#privileges).

### Create the rootful password

Run once. The first prompt, if shown, is for `sudo`. The Webtop prompt sets your browser password. Continue only after Podman prints a secret ID.

```bash
sudo -v && (
  IFS= read -rs -p 'New Webtop password: ' pw || exit 1
  printf '\n'
  if [[ -z "$pw" ]]; then
    echo 'Empty password. Run this step again.' >&2
    exit 1
  fi
  printf '%s' "$pw" | sudo podman secret create webtop-password -
)
```

### Rootful KDE with a named volume

```bash
sudo podman run -d \
  --name webtop-kde \
  --label io.containers.autoupdate=registry  \
  --shm-size=1g \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  -e SELKIES_ENABLE_DUAL_MODE=true \
  -e SELKIES_MODE=websockets \
  -e SELKIES_WEBRTC_UDP_MUX_PORT=59000 \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 3001:3001 \
  -p 59000:59000/udp \
  -v webtop-kde-config:/config \
  lscr.io/linuxserver/webtop:fedora-kde
```

### Rootful KDE with a bind mount

```bash
install -d -m 700 "$HOME/webtop/kde" &&
sudo podman run -d \
  --name webtop-kde \
  --label io.containers.autoupdate=registry  \
  --shm-size=1g \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  -e SELKIES_ENABLE_DUAL_MODE=true \
  -e SELKIES_MODE=websockets \
  -e SELKIES_WEBRTC_UDP_MUX_PORT=59000 \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 3001:3001 \
  -p 59000:59000/udp \
  -v "$HOME/webtop/kde:/config:Z" \
  lscr.io/linuxserver/webtop:fedora-kde
```

### Rootful XFCE with a named volume

```bash
sudo podman run -d \
  --name webtop-xfce \
  --label io.containers.autoupdate=registry  \
  --shm-size=1g \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  -e SELKIES_ENABLE_DUAL_MODE=true \
  -e SELKIES_MODE=websockets \
  -e SELKIES_WEBRTC_UDP_MUX_PORT=59000 \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 3001:3001 \
  -p 59000:59000/udp \
  -v webtop-xfce-config:/config \
  lscr.io/linuxserver/webtop:fedora-xfce
```

### Rootful XFCE with a bind mount

```bash
install -d -m 700 "$HOME/webtop/xfce" &&
sudo podman run -d \
  --name webtop-xfce \
  --label io.containers.autoupdate=registry  \
  --shm-size=1g \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  -e SELKIES_ENABLE_DUAL_MODE=true \
  -e SELKIES_MODE=websockets \
  -e SELKIES_WEBRTC_UDP_MUX_PORT=59000 \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 3001:3001 \
  -p 59000:59000/udp \
  -v "$HOME/webtop/xfce:/config:Z" \
  lscr.io/linuxserver/webtop:fedora-xfce
```

<a name="verify"></a>

## ✅ Verify the container

The remaining examples use **rootless KDE**. For rootful containers, replace `podman` with `sudo podman`. For XFCE, use `webtop-xfce`.

**On the Podman host**, check that Webtop is running and that `podman port` lists both `3001/tcp` and `59000/udp`.

```bash
podman ps --filter name=webtop-kde
podman port webtop-kde
```

**From another computer on the LAN**, test the login prompt. Replace `192.168.1.50` with your server’s IP address.

```bash
curl -ksS -D - -o /dev/null https://192.168.1.50:3001/
```

Expect **HTTP 401** and a `WWW-Authenticate: Basic` header. Use `-k` only for this check without credentials. If the connection fails, check `podman logs --tail 50 webtop-kde` on the host.

Open the same URL in your browser. Webtop generates a self-signed certificate on first startup. Run this command **on the Podman host** and compare the SHA-256 fingerprint with the certificate shown in your browser before accepting the warning.

```bash
podman exec --user abc webtop-kde cat /config/ssl/cert.pem |
  openssl x509 -noout -fingerprint -sha256
```

Sign in as **`webtop`** with the password you created.

To test WebRTC, select it in the sidebar and check that the desktop still responds. If the picture disappears, switch back to WebSockets and check that the host firewall allows UDP port `59000` from your LAN.

> **Webtop disables Basic Auth when `PASSWORD` is empty or unset.** If a fresh private window opens the desktop without asking for a login, stop the container and check the password setup.

### Optional SSH tunnel

To connect over SSH, replace `user@server` with your SSH login and run this on the computer with your browser.

```bash
ssh -N -L 3001:localhost:3001 user@server
```

Open `https://localhost:3001/` and use WebSockets. This tunnel forwards TCP only. WebRTC media travels outside the tunnel.

<a name="tls"></a>

## 🔐 Use your own certificate

Point your hostname to the host's LAN IP in local DNS. Open `https://desktop.example.org:3001/`. Replace `desktop.example.org` with a name you control.

Set the paths to your PEM certificate chain and matching private key on the host. Use a dedicated key with mode `600`.

```bash
CERT="$HOME/webtop/kde-tls/fullchain.pem"
KEY="$HOME/webtop/kde-tls/privkey.pem"
```

### Issue a certificate with acme.sh

Already have a certificate? Skip to [mount or copy](#mount-or-copy-the-files). Otherwise, install [acme.sh](https://github.com/acmesh-official/acme.sh) on the host. [DNS validation](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge) allows Let's Encrypt to verify your domain without exposing Webtop to the internet.

For Cloudflare, export `CF_Zone_ID` and `CF_Token` with DNS edit access limited to your zone. For other providers, replace `dns_cf` and use the matching [DNS API credentials](https://github.com/acmesh-official/acme.sh/wiki/dnsapi).

```bash
DOMAIN=desktop.example.org
install -d -m 700 "$(dirname "$CERT")" &&
acme.sh --issue --server letsencrypt --dns dns_cf -d "$DOMAIN" --keylength ec-256 &&
acme.sh --install-cert -d "$DOMAIN" --ecc \
  --fullchain-file "$CERT" --key-file "$KEY"
```

### Mount or copy the files

**Mount read-only** — Add these lines before the image name in `podman run`. Keep your existing `/config` mount. Use separate files per desktop because `:Z` applies a private SELinux label.

```bash
  -v "$CERT:/config/ssl/cert.pem:ro,Z" \
  -v "$KEY:/config/ssl/cert.key:ro,Z" \
```

**Copy into `/config/ssl`** — Start Webtop first. This works with named volumes and bind mounts. Use `webtop-xfce` for XFCE and `sudo podman` for rootful mode.

```bash
podman exec -i --user abc webtop-kde sh -c 'umask 077; cat > /config/ssl/cert.key' < "$KEY" &&
podman exec -i --user abc webtop-kde sh -c 'cat > /config/ssl/cert.pem' < "$CERT"
```

The acme.sh cron job renews and installs the files. [Webtop reloads them](https://docs.linuxserver.io/selkies/user-guide/configuration/) when they change. Repeat manual copies after renewal. If a file mount still serves the old certificate, [recreate the container](#manage).

<a name="privileges"></a>

## 🛡️ What `--privileged` changes

**Leave it out for KDE and XFCE.** The Selkies settings and UDP port mapping work the same way in all four cases below. Podman's rootless or rootful mode determines who starts the container. The separate `--privileged` flag controls which isolation measures Podman applies.

| Command | Effect on the host |
| --- | --- |
| `podman run` | Your account runs the container in a user namespace with Podman's default isolation. |
| `podman run --privileged` | Removes many protections and exposes devices your account can access. The container remains limited by your host account's privileges. |
| `sudo podman run` | Root starts the container. Podman still limits capabilities, device access and system calls. |
| `sudo podman run --privileged` | Removes those limits as host root. A compromised desktop could take control of the host. |

In privileged mode, Podman disables protections including seccomp filtering and SELinux/AppArmor separation. Webtop uses this mode for Docker-in-Docker and may download and start Docker inside the desktop. Adding `-e START_DOCKER=false` disables that startup behavior while leaving the broader privileges in place.

For a storage permission error, check the directory owner, the UID/GID settings and `:Z` first. For GPU access, consider granting just `--device /dev/dri` if your host supports it. Keep the host's Docker and Podman sockets out of Webtop.

<a name="systemd"></a>

## ⚙️ Run with systemd and automatic updates

Use the [Podman Quadlet setup guide](systemd/README.md) to start Webtop at boot and enable daily image updates. Choose **one file**. We recommend rootless, unprivileged Podman.

| Podman mode | Container privileges | Fedora KDE | Fedora XFCE |
| --- | --- | --- | --- |
| Rootless | Unprivileged | [KDE](systemd/rootless/unprivileged/webtop-kde.container) | [XFCE](systemd/rootless/unprivileged/webtop-xfce.container) |
| Rootless | Privileged | [KDE](systemd/rootless/privileged/webtop-kde.container) | [XFCE](systemd/rootless/privileged/webtop-xfce.container) |
| Rootful | Unprivileged | [KDE](systemd/rootful/unprivileged/webtop-kde.container) | [XFCE](systemd/rootful/unprivileged/webtop-xfce.container) |
| Rootful | Privileged | [KDE](systemd/rootful/privileged/webtop-kde.container) | [XFCE](systemd/rootful/privileged/webtop-xfce.container) |

Every `podman run` example includes `--label io.containers.autoupdate=registry`. Each Quadlet sets the same label through `AutoUpdate=registry`. [Podman auto-update](https://docs.podman.io/en/latest/markdown/podman-auto-update.1.html) requires systemd to manage the container. A container started directly from your shell will not update automatically.

For daily updates, start the desktop with Quadlet and [enable the Podman timer](systemd/README.md#updates). An update restarts the desktop and keeps your files in `/config`. Save open work before updating.

<a name="manage"></a>

## 🛠️ Manage the containers

For a desktop launched with `podman run`, use the commands below. Use `sudo podman` for rootful containers and substitute `webtop-xfce` for XFCE. For Quadlets, [manage the systemd service](systemd/README.md#manage).

| Task | Command |
| --- | --- |
| List containers, including stopped ones | `podman ps -a` |
| Check published ports | `podman port webtop-kde` |
| Read recent logs | `podman logs --tail 50 webtop-kde` |
| Stop or start | `podman stop webtop-kde` or `podman start webtop-kde` |
| Restart | `podman restart webtop-kde` |

**To change the browser password**, follow the method you used to start Webtop.

- **Podman secret** — Repeat the password step with `secret create --replace webtop-password -` in place of `secret create webtop-password -`. Recreate each container using that secret.
- **Plaintext password** — Update the `-e PASSWORD` value in your local run command and recreate the container.

**To recreate a container**, save your work and back up anything outside `/config` that you need. The following removes the container and its writable layer. The named volume or host folder stays in place. Rerun the same launch block with your changes and the same storage source.

```bash
podman stop webtop-kde && podman rm webtop-kde
```

## 🔗 Container images and documentation

- 📰 [Webtop 5.0 and Selkies 2.0 release announcement](https://www.linuxserver.io/blog/webtop-5-0-and-selkies-2-0-everything-everywhere-all-in-one-release) · LinuxServer.io
- [LinuxServer Webtop image, Fedora tags and ports](https://docs.linuxserver.io/images/docker-webtop/)
- [Selkies configuration and TLS files](https://docs.linuxserver.io/selkies/user-guide/configuration/) and [security guidance](https://docs.linuxserver.io/selkies/user-guide/security/)
- [Podman run options, user namespaces, mounts and privileges](https://docs.podman.io/en/latest/markdown/podman-run.1.html) and [Podman secrets](https://docs.podman.io/en/latest/markdown/podman-secret-create.1.html)
