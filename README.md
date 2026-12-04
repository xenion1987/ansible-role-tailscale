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

Install Tailscale and log the node in to a tailnet (Tailscale or Headscale)

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [tailscale_accept_dns](#tailscale_accept_dns)
  - [tailscale_accept_routes](#tailscale_accept_routes)
  - [tailscale_advertise_exit_node](#tailscale_advertise_exit_node)
  - [tailscale_advertise_routes](#tailscale_advertise_routes)
  - [tailscale_advertise_tags](#tailscale_advertise_tags)
  - [tailscale_authkey](#tailscale_authkey)
  - [tailscale_daemon_flags](#tailscale_daemon_flags)
  - [tailscale_force_reauth](#tailscale_force_reauth)
  - [tailscale_hostname](#tailscale_hostname)
  - [tailscale_login_server](#tailscale_login_server)
  - [tailscale_package_state](#tailscale_package_state)
  - [tailscale_port](#tailscale_port)
  - [tailscale_release_track](#tailscale_release_track)
  - [tailscale_shields_up](#tailscale_shields_up)
  - [tailscale_ssh](#tailscale_ssh)
  - [tailscale_ufw_allow_port](#tailscale_ufw_allow_port)
  - [tailscale_ufw_rules](#tailscale_ufw_rules)
  - [tailscale_up](#tailscale_up)
  - [tailscale_up_extra_args](#tailscale_up_extra_args)
  - [tailscale_up_timeout](#tailscale_up_timeout)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.19`

## Default Variables

### tailscale_accept_dns

Let Tailscale manage the node's DNS settings (MagicDNS). Set to `false` on
servers whose resolver must stay untouched, such as mail servers.

**_Required:_** false<br />
**_Type:_** bool<br />

#### Default value

```YAML
tailscale_accept_dns: true
```

### tailscale_accept_routes

Accept subnet routes advertised by other nodes.

**_Required:_** false<br />
**_Type:_** bool<br />

#### Default value

```YAML
tailscale_accept_routes: false
```

### tailscale_advertise_exit_node

Offer this node as an exit node.

**_Required:_** false<br />
**_Type:_** bool<br />

#### Default value

```YAML
tailscale_advertise_exit_node: false
```

### tailscale_advertise_routes

Subnet routes this node offers to the tailnet.

**_Required:_** false<br />
**_Type:_** list<br />

#### Default value

```YAML
tailscale_advertise_routes: []
```

#### Example usage

```YAML
tailscale_advertise_routes:
  - 192.168.10.0/24
```

### tailscale_advertise_tags

Tags to request at login (`--advertise-tags`). Leave empty when the tags come
from a tagged Headscale pre-auth key. Changing tags on a node that is already
logged in needs a new login (see `tailscale_force_reauth`).

**_Required:_** false<br />
**_Type:_** list<br />

#### Default value

```YAML
tailscale_advertise_tags: []
```

#### Example usage

```YAML
tailscale_advertise_tags:
  - tag:server
```

### tailscale_authkey

Pre-auth key used for the first login. Only needed while the node is not yet
logged in; afterwards it is ignored. Keep it in Ansible Vault. With Headscale
create it with `headscale preauthkeys create --tags tag:<name>`, so the tags
come from the key.

**_Required:_** false<br />
**_Type:_** str<br />

#### Default value

```YAML
tailscale_authkey: ''
```

#### Example usage

```YAML
tailscale_authkey: "{{ vault_tailscale_authkey }}"
```

### tailscale_daemon_flags

Extra flags for tailscaled (`FLAGS=` in `/etc/default/tailscaled`), for
example `--tun=userspace-networking` in containers without `/dev/net/tun`.

**_Required:_** false<br />
**_Type:_** str<br />

#### Default value

```YAML
tailscale_daemon_flags: ''
```

#### Example usage

```YAML
tailscale_daemon_flags: "--tun=userspace-networking"
```

### tailscale_force_reauth

Log in again even if the node is already logged in, for example to change
tags or move to another login server. Needs a fresh `tailscale_authkey`.
Use it as a one-off extra var, not in the inventory.

**_Required:_** false<br />
**_Type:_** bool<br />

#### Default value

```YAML
tailscale_force_reauth: false
```

### tailscale_hostname

Node name in the tailnet.

**_Required:_** false<br />
**_Type:_** str<br />

#### Default value

```YAML
tailscale_hostname: '{{ inventory_hostname_short }}'
```

### tailscale_login_server

Coordination server URL. Leave empty for Tailscale's own control plane; set it
to the Headscale URL when using Headscale.

**_Required:_** false<br />
**_Type:_** str<br />

#### Default value

```YAML
tailscale_login_server: ''
```

#### Example usage

```YAML
tailscale_login_server: "https://headscale.example.com"
```

### tailscale_package_state

State of the `tailscale` package. `present` installs it once, `latest` keeps
it updated on every run.

**_Required:_** false<br />
**_Type:_** str<br />

#### Default value

```YAML
tailscale_package_state: present
```

### tailscale_port

UDP port tailscaled listens on (`PORT=` in `/etc/default/tailscaled`). A fixed
port that is open in the firewall lets peers behind NAT connect directly
instead of through a DERP relay.

**_Required:_** false<br />
**_Type:_** int<br />

#### Default value

```YAML
tailscale_port: 41641
```

### tailscale_release_track

Package track of the official Tailscale repository (`stable` or `unstable`).

**_Required:_** false<br />
**_Type:_** str<br />

#### Default value

```YAML
tailscale_release_track: stable
```

### tailscale_shields_up

Block all incoming connections from the tailnet.

**_Required:_** false<br />
**_Type:_** bool<br />

#### Default value

```YAML
tailscale_shields_up: false
```

### tailscale_ssh

Enable Tailscale SSH on this node.

**_Required:_** false<br />
**_Type:_** bool<br />

#### Default value

```YAML
tailscale_ssh: false
```

### tailscale_ufw_allow_port

Open `tailscale_port`/udp in ufw. Only applied on hosts where ufw is installed.
Needs the `community.general` collection.

**_Required:_** false<br />
**_Type:_** bool<br />

#### Default value

```YAML
tailscale_ufw_allow_port: false
```

### tailscale_ufw_rules

Additional ufw rules for traffic coming in over `tailscale0`. Each item takes
`port`, optional `proto` (default `tcp`), optional `from` (default `any`) and
optional `comment`. Applied only on hosts where ufw is installed.

**_Required:_** false<br />
**_Type:_** list<br />

#### Default value

```YAML
tailscale_ufw_rules: []
```

#### Example usage

```YAML
tailscale_ufw_rules:
  - port: 22
    proto: tcp
    from: 1.2.3.4
    comment: "SSH from <SOURCE>"
```

### tailscale_up

Log the node in to the tailnet. Set to `false` to only install and start
tailscaled.

**_Required:_** false<br />
**_Type:_** bool<br />

#### Default value

```YAML
tailscale_up: true
```

### tailscale_up_extra_args

Additional arguments for the first `tailscale up`, for flags the role does not
model.

**_Required:_** false<br />
**_Type:_** list<br />

#### Default value

```YAML
tailscale_up_extra_args: []
```

#### Example usage

```YAML
tailscale_up_extra_args:
  - "--netfilter-mode=nodivert"
```

### tailscale_up_timeout

How long `tailscale up` waits for the login to finish before it fails.

**_Required:_** false<br />
**_Type:_** str<br />

#### Default value

```YAML
tailscale_up_timeout: 60s
```

## Dependencies

None.

## License

MIT

## Author

xenion1987
