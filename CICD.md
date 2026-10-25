# Continuous Integration / Continuous Delivery

openExpress has no CI pipeline configured in this repository (no GitHub Actions
workflows, no Travis, no GitLab CI, no CircleCI). Releases and Flatpak builds are
triggered manually by the maintainer.

This document describes how to build the Flatpak locally / in a CI job, including
the build environment setup.

## Flatpak build

openExpress is **not on Flathub** and will not be, because it uses Garmin's
unofficial interfaces. It is published to a self-hosted Flatpak repo at
`https://flatpak.bojanowski.me/openexpress.flatpakrepo` and can also be installed
offline from a `.flatpak` file.

The Flatpak manifest is:

    packaging/flatpak/io.github.tomaszbojanowski.OpenExpress.yml

### Build environment setup

Flatpak **≥ 1.16** is required. The manifest uses `--device=usb` in its
`finish-args`, which older Flatpak versions reject with:

    error: Unknown device type usb, valid types are: dri, all, kvm, shm

Ubuntu 24.04 (noble) ships Flatpak 1.14.6, which is **too old**. Use a
distribution with Flatpak ≥ 1.16 (e.g. Ubuntu 24.10+, Fedora 41+, or build
Flatpak from source).

#### apt install (Debian/Ubuntu with Flatpak ≥ 1.16)

```bash
sudo apt-get update
sudo apt-get install -y flatpak flatpak-builder
```

Add the Flathub remote (the GNOME runtime/SDK comes from Flathub, not the
openExpress repo):

```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Install the GNOME runtime and SDK used by the manifest (`runtime-version: "50"`):

```bash
sudo flatpak install -y flathub org.gnome.Platform//50 org.gnome.Sdk//50
```

#### System permissions

`flatpak install`/`flatpak-builder --install` without `--user` writes to the
system installation and needs root/sudo. With `--user` it installs to
`~/.var/app` and `~/.local/share/flatpak` and does not need root.

### Build command

Run from the repository root:

```bash
flatpak-builder --user --install --force-clean build-dir \
    packaging/flatpak/io.github.tomaszbojanowski.OpenExpress.yml
```

Flags:
- `--user` — install to the user installation (no root needed)
- `--install` — install the app after a successful build
- `--force-clean` — remove the build directory before starting (clean rebuild)

### What the manifest does

The manifest (`packaging/flatpak/io.github.tomaszbojanowski.OpenExpress.yml`):

1. **7zip module** — builds `7zz` from source (needed for Connect IQ `.ciq`/`.prg`
   archives).
2. **python3-dependencies module** — vendors Python wheels
   (`requests`, `urllib3`, `idna`, `certifi`, `charset-normalizer`, `mutagen`)
   from `files.pythonhosted.org` into the Flatpak prefix with `pip install
   --no-index --no-deps --no-build-isolation`.
3. **openexpress module** — installs the openExpress package from the working tree
   (`pip install --no-index --no-deps --no-build-isolation .`), generates the
   `.desktop` file, and installs icons and metainfo.

Sources are taken from the working tree (`path: ../..`), skipping build artifacts
(`build`, `.flatpak-builder`, `flatpak-build`, `flatpak-repo`, `docs/analiza`,
`testdata`, `_extracted`).

### Run / test the built app

List installed refs:

```bash
flatpak list --user
```

Run the app:

```bash
flatpak run io.github.tomaszbojanowski.OpenExpress
```

Run a CLI subcommand:

```bash
flatpak run io.github.tomaszbojanowski.OpenExpress sync
flatpak run io.github.tomaszbojanowski.OpenExpress info
```

### Installing the published repo (alternative to building)

Instead of building locally, add the maintainer's repo and install from it:

```bash
flatpak remote-add --user --if-not-exists openexpress \
    https://flatpak.bojanowski.me/openexpress.flatpakrepo
flatpak install --user openexpress io.github.tomaszbojanowski.OpenExpress
flatpak update --user
```

### Offline install from a `.flatpak` file

Download `openexpress-<version>.flatpak` and install it (the Flathub remote is
still needed for the GNOME runtime):

```bash
flatpak install --user openexpress-<version>.flatpak
```

### Build artifacts / cleanup

The build creates (and `.gitignore` excludes):

- `.flatpak-builder/`
- `build-dir/` (or whatever build directory you pass)
- `flatpak-build/`
- `flatpak-repo/`
- `*.flatpak`

To force a clean rebuild, delete the build directory or pass `--force-clean`.

### Notes / caveats

- Flatpak < 1.16 refuses `--device=usb`. The project README states this
  explicitly ("Building the Flatpak needs flatpak-builder with Flatpak 1.16 or
  newer").
- The build downloads Python wheels from `files.pythonhosted.org` and 7zip
  source from GitHub, so network access is required during the build.
- Builds run as root inside the Flatpak sandbox; pip emits a
  `--root-user-action` warning which is harmless in this context.
- There is no automated CI for this project; the Flatpak is built and published
  manually.
