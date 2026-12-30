<!-- SPDX-License-Identifier: MIT -->

# sshcm

A terminal manager for the hosts in your SSH config. The config files stay the only source of
truth, so `ssh NAME`, `scp`, `git` and your editor see the same hosts.

```sh
blood build app.main -o ~/.local/bin/sshcm
sshcm            # everything
sshcm '#prod'    # start with a search
sshcm --dir DIR  # use DIR/config instead of ~/.ssh/config
```

## Folders

The folder `customers/acme` is the file `~/.ssh/config.d/customers/acme.conf`, up to three levels
deep. A new folder adds an `Include` line to the top of `~/.ssh/config`.
Files you already `Include` show up as folders too, and are edited where they are.

Press `f` to make empty folders. `customers/acme/prod` makes all three levels at once. Then press
`n` to add a host to the selected folder.

## Options

The host form has one row for every option in `ssh_config(5)`, in groups. Enter steps through the
values of options with fixed choices, such as `yes` and `no`, and lets you type the others; `t`
always types. Press `/` to find an option by its name or by what it does. Options that may repeat,
such as `IdentityFile`, get another empty row once you fill one.

`LocalForward` and `RemoteForward` are two rows each, the port and the target. To remove one, press
`x` on both. A `RemoteForward` without a target is a SOCKS proxy on the server.

## Keys

Press Enter on a host's `IdentityFile`. The list shows what your ssh-agent holds and the `.pub`
files in `~/.ssh`, and follows the agent while it is open. Choosing one also sets
`IdentitiesOnly yes`, so ssh offers only that key. If the private key exists only in the agent,
its public half is saved in `~/.ssh/agent-keys`, which is how ssh asks an agent for one exact key.
A host with its own `IdentityAgent` lists that agent's keys.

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
- `ssh -G` runs any `Match exec` command in your config, just as connecting does.

## Code

- `libs/sshconf`: parses and edits `ssh_config`, folders, search
- `libs/sshagent`: lists agent keys and public key files
- `app`: `state.blood`, `update.blood` (input and saving), `view.blood`, `main.blood`

`blood check && blood test`

## License

[MIT](LICENSE)
