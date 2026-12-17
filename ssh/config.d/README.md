# SSH config fragments

`~/.ssh/config` includes this directory via:

```sshconfig
Include config.d/*.conf
```

Files are read in **lexicographic order**, and OpenSSH uses the **first value
obtained** for each option. Keep that in mind when splitting files:

- broad rules first (`10-…`, `20-…`)
- host-specific overrides later (`private_…`, `90-…`)

The global defaults (keys, ciphers, keepalive, control master, `Host *`) live in
[`../config`](../config). Fragments here should only contain what is genuinely
host- or network-specific.

## Private organization files

Files named `private_<org>.conf` are git-ignored by the `**/private_*` rule and
are the right place for customer hostnames, users, jump hosts and per-host
identity files. Keep them mode `0600`:

```sh
chmod 600 ~/.ssh/config.d/private_*.conf
```

## Recommended host pattern

```sshconfig
### ACME ###

Host acme-bastion
  HostName bastion.tail1234.ts.net
  User ubuntu

Host acme-db
  HostName 10.10.0.5
  User postgres
  ProxyJump acme-bastion
  IdentityFile ~/.ssh/id_ed25519_acme
```

Guidelines:

- **Do not disable host key verification.** `../config` already applies
  `StrictHostKeyChecking accept-new` to localhost, RFC1918 (`10.*`,
  `172.16.*`–`172.31.*`, `192.168.*`), CGNAT/Tailscale (`100.*`) and
  `*.ts.net`, while keeping keys in `known_hosts`. `Match host` only supports
  `*` and `?` wildcards (no `[]` ranges), which is why each `172.x` is listed
  explicitly. Connections to public hosts keep the global `ask` policy.
- **Password and keyboard-interactive auth are disabled globally.** Only
  public-key auth is allowed. If a host cannot use keys, opt in inside that
  host block and keep `publickey` first:

  ```sshconfig
  Host legacy-host
    KbdInteractiveAuthentication yes
    PasswordAuthentication yes
    PreferredAuthentications publickey,keyboard-interactive,password
  ```
- Never use `StrictHostKeyChecking no` together with
  `UserKnownHostsFile /dev/null`; it disables MITM protection completely.
- Set `IdentityFile` per host when the key is not one of the global YubiKey /
  ML-DSA keys. `IdentitiesOnly yes` is global, so unlisted keys are never
  offered.
- Use `ProxyJump` for bastion access instead of repeating `-J` flags.
- Use one file per organization, with aliases prefixed by the organization
  (`acme-*`). Broad alias blocks may set `StrictHostKeyChecking accept-new` for
  public-IP fleets that are not covered by the global `Match` blocks.
- Keep private keys and private fragments out of git; only this README and
  intentionally shared fragments belong in the repository.

## Multiple GitHub accounts

GitHub does not allow the same SSH key to be registered on two accounts. Use
one `Host` alias per account, each offering only its own keys:

- `github.com` → personal account, RSA + Ed25519 YubiKey keys
- `ghwl` → secondary account, local file-based Ed25519 key (`~/.ssh/id_ghwl`)

`ghwl` sets `HostName github.com`, so its `IdentityFile` is selected
with `Match originalhost ghwl` rather than a `Host` block on the
resolved name. Otherwise resolving the alias to `github.com` can re-match the
personal block and offer the wrong account's keys.

Order `IdentityFile` entries so an always-attached token is tried first if
another token is toggled by a monitor or KVM switch; keep the switched token as
a fallback.

For repositories belonging to the secondary account, rewrite the GitHub SSH
URL via a directory-scoped `includeIf` private config:

```gitconfig
[url "git@ghwl:"]
    insteadOf = git@github.com:
```

Verify each account with `ssh -T git@github.com` and `ssh -T git@ghwl`.
Also note that `gpg-agent` automatically exposes auth subkeys from all
inserted OpenPGP cards (ordered by card serial); `~/.gnupg/sshcontrol` is
deprecated in favor of per-key `Use-for-ssh` attributes. Do not leave two
cards inserted if they hold the same authentication subkey, or `ssh-add -l`
will list duplicates and gpg-agent may address the lower-serial card.

## Keys and agent

`../config` sets `IdentitiesOnly yes`, so only the `IdentityFile` entries listed
there (or in a host block) are offered. Hardware keys held by `gpg-agent` are
referenced through their exported public half (for example
`~/.ssh/id_yubikey_ecc.pub`); the matching private material never touches disk.

`SSH_AUTH_SOCK` can legitimately differ per session: terminal shells use
`gpg-agent` (OMZ `gpg-agent` plugin), while the systemd/GNOME session may expose
`gcr/ssh` because `gcr-ssh-agent.socket` sets `SSH_AUTH_SOCK` when activated.
`../config` therefore pins `IdentityAgent` to `~/.gnupg/S.gpg-agent.ssh` when it
exists (guarded by `Match exec`, so macOS and agent-less sessions keep the
default `SSH_AUTH_SOCK`). On Linux that stable path is maintained by
`gpg-agent-ssh-link.service` in `systemd/user/`. Enable it once per machine:

```sh
systemctl --user enable --now gpg-agent-ssh-link.service
```

Each agent serves the keys registered with it, so check what is actually
available in the current session with:

```sh
ssh-add -L   # keys visible to the current agent
ssh -G host  # effective config, including identityfile / identityagent
```

Key hygiene rules:

- Keep private keys and fragments at `0600`, and never commit them.
- Give every key a purpose in its name (`id_ed25519_<service>`), and add a
  per-host `IdentityFile` or archive it when the purpose disappears.
- Add a passphrase to any on-disk key with `ssh-keygen -p -f <key>`; unused
  plaintext keys are the easiest thing to steal.
- `known_hosts.old` is a rewrite backup created by `ssh-keygen -R`; it can be
  deleted once the removal looks correct.

## Housekeeping

`ControlMaster` keeps a socket per connection under `~/.ssh/sockets` (`%C`
name). `%C` hashes the resolved hostname, user, port and jump host, so aliases
that resolve to the same address (such as two GitHub accounts) would otherwise
share a master; the GitHub `Host` blocks append the alias to keep their
sessions separate. Sessions that crash can leave a dead socket behind; remove
the stale ones with:

```sh
ssh-mux-clean
```

The helper lives in `bin/ssh-mux-clean` and is linked by `meta/configs/userbin.yaml`.
