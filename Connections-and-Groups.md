🇵🇱 [Wersja polska](Polaczenia-i-grupy)

# Connections, groups and credentials

## Connection tree

![Connection tree and two SSH sessions](https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/main-en.png)

The **Connection tree** panel on the left (show/hide: **Ctrl+Shift+B**, drag its edge to resize).

- **Folders (groups)** can be nested and coloured. The **New folder** button creates a group. A folder cannot be moved into its own subfolder. Deleting a folder moves its subfolders one level up; its connections go to "Connections without a folder".
- **Drag and drop** moves connections and groups; dropping on the "root level" bar takes them out of a group.
- **Search** filters by name, host, IP address and tags.
- Expanded groups and A–Z sorting of selected groups are remembered.

### Connection menu (right click)

| Item | Action |
|---|---|
| Connect | Opens a session (or switches to an open one) |
| Open in a new tab | Another, independent session of the same connection |
| Copy login / Copy password to clipboard | Without opening a session; the password is removed from the clipboard after 30 s |
| Edit configuration | Connection editor |
| Clone connection | Copy including credentials and tunnels – after confirmation |
| Delete connection | After confirmation |

### Group menu

Connect to all hosts in the group, add a connection or subgroup, sort by name (A–Z), edit, delete, expand/collapse all groups.

## Command palette and Quick Connect

**Ctrl+K** (in a session **Ctrl+Shift+K**, because there Ctrl+K belongs to the shell) or the **Search** button in the header opens the command palette – it lists only connections:

- **Find a connection** – type part of the name, host, user, tag or folder; the letters may be scattered (`wp1` finds *web-prod-01*, `prod db` – databases in the *Production* folder). **Enter** connects, or goes to the tab when the connection is already open (green dot); **Shift+Enter** opens another tab.
- **Quick Connect** – type an address: `ssh root@10.0.0.15:2222`, `ssh -p 2222 deploy@web1`, `rdp admin@srv01`, `user@host` or `[fe80::1]:22` (without `ssh`/`rdp` SSH is used). Enter asks for the user, the login method (password or SSH agent) and the password, then connects **without saving anything in the vault**. The password is kept only in memory – until the last tab of that connection is closed or the vault is locked with the Master Password. Host keys and RDP certificates are checked as for saved connections. **Save the connection in the vault…** in the tab menu opens the connection form filled with the address.

## Shared credentials (profiles)

The **Credentials** button in the header opens the saved credentials manager – logins, passwords, SSH keys (pasted or as a file path, with a saved passphrase or asked at connect), SSH CA certificates and the SSH agent – the same options as in the connection form – used by many connections.

1. **Add a new credential** – name (e.g. "Root Global", "Windows Domain Admin"), login, method and data.
2. In the connection (*Authentication & keys* tab) choose it in **Shared credentials**.
3. Changing the password in the profile applies to all connections at once.

A connection without its own password/key uses the method of its profile. Deleting a profile detaches it from its connections.

## Empty password

If a connection uses password login and the password is empty, the program asks: connect without a password, or enter one (and optionally save it in the connection).

## Tags and notes

**Tags & notes** tab: comma-separated tags (e.g. `web, staging, dmz`) – used by the search; administrative notes (procedures, contacts) are encrypted together with the vault.

## Import and export

**Import / Export** in the header:

| Format | Description |
|---|---|
| **OpenSSH / PuTTY / WinSCP** | `~/.ssh/config` (Host, HostName, User, Port, IdentityFile, ProxyJump and `ProxyCommand ssh -W`, Local/Remote/DynamicForward, Include; defaults from `Host *`), PuTTY sessions (Windows registry, `~/.putty/sessions` or a .reg file – keys, tunnels) and WinSCP sites (registry, WinSCP.ini or a .reg file – folders, saved passwords, the SSH tunnel as a jump host). *Read …* uses the default location, *Choose …* a file. A list with check boxes: connections already in the vault are marked and not chosen. Jump hosts come along with the connections that use them (existing ones are reused). WinSCP passwords are read in the backend and encrypted with the vault key; with a WinSCP master password they cannot be read. |
| **mRemoteNG** (`confCons.xml`) | Folders, RDP/SSH connections, ports, descriptions and passwords (AES-GCM, older AES-CBC, fully encrypted files). Passwords are decrypted only in the Rust backend and immediately encrypted with the vault key. |
| **`.rfvault`** | Encrypted RemoteFlow export (password min. 8 characters). The whole database or selected groups with subgroups and the credential profiles they use; connections without a group can be included separately. |
| **JSON** | Plain text file for scripts or audits – requires explicit confirmation because it contains passwords in clear text. |

The export file is saved where you choose in the system **Save as** dialog; the message shows its full path (on Unix the file is readable only by you).

When importing you can **merge with the existing database** instead of replacing it.
