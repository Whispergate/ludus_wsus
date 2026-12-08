# whispergate.ludus_wsus

Minimal WSUS roles for [Ludus](https://ludus.cloud) attack ranges. Two roles, no
SQL Server, no SSMS, no catalog sync — just the attackable surface: a WSUS
server on HTTP and a client pointed at it.

## Roles

| Role | Target | What it does |
|---|---|---|
| `whispergate.ludus_wsus.ludus_wsus_wid` | Windows Server member | Installs WSUS with the **WID** backend (the WSUS default), runs postinstall, opens TCP 8530 inbound, waits for the endpoint |
| `whispergate.ludus_wsus.ludus_wsus_client` | Windows client/member | Points the Windows Update client at the WSUS server over **HTTP** (`WUServer`/`UseWUServer` policy keys, hourly detection, notify-only installs), then triggers a check-in |

## Why WID

WSUS abuse attacks (PyWSUS/WSUSpect update injection, SharpWSUS/WSUSpendu
server abuse) work over the client HTTP channel and the WSUS admin API — they
never touch the database layer. WID is the default WSUS backend, so a lab built
this way has no SQL VM, no ISO download, no SSMS install, and one reboot.

## Install (Ludus)

```bash
ludus ansible collection add whispergate.ludus_wsus
```

## Example range config

```yaml
ludus:
  - vm_name: "{{ range_id }}-wsus1"
    hostname: "{{ range_id }}-WSUS1"
    template: win2022-server-x64-template
    vlan: 10
    ip_last_octet: 3
    ram_gb: 4
    cpus: 4
    windows:
      sysprep: false
    roles:
      - whispergate.ludus_wsus.ludus_wsus_wid

  - vm_name: "{{ range_id }}-win11"
    hostname: "{{ range_id }}-WIN11"
    template: win11-22h2-x64-enterprise-template
    vlan: 10
    ip_last_octet: 4
    ram_gb: 4
    cpus: 2
    windows:
      sysprep: false
    roles:
      - name: whispergate.ludus_wsus.ludus_wsus_client
        depends_on:
          - vm_name: "{{ range_id }}-wsus1"
            role: whispergate.ludus_wsus.ludus_wsus_wid
    role_vars:
      ludus_wsus_client_server: "http://10.{{ range_second_octet }}.10.3:8530"
```

Workgroup setup — no AD required. WSUS is not domain-dependent; clients
check in against a local policy. `sysprep: false` is safe here because each
template is used by exactly one VM (reuse a template across multiple VMs and
you must `sysprep: true` to avoid machine-SID collisions). The example uses
an IP with `{{ range_second_octet }}` so it works without DNS; if you do run
a domain with a DC, you can point `ludus_wsus_client_server` at an FQDN instead.

## Role variables

`ludus_wsus_wid`:

| Variable | Default |
|---|---|
| `ludus_wsus_content_dir` | `C:\WSUS` |
| `ludus_wsus_port` | `8530` |

`ludus_wsus_client`:

| Variable | Default |
|---|---|
| `ludus_wsus_client_server` | `http://WSUS1.wsus.lab:8530` |
| `ludus_wsus_client_status_server` | same as `ludus_wsus_client_server` |

## Requirements

- Windows Server 2016+ (WSUS role), Windows 10/11 or Server for the client role
- Ansible collections: `ansible.windows`, `community.windows` (bundled with Ludus)
