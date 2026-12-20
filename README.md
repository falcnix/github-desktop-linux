# GitHub Desktop for Linux (`.deb`)

An unofficial Linux build of [GitHub Desktop](https://github.com/desktop/desktop),
packaged as a Debian/Ubuntu `.deb`. The upstream project does not ship official
Linux binaries, so this repository builds the open-source source tree and
distributes the result for Debian-based distributions.

> [!IMPORTANT]
> This is a community redistribution. It is not affiliated with, endorsed by,
> or supported by GitHub, Inc. "GitHub" and "GitHub Desktop" are trademarks of
> GitHub, Inc. All credit for the application itself goes to the upstream
> projects listed under [Credits](#credits).

## Current release

The newest package is always on the
[latest release](https://github.com/falcnix/github-desktop-linux/releases/latest) page. Each release lists the GitHub
Desktop version, the Electron runtime, the exact upstream commit it was built
from and the package's SHA-256 checksum. Packages are `amd64` (x86-64), about
200 MB, and published as release assets rather than committed to the
repository. New upstream versions are released here automatically (see
[How new versions arrive](#how-new-versions-arrive)).

## Install

```bash
# Download the newest package and its checksum into a fresh folder
cd "$(mktemp -d)"
curl -fsSL https://api.github.com/repos/falcnix/github-desktop-linux/releases/latest \
  | grep -oE '"browser_download_url": *"[^"]+_amd64\.deb(\.sha256)?"' \
  | cut -d'"' -f4 | xargs -n1 curl -fLO

# Check it, then install (apt resolves the dependencies)
sha256sum -c github-desktop_*_amd64.deb.sha256
sudo apt install ./github-desktop_*_amd64.deb
```

Or download the `.deb` and `.sha256` from the
[latest release](https://github.com/falcnix/github-desktop-linux/releases/latest) page in your browser and run the last
two commands in the folder you saved them to.

Launch from your application menu, or run `github-desktop` from a terminal.

## Updating an existing install

Check what you have:

```bash
dpkg-query -W github-desktop
```

| Installed version | How to update |
|---|---|
| `3.6.5-2` or newer | Nothing to do: the app updates itself (see [Updates](#updates)). To update right away, run `github-desktop-update`. |
| `3.6.5-1`, `3.5.13~beta1-1`, or older | These versions cannot update themselves. Close GitHub Desktop and run the [Install](#install) commands once; your settings and repositories are kept. From then on updates are automatic. |

> [!NOTE]
> Two older versions need a hand in some cases:
>
> - `3.6.5-2` downloads its first update before the window opens, with a
>   15-minute limit. On connections slower than about 2 Mbit/s it cannot
>   finish, so use the [Install](#install) commands instead.
> - `3.7.2-1` skips the update check when its launcher is given flags (for
>   example `--ozone-platform=wayland` added to the menu entry). If you
>   customised it, run `github-desktop-update` once.
>
> Newer versions download in the background while you work and are not
> affected.

> [!NOTE]
> For pre-release builds the Debian version contains a `~` (for example
> `3.5.13~beta1-1`), but the file is named with a `.` instead
> (`github-desktop_3.5.13.beta1-1_amd64.deb`) because GitHub does not allow
> `~` in release asset names. The installed package version still has the `~`.

## Updates

The app checks for a newer package **every time it starts**:

- When a newer release has been published here, the app opens as usual and
  downloads the new package in the background. The download resumes where it
  left off if it is interrupted.
- The next time you start the app, the downloaded package is verified against
  its published SHA-256 checksum, you are asked for your password (polkit),
  it is installed, and the new version opens.
- If you dismiss the password prompt, that version is not offered again until
  an even newer one appears.
- The check is skipped when GitHub Desktop is already running, and when it is
  opened with a URL or a path (a sign-in callback, an "Open in GitHub Desktop"
  link, or `github-desktop .`), so those are never delayed. Command-line
  flags such as `--ozone-platform=wayland` do not affect it.

```bash
# Check and install right away (also re-offers a version you dismissed)
github-desktop-update

# Only report whether an update is available
github-desktop-update --check

# Turn the startup check off for one launch, or permanently in your shell profile
GITHUB_DESKTOP_NO_UPDATE_CHECK=1 github-desktop
```

The check needs `curl` (a dependency) and, for the prompt and notifications,
`pkexec` and `libnotify-bin` (recommended packages, installed by default with
`apt install`). Without `pkexec` it can only report that an update exists: as a
desktop notification when `libnotify-bin` is installed, otherwise in the
terminal. It never
installs pre-release builds automatically. Downloads are kept in
`~/.cache/github-desktop-linux` until they are installed.

### How new versions arrive

Once a day a GitHub Actions job compares the newest stable upstream GitHub
Desktop release with the newest release here. When upstream is ahead it builds
the new version from source, installs it on a clean Ubuntu machine, checks the
sandbox, launcher, desktop entry and bundled Git, launches the app, and only
then publishes it. Installed copies pick it up the next time they start. If
the build or any check fails, nothing is published and an issue is opened
instead. Upstream pre-releases (betas) are never published automatically.

## Uninstall

```bash
sudo apt remove github-desktop
```

## Requirements and dependencies

Ubuntu 22.04 or newer, Debian 12 or newer, or a derivative (glibc 2.35+).

Pulled in automatically by `apt`: `libgtk-3-0`, `libnotify4`, `libnss3`,
`xdg-utils`, `libatspi2.0-0`, `libdrm2`, `libgbm1`, `libxcb-dri3-0`,
`libsecret-1-0`, `libcurl3-gnutls`, `curl` and a trash handler
(`kde-cli-tools | kde-runtime | trash-cli | libglib2.0-bin | gvfs`).
Recommended: `gnome-keyring` (or another Secret Service provider such as
KWallet) so that sign-in tokens can be stored, `pkexec` and `libnotify-bin`
for the self-updater, and `libasound2`/`pulseaudio`.

## Troubleshooting

- **Signing in with the browser does nothing.** The package registers the
  `x-github-desktop-auth`/`x-github-desktop-dev-auth` URL schemes; if your
  desktop's MIME database was not refreshed, run
  `sudo update-desktop-database` and try again.
- **Blank or garbled window.** Try
  `GITHUB_DESKTOP_DISABLE_HARDWARE_ACCELERATION=1 github-desktop`.
- **Anything else.** Run `github-desktop` from a terminal and include the
  output when opening an issue here. Application bugs belong upstream at
  [`desktop/desktop`](https://github.com/desktop/desktop/issues).

## How this is built

See [docs/BUILD.md](docs/BUILD.md). In short: the
[Build .deb](.github/workflows/build-deb.yml) GitHub Actions workflow checks
out the official [`desktop/desktop`](https://github.com/desktop/desktop) source
at a release tag, runs upstream's own production build, packages the result
with `electron-installer-debian` using the configuration in
[`packaging/`](packaging), installs and launches the package on a clean Ubuntu
runner, and uploads it to a draft release. The same steps run locally with
`scripts/build-deb.sh`. A daily workflow builds, tests and publishes each new
stable upstream version automatically (see
[How new versions arrive](#how-new-versions-arrive)).

## Credits

This project is only packaging and redistribution. The application and its
ecosystem are the work of others:

- [GitHub Desktop (`desktop/desktop`)](https://github.com/desktop/desktop):
  copyright GitHub, Inc. and GitHub Desktop contributors. The entire
  application. Licensed under the
  [MIT License](https://github.com/desktop/desktop/blob/development/LICENSE).
- [GitHub Desktop Linux fork (`shiftkey/desktop`)](https://github.com/shiftkey/desktop):
  by Brendan Forster and contributors, the community effort that made Linux
  builds and packaging of GitHub Desktop possible.
- [Electron](https://github.com/electron/electron): copyright Electron
  contributors / OpenJS Foundation, the application runtime (v44.11.2).
- [`electron-installer-debian`](https://github.com/electron-userland/electron-installer-debian):
  the tool that turns the built app into a `.deb`.

See [CREDITS.md](CREDITS.md) and [NOTICE](NOTICE) for full attribution.

## License

The redistributed software is licensed under the MIT License, preserving the
upstream copyright of GitHub, Inc. and the Electron contributors. The original
files added by this repository (documentation, packaging scripts and metadata)
are also released under MIT. See [LICENSE](LICENSE).
