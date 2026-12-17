# 🖥️🐧 Fedora Webtop with Podman

Run a Fedora KDE Plasma or XFCE desktop in your browser with [LinuxServer Webtop](https://docs.linuxserver.io/images/docker-webtop/). Both container images support `linux/amd64` and `linux/arm64`.

The examples use HTTPS and HTTP Basic Auth. You can run both desktops at the same time. KDE uses port `3001` on the host and XFCE uses `3002`. Both containers listen on port `3001` for HTTPS.

## 📦 Getting started

Use Bash on the Linux host and run the commands from your normal user account. On Fedora, install the tools if needed.

```bash
sudo dnf install podman curl openssl
```

1. Set the password for [rootless Podman](#rootless) or [rootful Podman](#rootful). Rootless is recommended for personal use.
2. Run the public image using **one storage option per desktop**.
3. [Verify the container](#verify) and open the desktop in your browser.

| Desktop | Open in your browser | Rootless | Rootful |
| --- | --- | --- | --- |
| Fedora KDE Plasma | [https://127.0.0.1:3001/](https://127.0.0.1:3001/) | [Volume](#rootless-kde-with-a-named-volume) · [Bind mount](#rootless-kde-with-a-bind-mount) | [Volume](#rootful-kde-with-a-named-volume) · [Bind mount](#rootful-kde-with-a-bind-mount) |
| Fedora XFCE | [https://127.0.0.1:3002/](https://127.0.0.1:3002/) | [Volume](#rootless-xfce-with-a-named-volume) · [Bind mount](#rootless-xfce-with-a-bind-mount) | [Volume](#rootful-xfce-with-a-named-volume) · [Bind mount](#rootful-xfce-with-a-bind-mount) |

[Custom certificates](#tls) · [What `--privileged` changes](#privileges) · [Container commands](#manage)

The browser username is **`webtop`**. Change `CUSTOM_USER` to use a different name. Both desktops use the same password within one Podman mode. Podman passes it to Webtop as `PASSWORD` without putting its value in your command history. The examples set `TZ=Europe/Copenhagen`.

> **Keep Webtop private.** The examples publish HTTPS on `127.0.0.1` only. Anyone who signs in can use passwordless `sudo` inside Webtop. Use an [SSH tunnel](#open-a-remote-desktop-over-ssh) for remote access. Avoid exposing Webtop to the internet with Basic Auth alone.

## 💾 Persistent storage

Webtop uses `/config` as the home directory of its desktop user, `abc`. Both storage options keep your home files and settings when you replace the container.

- **Named volume** — Podman creates and manages `webtop-kde-config` or `webtop-xfce-config` on first use.
- **Bind mount** — You can browse the files directly under `/home/<USER>/webtop/<folder>`. The examples use `$HOME/webtop/kde` and `$HOME/webtop/xfce`. Change the folder name in both the directory creation and the mount if needed.

Keep a separate directory or volume for each desktop. The `install -d` command creates the desktop folder with access limited to your user. On Fedora, `:Z` gives the bind mount a private SELinux label. Use it only on a dedicated folder, never on your entire home directory.

<a name="rootless"></a>

## ▶️ Run locally with rootless Podman

Run the container without `sudo`. The `--userns=keep-id` mapping lets the desktop write files as your host user. With `--user=0:0`, Webtop's startup process runs as root inside that user namespace. It sets the desktop user's IDs from `PUID` and `PGID`.

### Create the rootless password

Choose a long, unique password for the browser login. Input stays hidden. Run this once and wait for Podman to print a secret ID.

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

### Rootless KDE with a named volume

```bash
podman run -d \
  --name webtop-kde \
  --shm-size=1g \
  --userns=keep-id \
  --user=0:0 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 127.0.0.1:3001:3001 \
  -v webtop-kde-config:/config \
  lscr.io/linuxserver/webtop:fedora-kde
```

### Rootless KDE with a bind mount

```bash
install -d -m 700 "$HOME/webtop/kde" &&
podman run -d \
  --name webtop-kde \
  --shm-size=1g \
  --userns=keep-id \
  --user=0:0 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 127.0.0.1:3001:3001 \
  -v "$HOME/webtop/kde:/config:Z" \
  lscr.io/linuxserver/webtop:fedora-kde
```

### Rootless XFCE with a named volume

```bash
podman run -d \
  --name webtop-xfce \
  --shm-size=1g \
  --userns=keep-id \
  --user=0:0 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 127.0.0.1:3002:3001 \
  -v webtop-xfce-config:/config \
  lscr.io/linuxserver/webtop:fedora-xfce
```

### Rootless XFCE with a bind mount

```bash
install -d -m 700 "$HOME/webtop/xfce" &&
podman run -d \
  --name webtop-xfce \
  --shm-size=1g \
  --userns=keep-id \
  --user=0:0 \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 127.0.0.1:3002:3001 \
  -v "$HOME/webtop/xfce:/config:Z" \
  lscr.io/linuxserver/webtop:fedora-xfce
```

Open [KDE](https://127.0.0.1:3001/) or [XFCE](https://127.0.0.1:3002/) and [verify the login](#verify).

<a name="rootful"></a>

## ▶️ Run locally with rootful Podman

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
  --shm-size=1g \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 127.0.0.1:3001:3001 \
  -v webtop-kde-config:/config \
  lscr.io/linuxserver/webtop:fedora-kde
```

### Rootful KDE with a bind mount

```bash
install -d -m 700 "$HOME/webtop/kde" &&
sudo podman run -d \
  --name webtop-kde \
  --shm-size=1g \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 127.0.0.1:3001:3001 \
  -v "$HOME/webtop/kde:/config:Z" \
  lscr.io/linuxserver/webtop:fedora-kde
```

### Rootful XFCE with a named volume

```bash
sudo podman run -d \
  --name webtop-xfce \
  --shm-size=1g \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 127.0.0.1:3002:3001 \
  -v webtop-xfce-config:/config \
  lscr.io/linuxserver/webtop:fedora-xfce
```

### Rootful XFCE with a bind mount

```bash
install -d -m 700 "$HOME/webtop/xfce" &&
sudo podman run -d \
  --name webtop-xfce \
  --shm-size=1g \
  -e PUID="$(id -u)" -e PGID="$(id -g)" \
  -e TZ=Europe/Copenhagen \
  -e CUSTOM_USER=webtop \
  --secret webtop-password,type=env,target=PASSWORD \
  -p 127.0.0.1:3002:3001 \
  -v "$HOME/webtop/xfce:/config:Z" \
  lscr.io/linuxserver/webtop:fedora-xfce
```

<a name="verify"></a>

## ✅ Verify the container

The remaining examples use **rootless KDE**. For rootful containers, replace `podman` with `sudo podman`. For XFCE, use `webtop-xfce` and host port `3002`.

Check that the container is running and that Webtop asks for a password.

```bash
podman ps --filter name=webtop-kde
curl -ksS -D - -o /dev/null https://127.0.0.1:3001/
```

Expect **HTTP 401** and a `WWW-Authenticate: Basic` header. The `-k` flag skips certificate verification for this local check without credentials. If the connection fails, allow a moment for startup and check `podman logs --tail 50 webtop-kde`.

Open [KDE](https://127.0.0.1:3001/) or [XFCE](https://127.0.0.1:3002/). On first startup, Webtop creates a self-signed certificate. Compare its SHA-256 fingerprint with the certificate shown in your browser before accepting the warning.

```bash
podman exec --user abc webtop-kde cat /config/ssl/cert.pem |
  openssl x509 -noout -fingerprint -sha256
```

Sign in as **`webtop`** with the password you created.

> **Webtop disables Basic Auth when `PASSWORD` is empty or unset.** If a fresh private window opens the desktop without asking for a login, stop the container and check the password setup.

### Open a remote desktop over SSH

Run this on the computer with your browser. Replace `user@server` with your SSH login. Keep the tunnel open and use the same local URLs as above.

```bash
ssh -N -L 127.0.0.1:3001:127.0.0.1:3001 \
       -L 127.0.0.1:3002:127.0.0.1:3002 user@server
```

<a name="tls"></a>

## 🔐 Use your own certificate

Webtop's [startup script](https://github.com/linuxserver/docker-baseimage-selkies/blob/master/root/etc/s6-overlay/s6-rc.d/svc-selkies/run) passes these paths directly to Selkies. Choose **A** to store the files in the desktop home or **B** to point Webtop at existing host files.

| File | Example source on the host | Required path in Webtop |
| --- | --- | --- |
| PEM server certificate followed by intermediate certificates | `fullchain.pem` | `/config/ssl/cert.pem` |
| Matching unencrypted PEM private key | `privkey.pem` | `/config/ssl/cert.key` |

Set these two paths in the shell on the **Podman host**. Replace the examples with your files. Use a dedicated key that your user can read. Anyone with full desktop access can read the key even when mounted read-only.

```bash
CERT="$HOME/webtop/kde-tls/fullchain.pem"
KEY="$HOME/webtop/kde-tls/privkey.pem"
openssl x509 -in "$CERT" -noout -subject -dates -ext subjectAltName
```

### A. Copy the files into `/config/ssl`

Start Webtop once so it creates `/config/ssl`. These commands replace its generated pair. Save a backup first if you already installed a custom pair.

**Bind mount** — For KDE, `/config/ssl` is `$HOME/webtop/kde/ssl` on the host. For XFCE, use `$HOME/webtop/xfce/ssl`.

```bash
dest="$HOME/webtop/kde/ssl"
install -d -m 700 "$dest" &&
install -m 600 "$KEY" "$dest/cert.key" &&
install -m 644 "$CERT" "$dest/cert.pem"
```

**Named volume** — Run the following against the running container. The shell reads the host files and writes them as `abc` inside Webtop. This also works for a bind mount.

```bash
podman exec -i --user abc webtop-kde sh -c 'umask 077; cat > /config/ssl/cert.key' < "$KEY" &&
podman exec -i --user abc webtop-kde sh -c 'cat > /config/ssl/cert.pem' < "$CERT"
```

Selkies watches the files and reloads a valid pair. Repeat the copy after renewal. To load it immediately, save your work and run `podman restart webtop-kde`.

### B. Mount existing certificate files read-only

Keep the original `/config` volume or bind mount. Insert these **two extra lines immediately before the image name** in your chosen run command. Both source files must already exist and be readable by the UID set in `PUID`.

```bash
  -v "$CERT:/config/ssl/cert.pem:ro,Z" \
  -v "$KEY:/config/ssl/cert.key:ro,Z" \
```

`ro` prevents Webtop from changing the host files. `Z` relabels the sources for one container. Keep the key at mode `600` and owned by your user. Use separate files for KDE and XFCE. Avoid relabeling shared system keys or an entire `/etc/letsencrypt` tree. Use method A for certificates managed there.

If the container already exists, [recreate it](#manage) with those lines. Single-file mounts can keep pointing to the old files when renewal replaces them. Recreate the container again after such a renewal.

### Verify the certificate

Use a hostname listed in the certificate's subject alternative names. For example, if it covers `desktop.example.org`, map that name to `127.0.0.1` on the browser computer and open `https://desktop.example.org:3001/`. The browser must trust the issuing CA. A DNS certificate only works at an IP address if it also covers that IP.

Test the hostname and trust chain without editing DNS. Replace the example hostname in both places. For a private CA, add `--cacert /path/to/ca.pem` to `curl`. A successful login returns HTTP 200.

```bash
curl --resolve desktop.example.org:3001:127.0.0.1 \
  --user webtop --silent --show-error --output /dev/null --write-out '%{http_code}\n' \
  https://desktop.example.org:3001/
```

<a name="privileges"></a>

## 🛡️ What `--privileged` changes

**Leave it out for KDE and XFCE.** Podman's rootless or rootful mode determines who starts the container. The separate `--privileged` flag controls which isolation measures Podman applies.

| Command | Effect on the host |
| --- | --- |
| `podman run` | Your account runs the container in a user namespace with Podman's default isolation. |
| `podman run --privileged` | Removes many protections and exposes devices your account can access. The container remains limited by your host account's privileges. |
| `sudo podman run` | Root starts the container. Podman still limits capabilities, device access and system calls. |
| `sudo podman run --privileged` | Removes those limits as host root. A compromised desktop could take control of the host. |

In privileged mode, Podman disables protections including seccomp filtering and SELinux/AppArmor separation. Webtop uses this mode for Docker-in-Docker and may download and start Docker inside the desktop. Adding `-e START_DOCKER=false` disables that startup behavior while leaving the broader privileges in place.

For a storage permission error, check the directory owner, the UID/GID settings and `:Z` first. For GPU access, consider granting just `--device /dev/dri` if your host supports it. Keep the host's Docker and Podman sockets out of Webtop.

<a name="manage"></a>

## 🛠️ Manage the containers

Use `sudo podman` for rootful containers. Substitute `webtop-xfce` for XFCE.

| Task | Command |
| --- | --- |
| List containers, including stopped ones | `podman ps -a` |
| Check published ports | `podman port webtop-kde` |
| Read recent logs | `podman logs --tail 50 webtop-kde` |
| Stop or start | `podman stop webtop-kde` or `podman start webtop-kde` |
| Restart | `podman restart webtop-kde` |

**To change the browser password**, repeat the password step for your Podman mode with `secret create --replace webtop-password -` in place of `secret create webtop-password -`. Recreate each container using that secret.

**To recreate a container**, save your work and back up anything outside `/config` that you need. The following removes the container and its writable layer. The named volume or host folder stays in place. Rerun the same launch block with your changes and the same storage source.

```bash
podman stop webtop-kde && podman rm webtop-kde
```

## 🔗 Container images and documentation

- [LinuxServer Webtop image, Fedora tags and ports](https://docs.linuxserver.io/images/docker-webtop/)
- [Selkies configuration and TLS files](https://docs.linuxserver.io/selkies/user-guide/configuration/) and [security guidance](https://docs.linuxserver.io/selkies/user-guide/security/)
- [Podman run options, user namespaces, mounts and privileges](https://docs.podman.io/en/latest/markdown/podman-run.1.html) and [Podman secrets](https://docs.podman.io/en/latest/markdown/podman-secret-create.1.html)
