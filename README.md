# svrvpn-manager

One small POSIX `sh` tool to install, configure and run VPN/proxy clients on **any Linux distro, Docker/Podman container or Kubernetes pod**.
No APT/YUM/APK needed (clients come from GitHub releases), no systemd required.

| Client | Input | How it runs |
|---|---|---|
| `hiddify` | subscription URL | Hiddify Core, local proxy (default port 12334) |
| `singbox` | JSON config file | sing-box (port 2080, your config's inbound) |
| `xray` | JSON config file | Xray-core (port 10809) |
| `mihomo` | Clash subscription URL | mihomo / Clash.Meta (port 7890) |
| `outline` | `ss://` or `ssconf://` access key | converted to sing-box config (port 1080) |
| `openvpn` | `.ovpn` file (+ user/pass) | tun VPN (needs root / NET_ADMIN) |
| `custom` | any command | anything that stays in foreground (`ss-local`, `trojan-go`, `naive` ...) |

WireGuard, VLESS, VMess, Trojan, Hysteria2, TUIC ... can be used through `singbox` / `xray` / `mihomo` with your own config.

## Install

```sh
# replace YOUR_GITHUB_USER (also edit SELF_URL inside the script once)
curl -fsSL https://raw.githubusercontent.com/YOUR_GITHUB_USER/svrvpn-manager/main/svrvpn-manager | sh -s -- install-self
# or
wget -qO- https://raw.githubusercontent.com/YOUR_GITHUB_USER/svrvpn-manager/main/svrvpn-manager | sh -s -- install-self
```

Root installs to `/usr/local/bin`; non-root to `~/.svrvpn/bin`. Needs only `sh`, `curl` (or `wget`), `tar`, `gzip` (`unzip`/`bsdtar`/`python3` only for Xray).

## Quick start

```sh
svrvpn-manager                       # interactive menu
svrvpn-manager install hiddify       # download client
svrvpn-manager set hiddify 'https://your-sub-url'
svrvpn-manager switch hiddify
svrvpn-manager on                    # start (background)
svrvpn-manager test                  # direct IP vs proxy IP
eval "$(svrvpn-manager env)"         # export http(s)_proxy in this shell
svrvpn-manager off
```

Outline: `svrvpn-manager install outline && svrvpn-manager set outline 'ss://...' && svrvpn-manager switch outline && svrvpn-manager on`
(Outline `prefix` option is not supported by sing-box.)

OpenVPN: `install openvpn` uses the OS package manager (no standalone build exists). It reroutes **all** traffic, so SSH can drop. Use `config pull-routes 0` to ignore the server's default-route push.

## Blocked network / blocked repositories

- GitHub mirror: `export SVRVPN_GH_PROXY='https://your-mirror.example/'` (prefix is added before `https://github.com/...`).
- Fully offline: download the release archive elsewhere, copy it over, then
  `svrvpn-manager install singbox --file ./sing-box-1.x-linux-amd64.tar.gz`
- Pin a version: `svrvpn-manager install singbox v1.11.4`

## Containers & Kubernetes

`svrvpn-manager run` runs the client in the **foreground** (PID 1 friendly) and configures itself from environment variables:

| Variable | Meaning |
|---|---|
| `SVRVPN_CLIENT` | hiddify / singbox / xray / mihomo / outline / openvpn / custom |
| `SVRVPN_SUBSCRIPTION` | URL or Outline key |
| `SVRVPN_CONFIG_FILE` | path to JSON / .ovpn (e.g. a mounted ConfigMap) |
| `SVRVPN_COMMAND` | command for `custom` |
| `SVRVPN_PORT`, `SVRVPN_LISTEN` | proxy port; `0.0.0.0` to share with other containers |
| `SVRVPN_HOME` | writable data dir for non-root / read-only images (e.g. `/tmp/svrvpn`) |
| `SVRVPN_AUTO_INSTALL=1` | download the client at start if missing |
| `SVRVPN_OPENVPN_USER` / `_PASS` | OpenVPN credentials |

See `examples/Dockerfile` and `examples/k8s-sidecar.yaml` (readiness probe: `svrvpn-manager health`).
OpenVPN in containers needs `--cap-add NET_ADMIN --device /dev/net/tun` (Kubernetes: `securityContext.capabilities.add: [NET_ADMIN]` and a tun device).

## Process control

With systemd (root) `on` creates a `svrvpn.service`; otherwise a built-in daemon (PID file + log in the state dir) is used. Force with `SVRVPN_MODE=daemon|systemd`.

## Notes

- sing-box / Xray / mihomo configs must expose a local `mixed`/`http` inbound on the port shown by `svrvpn-manager config`.
- Change the port with `svrvpn-manager config port 2081`, then `restart`.
- `uninstall` removes settings and the service but keeps client binaries.
