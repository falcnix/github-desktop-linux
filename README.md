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

## What's in this release

| | |
|---|---|
| Application | GitHub Desktop `3.7.2` |
| Package (download) | `github-desktop_3.7.2-2_amd64.deb` |
| Debian version | `3.7.2-2` |
| Architecture | `amd64` (x86-64) |
| Electron runtime | `44.11.2` |
| Built from | [`desktop/desktop`](https://github.com/desktop/desktop) tag [`release-3.7.2`](https://github.com/desktop/desktop/releases/tag/release-3.7.2) (MIT) |
| License | MIT, see [LICENSE](LICENSE) |

The `.deb` itself is published as a [Release](../../releases) asset rather than
committed to the repository (it is about 200 MB).

## Install

Download `github-desktop_3.7.2-2_amd64.deb` from the
[latest release](../../releases/latest), then:

```bash
# Recommended, resolves dependencies automatically
sudo apt install ./github-desktop_3.7.2-2_amd64.deb

# Or with dpkg (then fix any missing deps)
sudo dpkg -i ./github-desktop_3.7.2-2_amd64.deb
sudo apt-get install -f
```

Launch from your application menu, or run `github-desktop` from a terminal.

## Updating an existing install

Check what you have:

```bash
dpkg-query -W github-desktop
```

| Installed version | How to update |
|---|---|
| `3.7.2-2` | Nothing to do. Future releases arrive on their own (see [Updates](#updates)). |
| `3.7.2-1` | Just start GitHub Desktop. It downloads 3.7.2-2 in the background while you work, then installs it the next time you start the app (it asks for your password). |
| `3.6.5-2` | Just start GitHub Desktop. It downloads 3.7.2-2, asks for your password and installs it before opening. That first download (about 200 MB) happens before the window appears, so on a slow connection you may prefer the manual install below. |
| `3.6.5-1`, `3.5.13~beta1-1`, or anything older | These versions cannot update themselves. Install the new package once by hand (below); after that, updates are automatic. |

Manual update, for any version:

```bash
# Download the package and its checksum
curl -LO https://github.com/falcnix/github-desktop-linux/releases/download/v3.7.2-deb2/github-desktop_3.7.2-2_amd64.deb
curl -LO https://github.com/falcnix/github-desktop-linux/releases/download/v3.7.2-deb2/github-desktop_3.7.2-2_amd64.deb.sha256
sha256sum -c github-desktop_3.7.2-2_amd64.deb.sha256

# Close GitHub Desktop, then install over the old version (settings and
# repositories are kept)
sudo apt install ./github-desktop_3.7.2-2_amd64.deb
```

If you have `3.6.5-2` or newer, `github-desktop-update` does the same thing in
one step.

> [!NOTE]
> For pre-release builds the Debian version contains a `~` (for example
> `3.5.13~beta1-1`), but the file is named with a `.` instead
> (`github-desktop_3.5.13.beta1-1_amd64.deb`) because GitHub does not allow
> `~` in release asset names. The installed package version still has the `~`.

### Verify the download

```bash
sha256sum -c github-desktop_3.7.2-2_amd64.deb.sha256
```

Expected SHA-256:

```
d995088e115385a0632b033bd23ee35f6555ef4e2b82d177c86eedb0187c2f95
```

Checksums for every release are also kept under [`checksums/`](checksums).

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
`apt install`). Without them it only reports that an update exists. It never
installs pre-release builds automatically. Downloads are kept in
`~/.cache/github-desktop-linux` until they are installed.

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
`scripts/build-deb.sh`. A weekly workflow opens an issue when upstream
publishes a newer version than the one shipped here.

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
