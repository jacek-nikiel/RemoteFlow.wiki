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

- **Resolution** (width/height in pixels),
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

## Certificates

The server certificate is remembered on the first connection (shared by the built-in client and FreeRDP). When it changes, the old and new SHA-256 fingerprints are shown – confirm the change with the administrator before accepting. Older servers (e.g. Windows Server 2012) are handled by automatically falling back to the system TLS stack (Schannel / OpenSSL).
