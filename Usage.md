The window has five parts: the **title bar**, the **activity bar** down its edge, the **sidebar** with your sessions, the **tabs**, and the **panes** that show them. The command palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>, <kbd>⇧⌘P</kbd> on macOS) reaches everything and finds sessions, tabs, tunnels, snippets and layouts by name. Rest the pointer on any button for two and a half seconds to see what it does and its shortcut. Menus show their items' shortcuts too. Keys here are Windows' and Linux's; [[Customization]] lists each one's macOS key.

- **The title bar:** xtermium draws its own, so Windows, Linux and macOS look alike. At its start, the mark (on macOS, its three buttons), then SSH tunnels and Saved layouts. In its middle, the lock (once a way to unlock is set), then a field naming the tab you're typing into: click it for the command palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> finds a session). The arrow at the field's end opens the workspace picker. With two or more [profiles](#profiles), a button after Saved layouts names this window's and lists the others (in a narrow window it shows the profile's icon alone). At its end, the six layout buttons. A right-click on the bar's free space, or on the mark, opens the window's menu (on Windows the system's own: Restore, Move, Size, Minimize, Maximize, Close; on Linux Minimize, Maximize and Close).
- **The activity bar:** the window's tools, down its edge under the mark. From the top: New session, Sessions (shows or hides the sidebar, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd>), and a local shell. At its foot: your account, Terminal Co-op (with Pro) and Settings. Whatever is showing (the sessions, Settings) has an amber mark beside its icon. <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> hides the activity bar and the sidebar together.
- **An empty sidebar:** with nothing saved yet, it offers **New session** and **Import sessions**.
- **A new session saved while the sidebar is hidden:** Sessions shows a count of the new ones, and a message says where the session went, with a **Show** button (no message when its tab is opening anyway). When the sidebar shows, the new rows pulse, their folders open and the first scrolls into view. Switching workspace clears the count.

## Getting started

A new install shows a **Getting started** list on the start screen: eight first steps, most important first (a local shell, your first server, the command palette, panes, a tunnel, broadcast, the lock, sync). The next step is open, with what it is and **Try it**; click another step to read it, and Try it to do it. Steps tick themselves once done. Once a tab hides the start screen, the **Getting started** pill at the end of the tab bar shows how far you are and opens the list. A step done there brings a toast whose **Show** opens the list too, as does **Getting started** in the command palette. **Hide** puts the list away (with Undo); Settings › General › Getting started shows it again, and **Start over** clears its ticks.

With no tab open, you can also type a command on the start screen: it shows after the `~/xtermium $` prompt as you type (<kbd>Backspace</kbd> edits, <kbd>Esc</kbd> clears), and <kbd>Enter</kbd> opens a shell and runs it there. The shell is Local shell's program, or the one Settings › General › **Shell for it** names (arguments allowed, e.g. `wsl.exe -d Debian`). Settings › General can turn this off. Once the Getting started list is put away, the start screen lists the ways to start and, under **Recent**, the five saved sessions of this workspace you opened last on this computer; a click opens one.

## Sessions

A session is a saved connection: one of SSH, Shell, Serial, RDP, VNC, BMC console, Telnet, WinRM, Browser, File or AI agent. <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> makes one.

- **Open** one with a double-click (Settings › General can make it one click). Right-click it to edit, duplicate, export or delete it. A session with a tab open wears a green dot on its icon (hollow once the connection is gone); the session of the tab you're typing into has its row lifted, with an amber edge.
- **Width:** drag the sidebar's edge. Double-click it and the sidebar fits the rows on show, with a little air: the longest name among the sessions and folders in open folders, with their icons and a folder's tags and count. Sessions inside closed folders don't count.
- **Connect without saving:** type an address into the command palette, such as `me@host:2222`, `rdp://host` or `telnet switch1`.
- **Search** the sidebar with the field on top of it: the tree narrows as you type to the sessions that have every word, in their name, address, folder or a folder's tags, with their folders open. <kbd>Enter</kbd> opens the first hit (its row is lit), <kbd>↓</kbd> steps into the list, <kbd>Esc</kbd> clears the field. After a click on a session or a folder, just type: the letters go to the field.
- **Order:** the three-dot button beside the search field sorts the tree. **Default order** is the one you dragged sessions and folders into; **Sort by name** puts folders and sessions in name order (web2 before web10); **Sort by date** puts what changed last first, a folder going by its newest session. Each workspace keeps its own order, and its own open folders, on this computer. Dates are kept from the version that added the sort: sessions not changed since come last. While the tree is sorted or searched, a drag still moves a session or folder into a folder, but doesn't place it between two rows.
- **Find** one from anywhere by clicking the title bar's field, or with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> from anywhere: the command palette opens on its Sessions filter and matches names, addresses, folders and folder tags. <kbd>Enter</kbd> opens the session.
- **Folders:** right-click one to rename it, tag it, add a session to it, export it or delete it. The palette finds every session under a matching tag, parent folders included, so a `prod` tag on a folder marks everything in it.
- **Several at once:** <kbd>Ctrl</kbd>+click and <kbd>Shift</kbd>+click pick several sessions and folders, to drag into a folder, delete, export, or move to another workspace together.
- **Show and hide** the sessions with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> or the Sessions button on the activity bar. Shown, the keyboard goes to the search field: type a name and press <kbd>Enter</kbd> to open it. Hidden, it goes back to the pane you were in.
- **A local shell:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd>. Settings › Defaults › Local shell picks the program.
- **Defaults:** Settings › Defaults also holds the SSH user, key and password used when a session leaves them empty.
- **A path for each system:** sessions sync between Windows, macOS and Linux, and a program like `C:\Tools\pwsh.exe` exists on only one of them. The globe button after Browse on any path field (a shell's program, a working folder, a private key) gives it one value for Windows, one for macOS and one for Linux; each computer uses its own, and a system left empty uses the default there. Click the globe again for one value everywhere (this computer's is kept). Paths under your home folder already work everywhere without this: a private key, a working folder or a program can start with `~` (`~/.ssh/id_ed25519`, `~/projects`, `~/bin/tool`), which is the home folder on each computer.

**Shared logins** keep a user, password and key once, for any number of SSH, RDP, VNC and WinRM sessions, jump hosts and tunnels (command palette › Shared logins, or Manage… next to a session's Login). Change the password once and every session uses the new one. If you use xtermium on several computers, keep the private key path in the shared login too, with a path for each system if they differ: change it there once and every session that uses the login follows (the session editor says so under a session's own key). They're stored encrypted with the sessions and synced with them, and no export carries them except the passphrase-protected `.xtermium` file.

A login can also carry an **SSH gateway** (host, port, user, and a password or key). SSH sessions without a jump host of their own hop through it, RDP and VNC reach their host through a port forwarded over it, tunnels can go through it, and website sessions (which can pick a login for this) send every request through it as a SOCKS proxy, internal host names included.

**Workspaces** keep sessions and folders apart, say Work and Home. The title bar's field ends with the name of the one in use. Switching, however you do it, says the workspace's name in a note at the foot of the window. The name, at the end of the title bar's field, opens the workspace picker: a search field, then every workspace by name, the default one included and the one you're in ticked, ten to a page (**Previous** and **Next**, or <kbd>PageUp</kbd> and <kbd>PageDown</kbd>). Type a name no workspace has and the first row creates it and switches to it. The command palette switches too ("Switch to workspace: Work"). <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>PageDown</kbd> and <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>PageUp</kbd> go to the next and the previous workspace in the picker's order, around the ends (<kbd>⇧⌘PageDown</kbd> and <kbd>⇧⌘PageUp</kbd> on macOS). <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> goes back to the workspace you were in before, so pressing it again and again goes to and fro between two. After a start there is none to go back to until you switch once. On macOS it has no keys until you give it some in Settings › Shortcuts, since <kbd>⇧⌘Q</kbd> and <kbd>⌃⌘Q</kbd> are the Mac's own. Settings › Workspaces adds, renames and deletes them. Shared and saved logins, tunnels, snippets, layouts, trusted keys and settings are the same in every workspace. Right-click sessions or folders › Move to workspace… moves them. The picker's row of colours gives the workspace you're in a colour, so "prod" and "home" aren't taken for each other. The title bar's field wears it (its edge, a faint wash and the arrow), and so does the workspace's icon in the picker. The struck-through colour takes it off. Tabs stay open across a switch, and a tab stays with its workspace when that is renamed. To see only the tabs opened in the workspace you're in, tick Settings › General › Show only the tabs opened in the workspace in use, or right-click a tab › Only this workspace's tabs: the other workspaces' tabs keep running out of sight, and come back, in the panes they had, when you switch back. A session with a tab open is marked in the sidebar of the workspace the tab was opened in only, also when another workspace has a session of the same name.

- **Clone** copies a workspace's sessions and folders, as "Work (clone)".
- **Sync** brings one workspace's sessions and folders into another: what both have is updated, what's new is added, nothing is removed, and a restore point is kept first.
- Every workspace syncs and goes into backups.

**The command palette** finds sessions, snippets, tunnels, workspaces and actions; the buttons over its list (<kbd>Tab</kbd> steps through them) keep one kind. A tunnel's row has Start or Stop and Edit at its end, a snippet's Run and Edit; <kbd>Ctrl</kbd>+<kbd>Enter</kbd> is Edit. A running tunnel has to be stopped to be edited.

**Snippets** are saved commands (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd>, or the command palette). One runs in the focused terminal, or in every ticked tab while broadcast is on. Write `{{name}}` in one and xtermium asks for the value when it runs. They're stored and synced with the sessions.

**Import and export:** Settings › Import and export imports from MobaXterm, mRemoteNG, an OpenSSH config or a `.xtermium` file. From MobaXterm, folders, each session's font, colours and TERM, jump hosts and tunnels come along; stored passwords don't. From mRemoteNG (`confCons.xml`, found by itself in `%APPDATA%\mRemoteNG`, or a file exported from it), SSH, RDP, VNC, telnet, PowerShell (as WinRM) and HTTP/HTTPS connections come in with their folders, descriptions and the username, domain and port they inherit from a folder; other protocols (ICA, rlogin, raw) are skipped, and so are passwords. A file saved with mRemoteNG's full file encryption is refused: export it again with that off. Export sessions… › mRemoteNG writes a `confCons.xml` mRemoteNG opens without a master password: folders become containers, passwords are empty, and jump hosts, keys, tunnels, serial and local shell sessions stay behind. Export the sessions you need from the sidebar: right-click a session, a folder or several picked ones › Export, or the empty space below the sessions › Export all sessions for the whole workspace. The same formats are offered; a passphrase-protected `.xtermium` file, which Import reads back, is the only export that carries logins.

## Connections

- **SSH:** your SSH agent (OpenSSH, or Pageant on Windows), key files (xtermium asks for a key's passphrase), passwords and keyboard-interactive logins, one-time codes included (xtermium asks for the code in the server's own words), and jump hosts. Agent forwarding is per session and off by default. "Remember" at a password prompt keeps the password on this computer; Settings › Saved logins lists, changes and forgets them. You confirm a server's host key the first time ([[Security]]). A dropped connection comes back by itself.
- **Upload and refresh:** the file browser's tools have an Upload button for files, and a right-click on the list's empty space offers Upload files…, Upload a folder… and Refresh (dropping files on the list still works).
- **How files travel:** the file browser uses SFTP for SSH and VNC sessions and the shared folders over SMB for RDP sessions. For an SSH or RDP tab, the **SFTP / SMB** switch at the top of its panel goes the other way for that tab: SMB from an SSH tab asks for the account to open the shares as; SFTP from an RDP tab asks for the SSH user, then the host key and password as an SSH session does. A session's settings choose what it starts with (**File transfer**: Default, SFTP, SMB) or turn file transfer **Off** for it, which the panel's switch can't undo.
- **File:** a text file in a tab, saved with your sessions: a copy of a config, a start-up script, a runbook.
  - **Where:** the session holds the file's path. Left empty, or when the file is gone, the tab asks for the file once and remembers it. In the session's settings, **Where** is This computer or On a server, with the saved SSH, RDP or VNC session the file is on and its path there; opening it opens that session first and reads the file over it.
  - **A server's file without a session:** in the file panel of an SSH, VNC or RDP tab, pick a file and press the pencil in the panel's tools, or right-click it › **Edit**. It is saved back over that tab's connection, so the tab has to stay open. Save as… keeps a copy on this computer instead.
  - **Saving:** <kbd>Ctrl</kbd>+<kbd>S</kbd> saves; Save as… is in the tab's bar. The file keeps its encoding (UTF-8, with or without its mark, or UTF-16) and its line ends (LF or CRLF; a switch in the tab's bar changes them).
  - **Changes on disk:** when the file changes on disk the tab reloads it, or asks which to keep if you have changes of your own.
  - **Keyboard:** <kbd>Tab</kbd> types a tab. <kbd>Esc</kbd> then <kbd>Tab</kbd> moves on to the next control.
  - **Unsaved changes** are asked about before they would be lost: closing the tab, closing its window, or quitting. A tab with unsaved changes can't be moved to another window until it is saved.
  - **Search:** the tab strip's search (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd>) finds text in an editor tab as it does in a terminal.
  - **Terminal Co-op:** an editor tab can be shared in a ring like any other tab. The others see its text as you type, and only read it until you give one of them control: a guest clicks **Ask for control** in the tab's bar, and you get **Give control** and **Not now** in yours. What the guest with control types goes to your tab, and you save it. **Take control** takes it back any time. When you both type at once, the last change wins.
  - **Limits:** 5 MB (1 MB for a server's file), text only, no legacy code pages, and no pipes or devices. A server's file opened from the file panel isn't reopened with your tabs.
- **Telnet:** for switches, routers and serial servers, with window-size and terminal-type negotiation. Type `telnet host` in the command palette to connect without saving.
- **Local shell and serial ports:** in tabs like any other session, through ConPTY on Windows and a pty elsewhere. A saved local shell has a Program and a Working folder (the folder it starts in; empty is your home folder), each with one value for every system or one per system.
- **WinRM** (PowerShell remoting): the local PowerShell (7 if it's installed) enters a session on a Windows host, as your Windows login or as a user. The user's password comes from the session's shared login, else a remembered one (Settings › Saved logins), else xtermium asks and can remember it; a password the host refuses is forgotten. It reaches PowerShell in an environment variable that PowerShell removes at once, never on the command line.

### SSH certificates

If a key has a certificate, put it beside the key: `id_ed25519-cert.pub` next to `id_ed25519`, where `ssh-keygen -s` writes it. xtermium offers the certificate first, then the key by itself. Certificates held by your SSH agent (OpenSSH or Pageant) are offered too.

**Settings › SSH keys** shows a key's certificate: its key id, the logins it is for, its dates, the fingerprint of the authority that signed it, and a badge when it can't be used (expired, not valid yet, a server's certificate, for another key).

A certificate that can't be used is skipped, and the password question says why. When a server refuses a valid one, the question says whom the certificate is for.

Limits:

- A certificate has to be beside its key. When you import `~/.ssh/config`, a `CertificateFile` kept anywhere else is not imported.
- Account sync doesn't carry certificates. Copy them yourself, or get a new one on each computer.

### Security keys for SSH (FIDO2)

Keys on a security key (`ed25519-sk` and `ecdsa-sk`, made with `ssh-keygen -t ed25519-sk`) work in two ways:

| System | From the key file (`id_ed25519_sk`) | Through your SSH agent |
|---|---|---|
| Windows 10 1903 and newer | yes, Windows asks for the touch and the PIN | yes |
| Linux, macOS | no: add the key with `ssh-add` | yes |

xtermium says "Touch your security key" while it waits, for up to 60 seconds. If you cancel or don't touch it, xtermium tells you and goes on to the password. A tab or a tunnel that reconnects by itself asks once for each lost connection, not over and over.

Limits:

- On Windows, xtermium needs a window on screen to ask. Hidden in the tray, it says so instead.
- Windows may leave its own dialog open after the 60 seconds. Close it there; xtermium asks for nothing else until you do.
- xtermium doesn't make security keys' key files. Use `ssh-keygen -t ed25519-sk`.
- macOS's own `ssh-agent` may not support security keys. Homebrew's OpenSSH does.

SFTP, tunnels, jump hosts and gateways log in the same way.

## Tabs and panes

- Click a tab to show it in the focused pane; middle-click it, press its ×, or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>W</kbd>, to close it. The tab beside it takes its place.
- **Several windows:** **New window** (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>, <kbd>⇧⌘N</kbd> on macOS, the command palette, the tray, or a right click on the title bar on Windows and Linux) opens another window with tabs of its own. Your sessions, settings and the workspace in use are the same in every window. Closing a window moves its tabs to another one, so nothing in it ends; a tab's right-click menu moves it to another window too.
- **Pin a tab:** right-click it › **Pin in its pane**. It keeps its place in every layout, side by side, stacked, grid, tiles or dynamic, and keeps the focus there; other tabs fill the other panes. One tab at a time; **Unpin from its pane** lets it go.
- **The tab you're typing into** is the lit one: a raised tile with a hairline edge. The focused pane has a ring in the accent colour. Tabs that no pane shows are dimmed, their icons too.
- **A tab closed by mistake comes back.** A closed tab leaves the tab bar but keeps running out of sight for 15 seconds: its connection, its programs and what it showed. <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> (<kbd>⇧⌘T</kbd> on macOS) reopens the one closed last; press it again for the one before. The **Reopen** button on the note at the bottom does the same. **Tasks** in the tab bar lists every closed tab with the seconds it has left: click one to bring it back, its × to end it now. After that the tab ends for good. Settings › General › Tabs sets the time, 0 to 120 seconds; 0 ends a closed tab at once. Tabs that end by themselves (the shell exits), tabs in a window of their own and tabs a ring shares with you close at once. A remote desktop (RDP, VNC) ends at once instead, so it never holds a shared screen after you closed it: its Reopen connects again, and the desktop is as you left it.
- **More tabs than fit:** the strip scrolls sideways (the wheel scrolls it), and an end with tabs past it fades out under an arrow. Click the arrow to move the strip that way; it stops once with the tab you're on still in view, and the next click goes on past it. **All tabs**, the chevron at the start of the tab bar's tools, lists every tab; click one to show it. With more than eight tabs, the All tabs menu opens with a search field.
- **Tab groups:** drag a tab onto the middle of another and let go: the two become a group. The other tab lights up and a label says what will happen before you let go; near a tab's edges the drag moves the tab instead.
  - **The header** before a group's tabs is a chip with its name and icon in the group's colour, and a bar of that colour runs under it and all of the group's tabs. Folded, the chip shows how many tabs it holds. Click it to fold or open the group, drag it to move the whole group, right-click it to change its name, colour and icon, ungroup it or close its tabs.
  - **Add a tab** by dropping it on the header, on one of the group's tabs or between two of them. **Take one out** by dragging it away, to the strip's empty end too. A tab's right-click menu does the same without dragging.
  - The first group is called Group1 and is amber; later ones are Group2, Group3… in green, blue or red.
  - <kbd>Ctrl</kbd>+<kbd>Tab</kbd> and <kbd>Alt</kbd>+<kbd>1</kbd>…<kbd>9</kbd> skip folded groups. A group goes with its last tab. Reopened tabs (Settings › General) come back in their groups.
- **Split:** the layout buttons at the title bar's end show tabs one at a time, side by side, stacked, in a 2 × 2 grid, or as tiles (tick any tabs, and each gets a pane sized to fit). Terminals, desktops and websites all split the same way.
- **Split as you go (Dynamic):** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Plus</kbd> puts a new pane to the right of the one you're in, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Minus</kbd> one below it. Each split halves that pane only, so the panes can be cut any way you like, until one would get too small. It works from any layout, keeping the panes you had; a tab's menu (**Split right**, **Split down**) does it too. The sixth layout button switches to Dynamic without splitting yet.
  - **What opens:** the same session once more for SSH, shells, Telnet, WinRM and AI agents; a local shell beside a remote desktop, a website, a serial port or a file.
  - **Closing** a tab takes its pane away, and the pane it was split from gets the room. **Lines** between panes drag; a double-click puts one in the middle.
  - A saved layout keeps the split (an xtermium from before this layout opens it as tiles). While broadcast is on its tiles take over; turned off, the split is back.
- **Move around:** <kbd>Alt</kbd>+arrows focus the next pane that way (if there is one right beside this one; otherwise the keys go to the terminal), <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+arrows swap the pane with it, and <kbd>Alt</kbd>+<kbd>Shift</kbd>+arrows move its edge (Settings › Terminal sets how far).
- **Saved layouts:** the Saved layouts button in the title bar, beside the mark, saves what's on screen under a name ("Prod web tier"): the sessions, their panes and the panes' sizes, and the tabs' names, colours and font sizes. Every tab group in the strip is saved with all its tabs, on screen or not. Open the layout later in one click, or from the command palette, and everything comes back as it was. Every workspace has the same ones. With more than eight layouts, the menu opens with a search field.
- **A window of its own:** right-click a terminal or RDP tab › Move to a new window. The session goes on there, with nothing around it. Right-click in it (<kbd>Ctrl</kbd>+right-click on a remote desktop) or close the window to put it back.
- **Broadcast:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd> (A for "all"). What you type in one tab goes to every ticked tab too, and to no other, whatever its kind: terminals (encoded for each tab's own terminal modes), remote desktops and BMC consoles. Each tab has a tick box in the tab strip while broadcast is on. The ticked tabs are shown side by side, each outlined so you see where your keys land: unticking a tab hides its pane and stops your keys reaching it, ticking it shows it again. Websites and tabs a ring shares with you take no broadcast and stay out of the tiles. Broadcast needs two tabs it can type into: with fewer left open, it turns itself off.

## In a terminal

| Key | Does |
|---|---|
| Select text | Copies it (Settings › Terminal can turn this off) |
| Right-click, <kbd>Shift</kbd>+<kbd>Insert</kbd>, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> (<kbd>⌘V</kbd>) | Paste |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> (<kbd>⌘C</kbd>) | Copy the selection |
| <kbd>Shift</kbd>+<kbd>PgUp</kbd> / <kbd>Shift</kbd>+<kbd>PgDn</kbd>, mouse wheel | Scroll back |
| <kbd>Ctrl</kbd>+<kbd>Backspace</kbd> | Delete the word before the cursor: sends <kbd>Ctrl</kbd>+<kbd>W</kbd> to shells on Linux and macOS, SSH, telnet and serial, and stays <kbd>Ctrl</kbd>+<kbd>Backspace</kbd> for a local shell on Windows. In nano that <kbd>Ctrl</kbd>+<kbd>W</kbd> opens Search: use <kbd>Alt</kbd>+<kbd>Backspace</kbd> there |
| <kbd>Shift</kbd> + drag | Select, even when the program uses the mouse |
| <kbd>Ctrl</kbd> + click a link (<kbd>⌘</kbd>-click) | Open it in your browser: web addresses in the text, and links programs print with OSC 8 |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> (<kbd>⌘F</kbd>), or the search button first among the tab bar's tools | Find in the scrollback: <kbd>Enter</kbd> for older matches, <kbd>Shift</kbd>+<kbd>Enter</kbd> for newer, <kbd>Esc</kbd> closes. The button is greyed out when the focused tab isn't a terminal |
| <kbd>Ctrl</kbd>+<kbd>=</kbd> / <kbd>Ctrl</kbd>+<kbd>-</kbd> / <kbd>Ctrl</kbd>+<kbd>0</kbd> | This tab's font bigger, smaller, back to normal |
| <kbd>Ctrl</kbd>+wheel (<kbd>⌘</kbd>+wheel) | This tab's font bigger or smaller |
| <kbd>R</kbd> after a session ends | Reconnect in the same terminal; the earlier output stays above |
| <kbd>Enter</kbd>, <kbd>Esc</kbd>, <kbd>Backspace</kbd> or <kbd>Ctrl</kbd>+<kbd>C</kbd> after a session ends or fails to connect | Close the tab (on a remote desktop that couldn't connect too) |

- **Every terminal's font with the wheel:** this has no keys at first. Bind it in Settings › Shortcuts to <kbd>Ctrl</kbd>, <kbd>Alt</kbd>, <kbd>Shift</kbd> or Meta with the wheel; it then changes the font size in Settings › Terminal, for all of them.
- **Pictures** that programs print show in the terminal: kitty, sixel and OSC 1337 images. A picture may have up to 4096 frames and 64 megapixels over all of them (8192 × 8192 for a still one); a bigger one isn't shown.
- The **status bar** under each pane shows where your keys go, the connection, how long it's been up, for SSH the negotiated cipher and a live round trip, and the terminal's size. Settings › General hides it.
- **Scroll bar:** Settings › Terminal adds one, to see and drag where you are in the scrollback. Scrolled back, new output leaves what you're reading where it is, unless you turn on "Scroll to the bottom on output".
- **Highlight rules** colour words like `ERROR` and `WARN` and IP addresses in output; see [[Customization]].
- **Logging:** Settings › Terminal › Logging saves what each terminal tab shows to a text file in the `logs` folder of the data folder, one file per tab, named after the time and the session.
  - A saved session can say otherwise: its editor's **Logging** is Default, On or Off.
  - **Log file** on the same page names the file yourself, with `{date}`, `{time}`, `{session}`, `{host}` and `{folder}` filled in: `{folder}/{host}/{date} {session}.log` gives one file per session a day, in folders like your sessions'. A path that doesn't start at a drive or the root is in the logs folder. With a name of your own, **Add to a log file that is already there** (on by default) keeps what the file holds; off, the file is started again each time. A saved session can name its own log file in its editor.
  - One tab writes a log file at a time: while it does, a second tab that would write the same file gets `name (2).log`, then `name (3).log`. A file in xtermium's own data folder, outside its `logs` folder, can't be a log. A tab whose log file can't be made says so on its first line.
  - A tab's menu also has **Save the screen and scrollback…**, which writes what the terminal holds now to a text file you choose.
  - A tab's menu has **Start logging** and **Stop logging**. Starting makes a new file from the current line on. A tab that is being logged shows a red sheet after its name.
  - Logs are plain text unless you tick **Encrypt logs**: then the file ends in `.xtm` and only xtermium on this computer opens it. **Decrypt a log or screenshot…** on the same page saves a readable copy where you choose.
  - Secrets stay out, each replaced with `[left out]`. A hidden password is never shown, so never saved. The rest goes by its shape:
    - what follows a `password:`, `passphrase:` or `passcode:` prompt on its line
    - the rows of a private key's block (`-----BEGIN … PRIVATE KEY-----`)
    - access tokens of AWS, GitHub, GitLab, Slack, Stripe, Google, OpenAI, Anthropic and npm
    - signed web tokens (JWT), the value of an `Authorization` header, and the password in `scheme://user:password@host`
    - password hashes as `/etc/shadow` and htpasswd keep them
    - the value in `NAME=value` when the name holds `password`, `passwd`, `secret`, `token`, `api_key` or `access_key`
  - **Also leave out of logs** in Settings › Terminal takes your own patterns, one regular expression per line (the Rust `regex` syntax, as in highlight rules). Where a pattern has a group in brackets only the group is left out, so `(?i)mot de passe[^:]*:\s*(\S.*)` covers a French prompt. Applies to tabs you open from now on.
  - A secret with no shape isn't found: a password typed as part of a command (`mysql -psecret`) or printed in the middle of a file is saved like any other text, unless one of your patterns matches it. Plain hex strings (commit ids, checksums) are kept.
  - A path that starts with `~` is in your home folder.
  - Colours are left out and full-screen programs (editors, `top`) aren't saved.
- **Screenshots:** a tab's menu has **Take a screenshot**, for terminals, remote desktops, BMC consoles and websites (websites on Windows only). The PNG goes to the `screenshots` folder of the data folder, named after the time and the tab; Settings › Terminal shows the folder and has **Encrypt screenshots** (off by default). There is no screen recording.

### Open in VS Code

Right-click an SSH, local shell or AI agent tab › Open the folder in VS Code. VS Code's `code` command has to be on your PATH.

- A local folder opens as it is. An SSH session's opens on its host through VS Code's Remote-SSH extension, as the session's user and port. VS Code signs in by itself (keys and agent, or it asks for the password); a jump host or key file has to be in `~/.ssh/config` for it.
- The folder is the shell's, as the shell reports it (see [Files](#files)). Failing that, on a Linux host, xtermium asks over the same connection which folder the shell is in. Otherwise it opens your home folder on the host, or the tab's starting folder.

## Remote desktops

**RDP** and **VNC** open in a tab and split into panes like terminals.

- **RDP** (IronRDP) signs in with NLA (NTLM), and you confirm the server's key the first time. It reconnects by itself after a network drop (a laptop waking up, a router restarting). Typing, <kbd>Ctrl</kbd> and <kbd>Alt</kbd> chords and the mouse go to the desktop; keys held when the tab loses the keyboard are let go there, so none stays stuck. Caps, Num and Scroll Lock follow this computer's, and pasted and typed text arrives intact, accents and AltGr characters included. A desktop larger than its pane is drawn at the pane's own pixels, each the average of the desktop pixels under it, so small text keeps its strokes. A desktop that is connected but sends no picture says so after 5 seconds: GNOME's screen sharing gives a new connection no picture while its screen is locked, until it is unlocked there. An input method on your own computer (Vietnamese Telex, Japanese, a compose key) works in RDP and VNC desktops: what it writes is typed on the desktop, and a letter it corrects afterwards is taken back and typed again.
- **xrdp (Linux):** a session with a password logs straight in, without xrdp's own login screen (with no password saved, that screen comes up). Resizing the tab resizes the Linux desktop and keeps the session.
- **GNOME Remote Login (Linux):** after you sign in at GNOME's login screen, the server hands the connection over to your own session (a server redirection), and xtermium follows it there. It reconnects through RDSTLS and trusts the session only if its certificate is the one the login server named. GNOME's Desktop Sharing, which shares a session already signed in, needs none of this.
- **Sound (RDP):** a remote desktop's sound plays on this computer, through its default speakers or headphones. Settings › Defaults › Remote desktop › Sound chooses where it plays: **Play on this computer** (the default), **Leave on the remote computer** (it plays there, as if you sat at it) or **Off**. The choice applies the next time a session connects. Windows desktops send sound as PCM or AAC, xrdp as PCM; a computer without a sound device stays silent. For the microphone, see Microphone (RDP) below.
- **Shared clipboard (RDP):** copy on one side and paste on the other with <kbd>Ctrl</kbd>+<kbd>C</kbd> and <kbd>Ctrl</kbd>+<kbd>V</kbd>, or the desktop's own Copy and Paste menus.
  - **What crosses:** text and pictures both ways; files and folders from this computer to the desktop; on Windows, files from the desktop to this computer too, pasted in Explorer with its own progress window. A file's bytes cross only as they're read, so a large copy isn't loaded into memory.
  - **Between two desktops (Windows):** files copied on one desktop can be pasted on another desktop in another tab. So can files that another program hands out, such as a mail's attachments.
  - **Text:** plain text only. Formatting (HTML, RTF) stays on the side where it was copied. Line ends follow each system: Windows gets CR LF, Linux and macOS get LF.
  - **Pictures:** they go as a bitmap and as a PNG file, so transparency survives and GNOME's programs can paste them. A PNG copied on a GNOME desktop comes over too.
  - **When it crosses:** this computer's clipboard is offered to the desktop when the desktop's view takes the keyboard, when the desktop connects or reconnects, when you right-click on the desktop, and when you press <kbd>Ctrl</kbd>+<kbd>V</kbd>. Your key press waits until the desktop has the new clipboard, so <kbd>Ctrl</kbd>+<kbd>V</kbd> never pastes the one before. What you copy on the desktop comes over as you copy it.
  - **Emptied here:** if you empty this computer's clipboard (a password manager does), the desktop's copy of it goes too, on Windows. What was copied on the desktop itself stays.
  - **Which way:** Settings › Defaults › Remote desktop › Shared clipboard: Off, To the desktop, From the desktop, or Both ways (the default). It applies at once to desktops already open.
  - **Limits:** text up to 16 MB and pictures up to 60 MB (a 4K screenshot passes, an 8K one doesn't); paths inside a copied folder up to 259 characters. A read the desktop doesn't answer within 60 seconds fails, and the paste stops with an error. Files from the desktop to this computer work on Windows only. Cut works as copy: the original stays.
  - **xrdp:** xrdp 0.9 takes files but not folders, and turns emoji in pasted text into other characters. Newer xrdp versions do better.
  - <kbd>Shift</kbd>+<kbd>Insert</kbd> or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> still types your clipboard's text into the desktop as key presses, for a login screen or a server that shares no clipboard.
- **Drop files on a desktop (RDP):** drag files and folders from Explorer, Finder or your file manager onto an RDP desktop, and they're pasted where you drop them, with the desktop's own progress window.
  - **How:** RDP has no way to drag, so xtermium uses the shared clipboard. It offers only the dropped files, Ctrl+clicks the point you dropped on, then presses <kbd>Ctrl</kbd>+<kbd>V</kbd>. Afterwards your clipboard is offered again, the next time the desktop's view takes the keyboard or you paste.
  - **Where to drop:** on a folder's window or on the desktop's own desktop. The Ctrl+click selects what's under it without opening it. A drop on a program that takes no files does nothing. A drop on a text editor may paste the files' names.
  - **Several desktops on screen:** the one under the pointer takes the drop. A drop on the file panel uploads there, not to the desktop. Desktops in their own window take drops too.
  - **While you drag** over a desktop, its edge lights up and says what a drop does.
  - **Needs** Settings › Defaults › Remote desktop › Shared clipboard set to To the desktop or Both ways. Otherwise the desktop says so while you drag, and the drop does nothing.
  - **Limits:** the same as copying files (above). If the desktop doesn't take the files within 5 seconds, nothing is clicked or pasted, and xtermium says so. On a desktop with a keyboard layout that puts V somewhere else (Dvorak), the paste may not happen. A desktop shared with you in Terminal Co-op takes no drops, and nor do VNC desktops.
  - **The other way:** you can't drag from the desktop out to this computer, because RDP can't carry that. Copy on the desktop and paste here instead (Windows).
- **Windows shortcuts go to the desktop (RDP):** while an RDP desktop has the keyboard, <kbd>Win</kbd> and its chords (<kbd>Win</kbd>+<kbd>E</kbd>, <kbd>Win</kbd>+<kbd>R</kbd>, <kbd>Win</kbd>+<kbd>Tab</kbd>, <kbd>Win</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd>), <kbd>Alt</kbd>+<kbd>Tab</kbd>, <kbd>Alt</kbd>+<kbd>Esc</kbd>, <kbd>Alt</kbd>+<kbd>Space</kbd>, <kbd>Alt</kbd>+<kbd>F4</kbd> and <kbd>Ctrl</kbd>+<kbd>Esc</kbd> act on the desktop, not on this computer. Click anywhere else in xtermium (the sidebar, another pane, Settings) and they are this computer's again. On Windows, <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Del</kbd> and <kbd>Win</kbd>+<kbd>L</kbd> always stay this computer's. On Linux this works on X11 and Wayland: your desktop may ask once whether to allow it (GNOME does, and <kbd>Super</kbd>+<kbd>Esc</kbd> there takes the shortcuts back). On macOS, <kbd>⌘</kbd> is the desktop's Windows key, and <kbd>⌘</kbd>+<kbd>Tab</kbd>, <kbd>⌘</kbd>+<kbd>Space</kbd> and Mission Control's shortcuts go to the desktop too (built for the Mac but not tried on one yet: [tell us](https://github.com/xtermium/xtermium/issues) how it goes). To keep them all here, untick Settings › Defaults › Remote desktop › "The Windows key and system shortcuts … go to the remote desktop".
- **Picture and pointer (RDP):** the picture comes over RDP's graphics pipeline where the server has it, in full colour and with far less data. H.264 video is used when the server sends it and this computer can decode it. Windows and macOS have a decoder built in. Linux needs the library `libopenh264` (Debian and Ubuntu: `libopenh264-8`, `-7` or `-6`; Fedora and Arch: `openh264`), which the `.deb` and `.rpm` recommend. Without it the desktop looks the same, and video takes more data. GNOME sends H.264 only when the remote computer's graphics card can encode it. The desktop's own pointer becomes your pointer over the picture, so it moves without delay. Where the server doesn't send H.264, every core of your computer helps decode the picture; Settings › Defaults, **Processor threads**, sets fewer (0 is all of them; for this device only). A window that draws slower than the desktop changes skips to the latest picture instead of falling behind.
- The file panel opens an RDP host's shared folders (SMB) once the desktop is connected, with the desktop's login, or asks which account (Settings › Defaults, or per session). A session can turn its shared folders off: its settings › Advanced.
- **Ctrl+Alt+Del** goes to a remote desktop (RDP or VNC) as <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>End</kbd>, or from the tab's menu › Send Ctrl+Alt+Del: Windows keeps the real chord for itself.
- **Scaling (RDP):** the desktop draws at the scaling of the screen it is shown on (150% on a dense screen), sharp and as large as here, at connect and when the window moves to a screen scaled otherwise. Settings › Defaults › Remote desktop › Match this screen's scaling turns it off (100%: more room, smaller text). Servers that can't (xrdp) stay at 100%.
- **Share a folder (RDP):** a session's editor › Advanced › Share a folder names a folder of this computer the desktop gets as a drive called xtermium, to read and write, while the session is connected. Nothing outside the folder can be reached through it, and links out of it aren't followed. On xrdp it appears as `~/thinclient_drives/xtermiu` (xrdp cuts the name to seven letters) and needs FUSE on the server; GNOME's screen sharing has no drives. A watched folder shows a change up to a second late.
- **Microphone (RDP):** a session's editor › Advanced › Microphone lets programs on the desktop record from this computer's default microphone. It is opened only while a program there records, and let go of when that stops.
- **Kerberos (RDP):** a session's editor › Advanced › Kerberos names the domain controller (like `dc.corp.example`, port 88 unless another follows a colon) to sign in through, for domains that turned NTLM off. The user is a domain account, `DOMAIN\user` or `user@domain`. If the domain controller can't be reached and the server still takes NTLM, the sign-in goes on with NTLM. Left empty, sessions sign in with NTLM as before.
- **RD Gateway (RDP):** a session's editor › Advanced › RD Gateway names a Remote Desktop Gateway (like `rdgw.example.com`, port 443 unless another follows a colon) the host is reached through, over HTTPS. It is signed in to with the desktop's user and password, and its certificate must be one this computer trusts.
- **Limits (RDP):** what an RDP session doesn't do yet.
  - **Signing in:** a user name and password over NLA, with NTLM or Kerberos (above). Not smart cards or Windows Hello, Restricted Admin or Remote Credential Guard. Kerberos needs its domain controller named (it isn't looked up), and a KDC proxy isn't spoken. An RD Gateway is signed in to with the desktop's own user and password only. The console (admin) session can't be asked for.
  - **Devices:** one folder of this computer can be shared as a drive and the microphone can be passed (both above); no printers, serial ports, smart-card readers, webcams or USB devices on the desktop.
  - **The picture:** one monitor; it always follows the pane's size (no fixed resolution, no 1:1 view). No RemoteApp, no program started in place of the desktop, and TCP only.
  - **Keys:** the server is told this keyboard's layout on Windows only (the language's plain layout: US-International or Dvorak go as US), not this computer's time zone.
  - **Sessions:** sound, the clipboard, the Windows keys and decode threads are set for all sessions in Settings › Defaults, not for one. `.rdp` files can't be imported.
- **VNC** takes a VNC password, remembered if you like (Settings › Saved logins). The desktop follows the pane's size where the server allows it. The desktop's pointer shape becomes your own pointer over the picture, so it moves without waiting for the server.
  - **Clipboard:** text you copy on either side can be pasted on the other, as far as Settings › Defaults › Remote desktop › Shared clipboard allows. Plain VNC carries only unaccented Latin text this way (ASCII).
  - **View only** (in the session's editor): nothing you type, click or copy goes to the desktop, and it keeps its own size.
  - **A Mac** is signed in to with its own account when the session's shared login has a user (Apple Remote Desktop's sign-in); without one, with the VNC password as before.
  - **A desktop that goes away** (the network, the server restarting) is connected to again by itself, up to five times, with the password that worked. While a server has answered but shows nothing yet (a shared desktop may first ask the person sitting at it), the tab says "waiting for the desktop…".
  - **Encrypt with TLS** (in the session's editor): the connection is encrypted and the server is known by its certificate (VeNCrypt's X509 ways: no sign-in, the VNC password, or a shared login's user and password). The first time you're shown the certificate's SHA-256 to trust, as for a BMC, and asked again with both fingerprints if it changes; Settings › Security › Trusted server keys lists them and forgets one. The server must offer it (TigerVNC: `-SecurityTypes X509Vnc` with a certificate). TLS without a certificate (anonymous, which GNOME's built-in VNC offers) isn't spoken. A refused certificate or sign-in ends the tab; it isn't tried again.
  - **JPEG for slow links** (in the session's editor): photos and video come as JPEG (Tight, quality 8 of 9), a little soft until the picture rests. Leave it off on a fast network: text is sharper and takes fewer bytes without it.
  - **Limits (VNC):**
    - **Signing in:** no sign-in, the VNC password, a Mac's account, or TLS with a certificate (above). Not spoken: TLS without a certificate (GNOME's built-in VNC offers only that, so it can't be connected to), RealVNC's own encryption (RA2), UltraVNC's Windows logon and SASL.
    - **A GNOME desktop** is reached over RDP, or over VNC with TigerVNC's `w0vncserver`. That server asks the person at the screen to allow every new connection (the tab says "waiting for the desktop…" meanwhile), and stops when sharing is stopped there.
    - **The picture:** ZRLE, Tight (with JPEG if the session asks), TRLE, CopyRect and Raw. Not Hextile, RRE, Zlib or H.264, which some old servers and BMCs only have: those fall back to Raw. A desktop up to 8192 × 8192 pixels.
    - **Clipboard:** text only, and only unaccented Latin text (ASCII) crosses; no pictures or files, and files can't be dropped on a VNC desktop.
    - **Keys and mouse:** the mouse's forward button isn't sent (back is), and Caps, Num and Scroll Lock don't follow this computer's. No sound, and the desktop's bell is ignored.
    - **Reconnecting** is tried five times, 2 to 10 seconds apart, then the tab ends.
    - **View only** drops what an assistant types or clicks there too, without telling it.
- Without TLS, VNC isn't encrypted, and every connection says so over the desktop, unless it goes through an SSH gateway or a tunnel's local port.

## Websites and BMC consoles

Browser sessions open in your default browser, or in a tab: Settings › General › Browser › Embedded. A tab uses the system's own browser engine (WebView2 on Windows, WebKit on macOS and Linux), as a native view that follows its pane.

- **Its own cookies:** each website session keeps its own cookies and sign-ins, kept when xtermium restarts, in a profile of its own in the data folder. A deleted session's profile goes at the next start.
- **Private:** BMC consoles and websites that aren't saved browse privately and keep nothing once closed.
- **Kept awake:** pages are kept from timing out, with a mouse move now and then and a quiet request for the page.
- **Through a gateway:** a website can reach internal hosts through its login's SSH gateway.
- **Out of the way:** pages can't reach xtermium itself, and while a dialog or menu is over the tab, the page steps aside so it doesn't cover it.
- **Its icon:** a website session without an icon of its own takes the site's (its favicon) when it's saved or opened; "Website icon" in the session editor fetches it again.

**BMC consoles** open the same way, signed in with the session's login, and show the BMC's own HTML5 console over its page, filling the tab. The vendor picks how the tab signs in and where the console is:

| Vendor | BMCs | Console |
|---|---|---|
| Supermicro | X11 and newer boards (HTML5 iKVM) | the iKVM page, scaled to the tab |
| Dell iDRAC | iDRAC 7 and 8 with Virtual Console › Plug-in Type set to HTML5 | the virtual console; its own port (5900) goes through a local relay that trusts only the BMC's pinned certificate |
| HPE iLO | iLO 4 with firmware 2.70 or newer, iLO 5 | the HTML5 Integrated Remote Console (`/irc.html`) |
| AMI MegaRAC | boards with the MegaRAC SP-X web interface: ASUS ASMB10 and ASMB11 iKVM, Gigabyte, ASRock Rack and others | H5Viewer, its screen scaled to fill the tab and centred |

- The login is filled in once; a refused password shows the form again for you to sign in by hand, and the console still opens afterwards.
- The paste button in the tab's bar types your clipboard into the console as key presses (US layout), paced so the BMC drops none. Automation's `type` and `key` tools and broadcast go the same way.
- A BMC that hands over a Java console (a `.jnlp` file) can't be shown; the tab says what to change on the BMC.
- The BMC's self-signed certificate is trusted on first use, like an SSH host key, and a changed one is asked about with both fingerprints (Settings › Security lists them).

## Files

<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> shows the file panel: SFTP for SSH and VNC tabs, shared folders for RDP tabs (for an AI agent tab, its [session history](AI-agents#session-history) instead). It sits under the tab bar, beside the panes, so the tab bar keeps the window's whole width. Browse, download, upload, copy, move, rename, delete and make folders, with progress bars.

- An SSH tab's panel uses the same connection. A VNC tab's opens an SSH connection of its own to the desktop's host, as its shared login's user, through the login's gateway.
- A panel is named and coloured as its tab is. With several tabs on screen (split panes, broadcast), three panels show at most: the focused pane's and the first others. With more tabs than that, a chip under the panels for each tab picks whose to show.

### Picking files

- A click picks one file or folder. <kbd>Ctrl</kbd>+click (<kbd>Cmd</kbd> on macOS) adds or removes one, <kbd>Shift</kbd>+click picks everything from the last one clicked.
- The arrow keys, <kbd>Home</kbd>, <kbd>End</kbd>, <kbd>Page Up</kbd> and <kbd>Page Down</kbd> move; with <kbd>Shift</kbd> they pick as they go. <kbd>Space</kbd> picks or lets go of the one the keyboard is on. <kbd>Ctrl</kbd>+<kbd>A</kbd> picks all, <kbd>Esc</kbd> lets go.
- Double-click or <kbd>Enter</kbd> opens a folder, or downloads a file. A link to a folder opens the folder.
- What's picked stays picked when the folder is refreshed, and is let go when you open another folder.
- Right-click a file that isn't picked and only it is picked; right-click one that is and the menu acts on all of them.

### Download, copy, move, delete

The menu, and the keys while the list has the keyboard:

| Menu | Keys |
|---|---|
| Download | |
| Cut | <kbd>Ctrl</kbd>+<kbd>X</kbd> |
| Copy | <kbd>Ctrl</kbd>+<kbd>C</kbd> |
| Paste, Paste into this folder | <kbd>Ctrl</kbd>+<kbd>V</kbd> |
| Move to…, Copy to… (type a folder) | |
| Rename | <kbd>F2</kbd> |
| Delete… | <kbd>Delete</kbd> (<kbd>Cmd</kbd>+<kbd>Backspace</kbd> on macOS) |

- **Download** saves files and whole folders, everything in them, to your Downloads folder, one file at a time, never as a zip. A name that's taken there gets a number: `notes (1).txt`.
- **Cut, Copy and Paste** work between the panel's folders and between panels. They use a clipboard of their own, not your computer's. Between two panels (two hosts) a paste always copies: the originals stay.
- **Move** renames on the server. Where the server can't (another share, another disk), xtermium copies, checks every file arrived whole, and only then deletes the original. If anything couldn't be copied, the original stays and the half copy goes.
- **Copy** on an SMB share is done by the server where it can. SFTP copies come through this computer.
- **Delete** asks first and names what goes; <kbd>Enter</kbd> cancels. Folders go with everything in them.
- A name that's taken where things arrive asks: **Keep both** (the new one gets a number), **Replace** (files are overwritten, folders are put together) or **Cancel**. Uploads ask too. A copy into the folder it's from gets a number without asking. Over SFTP, **Replace** first uploads the new file beside the old one (its name ends in `.xtermium-new`), then writes it into the old one. The file keeps its owner, permissions, access lists and links, and a lost connection doesn't cost you the old text. After one, you may find the `.xtermium-new` file there: delete it once you've uploaded again. This needs room for both files on the server. Windows shares (SMB) and Windows servers write over the old file directly.
- A folder can't be copied or moved into itself.
- Jobs run one after another, in the order you gave them; each file or folder you picked has its own line under **Transfers**, with its progress. A file that fails doesn't stop the rest: the line says which failed, and why.

### Drag and drop

- Drop files and folders from your computer on the panel to upload them, folders with everything in them. Dropped on a folder's line they go into that folder, else into the folder the panel shows. The folder they'd go into lights up.
- Drag picked lines onto a folder, or onto the parent folder button, to move them there. Hold <kbd>Ctrl</kbd> (<kbd>Option</kbd> on macOS) to copy instead.
- Drag lines from one panel to another to copy them between the two hosts. <kbd>Esc</kbd> stops a drag.
- Dragging files out of the panel to your computer isn't possible: use Download.

### Links

- A link isn't followed when deleting: the link goes, not what it leads to.
- Downloading, copying or moving a folder copies a link to a file as that file, and leaves out links to folders (the line says how many). A move that would lose them doesn't happen. A link you pick yourself is downloaded or copied as what it leads to.

### Limits

- Folders deeper than 64 levels, or with more than a million files and folders, aren't downloaded, copied or deleted.
- There's no way to stop a job once it runs, other than closing the tab.
- A copy or a fallback move made through this computer keeps the file's permissions on SFTP, not its owner or its time.
- Samba before 4.23 doesn't tell a link from what it leads to. xtermium still never walks through a link to a folder there, but deleting a link to a file on such a server deletes the file it leads to, as Windows' own Explorer would.

The panel follows the shell's folder when the shell reports it (OSC 7), and so does Open in VS Code. fish does by itself; for bash, add this to `~/.bashrc` (for zsh, the same in `precmd`):

```sh
PROMPT_COMMAND='printf "\e]7;file://%s%s\e\\" "$HOSTNAME" "$PWD"'
```

## Tunnels

<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> (Linux: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Y</kbd>) opens the tunnels: **local** (a port here to a host the server reaches), **remote** (a port on the server back to a host you reach) and **dynamic** (a SOCKS5 proxy here). Each shows its traffic live: throughput each way, active and total connections, bytes and the last 60 seconds.

- A tunnel whose connection drops connects again by itself while its local port stays open, waiting 1, 2, 4… up to 30 seconds between tries. Keepalives notice a quiet mobile link within a minute.
- Tunnels can start when xtermium opens, and can go through their login's SSH gateway.
- Stopping a tunnel also ends the connections open through it.
- New tunnels listen on `127.0.0.1`; imported ones keep the address from the file, which is often `0.0.0.0`, reachable from your network: check them.

## Profiles

A profile is a separate xtermium on the same computer, for keeping work, personal and clients apart. Each has its own sessions, workspaces, settings, account, lock, encryption key, recovery passphrase and data folder. Several can be open at once, each in its own window, and switching ends no connection. What you have now is the profile **Default**. Profiles need a build after 0.11.

- **Making one:** Settings › Profiles › New profile takes a name, a colour, a folder (inside xtermium's data folder unless you choose an empty one elsewhere, on another drive say) and a recovery passphrase, which you can also set later. A folder that already holds xtermium's data can be chosen too, and is opened as it is.
- **Switching:** once there are two, the title bar's profile button lists them, and so does the command palette (**Switch to profile**). It brings that profile's window forward, or opens it.
- **At start:** Settings › Profiles › **When xtermium starts, open** picks a profile, or the one used last.
- **From a terminal or a shortcut:** `xtermium --profile Work` opens Work, and `xtermium --profile Work tabs` runs a [command](AI-agents#the-command-line) on it. In a terminal opened inside Work, `xtermium` talks to Work without it. A name that no profile has is an error.
- **Deleting one:** exit it first (its tray menu › Exit, since closing the window can leave it in the tray), then click its trash button and type its name. Its data on this computer and its key are gone for good; what it synced stays in its account. A profile in a folder you chose only leaves the list, unless you tick deleting what xtermium keeps there too. Default can't be deleted.
- **A folder that isn't there** (a drive unplugged, a folder moved): the profile says so, and **Find it…** points it to the new place if you had chosen the folder. xtermium never makes an empty one instead.
- **The same for all:** Start at sign-in and "Open in xtermium" in File Explorer are set in Default. Your `~/.ssh` keys belong to your computer account, so every profile sees them.
- **Updates:** exit the other profiles before **Restart to update**, from their tray menus too: closing the window can leave one running there. xtermium names the ones that still are.
- **Older versions** know nothing of profiles: they open Default and leave the others alone. The list of profiles isn't synced; each profile syncs its own data with its own account.

## Security and backups

- **Encrypted on disk:** everything in your data folder, under a key in your OS keychain. Set a **recovery passphrase** in Settings › Security, or a lost keychain entry means lost data.
- **Lock:** Settings › Security sets a password, a PIN, a passkey or Windows Hello. <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd> locks it now; it can also lock at start and after the minutes you pick. Sessions keep running behind the lock screen.
- **Trust on first use:** you confirm an SSH or RDP server's key the first time (<kbd>Enter</kbd> trusts it, <kbd>Esc</kbd> rejects it; compare the fingerprint first). A changed key is asked about too, with the old and the new fingerprint side by side (<kbd>Enter</kbd> trusts the new one and forgets the old, <kbd>Esc</kbd> refuses); Settings › Security lists and removes trusted keys.
- **Passwords:** "Remember" at a prompt keeps a password on this computer only; Settings › Saved logins lists, changes and forgets them.
- **SSH keys:** Settings › SSH keys lists the key pairs in your keys folder (`~/.ssh` unless you name another there) with their public keys to copy, marks weak and post-quantum ones, and makes new ones, post-quantum by default.
- **Restore points:** Settings › Import and export keeps full copies of everything on this computer: one a day, one before each restore, and any you take. The newest 10 stay.

[[Security]] has the detail: what's stored where, how it's encrypted, the lock and restore points.

## Sync

Sync is part of **Pro**, xtermium's one paid plan, a hosted service ([pricing](https://xtermium.com/pricing)). Without it, a passphrase-protected `.xtermium` export moves sessions by hand. Sync keeps your sessions, folders and workspaces, shared logins, tunnels, snippets, layouts and trusted host keys the same on every computer you sign in on.

- **Only when you tick them** (Settings › Account and sync): your settings, the background every workspace shows, the passwords you chose to remember ("Saved logins and passwords"), and your SSH key pairs ("SSH keys"). Synced SSH keys are only ever added: a computer that already has a key by that name keeps its own, and deleting a key on one computer doesn't delete it on the others. Settings › SSH keys has a sync button and shows when the last sync was.
- **End to end:** it uploads the same encrypted files your data folder holds. The server can't read sessions, hosts, users or tags.
- **Signing in** happens in your browser, with Google, GitHub or Discord, by approving a code xtermium shows; xtermium never sees those credentials. Settings › Account and sync signs in and out.
- **A recovery passphrase comes first.** A new computer opens your data with it; devices never send each other keys.
- **When:** at start and on "Sync now", never on its own otherwise. If only one side changed, its copy replaces the other, so deletions carry over. If both changed, nothing is merged: xtermium shows both sides and you keep one.
- **Versions:** a path set for each system (Sessions, above) needs xtermium 0.11 or newer on every computer you sync; older versions can't read it.
- **When Pro ends** (at the end of the period you paid for, a week after a renewal that failed, or with a refund), the sync server deletes the cloud copy. Every computer keeps its own data and keeps working; a sync then says it needs Pro. Get Pro again and the next sync uploads this computer's data afresh.
- **Deleting your account:** request it on your account page (Manage account in the account button's menu). It is deleted 7 days later, Pro cancelled with it; until then, Cancel on the same page keeps it. Your computers keep their data.

The sync server is proprietary and not in the app's repository; the app talks to it through the open API in [docs/sync.md](https://github.com/xtermium/xtermium/blob/main/docs/sync.md), which also has the format.

## Terminal Co-op

Terminal Co-op is part of Pro. It shares tabs with up to eight other signed-in people, who type and click in them, or only watch. It also opens the tabs running on another computer of yours ([Your own computers](#your-own-computers)). <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> (or Settings › Account and sync) starts a ring.

- **Joining:** give the ring's passcode to the others and say yes as each asks to join. A passcode works for ten minutes; make a new one in the ring's dialog. A ring holds nine people: you and eight more. With more than three, the dialog lists the people instead of drawing them on the ring.
- **Watching only:** as someone asks to join, **Approve** lets them type and click like everyone, and **Watch only** lets them in to see what you share and nothing more: what they type, paste or click never reaches your tabs, and they can't ask for control of a desktop. They still select and copy text they can see, and their pointer shows. Click a person on the ring (or their row in the list) to switch them: **Watch only**, or **Let them type**. Someone you set to watch gives back the desktop they drove. They see "(watching)" after their name, as everyone does, and a message when you switch them. Your own xtermium is what holds a watcher back, so it works whatever the other side runs.
- **Sharing a tab:** right-click one of your tabs › Share with the ring. Every kind of tab can be shared: terminals (AI agent tabs too), remote desktops (RDP or VNC), BMC consoles and, on Windows, websites. A shared tab opens as a tab of its own for the others. A tab that a shared website opens (a pop-up, or a link that opens a new tab, whoever clicks it: you or a guest driving the page) is shared with the ring by itself; right-click it › Stop sharing takes it back.
- **Your own look:** a shared terminal is drawn on each computer with that person's own font, size, zoom and theme. The grid (columns and rows) is the owner's for everyone, since it belongs to the program running in it. So the owner's zoom changes how many columns everyone sees, not anyone's font. Pictures (desktops, websites, consoles) are scaled to each person's pane.
- **Pointers and clicks:** everyone's pointer shows over a shared tab with their picture, and with their name while it moves. A click draws a ring in the clicker's colour where it landed (dashed for the middle and right buttons), so everyone sees who does what. Over a shared website or console, the owner sees the others' pointers and clicks drawn inside the page.
- **Who is who:** each person in the ring wears one colour on every computer: the owner amber, each guest their own from a fixed set (no two guests share one while colours are left). It rings their picture in the Co-op dialog, and their pointer and selection in a shared tab wear it.
- **Your own selection in a shared terminal:** everyone selects on their own. Everyone sees everyone's: each person's highlight shows over the tab in their ring colour (the colour of their pointer), the owner's too. Selecting never changes anyone else's selection. Drag to select, double-click for a word, triple-click for a line, hold Alt for a rectangle. When the program in the tab uses the mouse (htop, vim), a plain drag goes to the program; hold Shift to select instead.
- **Copy and paste in a shared terminal:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> (<kbd>⌘C</kbd>) copies your selection to your own clipboard, and so does finishing a selection if you have copy on select on. <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>, <kbd>Shift</kbd>+<kbd>Insert</kbd> (<kbd>⌘V</kbd>) or a right-click (if you paste with it) pastes from your own clipboard. A paste arrives as a paste, so a shell doesn't run it line by line.
- **Limits:** one paste is at most 128 KB; a longer one is refused with a message. A copy is cut at 512 KB, and xtermium says so.
- **Shared desktops, websites and BMC consoles:** one person drives at a time (a shared [editor tab](#files) works the same way). The owner does until they give a guest control. A guest clicks **Ask for control** on the picture. The owner sees the ask, with **Give control** and **Not now**, over their own desktop, or under a website's address bar (and as a message). The guest with control types, clicks and scrolls; the other guests only watch. The owner takes control back any time with **Take control**, and a guest gives it back with **Give control back**; a guest who leaves the ring loses it. Everyone in the ring is told at each change, as a message and on the desktop's own line ("Sam has control"). Nobody can copy, paste or drop files onto a shared desktop: the owner's xtermium refuses those too, whatever the other side sends. The file panel isn't available for a tab someone shared with you.
- **Picture quality:** Settings › Account and sync › Terminal Co-op › Picture quality sets how the websites and BMC consoles you share look to the others: Low sends 2 pictures a second for slow links, Average (the default) 4, High 8 in full detail. It applies at once to tabs already shared.
- **Never your clipboard:** what someone else copies or pastes uses their own clipboard, never yours, and never goes through broadcast. With a shared RDP desktop, a guest never reaches the shared clipboard itself, but what you copied here and offered to the desktop is on the desktop's clipboard, so a guest you gave control can paste it there. Set Shared clipboard to Off or From the desktop (Settings › Defaults › Remote desktop) before sharing if that matters. While you have xtermium locked, nobody can type into, copy from or paste into your shared tabs.
- **Versions:** these need xtermium 0.11 or newer on both ends: copy and paste, asking for control of a desktop, shared consoles and websites a guest can drive, click rings, rings of more than three people, and watching only. With an older one on the other side, xtermium says so instead; an older guest can't drive a shared desktop at all, and sees no click rings. Asking for control of a shared editor tab needs the build after 0.11 on both ends; an older guest's typing in one is dropped.
- **Ending:** you can take anyone out or end the ring at any time. A ring ends by itself if the owner's Pro does, and a week after it started.
- **A forgotten ring ends by itself:** once you haven't moved the mouse or pressed a key for 2 hours, a ring you started ends, and xtermium tells you why. Settings › Account and sync › Terminal Co-op › End the ring when away sets how long: after 1 hour, 2 hours (the default), 8 hours, 1 day, 3 days, 1 week, or never. A change applies within a minute to a ring that is on. On Windows and macOS any mouse or keyboard input on the computer counts, in any program; on Linux only input in xtermium's own window does. What guests type or click never counts.
- **Private:** what you share goes straight between the computers, end-to-end encrypted. The sync server only introduces them and never sees a keystroke or a screen. When two computers can't reach each other directly, the traffic passes, still encrypted, through xtermium's own relay and no other: a ring whose address names another relay is refused ("The ring's address isn't valid.").

### Your own computers

With Pro, a computer you leave running (your office PC, say) can show its tabs on another computer of yours. Nothing is shared with anyone else. Each computer that may open its tabs is paired with it once, by a code the office PC shows; after that it gets in with nobody at the office PC.

- **On the computer to reach:** Settings › Account and sync › Your computers › **Let your other computers reach this one**. It is off until you turn it on, on that computer: it never arrives with synced settings or a backup. The line under it says whether the computer can be reached now, which of your computers has its tabs open, or why not (no Pro, signed out). xtermium has to be running there and unlocked; its window closed to the tray is fine (Settings › General › Keep running in the tray when the window is closed).
- **Pairing, once per computer:** on the computer to reach, **Pair a computer** (under Paired computers, in the same place) shows a code of eight letters and digits. On the other computer, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> › Your computers lists the computers that can be reached now; **Pair…** beside one asks for that code. A code works for ten minutes, for one computer, and gives out after five wrong tries; **Pair a computer** makes a new one. The code never goes to the sync server. If the computer to reach can't confirm the pairing with the sync server, the other one says so and the same code still works. Eight computers can be paired with one.
- **Opening its tabs:** once paired, the same list offers **Open its tabs**. Every tab that computer runs opens as a tab here, named after it ("OFFICE-PC: htop"), and the ones opened there later too. Type and click in them as if you sat there; its remote desktops, websites and BMC consoles are yours to drive without asking. Closing one here leaves it running there. **Disconnect** in the same dialog closes them all here.
- **On the computer reached,** a message says which computer opened its tabs, and each tab wears the small ring a shared tab does while it is open elsewhere.
- **Removing a pairing:** on the computer to reach, **Remove** beside a paired computer; or from anywhere, on your account page ([account.xtermium.com/account](https://account.xtermium.com/account) › Paired computers), which lists every pairing with when it was made and last used. Removed in the app, that computer is cut off at once; removed on the account page, within a minute, and it can't connect again from that moment. The computer that was removed is told why. Pairing again takes a new code, so it takes someone at the computer to reach. If the sync server is away when you remove one in the app, the account page follows once the server is back and the computer can be reached. If you lose a laptop, remove its pairings on the account page.
- **Forgetting a computer:** on the computer that opens the tabs, the trash button beside a paired computer (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> › Your computers) ends the pairing from that end, after asking. Paired computers that are off are listed too, as "Can't be reached now", so you can forget one you no longer have. It leaves your account page at once, and the other computer's list within a minute. Pairing again takes a new code.
- **Another account on the same computer:** pairings belong to the account they were made with. When a computer that was reachable or paired is used for this with a different account, all its pairings are removed, and a notice says so until you press OK. Going back to the first account doesn't bring them back: pair again, and remove the old entries on that account's page. Signing out and in again to the same account keeps them.
- **What it can't do:** the same as a guest in a ring. Nothing goes to or from a clipboard on a remote desktop, no files, and the reached computer's own shortcuts stay its own. Websites are shown on Windows only. New tabs can't be opened there from here.
- **One thing at a time:** a computer is in a ring or reachable, not both. Starting or joining a ring on the reached computer ends the connection from your other computer; when the ring is over, the computer can be reached again by itself.
- **Locked means unreachable:** while xtermium is locked on the computer to reach (by you, or by its idle lock), it is off the list and a connection that was open ends. If you use the idle lock there, the computer stops being reachable once it locks.
- **Private, and what lets a computer in:** the tabs travel straight between your two computers, end-to-end encrypted, through xtermium's own relay when they can't reach each other directly. Three things have to hold before a tab is shown. The computer is signed in to your account. It holds your account's data key, which only your synced computers have and the sync server never does (a computer you signed in on but never synced, "enter its recovery passphrase to join", is refused: "That computer didn't let this one in."). And it is in the reached computer's own list of paired computers, which only a code typed in from its screen adds to. The server keeps a copy of the pairings for your account page; taking one out of that copy removes the pairing, and nothing the server says can add one. So neither the server, nor someone who got into your account, can open a computer's tabs.
- **Limits:** eight reachable computers per account, eight computers paired with each. A computer whose xtermium was closed leaves the list at once; one that lost power or the network leaves it within three minutes.
- **Versions:** both computers need xtermium 0.11 or newer.
