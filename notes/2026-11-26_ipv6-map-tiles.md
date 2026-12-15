# 2026-11-26: Map tiles missing on the new machine. Cause: flaky IPv6 on the ISP

Follow-up to the "Open: map does not draw on this machine" section of
`2026-11-26_template-completion.md` (in PR `complete-template-setup`). That section is now resolved.

## Symptom
On a new Windows user account (and machine) the notebook ran, but the 3D page's ground map was
missing: the output said "map tiles unavailable (...); drawing plain ground". Binder showed the
map normally. The code had not changed.

## Cause
The ISP (Xfinity) connection has working IPv6 addresses, but IPv6 connections to
`server.arcgisonline.com` were reset about 70% of the time. IPv4 to the same server worked every
time.

| Test (10 tries each) | Result |
|---|---|
| Python, forced to IPv4 | 10 of 10 ok |
| Python, forced to IPv6 | 3 of 10 ok |
| curl, default (tries IPv6 first) | 4 of 10 ok |

Python tries a host's IPv6 address first. The connection opened, then was reset during the
handshake, so Python never fell back to IPv4. The map needs about 100 tiles and `_tile` in
`meteor_core.py` has no retry, so one failed tile abandoned the whole map.

Not the cause, and checked: Windows Firewall (cancelling the first-run prompt only created
inbound block rules for VS Code on the Public profile; there are no outbound blocks), the
User-Agent string, and a proxy (none set). The earlier idea that curl "always works" was wrong:
curl is also flaky on this network.

It was not established why the old machine worked. It may not have used IPv6, or the ISP's IPv6
may have been healthier then. Tom recalls earlier IPv6 trouble with Xfinity. To check the old
machine, read `DisabledComponents` under
`HKLM\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters` and run
`Get-NetAdapterBinding -ComponentID ms_tcpip6`.

## Fix applied (machine setting, no repo change)
Set Windows to prefer IPv4 over IPv6, from an administrator PowerShell, then reboot:

```powershell
reg add HKLM\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters /v DisabledComponents /t REG_DWORD /d 0x20 /f
```

Undo: `reg delete HKLM\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters /v DisabledComponents /f`,
then reboot. This keeps IPv6 enabled; only the preference order changes. The `dev` account is a
standard user, so the command was run with an administrator's credentials. It applies to the
whole machine.

Verified after the reboot: 20 of 20 plain Python downloads succeeded, and 40 of 40 new map tiles
downloaded in 6 s with retries turned off.

## Decisions and open items
- A retry loop in `_tile` (8 attempts, 0.5 s apart, `TILE_RETRIES` in `meteor_core.py`) was
  written on branch `tile-download-retry` and tested (37 of 40 tiles while IPv6 was failing). It
  was never committed and has been **dropped**: it is not needed once IPv4 is preferred, and Tom
  prefers no pull request for minor changes. Propose it later only if someone reports map
  failures on a flaky network.
- If the map goes missing again on a new machine or network, test IPv4 against IPv6 first
  (`socket.getaddrinfo` with `AF_INET` and `AF_INET6`) before suspecting the code.
- Confirmed by Tom: the notebook runs fine with the map after the IPv4-preference change.
