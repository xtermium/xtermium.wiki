Everything here is in Settings (<kbd>Ctrl</kbd>+<kbd>,</kbd>), whose search finds any setting by what it says. Settings › Appearance › Reset appearance and terminal settings puts the look back as it came, the accent, the broadcast outline and the pane resize step included.

A setting on Settings › Appearance, Terminal or Defaults with more than two values ends its row with a reset button once it differs from its default. Its tooltip names the default, such as "Reset to 14", and a reset puts back only that setting and offers Undo.

A changed default applies to new installs and after a reset. Your saved choices stay.

## Look

Settings › Appearance opens with a small picture of the window over your background (the title bar, the sidebar and the start screen with its logo), which follows the settings below it as you change them:

- **Theme:** System, Dark or Light. The command palette's "Switch between light and dark" flips it.
- **Interface scale:** everything bigger or smaller.
- **Sidebar text size:** the size of the session and folder names in the sidebar alone, 10 to 20 pixels (13 by default); the rows grow with it.
- **Window effect:** None, or Transparent, which comes with one **Opacity** setting (95% by default), the same for the sidebar, the bars and terminals. Menus, dialogs and the command palette stay solid, and a terminal in the other theme's colours (a dark scheme on the light theme, or a light one on dark) stays near solid so its text reads.
- **Accent:** the app's highlight colour. Amber by default, or coral, green, teal, blue or violet, or any colour from the picker.
- **App icon:** any picture (PNG, JPEG, WebP, GIF, SVG or ICO) in place of the xtermium mark, fitted into a square. It shows on the title bar, the start screen, the window, the taskbar and the tray at once; **Use the xtermium mark** goes back. Shortcuts, the Start menu, the program's file and the macOS Dock keep the mark.
- **Logo link:** an `https://` (or `http://`) address; a click on the start screen's logo then opens it in your browser. Empty by default: the logo is just a picture.
- **Corner radius:** how round the corners of the sidebar, the panes, the bars and the dialogs are, 0 to 21 pixels (8 by default); smaller ones inside follow it.
- **Spacing:** the room between the sidebar, the panes and the bars, 0 to 21 pixels (8 by default). At 0 they merge: neighbours share one line, and **Make the corners square too** sets the corner radius to 0 for crisp edges.
- **Sidebars:** **Show the activity bar and your sessions** (on by default). Off, the window is all tabs; the shortcuts and the command palette still open everything.
- **Scroll bars:** **Show scroll bars, in terminals too** (on by default). Off, lists and terminals still scroll by wheel, touchpad and keys.
- **Motion:** **Less motion: things change without gliding or fading**. Menus, dialogs, panels and tabs then appear and move at once; the system's reduce-motion setting does the same.
- **Focused pane:** the ring around the pane you type in glides to the next pane (Animated) or jumps (Static).
- **Broadcast outline:** the style and colour drawn around every terminal that gets your keys while broadcast is on. By default it is Static and matches the status bar's broadcast marker: the accent on both themes. On the light theme the marker is a chip in the accent with dark text. The colours offered are the default (the accent), red, green, cyan, blue and violet, or any colour from the picker; a colour you pick is used on both themes, darkened on the light theme if it is pale.

## Terminal colours

Settings › Terminal › Colours sits under a sample terminal that shows the colours, the font, its size, the line height, the pane padding, the cursor and your highlight rules as you change them. Three families come built in, each with a dark and a light scheme: **xtermium** (Dark, Light), **Solarized** (Dark, Light) and **Catppuccin** (Mocha, Latte). **Dark**, **Light** or **Follows theme** says which of a family's two is used; out of the box it is xtermium, Dark.

To add your own, click **+** and paste its JSON, or a link to it: terminal.sexy's "JSON Scheme" export (a `name`, an `author`, 16 colours in `color`, a `foreground` and a `background`) or a Windows Terminal scheme. A scheme without a name is called "My colours". Your own can be removed again. A terminal that used a scheme xtermium no longer brings shows xtermium Dark.

## Font and cursor

Settings › Terminal › Font and cursor:

- **Family:** the built-in monospace, or any font installed on your system (a Nerd Font, for example).
- **Size**, **Line height** and **Pane padding** (5 px by default).
- **Cursor:** Block, Bar or Underline, and whether it blinks.

Settings › Terminal › Behaviour sets **Scrollback**, how many lines each terminal keeps: 20,000 by default.

To make one tab's text bigger or smaller, press <kbd>Ctrl</kbd>+<kbd>=</kbd> or <kbd>Ctrl</kbd>+<kbd>-</kbd> in it, and <kbd>Ctrl</kbd>+<kbd>0</kbd> to go back.

**Per session:** the session editor sets a font, font size and TERM for one session, and under "Icon, colour and notes" its icon and the colour of its name. "Apply to: all sessions" in Settings › Terminal ignores per-session fonts and colours.

**Icons for sessions and folders:** in the session editor under "Icon, colour and notes", and in a folder's **Edit folder**. There are 42 built in: the session types' own, network and server gear, and some just to tell things apart (rocket, ghost, planet, coffee…). Each is drawn in its session type's colour, so SSH and RDP stay apart whatever icon they have. **Animated** moves it while the pointer is over its row or tab; **Static** keeps it still. Or use a picture of your own: **Image…** takes a file under 512 KB, **Use link** fetches a PNG, GIF or SVG once and keeps it, and both stay under Custom to pick again. Dashboard Icons are no longer offered; one you picked before stays, and so does a built-in icon that has left the list.

## Backgrounds

A picture or an animated shader can sit behind the whole window: the title bar, the activity bar, the sidebar, the tab bar, the terminals and the status bar, and in a tab's own window too. Set it in Settings › Appearance › Background; the picture of the window at the top of the page shows how it looks behind the panels.

- **Nothing, Built-in shaders, or Your own file.** The built-in shaders are Trace (oscilloscope signals), Dots (a board of lamps), Rain (falling glyphs), Isolines (a map's height lines), Scanlines (a picture tube) and Horizon (a ruled plain), all black and white: a tile each, which runs while you point at it. Click tiles to turn them on and off; several on together blend, the brightest at each pixel (the darkest on the light theme), so text reads as well over many as over one.
- **Your own file:** choose **File…**, or paste a link and **Use link**. Pictures can be PNG, JPEG, GIF, WebP or SVG, and **Fit** says how one sits: fill, stretch, fit, tile or centre. Shaders are GLSL: a Shadertoy shader (its `mainImage`) works as it is, or one with its own `main()`; they always fill.
- **Colour** (shaders only): **None** leaves a shader as it is, **Accent** shows it through the interface's accent colour and follows it when you change that, **Custom** through any colour you pick. On the dark theme the shader's light takes the colour, on the light theme its ink. It is kept with the background, so a workspace's own has its own colour.
- **Visibility:** the slider in the sample's corner, 5 to 95% (25% by default). Reset appearance and terminal settings puts it back and keeps the background.
- **Whose:** **Every workspace** is the background all your workspaces show; **This workspace** gives the one you're in its own, shown instead while you're in it. Deleting a workspace deletes its own background. Taking a background away has an Undo.

**Sound:** **Move with what this computer plays** (off by default) lets the shaders react to the music or anything else playing: **Speed** (faster on a hit), **Zoom** (nearer on a hit), **Glow** (brighter on a hit) and **Loudness** (faster when it's loud), each with a check box to turn it off and on and bars for Low, Mid or High. A hit is anything sudden, a drum, a knock or a voice, and moves the shader the moment it sounds. **Sensitivity** (0.25× to 4×) says how small a sound still counts: higher and hats and quiet notes move it too, lower and only the hardest hits. xtermium listens only while a shader is on screen, and never while the window is minimised or hidden; nothing it hears is kept or sent anywhere. How strong the effects are syncs with your settings; listening stays each computer's own choice.

A background stays on this computer unless you tick "Backgrounds" in Settings › Account and sync; then the background of every workspace syncs. A workspace's own never does. A shader xtermium no longer brings, picked alone, goes on showing from the copy kept with the background, as a shader of your own.

## Highlight rules

Settings › Terminal › Highlight rules colours words and addresses in terminal output, which helps when tailing logs. Rules for errors, warnings, successes and IPv4 and IPv6 addresses come built in.

- A rule is a regular expression and a colour. Start it with `(?i)` to ignore case, as in `(?i)timeout`.
- Only text the program printed in the normal colour is coloured; when several rules match, the first one wins.
- On a light terminal, a rule's colour is darkened just enough to read, keeping its hue, so a yellow turns orange.
- **Back to the default rules** restores the built-in ones.

## Shortcuts

Settings › Shortcuts lists every action, with a search field (an action's name or its keys) and **All / Changed / Unchanged** on top. Click one, then press the new keys; <kbd>Backspace</kbd> removes it, <kbd>Esc</kbd> keeps it as it was. **Reset all shortcuts** goes back to these:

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
| Split the pane to the right | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Plus</kbd> | <kbd>⇧⌘+</kbd> |
| Split the pane down | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Minus</kbd> | <kbd>⇧⌘-</kbd> |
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

Some actions start without keys, ready for yours: the six layouts, Move tab to a new window, Show or hide the status bar, Shared logins, Import sessions, Export all sessions, Switch between light and dark, Getting started, and Zoom every terminal's text with the mouse wheel. A shortcut that the terminal itself uses, like <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> (<kbd>⌘C</kbd> on macOS), stops reaching the terminal once an action takes it. <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Minus</kbd> is one of those out of the box: it is also how <kbd>Ctrl</kbd>+<kbd>_</kbd> is typed, undo in bash and Emacs, so give **Split the pane down** other keys if you use that. On macOS xtermium's own shortcuts use <kbd>⌘</kbd>, so <kbd>Ctrl</kbd> and <kbd>⌥</kbd> (Option) stay the terminal's. Linux takes Windows' keys, except Tunnels, since GTK keeps <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> for typing a Unicode character.

## Language

Settings › General › Language: English, Arabic (right to left), Chinese (Simplified), Finnish, French, German, Greek, Hindi, Japanese, Norwegian Bokmål, Polish, Spanish and Swedish. Messages from servers and connections stay in English.

## Behaviour

Settings › General:

- Ask before closing a tab that is still connected.
- Keep running in the tray when the window is closed, so tabs and background tasks go on.
- Show only the tabs opened in the workspace in use (the others keep running until you switch back).
- Reopen the tabs that were open when xtermium closed (they start new connections), each in the workspace it was opened in.
- Show the status bar under each pane.
- **Open a new window when xtermium is started again while it runs** (off: starting it again shows the window that's there).
- Start xtermium when you sign in; desktop notifications for a new version or a connection that dropped (off by default).
- Type a command on the start screen and press Enter to run it in a shell, and which shell (**Start screen shell**; empty: Local shell's program).
- Run above the normal process priority (may need administrator rights; turning it off takes a restart).
- **AI agents in this workspace:** a system prompt added to every AI agent session of the workspace you're in ([AI agents](AI-agents#ai-agent-sessions)).
- Open a session with one click; remember which folders are open in the sidebar.

Settings › Terminal: the scrollback's length, copy on select, right-click pastes, trimming whitespace from what you paste, a scroll bar, scrolling to the bottom on output, and how far the keyboard moves a pane's edge.

## custom.css

A `custom.css` in your data folder (`~/.xtermium`) restyles the whole interface. Its tokens and classes are in the app's [ui/app.css](https://github.com/xtermium/xtermium/blob/main/ui/app.css) and [DESIGN.md](https://github.com/xtermium/xtermium/blob/main/DESIGN.md).

It's applied when xtermium starts. When it changed since you last kept it, xtermium tries it for 30 seconds and takes it off again unless you keep it, so a stylesheet that hides the window can't lock you out.
