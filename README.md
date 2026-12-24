# debian-setup

Do the following with the root.

```bash
apt install sudo vim tmux emacs w3m curl
```

## sudoers setup

```bash
adduser hagi sudo
```

---

Do the following with the user.

## neovim setup

```bash
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.appimage
chmod u+x nvim-linux-x86_64.appimage
sudo mv nvim-linux-x86_64.appimage /usr/local/bin/nvim
```

## network setup

```bash
sudo apt install wireless-tools

# https://packages.debian.org/stable/firmware-iwlwifi
# dpkg -i PACKAGE

touch /etc/wpa_supplicant/wpa_supplicant.conf
```

Add this to `/etc/network/wpa_supplicant/wpa_supplicant.conf`

```
network={
    ssid="YOUR_SSID"
    scan_ssid=1
    key_mgmt=WPA-PSK
    proto=WPA WPA2
    pairwise=CCMP TKIP
    group=CCMP TKIP WEP104 WEP40
    psk="YOUR_PASSWORD"
    priority=1
}
```

Add this to `/etc/network/interfaces`

```
iface wlp61s0 inet dhcp
	wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```

If you want to scan SSID, enter this command.

```
iwlist scan
```

Helpful URL
https://wiki.debian.org/WiFi/HowToUse

```bash
sudo ifup wlp61s0
```

## WireGuard setup

Use WireGuard to connect to a Debian server without exposing SSH to the Internet. The following example uses the `10.77.77.0/24` VPN network, UDP port `51820`, and one client (`10.77.77.10`). Choose a private subnet that does not overlap with your local networks.

### Generate keys (server and client)

On each Debian machine, generate its own key pair once. Do not reuse or overwrite an existing key pair.

```bash
sudo apt install wireguard
sudo install -d -m 700 /etc/wireguard
sudo sh -c 'umask 077; wg genkey | tee /etc/wireguard/wg.key | wg pubkey > /etc/wireguard/wg.pub'
sudo cat /etc/wireguard/wg.pub
```

Exchange only the public keys. Keep the private key and configuration files private (`600`).

### Server setup

Create `/etc/wireguard/wg0.conf`:

```bash
sudo touch /etc/wireguard/wg0.conf
sudo chmod 600 /etc/wireguard/wg0.conf
sudoedit /etc/wireguard/wg0.conf
```

```ini
[Interface]
Address = 10.77.77.1/24
ListenPort = 51820
PrivateKey = SERVER_PRIVATE_KEY

[Peer]
PublicKey = CLIENT_PUBLIC_KEY
AllowedIPs = 10.77.77.10/32
```

Replace `SERVER_PRIVATE_KEY` with the contents of the server's `wg.key` and `CLIENT_PUBLIC_KEY` with the client's public key.

```bash
sudo systemctl enable --now wg-quick@wg0
sudo wg show
```

Allow inbound UDP port `51820` in the server and provider firewalls. Use the server's actual publicly reachable IP address; a proxied HTTP hostname cannot forward WireGuard traffic.

### Client setup (Debian)

Create `/etc/wireguard/vps.conf` with permissions `600`, using the client's private key and the server's public key.

```bash
sudo touch /etc/wireguard/vps.conf
sudo chmod 600 /etc/wireguard/vps.conf
sudoedit /etc/wireguard/vps.conf
```

```ini
[Interface]
Address = 10.77.77.10/32
PrivateKey = CLIENT_PRIVATE_KEY

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = 192.0.2.1:51820
AllowedIPs = 10.77.77.1/32
PersistentKeepalive = 25
```

Replace the documentation IP address (`192.0.2.1`) with the actual server address. `AllowedIPs` routes only the server's VPN address through the tunnel; regular Internet traffic uses the normal connection.

```bash
sudo wg-quick up vps
sudo wg show
ping -c 3 10.77.77.1
ssh YOUR_USER@10.77.77.1
```

To disconnect:

```bash
sudo wg-quick down vps
```

Alternatively, manage the connection with systemd (do not use both methods at the same time):

```bash
sudo systemctl enable --now wg-quick@vps
sudo systemctl disable --now wg-quick@vps
```

For macOS, `brew install wireguard-tools` provides the same CLI. Use a separate key pair and VPN address, and run `sudo wg-quick up /path/to/vps.conf` (or `down` to disconnect).

### Add another client

Generate a separate key pair for each client. Assign a unique VPN address and append a `[Peer]` section to the server's `wg0.conf`.

```ini
[Peer]
PublicKey = SECOND_CLIENT_PUBLIC_KEY
AllowedIPs = 10.77.77.20/32
```

Configure the second client's `Address` as `10.77.77.20/32` and keep its peer's `AllowedIPs` as `10.77.77.1/32`.

Reload peer changes without stopping the tunnel:

```bash
sudo systemctl reload wg-quick@wg0
sudo wg show wg0 allowed-ips
```

Each client must have its own key and distinct `AllowedIPs` on the server. If a peer shows `allowed ips: (none)`, check for duplicate addresses or missing settings.

### Restrict SSH to WireGuard (optional)

First confirm that a new SSH session through WireGuard works and that the provider's recovery console is accessible. Keep the existing SSH session open until verification is complete.

The following UFW example assumes no existing firewall configuration and SSH on TCP port `22`. Replace `22` with the actual SSH port if necessary. Review existing listeners and rules before enabling UFW; allow any other services that must remain accessible.

```bash
sudo ss -lntup
sudo nft list ruleset
sudo apt install ufw
sudo grep '^IPV6=' /etc/default/ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 51820/udp
sudo ufw allow in on wg0 to any port 22 proto tcp
# Only for a public HTTP/HTTPS server:
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

Ensure `IPV6=yes` in `/etc/default/ufw` before enabling the firewall. Remove any existing unrestricted SSH allow rule (e.g. `sudo ufw delete allow 22/tcp`) only after the VPN connection and console access have been verified.

From a client, verify that a new SSH connection to the VPN address succeeds, and that SSH to the public IPv4 and IPv6 addresses fails. Never disable the WireGuard port on the provider firewall when restricting SSH.

Helpful URLs

- https://www.wireguard.com/quickstart/
- https://manpages.debian.org/trixie/wireguard-tools/wg-quick.8.en.html
- https://manpages.debian.org/trixie/ufw/ufw.8.en.html

## nocaps setup

Edit `/etc/default/keyboard`

```
XKBOPTIONS="ctrl:nocaps"
```

## environment setup

```bash
sudo apt install git
git clone https://github.com/iPolyomino/dotfiles ~/.dotfiles
./.dotfiles/link.sh
```

### zsh setup

```bash
sudo apt install zsh zsh-doc
chsh -s /usr/bin/zsh
```

#### zplug setup

```zsh
curl -sL --proto-redir -all,https https://raw.githubusercontent.com/zplug/installer/master/installer.zsh | zsh

zplug install
zplug load
```

Helpful URL
https://github.com/zplug/zplug/blob/master/doc/guide/ja/README.md

#### vimplug setup

```zsh
sudo apt-get install vim-gtk
curl -fLo ~/.vim/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

#### dein.vim setup

```zsh
curl https://raw.githubusercontent.com/Shougo/dein.vim/master/bin/installer.sh > installer.sh
sh ./installer.sh ~/.cache/dein
```

### fzf setup

```zsh
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install
```

### rust setup

```zsh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

#### Racer setup

```zsh
sudo apt install build-essential
rustup toolchain add nightly
cargo +nightly install racer
```

https://github.com/racer-rust/racer

### anyenv setup

```zsh
git clone https://github.com/anyenv/anyenv ~/.anyenv
exec $SHELL -l
anyenv install --init
```

```zsh
sudo apt install build-essential
```

#### pyenv setup

```zsh
sudo apt -y install gcc make libssl-dev libbz2-dev libreadline-dev libsqlite3-dev zlib1g-dev libffi-dev
anyenv install pyenv
exec $SHELL -l
pyenv install 3.9.4
pyenv global $_
```

optional setup

```zsh
pip3 install pynvim
```

#### phpenv setup

```zsh
sudo apt install libcurl4-nss-dev libcurl4-gnutls-dev libjpeg-dev re2c libxml2-dev libtidy-dev libxslt-dev libmcrypt-dev  libreadline-dev libpng-dev
anyenv install phpenv
exec $SHELL -l
phpenv install 7.2.11
phpenv global $_
```

#### nodenv setup

```zsh
anyenv install nodenv
exec $SHELL -l
touch $(nodenv root)/default-packages
nodenv install 14.16.1
nodenv global $_
```

optional setup

```zsh
npm i -g firebase-tools http-server npm-check-updates
npm i -g neovim prettier typescript typescript-language-server
```

#### goenv setup

```zsh
anyenv install goenv
exec $SHELL -l
goenv install 1.16.3
mkdir ~/go
echo 'export GOPATH="$HOME/go"' >> ~/.zshrc
echo 'export PATH="$PATH:$GOPATH/bin"' >> ~/.zshrc
echo 'export GOENV_DISABLE_GOPATH=1' >> ~/.zshrc
source ~/.zshrc
exec $SHELL -l
goenv global 1.16.3
```

optional setup

```zsh
go get -u github.com/motemen/ghq
```

Add this to `~/.zshrc`

```
function ghq-fzf() {
  local selected_dir=$(ghq list | fzf --query="$LBUFFER")

  if [ -n "$selected_dir" ]; then
    BUFFER="cd $(ghq root)/${selected_dir}"
    zle accept-line
  fi

  zle reset-prompt
}

zle -N ghq-fzf
bindkey "^g" ghq-fzf
```

### If you want to install with `apt`

_python_

```zsh
sudo apt install python3 python3-dev python3-pip
```

_php_

```zsh
sudo apt install php
```

_node_

```zsh
sudo apt install nodejs npm
```

_go_

```zsh
sudo apt install golang-go
```

## spacemacs setup

```zsh
git clone https://github.com/syl20bnr/spacemacs ~/.emacs.d
```

## additional packages

```zsh
sudo apt install xsel firefox-esr
```

### Install Firefox Developer Edition

Download from website
https://www.mozilla.org/en-US/firefox/channel/desktop/

```zsh
sudo apt install libdbus-glib-1-2
```

```zsh
tar -xvf firefox-*.tar.bz2
sudo mv /home/hagi/Downloads/firefox /opt
sudo ln -s /opt/firefox/firefox /usr/local/bin/firefox
sudo touch /usr/share/applications/firefox-developer.desktop
```

Edit config file

```
[Desktop Entry]
Name=Firefox Developer
GenericName=Firefox Developer Edition
Exec=/usr/local/bin/firefox
Terminal=false
Icon=/opt/firefox/browser/chrome/icons/default/default48.png
Type=Application
Categories=Application;Network;X-Developer;
Comment=Firefox Developer Edition Web Browser
```

Update default browser

```zsh
sudo update-alternatives --install /usr/bin/x-www-browser x-www-browser /usr/local/bin/firefox 500
sudo update-alternatives --config x-www-browser
```

### Install Alacritty

```zsh
sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
git clone git@github.com:alacritty/alacritty.git
cd alacritty
cargo install cargo-deb
cargo deb --install -p alacritty
```

### Install bat command

Download from website
https://github.com/sharkdp/bat/releases

```zsh
sudo dpkg -i bat_*_amd64.deb
```

## generate ssh-key

```zsh
ssh-keygen -t ed25519
```

Edit config file

```
Host github.com
    HostName github.com
    IdentityFile ~/.ssh/github_ed25519
```

## skk

```zsh
sudo apt install ddskk skkdic uim uim-skk dbskkd-cdb skkdic-cdb
echo "(define default-im-name 'skk)" > ~/.uim
```

## mozc

### Japanese Input Method (Fcitx5 + Mozc)

#### Install

```zsh
sudo apt install \
  fcitx5 \
  fcitx5-mozc \
  fcitx5-config-qt \
  fcitx5-frontend-gtk2 \
  fcitx5-frontend-gtk3 \
  fcitx5-frontend-gtk4 \
  fcitx5-frontend-qt5 \
  fcitx5-frontend-qt6 \
  dbus-x11 \
  im-config
```

#### Configure

```zsh
im-config -n fcitx5
```

Log out and log back in.

```zsh
fcitx5-configtool
```

##### Input Method

- Add `Mozc` to Current Input Method.

##### Global Options

Enable `Show Advanced Options`.

| Option | Value |
| --- | --- |
| Show preedit in application | Enabled |
| Activate Input Method | `Alt_R` |
| Deactivate Input Method | `Alt_L` |
| Trigger Input Method | None |

##### Firefox

Open `about:config` and set the following preference to prevent the menu bar from appearing when pressing Alt.

| Preference | Value |
| --- | --- |
| `ui.key.menuAccessKeyFocuses` | `false` |

#### Environment Variables

```zsh
env | grep -E '^(GTK_IM_MODULE|QT_IM_MODULE|XMODIFIERS)='
```

Expected output:

```text
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx
```

These variables are configured automatically by `im-config` when the X session loads its configuration.

The identifier is `fcitx`, not `fcitx5`.

#### Autostart

```zsh
pgrep -ax fcitx5
```

If Fcitx5 does not start automatically, add the following to `~/.config/i3/config`:

```conf
exec --no-startup-id fcitx5 -d
```

To restart Fcitx5 manually:

```zsh
fcitx5 -r -d
```

#### Keyboard Shortcuts

##### Input Method

| Shortcut | Action |
| --- | --- |
| Left Alt | English input |
| Right Alt | Japanese input |

##### Alacritty

| Shortcut | Action |
| --- | --- |
| Ctrl + Shift + C | Copy to CLIPBOARD |
| Ctrl + Shift + V | Paste from CLIPBOARD |
| Shift + Insert | Paste from PRIMARY |
| Middle Click | Paste from PRIMARY |

#### Clipboard

```zsh
# CLIPBOARD
xsel -ob

# PRIMARY
xsel -op
```

## emacs mozc

```zsh
sudo apt install emacs-mozc
```

Edit `~/.emacs`

```elisp
;;mozc
(require 'mozc)
(setq default-input-method "japanese-mozc")
```

### Docker

https://docs.docker.com/install/linux/docker-ce/debian/

use docker without sudo

```zsh
adduser hagi docker
```

### Docker Compose

https://docs.docker.com/compose/install/

## mew

```zsh
sudo apt install mew
```

## pdf viewer setup

```zsh
sudo apt install mupdf
xdg-mime default mupdf.desktop application/pdf
```

## i3 install

```zsh
sudo apt install i3 i3status dmenu feh i3lock
```

## urxvt resize font

https://github.com/simmel/urxvt-resize-font

```
mkdir ~/.urxvt/ext
cd $_
wget https://raw.githubusercontent.com/simmel/urxvt-resize-font/master/resize-font
echo 'urxvt.perl-ext-common: resize-font' >> ~/.Xdefaults
```
