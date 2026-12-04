# Ansible role: tailscale

[![prek](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/j178/prek/master/docs/assets/badge-v0.json)](https://github.com/j178/prek)
[![CI](https://github.com/Xenion1987/ansible-role-tailscale/actions/workflows/ci.yml/badge.svg)](https://github.com/Xenion1987/ansible-role-tailscale/actions/workflows/ci.yml)
[![Molecule](https://img.shields.io/badge/tested%20with-Molecule-blue.svg)](https://github.com/ansible-community/molecule)
[![License](https://img.shields.io/github/license/Xenion1987/ansible-role-tailscale)](https://github.com/Xenion1987/ansible-role-tailscale/blob/main/LICENSE)

> [!IMPORTANT]
> **`README.md` is generated - do not edit it.** Edit `HEADER.md` and the
> `@var` annotations in `defaults/main.yml`, then run `uv run ansible-doctor`
> (or just commit - a prek hook does it).

Installs Tailscale from the official package repository and logs the node in
to a tailnet - Tailscale's own control plane or a self-hosted
[Headscale](https://headscale.net/).

What the role does:

1. Adds the official Tailscale repository (apt on Debian/Ubuntu, dnf on EL 9)
   and installs `tailscale`. Hosts set up by hand with the official
   instructions converge without a duplicate repository entry.
2. Sets `PORT` and `FLAGS` in `/etc/default/tailscaled` and keeps `tailscaled`
   enabled and running.
3. Optionally opens the tailscaled UDP port and rules for traffic coming in over
   `tailscale0` in ufw.
4. Logs the node in with a pre-auth key on the first run (`tailscale up`). On
   later runs it compares the node's preferences with the inventory and only
   calls `tailscale set` when something differs - the pre-auth key is no longer
   needed then.

---

## Example: Headscale with tagged pre-auth keys

Create one single-use key per node on the Headscale server; the tags come from
the key, so `tailscale_advertise_tags` stays empty:

```sh
headscale preauthkeys create --tags tag:backup-src --expiration 1h
```

Inventory (`host_vars/<host>/vault.yml` holds `vault_tailscale_authkey`):

```yaml
# group_vars/tailnet.yml
tailscale_login_server: "https://headscale.example.com"
tailscale_authkey: "{{ vault_tailscale_authkey | default('') }}"
tailscale_accept_dns: false     # keep the server's resolver untouched
tailscale_accept_routes: false
tailscale_ssh: false

# group_vars/backup_sources.yml - reachable from the backup target only
tailscale_ufw_allow_port: true  # lets the NATed backup target connect directly
tailscale_ufw_rules:
  - port: 7722
    proto: tcp
    from: 100.64.0.10           # tailnet IP of the backup target
    comment: "borg pull"
```

Playbook:

```yaml
- name: Tailnet
  hosts: tailnet
  become: true
  roles:
    - role: xenion1987.tailscale
```

The pre-auth key is only used while a node is not logged in. Once every node is
in, the vault entries can be removed; to move a node to other tags or another
login server, run once with a fresh key and `-e tailscale_force_reauth=true`.

---

## Development

```sh
uv sync --group dev
prek install
uv run yamllint . && uv run ansible-lint
uv run molecule test                          # default: Debian 13
MOLECULE_DISTRO=ubuntu2404 uv run molecule test
```

The Molecule scenario installs and starts tailscaled with
`--tun=userspace-networking` but does not log in - there is no tailnet and no
pre-auth key in CI.

---
