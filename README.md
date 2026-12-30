<!-- SPDX-License-Identifier: MIT -->

# sshcm

A terminal manager for the hosts in your SSH config. The config files stay the only source of
truth, so `ssh NAME`, `scp`, `git` and your editor see the same hosts.

![build](https://github.com/Dexus/ssh-config-manager/actions/workflows/build.yml/badge.svg)

## Install

Download the archive for your system from the
[releases](https://github.com/Dexus/ssh-config-manager/releases), check it against
`SHA256SUMS.txt`, and put `sshcm` somewhere in your `PATH`:

```sh
tar xzf sshcm-*.tar.gz
install -m 755 sshcm-*/sshcm ~/.local/bin/sshcm
```

| Archive | Runs on |
|---|---|
| `macos-arm64` | macOS 15 or newer, Apple silicon |
| `linux-x86_64`, `linux-arm64` | glibc 2.34 or newer: Debian 12, Ubuntu 22.04, RHEL 9 |

The macOS program isn't notarized by Apple. If macOS blocks a copy you downloaded with a browser,
allow it with `xattr -d com.apple.quarantine ~/.local/bin/sshcm`.

To build it yourself, install [Blood](https://github.com/anomalyco/blood) and run
`blood build app.main --release -o ~/.local/bin/sshcm`.

## Use

```sh
sshcm            # everything
sshcm '#prod'    # start with a search
sshcm --dir DIR  # use DIR/config instead of ~/.ssh/config
```

Press `?` for all keys. The host you used last comes first. Space marks hosts; `m`, `#` and `d`
then move, tag or delete all of them. `s` opens sftp.

## Folders

The folder `customers/acme` is the file `~/.ssh/config.d/customers/acme.conf`, up to three levels
deep. A new folder adds an `Include` line to the top of `~/.ssh/config`.
Files you already `Include` show up as folders too, and are edited where they are.

Press `f` to make empty folders. `customers/acme/prod` makes all three levels at once. Then press
`n` to add a host to the selected folder.

With the folder list active (Tab), these keys act on the folder:

- `e` edits settings that all its hosts share, such as the user, key or jump host. They are one
  `Match originalhost` section in the folder's file, and what a host sets itself wins. They don't
  reach into the folders below. If a shared jump host is in the folder itself, sshcm gives it a
  `ProxyJump none` so that it doesn't jump through itself.
  sshcm keeps the list of hosts in that section. After you add a host by hand, it tells you to save
  the settings again.
- `m` renames it, or moves it with a name like `other/acme`. The folders in it come along.
- `d` deletes it with its hosts, after asking.

## Options

The host form has one row for every option in `ssh_config(5)`, in groups. Enter steps through the
values of options with fixed choices, such as `yes` and `no`, and lets you type the others; `t`
always types. Press `/` to find an option by its name or by what it does. Options that may repeat,
such as `IdentityFile`, get another empty row once you fill one.

`LocalForward` and `RemoteForward` are two rows each, the port and the target. To remove one, press
`x` on both. A `RemoteForward` without a target is a SOCKS proxy on the server.

Options you leave out show the value ssh uses and where it comes from, such as `22  (default)` or
`root  (from Host *)`. If a value of yours has no effect because an earlier one wins, the form and
the message after saving say so.

## Tunnels

`t` starts all forwards of a host in the background, without a shell, and stops them again. Running
tunnels have a `●` and their own row in the folder list. They keep running when you quit sshcm.

## Keys

Press Enter on a host's `IdentityFile`. The list shows what your ssh-agent holds and the `.pub`
files in `~/.ssh`, and follows the agent while it is open. Choosing one also sets
`IdentitiesOnly yes`, so ssh offers only that key. If the private key exists only in the agent,
its public half is saved in `~/.ssh/agent-keys`, which is how ssh asks an agent for one exact key.
A host with its own `IdentityAgent` lists that agent's keys.

`p` puts the host's public key on the server with `ssh-copy-id`. `x` forgets the server's stored
host key, which you need after a reinstall. Both ask first.

## Jump hosts

Press Enter on `ProxyJump`, then Space on each host in the order you go through them. Type
`user@host:port` and press Space for one that isn't in your config.

## Search

Press `/`. Every word must match.

| Search | Finds |
|---|---|
| `web` | part of an alias, address, user, tag, note or folder |
| `#prod` | a tag starting with `prod` |
| `folder:work` | hosts in that folder |
| `jump:bastion` | hosts reached through `bastion` |
| `forward:yes` | hosts that forward the agent, X11 or a port |
| `agent:yes`, `key:work`, `host:10.0` | `ForwardAgent`, `IdentityFile`, address or alias |
| `user:root`, `port:2222`, ... | any ssh option by name; `user:` alone finds hosts that set it |

## Safety

- Only the lines you change are rewritten. Tags and notes are comments inside the host's block.
- Each save is checked with `ssh -G`. If ssh refuses it, the old files come back.
- If a file changed on disk in the meantime, nothing is written.
- The version before the last save stays beside each file as `.NAME.sshcm-bak`, and
  `.config.sshcm-orig` is your main config from before the first save. The leading dot keeps
  `Include config.d/*` from reading them.
- New hosts go before the first `Host *` or `Match`, because ssh uses the first value it finds.
- Files in `config.d` that nothing includes, or only under a `Match`, stay that way.
- `~/.ssh/.sshcm` holds the list of hosts used last and the sockets of running tunnels.
- `ssh -G` runs any `Match exec` command in your config, just as connecting does. sshcm calls it when you
  open a host and when you save.

## Code

- `libs/sshconf`: parses and edits `ssh_config`, folders, search
- `libs/sshagent`: lists agent keys and public key files
- `app`: `state.blood`, `update.blood` (input and saving), `actions.blood` (hosts and folders),
  `ssh.blood` (what ssh knows, tunnels, keys), `view.blood`, `main.blood`

`blood check && blood test`

To release, set `VERSION` in `app/main.blood`, commit, and push a tag such as `v0.1.0`. GitHub
Actions tests and builds every system and publishes the archives.

## License

[MIT](LICENSE)
