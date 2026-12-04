🇵🇱 [Wersja polska](Zakladki-i-podzial-ekranu)

# Tabs and split screen

## Tabs

Every session has a tab with a state icon (connecting / connected / disconnected).

- **Reorder:** drag the tab or use the tab menu (**Move to the beginning / to the end / left / right**). **The connection is not interrupted** – the terminal and RDP session keep running.
- With many tabs, scroll arrows and a **list of open sessions** with search (group, host, state) appear – navigate with the arrow keys and Enter; **×** next to a session (or **Delete** on a selected row) closes it – the confirmation appears in the list itself, which stays open, so more connections can be closed without reopening it. **Close all** at the bottom closes every connection (while searching: **Close found**).

### Tab menu (right click)

| Item | Action |
|---|---|
| Reconnect | New connection in the same tab (also **F5** / **Ctrl+R**) |
| Open in a new tab | Duplicate the session |
| Save the connection in the vault… | Quick connections only (see [Command palette](Connections-and-Groups#command-palette-and-quick-connect)) |
| Copy login / Copy password to clipboard | |
| Move to the beginning / end / left / right | Without disconnecting |
| Split right / Split down | Opens the session in a new pane |
| Close tab | |
| Close tabs to the right (N) | |
| Close other tabs | |
| Close all | |

Confirmations before closing connections and the program can be switched off in *Settings → Confirmations*.

### Restore previous sessions

With *Settings → Confirmations → Restore previous sessions* on (off by default), the tabs open when the program was closed – in the same order, with the same layout and panes – are opened again after unlocking. The list is kept in the encrypted vault and updated while you work, so it also survives a crash or a shutdown. Connections deleted in the meantime and quick connections are skipped; key passphrases and empty passwords are asked for one by one.

## Split screen

![2×2 grid – four sessions at once](https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/split-grid-en.png)

Layout buttons above the workspace:

| Layout | Panes |
|---|---|
| Single tab | 1 |
| Horizontal split | 2, one above the other |
| Vertical split | 2, side by side |
| 3 columns | 3 |
| 2×2 grid | 4 |

- **Drag a tab onto a pane** to show that session in it; onto a pane edge to split it.
- **Drag a pane's title bar** onto another pane to swap the sessions.
- In an empty pane, pick a session from the list of available connections.
- Pane borders can be moved; the button in a pane's bar maximizes it to the whole area.
- **Ctrl+Shift+B** hides the connection tree to give sessions more room.
