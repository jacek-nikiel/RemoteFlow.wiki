🇵🇱 [Wersja polska](Pierwsze-kroki)

# Getting started

## 1. Create the vault

On first start RemoteFlow asks for a **Master Password** (min. 8 characters). A key is derived from it (Argon2id) and the whole vault is encrypted with it (AES-256-GCM): connections, passwords, SSH keys, tunnels and notes.

> **The Master Password cannot be recovered.** Without it the vault cannot be read. Keep it somewhere safe (e.g. a password manager).

You can switch the interface language (EN/PL) already on the login screen.

![Login screen](https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/login-en.png)

## 2. Add your first connection

1. Click **New connection** above the connection tree (or "Add your first connection" on the welcome screen).
2. Choose the protocol: **SSH (terminal & tunnels)** or **RDP (Windows Remote Desktop)**.
3. **General** tab: display name, host address, port (22 / 3389), folder (group).
4. **Authentication & keys** tab: user name and login method (password, key, certificate, SSH agent) – see [SSH connections](SSH-Connections) and [RDP connections](RDP-Connections).
5. Optionally: **SSH tunnels**, **Tags & notes**, **RDP settings**.
6. **Save connection**.

## 3. Connect

- **Double-click** the connection in the tree, or context menu → **Connect**.
- On the first SSH connection the program remembers the server's host key (TOFU). Later connections compare it – if it changes, the connection is aborted before the password is sent.
- Every session opens in a new tab. You can split the screen into 2–4 panes – see [Tabs and split screen](Tabs-and-Split-Screen).

## 4. Moving from mRemoteNG

**Import / Export** in the header → **Import from mRemoteNG (XML)** → choose `confCons.xml`. Folders, connections, ports, descriptions and **passwords** are imported (also from files encrypted with an mRemoteNG master password). See [Connections, groups and credentials](Connections-and-Groups#import-and-export).

## 5. Secure your daily work

In [Settings](Settings) it is worth to:
- set a **PIN** for quick unlock,
- choose the **auto-lock** time and locking together with the operating system,
- check the folder and frequency of **vault backups**.

Lock the program manually with the padlock button in the header or **Ctrl+Shift+L**.
