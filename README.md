![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/gaofengnan/sesh-debian/total)
![GitHub Downloads (all assets, latest release)](https://img.shields.io/github/downloads/gaofengnan/sesh-debian/latest/total)
![GitHub Release](https://img.shields.io/github/v/release/gaofengnan/sesh-debian)
![GitHub Release Date](https://img.shields.io/github/release-date/gaofengnan/sesh-debian)

<h1>
   <p align="center">
     <a href="https://github.com/joshmedeski/sesh"><img src="https://github.com/gaofengnan/sesh-debian/blob/main/sesh-logo.png" alt="sesh Logo" width="128" style="margin-right: 20px"></a>
     <a href="https://www.debian.org/"><img src="https://github.com/gaofengnan/sesh-debian/blob/main/debian-logo.png" alt="Debian Logo" width="104" style="margin-left: 20px"></a>
     <br>sesh for Debian
   </p>
</h1>
<p align="center">
 sesh creates, finds and switches between tmux sessions in one command, from running sessions, configured projects and the directories you use most.
</p>

# sesh for Debian

> Fork of [dariogriffo/sesh-debian](https://github.com/dariogriffo/sesh-debian) (MIT); the original packaging is by Dario Griffo. Served at [deb.gaofn.xyz](https://deb.gaofn.xyz) for Debian 12 (bookworm) and 13 (trixie).

This repository contains build scripts to produce the _unofficial_ Debian packages
(.deb) for [sesh](https://github.com/joshmedeski/sesh/) hosted at [deb.gaofn.xyz](https://deb.gaofn.xyz)

Currently supported distros are:
- Debian Bookworm (v12), Trixie (v13), Forky (v14), Sid
- Ubuntu Jammy (22.04), Noble (24.04), Questing (25.10), Resolute (26.04), Stonking (26.10)

Supported architectures:
- amd64 (x86_64) - All distributions
- arm64 (aarch64) - All distributions
- i386 - Debian only (Ubuntu has no i386 release, and no i386 tmux)

These are the Linux architectures upstream publishes. There are no armhf,
armel, ppc64el, s390x or riscv64 packages.

> ℹ️ The package and the command are both **`sesh`**. Upstream's man page
> and bash, zsh and fish completions generated from the binary
> (`sesh completion <shell>`) are included.

sesh is a statically linked Go binary. It **depends on `tmux`** (from the
distribution, or the newer one on deb.gaofn.xyz), and when it runs inside
[herdr](https://herdr.dev) or Rex it drives those instead. Everything else is
optional and only suggested:

- `zoxide` is **no longer needed**: since 2.39.0 sesh keeps its own frecency
  store (`$XDG_DATA_HOME/sesh/frecency.txt`) and imports your zoxide database
  on first run. Set `[frecency] list_command = "zoxide query --list --score"`
  to keep using zoxide's ranking. zoxide is also on deb.gaofn.xyz.
- `fzf`, `gum` or `television` if you prefer them over the built-in
  `sesh picker` (fzf is also on deb.gaofn.xyz; gum is in the archives from
  Debian Trixie and Ubuntu Questing on).
- `git` for `sesh clone` and `sesh worktree`; `wl-clipboard`, `xclip` or
  `xsel` for `sesh worktree connect --clipboard`.

Updates come through apt: sesh has no self-updater. `sesh --version` and
`sesh picker` ask GitHub at most once a day whether a newer release exists and,
if so, show a notice with a link to it; nothing is downloaded. The next release reaches the
mirror shortly after upstream publishes it. Set `SESH_NO_UPDATE_NOTIFIER=1` to
turn the check off.

Neither Debian nor Ubuntu packages sesh. The package name matches upstream's
own `.deb` (`sesh`), so an install of upstream's `.deb` upgrades in place.

This is an unofficial community project to provide a package that's easy to
install on Debian. If you're looking for the sesh source code, see
[sesh](https://github.com/joshmedeski/sesh/).

## Install/Update

### The Debian way

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://deb.gaofn.xyz/deb.gaofn.xyz.gpg -o /etc/apt/keyrings/deb.gaofn.xyz.gpg
sudo curl -fsSL https://deb.gaofn.xyz/deb.gaofn.xyz.sources -o /etc/apt/sources.list.d/deb.gaofn.xyz.sources
# Debian 12 (bookworm): fetch deb.gaofn.xyz-bookworm.sources instead
sudo apt update
sudo apt install -y sesh
```

### Manual Installation

1. Download the .deb package for your architecture from
   the [Releases](https://github.com/gaofengnan/sesh-debian/releases) page.
2. Install the downloaded .deb package.

```sh
sudo apt install ./<filename>.deb
```
## Updating

To update to a new version, just follow any of the installation methods above. There's no need to uninstall the old version; it will be updated correctly.

## Building

### Build for single architecture
```sh
./build.sh <sesh_version> <build_version> <architecture>
# Example: ./build.sh 2.39.0 1 arm64
```

### Build for all architectures
```sh
./build.sh <sesh_version> <build_version> all
# Example: ./build.sh 2.39.0 1 all
```

## Roadmap

- [x] Produce a .deb package on GitHub Releases
- [x] Set up a debian mirror for easier updates
- [x] Multi-architecture support (amd64, arm64, i386)

## Disclaimer

- This repo is not open for issues related to sesh. This repo is only for _unofficial_ Debian packaging.
