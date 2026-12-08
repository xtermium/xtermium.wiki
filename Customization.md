Everything here is in Settings (<kbd>Ctrl</kbd>+<kbd>,</kbd>), whose search finds any setting by what it says. Settings › Appearance › Reset appearance and terminal settings puts the look back as it came, the accent, the broadcast outline and the pane resize step included.

A setting on Settings › Appearance, Terminal or Defaults with more than two values ends its row with a reset button once it differs from its default. Its tooltip names the default, such as "Reset to 14", and a reset puts back only that setting and offers Undo.

A new default reaches new installs and people who reset: every save writes all the settings, so what you already have stays.

## Look

Settings › Appearance:

- **Theme:** System, Dark or Light. The command palette's "Switch between light and dark" flips it.
- **Interface scale:** everything bigger or smaller.
- **Sidebar text size:** the size of the session and folder names in the sidebar alone, 10 to 20 pixels (13 by default); the rows grow with it.
- **Window effect:** None, or Transparent, which comes with one **Opacity** setting (95% by default), the same for the sidebar, the bars and terminals. Menus, dialogs and the command palette stay solid, and a terminal in the other theme's colours (a dark scheme on the light theme, or a light one on dark) stays near solid so its text reads.
- **Accent:** the app's highlight colour. Amber by default, a few presets, or any colour.
- **App icon:** any picture (PNG, JPEG, WebP, GIF, SVG or ICO) in place of the xtermium mark, fitted into a square. It shows on the title bar, the start screen, the window, the taskbar and the tray at once; **Use the xtermium mark** goes back. Shortcuts, the Start menu, the program's file and the macOS Dock keep the mark.
- **Logo link:** an `https://` (or `http://`) address; a click on the start screen's logo then opens it in your browser. Empty by default: the logo is just a picture.
- **Focused pane:** the ring around the pane you type in glides to the next pane (Animated) or jumps (Static).
- **Broadcast outline:** the style and colour drawn around every terminal that gets your keys while broadcast is on. By default it is Static and matches the status bar's broadcast marker: the accent on both themes. On the light theme the marker is a chip in the accent with dark text. A colour you pick is used on both, darkened on the light theme if it is pale.

## Terminal colours

Settings › Appearance › Terminal colours. Ten schemes come built in: xtermium Dark, xtermium Light, Dracula, Solarized Dark, Solarized Light, Gruvbox Dark, Nord, One Dark, Tokyo Night and Catppuccin Mocha, plus **Auto**, which follows the theme.

More: **Browse terminal.sexy** searches its catalogue, or **Import** takes a link to a scheme's JSON, or the JSON pasted in: a terminal.sexy export or a Windows Terminal scheme. Imported schemes can be removed again.

## Font and cursor

Settings › Terminal › Font and cursor:

- **Family:** the built-in monospace, or any font installed on your system (a Nerd Font, for example).
- **Size**, **Line height** and **Pane padding** (5 px by default).
- **Cursor:** Block, Bar or Underline, and whether it blinks.

Settings › Terminal › Behaviour sets **Scrollback**, how many lines each terminal keeps: 20,000 by default.

To make one tab's text bigger or smaller, press <kbd>Ctrl</kbd>+<kbd>=</kbd> or <kbd>Ctrl</kbd>+<kbd>-</kbd> in it, and <kbd>Ctrl</kbd>+<kbd>0</kbd> to go back.

**Per session:** the session editor sets a font, font size and TERM for one session, and under "Icon, colour and notes" its icon and the colour of its name. "Apply to: all sessions" in Settings › Terminal ignores per-session fonts and colours.

## Backgrounds

A picture or an animated shader can sit behind the whole window: the title bar, the activity bar, the sidebar, the tab bar, the terminals and the status bar, and in a tab's own window too. It shows through them at the **Strength** you set. Set it in Settings › Appearance › Background. The Strength slider has a reset button back to 25%, with an Undo; Reset appearance and terminal settings puts the strength back too and keeps the picture.

- **Show it in:** **Every workspace** is the background all your workspaces show. **This workspace** gives the workspace you're in its own background, shown instead of that one while you're in it. **Remove** on it goes back to the background of every workspace. Deleting a workspace deletes its own background.
- **Behind the window:** choose **File…**, or paste a link and **Use link**. **Remove** takes it away.
- **Fit:** how a picture sits: fill, stretch, fit, tile or centre. Shaders always fill.
- **Strength:** from 5% to 95%, in steps of 5.

Pictures can be PNG, JPEG, GIF, WebP or SVG. Shaders are GLSL: a Shadertoy shader (its `mainImage`) works as it is, or one with its own `main()`.

A background stays on this computer unless you tick "Backgrounds" in Settings › Account and sync; then the background of every workspace syncs. A workspace's own never does. Before, the terminals, the sidebar and the tab bar each had a background. The sidebar's and the tab bar's are gone, and the terminals' became the window's.

## Highlight rules

Settings › Terminal › Highlight rules colours words and addresses in terminal output, which helps when tailing logs. Rules for errors, warnings, successes and IPv4 and IPv6 addresses come built in.

- A rule is a regular expression and a colour. Start it with `(?i)` to ignore case, as in `(?i)timeout`.
- Only text the program printed in the normal colour is coloured; when several rules match, the first one wins.
- On a light terminal, a rule's colour is darkened just enough to read, keeping its hue, so a yellow turns orange.
- **Back to the default rules** restores the built-in ones.

## Shortcuts

Settings › Shortcuts lists every action. Click one, then press the new keys; <kbd>Backspace</kbd> removes it, <kbd>Esc</kbd> keeps it as it was. **Reset all shortcuts** goes back to these:

| Action | Windows and Linux | macOS |
|---|---|---|
| Command palette | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> | <kbd>⇧⌘P</kbd> |
| Find a session | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> | <kbd>⇧⌘O</kbd> |
| Find in terminal | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> | <kbd>⌘F</kbd> |
| New session | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> | <kbd>⌘N</kbd> |
| Open a local shell | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd> | <kbd>⌘T</kbd> |
| Close tab | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>W</kbd> | <kbd>⌘W</kbd> |
| Reopen closed tab | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> | <kbd>⇧⌘T</kbd> |
| Reconnect tab | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> | <kbd>⇧⌘R</kbd> |
| Duplicate tab | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> | <kbd>⇧⌘D</kbd> |
| Next tab / Previous tab | <kbd>Ctrl</kbd>+<kbd>Tab</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Tab</kbd> | <kbd>⌃Tab</kbd> / <kbd>⌃⇧Tab</kbd> |
| Go to tab 1 … 9 | <kbd>Alt</kbd>+<kbd>1</kbd> … <kbd>Alt</kbd>+<kbd>9</kbd> | <kbd>⌘1</kbd> … <kbd>⌘9</kbd> |
| Focus the next pane | <kbd>F6</kbd> | <kbd>F6</kbd> |
| Focus the pane that way | <kbd>Alt</kbd>+arrows | <kbd>⌥⌘</kbd>+arrows |
| Swap the pane with the one that way | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+arrows | <kbd>⇧⌘</kbd>+arrows |
| Move the pane's edge | <kbd>Alt</kbd>+<kbd>Shift</kbd>+arrows | <kbd>⌃⌘</kbd>+arrows |
| Show or hide the activity bar and sessions | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> | <kbd>⇧⌘B</kbd> |
| Show or hide the sessions | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> | <kbd>⇧⌘L</kbd> |
| Show or hide the file panel | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> | <kbd>⇧⌘E</kbd> |
| Turn broadcast on or off | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd> | <kbd>⇧⌘A</kbd> |
| Switch to the last workspace | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> | none |
| Previous workspace / Next workspace | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>PageUp</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>PageDown</kbd> | <kbd>⇧⌘PageUp</kbd> / <kbd>⇧⌘PageDown</kbd> |
| Tunnels | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> (Linux: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Y</kbd>) | <kbd>⇧⌘U</kbd> |
| Snippets | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> | <kbd>⇧⌘S</kbd> |
| Terminal Co-op | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> | <kbd>⇧⌘G</kbd> |
| Sync the account now | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>J</kbd> | <kbd>⇧⌘J</kbd> |
| Settings | <kbd>Ctrl</kbd>+<kbd>,</kbd> | <kbd>⌘,</kbd> |
| Larger / smaller / default terminal font | <kbd>Ctrl</kbd>+<kbd>=</kbd> / <kbd>Ctrl</kbd>+<kbd>-</kbd> / <kbd>Ctrl</kbd>+<kbd>0</kbd> | <kbd>⌘=</kbd> / <kbd>⌘-</kbd> / <kbd>⌘0</kbd> |
| Zoom the tab's text | <kbd>Ctrl</kbd>+wheel | <kbd>⌘</kbd>+wheel |
| Lock xtermium | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd> | <kbd>⇧⌘K</kbd> |

Some actions start without keys, ready for yours: the five layouts, Move tab to a new window, Show or hide the status bar, Shared logins, Import sessions, Export all sessions, Switch between light and dark, Getting started, and Zoom every terminal's text with the mouse wheel. A shortcut that the terminal itself uses, like <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> (<kbd>⌘C</kbd> on macOS), stops reaching the terminal once an action takes it. On macOS xtermium's own shortcuts use <kbd>⌘</kbd>, so <kbd>Ctrl</kbd> and <kbd>⌥</kbd> (Option) stay the terminal's; Linux takes Windows' keys, except Tunnels, since GTK keeps <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> for typing a Unicode character.

## Language

Settings › General › Language: English, Arabic (right to left), Chinese (Simplified), Finnish, French, German, Greek, Hindi, Japanese, Norwegian Bokmål, Polish, Spanish and Swedish. Messages from servers and connections stay in English.

## Behaviour

Settings › General:

- Ask before closing a tab that is still connected.
- Keep running in the tray when the window is closed, so tabs and background tasks go on.
- Show only the tabs opened in the workspace in use (the others keep running until you switch back).
- Reopen the tabs that were open when xtermium closed (they start new connections), each in the workspace it was opened in.
- Show the status bar under each pane.
- Start xtermium when you sign in; desktop notifications for a new version or a connection that dropped (off by default).
- Type a command on the start screen and press Enter to run it in a shell, and which shell (**Shell for it**; empty: Local shell's program).
- Run above the normal process priority (may need administrator rights; turning it off takes a restart).
- **AI agents in this workspace:** a system prompt added to every AI agent session of the workspace you're in ([AI agents](AI-agents#ai-agent-sessions)).
- Open a session with one click; remember which folders are open in the sidebar.

Settings › Terminal: the scrollback's length, copy on select, right-click pastes, trimming whitespace from what you paste, a scroll bar, scrolling to the bottom on output, and how far the keyboard moves a pane's edge.

## custom.css

A `custom.css` in your data folder (`~/.xtermium`) restyles the whole interface. Its tokens and classes are in the app's [ui/app.css](https://github.com/xtermium/xtermium/blob/main/ui/app.css) and [DESIGN.md](https://github.com/xtermium/xtermium/blob/main/DESIGN.md).

It's applied when xtermium starts. When it changed since you last kept it, xtermium tries it for 30 seconds and takes it off again unless you keep it, so a stylesheet that hides the window can't lock you out.
