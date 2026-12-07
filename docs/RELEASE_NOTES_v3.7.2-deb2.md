# GitHub Desktop for Linux, v3.7.2-deb2

Packaging re-release of
[GitHub Desktop `3.7.2`](https://github.com/desktop/desktop/releases/tag/release-3.7.2)
(upstream commit `c8f8c5f2feec88db4ed21510d221a4b9fc8cb9f1`), on Electron
`44.11.2`. Debian package version `3.7.2-2`, architecture `amd64`. The
application is the same as in `v3.7.2`.

## Install or update

```bash
sudo apt install ./github-desktop_3.7.2-2_amd64.deb
```

On `3.6.5-2` or newer, just start GitHub Desktop: it updates itself.

## Verify

```
SHA-256: d995088e115385a0632b033bd23ee35f6555ef4e2b82d177c86eedb0187c2f95
```

```bash
sha256sum -c github-desktop_3.7.2-2_amd64.deb.sha256
```

## What changed from 3.7.2-1

- The startup update check now still runs when the launcher is given
  command-line flags (for example `--ozone-platform=wayland` added to the
  menu entry). In 3.7.2-1 any argument turned the check off, so a customised
  launcher would never have received updates. URLs and paths (sign-in
  callbacks, "Open in GitHub Desktop" links, `github-desktop .`) still skip
  it so they open without delay.

## Credits

All credit for the application goes to the upstream projects:

- [`desktop/desktop`](https://github.com/desktop/desktop): GitHub, Inc. (MIT)
- [`shiftkey/desktop`](https://github.com/shiftkey/desktop): Linux fork (MIT)
- [Electron](https://github.com/electron/electron): runtime (MIT)

This package is community redistribution only and is not affiliated with or
endorsed by GitHub, Inc.
