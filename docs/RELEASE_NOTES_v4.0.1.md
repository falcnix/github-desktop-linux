# GitHub Desktop for Linux, v4.0.1

Unofficial Debian/Ubuntu `.deb` build of
[GitHub Desktop `4.0.1`](https://github.com/desktop/desktop/releases/tag/release-4.0.1)
(commit `53be01dadf55cbbdd494838c7b3e6492ab86d317`), on Electron `44.11.2`.
Debian package version `4.0.1-1`, architecture `amd64`.

## Install

```bash
sudo apt install ./github-desktop_4.0.1-1_amd64.deb
```

## Verify

```
SHA-256: 5cdd5ad8f6406ee7291e98f5bf5326a60db0d34ee0cd86b2353fa7441861734b
```

```bash
sha256sum -c github-desktop_4.0.1-1_amd64.deb.sha256
```

## Updates

The app checks this repository for a newer package every time it
starts and offers to install it. Set
`GITHUB_DESKTOP_NO_UPDATE_CHECK=1` to turn that off, or run
`github-desktop-update` to check by hand.

## Credits

All credit for the application goes to the upstream projects:

- [`desktop/desktop`](https://github.com/desktop/desktop): GitHub, Inc. (MIT)
- [`shiftkey/desktop`](https://github.com/shiftkey/desktop): Linux fork (MIT)
- [Electron](https://github.com/electron/electron): runtime (MIT)

This package is community redistribution only and is not affiliated with or
endorsed by GitHub, Inc.

<sub>Packaged from falcnix/github-desktop-linux@dd8d12a3253b49c36653d0dd388f3a0d3b268832</sub>

