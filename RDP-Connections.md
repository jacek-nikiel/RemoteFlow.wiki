🇵🇱 [Wersja polska](Polaczenia-RDP)

# RDP connections

## RDP clients

| Client | System | When |
|---|---|---|
| **Built-in** (IronRDP, WebAssembly) | Windows, Linux | Default. Session in a tab, resolution follows the window. |
| **FreeRDP in the app window** | Linux | *Settings → RDP client (Linux)*. The native client (multi-threaded, H.264) draws the session in the tab – faster with video and scrolling. Needs `xfreerdp3` and X11 (on Wayland the program then runs via XWayland). Takes effect after a restart. |
| **External window** | Windows: `mstsc`, Linux: FreeRDP | Button in the session; FreeRDP with `/gfx` and `/network:auto`. An `.rdp` file for mstsc can also be saved (**Save .rdp…**, where you choose). |

## Login and domain

In the *Authentication & keys* tab:
- domain account: `user` + the **Windows domain** field, or `DOMAIN\user`, or UPN `user@domain.local`,
- server's local account: `.\account`.

The same works in the built-in client, FreeRDP and mstsc. On a login error the program shows the specific cause (wrong password, account locked/disabled, expired password, no Remote Desktop rights, etc.).

## Connection RDP settings

- **Resolution** – **Fit to window (Auto)**: the desktop has the size of the tab (on high-density screens at the full screen resolution); **Fixed resolution**: the desktop has the given width × height and the picture is scaled to the window (built-in client, FreeRDP inside the app window, mstsc). Another resolution can be chosen during the session in the session bar,
- **Play sound from the remote desktop**,
- **Clipboard synchronisation** – switching it off applies to all clients (built-in, FreeRDP, mstsc),
- **File exchange folder** (*General* tab) – local folder for files exchanged with the session; empty = default folder.

## Clipboard and files

- Text in both directions.
- **Windows:** files copied in the session can be pasted in Explorer (and the other way round).
- **Linux:** files are exchanged through the exchange folder (in a FreeRDP session visible as the drive `\\tsclient\RemoteFlow`). The **Files & clipboard** panel uploads files/folders to Windows, downloads files copied in Windows and opens the exchange folder.
- Files copied on the computer go to the session's clipboard (built-in client) only after it connects, in the background – they do not delay the connection. For larger files the toolbar shows progress.
- **Local drives and the home folder are never shared with the server.**

## In-session tools

- **Key sequences:** Ctrl+Alt+Del, Ctrl+Shift+Esc, Win, Win+R, Win+L, Alt+Tab, Alt+F4 and more; "Type text" sends text as keystrokes (when the clipboard does not work, e.g. on the login screen).
- **Copy session password** to the local and remote clipboard.
- **Full screen**; with a fixed resolution also **Fit** (the whole desktop scaled to the window, up or down) or **100% (1:1)** (one remote pixel per screen pixel, scroll bars when it is larger). In the *Auto* mode the desktop always has the size of the window, so the switch is hidden.

**Display scaling (4K, 150–200%):** in the *Fit to window (Auto)* resolution mode the remote desktop gets the full screen resolution and the server gets your scaling factor – text has the usual size but is sharp, as in the Microsoft client. On a weak connection choose a fixed, lower resolution from the list. Fixed resolutions from the list are not affected. Older servers without Display Control (before Windows 8.1 / Server 2012 R2) get the full resolution, but no scaling – text is then smaller.
- **Performance statistics** – data rate, screen updates, drawing time, load.

## Through a jump host (SSH)

*Jump host* in the *General* tab works for RDP too: the remote desktop goes through a saved SSH connection (a bastion) – e.g. a Windows server reachable only from inside the network.

- The embedded client connects through the bastion's SSH channel directly (no local port is opened).
- FreeRDP and mstsc connect to a local port on 127.0.0.1 that leads through the bastion; it is closed when the session ends.
- The server certificate is still checked for the real server address. The bastion must allow TCP forwarding (`AllowTcpForwarding yes`).

## Through an RD Gateway (Remote Desktop Gateway)

For servers reachable only through a Remote Desktop Gateway: **Edit connection → RDP settings → Connect through an RD Gateway**.

- **Gateway address** – a host name or IP address, optionally with a port (default 443), e.g. `gateway.example.com` or `gateway.example.com:8443`. The destination server stays on the **General** tab.
- **Same credentials as for the RDP server** or **separate gateway credentials** (user, optional domain, password – stored encrypted in the vault).
- The session opens in the system client, because the built-in client does not support RD Gateways:
  - **Windows:** `mstsc` – it asks for the gateway credentials itself (with "same credentials" you enter them once),
  - **Linux:** FreeRDP 2 or 3 in its own window or inside the app window (Settings → RDP client); the passwords go to FreeRDP through a pipe, not on the command line.
- Unticking the option goes back to a direct connection (the gateway settings are kept).
- An SSH jump host is not used together with a gateway. The gateway and server certificates are then checked by the system client (FreeRDP remembers them on the first connection).

## Certificates

The server certificate is remembered on the first connection (shared by the built-in client and FreeRDP). When it changes, the old and new SHA-256 fingerprints are shown – confirm the change with the administrator before accepting. Older servers (e.g. Windows Server 2012) are handled by automatically falling back to the system TLS stack (Schannel / OpenSSL).
