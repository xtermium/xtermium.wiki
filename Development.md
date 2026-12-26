Building xtermium from source, how the code fits together, and the checks a change runs. To contribute, read [CONTRIBUTING.md](https://github.com/xtermium/xtermium/blob/main/CONTRIBUTING.md): changes reach `main` only as pull requests from `feat/` or `fix/` branches. Everyone taking part follows the [Code of Conduct](https://github.com/xtermium/xtermium/blob/main/CODE_OF_CONDUCT.md).

## Requirements

- Rust 1.94 or newer, and Node.js 20.19 or newer (22.12 or newer on 22) with npm.
- On Linux, the WebKitGTK development packages that Tauri needs (see the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/)). Windows 10 and 11 ship WebView2.
- On Windows, long git paths: the WezTerm git dependency has paths longer than 260 characters. If `cargo fetch` fails with `path too long`, run `git config --global core.longpaths true`, or run that one fetch with a `HOME`/`USERPROFILE` whose `.gitconfig` sets it.

## Build and run

```sh
npm install
npm run tauri build
target/release/xtermium
```

`npm run tauri build` does three things:

- builds `xtermium-rdp`, the RDP helper, which is its own crate in `rdp/`
- builds the interface into `dist/`
- compiles the app with the interface inside, and makes the installers in `target/release/bundle` (`msi` and `nsis` on Windows)

The helper ships next to `xtermium` in every build and installer, which is where the app looks for it. Add `-- --no-bundle` to skip the installers.

While working on it, use `npm run tauri dev`. That starts Vite and a debug build that reloads the interface as you edit `ui/`, and rebuilds the Rust side when `src/` changes. For a standalone debug build, use `npm run tauri build -- --debug --no-bundle`.

A plain `cargo build`, `cargo test` or `cargo clippy` needs the helper to have been built once (`npm run rdp`), because Tauri checks the files it bundles. A plain `cargo build` also gives the dev-mode binary, which expects the Vite server on port 1420.

Dependencies are compiled with optimizations even in dev builds, because graphics-heavy sessions crawl without it. The first build therefore takes a few minutes.

## Architecture

The backend is Rust on tokio: WezTerm's VT engine (kitty, sixel and OSC 1337 images), SSH, SFTP, RDP and tunnels. The interface is TypeScript and Svelte 5 in a Tauri window.

The Rust backend owns all state and connections; the interface calls it through Tauri commands. Each terminal tab streams to the interface over its own channel: a frame holds only the rows that changed since the last one (as runs of identically styled cells), the cursor, the title and image placements. Images are sent once, by hash, and decoded by the webview. The interface keeps the screen model and paints it on a canvas. Keys and mouse go back as events, and the backend encodes them for the terminal's current modes. RDP and VNC tabs stream changed areas of the desktop the same way.

| Path | What |
|---|---|
| `src/main.rs` | app state and the Tauri commands, tabs |
| `src/term.rs` | a terminal tab: wezterm-term engine, frame diffing, keyboard and mouse, highlight rules, and its backend (SSH, local PTY, serial or telnet) |
| `src/ssh.rs` | SSH connect and auth, host keys, jump hosts, shell, SFTP channel, tunnels and SOCKS5 |
| `src/telnet.rs` | telnet: option negotiation (window size, terminal type) |
| `src/files.rs` | the file panel: SFTP for SSH and VNC tabs, SMB for RDP tabs, published to the interface as `files` events |
| `src/rdp.rs` | RDP tab: runs `xtermium-rdp`, relays its frames and the interface's input |
| `src/rdp_proto.rs` | stdin/stdout wire format between the app and `xtermium-rdp` |
| `src/vnc.rs` | VNC tab (vnc-rs) |
| `src/web.rs`, `src/kvm/` | website tabs in the system's browser view, and BMC consoles in them |
| `src/broadcast.rs` | broadcast to every ticked tab |
| `src/flow.rs` | running tunnels and their traffic samples |
| `src/settings.rs` | settings and colour schemes |
| `src/config.rs` | sessions, folders and tunnels; trusted server keys; the data key, encrypted reads and writes |
| `src/vault.rs` | encryption: sealed files, recovery key, passphrase-protected exports |
| `src/lock.rs` | the lock |
| `src/snapshot.rs` | restore points |
| `src/formats/` | importing and exporting MobaXterm, mRemoteNG and OpenSSH config files |
| `src/automation.rs`, `src/cli.rs` | the MCP server and the `xtermium` command line |
| `src/agent_mcp.rs` | an AI agent session's MCP servers and skills |
| `src/sync.rs`, `src/coop.rs` | sync and Terminal Co-op (the API is in [docs/sync.md](https://github.com/xtermium/xtermium/blob/main/docs/sync.md)) |
| `src/prompt.rs` | password and confirmation prompts from background tasks (`prompt` events) |
| `ui/App.svelte` | window layout: sidebar, activity bar, tabs and split panes, start screen, prompts (the title bar is `ui/lib/TitleBar.svelte`) |
| `ui/lib/Terminal.svelte` | canvas renderer and input for terminal tabs |
| `ui/lib/Rdp.svelte` | remote desktop view and input |
| `ui/lib/` (others) | sidebar, session editor, file panel, tunnels and flow diagram, settings, about, icons (Boxicons for the interface, our own in `assets/icons/session` for sessions and folders) |
| `rdp/` | `xtermium-rdp`, the RDP helper (IronRDP), with its own `Cargo.lock` because IronRDP and russh pin incompatible pre-release crypto crates |

## Checks

```sh
cargo fmt && cargo clippy --all-targets && cargo test
(cd rdp && cargo fmt && cargo clippy --all-targets)
npm run check
npm test
cargo audit && (cd rdp && cargo audit) && npm audit
```

`cargo fmt --check` already reports differences on `main`: format what you change, not whole files.

The tests include an end-to-end SSH run against an in-process server: host-key prompt, password auth, shell, SFTP and a local tunnel. They also cover the importer, the RDP wire protocol and key scancodes, the SOCKS5 handshake, broadcast key encoding, and highlight rules. `npm run check` type-checks the interface, and `npm test` runs the interface's own tests, among them one that fails when a tracked file carries a home folder with a user name, a private key, a certificate or a known token format (nothing personal or secret is committed; `CONTRIBUTING.md`).

## Workflows

Nothing builds on a pull request or a commit. `nightly.yml` builds `main` each night it has changed, `release.yml` publishes a version when a merge raises it, and `build.yml` builds by hand. `lint.yml` is the one check that runs on a push, and only when the push changes a file under `.github/workflows`: it runs [actionlint](https://github.com/rhysd/actionlint) on the workflow files, because a workflow GitHub can't read starts nothing. `context7.yml` runs after a release, never after a nightly, or by hand with `gh workflow run context7.yml`: it asks [Context7](https://context7.com/xtermium/xtermium) to read the repository and the wiki again, so the docs chat on xtermium.com and AI assistants answer from the released version's docs. It needs the `CONTEXT7_API_KEY` secret and does nothing without it (a fork).

To run the whole pipeline by hand, with `gh` signed in to an account that may start workflows in the xtermium repositories:

```sh
sh scripts/pipeline.sh            # a nightly of main now, then the Scoop, Homebrew and AUR updates
sh scripts/pipeline.sh packages   # only the package updates, winget and Chocolatey included
```

Without it, each package manager's repository picks up a new build at its own hourly check.

## macOS signing

The macOS app is signed with a Developer ID certificate and notarized by Apple when the repository has six secrets. Without them (a fork, a new clone of the project) it is ad-hoc signed, and every workflow still passes. `scripts/apple-env.sh` hands the secrets to the build in `release.yml`, `nightly.yml` and `build.yml`; Tauri then signs both programs, sends the app to Apple and staples the ticket on, and the workflow checks the result with `spctl` and `stapler`.

| Secret | What it is |
|---|---|
| `APPLE_CERTIFICATE` | the Developer ID Application certificate with its private key, a `.p12` file as one line of base64 |
| `APPLE_CERTIFICATE_PASSWORD` | the password the `.p12` was exported with |
| `APPLE_SIGNING_IDENTITY` | the certificate's name, `Developer ID Application: <name> (<team id>)` |
| `APPLE_API_KEY` | an App Store Connect API key's Key ID |
| `APPLE_API_ISSUER` | that key's Issuer ID |
| `APPLE_API_KEY_P8` | the contents of the key's `AuthKey_<Key ID>.p8` file |

The certificate lasts five years and the API key until it is revoked. Only the team's Account Holder can make a Developer ID certificate.

## Security notes

- **`cargo audit`:** these advisories are accepted, with the reasons in `.cargo/audit.toml` and `rdp/.cargo/audit.toml`; anything new fails it.
  - `rsa` "Marvin" timing attack (RUSTSEC-2023-0071): no fix exists, and exposure is low (one signature per login).
  - `lru` unsoundness (RUSTSEC-2026-0253, app only): not reachable here, because the only cache's keys can't panic on drop.
  - `heapless` 0.7 soundness bugs (RUSTSEC-2026-0574 to 0582, RDP helper only): they arrive through IronRDP's smart-card emulation (sspi → winscard → iso7816), which the helper never runs, since it signs in with a password. IronRDP 0.12 is the newest and pins them.
- Unmaintained or unsound deep dependencies (`adler`, `paste`, `proc-macro-error`, and `glib`, which Tauri uses on Linux) show as warnings only.
- The interface runs under a strict content security policy (`tauri.conf.json`), and its only permissions beyond xtermium's own commands are listed in `capabilities/default.json`.
- What users' data looks like on disk, and how it's encrypted: [[Security]]. Reporting a vulnerability: [SECURITY.md](https://github.com/xtermium/xtermium/blob/main/.github/SECURITY.md).

## Third-party notices

Third-party parts keep their own licences, quoted in full in `THIRD-PARTY-NOTICES.txt`. `npm run notices` rewrites it (it needs `cargo install --locked cargo-about --features cli`), and every release build does.
