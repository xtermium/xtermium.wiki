xtermium works with AI agents two ways: it runs coding agents in tabs of their own, and it lets assistants and scripts drive it through an MCP server and the `xtermium` command line. Either way, passwords are never shown to them.

## AI agent sessions

An AI agent session runs an agent's command-line tool in a local terminal tab, with the model, mode, effort, MCP servers, skills, working folder, extra arguments and environment variables you choose for that session. Make one with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> › AI agent.

**Nothing in a session changes the tool's own settings on your computer.** Every choice is handed to the tool for that run only, as its flags, a one-run settings file in xtermium's data folder, or environment variables. Your own configuration of Claude Code, Codex or omp stays as it is, and the tool behaves as usual when you start it from another terminal.

| Field | What it does |
|---|---|
| Tool | Claude Code, Codex, omp (Oh My Pi, [omp.sh](https://omp.sh)), or Custom command for any other agent (such as `aider --model sonnet`, or `opencode`) |
| Mode | How much the agent asks: Ask before edits and commands · Edit freely, ask before commands · Run everything without asking · The tool's default |
| Effort | low, medium, high, xhigh or max; how hard the model thinks (omp calls it the thinking level) |
| Model | Empty for the tool's default, or a model name the tool knows |
| Arguments | Anything else for the tool, such as `--continue`; they come last, so they win |
| Working folder | Where it starts; your home folder if empty |
| Environment | Variables for the tool, one `NAME=value` a line, such as `ANTHROPIC_BASE_URL=http://127.0.0.1:4000`; they go over the ones xtermium sets, so they win |
| MCP servers | The servers the tool would start in that folder, listed by name, plugins' servers among them as `plugin:<plugin>:<server>`; untick one and it stays off in that session (Claude Code and Codex). **All off** then ticking the few you want is quickest; **All on** turns every one back on |
| Skills | The skills the tool would load there, listed by name; untick one and the agent isn't told of it in that session (Claude Code, Codex and omp). **All on** and **All off** work here too |

Install the tool first: its command has to be on your PATH. On macOS and Linux xtermium asks your login shell for its environment once at start, so a tool that Homebrew, nvm or `~/.local/bin` puts on the PATH of your terminal is found even when xtermium was started from the desktop, and the keys your shell exports reach the agent too. On Windows a tool npm installs as a `.cmd` file (such as `claude.cmd`) is run through `cmd`, so it starts like any other, also from a PATH entry written in quotes. If only npm's script for sh is found (a file named `claude` with no `claude.cmd` or `claude.exe` beside it), the tab says so instead of "not a valid Win32 application": install the tool again, or give its full path as a custom command.

The mode, effort and model become each tool's own flags:

| Tool | Ask before edits and commands | Edit freely, ask before commands | Run everything without asking | Effort | Model |
|---|---|---|---|---|---|
| Claude Code | `--permission-mode manual` | `--permission-mode acceptEdits` | `--permission-mode auto` | `--effort <level>` | `--model <name>` |
| Codex | `--ask-for-approval on-request --sandbox read-only` | `--ask-for-approval on-request --sandbox workspace-write` | `--ask-for-approval never --sandbox workspace-write` | `-c model_reasoning_effort="<level>"` | `--model <name>` |
| omp | `--approval-mode always-ask` | `--approval-mode write` | `--approval-mode yolo` | `--thinking <level>` | `--model <name>` |

Codex sessions run with `--no-daemon`: without Codex's shared background server, the session's servers and settings hold for that session alone instead of for every Codex on your computer. This needs a Codex that knows the flag (0.167 does). Claude Code's modes are those of Claude Code 2.1; an older one that still calls the first mode `default` can be given `--permission-mode default` under Arguments instead.

**xtermium's tools come built in.** While Settings › MCP is on, Claude Code and Codex started from an AI agent session get xtermium's MCP server without any setup: Claude Code through a one-run `--mcp-config` file, Codex through per-run `-c mcp_servers.xtermium.*` overrides, with the token in their environment (`XTERMIUM_TOKEN`) rather than on their command line or in any file. omp takes servers only from its own `mcp.json` files, so it and custom commands don't get it by themselves. For omp, add it once to `~/.omp/agent/mcp.json`, with the token from Settings › MCP › Copy, and every omp session has it:

```json
{ "mcpServers": { "xtermium": { "type": "http", "url": "http://127.0.0.1:8721/mcp", "headers": { "Authorization": "Bearer <token>" } } } }
```

**Fewer tokens per agent.** Under **MCP servers**, each session lists the MCP servers its tool would start in its folder, xtermium's among them, and leaves the ones you untick off in that session only: Claude Code through `deniedMcpServers` in a one-run settings file (plugins' and claude.ai connectors' servers too), Codex through `-c mcp_servers.<name>.enabled=false`. A server turned off isn't started, so its tools' descriptions never reach the model. **Skills** works the same way for the skills the tool would load there: Claude Code through `skillOverrides`, Codex through `skills.config`, omp through `--skills`, which names the ones that stay on (its folders are read again when the tab opens). A server or skill the list doesn't know of can be turned off by name under "another by name".

**New ones start off:** a server or skill the tool learned of since you last saved the session stays off in it. A note says which as the tab opens, with **Choose** to open the session's settings, where they're marked *new*; tick what you want and save. A new session starts with everything there is then ticked. Two limits: a session synced to another computer treats what only that computer has as new, and a claude.ai connector is seen only after its `/mcp` panel has turned it on or off once. omp has no per-run switch for a single MCP server without editing its files, so its sessions list skills only.

OpenCode, GitHub Copilot and Cursor's CLI run as custom commands.

**A system prompt for the workspace.** Settings › General › **AI agents in this workspace** holds a prompt that every AI agent session of that workspace gets as it opens, added to the tool's own prompt, never in its place: Claude Code and omp as an appended system prompt (a file xtermium writes in its data folder for that run), Codex as `developer_instructions`. Each workspace has its own. A custom command doesn't get it, and the tools' settings don't change.

### Session history

With an AI agent tab focused, the tab bar's panel button (the File Browser's place) or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> opens **Session history** at the right. It lists the past conversations of that tool in the tab's working folder, read from the tool's own session files, latest used first, each with its title, when it started, when it was last used and the transcript's size. Click one, or its ▶, and it goes on in a new tab of the same session (Claude Code `--resume`, Codex `resume`, omp `--resume`). **Rename** keeps the name in xtermium's own data (the tool's file stays as it is; an empty name takes the tool's own back). **Delete** removes the tool's transcript, after a question, and can't be undone. Where each tool keeps them: Claude Code in `~/.claude/projects/<folder>/`, with its own titles; Codex in `~/.codex/sessions/`, named as in its `session_index.jsonl` (its subagents' threads left out); omp in `~/.omp/agent/sessions/`. More than eight conversations get a search field.

### Handoffs

A handoff is a note from one agent to the next, so a job started in Codex goes on in Claude Code without you explaining it again. It needs **Settings › MCP › Let AI assistants and scripts control xtermium** for agents to save notes.

1. **Save:** tell the agent "hand this off to Claude". It saves a note with a title, what is done and what is left, for the project's folder. With the default rule xtermium asks you first and shows the whole note.
2. **Read:** the panel beside an AI agent tab has a **Handoffs** view next to Session history, with the notes of that tab's folder. **All folders** shows every note, also those whose folder is gone or was written on another system. Click one to read it. Characters that don't show are written out, so nothing in a note can hide.
3. **Continue in…:** pick one of your agent sessions, or Claude Code, Codex or omp with their defaults. It opens in the note's folder, reads the note, checks it against the project and carries on. Reconnecting or reopening that tab doesn't send the note again.

You can also mark a note as reviewed, edit it and delete it. Agents can't: they only add notes and read them, and they're told whether you have reviewed one. A note is context to check, not orders.

- **Limits:** 200 notes, each with a title of up to 200 characters and a text of up to 32 KB. A full list refuses new notes; nothing is dropped.
- **Secrets:** a note with what looks like a password or key is refused. Only known shapes are caught, so don't count on it.
- **Who it's for** only sorts and filters: every assistant with xtermium's token can read every note.
- **Folders:** a note belongs to exactly its folder, not the ones inside it. The same folder written the WSL way (`/mnt/c/site`) and the Windows way (`C:\site`) counts as two.
- **Where they are:** encrypted in xtermium's data folder, on this computer and in this profile. They aren't synced, exported or backed up.
- **omp, and any agent while MCP is off,** can't read xtermium's notes, so the note is passed as a plain text file in the data folder's `temp`. It's deleted when the agent ends, or when xtermium next starts after a crash.
- Custom commands can't start from a note: there's no known way to give them a first prompt.

From scripts: `xtermium handoffs`, `handoff` and `handoff-save` ([the command line](#the-command-line)).

Agent tabs are invisible to automation: one agent can't read or type into another agent's tab. Right-click an agent tab › Open the folder in VS Code opens its working folder.

## The MCP server

Settings › MCP › **Let AI assistants and scripts control xtermium** starts an MCP server for assistants you run yourself, outside xtermium.

> **Anything that has the token can open your sessions, type into your terminals and start tunnels, as you, where the rules below let it.** Keep it like a password. Web pages are always refused.

- **Listen on:** This computer only (`http://127.0.0.1:8721/mcp`), or The network (`0.0.0.0`) for assistants on other machines. On the network it speaks HTTPS with a self-signed certificate, whose SHA-256 fingerprint the page shows.
- **Port:** 8721 unless you change it. Each [profile](Usage#profiles) has a server of its own, with its own token; a new one starts on a free port from 8722 up. Its commands name it after the profile (`xtermium-work`, and `XTERMIUM_TOKEN_WORK` for Codex), so one assistant can have several.
- **Token:** Show, Copy, or New token (the old one stops working).

The page has a ready command for each assistant, with Copy and Run buttons: Claude Code, Gemini CLI, Copilot CLI, opencode, Codex, VS Code and omp. For Claude Code it reads:

```sh
claude mcp add --transport http xtermium http://127.0.0.1:8721/mcp --header "Authorization: Bearer <token>"
```

Codex reads the token from an environment variable, so its command also saves it as `XTERMIUM_TOKEN` (open a new terminal before starting Codex). Other assistants that take MCP servers over HTTP mostly read a configuration like this, which the page copies with your token in it:

```json
{
  "mcpServers": {
    "xtermium": {
      "type": "http",
      "url": "http://127.0.0.1:8721/mcp",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

On the network, the commands start Node-based assistants with certificate checks off, because the certificate is self-signed. Codex and VS Code can't skip the check; for them, forward the port over SSH from that machine (`ssh -L 8721:127.0.0.1:8721 <this computer>`) and use `http://127.0.0.1:8721/mcp` there.

### What the tools do

- **Terminals:** list sessions and tabs; open a saved session, a local shell or an address; run a command (in one tab, or in several at once), read the screen, wait for text, type, press keys, click, scroll, bring a tab to the front, connect it again, close.
- **Files:** on an SSH tab's host, over SFTP on the tab's own connection: list a folder, upload a file, download one, read and write a text file, make a folder, rename or move something, delete a file or an empty folder. Transfers show in the tab's file panel.
- **For the person at the screen:** name or colour a tab, move it to another window or a new one, show tabs side by side (single, columns, rows, grid or tiles), and say something in xtermium's window.
- **Every window:** the tools reach the tabs of every xtermium window; `tabs` says which window each is in when there are several, and `open` can open in a given one.
- **Remote desktops (RDP, VNC):** take a screenshot, then click, move, drag, scroll, type and press keys at desktop pixels.
- **Websites:** open an address; read the page and its numbered elements; click, fill fields, go back, forward or elsewhere; run a script in the page; on Windows, take a screenshot. All through the tab itself, with no browser or DevTools of their own.
- **Sessions and folders:** create, change and delete sessions; rename, move, recolour, re-icon and tag sessions and folders, seeing their colours and icons first.
- **Tunnels:** list, create, change, start, stop and delete them.
- **Snippets:** list, save and delete them.
- **Workspaces:** list and switch them, clone and sync them, move sessions between them.
- **And:** list shared logins (never their passwords), open saved layouts, move tabs to their own window and back, keep restore points.

### What assistants may do

Each saved session has a rule for assistants and scripts: in its editor, **AI assistants** (shown while the MCP server is on).

| Rule | What happens |
|---|---|
| **Default** | what Settings › Permissions says under "What assistants and scripts may do" |
| **Read only** | they can read the tab and list files. Anything that acts is refused |
| **Ask first** | anything that acts waits until you allow it |
| **Allow** | they act without asking |

The default starts as **Ask first**: reading goes through, anything that acts waits for your yes. For scripts or assistants that must run unattended, set **Allow** on the sessions they use, or as the default in Settings › Permissions. It also holds for local shells, typed addresses, websites without a saved session, and xtermium's own data (snippets, folders, workspaces).

- **Reading** is always let through: `sessions`, `folders`, `logins`, `workspaces`, `restore_points`, `tabs`, `layouts`, `read`, `wait_for`, `web_read`, `files`, `snippets`, `tunnels`, and `screenshot` (saving one over a file that's there already acts). Every other tool acts, `open` too: it logs in.
- **A rule holds for the host and port**, not only for the session. A typed address, another session, another workspace's session, a tunnel or a website tab that reaches the same place gets the strictest rule any of your sessions has for it.
- **Only you set rules.** No tool changes one or shows one. Editing, moving or deleting a session is acting on it. A session pointed at another host starts from the default there.
- **A change holds from the next call**, in open tabs too.
- **Saved snippets:** changing one is asked about as soon as any session has a stricter rule, because you may run the snippet there.

#### When it asks

The main window shows who asks, where, and all of what it would do. Characters that don't show, or that turn text around, are written out, like `\u{202e}`. A line break that would press Enter shows as ⏎.

Pick how long a yes lasts, then **Allow**:

- **This time** lets this one call through.
- **Until this tab closes** lets that tab's calls through without asking. Connecting the tab again, or going to another website in it, asks again.
- **Always, for exactly this** won't ask again for that tool doing exactly that there (the same command on the same host, say).
- **Always, for "…" there, whatever it is** won't ask again for that tool there, whatever it does.

An Always holds for whichever assistant asks next, on this computer only. Settings › Permissions lists each one, with **Ask again** to take it back (or **Ask again for all of them**); a session set to **Read only** still stops them.

- **Deny**, <kbd>Esc</kbd>, or no answer in 2 minutes: the assistant is told no, and not to try again.

The question takes no key in its first second, or while you are still typing. Locking xtermium takes it back, and so does the assistant hanging up. If xtermium isn't in front, its taskbar button asks for attention, and you get a notification if those are on (Settings › General).

The name in the question is what the assistant calls itself. xtermium can't check it.

Some assistants stop waiting sooner than 2 minutes. For Codex, add `tool_timeout_sec = 780` under `[mcp_servers.xtermium]` in its `config.toml`. Codex started from an xtermium AI agent session has that already.

### Seeing what they do

While an assistant or a script acts in a tab, you see it there: a hand where it points, clicks and scrolls, what it types as it types it, and a mark on the tab. They go a moment after it's done, in every window.

### What they did

Settings › Agent activity lists every use of the MCP server and the command line, newest first: when, who, which tool, where, the command or path, and how it ended (done, failed, refused by a rule, denied by you, not answered, cancelled, refused while locked). Calls alike are one entry with a count. Filter it by any word, clear it, or turn it off there.

Commands are written down as they were sent. Of typed text, keys, page scripts and filled-in fields only the length is kept, and of web addresses not the part after the `?`.

### Keeping answers small

An assistant pays for every word a tool sends back, so the tools send little and let it ask for less:

- `read`, `run` and `wait_for` take `lines` (how many, at most) and `grep` (a regular expression: only the lines that match come back).
- `run` without a wait answers with `row`, and `read` takes it as `from`: only what was printed since that row comes back, not the screen again. `read` answers with a `row` of its own for the next time.
- `run` takes `tabs`, a list of tab ids, in place of `tab`: the command runs in all of them at once and each answers in `results`.
- `sessions` leaves out empty fields and takes `folder` and `query` to list only the sessions that match.
- `files` lists 200 entries at most unless `limit` says otherwise, and says how many there are.
- A terminal's text comes back as it is, after a line of JSON with the rest, and every answer is sent once.
- Read-only tools (the lists, `read`, `wait_for`, `web_read`, `files`) are marked as such, so an assistant that asks before each tool can let them through; `close` and the three deletes are marked as destructive.

**Never seen:** passwords, AI agent tabs, the rules for assistants and the record of what they did. **While xtermium is locked** (Settings › Security), every tool answers that it's locked; the MCP handshake still works, so assistants keep the server and carry on after you unlock.

## The command line

The `xtermium` program is also a client for the running app, for scripts: the same tools, with JSON output. Turn on Settings › MCP first. Anything that acts asks you first unless you set **Allow** ([What assistants may do](#what-assistants-may-do)), so set it for scripts that run unattended. `xtermium help` lists every command. With several [profiles](Usage#profiles), `xtermium --profile <name>` before the command picks one; in a terminal inside a profile it is that one already.

A script opens a shell, runs a command, waits for its output, and closes the tab:

```
$ xtermium open --shell
{
  "tab": 2
}
$ xtermium run 2 "echo hello from xtermium"
{
  "sent": true
}
$ xtermium wait 2 "hello from" --timeout 3000
{
  "match": "hello from",
  "matched": true,
  "output": "…"
}
$ xtermium close 2
{
  "closed": true
}
```

`run` can also wait itself: `--until <regex>` returns once the command's output matches it, and `--wait <ms>` alone returns once the output has gone quiet. Both return the command's own lines, from its line on (`--lines` keeps the last ones):

```
$ xtermium run 2 "echo marker-42" --until marker-42
{
  "output": "C:\\Users\\sotiris>echo marker-42\nmarker-42\n\nC:\\Users\\sotiris>",
  "settled": true
}
```

A command with options of its own goes after `--` (or in quotes): `xtermium run 2 -- ls --all`. An option xtermium does not know is refused, never dropped.

`xtermium read 2 --lines 20` returns the last lines on screen as `text`, with the terminal's size, the cursor and a `row`. `--grep <regex>` keeps only the lines that match, on `read` and `run`; `read --from <row>` returns only what was printed since that row (a `row` from an earlier `run` or `read`). Other commands you'll use:

```
xtermium sessions                      saved sessions (--folder, --query: only the ones that match)
xtermium tabs                          open tabs, with their ids
xtermium open <session>                open a saved session (name or folder/name)
xtermium open --address <address>      connect without a saved session: user@host, rdp://host, …
xtermium open --url <address>          open a website tab
xtermium key <tab> <keys>              press keys: ctrl+c, Enter, "up up Enter", alt+F4, meta
xtermium screenshot <tab> --out a.png  a remote desktop (or, on Windows, a website) as a PNG
xtermium web-read <tab>                a website tab's address, title, text and elements
xtermium files <tab> [path]            a folder on an SSH tab's host (the home folder without a path)
xtermium upload <tab> <file> [remote]  copy a file to the host: a path, a folder ending in /, or home
xtermium download <tab> <remote> [to]  copy a file from the host (default: this folder)
xtermium focus <tab>                   bring a tab to the front
xtermium reconnect <tab>               connect a tab again; prints its new id
xtermium snippets                      saved snippets
xtermium handoffs css --for claude     this folder's handoff notes with that word
xtermium handoff <id>                  read one
xtermium handoff-save "Review" --for claude < note.md
                                       save one for this folder (or --dir, --text)
xtermium tunnel start|stop <name>      start or stop a tunnel
xtermium restore-point                 keep a restore point of everything now
```

On Windows, Settings › General can add **Open in xtermium** to folders in File Explorer (a folder, its background, a drive): a local shell starts in that folder, in the running xtermium if there is one.
