# SVRVPN Manager

Linux server ပေါ်မှာ blocked ဖြစ်နေတဲ့ package နဲ့ container image တွေကို Hiddify သို့မဟုတ် Outline ကနေ download လုပ်ပေးတဲ့ script ဖြစ်ပါတယ်။

Server တစ်ခုလုံးကို VPN ထဲ မထည့်ပါဘူး။ `127.0.0.1` ပေါ်မှာ proxy ဖွင့်ပြီး၊ အဲ့ဒီ proxy ကို သုံးတဲ့ program တွေပဲ VPN ကနေ ထွက်ပါတယ်။ Routing၊ firewall၊ SSH နဲ့ Web UI ကို မပြင်ပါဘူး။

## လိုအပ်ချက်

- systemd ပါတဲ့ Linux
- root user
- Hiddify subscription link သို့မဟုတ် Outline key (`ss://`, `ssconf://`)
- Image download သုံးမယ်ဆိုရင် `skopeo` နဲ့ `python3`

| OS | Support |
|---|---|
| Debian, Ubuntu, Proxmox VE | Yes |
| RHEL, Rocky, Alma, openSUSE | Yes |

## Download ယူနည်း

`USERNAME` နဲ့ `REPO` နေရာမှာ ကိုယ့် GitHub နာမည်ကို ထည့်ပါ။

နည်း ၁: `curl`

```bash
curl -fL -o svrvpn-manager https://raw.githubusercontent.com/kyawthet-git123/svrvpn-manager/main/svrvpn-manager
```

နည်း ၂: `git`

```bash
git clone https://github.com/kyawthet-git123/svrvpn-manager.git
cd svrvpn-manager
```

## Install နဲ့ Run

```bash
sudo install -m 755 svrvpn-manager /usr/local/sbin/svrvpn-manager
sudo svrvpn-manager
```

### ပထမဆုံးအကြိမ် အစဉ်လိုက်

1. Menu `8`: client install လုပ်ပါ (Outline သုံးရင် sing-box လိုပါတယ်)
2. Menu `1` (Hiddify) သို့မဟုတ် `2` (Outline): link/key ထည့်ပါ
3. Menu `3`: သုံးမယ့် client ကို ရွေးပါ
4. Menu `4`: VPN ON
5. Menu `7`: connection စစ်ပါ
6. Terminal အသစ်ဖွင့်ပါ သို့မဟုတ် `source /etc/profile.d/svrvpn-proxy.sh`

## Menu

`sudo svrvpn-manager` run လိုက်ရင် ဒီလို ပေါ်ပါမယ်။

```text
======================================
      SVRVPN MANAGER (Hiddify/Outline)
======================================

VPN STATUS  : OFF
CLIENT      : Outline
APT PROXY   : DISABLED
SHELL PROXY : DISABLED

--------------------------------------
 1. Setup / Change Hiddify Subscription URL
 2. Setup / Change Outline Key
 3. Switch Client (Hiddify / Outline)
 4. VPN ON
 5. VPN OFF
 6. VPN Status
 7. Test VPN Connection
 8. Install / Update Clients
 9. Extra NO_PROXY (internal / management)
10. Download image -> Docker / Kubernetes
11. Download kubeadm images
 0. Exit
--------------------------------------

Select option:
```

### Menu တစ်ခုချင်း

| No. | အမည် | လုပ်ဆောင်ချက် |
|---|---|---|
| 1 | Setup / Change Hiddify Subscription URL | Hiddify link ထည့်/ပြောင်း |
| 2 | Setup / Change Outline Key | Outline key ထည့်/ပြောင်း |
| 3 | Switch Client | Hiddify / Outline ပြောင်း |
| 4 | VPN ON | Proxy ဖွင့်ပြီး package manager setting ထည့် |
| 5 | VPN OFF | Proxy ပိတ်ပြီး setting ဖြုတ် |
| 6 | VPN Status | လက်ရှိ အခြေအနေ ကြည့် |
| 7 | Test VPN Connection | VPN ကနေ ထွက်မထွက် စစ် |
| 8 | Install / Update Clients | Hiddify Core / sing-box install |
| 9 | Extra NO_PROXY | Proxy မသုံးစေချင်တဲ့ internal domain/IP ထည့် |
| 10 | Download image | Image ကို Docker / Kubernetes / file ထဲ download |
| 11 | Download kubeadm images | kubeadm လိုအပ်တဲ့ image အကုန် download |
| 0 | Exit | ထွက် |

## Usage (Command line)

Menu အစား command line ကနေလည်း တိုက်ရိုက် သုံးနိုင်ပါတယ်။

```text
Usage: svrvpn-manager [menu|on|off|status|test|image|load|kubeadm-images]
```

| Command | Menu | လုပ်ဆောင်ချက် |
|---|---|---|
| `sudo svrvpn-manager` | - | Menu ဖွင့် |
| `sudo svrvpn-manager on` | 4 | VPN ON |
| `sudo svrvpn-manager off` | 5 | VPN OFF |
| `sudo svrvpn-manager status` | 6 | အခြေအနေ ကြည့် |
| `sudo svrvpn-manager test` | 7 | Connection စစ် |
| `sudo svrvpn-manager image docker NAME:TAG` | 10 | Docker ထဲ download |
| `sudo svrvpn-manager image k8s NAME:TAG` | 10 | Kubernetes ထဲ download |
| `sudo svrvpn-manager image file NAME:TAG` | 10 | `.tar` file အဖြစ် သိမ်း |
| `sudo svrvpn-manager load docker FILE` | - | `.tar` ကို Docker ထဲ import |
| `sudo svrvpn-manager load k8s FILE` | - | `.tar` ကို Kubernetes ထဲ import |
| `sudo svrvpn-manager kubeadm-images VERSION` | 11 | kubeadm images download |

Menu `1`, `2`, `3`, `8`, `9` ကို menu ကနေ သုံးပါ။

## Package manager

VPN ON ပြီး terminal အသစ်မှာ ပုံမှန်အတိုင်း သုံးပါ။

```bash
apt update && apt upgrade      # Debian / Ubuntu / Proxmox
dnf update                     # RHEL / Rocky / Alma
yum update
zypper refresh && zypper update
pip install PACKAGE
npm install PACKAGE
git clone https://github.com/...
```

Cron job၊ systemd service နဲ့ Java (Maven/Gradle) က proxy ကို အလိုအလျောက် မသုံးပါ။

## Container image download

Host က `skopeo` နဲ့ download လုပ်ပြီး import လုပ်ပေးပါတယ်။ Docker/containerd ကို restart မလုပ်ပါဘူး။

```text
VPN -> skopeo download -> .tar -> docker load / ctr import
```

`skopeo` ကို `apt`, `dnf`, `yum` သို့မဟုတ် `zypper` နဲ့ install လုပ်ပါ။

```bash
sudo svrvpn-manager image docker nginx:1.27     # Docker ထဲ
sudo svrvpn-manager image k8s nginx:1.27        # Kubernetes (containerd) ထဲ
sudo svrvpn-manager image file nginx:1.27       # .tar file အဖြစ်
sudo svrvpn-manager kubeadm-images v1.31.4      # kubeadm images
```

`file` နဲ့ သိမ်းရင် `/var/tmp/svrvpn-images/` ထဲ ရောက်ပါတယ်။ တခြား node ဆီ ကူးနည်း:

```bash
scp /var/tmp/svrvpn-images/docker.io_library_nginx_1.27.tar root@NODE_IP:/var/tmp/

# အဲ့ဒီ node ပေါ်မှာ
sudo svrvpn-manager load k8s /var/tmp/docker.io_library_nginx_1.27.tar
```

စည်းကမ်းများ:

- Version အတိအကျ ပေးရပါမယ် (`latest` မရ)
- နာမည်တူ image ရှိရင် မအစားထိုးပါ
- Disk 75% နဲ့အထက်ဆိုရင် မစပါ
- Kubernetes မှာ node တိုင်း image ရှိရပြီး `imagePullPolicy: Always` မဖြစ်ရပါ

## မပါဝင်သေးတာ

- Docker container၊ Kubernetes pod၊ Proxmox LXC **ထဲက** package manager
- `ping`၊ SSH လို HTTP/HTTPS မဟုတ်တဲ့ traffic
- `docker pull` / `kubectl` က image ကို တိုက်ရိုက် pull လုပ်တာ (အပေါ်က image command ကို သုံးပါ)

## ပြဿနာ စစ်နည်း

```bash
sudo svrvpn-manager status
sudo journalctl -u svrvpn -n 50 --no-pager
```

`STOPPED BY SAFETY GUARD` ပေါ်ရင် config က routing ကို ပြောင်းဖို့ ကြိုးစားလို့ ရပ်လိုက်တာပါ။ Proxy-only config ကို သုံးပါ။

## Uninstall

```bash
sudo svrvpn-manager off
sudo systemctl disable --now svrvpn
sudo rm -f /usr/local/sbin/svrvpn-manager /usr/local/sbin/svrvpn-start /usr/local/sbin/svrvpn-guard
sudo rm -f /etc/systemd/system/svrvpn.service
sudo rm -rf /etc/svrvpn /var/lib/svrvpn /var/tmp/svrvpn-images
sudo sed -i '/svrvpn-proxy/d' /etc/bash.bashrc    # RHEL: /etc/bashrc
sudo systemctl daemon-reload
```

## သတိပြုရန်

- Subscription link နဲ့ Outline key ကို GitHub ပေါ် မတင်ပါနဲ့။
