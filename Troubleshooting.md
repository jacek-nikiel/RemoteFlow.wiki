🇵🇱 [Wersja polska](Rozwiazywanie-problemow)

# Troubleshooting

Your problem is not here? Open an [issue](https://github.com/jacek-nikiel/RemoteFlow/issues) with the program version (next to the logo), the system and the exact error message. **Never paste passwords or private keys.**

## Installation and start-up

### Windows: "Windows protected your PC"
SmartScreen warns about programs without a paid code-signing certificate. Click **More info → Run anyway**. Download the program only from the [Releases](https://github.com/jacek-nikiel/RemoteFlow/releases/latest) page.

### Windows: the program does not start
Install [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (*Evergreen*).

### Linux: blank or flickering window, `DRM_IOCTL_MODE_CREATE_DUMB failed`, `Failed to create GBM buffer`
*Settings → Colour theme → Window rendering (Linux)* → **Compatible**. If you cannot open the settings, start once with:
```bash
REMOTEFLOW_SAFE_RENDERING=1 ./remoteflow
```

### Linux: AppImage – `libfuse.so.2: cannot open shared object file`
Install `libfuse2` (Ubuntu 22.04), `libfuse2t64` (Ubuntu 24.04+) or `fuse2` (Arch). Alternative: `./remoteflow_*.AppImage --appimage-extract-and-run`.

### Linux: missing libraries
`ldd ./remoteflow | grep "not found"` – package lists in [docs/LINUX.md](https://github.com/jacek-nikiel/RemoteFlow/blob/main/docs/LINUX.md).

### Linux: file picker does not open (key, certificate, folder)
Install `zenity` or `kdialog`.

### Linux: the password does not reach the clipboard
Install `wl-clipboard` (Wayland) or `xclip` (X11). The program passes the text to the helper through stdin, so the password is not visible in the process list.

## SSH

### SSH handshake error: Unable to exchange encryption keys
The server and RemoteFlow have no algorithm in common. The program reads the server's lists and the message names the category (key exchange, host key, cipher, MAC) with the algorithms on both sides. Fix it on the server – add an algorithm RemoteFlow supports to `/etc/ssh/sshd_config`, e.g.:
```
KexAlgorithms +curve25519-sha256,diffie-hellman-group14-sha256
```
and restart `sshd`. It mostly affects servers limited to post-quantum algorithms only (`mlkem768x25519-sha256`, `sntrup761x25519-sha512`) or very old network devices.

If the message lists no algorithms, the cause is different (e.g. the server closed the connection, an IPS/firewall).

### Private key – messages
| Message | What to do |
|---|---|
| *The private key is protected with a passphrase – enter the key passphrase* | Enter the passphrase in the connection, or leave it empty and type it when connecting |
| *Wrong private key passphrase* | Check the passphrase (letter case, keyboard layout) |
| *Wrong PuTTY key (.ppk) passphrase or a damaged file* | Check the key passphrase; or open the key in PuTTYgen and save it again |
| *Jump host "…": …* | The jump host itself could not connect or log in – connect to it directly to see why |
| *Cannot read the OpenSSH private key* | The pasted key is incomplete – copy all of it including the `-----BEGIN…` and `-----END…` lines |
| The server rejects the key | Check that the public key is in `~/.ssh/authorized_keys` on the server and that the user name is correct |

### Server key changed – connection aborted
This protects against server impersonation. If the change is intended (reinstall, new key), verify the new fingerprint with the administrator, remove the old entry in *Settings → Trusted hosts → Forget this server* and connect again.

### The SSH agent has no keys
Windows: start the *OpenSSH Authentication Agent* service and add the key (`ssh-add`), or run Pageant. Linux: check `ssh-add -l` and the `SSH_AUTH_SOCK` variable in the session you start the program from.

### Local port is in use (os error 10048 / 98)
The message says whether a tunnel in another RemoteFlow tab uses the port (close it or change the port) or another program does. Find it:
```bash
# Windows
netstat -ano | findstr :15432
# Linux
ss -ltnp | grep :15432
```
Closing a tab frees its ports immediately.

## RDP

### Login error (CredSSP / NLA)
The program shows the cause reported by the server. Most often:
- a domain account without a domain – enter it in *Windows domain*, as `DOMAIN\user` or `user@domain.local`,
- a local account – use `.\user`,
- the account has no Remote Desktop rights (the "Remote Desktop Users" group),
- the password expired or must be changed – change it with `mstsc` or on another computer.

### Timeout (15 s)
Check that the host and port 3389 are reachable. For comparison use the **FreeRDP** / **mstsc** button in the error window.

### The server certificate changed
Compare the SHA-256 fingerprint with the administrator and only then accept. Rejecting keeps the old certificate.

### Slow picture with video / scrolling (Linux)
Enable *Settings → RDP client (Linux) → FreeRDP in window* (needs `xfreerdp3`).

## Vault

### I forgot the Master Password
Recovery is not possible. If you remember an older password, restore a backup from the `backups` folder; otherwise use *Forgot the password? Reset the vault* on the login screen (deletes the data).

### Vault integrity error
The file was changed outside the program or damaged (e.g. an interrupted cloud sync). Restore the latest backup (*Settings → Vault backups*) or copy a file from the `backups` folder over `vault.json` (keep the damaged file).

## Updates
See [Updates → Problems](Updates#problems).
