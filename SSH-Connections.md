🇵🇱 [Wersja polska](Polaczenia-SSH)

# SSH connections

## Login methods

<img src="https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/connection-ssh-en.png" alt="Connection editor – key login" width="560">

Connection editor → **Authentication & keys** → **SSH login method**:

| Method | What you provide |
|---|---|
| **Password** | Password saved in the vault (empty – the program asks when connecting). Also works with servers that allow only *keyboard-interactive*: the password answers the server's single password prompt (not one-time codes). |
| **Private key** | Key file or pasted content + optional key passphrase |
| **Certificate** | Private key + SSH CA certificate (`…-cert.pub`), each as a file or pasted |
| **SSH agent** | Nothing – keys from `ssh-agent`, Pageant or the KeePassXC / 1Password agent |

**Only the selected method** is used – the program does not try others in turn (servers with a login-attempt limit will not lock the account).

### Security keys (FIDO2 / YubiKey)

Keys of the `sk-ssh-ed25519` / `sk-ecdsa-sha2-nistp256` type (YubiKey, SoloKey, Titan…) work in two ways.

**Directly from the key file** – the **Private key** login method with the file made by `ssh-keygen -t ed25519-sk` (the file holds only a key handle, the security key signs):

- **Windows 10 (1903+) / 11:** through the system WebAuthn API – the *Windows Security* window asks for the PIN and the touch. No administrator rights and no agent are needed.
- **Linux:** over USB (CTAP2; older U2F-only keys too). The terminal shows *Touch your security key*; when the key requires verification (`ssh-keygen -O verify-required`, or a key set to always ask) RemoteFlow asks for the **PIN** in a window – it goes straight to the key and is not stored. A wrong PIN shows the attempts left. The program needs access to `/dev/hidraw*`: current systemd distributions give it to the logged-in user; otherwise install the udev rules of `libfido2`.
- Several keys plugged in: the one that holds the SSH key is found without a touch. The PIN window names the key.
- Several tabs logging in with one key are served one after another; the login time limit pauses while RemoteFlow waits for the touch or the PIN. The SFTP window and RDP through a jump host show *Touch your security key* as a notice.
- Keys with a fingerprint reader: when the fingerprint fails, RemoteFlow asks for the PIN. CTAP 2.1 keys (PIN protocol 2) work too.
- A passphrase on the key file itself works as with other keys.

**Through the OpenSSH agent** – choose the **SSH agent** login method:

- **Windows 10/11:** start the *OpenSSH Authentication Agent* service, then `ssh-add` the key (`ssh-keygen -t ed25519-sk` creates one; a resident key: `ssh-add -K`). Windows asks for the touch / PIN itself.
- **Linux:** `ssh-agent` with `ssh-add ~/.ssh/id_ed25519_sk`; `SSH_AUTH_SOCK` must be set for RemoteFlow (it is in a normal desktop session).
- When connecting the terminal shows *Touch your security key*. A key not touched in time or a wrong PIN gives a clear error.
- Pageant does not support security keys – use the OpenSSH agent for them (other keys may stay in Pageant).

### Private keys

- Supported: **OpenSSH** (`-----BEGIN OPENSSH PRIVATE KEY-----`, the default of `ssh-keygen`) – Ed25519, ECDSA, RSA, passphrase-protected too – on Windows and Linux; and classic PEM (RSA).
- **PuTTY `.ppk` keys work directly** (formats 2 and 3, RSA, Ed25519, ECDSA, also encrypted – the key passphrase is used). The key is converted to OpenSSH in memory at each connection; the file is not changed. *Save as OpenSSH…* under the key writes a converted copy (with the same passphrase).
- **File or pasted content?**
  - *Choose a file on disk* – only the path is saved; the file is read on every connection.
  - *Paste the key* / *Load from file…* – the content goes into the encrypted vault (works on another computer with the same vault, too).
- Passphrase: **Store it encrypted in the vault** or **Ask when connecting** (asked on every connection, nothing is saved).

### SSH CA certificates

The certificate (e.g. `id_ed25519-cert.pub`) can be a file or pasted. The file option suits **short-lived certificates** (Vault, step-ca, Teleport): a renewed file is used automatically.

Order when data is in several places: connection file → connection content → credential profile file → profile content.

## Jump host (ProxyJump)

*Jump host* in the *General* tab: the connection goes through another **saved SSH connection** (a bastion), like `ssh -J`. The bastion logs in with its own credentials (password, key, agent) and opens a channel to the target; the target's host key is checked as usual. Under the field you see the route, e.g. *this computer → bastion → db01*. The field has a search box (name, address, user, folder, tags); arrows and Enter pick, Esc closes the list.

- A jump host can have its own jump host (chain); a connection cannot be its own jump host and a loop is refused when saving.
- The terminal, the SFTP window and the SSH tunnels of the connection all go through the jump host – and RDP connections can use one too (see [RDP connections](RDP-Connections#through-a-jump-host-ssh)).
- Errors say which hop failed (*Jump host "bastion": …*). The bastion must allow TCP forwarding (`AllowTcpForwarding yes`, the OpenSSH default).
- When a connection used as a jump host is deleted, the connections that used it connect directly.

## Server verification (TOFU)

On the first connection the host key is remembered in the vault (TOFU – *trust on first use*). If it changes later, **the connection is aborted before the password is sent**. When the change is intended (server reinstalled), remove the entry in *Settings → Trusted hosts → Forget this server*.

## Terminal

- xterm.js with the full 16-colour palette – `mc`, `htop`, `vim` display correctly.
- **Copy:** selection + **Ctrl+C** (without a selection Ctrl+C sends an interrupt to the program), **Ctrl+Shift+C** always copies; **Ctrl+V** pastes; the middle mouse button pastes the selection; right click – menu (copy, paste, clear screen); with *Settings → Colour theme → Right mouse button in the SSH terminal → Copy / paste* the right click copies the selection or, without one, pastes (like PuTTY), and Ctrl/Alt + right click opens the menu. When a program uses the mouse (mc, vim, tmux) the click goes to it – with Shift it copies or pastes.
- **History buffer (lines)** – 10,000 lines by default, change it in *Settings → SSH terminal* (100–200,000). After a disconnect you can still scroll back to see what happened.
- **Reconnect:** **F5** / **Ctrl+R** or the tab button.
- **Drop files or folders** on the terminal (or copy them in the file manager and press **Ctrl+V** in the terminal) – they are uploaded via SFTP to the **current folder of the shell** (the home folder if it cannot be read). Everything is sent, also `.git`, `node_modules` or `target`. The progress is shown on the **Files (SFTP)** button, the SFTP window has the Stop button.
- The **Files (SFTP)** button opens the [file manager](SFTP-File-Manager), **Tunnels (N)** shows active [port forwards](SSH-Tunnels).

## Algorithms

On Windows SSH uses libssh2 with WinCNG, on Linux with OpenSSL. If the server and the program have no algorithm in common, the error message lists what is missing (key exchange, host key, cipher, MAC) – see [Troubleshooting](Troubleshooting#ssh-handshake-error-unable-to-exchange-encryption-keys).
