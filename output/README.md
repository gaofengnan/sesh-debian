<div align="center">

# sesh

> Fork of [dariogriffo/sesh-debian](https://github.com/dariogriffo/sesh-debian) (MIT); the original packaging is by Dario Griffo. Served at [deb.gaofn.xyz](https://deb.gaofn.xyz) for Debian 12 (bookworm) and 13 (trixie).

**Smart session manager for tmux.**

![GitHub Release](https://img.shields.io/github/v/release/joshmedeski/sesh?display_name=tag)
![GitHub License](https://img.shields.io/github/license/joshmedeski/sesh)

</div>

## About

sesh creates, lists and switches between tmux sessions from one command.
It gathers sessions from the running tmux server, from projects you define in
`~/.config/sesh/sesh.toml`, from tmuxinator, and from the directories you
connect to most (its own frecency store, which imports your zoxide history on
first run). Connecting to a directory opens a session named after the project,
or switches to it when it is already running.

```sh
sesh list                    # running sessions, configs and frequent directories
sesh connect ~/src/myproject # create or switch to a session for that directory
sesh picker                  # built-in interactive picker
sesh connect "$(sesh list | fzf)"   # or pick with fzf
sesh last                    # back to the previous session
sesh clone https://github.com/joshmedeski/sesh   # clone and open as a session
```

A tmux binding that opens the picker in a popup:

```tmux
bind-key "K" display-popup -h 90% -w 50% -E "sesh picker -i"
```

tmux is pulled in as a dependency. sesh also drives herdr and Rex when it runs
inside them. zoxide, fzf, gum, git and a clipboard tool (wl-clipboard, xclip or
xsel) are optional.

Bash, zsh and fish completions and the `sesh(1)` man page are included.

Updates come through apt: sesh has no self-updater. `sesh --version` and the
picker may show a notice when a newer release is out; set
`SESH_NO_UPDATE_NOTIFIER=1` to hide it.

**[Read the documentation](https://github.com/joshmedeski/sesh#readme)**
