What xtermium keeps, where, and how it keeps it safe. The short version is in [[Usage]] › Security and backups.

## Your data folder

Everything xtermium keeps lives in one folder, `~/.xtermium` (`%USERPROFILE%\.xtermium` on Windows): settings and sessions, terminal logs, website profiles, the windows' browser data, and what a run needs only while it runs (`temp`, cleared at the next start). Only the data key stays outside, in the OS keychain; macOS keeps the windows' browser data in its own place.

- **Portable:** set `XTERMIUM_HOME` to use another folder, for example next to the portable build on a USB stick.
- **Moving or renaming it:** close xtermium, move the folder, and point `XTERMIUM_HOME` at the new place. On the same computer it opens by itself: the key is kept in the OS keychain under the folder's path and under an id the folder carries (`folder.id`). The folder has to have been opened once by a version after 0.11 before the move; otherwise, and on another computer, xtermium asks for the recovery passphrase.
- **Profiles** ([[Usage#profiles]]): this folder is the Default profile's. Each other one is a data folder of its own, in `profiles/` inside it or where you chose, with the same files, its own key in the OS keychain, its own lock and its own recovery passphrase, so one profile's key opens nothing of another's. They keep data apart, not people: anyone using your computer account can open a profile that has no lock.
- **From an old version:** builds after 0.11 no longer move data over from the old places (`%APPDATA%\xtermium\config`, `~/.config/xtermium` or `~/Library/Application Support/xtermium`), nor read plain-text files, passwords kept in the OS keychain, logins and snippets kept per workspace, or OpenCode, Copilot and Cursor sessions. Run 0.11 once first: it converts all of them.

| File | What's in it |
|---|---|
| `sessions.xtm` | sessions, folders and their tags, logins, tunnels, snippets, saved layouts, workspaces |
| `settings.xtm` | everything in the Settings window, including the default SSH password |
| `known.xtm` | trusted SSH host keys, RDP server keys and BMC certificates |
| `tabs.xtm` | the tabs to reopen |
| `sync.xtm` | where sync stands |
| `agent-log.xtm` | what assistants and scripts did, the newest 2,000 entries; on this computer only, in no export, backup or sync |
| `handoffs.xtm` | [handoffs](AI-agents#handoffs), the notes AI agents leave for the next one; on this computer only, in no export, backup or sync |
| `background.xtm`, `background-<workspace id>.xtm` | your backgrounds: the one every workspace shows, and a workspace's own |
| `automation-cert.xtm` | the MCP server's certificate for the network |
| `restore-points/` | restore points: full backups with the saved logins, the newest 10 |
| `lock.xtm` | the lock: its password and PIN as Argon2id hashes, the passkey's public key, when it locks |
| `logins.xtm` | the passwords you chose to remember |
| `recovery.key` | the data key, sealed under your recovery passphrase |
| `folder.id` | a random id that finds the folder's key in the OS keychain after a move; not a secret |
| `profiles.toml`, `profiles/` | the list of profiles, and their folders. The list isn't encrypted, because it's read before any key: names, colours and folders can be read there |
| `custom.css` | your own stylesheet, if you made one ([[Customization]]) |

## Encryption

Every `.xtm` file is encrypted with XChaCha20-Poly1305 under a random 256-bit data key. The key lives in the OS keychain (Windows Credential Manager, macOS Keychain, Secret Service on Linux), so there's nothing to type day to day.

- **Post-quantum safe:** only symmetric cryptography is used (XChaCha20-Poly1305, and Argon2id for passphrases). Quantum computers threaten public-key schemes; 256-bit symmetric keys stay secure.
- **From plain text:** coming from a version that kept plain text, the first start encrypts the old `sessions.toml`, `settings.toml`, `known_hosts` and `known_rdp`, checks the result and deletes the plain-text files.

## Recovery passphrase

Set one in Settings › Security. On a new computer, after a reinstall, or if the keychain entry is lost, xtermium asks for it and opens everything. Without it, a lost keychain entry means your files can't be read. Changing it takes the current one. Sync needs it first: a new computer opens your data with it, and devices never send each other keys.

## The lock

For stepping away from the computer, Settings › Security sets ways to unlock: a password, a PIN, a passkey (a security key or the computer's own) and Windows Hello (face, fingerprint or Windows' PIN).

- **Locked,** every window shows only the lock screen while your sessions keep running.
- **Agents and scripts wait:** the MCP server and the `xtermium` command line refuse every tool until you unlock ([[AI agents]]).
- **Terminal Co-op waits:** nobody in a ring can type into, copy from or paste into your shared tabs.
- **Your other computers wait:** a computer you let them reach ([[Usage#your-own-computers]]) can't be reached.
- **When:** when xtermium starts, with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd> (<kbd>⇧⌘K</kbd>) or the lock in the title bar (shown once a way to unlock is set), and after the idle minutes you pick.
- Changing the lock takes an unlock first, and wrong passwords and PINs make the next try wait.

## Rules for AI assistants and scripts

Settings › Permissions and each session's editor say whether assistants may act on a host, must ask first, or may only read ([[AI agents#what-assistants-may-do]]). Every tool call goes through one check, after the lock.

Know what it doesn't do:

- **It governs xtermium's tools, not your computer.** An assistant with a terminal of its own, or with a local shell it opened in xtermium, can run `ssh` itself. Leave the default on Ask first, or set Read only, if it shouldn't open local shells.
- **Hosts are compared as they're written.** xtermium doesn't look names up, so `db1.example` and its IP address are two hosts to it, and so is another port. With the default on Ask first or Read only, an address you have no session for starts from that.
- **Allow means allow.** A command you allow can do anything your login can.
- **Going round by remote control:** an assistant allowed to drive a remote desktop or a website drives what's on it.

## Server keys

SSH host keys, RDP server keys and BMC consoles' certificates are confirmed the first time you connect (trust on first use). A changed key is asked about. The dialog says it differs from the one you trusted before, which may be an attack (a man-in-the-middle) or a reinstalled server. It shows both fingerprints (**Trusted before** and **Presented now**) and asks "Trust the new key and forget the old one?". <kbd>Enter</kbd> or **Trust** replaces the old key; <kbd>Esc</kbd> or **Reject** refuses the connection and the old key stays. Compare the fingerprints before you trust. Settings › Security lists the trusted keys and removes them.

### SSH servers' certificates

A server can prove itself with a certificate instead of a key you have to check. xtermium asks for one only where you said whom to trust.

Add the authority in **Settings › Security › Certificate authorities for SSH servers**: its public key (or a whole `@cert-authority` line from a known_hosts file) and the hosts it may vouch for, such as `*.example.com, !old.example.com`.

A server is then trusted without a question only if its certificate:

- is signed by an authority you added for that host,
- is valid today,
- is a server's certificate, and
- names the host you connect to. One that names no host is not accepted.

Otherwise you get the usual question about the server's key, with what is wrong with the certificate. A server whose key you trusted before and that now shows another key is still asked about, even with a good certificate.

Limits: ports aren't part of the patterns, and OpenSSH's revocation lists (KRL) aren't read. Remove the authority to stop trusting it. Authorities are kept in `known.xtm`, encrypted, and travel with account sync and backups as trusted keys do.

## Passwords

- **Remembered passwords:** "Remember" at a prompt keeps a session's password in `logins.xtm`, on this computer only unless you tick "Saved logins and passwords" in Settings › Account and sync. Settings › Saved logins lists, changes and forgets them.
- **Shared logins** are stored encrypted with the sessions, and no export carries them except the passphrase-protected `.xtermium` file.
- **Agents and scripts** never see a password.

## SSH keys

Settings › SSH keys lists the key pairs in your keys folder, with their public keys to copy, and makes new ones, with a passphrase if you like.

- **Keys folder:** `~/.ssh` unless you name another folder at the top of the page. The list, new keys, sync, and SSH sessions without a key of their own all use it. It's a setting of this computer and doesn't sync.
- **New keys** are ML-DSA-44 + Ed25519 by default: a post-quantum hybrid. Few SSH servers accept these yet; where one is refused, a session falls back to your other keys or the password, so make an Ed25519 key too for those servers. Ed25519, ECDSA P-256 and RSA 4096 are in the list as well. Sessions without a key of their own try `id_mldsa44_ed25519` first, then `id_ed25519`, `id_ecdsa` and `id_rsa`.
- **Badges:** a green **Post-quantum** on ML-DSA hybrid keys, an amber **Weak** on RSA keys under 3072 bits (still accepted, below current guidance for keys used past 2030), a red **Crackable** on DSA keys and RSA keys under 2048 bits (breakable today, refused by current OpenSSH: replace them). Other keys show none.
- **Sync** (Pro, off by default: tick "SSH keys" in Settings › Account and sync) carries your key pairs end to end encrypted, as the files are: a key with a passphrase stays protected by it too. A computer only adds the keys it lacks: one it already has by that name is kept, even if it differs, and nothing is deleted.
- xtermium offers post-quantum key exchange first (mlkem768x25519), so a server that supports it (OpenSSH 9.9 and newer) protects the connection against later decryption, whatever kind of key you log in with.

## Restore points and backups

Settings › Import and export keeps full copies of everything (sessions, logins, tunnels, snippets, settings, trusted keys) on this computer: one a day, one before each restore, one before the cloud copy replaces this computer's, and any you take ("Take a restore point"). The newest 10 stay. Restoring one can also replace the cloud copy.

If the sessions or the settings can't be read at the start, xtermium says so and keeps the old file beside the new one (`sessions.xtm.unreadable`, `settings.xtm.unreadable`): nothing is saved over it or synced in its place.

**Back up everything…**, on the same page, writes one `.xtermium` file with all of xtermium's configuration (sessions, folders, shared logins with their passwords, tunnels, snippets, settings and trusted server keys), encrypted with a passphrase of at least 8 characters. **Restore everything** replaces everything here with such a backup. A restore keeps this device's account sign-in and automation token.

## Tunnels on your network

New tunnels listen on `127.0.0.1`. Imported ones keep the bind address from the imported file, which is often `0.0.0.0`, reachable from your network: check them.
