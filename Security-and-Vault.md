🇵🇱 [Wersja polska](Bezpieczenstwo-i-sejf)

# Security and the vault

## The vault

All data – connections, passwords, SSH keys, certificates, tunnels, notes, trusted hosts – is in a single `vault.json` file ([where?](Installation#where-is-my-data)).

| Element | Implementation |
|---|---|
| Key derivation from the Master Password | **Argon2id** (RFC 9106) |
| Encryption | **AES-256-GCM** |
| Integrity of the whole file | **HMAC-SHA256** – changes made outside the program are detected |
| What is encrypted | Also connection names and addresses, users, groups, notes, trusted server identities (format v3, since version 1.6.1) |
| Stays in clear text | Unlock, interface and backup settings (header protected by HMAC) |

Secrets are decrypted in the Rust backend only while used and wiped from memory (`zeroize`).

**Changing the Master Password** – *Settings → Master Password*: the vault is re-encrypted with the new key.

**Forgotten password** – there is no back door. The login screen offers only *Forgot the password? Reset the vault*, which deletes all data (backups remain, and they also need the old password).

## Locking

- **Manually:** padlock in the header or **Ctrl+Shift+L** (also in a session; **Ctrl+L** outside a session).
- **Automatically when idle:** 5 / 15 (default) / 30 / 60 min or never.
- **Together with the system:** Windows (Win+L, screen saver with lock), Linux (logind, ScreenSaver D-Bus).
- **PIN (Quick Unlock):** 4–12 digits instead of the long password. The PIN-protected key exists only in memory – after restarting the program the Master Password is needed. After 3 wrong PIN attempts the Master Password is required.
- Open sessions keep running while locked; an unfinished connection edit is preserved.

## Backups

*Settings → Vault backups*: frequency (hourly … weekly), number of copies kept, folder (default: `backups` next to the vault), **Back up now** and **Restore** a selected copy. Backups are encrypted just like the vault.

## Server identity

- **SSH:** host key remembered on the first connection (TOFU); when it changes the connection is aborted **before the password is sent**.
- **RDP:** server certificate pinned in the vault, shared by the built-in client and FreeRDP; a change requires deliberately accepting the new SHA-256 fingerprint.
- Review and clear trusted servers in *Settings → Trusted hosts*.

## RDP – what is shared

Local drives and the home folder are **never** redirected to the server. The clipboard can be switched off per connection (all clients). FreeRDP sees only a dedicated exchange folder.

## Network

The program connects only to the servers you configure and – for the update check – to GitHub (can be switched off in *Settings → Updates*). There is no telemetry.

## Updates

Update packages are signed with the project key and verified before installation – see [Updates](Updates).

## Reporting a vulnerability

Privately: the repository's *Security* tab → **Report a vulnerability** ([SECURITY.md](https://github.com/jacek-nikiel/RemoteFlow/blob/main/SECURITY.md)). Please do not open a public issue.
