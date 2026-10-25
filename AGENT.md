# AGENT.md — openExpress project context

## Repository overview
- **Path:** `/root/openExpress`
- **Language:** Python 3.11+, GTK, Linux desktop application
- **Purpose:** Unofficial Linux app for Garmin watches: Garmin Connect sync, software updates, maps, Connect IQ apps and music
- **Version:** 0.6.19 (see `pyproject.toml`)
- **License:** GPL-3.0-or-later

## CI / CD status
- **No CI service is configured.** There is no `.github/workflows/` directory, no `.travis.yml`, `.gitlab-ci.yml`, `circle.yml`, `.circleci/config.yml`, or `Jenkinsfile`.
- The `.github/` directory only contains `ISSUE_TEMPLATE/` (bug_report, device_report, feature_request, config.yml).
- Builds and releases are triggered manually by the maintainer (Tomasz Bojanowski).

## Flatpak support
openExpress ships its own Flatpak packaging. It is **not on Flathub** (see README.md line 568: "openExpress is not on Flathub and will not be: it uses Garmin's unofficial interfaces"). It is published to a self-hosted repo instead.

### Manifest
- **File:** `packaging/flatpak/io.github.tomaszbojanowski.OpenExpress.yml`
- **App ID:** `io.github.tomaszbojanowski.OpenExpress`
- **Runtime:** `org.gnome.Platform`
- **SDK:** `org.gnome.Sdk`
- **Runtime version:** `50`
- **Command:** `openexpress`

### Key finish-args (sandbox permissions)
- `--device=usb` — required for direct USB (PTP) to watches like fēnix 8; **needs Flatpak ≥ 1.16** (older versions reject with "Unknown device type usb")
- `--device=dri`, `--share=network`, `--share=ipc`, Wayland/X11 sockets
- `--talk-name=org.gtk.vfs.*`, `--talk-name=org.freedesktop.Flatpak`
- `--filesystem=/run/media`, `--filesystem=/media`, `--filesystem=xdg-download:ro`, `--filesystem=xdg-music:ro`, `--filesystem=xdg-documents/Garmin:create`

### Manifest modules
1. **7zip** — built from source (`7z2604-src.tar.xz`), installs `7zz` binary for Connect IQ archives
2. **python3-dependencies** — vendored pip wheels (`requests`, `urllib3`, `idna`, `certifi`, `charset-normalizer`, `mutagen`) from `files.pythonhosted.org`
3. **openexpress** — installed from working tree via pip; generates `.desktop`, installs icons and metainfo

### Build command (works on Flatpak ≥ 1.16)
```bash
flatpak-builder --user --install --force-clean build-dir \
    packaging/flatpak/io.github.tomaszbojanowski.OpenExpress.yml
```

### Install from published repo (alternative to building)
```bash
flatpak remote-add --user --if-not-exists openexpress \
    https://flatpak.bojanowski.me/openexpress.flatpakrepo
flatpak install --user openexpress io.github.tomaszbojanowski.OpenExpress
```

### Run / test the built app
```bash
flatpak run io.github.tomaszbojanowski.OpenExpress
flatpak run io.github.tomaszbojanowski.OpenExpress sync
flatpak run io.github.tomaszbojanowski.OpenExpress info
```

### Build artifacts (gitignored)
- `.flatpak-builder/`
- `build-dir/` (or custom build directory)
- `flatpak-build/`
- `flatpak-repo/`
- `*.flatpak`

## Build environment findings (this session)

### Ubuntu 24.04 (noble)
- Ships Flatpak 1.14.6 — **too old** for `--device=usb` (refuses with "Unknown device type usb")
- `flatpak-builder` 1.4.2 — also old

### PPA upgrade (successful on Ubuntu 24.04)
```bash
sudo apt-get install -y software-properties-common
sudo add-apt-repository -y ppa:flatpak/stable
sudo apt-get update
sudo apt-get install -y flatpak flatpak-builder
```
- Results in Flatpak 1.18.4, flatpak-builder 1.4.8
- `--device=usb` check now passes

### Remaining blocker: unprivileged container
- `flatpak-builder` runs module builds inside `bwrap` (bubblewrap) sandboxes
- `bwrap` needs to mount `/proc`: `bwrap: Can't mount proc on /proc: Operation not permitted`
- **Fails in unprivileged containers** regardless of Flatpak version
- **Requires:** a VM or privileged container to run `flatpak-builder` successfully

### Alternative build method without sandbox
Manual app-dir creation + `flatpak build-export` / `flatpak build-bundle` does not require bubblewrap sandboxing. Steps:
1. Build 7zip from source into a prefix directory
2. `pip install --prefix=<prefix> requests urllib3 idna certifi charset-normalizer mutagen`
3. `pip install --prefix=<prefix> .` (openexpress)
4. Create app dir at `<prefix>/files` with standard Flatpak layout (bin/, share/applications/, share/icons/, share/metainfo/)
5. `flatpak build-export repo-dir app-dir`
6. `flatpak build-bundle repo-dir openexpress.flatpak io.github.tomaszbojanowski.OpenExpress`

## CICD.md
- Created at `/root/openExpress/CICD.md`
- Documents: Flatpak build environment setup, apt install commands, PPA upgrade path, build command, run/install steps, offline install, caveats (Flatpak ≥ 1.16 required, VM/privileged container needed)

## Flathub policy research
- Flathub's published requirements (`docs.flathub.org/docs/for-app-authors/requirements`) have **no explicit ban on unofficial interfaces**
- Impermissible submission categories include: non-functional software, console software, minimal wrappers, tray-only apps, system utilities, duplicates, trademark violations, malicious/illegal submissions
- Adjacent policies potentially relevant to openExpress:
  - **No trademark violations** — app can't use "Garmin" in name/icon or imply official affiliation (app-id `io.github.tomaszbojanowski.OpenExpress` avoids this)
  - **Misleading/malicious/illegal submissions** — using Garmin's unofficial interfaces could violate Garmin's ToS, but ToS violation ≠ unlawful activity per Flathub policy
  - **Host-dependent applications** — openExpress relies on `--device=usb`, `flatpak-spawn --host gio copy`, etc.
- The README's statement ("not on Flathub ... uses Garmin's unofficial interfaces") appears to be the maintainer's own judgment, not a documented Flathub rule

## Key files
- `pyproject.toml` — project config, dependencies, ruff config
- `packaging/flatpak/io.github.tomaszbojanowski.OpenExpress.yml` — Flatpak manifest
- `README.md` — install/build docs (Flatpak section at lines 566-575)
- `CICD.md` — Flatpak build CI/CD documentation (created this session)
- `openexpress/` — main source package
- `tests/` — pytest test suite
- `po/` — translation files
- `packaging/icons/` — app icons

## Known issues / TODOs
- Flatpak build requires Flatpak ≥ 1.16 (Ubuntu 24.04 ships 1.14.6; use ppa:flatpak/stable)
- `flatpak-builder` fails in unprivileged containers due to `/proc` mount restriction; use VM or privileged container
- No automated CI pipeline exists
