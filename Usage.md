The window has three parts: the **sidebar** with your sessions, the **tabs**, and the **panes** that show them. The command palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>) reaches everything; point at any button to see what it does and its shortcut.

## Sessions

A session is a saved connection: one of SSH, Shell, Serial, RDP, VNC, BMC console, Telnet, WinRM, Browser or AI agent. <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> makes one.

- **Open** one with a double-click (Settings › General can make it one click). Right-click it to edit, duplicate or delete it.
- **Connect without saving:** type an address into the command palette, such as `me@host:2222`, `rdp://host` or `telnet switch1`.
- **Find** one with the sidebar's search, or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> from anywhere. <kbd>Enter</kbd> puts you on the session in the tree.
- **Folders:** right-click one to rename it, tag it, add a session to it, export it or delete it. Search finds every session under a matching tag, so a `prod` tag on a folder marks everything in it.
- **Several at once:** <kbd>Ctrl</kbd>+click and <kbd>Shift</kbd>+click pick several sessions, to drag into a folder, delete, or move to another workspace together.
- **A local shell:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd>. Settings › Defaults › Local shell picks the program.

**Shared logins** keep a user, password and key once, for any number of SSH, RDP, VNC and WinRM sessions, jump hosts and tunnels (command palette › Shared logins, or Manage… next to a session's Login). Change the password once and every session uses the new one. A login can also carry an **SSH gateway**: SSH sessions without a jump host of their own hop through it, RDP and VNC reach their host through it, and website sessions send their requests through it, internal host names included.

**Workspaces** keep sessions and folders apart, say Work and Home. Switch from the dropdown next to the sidebar's search; Settings › Workspaces adds, renames and deletes them. Logins, tunnels, snippets, layouts and settings are the same in every workspace. Right-click sessions or folders › Move to workspace… moves them.

**Snippets** are saved commands (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd>). One runs in the focused terminal, or in every ticked tab while broadcast is on. Write `{{name}}` in one and xtermium asks for the value when it runs.

**Import and export:** Settings › Import and export imports from MobaXterm, an OpenSSH config or a `.xtermium` file. Right-click a folder › Export writes a passphrase-protected `.xtermium` file, the only export that carries logins.

## Tabs and panes

- Click a tab to show it in the focused pane; middle-click it, or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>W</kbd>, to close it. <kbd>Ctrl</kbd>+<kbd>Tab</kbd> and <kbd>Alt</kbd>+<kbd>1</kbd>…<kbd>9</kbd> move between tabs.
- **Split:** with two or more tabs open, the layout picker in the tab strip shows them side by side, stacked, in a 2 × 2 grid, or as tiles (tick any tabs, and each gets a pane). Terminals, desktops and websites all split the same way.
- **Move around:** <kbd>Alt</kbd>+arrows focus the next pane that way, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+arrows swap the pane with it, and <kbd>Alt</kbd>+<kbd>Shift</kbd>+arrows move its edge.
- **Saved layouts:** the Layouts button next to the layout picker saves what's on screen under a name ("Prod web tier"): the sessions, their panes, the tabs' names and the panes' sizes. Open it later in one click, or from the command palette.
- **A window of its own:** right-click a terminal or RDP tab › Move to a new window. The session goes on there. Right-click in it (<kbd>Ctrl</kbd>+right-click on a remote desktop) or close the window to put it back.
- **Broadcast:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd>. What you type in one terminal goes to every ticked terminal tab too, each outlined so you see where your keys land.

## In a terminal

| Key | Does |
|---|---|
| Select text | Copies it (Settings › Terminal can turn this off) |
| Right-click, <kbd>Shift</kbd>+<kbd>Insert</kbd>, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> | Paste |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> | Copy the selection |
| <kbd>Shift</kbd>+<kbd>PgUp</kbd> / <kbd>Shift</kbd>+<kbd>PgDn</kbd>, mouse wheel | Scroll back |
| <kbd>Shift</kbd> + drag | Select, even when the program uses the mouse |
| <kbd>Ctrl</kbd> + click a link | Open it in your browser |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> | Find in the scrollback: <kbd>Enter</kbd> for older matches, <kbd>Shift</kbd>+<kbd>Enter</kbd> for newer, <kbd>Esc</kbd> closes |
| <kbd>Ctrl</kbd>+<kbd>=</kbd> / <kbd>Ctrl</kbd>+<kbd>-</kbd> / <kbd>Ctrl</kbd>+<kbd>0</kbd> | This tab's font bigger, smaller, back to normal |
| <kbd>R</kbd> after a session ends | Reconnect in the same terminal; the earlier output stays above |
| <kbd>Enter</kbd>, <kbd>Esc</kbd>, <kbd>Backspace</kbd> or <kbd>Ctrl</kbd>+<kbd>C</kbd> after a session ends | Close the tab |

- SSH sessions reconnect by themselves when a connection drops. They take the SSH agent (OpenSSH, or Pageant on Windows), key files, passwords and keyboard-interactive logins, and jump hosts.
- The **status bar** under each pane shows where your keys go, the connection, how long it's been up, and for SSH the cipher and a live round trip.
- **Highlight rules** colour words like `ERROR` and `WARN` and IP addresses in output; see [[Customization]].
- **Logging:** Settings › Terminal › Logging saves what each terminal tab shows to a text file.
- **VS Code:** right-click an SSH, local shell or AI agent tab › Open the folder in VS Code. An SSH session's folder opens on its host through VS Code's Remote-SSH extension. VS Code's `code` command has to be on your PATH.

## Remote desktops

**RDP** and **VNC** open in a tab and split into panes like terminals.

- RDP signs in with NLA, reconnects by itself after a network drop, and lets go of held keys when the tab loses the keyboard. <kbd>Shift</kbd>+<kbd>Insert</kbd> or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> types your local clipboard into the desktop.
- The file panel opens an RDP host's shared folders (SMB) with the desktop's login, or asks which account (Settings › Defaults, or per session).
- VNC isn't encrypted, and every connection says so over the desktop, unless it goes through an SSH gateway or a tunnel.

## Websites and BMC consoles

Browser sessions open in your default browser, or in a tab: Settings › Browser › Embedded. In a tab, each website session keeps its own cookies and sign-ins, pages are kept from timing out, and a website can reach internal hosts through its login's SSH gateway. **BMC consoles** (Supermicro and iDRAC) open the same way, signed in with the session's login, and keep nothing once closed.

## Files

<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> shows the file panel: SFTP for SSH and VNC tabs, shared folders for RDP tabs. Browse, download (to your Downloads folder), drag files in to upload, rename, delete and make folders.

The panel follows the shell's folder when the shell reports it. fish does by itself; for bash, add this to `~/.bashrc` (for zsh, the same in `precmd`):

```sh
PROMPT_COMMAND='printf "\e]7;file://%s%s\e\\" "$HOSTNAME" "$PWD"'
```

## Tunnels

<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> opens the tunnels: **local** (a port here to a host the server reaches), **remote** (a port on the server back to a host you reach) and **dynamic** (a SOCKS5 proxy here). Each shows its traffic live: throughput each way, connections, bytes and the last 60 seconds.

A tunnel whose connection drops connects again by itself while its local port stays open. Tunnels can start when xtermium opens. New tunnels listen on `127.0.0.1`; imported ones keep the address from the file, which is often `0.0.0.0`, reachable from your network: check them.

## Security and backups

- **Encrypted on disk:** everything in your data folder, under a key in your OS keychain. Set a **recovery passphrase** in Settings › Security, or a lost keychain entry means lost data.
- **Lock:** Settings › Security sets a password, a PIN, a passkey or Windows Hello. <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd> locks it now; it can also lock at start and after the minutes you pick. Sessions keep running behind the lock screen.
- **Trust on first use:** you confirm an SSH or RDP server's key the first time. A changed key is refused; after a server's key changed on purpose, remove the old one under Settings › Security.
- **Passwords:** "Remember" at a prompt keeps a password on this computer only; Settings › Saved logins lists, changes and forgets them.
- **SSH keys:** Settings › SSH keys lists the key pairs in `~/.ssh` with their public keys to copy, and makes new ones.
- **Restore points:** Settings › Import and export keeps full copies of everything on this computer: one a day, one before each restore, and any you take. The newest 10 stay.

## Sync

Sync is a paid plan that comes after the release ([pricing](https://xtermium.com/#pricing)). It keeps your sessions, folders, logins, tunnels, snippets, layouts and trusted host keys the same on every computer you sign in on.

- **End to end:** it uploads the same encrypted files your data folder holds. The server can't read sessions, hosts, users or tags.
- **Signing in** happens in your browser, with Google, GitHub or Discord, by approving a code xtermium shows; xtermium never sees those credentials. Settings › Account and sync signs in and out.
- **A recovery passphrase comes first.** A new computer opens your data with it; devices never send each other keys.
- **When:** at start and on "Sync now", never on its own otherwise. If only one side changed, its copy replaces the other, so deletions carry over. If both changed, nothing is merged: xtermium shows both sides and you keep one.

The format and the API are in the app's [docs/sync.md](https://github.com/xtermium/xtermium/blob/main/docs/sync.md).
