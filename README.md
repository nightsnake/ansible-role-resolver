# Ansible role: resolver

Install and configure the system DNS resolver on **Debian/Ubuntu** and
**RHEL/Rocky/Alma/Fedora** hosts.

The role supports three modes of operation:

1. **`unbound`** (default) — install and run [Unbound](https://nlnetlabs.nl/projects/unbound/about/)
   as the default recursive resolver, point `/etc/resolv.conf` at `127.0.0.1`
   and disable every other local resolver (dnsmasq, systemd-resolved, avahi,
   resolvconf…).
2. **`systemd-resolved`** — install/enable `systemd-resolved`, point
   `/etc/resolv.conf` at `127.0.0.53` and disable the other local resolvers.
3. **`static`** — only write `/etc/resolv.conf` with the nameservers you
   provide; no local resolver is installed or run.

Based on the original
[`ansible-resolv`](https://github.com/nightsnake/ansible-resolv) and
[`ansible-role-unbound`](https://github.com/aruhier/ansible-role-unbound)
roles.

## Requirements

* Ansible-core **2.14+**.
* Root access — run the playbook with `become: true`.
* Only the builtin `ansible.builtin.*` modules are used, so no collections
  need to be installed.

## Role variables

### Mode selection

| Variable             | Default     | Description                                                          |
| -------------------- | ----------- | -------------------------------------------------------------------- |
| `resolver_mode`      | `unbound`   | One of `unbound`, `systemd-resolved` or `static`.                    |
| `resolv_nameservers` | `[]`        | Nameservers written to `/etc/resolv.conf` in `static` mode.          |
| `resolv_domain`      | `""`        | Optional `domain` line for `/etc/resolv.conf`.                       |
| `resolv_search`      | `[]`        | Optional `search` list for `/etc/resolv.conf`.                       |
| `resolv_sortlist`    | `[]`        | Optional `sortlist` entries for `/etc/resolv.conf`.                  |
| `resolv_options`     | `[]`        | Optional `options` entries for `/etc/resolv.conf`.                   |

### Unbound

| Variable                 | Default                | Description                                                |
| ------------------------ | ---------------------- | ---------------------------------------------------------- |
| `unbound_conf_path`      | `/etc/unbound/unbound.conf` | Path of the main Unbound config.                       |
| `unbound_enable_service` | `true`                 | Start and enable the Unbound service.                      |
| `unbound_service_name`   | `unbound`              | Name of the Unbound systemd unit.                          |
| `unbound_port`           | `53`                   | Listening port.                                            |
| `unbound_interfaces`     | `[127.0.0.1, ::1]`     | Interfaces/addresses to listen on.                         |
| `unbound_control_enable` | `no`                   | Enable remote control (`unbound-control`).                 |
| `unbound_do_ip4`         | `yes`                  | Enable IPv4.                                               |
| `unbound_do_ip6`         | `yes`                  | Enable IPv6.                                               |

The `unbound.conf.j2` template exposes dozens more options (`unbound_verbosity`,
`unbound_num_threads`, `unbound_forward_zones`, `unbound_local_zones`,
`unbound_access_control`, `unbound_trust_anchors`, …) — see
[`defaults/main.yml`](defaults/main.yml) for the full list. Any option that is
`{% if ... is defined %}`-guarded in the template can simply be set as a role
variable.

### AppArmor / SELinux hardening (opt-in)

| Variable                     | Default | Description                                            |
| ---------------------------- | ------- | ------------------------------------------------------ |
| `unbound_apparmor_enabled`   | `false` | Apply AppArmor hardening on Debian-based systems.      |
| `unbound_selinux_enabled`    | `false` | Apply SELinux hardening on RHEL-based systems.         |

When `unbound_apparmor_enabled` is `true` the role installs the AppArmor
toolchain (`apparmor`, `apparmor-utils`, `apparmor-profiles`) on Debian if it is
missing, grants the unbound profile the permissions it needs (log file, DoT key
and certificate) and reloads the profile.

When `unbound_selinux_enabled` is `true` the role installs the SELinux
management tools (`policycoreutils`, `policycoreutils-python-utils`,
`python3-libselinux`, `libselinux-utils`, `setroubleshoot-server`) on RHEL if
they are missing, enables the `unbound_read_dnssec_key` boolean, labels the DoT
port and restores file contexts.

### Other

| Variable                  | Default                            | Description                                  |
| ------------------------- | ---------------------------------- | -------------------------------------------- |
| `unbound_logfile`         | *unset*                            | Optional path to write Unbound queries to.   |
| `unbound_root_hints`      | *unset*                            | Optional root-hints file name (downloads `named.root`). |
| `unbound_tls_cert_bundle` | *(per-OS)*                         | CA bundle used for TLS (DoT). Defaults to `/etc/ssl/certs/ca-certificates.crt` on Debian/Ubuntu and `/etc/pki/tls/certs/ca-bundle.crt` on RHEL/Rocky/AlmaLinux. |
| `resolver_conflicting_services` | `[dnsmasq, avahi-daemon]`     | Services stopped/disabled in every mode.     |
| `resolver_conflicting_packages` | `[dnsmasq, avahi-daemon, openresolv, resolvconf]` | Packages removed in every mode. |

#### TLS cert bundle handling

Unbound loads `tls-cert-bundle` eagerly at startup and **fails hard** if the
referenced file does not exist (`could not setup connect dot sslctx`), and
`unbound-checkconf` does not catch this. The role therefore:

* provides a correct per-OS default for `unbound_tls_cert_bundle`;
* checks that the file actually exists before rendering the config;
* if the configured path is missing, prints a warning and **omits the
  `tls-cert-bundle` directive** so the running resolver keeps working (Unbound
  falls back to its built-in CA bundle) instead of crashing.

This means a wrong path — for example the Debian
`/etc/ssl/certs/ca-certificates.crt` on a RHEL/Rocky/AlmaLinux host — no longer
breaks the resolver. Set `unbound_tls_cert_bundle` explicitly only if you use a
custom CA bundle.

## Example playbooks

### 1. Unbound as the default resolver (disable all the others)

```yaml
- name: Run Unbound as the default resolver
  hosts: resolvers
  become: true
  roles:
    - role: resolver
      vars:
        resolver_mode: unbound
```

### 2. Use systemd-resolved instead

```yaml
- name: Use systemd-resolved
  hosts: resolvers
  become: true
  roles:
    - role: resolver
      vars:
        resolver_mode: systemd-resolved
```

### 3. Just write a static resolv.conf (no local resolver)

```yaml
- name: Static resolv.conf
  hosts: resolvers
  become: true
  roles:
    - role: resolver
      vars:
        resolver_mode: static
        resolv_nameservers:
          - 1.1.1.1
          - 8.8.8.8
        resolv_search:
          - example.com
```

### With AppArmor / SELinux hardening

```yaml
- name: Unbound with AppArmor hardening (Debian)
  hosts: resolvers
  become: true
  roles:
    - role: resolver
      vars:
        resolver_mode: unbound
        unbound_apparmor_enabled: true
```

```yaml
- name: Unbound with SELinux hardening (RHEL)
  hosts: resolvers
  become: true
  roles:
    - role: resolver
      vars:
        resolver_mode: unbound
        unbound_selinux_enabled: true
```

### DNS-over-TLS (DoT) server

```yaml
- name: Unbound with a DoT listener
  hosts: resolvers
  become: true
  roles:
    - role: resolver
      vars:
        resolver_mode: unbound
        unbound_dot_server: true
        unbound_dot_tls_cert: /etc/unbound/tls/fullchain.pem
        unbound_dot_tls_key: /etc/unbound/tls/privkey.pem
```

### Forwarding to an upstream resolver

```yaml
- name: Unbound forwarding to an upstream
  hosts: resolvers
  become: true
  roles:
    - role: resolver
      vars:
        resolver_mode: unbound
        unbound_forward_zones:
          - name: "."
            forward-addr:
              - 1.1.1.1
              - 1.0.0.1
```

## Behaviour notes

* The role **removes** `dnsmasq`, `avahi-daemon`, `openresolv` and `resolvconf`
  and **stops/disable** `systemd-resolved` (except in `systemd-resolved` mode).
* `/etc/resolv.conf` is rewritten as a regular file; if it is a symlink managed
  by systemd-resolved or NetworkManager it is removed first.
* NetworkManager is configured with `dns=none` (or `dns=systemd-resolved` in
  `systemd-resolved` mode) so DHCP/NM can no longer overwrite `/etc/resolv.conf`,
  and the dhclient `resolvconf` hook is removed.
* AppArmor/SELinux hardening is **off by default** and is only applied when the
  corresponding flag is enabled and the OS family matches.

### Configuration verification

Every Unbound config change is validated with `unbound-checkconf` before it can
affect the running resolver:

* `unbound.conf` is validated **before it is written** (`validate:` on the
  template task), so a syntax error in the main file never lands on disk.
* After all configuration is rendered (including the `conf.d` snippets), a final
  `unbound-checkconf` validates the complete configuration.
* The restart/reload handler is only flushed **after** that final validation
  succeeds.

If the configuration is invalid, the play fails with the `unbound-checkconf`
error and the **running resolver is left untouched** — it is neither restarted
nor reloaded with a broken configuration.

## Testing (molecule)

Three [molecule](https://ansible.readthedocs.io/projects/molecule/) scenarios are
provided, each running the role against Debian 12 and Rocky Linux 9 containers:

```bash
# Unbound as the default resolver
molecule test -s default

# systemd-resolved
molecule test -s systemd-resolved

# Static resolv.conf
molecule test -s static
```

The scenarios use the Docker driver (systemd-in-container) and the
`geerlingguy/docker-*-ansible` images, so Docker must be installed.

## License

MIT.

## Author

Aleksey Uchakin a.k.a. Night_Snake ([nixman.info](https://nixman.info)).
