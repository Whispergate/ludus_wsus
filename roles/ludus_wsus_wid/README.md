# ludus_wsus_wid

Installs WSUS on a Windows Server host with the WID (Windows Internal Database)
backend — the WSUS default. No SQL Server, no SSMS, no catalog sync.

Tasks:

- Install the `UpdateServices-*` feature set (WID)
- Reboot if the feature install requires it
- Create the content directory
- Run `wsusutil postinstall` against WID
- Start `WsusService`
- Open inbound TCP `ludus_wsus_port` (8530) only
- Wait until the WSUS HTTP endpoint answers

## Variables

| Variable | Default |
|---|---|
| `ludus_wsus_content_dir` | `C:\WSUS` |
| `ludus_wsus_port` | `8530` |
