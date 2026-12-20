<p align="center"><img src="img/icon.svg" width="110" alt=""></p>

# North Linux

A Debian 12 system with its own look, privacy tools and security tools. It uses KDE Plasma 5.27.

**Website: https://johnsonjust906-creator.github.io/north-linux/**

![The North Linux desktop with North Linux Center open](img/desktop.jpg)

## What is in it

- **Its own look.** Own fonts, icons, cursors, window frames, boot menu, startup and login, with a moving polar sky. Alt+Tab moves windows along an arc.
- **Apps when you need them.** Open Helium, Tor Browser, Claude, ChatGPT, Proton VPN or Handy, or type the name of a security tool. If it is missing, North offers to install it from its maker or from Debian.
- **Privacy.** The firewall blocks incoming connections, Wi-Fi uses a random address, and `north tor` opens a terminal that connects through Tor.
- **Protection.** North Shield checks files with ClamAV. North USB keeps new USB devices blocked until you allow them.
- **Security tools with explanations.** North Tools says what each tool does, gives an example and shows the result as text. Use them only on systems that you own or have permission to test.
- **Updates.** North Updates looks for new versions in the background and can install them on a schedule.

## Add it to Debian 12

```sh
curl -fLO https://johnsonjust906-creator.github.io/north-linux/north-repository.deb
sudo apt install ./north-repository.deb
sudo apt update
sudo apt install north-desktop north-usb north-hardening north-widgets north-tasks
```

From then on, `apt` updates North together with the rest of the system.

## Packages

| Package | What it does |
| --- | --- |
| `north-desktop` | The look, North Linux Center and the `north` command |
| `north-apps` | Installs apps and tools the first time you run them |
| `north-updates` | Looks for updates and installs them |
| `north-shield` | Checks files for harmful software |
| `north-tools` | Privacy and security tools, explained |
| `north-editor` | A small code editor |
| `north-usb` | Asks before a new USB device may work |
| `north-hardening` | Stricter kernel settings and AppArmor |
| `north-widgets` | A desktop widget that shows which protections are on |
| `north-tasks` | Task manager with Ctrl+Shift+Esc |
| `north-builder` | Tools and the `northbuild` command for changing the look |
| `north-release` | The North Linux name and version |
| `north-repository` | Signing key and package addresses |
| `north-fonts`, `north-ui` | Shared fonts and window style |
| `north-wallpapers` | Three 4K wallpapers, through `pacman` |

Use `pacman` only for North's own extras. Packages made for Arch can break a Debian system.

## Change the look

```sh
sudo apt install north-builder
northbuild new mytheme     # your own copy of the North look
northbuild use mytheme     # switch to it
northbuild pack mytheme    # make a package from it
northbuild all             # install every app and wallpaper
```

## Good to know

- North runs on 64-bit Intel and AMD computers (amd64). An ARM version is planned.
- A live ISO with every app and an installer ISO are in the works. They are not available here yet.
- This repository holds the finished website and packages, not the source.

## Check the signing key

Every package list is signed. `apt` and `pacman` refuse anything that does not match this key:

```
9968 736E E1D2 3F74 CC6E 76B3 840E A143 0FEF 1D10
```

Compare it with `gpg --show-keys /usr/share/keyrings/north-linux.gpg`.

## Licence

© 2026 CHILLY. [All rights reserved](LICENSE), except for [parts under other licences](THIRD-PARTY.txt). North Linux is an independent project based on Debian. It is not made or endorsed by Debian or KDE.
