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

Read [install.ps1](https://xtermium.com/install.ps1) first. It is short.

**With Scoop:**

```powershell
scoop bucket add xtermium https://github.com/xtermium/scoop
scoop install xtermium/xtermium
```

Scoop keeps your data in its `persist` folder, so updates and reinstalls keep it. `scoop uninstall --purge xtermium` deletes it, with every [profile](Usage#profiles) in it.

**With Chocolatey**, in a terminal run as administrator:

```powershell
choco install xtermium
```

The [package](https://community.chocolatey.org/packages/xtermium) downloads the release's `.msi` from GitHub, checks its sha256 and installs it for every user. `choco upgrade xtermium` brings the next release, once Chocolatey has approved it. There is no nightly on Chocolatey: use Scoop for that.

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

It picks the package your system installs: the `.deb` where `apt` is, the `.rpm` where `dnf`, `yum` or `zypper` is, and otherwise the AppImage, as `~/.local/bin/xtermium`. Every download is checked against its sha256 before anything is installed. Read [install.sh](https://xtermium.com/install.sh) first. To pick one yourself:

```sh
curl -fsSL https://xtermium.com/install.sh | XTERMIUM_PACKAGE=appimage sh
```

`XTERMIUM_PACKAGE` takes `deb`, `rpm` or `appimage`. The builds are for x64 and need glibc 2.35 or newer: they are built on Ubuntu 22.04. The files are on the [latest release](https://github.com/xtermium/xtermium/releases/latest) too: the `.deb` for Debian and Ubuntu, the `.rpm` for Fedora, RHEL and openSUSE, and the `.AppImage` for any distribution, with no install.

**From our repository**, on Debian, Ubuntu, Fedora, RHEL and openSUSE, so the system's own updates bring each new version:

```sh
# Debian, Ubuntu
sudo curl -fsSLo /usr/share/keyrings/xtermium.asc https://packages.xtermium.com/xtermium.asc
sudo curl -fsSLo /etc/apt/sources.list.d/xtermium.sources https://packages.xtermium.com/xtermium.sources
sudo apt update && sudo apt install xtermium
```

```sh
# Fedora, RHEL
sudo curl -fsSLo /etc/yum.repos.d/xtermium.repo https://packages.xtermium.com/xtermium.repo
sudo dnf install xtermium
```

```sh
# openSUSE
sudo zypper addrepo https://packages.xtermium.com/xtermium.repo
sudo zypper install xtermium
```

The repository and every package in it are signed with the key `xtermium.asc`, fingerprint `FFF7 7619 E13F CF89 CE73  D163 A4D5 033C 183A 8F39`. It follows each release and nightly build within the hour and keeps the last three versions of each, so `sudo apt install xtermium=<version>` or `sudo dnf install xtermium-<version>` can go back. These are the same x64 packages as on GitHub. A `.deb` or `.rpm` installed from GitHub or by `install.sh` adds no repository.

**On Arch Linux, from the AUR:**

```sh
yay -S xtermium-bin
```

[xtermium-bin](https://aur.archlinux.org/packages/xtermium-bin) repackages the release's `.deb`. Any AUR helper works, or run `git clone https://aur.archlinux.org/xtermium-bin.git`, then `makepkg -si` in it. It follows each release within the hour. Your data stays in `~/.xtermium` through updates and removal.

**Moving backgrounds on X11:** with some graphics drivers, shader and GIF backgrounds froze there and moved a frame per click. xtermium now starts WebKit without its GPU buffers on X11, as `WEBKIT_DISABLE_DMABUF_RENDERER=1` does, which can cost some CPU. If yours ran well before, `WEBKIT_DISABLE_DMABUF_RENDERER=0 xtermium` keeps the buffers. Nothing changes on Wayland.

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

`brew trust` is Homebrew's own step for a tap that isn't one of its own: it refuses to load a cask from one until you say you trust it. The cask puts the universal app into Applications and the `xtermium` command line on your PATH, and follows each release within the hour (`brew upgrade`). Your data stays in `~/.xtermium` through upgrades and `brew uninstall`; `brew uninstall --zap` deletes it, with every [profile](Usage#profiles) in it.

The macOS app is signed with an Apple Developer ID and notarized by Apple, nightly builds included, so it opens like any other Mac app: at most, macOS asks once whether to open an app downloaded from the internet. Found a problem on a Mac? [Open an issue](https://github.com/xtermium/xtermium/issues).

## Checking a download

Every file on a release has its sha256 on the release page and on [xtermium.com](https://xtermium.com/#downloads). The install scripts check it for you and refuse a file that doesn't match. By hand:

```powershell
Get-FileHash .\xtermium_<version>_x64-setup.exe -Algorithm SHA256
```

```sh
sha256sum xtermium_<version>_amd64.deb
```

## The first start

- **Your data** lives in one folder: `~/.xtermium` (`%USERPROFILE%\.xtermium` on Windows). Set `XTERMIUM_HOME` to use another, for example next to the portable build on a USB stick. Everything in it is encrypted with a key kept in your OS keychain, so there is nothing to type day to day. [[Security]] lists what's in it, and how to move it. For several, open side by side, make [profiles](Usage#profiles).
- **Set a recovery passphrase** in Settings › Security. On a new computer, after a reinstall, or if the keychain entry is lost, xtermium asks for it and opens everything. Without it, a lost keychain entry means your data can't be read.
- **Bring your sessions** from another tool in Settings › Import and export › Import sessions…: MobaXterm (`.mxtsessions` or `.ini`), mRemoteNG (`confCons.xml` or an XML export), an OpenSSH config, or a `.xtermium` export. From MobaXterm, folders, each session's font, colours and TERM, jump hosts and tunnels come along; stored passwords don't.

Then see [[Usage]].

## Updates

Settings › About shows the version, the build number and the kind of build. **Check for updates** checks GitHub for a newer release, and it also checks quietly at start, unless you turn off "Tell me when a new version is out". Under it are links to the **Changelog** (the nightly's notes on a nightly build, every release's otherwise), the **Documentation**, **Report a problem**, the **Status** page and the **Website**, then Privacy, Terms and the third-party notices. What it offers when a new version is out depends on how xtermium got there:

- **Installed by xtermium's own installer** (the Windows setup or MSI), the macOS app, or the AppImage: **Update now** downloads the new version, with its progress, then **Restart to update** installs it and starts it again. Only a download signed by xtermium runs, and only one announced as that very version, so nothing older is put over a newer one. Restarting ends the open sessions; what you saved stays.
- **Kept by a package manager** (Scoop, Chocolatey, Homebrew, the AUR, or our apt, dnf or zypper repository): it shows that manager's command to run instead, such as `scoop update xtermium` or `sudo dnf upgrade xtermium`, with a Copy button, so the manager stays in step.
- **Anything else** (the portable zip, a `.deb` or `.rpm` installed by hand, the app run from its disk image): **Get it** opens the download for your system. Install it the way you installed the first one.

Your data stays where it is.

Each release on [GitHub](https://github.com/xtermium/xtermium/releases) lists what changed since the one before. Versions follow semantic versioning.

## Nightly builds

Main as it stands, built every night it has changed: what the next release will carry, before it has been used for long. The files are on the [nightly pre-release](https://github.com/xtermium/xtermium/releases/tag/nightly) (the same kinds as a release's, named `xtermium_nightly_…`, the RPM `xtermium-nightly-1.x86_64.rpm`). You can also get them through Scoop on Windows, Homebrew on macOS, our repository on Debian, Ubuntu, Fedora and openSUSE, and the AUR on Arch Linux:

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
sudo apt install xtermium-nightly # or: sudo dnf install xtermium-nightly, sudo zypper install xtermium-nightly
                                  # replaces xtermium, if it is installed: your data stays
```

```sh
yay -S xtermium-nightly-bin       # asks to remove xtermium-bin, if it is installed: your data stays
```

Each package follows a new nightly build within the hour. Until it has, an install can stop on a checksum that no longer matches: try again a little later.

A nightly build installs over the release and opens the same data, so keep a backup you trust (Settings › Import and export › Back up everything…). Settings › About says "nightly" with the commit it was built from, and its update check looks for a later nightly. To go back, install the latest release again.

## Removing it

Uninstall it like any other app (Windows' Installed apps, `apt remove xtermium`, `dnf remove xtermium`, or delete the AppImage). Your data folder stays; delete `~/.xtermium` too to remove everything, with the profiles in it. A profile in a folder you chose elsewhere has to be deleted there.

## Building from source

You need Rust 1.94 or newer and Node.js 20.19 or newer (22.12 or newer on 22) with npm. On Linux, install the WebKitGTK development packages Tauri needs (see the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/)).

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
