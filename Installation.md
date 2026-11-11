xtermium runs on Windows 10 and 11, on 64-bit Linux and on macOS (Apple silicon and Intel).

## Windows

In PowerShell:

```powershell
irm https://xtermium.com/install.ps1 | iex
```

It downloads the latest release from GitHub, checks it against the sha256 GitHub publishes, and runs the installer silently for your user. To install for every user with the `.msi` instead (it asks for administrator rights), set this first:

```powershell
$env:XTERMIUM_PACKAGE = 'msi'
```

Read [install.ps1](https://xtermium.com/install.ps1) before you run it, if you like: it is short.

**With Scoop:**

```powershell
scoop bucket add xtermium https://github.com/xtermium/scoop
scoop install xtermium/xtermium
```

Scoop keeps your data in its `persist` folder, so updates and reinstalls keep it. `scoop uninstall --purge xtermium` deletes it.

**By hand:** the [latest release](https://github.com/xtermium/xtermium/releases/latest) has three Windows files.

| File | What it is |
|---|---|
| `xtermium_<version>_x64-setup.exe` | The installer, for your user |
| `xtermium_<version>_x64_en-US.msi` | The installer for managed deployment, for every user |
| `xtermium_<version>_x64-portable.zip` | No installer: unzip it anywhere and run `xtermium.exe`. Keep `xtermium-rdp.exe`, the RDP helper, next to it |

## Linux

```sh
curl -fsSL https://xtermium.com/install.sh | sh
```

It picks the package your system installs: the `.deb` where `apt` is, the `.rpm` where `dnf`, `yum` or `zypper` is, and otherwise the AppImage, as `~/.local/bin/xtermium`. Every download is checked against its sha256 before anything is installed; read [install.sh](https://xtermium.com/install.sh) first, if you like. To pick one yourself:

```sh
curl -fsSL https://xtermium.com/install.sh | XTERMIUM_PACKAGE=appimage sh
```

`XTERMIUM_PACKAGE` takes `deb`, `rpm` or `appimage`. The builds are for x64 and need glibc 2.35 or newer: they are built on Ubuntu 22.04. The files are on the [latest release](https://github.com/xtermium/xtermium/releases/latest) too: the `.deb` for Debian and Ubuntu, the `.rpm` for Fedora, RHEL and openSUSE, and the `.AppImage` for any distribution, with no install.

**On Arch Linux, from the AUR:**

```sh
yay -S xtermium-bin
```

[xtermium-bin](https://aur.archlinux.org/packages/xtermium-bin) repackages the release's `.deb`; any AUR helper works, or `git clone https://aur.archlinux.org/xtermium-bin.git`, then `makepkg -si` in it. It follows each release within the hour. Your data stays in `~/.xtermium` through updates and removal.

## macOS

```sh
curl -fsSL https://xtermium.com/install.sh | sh
```

It installs the universal app (Apple silicon and Intel) into Applications. Or download the `.dmg` from the [latest release](https://github.com/xtermium/xtermium/releases/latest) and drag xtermium into Applications.

**With Homebrew:**

```sh
brew tap xtermium/tap
brew trust xtermium/tap
brew install --cask xtermium
```

`brew trust` is Homebrew's own step for a tap that isn't one of its own: it refuses to load a cask from one until you say you trust it. The cask puts the universal app into Applications and the `xtermium` command line on your PATH, and follows each release within the hour (`brew upgrade`). Your data stays in `~/.xtermium` through upgrades and `brew uninstall`; `brew uninstall --zap` deletes it. Until the app is signed, macOS blocks the first open of a Homebrew install as it does a downloaded `.dmg`: Open Anyway, as below.

The macOS app isn't signed or notarized yet: that takes an Apple Developer membership, a yearly fee that waits until community support covers it; sponsoring through [GitHub Sponsors](https://github.com/sponsors/xtonousou) helps pay for it. Until then macOS blocks the first open of a downloaded `.dmg`. Open System Settings › Privacy & Security, scroll to Security, where it says "xtermium" was blocked to protect your Mac, click **Open Anyway** and confirm. The script downloads with curl, which doesn't mark the file as downloaded, so the app it installs shouldn't be blocked. The macOS build is new and hasn't been tried on a Mac yet: if something doesn't work, [open an issue](https://github.com/xtermium/xtermium/issues).

## Checking a download

Every file on a release has its sha256 on the release page and on [xtermium.com](https://xtermium.com/#downloads). The install scripts check it for you and refuse a file that doesn't match. By hand:

```powershell
Get-FileHash .\xtermium_0.2.0_x64-setup.exe -Algorithm SHA256
```

```sh
sha256sum xtermium_0.2.0_amd64.deb
```

## The first start

- **Your data** lives in one folder: `~/.xtermium` (`%USERPROFILE%\.xtermium` on Windows). Set `XTERMIUM_HOME` to use another, for example next to the portable build on a USB stick. Everything in it is encrypted with a key kept in your OS keychain, so there is nothing to type day to day. [[Security]] lists what's in it.
- **Set a recovery passphrase** in Settings › Security. On a new computer, after a reinstall, or if the keychain entry is lost, xtermium asks for it and opens everything. Without it, a lost keychain entry means your data can't be read.
- **Bring your sessions** from another tool in Settings › Import and export › Import sessions…: MobaXterm (`.mxtsessions` or `.ini`), an OpenSSH config, or a `.xtermium` export. From MobaXterm, folders, each session's font, colours and TERM, jump hosts and tunnels come along; stored passwords don't.

Then see [[Usage]].

## Updates

xtermium never updates itself. Settings › About shows the version, the build number and the kind of build, checks GitHub for a newer release (quietly at start, unless you turn off "Tell me when a new version is out") and opens the download for your system. Install it the way you installed the first one, or run `scoop update xtermium`. Your data stays where it is.

Each release on [GitHub](https://github.com/xtermium/xtermium/releases) lists what changed since the one before. Versions follow semantic versioning.

## Nightly builds

Main as it stands, built every night it has changed: what the next release will carry, before it has been used for long. The files are on the [nightly pre-release](https://github.com/xtermium/xtermium/releases/tag/nightly) (the same kinds as a release's, named `xtermium_nightly_…`), and through Scoop on Windows, Homebrew on macOS and the AUR on Arch Linux:

```powershell
scoop bucket add xtermium https://github.com/xtermium/scoop
scoop uninstall xtermium          # the release, if it is installed: your data stays
scoop install xtermium/xtermium-nightly
scoop update xtermium-nightly     # the latest night's build
```

```sh
brew tap xtermium/tap && brew trust xtermium/tap
brew uninstall --cask xtermium    # the release, if it is installed: your data stays
brew install --cask xtermium@nightly
```

```sh
yay -S xtermium-nightly-bin       # asks to remove xtermium-bin, if it is installed: your data stays
```

Each package follows a new nightly build within the hour; until it has, an install can stop on a checksum that no longer matches: try again a little later.

A nightly build installs over the release and opens the same data, so keep a backup you trust (Settings › Import and export › Back up everything…). Settings › About says "nightly" with the commit it was built from, and its update check looks for a later nightly. To go back, install the latest release again.

## Removing it

Uninstall it like any other app (Windows' Installed apps, `apt remove xtermium`, `dnf remove xtermium`, or delete the AppImage). Your data folder stays; delete `~/.xtermium` too to remove everything.

## Building from source

You need Rust 1.91 or newer and Node.js 20 or newer with npm. On Linux, install the WebKitGTK development packages Tauri needs (see the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/)).

```sh
git clone https://github.com/xtermium/xtermium
cd xtermium
npm install
npm run tauri build
```

That builds `xtermium-rdp` (the RDP helper, in `rdp/`), the interface, and the app with the interface inside, then makes the installers in `target/release/bundle`. Add `-- --no-bundle` to skip the installers. The first build takes a few minutes.

On Windows, if `cargo fetch` fails with `path too long`, run this once: a dependency has paths longer than 260 characters.

```sh
git config --global core.longpaths true
```

[[Development]] has the rest: running a debug build, how the code is laid out, and the checks to run before a pull request.
