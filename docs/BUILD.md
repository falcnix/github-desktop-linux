# Build provenance

This document records how the distributed `.deb` is produced, so the build is
transparent and reproducible.

## Summary

| Field | Value |
|---|---|
| Application | GitHub Desktop, built from [`desktop/desktop`](https://github.com/desktop/desktop) at a `release-*` tag |
| Architecture | `amd64` |
| Packaged by | falcnix &lt;83296245+falcnix@users.noreply.github.com&gt; |
| Format | Debian binary package (`.deb`) |

The notes of each [release](https://github.com/falcnix/github-desktop-linux/releases) record its exact provenance: the
GitHub Desktop and Electron versions, the upstream commit, the packaging commit
of this repository that built it, and the package's SHA-256 checksum. The
package metadata below is what a build from this repository produces (versions
as of `3.7.2-2`).

## How the package is built

Upstream's own `package` script only knows how to package for macOS and
Windows, so this repository adds the Linux packaging step itself. Everything
lives in this repository and is driven by one script:

```
scripts/build-deb.sh          # clone (or reuse) upstream, build, package, verify, checksum
packaging/package-deb.mjs     # electron-installer-debian configuration (metadata, deps, icon, MIME types)
packaging/resources/          # launcher (/usr/bin/github-desktop) and the startup self-updater
packaging/github-desktop.desktop.ejs   # template for the .desktop launcher
.github/workflows/build-deb.yml        # the same script on a clean GitHub Actions runner
.github/workflows/publish-release.yml  # publishes the draft release named in CURRENT_RELEASE
```

The steps are:

1. Check out `desktop/desktop` at the release tag.
2. `npm ci` and `npm run build:prod` with `RELEASE_CHANNEL=production` (or
   `beta`/`test`, derived from the version). Upstream releases before 3.7.0
   used Yarn 1, so for those the script runs `yarn install --frozen-lockfile`
   and `yarn build:prod` instead; it picks whichever lockfile the tree has.
   This is exactly what upstream CI runs; it produces
   `dist/desktop-linux-x64/`, an Electron app directory.
3. Copy the launcher and self-updater from `packaging/resources/` into it:
   `github-desktop` (what `/usr/bin/github-desktop` points at; runs the update
   check, then execs the Electron binary `desktop`), `update-check` and
   `github-desktop-update`.
4. Run [`electron-installer-debian`](https://github.com/electron-userland/electron-installer-debian)
   over that directory. Runtime dependencies for the bundled Electron are
   derived automatically; on top of those the package adds `libcurl3-gnutls`
   (the bundled Git's HTTPS helper links against it) and `curl` (self-update),
   and recommends `gnome-keyring` (credential storage uses libsecret),
   `pkexec` and `libnotify-bin` (self-update prompt and notifications).
5. Verify the result: `chrome-sandbox` is setuid root, the launcher, updater,
   `.desktop` file and icon are present, and write a SHA-256 checksum next to
   the `.deb`.

### Release tags and package revisions

Releases are tagged `v<app version>`, e.g. `v3.7.2` or `v3.7.3-beta1`. When
the same upstream version is re-packaged (a packaging fix, a new launcher),
the Debian revision is bumped with `--revision 2` (or the workflow's
`revision` input) and the release is tagged `v<app version>-deb2`. The
self-updater turns a tag back into a Debian version (`v3.6.5-deb2` is
`3.6.5-2`, `v3.6.6-beta1` is `3.6.6~beta1-1`) and compares it with
`dpkg --compare-versions`, so both kinds of release are picked up by
installed copies. Only stable releases are offered; `releases/latest` never
returns pre-releases.

The GitHub Actions workflow additionally installs the package on a clean
Ubuntu 22.04 runner, launches it under a virtual X server and checks that it
is still running after 20 seconds. When started manually with "Upload the
.deb to a draft GitHub Release" ticked, it also uploads the package to a
draft release for review. Pushes that touch the tooling only run the build
and smoke test.

### Building it yourself

Requirements: `git`, Node and its bundled npm (the version in upstream's
`.node-version`, 24.x at the time of writing; 3.7 needs npm 11.17 or newer),
Yarn 1.x only for upstream releases before 3.7.0, `dpkg-deb`, a C/C++ toolchain, `python3` and
`libsecret-1-dev` (for the native modules).

```bash
git clone https://github.com/falcnix/github-desktop-linux.git
cd github-desktop-linux

# Build a specific upstream release (clones into ./build, output in ./dist)
scripts/build-deb.sh --ref release-4.0.1

# Or package an upstream checkout you already have
scripts/build-deb.sh --src-tree ~/src/desktop --out dist
```

Or run the **Build .deb** workflow from the Actions tab with `upstream_ref`
set to the tag you want. Exact toolchain versions (Node, OS) affect the
bytes of the output, so a rebuild will not be bit-for-bit identical, but the
contents and behaviour are.

### OAuth credentials

GitHub Desktop signs in through a GitHub OAuth app. If
`DESKTOP_OAUTH_CLIENT_ID` / `DESKTOP_OAUTH_CLIENT_SECRET` are not set at
build time, upstream falls back to its development OAuth app. This works,
but it is the same app every community build uses. Set the two repository
secrets to use your own.

### Publishing a release

1. Run the **Build .deb** workflow for the upstream tag. It uploads the
   package to a draft release named after the release tag: `v3.7.2`, or
   `v3.7.2-deb2` when `revision` is 2. That tag is what goes into `CURRENT_RELEASE`.
2. Review the draft, update the docs and `checksums/` in git, write the
   release name into [`CURRENT_RELEASE`](../CURRENT_RELEASE) and push:

   ```bash
   echo v3.7.2 > CURRENT_RELEASE
   git add CURRENT_RELEASE README.md NOTICE CREDITS.md docs checksums
   git commit -m "Release v3.7.2" && git push
   ```

   The **Publish release** workflow publishes the draft, creates the git tag
   at the pushed commit, marks it as the latest release (or a pre-release
   when the version contains a `-`), and refuses to publish a draft that has
   no `.deb` attached. It can also be run manually with a release name.

### Staying current (automatic releases)

The **Check upstream for new releases** workflow runs daily. When the newest
stable `desktop/desktop` release is newer than the newest stable release here,
it dispatches **Build .deb** for that tag with `auto_publish`. The build runs
the full smoke test on a clean runner and, only if everything passes, hands the
draft to **Publish release**, which verifies the package against its checksum,
refuses a draft built from older packaging, and publishes it as the latest
release. Installed copies then update themselves on their next start.

- A failed automatic build opens an issue and publishes nothing.
- A version that already has a release, or a build in progress, is skipped.
- If a draft for the version already exists from an earlier attempt, an issue
  is opened instead so a person can look at it first.
- Set the repository variable `AUTO_RELEASE` to `false` (Settings, Secrets and
  variables, Actions, Variables) to get only the issue, then publish by hand as
  described above.
- Run the workflow by hand with "dry run" ticked to see what it would do.

Scheduled workflows only run from the default branch, so this starts once these
workflows are on `main`.

## Package metadata

Extracted from the `.deb` control file:

```
Package: github-desktop
Version: 3.7.2-2
Section: devel
Priority: optional
Architecture: amd64
Depends: libgtk-3-0, libnotify4, libnss3, xdg-utils, libatspi2.0-0, libdrm2, libgbm1, libxcb-dri3-0, libsecret-1-0, kde-cli-tools | kde-runtime | trash-cli | libglib2.0-bin | gvfs, libcurl3-gnutls, curl
Recommends: libasound2t64 | libasound2 | pulseaudio, gnome-keyring, libnotify-bin, pkexec | policykit-1
Suggests: gnome-keyring, lsb-release
Installed-Size: 673991
Maintainer: falcnix <83296245+falcnix@users.noreply.github.com>
Homepage: https://github.com/desktop/desktop
Description: Simple collaboration from your desktop
 GitHub Desktop is an open source, Electron-based Git client. This is an 
 unofficial community build of the desktop/desktop source tree for Debian-based 
 Linux distributions; it is not affiliated with or supported by GitHub, Inc. 
 Packaging: https://github.com/falcnix/github-desktop-linux
```

The maintainer address above is the one future packages use; packages up to
`3.7.2-2` were built with an older address.

Upstream commit: `c8f8c5f2feec88db4ed21510d221a4b9fc8cb9f1` (tag `release-3.7.2`).
Built by workflow run
[47736411327](https://github.com/falcnix/github-desktop-linux/actions/runs/47736411327)
with Node 24.22.2 on `ubuntu-22.04`.

## Verification

Each release publishes a SHA-256 checksum alongside the `.deb`:

```bash
sha256sum -c github-desktop_3.7.2-2_amd64.deb.sha256
```

Releases published by hand also have their checksum committed under [`checksums/`](../checksums); for automatic releases the release page is the record.
