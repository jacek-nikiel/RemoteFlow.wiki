🇵🇱 [Wersja polska](Polaczenia-SSH)

# SSH connections

## Login methods

<img src="https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/connection-ssh-en.png" alt="Connection editor – key login" width="560">

Connection editor → **Authentication & keys** → **SSH login method**:

| Method | What you provide |
|---|---|
| **Password** | Password saved in the vault (empty – the program asks when connecting) |
| **Private key** | Key file or pasted content + optional key passphrase |
| **Certificate** | Private key + SSH CA certificate (`…-cert.pub`), each as a file or pasted |
| **SSH agent** | Nothing – keys from `ssh-agent`, Pageant or the KeePassXC / 1Password agent |

**Only the selected method** is used – the program does not try others in turn (servers with a login-attempt limit will not lock the account).

### Private keys

- Supported: **OpenSSH** (`-----BEGIN OPENSSH PRIVATE KEY-----`, the default of `ssh-keygen`) – Ed25519, ECDSA, RSA, passphrase-protected too – on Windows and Linux; and classic PEM (RSA).
- **PuTTY `.ppk` is not supported.** In PuTTYgen: *Conversions → Export OpenSSH key (new format)* and use the result.
- **File or pasted content?**
  - *Choose a file on disk* – only the path is saved; the file is read on every connection.
  - *Paste the key* / *Load from file…* – the content goes into the encrypted vault (works on another computer with the same vault, too).
- Passphrase: **Store it encrypted in the vault** or **Ask when connecting** (asked on every connection, nothing is saved).

### SSH CA certificates

The certificate (e.g. `id_ed25519-cert.pub`) can be a file or pasted. The file option suits **short-lived certificates** (Vault, step-ca, Teleport): a renewed file is used automatically.

Order when data is in several places: connection file → connection content → credential profile file → profile content.

## Server verification (TOFU)

On the first connection the host key is remembered in the vault (TOFU – *trust on first use*). If it changes later, **the connection is aborted before the password is sent**. When the change is intended (server reinstalled), remove the entry in *Settings → Trusted hosts → Forget this server*.

## Terminal

- xterm.js with the full 16-colour palette – `mc`, `htop`, `vim` display correctly.
- **Copy:** selection + **Ctrl+C** (without a selection Ctrl+C sends an interrupt to the program), **Ctrl+Shift+C** always copies; **Ctrl+V** pastes; the middle mouse button pastes the selection; right click – menu (copy, paste, clear screen).
- **History buffer (lines)** – 10,000 lines by default, change it in *Settings → SSH terminal* (100–200,000). After a disconnect you can still scroll back to see what happened.
- **Reconnect:** **F5** / **Ctrl+R** or the tab button.
- **Drop files or folders** on the terminal (or copy them in the file manager and press **Ctrl+V** in the terminal) – they are uploaded via SFTP to the **current folder of the shell** (the home folder if it cannot be read). Everything is sent, also `.git`, `node_modules` or `target`. The progress is shown on the **Files (SFTP)** button, the SFTP window has the Stop button.
- The **Files (SFTP)** button opens the [file manager](SFTP-File-Manager), **Tunnels (N)** shows active [port forwards](SSH-Tunnels).

## Algorithms

On Windows SSH uses libssh2 with WinCNG, on Linux with OpenSSL. If the server and the program have no algorithm in common, the error message lists what is missing (key exchange, host key, cipher, MAC) – see [Troubleshooting](Troubleshooting#ssh-handshake-error-unable-to-exchange-encryption-keys).
