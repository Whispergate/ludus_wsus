# ludus_wsus_client

Points a Windows host's Update Agent at a WSUS server over plain HTTP — the
attackable condition for WSUS update-injection (PyWSUS/WSUSpect). Writes the
same `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` keys a GPO would
set, restarts `wuauserv`, and triggers an immediate detection cycle.

## Variables

| Variable | Default |
|---|---|
| `ludus_wsus_client_server` | `http://WSUS1.wsus.lab:8530` |
| `ludus_wsus_client_status_server` | same as `ludus_wsus_client_server` |
