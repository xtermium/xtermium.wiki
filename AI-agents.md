xtermium works with AI agents two ways: it runs coding agents in tabs of their own, and it lets assistants and scripts drive it through an MCP server and the `xtermium` command line. Either way, passwords are never shown to them.

## AI agent sessions

An AI agent session runs an agent's command-line tool in a local terminal tab. Make one with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> › AI agent.

| Field | What it does |
|---|---|
| Tool | Claude Code, Codex, OpenCode, GitHub Copilot, Cursor CLI, or Custom command (any program, such as `aider --model sonnet`) |
| Mode | How much the agent asks: Ask before edits and commands · Edit freely, ask before commands · Run everything without asking · The tool's default |
| Effort | Claude Code and Codex only: low, medium, high, xhigh or max |
| Model | Empty for the tool's default, or a model name the tool knows |
| Arguments | Anything else for the tool, such as `--continue`; they come last, so they win |
| Working folder | Where it starts; your home folder if empty |

Install the tool first: its command has to be on your PATH. Cursor's CLI installs as the command `agent`.

The mode becomes each tool's own flags:

| Tool | Ask before edits and commands | Edit freely, ask before commands | Run everything without asking |
|---|---|---|---|
| Claude Code | `--permission-mode default` | `--permission-mode acceptEdits` | `--permission-mode auto` |
| Codex | `--ask-for-approval on-request --sandbox read-only` | `--ask-for-approval on-request --sandbox workspace-write` | `--ask-for-approval never --sandbox workspace-write` |
| GitHub Copilot | (its default) | `--allow-tool write` | `--allow-all-tools` |
| Cursor CLI | `--mode ask` | (its default) | `--force` |
| OpenCode | (its default) | (its default) | `--auto` |

**xtermium's tools come built in.** While Settings › MCP is on, Claude Code, Codex, OpenCode and GitHub Copilot started from an AI agent session get xtermium's MCP server without any setup, with the token in their environment rather than on their command line. Cursor's CLI takes servers only from its own `mcp.json` files, so it and custom commands don't. Ask one to check a server, and it can open the session, run commands and read what they print.

**Fewer tokens per agent.** Under **MCP servers**, each session lists the MCP servers its tool would start in its folder, xtermium's among them, and leaves the ones you untick off in that session only, without changing the tool's own settings (Claude Code, Codex, OpenCode and GitHub Copilot; Cursor's CLI has no way to). A server turned off isn't started, so its tools' descriptions never reach the model. **Skills** works the same way for the skills the tool would load there (Claude Code, Codex and OpenCode): one you untick isn't listed to the agent. Turning off what a session doesn't need cuts what its agent spends on every turn.

Agent tabs are invisible to automation: one agent can't read or type into another agent's tab. Right-click an agent tab › Open the folder in VS Code opens its working folder.

## The MCP server

Settings › MCP › **Let AI assistants and scripts control xtermium** starts an MCP server for assistants you run yourself, outside xtermium.

> **Anything that has the token can open your sessions, type into your terminals and start tunnels, as you.** Keep it like a password. Web pages are always refused.

- **Listen on:** This computer only (`http://127.0.0.1:8721/mcp`), or The network (`0.0.0.0`) for assistants on other machines. On the network it speaks HTTPS with a self-signed certificate, whose SHA-256 fingerprint the page shows.
- **Port:** 8721 unless you change it.
- **Token:** Show, Copy, or New token (the old one stops working).

The page has a ready command for each assistant, with Copy and Run buttons: Claude Code, Gemini CLI, Copilot CLI, opencode, Codex and VS Code. For Claude Code it reads:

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

- **Terminals:** list sessions and tabs; open a saved session, a local shell or an address; run a command, read the screen, wait for text, type, press keys, click, scroll, close.
- **Remote desktops (RDP, VNC):** take a screenshot, then click, move, drag, scroll, type and press keys at desktop pixels.
- **Websites:** open an address; read the page and its numbered elements; click, fill fields, go back, forward or elsewhere; run a script in the page; on Windows, take a screenshot. All through the tab itself, with no browser or DevTools of their own.
- **Sessions and folders:** rename, move, recolour and re-icon them, seeing their colours and icons first.
- **Tunnels:** list, start and stop them.
- **Workspaces:** list and switch them, clone and sync them, move sessions between them.
- **And:** list shared logins (never their passwords), open saved layouts, move tabs to their own window and back, keep restore points.

**Never seen:** passwords and AI agent tabs. **While xtermium is locked** (Settings › Security), every tool answers that it's locked; the MCP handshake still works, so assistants keep the server and carry on after you unlock.

## The command line

The `xtermium` program is also a client for the running app, for scripts: the same tools, with JSON output. Turn on Settings › MCP first. `xtermium help` lists every command.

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

`xtermium read 2 --lines 20` returns the last lines on screen as `text`, with the terminal's size and the cursor. Other commands you'll use:

```
xtermium sessions                      saved sessions
xtermium tabs                          open tabs, with their ids
xtermium open <session>                open a saved session (name or folder/name)
xtermium open --address <address>      connect without a saved session: user@host, rdp://host, …
xtermium open --url <address>          open a website tab
xtermium key <tab> <keys>              press keys: ctrl+c, Enter, "up up Enter", alt+F4, meta
xtermium screenshot <tab> --out a.png  a remote desktop (or, on Windows, a website) as a PNG
xtermium web-read <tab>                a website tab's address, title, text and elements
xtermium tunnel start|stop <name>      start or stop a tunnel
xtermium restore-point                 keep a restore point of everything now
```

On Windows, Settings › General can add **Open in xtermium** to folders in File Explorer (a folder, its background, a drive): a local shell starts in that folder, in the running xtermium if there is one.
