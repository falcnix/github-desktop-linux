# GitHub Desktop for Linux, v3.7.2

Unofficial Debian/Ubuntu `.deb` build of
[GitHub Desktop `3.7.2`](https://github.com/desktop/desktop/releases/tag/release-3.7.2)
(upstream commit `c8f8c5f2feec88db4ed21510d221a4b9fc8cb9f1`), on Electron
`44.11.2`. Debian package version `3.7.2-1`, architecture `amd64`.

## Install or update

New install, or updating from a version before `3.6.5-2`:

```bash
sudo apt install ./github-desktop_3.7.2-1_amd64.deb
```

Already on `3.6.5-2` (the `v3.6.5-deb2` release)? Start GitHub Desktop and it
updates itself: it downloads this package (about 230 MB), asks for your
password and installs it before opening. On a slow connection that first
download can take several minutes before the window appears; if you would
rather not wait, install the file above by hand instead. From this version on
the download happens in the background while you work.

## Verify

```
SHA-256: 3b39ab6bed426a59869e6d917753c8d6db8b68b34e422384c7a7403005422388
```

```bash
sha256sum -c github-desktop_3.7.2-1_amd64.deb.sha256
```

## What's new

Application changes are upstream's; see the
[upstream release notes](https://github.com/desktop/desktop/releases) for
3.6.6 through 3.7.2. Highlights:

- Several GitHub accounts side by side, on GitHub.com and on the same GitHub
  Enterprise host, with an account picker when cloning and publishing.
- Optional automatic push after each commit.
- No more input delay before committing, fetching, pulling and pushing.
- Better protection against revoked certificate authorities.
- Short-lived tokens for newly signed-in users.
- Git 2.56.1, Git LFS 3.8.1 and Electron 44.11.2.
- Fixes for a crash when Copilot stops unexpectedly, a crash in Git LFS
  progress tracking, SSH host key prompts with newer OpenSSH, and branch,
  remote and tag names that start with a dash.

Packaging changes in this release:

- Updates never hold up the window. When a newer release is out, the app
  opens as usual and downloads it in the background; the download resumes if
  it is interrupted, and the update is installed the next time you start the
  app.
- Starting the app twice, or a sign-in callback or "Open in GitHub Desktop"
  link arriving during an update, no longer disturbs it.
- A failed install (no polkit agent, wrong password, apt error) is retried the
  next day instead of asking for the password at every start.
- `github-desktop-update` installs a newer version right away and accepts
  `--check`.
- Built from upstream's new npm-based build (upstream moved from Yarn to npm
  in 3.7.0).
- The bundled Git's helper programs are symlinks again, as in 3.6.x;
  upstream's 3.7 packaging turned them into about 600 MB of identical copies.
- CI now also checks that the installed app's bundled Git runs and can fetch
  over HTTPS, and publishing refuses a package built from out-of-date
  packaging scripts.

## Credits

All credit for the application goes to the upstream projects:

- [`desktop/desktop`](https://github.com/desktop/desktop): GitHub, Inc. (MIT)
- [`shiftkey/desktop`](https://github.com/shiftkey/desktop): Linux fork (MIT)
- [Electron](https://github.com/electron/electron): runtime (MIT)

This package is community redistribution only and is not affiliated with or
endorsed by GitHub, Inc.
